---
title: The Java Memory Model & Performance
summary: volatile guarantees visibility but not atomicity. Happens-before is the set of rules that decides when one thread sees another's writes. Safe publication (final fields, volatile, a lock, or the class-initialization holder idiom) is how a constructed object reaches another thread intact, and double-checked locking is its classic trap. On performance, the JVM interprets code, then JIT-compiles hot code to native. A generational garbage collector reclaims memory in short pauses, but it can't reclaim what you keep reachable. Every behavior is shown with verified output, including a real stale-read hang and real JIT and GC logs.
prereqs: []
---

# The Java Memory Model & Performance — Visibility and Speed

If you want Java code that's both correct and fast, you need to understand two advanced topics:

- **The Java Memory Model** (JMM). For speed, compilers and processors reorder and cache memory operations, so other threads *don't* automatically see what one thread writes. **`volatile`** guarantees visibility, but *not* atomicity. **Happens-before** is the exact set of rules that decides when a thread sees a write. Both [`synchronized`](/synapse/programming-languages/java/advanced/concurrency-the-basics) and [atomics](/synapse/programming-languages/java/advanced/concurrency-high-level-and-virtual-threads) are built on it.
- **Performance.** The JVM doesn't always run your bytecode in the same way. At first, it **interprets** it. Then it **JIT-compiles** hot methods, the ones that run often: it turns them into optimized native code while the program runs. Meanwhile, a **garbage collector** (GC) reclaims unused objects in short pauses. You can watch both happen with diagnostic flags.

If you understand visibility, your concurrent code stays *correct*. If you understand the JIT and the GC, it stays *fast*.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- **`volatile`** guarantees visibility across threads, but **not** atomicity.
- **happens-before** is the set of rules that decides when one thread sees another's writes.
- For speed, the JVM first **interprets** code, and then **JIT-compiles** hot methods to native code.
- A **garbage collector** reclaims unused objects in short pauses.

</div>

This lesson takes a deeper look at [happens-before](/synapse/programming-languages/java/advanced/concurrency-the-basics). Every output below came from running the code. The JIT and GC logs are real captured runs that use JVM flags, which the sandbox can't pass. They're **labeled illustrative**, because their exact lines and timings differ from run to run and machine to machine.

**You'll be able to:** predict whether a thread sees a flag change with and without `volatile`, and explain why a `volatile` counter still loses updates; trace the happens-before edge that makes a plain write visible through a `volatile` flag; choose a safe way to publish an object (`final` fields, `volatile`, a lock, the holder idiom), and explain why double-checked locking needs `volatile`; read a `-XX:+PrintCompilation` line, and explain why a benchmark must warm up; read a `-Xlog:gc` line, and explain why a reachable object leaks.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [`volatile`: visibility, not atomicity](#1-volatile-visibility-not-atomicity)
2. [happens-before, in depth](#2-happens-before-in-depth)
3. [Safe publication: reordering, `final`, and double-checked locking](#3-safe-publication-reordering-final-and-double-checked-locking)
4. [JIT compilation](#4-jit-compilation)
5. [Garbage collection and tuning](#5-garbage-collection-and-tuning)
6. [Mental-model summary](#6-mental-model-summary)
7. [Gotcha checklist](#7-gotcha-checklist)
8. [Check yourself](#-check-yourself)
9. [Sources](#-sources)

---

## 1. `volatile`: visibility, not atomicity

You can declare a field `volatile`, "in which case the Java Memory Model ensures that all threads see a consistent value for the variable" <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.3.1.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.3.1.4">[1]</abbr></a>. Every later read by another thread *sees* a write to that field. That fixes the bug where a thread never sees a flag change. Here, a worker loops until `main` changes a `volatile` flag, and then it stops.

```java run
import static java.lang.IO.println;

public class Main {
    static volatile boolean running = true;
    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            long count = 0;
            while (running) count++;
            println("worker saw running=false and stopped");
        });
        worker.start();
        Thread.sleep(100);
        running = false;
        worker.join();
        println("done");
    }
}
```

**Output:**
```
worker saw running=false and stopped
done
```

**Analysis.** The worker loops on `running`. After 100 ms, `main` sets `running = false`. The worker *sees* the change and leaves its loop, and the program ends. The `volatile` write happens-before every later read of the field, so the worker's next read returns `false`.

Without `volatile`, the worker may read `true` forever, and the program hangs. That isn't only a theory: if you delete that one keyword, it *does* hang. The program prints nothing and never finishes, so the sandbox would stop it at its time limit.

```java
// expects-hang: without volatile, the worker may never see running = false
import static java.lang.IO.println;

public class Main {
    static boolean running = true;   // volatile removed — nothing else changed
    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            long count = 0;
            while (running) count++;
            println("worker saw running=false and stopped");
        });
        worker.start();
        Thread.sleep(100);
        running = false;
        worker.join();
        println("done");
    }
}
```

**Output** *(real captured run on JDK 25):*
```
(no output at all — the worker was still spinning 5 seconds after main set
 running = false; we killed the process. Neither println was ever reached.)
```

The JLS describes this exact bug, for a loop on a field that isn't `volatile`. The compiler "is free to read the field this.done" only once, "and reuse the cached value in each execution of the loop" <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 17.3">[2]</abbr></a>.

In effect, the worker's loop becomes `if (running) while (true) count++;`. That's a perfectly legal change, because the code never said that another thread would touch the field. The write from `main` does happen, but the worker never looks again.

A `volatile` write happens-before every later read of that field <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 17.4.5">[3]</abbr></a>. So a reader that comes after the write is guaranteed to see it, along with everything that was written before it. The JIT may keep the field in a register, or reorder other memory operations around it, only if that doesn't break the guarantee.

**See it in action.** `volatile` gives you visibility, but **not** atomicity. If you use `++` on a `volatile` counter, it still races:

```java run
import static java.lang.IO.println;

public class Main {
    static volatile int counter = 0;
    public static void main(String[] args) throws InterruptedException {
        Thread[] threads = new Thread[4];
        for (int i = 0; i < 4; i++) {
            threads[i] = new Thread(() -> { for (int j = 0; j < 100000; j++) counter++; });
            threads[i].start();
        }
        for (Thread t : threads) t.join();
        println(counter);
    }
}
```

**Output** *(illustrative — wrong and varying; three runs on JDK 25 printed `135052`, `145718`, `139859`):*
```
135052
```

Even though `counter` is `volatile`, `counter++` is still a read-modify-write. `volatile` makes each *access* visible, but it doesn't turn the *three* steps into one. So updates still get lost, as they did without `volatile`. Visibility isn't atomicity: for an atomic counter, you need `AtomicInteger` or a lock.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `volatile` for a single flag or reference that one thread writes and others read, such as a stop signal or a published configuration. Use atomics or locks when you need *atomic* updates.

If you confuse the two, the cost is the bug above: a `volatile` counter that still races. If you use `volatile` correctly, the payoff is cheap visibility without a lock, for the common case where one thread publishes a value.

</div>

---

## 2. happens-before, in depth

**Happens-before** is the guarantee that the JMM gives you: if action A happens-before action B, then B sees A's writes. Without such an edge (a link between two actions), there's *no* guarantee at all, and B may see an older value. A few rules create these edges <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 17.4.5">[3]</abbr></a>:

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#dbeafe"
    primaryBorderColor: "#3b82f6"
    primaryTextColor: "#1e3a5f"
    lineColor: "#64748b"
---
flowchart LR
  PO["program order<br/>(within one thread)"]
  ML["monitor lock<br/>(unlock → lock)"]
  V["volatile<br/>(write → read)"]
  SJ["Thread start / join"]
  HB["happens-before<br/>visibility + ordering guaranteed"]
  PO --> HB
  ML --> HB
  V --> HB
  SJ --> HB
```

**Analysis.** These are the four common sources of happens-before edges:

- **Program order:** "If x and y are actions of the same thread and x comes before y in program order, then hb(x, y)."
- **Monitor lock:** an unlock happens-before every later lock of the same monitor. That's why [`synchronized`](/synapse/programming-languages/java/advanced/concurrency-the-basics) makes writes visible.
- **`volatile`:** a write happens-before every later read of that field ([Section 1](#1-volatile-visibility-not-atomicity)).
- **Start and join:** `Thread.start()` happens-before the actions of the started thread. The actions of a thread happen-before another thread returns from `join()` on it.

Think of each one as a bridge. On the other side, a thread is guaranteed to see the writes.

Happens-before is *transitive*: "If hb(x, y) and hb(y, z), then hb(x, z)" <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 17.4.5">[3]</abbr></a>. So a writer can set several plain fields, and then write a single `volatile` flag. A reader that sees the flag also sees those fields:

1. Program order: `data = 42` happens-before `ready = true` in the writer.
2. `volatile`: the write `ready = true` happens-before the read in the reader that sees `true`.
3. Program order: that read happens-before the reader's read of `data`.

If you chain those three together, `data = 42` happens-before the reader's read of `data`:

```java run
import static java.lang.IO.println;

public class Main {
    static int data;                     // a plain field
    static String label;                 // another plain field
    static volatile boolean ready;       // the one volatile flag

    public static void main(String[] args) throws InterruptedException {
        Thread reader = new Thread(() -> {
            while (!ready) Thread.onSpinWait();
            println("reader sees data=" + data + " label=" + label);
        });
        reader.start();
        data = 42;
        label = "answer";
        ready = true;                    // publishes both plain writes above
        reader.join();
    }
}
```

**Output:**
```
reader sees data=42 label=answer
```

This output is guaranteed. It isn't luck, because the flag's edge carries the earlier writes along with it. That's the "safe publication" idiom, which [Section 3](#3-safe-publication-reordering-final-and-double-checked-locking) explains further.

**See it in action.** This relation is the *only* guarantee that you get. If there's no edge between two threads, they can see each other's writes in any order, or not at all. "It seemed to work" means nothing, because correct code needs an actual happens-before edge. That's why every access to shared state needs `synchronized`, `volatile`, or a `java.util.concurrent` tool.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** To decide whether concurrent code is correct, think in happens-before edges, not in timing. For every shared read, name the write that it must see, and the edge that guarantees it.

The cost is that you need a more formal way of thinking. The payoff is the only reliable way to know that concurrent code is correct. It also explains *why* the synchronization tools work, so they stop looking like magic.

</div>

---

## 3. Safe publication: reordering, `final`, and double-checked locking

The rules of [Section 2](#2-happens-before-in-depth) have a surprising consequence: **a constructor is not a fence** (a barrier that keeps writes in order for other threads). Imagine that one thread builds an object, and hands it to another thread through a plain field:

```text
// Thread A                          // Thread B
config = new Config("prod", 42);     if (config != null) {
                                         use(config.name);   // can see null!
                                     }
```

Inside `new Config(...)`, there are several writes. First come the fields, and then the reference `config` itself.

- Within Thread A, program order makes that sequence look fixed. But program order is an edge *inside a single thread only*.
- Thread B reads `config` through a plain field, so there's **no happens-before edge at all** between A's writes and B's reads.
- So the JMM allows B to see the reference *before* the field writes. B can see a `config` that isn't `null`, but whose `name` still is: a half-built object.

We describe this bug, but we don't demonstrate it. The reordering is allowed, but it needs unlucky timing between the JIT and the processor, so no demo shows it reliably. That's exactly what makes it dangerous. The fixes below, however, do run.

**Safe publication** means that you publish an object in such a way that its fields travel along with the reference. There are three tools for it, plus a fourth that class initialization gives you:

1. **`final` fields.** The JLS guarantees them. A thread that sees the reference only after the object "has been completely initialized is guaranteed to see the correctly initialized values for that object's final fields" <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 17.5">[4]</abbr></a>. The object counts as initialized "when its constructor finishes". So the constructor must not let `this` escape to another thread before it ends.
2. **A `volatile` reference.** The `volatile` write of the reference happens-before the `volatile` read. Because the relation is transitive ([Section 2](#2-happens-before-in-depth)), it carries every earlier write along with it, including the fields.
3. **A lock.** If you publish and read the reference under the same monitor, the unlock→lock edge carries the writes.

This is the deepest reason why you can safely pass [records](/synapse/programming-languages/java/core-libraries/enums-and-records) between threads. The component fields of a record are "private, final, and non-static" <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.10.3">[5]</abbr></a>. The guarantee also covers objects that you reach through those `final` fields, as they were when the constructor finished <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 17.5">[4]</abbr></a>.

It doesn't cover changes made *after* construction, though. A record that holds a mutable `ArrayList` is only shallowly immutable.

These tools come together in a classic problem: the **lazily initialized singleton** (one shared object, created on first use). The infamous *double-checked locking* pattern checks, locks, checks again, and then constructs. With a plain field, it's broken, because the first check has no lock, and can see the half-built object.

With `volatile`, the pattern is correct. Here it is, running:

```java run
import static java.lang.IO.println;

public class Main {
    static class Config {
        final String value;
        Config() {
            value = "loaded";
            println("Config constructed once, by " + Thread.currentThread().getName());
        }
    }

    private static volatile Config instance;

    static Config getInstance() {
        Config local = instance;              // one volatile read
        if (local == null) {                  // fast path: already published
            synchronized (Main.class) {
                local = instance;
                if (local == null) {          // re-check under the lock
                    local = new Config();
                    instance = local;         // volatile write publishes safely
                }
            }
        }
        return local;
    }

    public static void main(String[] args) throws InterruptedException {
        Thread[] threads = new Thread[4];
        for (int i = 0; i < 4; i++) {
            threads[i] = new Thread(() -> println(
                Thread.currentThread().getName() + " got " + getInstance().value));
            threads[i].start();
        }
        for (Thread t : threads) t.join();
    }
}
```

**Output** *(illustrative — thread order varies; the "constructed once" line appears exactly once, every run):*
```
Config constructed once, by Thread-0
Thread-2 got loaded
Thread-0 got loaded
Thread-3 got loaded
Thread-1 got loaded
```

**Analysis.** Four threads raced into `getInstance()`, and exactly one of them constructed the `Config`. The lock and the *second* check guarantee that. The `volatile` write published it, so the other threads still saw a fully built object on the fast path, where they read *without a lock*.

If you remove `volatile`, the fast path becomes the unsafe publication from above. That bug is rare, depends on timing, and does serious damage.

**The holder idiom** is as lazy and as safe, but needs no `volatile` and no lock, because it relies on class initialization. Java initializes a class "immediately before" its first use, such as the first read of one of its `static` fields <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.4.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 12.4.1">[6]</abbr></a>. The JVM synchronizes that initialization, so exactly one thread runs it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.4.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 12.4.2">[7]</abbr></a>:

```java run
import static java.lang.IO.println;

public class Main {
    static class Config {
        final String value = "loaded";
        Config() { println("Config constructed"); }
    }

    private static class Holder {
        static final Config INSTANCE = new Config();
    }

    static Config getInstance() {
        return Holder.INSTANCE;
    }

    public static void main(String[] args) throws InterruptedException {
        println("main started; nothing constructed yet");
        Thread[] threads = new Thread[4];
        for (int i = 0; i < 4; i++) {
            threads[i] = new Thread(() -> getInstance());
            threads[i].start();
        }
        for (Thread t : threads) t.join();
        println("all four got " + getInstance().value);
    }
}
```

**Output:**
```
main started; nothing constructed yet
Config constructed
all four got loaded
```

Java hadn't initialized `Holder` when `Main` started, so nothing was constructed yet. The first `getInstance()` triggered the initialization. That happened exactly once, no matter how many threads raced there.

Unless something forbids it, the JIT and the processor may make the write of the reference visible before the writes of the fields. Each tool forbids that in its own way:

- `final` fields add a guarantee when the constructor ends.
- `volatile` adds a write→read edge.
- A monitor adds an unlock→lock edge.
- Class initialization adds its own lock.

All of them apply the rules from [Section 2](#2-happens-before-in-depth) to one moment: when another thread can first reach the object.

**See it in action.** You can recognize this bug by how rarely it appears. Unsafe publication can run cleanly for months on one JVM and processor. Then, on another one, with a different memory model or different JIT decisions, it produces a `NullPointerException` that looks impossible. You can't catch it by testing on your machine, only by thinking about edges.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Publish objects through `final` fields, a `volatile` reference, a lock, class initialization, or a concurrent collection. Never publish through a plain field that another thread reads without a lock. Prefer immutable objects (with `final` fields), and prefer the holder idiom to your own double-checked locking.

The cost is one more thing to check whenever a reference leaves a constructor or passes between threads. The payoff is that no thread, anywhere, can ever see your object half-built.

</div>

---

## 4. JIT compilation

At first, the JVM **interprets** bytecode: it runs it one instruction at a time. Methods that run often ("hot" methods) then get **JIT-compiled**, which means that the JVM compiles them into optimized native code while the program is running.

By default, the JVM uses a "Tiered compiler, using both C1 and C2" <a href="https://docs.oracle.com/en/java/javase/25/gctuning/ergonomics1.html" target="_blank" rel="noopener noreferrer"><abbr title="HotSpot Virtual Machine Garbage Collection Tuning Guide, Release 25, &quot;Ergonomics&quot;">[8]</abbr></a>. C1 compiles quickly, and C2 optimizes fully. This program makes `fib` hot:

```java run
import static java.lang.IO.println;

public class Main {
    static int fib(int n) {
        return n < 2 ? n : fib(n - 1) + fib(n - 2);
    }

    public static void main(String[] args) {
        println("fib(30) = " + fib(30));
    }
}
```

**Output:**
```
fib(30) = 832040
```

The flag `-XX:+PrintCompilation` prints "a message to the console every time a method is compiled" <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html" target="_blank" rel="noopener noreferrer"><abbr title="The java command, JDK 25 documentation, -XX:+PrintCompilation">[9]</abbr></a>. The sandbox can't pass JVM flags, so this is a run in a terminal, filtered to show only the lines about `Main`:

```
$ java -XX:+PrintCompilation Main | grep -E "Main::|fib\(30\)"
16    9       3       Main::fib (23 bytes)
17   10       4       Main::fib (23 bytes)
17    9       3       Main::fib (23 bytes)   made not entrant: not used
fib(30) = 832040
```

**Output** *(illustrative — real captured run on JDK 25; the timestamps and ids vary every run):*
```
16    9       3       Main::fib (23 bytes)
17   10       4       Main::fib (23 bytes)
17    9       3       Main::fib (23 bytes)   made not entrant: not used
```

**Analysis.** Each line is one compilation event. It shows a timestamp in milliseconds, a compile id, a **tier**, and the method with the size of its bytecode.

- In HotSpot's source, tier 3 is "C1, invocation & backedge counters + mdo" (C1 with full profiling), and tier 4 is C2 <a href="https://github.com/openjdk/jdk25u/blob/master/src/hotspot/share/compiler/compilerDefinitions.hpp" target="_blank" rel="noopener noreferrer"><abbr title="OpenJDK 25 source, src/hotspot/share/compiler/compilerDefinitions.hpp, enum CompLevel">[10]</abbr></a>.
- The JVM compiled `fib` at tier 3 first. Once `fib` turned out to be *very* hot, the JVM compiled it again at tier 4.
- Then it made the tier-3 version "not entrant": it retired it in favor of the faster one, because nothing used it anymore.

This is why Java *warms up*: the same code runs faster once the JIT has compiled and optimized its hot paths.

Under the hood, the JVM counts calls, and records how branches behave while the code runs. It then compiles hot methods. Based on that profile, it applies inlining (copying a small method into its caller), loop optimizations, and speculative optimizations, which rely on assumptions. If one of those assumptions later turns out to be wrong, the JVM *deoptimizes*: it falls back to the interpreter, and compiles the method again later.

**See it in action.** This makes simple timing misleading. The first calls to a method are interpreted, and slow, while later calls are optimized, and fast. So if you time a method once, you measure interpretation, not its steady speed. That's why you warm up (run the code many times) before you measure, and why a real benchmark uses a harness such as JMH <a href="https://github.com/openjdk/jmh" target="_blank" rel="noopener noreferrer"><abbr title="OpenJDK Code Tools: JMH, the Java Microbenchmark Harness">[11]</abbr></a>.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Trust the JIT to optimize hot code, and warm up before you measure performance. Don't optimize cold paths by hand, because the JIT will never compile them. And don't tune small details based on timings without a warm-up.

The cost is that performance changes while the program runs, and that it's hard to predict from the source alone. The payoff is that idiomatic, readable code usually runs fast once it's hot. With the JIT, clear code beats clever code that was optimized too early.

</div>

---

## 5. Garbage collection and tuning

Java manages memory automatically. A **garbage collector** reclaims objects that are no longer **reachable**, so you never `free` memory yourself. "A reachable object is any object that can be accessed in any potential continuing computation from any live thread" <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.6.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 12.6.1">[13]</abbr></a>. The [object-model lesson](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model) shows when an object becomes unreachable.

Modern collectors are **generational**. They rely on "the weak generational hypothesis, which states that most objects survive for only a short period of time" <a href="https://docs.oracle.com/en/java/javase/25/gctuning/garbage-collector-implementation1.html" target="_blank" rel="noopener noreferrer"><abbr title="HotSpot Virtual Machine Garbage Collection Tuning Guide, Release 25, &quot;Garbage Collector Implementation&quot;">[12]</abbr></a>. So the GC often scans a small "young" region, which is cheap. This program allocates 2000 MB in total, as 1 MB arrays that it uses only briefly:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        long total = 0;
        for (int i = 0; i < 2000; i++) {
            byte[] garbage = new byte[1024 * 1024];   // 1 MB, unreachable after this iteration
            total += garbage.length;
        }
        println("allocated " + total / (1024 * 1024) + " MB of garbage");
    }
}
```

**Output:**
```
allocated 2000 MB of garbage
```

You can watch the collector at work with `-Xlog:gc`. This is a terminal run again:

```
$ java -Xlog:gc Main
[0.005s][info][gc] Using G1
[0.021s][info][gc] GC(0) Pause Young (Normal) (G1 Evacuation Pause) 48M->1M(516M) 0.777ms
[0.034s][info][gc] GC(1) Pause Young (Normal) (G1 Evacuation Pause) 240M->1M(516M) 0.467ms
[0.042s][info][gc] GC(2) Pause Young (Normal) (G1 Evacuation Pause) 300M->1M(516M) 0.479ms
...
allocated 2000 MB of garbage
```

**Output** *(illustrative excerpt — real captured run on JDK 25, a 10-core machine; counts, sizes and pause times vary per run):*
```
[0.042s][info][gc] GC(2) Pause Young (Normal) (G1 Evacuation Pause) 300M->1M(516M) 0.479ms
```

**Analysis.** The program allocated 2000 MB, but each array became garbage immediately. So the GC reclaimed them in many tiny pauses. Here's how to read one line:

- **G1** ran a **Young** collection.
- The used space in the heap shrank from `300M` to `1M`, because almost all of it was garbage.
- The heap was `516M` in total, and the pause took **0.479 ms**.

The heap never came close to 2 GB, because the collector kept freeing the same space for new objects.

G1 is the default only "on server-class machines, Serial Collector otherwise". A machine counts as server-class when the JVM "detects two or more processors and physical memory larger than or equal to 1792 MB" <a href="https://docs.oracle.com/en/java/javase/25/gctuning/ergonomics1.html" target="_blank" rel="noopener noreferrer"><abbr title="HotSpot Virtual Machine Garbage Collection Tuning Guide, Release 25, &quot;Ergonomics&quot;">[8]</abbr></a>. If you tell the same JVM that it has only one processor, it picks Serial:

```
$ java -Xlog:gc -XX:ActiveProcessorCount=1 Main
[0.005s][info][gc] Using Serial
[0.030s][info][gc] GC(0) Pause Young (Allocation Failure) 137M->1M(494M) 0.250ms
```

The heap is split into generations. New objects go into the young generation, which fills up quickly, and is collected quickly. Objects that survive move to the old generation. Because most objects die young, young collections touch little live data, so they're fast.

`-Xmx` and `-Xms` set the size of the heap. Flags such as `-XX:+UseZGC` select a different collector, one that is tuned for short pauses.

**See it in action.** Automatic GC doesn't mean that there are "no memory bugs." In Java, a **memory leak** is *reachability* that you didn't intend. If you forget to remove objects from a `static` collection or cache, they stay reachable. So the GC can't reclaim them, and the heap grows until you get an `OutOfMemoryError`.

This program needs a small heap, `-Xmx64m`, to fail quickly, so this is also a terminal run:

```java
// requires: the JVM flag -Xmx64m, so the leak fills a small heap in a moment
import java.util.ArrayList;
import java.util.List;

import static java.lang.IO.println;

public class Main {
    static final List<byte[]> cache = new ArrayList<>();   // lives as long as the class

    public static void main(String[] args) {
        try {
            while (true) cache.add(new byte[64 * 1024]);     // every array stays reachable
        } catch (OutOfMemoryError e) {
            int mb = cache.size() / 16;
            cache.clear();                                   // drop the references: now it is garbage
            println("OutOfMemoryError: " + e.getMessage() + ", after caching about " + mb + " MB");
        }
    }
}
```

**Output** *(real captured run on JDK 25, `java -Xmx64m Main`; three runs printed the same line):*
```
OutOfMemoryError: Java heap space, after caching about 58 MB
```

Compare it with the garbage program at the start of [Section 5](#5-garbage-collection-and-tuning). That one allocated 2000 MB and never ran out, because nothing held on to its arrays. This one kept every array in `cache`, and ran out after about 58 MB of a 64 MB heap. The GC frees what's *unreachable*, so it can't free anything that you still hold a live reference to.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Let the GC manage memory, and tune it only when profiling shows a real problem. Then set the size of the heap (`-Xmx`), and choose a collector that fits your latency and throughput goals. To find out where the allocations and pauses come from, use the JDK's profiling tools (JDK Flight Recorder, `jcmd`).

If you tune the GC too early, the cost is wasted effort on a system that usually works well by default. If you know the model, the payoff comes when a leak or a pause problem *does* show up: you can read the logs and fix the cause.

</div>

---

## 6. Mental-model summary

| Principle | Consequence |
|---|---|
| `volatile` guarantees visibility, not atomicity | A `volatile` flag is seen across threads; a `volatile` counter's `++` still races |
| Without an edge, the JIT may read a field once and reuse it | A loop on a plain flag can spin forever (JLS Section 17.3) |
| happens-before edges (program order, lock, volatile, start/join) decide visibility | No edge → no guarantee; the relation is transitive, so one `volatile` flag publishes earlier plain writes |
| A constructor is not a fence — plain-field publication can expose a half-built object | Publish via `final` fields, a `volatile` reference, a lock, or class initialization |
| Double-checked locking is broken without `volatile` | The unlocked fast path needs the volatile edge; the holder idiom is simpler still |
| The JVM interprets, then JIT-compiles hot methods (tiers 3 and 4) | Code warms up — measure steady state, not the first cold calls |
| A generational GC reclaims young garbage in short pauses | Most objects die young; G1 on server-class machines, Serial otherwise |
| GC frees the unreachable; reachable objects leak | A forgotten reference in a `static` collection grows the heap to `OutOfMemoryError` |

## 7. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| A thread never sees a flag change (spins forever) | the field is not `volatile`, and no lock guards it | make it `volatile` |
| A `volatile` counter is still wrong | `volatile` is not atomic | `AtomicInteger`, or `synchronized` around `++` |
| Concurrent code "works", but you can't say why | there is no happens-before edge | add `synchronized`, `volatile` or a `java.util.concurrent` tool, and name the edge |
| An impossible-looking `NullPointerException` on a freshly constructed object | unsafe publication through a plain field | `final` fields, a `volatile` reference, or publish under a lock |
| A hand-rolled lazy singleton misbehaves under load | double-checked locking without `volatile` | add `volatile`, or use the holder idiom |
| A micro-benchmark shows wildly different times | the JIT had not warmed up | warm up, or use JMH |
| A GC log says `Using Serial` where you expected G1 | the JVM saw fewer than 2 processors or less than 1792 MB of memory | select a collector explicitly, e.g. `-XX:+UseG1GC` |
| The heap grows until `OutOfMemoryError: Java heap space` | a leak by reachability: a `static` cache you never clear | drop the references, or bound the cache |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "There is no volatile and no lock. What can happen?", "input": "static boolean running = true;\n\n// worker thread\nwhile (running) count++;\n\n// main, 100 ms later\nrunning = false;", "lang": "java", "options": ["The worker always stops within 100 ms", "The worker may never stop: the JIT may read running once and reuse the value", "It does not compile"], "answer": "The worker may never stop: the JIT may read running once and reuse the value"}
```

```quiz
{"prompt": "A writer sets the plain field data = 42, then the volatile field ready = true. A reader reads ready as true, then reads data. What must it see?", "options": ["0 or 42: data is not volatile", "42: the volatile edge and program order chain together", "Only 0, because data was never published"], "answer": "42: the volatile edge and program order chain together"}
```

```quiz
{"prompt": "Double-checked locking with a plain (non-volatile) instance field. What can a thread on the unlocked fast path see?", "options": ["Always null or a complete object", "A non-null reference to an object whose fields are not yet visible", "A ClassCastException"], "answer": "A non-null reference to an object whose fields are not yet visible"}
```

```quiz
{"prompt": "In a -XX:+PrintCompilation log, a method appears at tier 3, then at tier 4, then the tier-3 line says made not entrant. What happened?", "options": ["It was compiled by C1 with profiling, recompiled by C2, and the C1 version was retired", "It failed to compile twice", "It was interpreted, then removed from the class"], "answer": "It was compiled by C1 with profiling, recompiled by C2, and the C1 version was retired"}
```

```quiz
{"prompt": "A program adds every request object to a static List and never removes them. Under load, what happens eventually?", "options": ["The GC frees the old requests, because they are no longer used", "OutOfMemoryError: Java heap space — the list keeps them reachable", "The JIT removes the list"], "answer": "OutOfMemoryError: Java heap space — the list keeps them reachable"}
```

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 8.3.1.4 "`volatile` Fields" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.3.1.4" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.3.1.4</a>
2. *The Java Language Specification, Java SE 25*, Section 17.3 "Sleep and Yield" (the `this.done` loop the compiler may read once) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.3</a>
3. *The Java Language Specification, Java SE 25*, Section 17.4.5 "Happens-before Order" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4.5" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4.5</a>
4. *The Java Language Specification, Java SE 25*, Section 17.5 "`final` Field Semantics" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.5" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.5</a>
5. *The Java Language Specification, Java SE 25*, Section 8.10.3 "Record Members" ("A component field is private, final, and non-static") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10.3</a>
6. *The Java Language Specification, Java SE 25*, Section 12.4.1 "When Initialization Occurs" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.4.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.4.1</a>
7. *The Java Language Specification, Java SE 25*, Section 12.4.2 "Detailed Initialization Procedure" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.4.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.4.2</a>
8. *HotSpot Virtual Machine Garbage Collection Tuning Guide*, Release 25, "Ergonomics" (G1 on server-class machines, Serial otherwise; "Tiered compiler, using both C1 and C2") — <a href="https://docs.oracle.com/en/java/javase/25/gctuning/ergonomics1.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/gctuning/ergonomics1.html</a>
9. The `java` command, JDK 25 documentation (`-XX:+PrintCompilation`, `-Xlog`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html</a>
10. OpenJDK 25 source, `src/hotspot/share/compiler/compilerDefinitions.hpp` (`enum CompLevel`) — <a href="https://github.com/openjdk/jdk25u/blob/master/src/hotspot/share/compiler/compilerDefinitions.hpp" target="_blank" rel="noopener noreferrer">https://github.com/openjdk/jdk25u/blob/master/src/hotspot/share/compiler/compilerDefinitions.hpp</a>
11. OpenJDK Code Tools, JMH (Java Microbenchmark Harness) — <a href="https://github.com/openjdk/jmh" target="_blank" rel="noopener noreferrer">https://github.com/openjdk/jmh</a>
12. *HotSpot Virtual Machine Garbage Collection Tuning Guide*, Release 25, "Garbage Collector Implementation" (the weak generational hypothesis) — <a href="https://docs.oracle.com/en/java/javase/25/gctuning/garbage-collector-implementation1.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/gctuning/garbage-collector-implementation1.html</a>
13. *The Java Language Specification, Java SE 25*, Section 12.6.1 "Implementing Finalization" (the definition of a reachable object) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.6.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.6.1</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Four threads increment a shared `int counter`. Predict whether it's enough to make it `volatile` to get exactly the right total, and explain why.
2. A writer sets several plain fields, and then sets a `volatile` `ready = true`. Explain, in terms of happens-before, why a reader that sees `ready == true` also sees those fields.
3. Predict which publication tool from [Section 3](#3-safe-publication-reordering-final-and-double-checked-locking) a `record` uses. Then explain why you can safely pass records between threads with no synchronization at all.
4. Predict what `-XX:+PrintCompilation` shows for a method that is called 10 times, and for one that is called 10 million times. Then explain why a benchmark must warm up.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. A `volatile` counter**

No. `volatile` makes each read and write visible, but `counter++` is still three steps: read, add, write. Two threads can still read the same value, and lose an update. The runs in [Section 1](#1-volatile-visibility-not-atomicity) printed `135052`, `145718` and `139859`, not `400000`.

**2. Plain fields, then a `volatile` `ready = true`**

Three happens-before edges form a chain:

1. **Program order** in the writer: each plain write comes before `ready = true`.
2. **The `volatile` rule:** the write `ready = true` happens-before the read that sees `true`.
3. **Program order** in the reader: that read comes before the reader reads the fields.

Happens-before is transitive, so the plain writes happen-before the reader reads the fields. The [Section 2](#2-happens-before-in-depth) example shows it.

**3. Records and safe publication**

A `record` uses **`final` fields**: its component fields are `private final`. Once the constructor finishes, any thread that sees the reference also sees the component values. You don't need any synchronization.

There's one limit. For a mutable object *inside* a record, such as a `List`, the guarantee covers only its state at construction time.

**4. `-XX:+PrintCompilation`: 10 calls against 10 million**

| Calls | What a run on JDK 25 showed |
|---|---|
| 10 | nothing at all: the method never got hot, so it stayed interpreted |
| 10 million | the method at tier 3 (C1), then at tier 4 (C2) |

A benchmark that doesn't warm up measures the interpreter and C1, not the C2 code that runs in production.

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
