---
title: "Concurrency: High-Level & Virtual Threads"
summary: Raw threads and synchronized are low-level tools. java.util.concurrent gives you thread pools (ExecutorService) that run Runnable and Callable tasks and return results through Future, plus lock-free atomics that fix races without locking (with compareAndSet for compound updates), ConcurrentHashMap, and CompletableFuture for composing async work. Virtual threads make blocking nearly free, so you can run millions of them; since JDK 24, synchronized no longer pins them. Scoped values (JDK 25) pass context down a call without parameters. Every behavior is shown with verified output, including 10,000 virtual threads finishing in a fraction of a second.
prereqs: []
---

# Concurrency: High-Level & Virtual Threads

The last two lessons showed you the raw tools: first [threads, races, and `synchronized`](/synapse/programming-languages/java/advanced/concurrency-the-basics), and then [waiting, multiple locks, and the synchronizers](/synapse/programming-languages/java/advanced/concurrency-coordination). They're correct, but low-level and easy to get wrong. You start threads and lock by hand, and you even saw a real deadlock.

The `java.util.concurrent` library packages these tools, so you mostly don't have to write such code yourself:

- An **`ExecutorService`** manages a pool of threads. You *submit* tasks to it, and it gives you a **`Future`** for each result.
- **Atomics** such as `AtomicInteger` fix the counter race without a lock.
- **`CompletableFuture`** combines asynchronous steps into pipelines.
- **Concurrent collections** such as `ConcurrentHashMap` are safe to share.

Then there are **virtual threads**, final since JDK 21, which change what you can afford. A virtual thread is so cheap that it costs almost nothing to block one, so you can have *millions* of them. You write simple blocking code, and it still scales very well.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- `java.util.concurrent` packages the raw tools, so you don't have to write them.
- An **`ExecutorService`** runs a thread pool, and returns a **`Future`** for each task. **Atomics** fix races without locks.
- **`CompletableFuture`** combines async steps, and concurrent collections are safe to share.
- **Virtual threads** make blocking nearly free, so you can run *millions*. **Scoped values** carry context to them.

</div>

This lesson takes a deeper look at [concurrency basics](/synapse/programming-languages/java/advanced/concurrency-the-basics), with [lambdas](/synapse/programming-languages/java/robust-oop/nested-and-anonymous-classes-and-lambdas) as tasks. Every output below came from compiling and running the code. Timings are illustrative, and differ from machine to machine.

**You'll be able to:** submit a `Callable` and a `Runnable` to an executor, predict what each `Future` holds and what `get()` throws when a task fails, and shut the executor down cleanly; fix a shared counter with an atomic, and explain why `set(get() + 1)` still races; compose asynchronous steps with `thenCombine`, `thenCompose` and `exceptionally`, and know when to choose `thenCompose` over `thenApply`; predict when virtual threads help, and when they don't (CPU-bound work, a pinned carrier); pass context to a call with a scoped value.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [`ExecutorService` and `Future`](#1-executorservice-and-future)
2. [Atomics and concurrent collections](#2-atomics-and-concurrent-collections)
3. [`CompletableFuture`](#3-completablefuture)
4. [Virtual threads](#4-virtual-threads)
5. [Mental-model summary](#5-mental-model-summary)
6. [Gotcha checklist](#6-gotcha-checklist)
7. [Check yourself](#-check-yourself)
8. [Sources](#-sources)

---

## 1. `ExecutorService` and `Future`

Instead of creating `Thread`s by hand, you **submit** tasks to an `ExecutorService`, which is a managed thread pool. Each `submit` returns a `Future`, which stands for a result that may not exist yet. If you call `get()`, it blocks until the result is ready <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ExecutorService.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.concurrent.ExecutorService and Future">[1]</abbr></a>.

```java run
import java.util.concurrent.*;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(2);
        Future<Integer> f1 = pool.submit(() -> 6 * 7);
        Future<Integer> f2 = pool.submit(() -> 100 + 1);
        println(f1.get());
        println(f2.get());
        pool.shutdown();
    }
}
```

**Output:**
```
42
101
```

```d2
direction: right

submit: "submit(task)" {
  shape: oval
}
queue: "task queue" {
  shape: rectangle
}
pool: "thread pool" {
  w1: "worker 1" { shape: rectangle }
  w2: "worker 2" { shape: rectangle }
}
result: "Future.get()\nreturns the result" {
  shape: rectangle
}

submit -> queue: "enqueue"
queue -> pool.w1: "dequeue + run"
queue -> pool.w2: "dequeue + run"
pool.w1 -> result: "completes"
```

**Analysis.** We submitted two tasks (lambdas that return a value) to a pool of two threads, and each `Future.get()` returned the result of its task (`42`, `101`).

- We never created or started a `Thread` ourselves. The pool owns its threads, and uses them again for other tasks.
- The diagram shows the model. Tasks wait in a queue, free workers take them and run them, and you read each result through its `Future`.
- `shutdown()` lets the pool finish its work and stop. Without it, the pool's threads would keep the JVM alive.

**Two kinds of task.** A lambda that returns a value is a **`Callable<V>`**, whose one method is `V call() throws Exception`. A lambda that returns nothing is a `Runnable`. The API sums up the difference: "A `Runnable`, however, does not return a result and cannot throw a checked exception" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Callable.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.concurrent.Callable">[2]</abbr></a>. That's why `submit(runnable)` gives you a `Future<?>` whose `get()` returns `null`:

```java run
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws Exception {
        Callable<Integer> answer = () -> {
            Thread.sleep(10);
            return 42;
        };
        Runnable greet = () -> println("runnable ran");
        try (ExecutorService pool = Executors.newFixedThreadPool(2)) {
            Future<Integer> f1 = pool.submit(answer);
            Future<?> f2 = pool.submit(greet);
            Object nothing = f2.get();
            println("runnable's future holds: " + nothing);
            println("callable returned: " + f1.get());
        }
    }
}
```

**Output:**
```
runnable ran
runnable's future holds: null
callable returned: 42
```

The `Callable` called `Thread.sleep`, which throws the checked `InterruptedException`, without any `try`. That's fine, because `call()` is declared `throws Exception`. The same body in a `Runnable` doesn't compile, because `run()` declares no checked exception:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Runnable r = () -> {
            Thread.sleep(10);
            println("slept");
        };
        r.run();
    }
}
```

**Compiler error:**
```
Main.java:6: error: unreported exception InterruptedException; must be caught or declared to be thrown
            Thread.sleep(10);
                        ^
1 error
```

Mechanically, an `ExecutorService` holds a queue and a set of worker threads that take tasks from it in a loop. `submit` puts a task in the queue and returns a `Future`. A worker runs the task and stores the result in the `Future`, and `get()` blocks until it can return that result. So you create *threads* rarely, which is expensive, and submit *tasks* often, which is cheap.

**See it in action.** You don't lose an exception from a task. The `Future` stores it, and `get()` throws it again, wrapped in an `ExecutionException`:

```java run
import java.util.concurrent.*;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(1);
        try {
            Future<Integer> f = pool.submit(() -> 10 / 0);
            println(f.get());
        } finally {
            pool.shutdown();   // without this, the idle worker keeps the JVM alive after get() throws
        }
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.util.concurrent.ExecutionException: java.lang.ArithmeticException: / by zero
```

The task threw `ArithmeticException` on its worker thread. The `Future` stored it, and `get()` threw it again, wrapped in `ExecutionException`. Call `getCause()` to get the original.

A raw `Thread` has no caller that could receive an exception. So Java prints the uncaught exception, and the thread ends. A pool delivers the exception to whoever waits for the result.

To shut a pool down, there are three methods, and production code uses all three:

- `shutdown()` stops *accepting* tasks, but lets the queued ones finish.
- `shutdownNow()` also interrupts running tasks, and returns the ones that never started.
- `awaitTermination(timeout)` is how the caller *waits* until everything has finished.

Note that neither `shutdown()` nor `shutdownNow()` waits by itself <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ExecutorService.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.concurrent.ExecutorService">[1]</abbr></a>:

```java run
import java.util.concurrent.*;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        ExecutorService pool = Executors.newFixedThreadPool(2);
        for (int i = 1; i <= 4; i++) {
            int id = i;
            pool.submit(() -> {
                try { Thread.sleep(200); } catch (InterruptedException e) { return; }
                println("task " + id + " done");
            });
        }
        pool.shutdown();                     // stop accepting; queued tasks still run
        println("shutdown called: isShutdown=" + pool.isShutdown()
                + " isTerminated=" + pool.isTerminated());
        boolean finished = pool.awaitTermination(2, TimeUnit.SECONDS);
        println("awaitTermination returned " + finished
                + ": isTerminated=" + pool.isTerminated());
    }
}
```

**Output** *(illustrative — task completion order varies; this is one real run):*
```
shutdown called: isShutdown=true isTerminated=false
task 2 done
task 1 done
task 3 done
task 4 done
awaitTermination returned true: isTerminated=true
```

`isShutdown` changed immediately, because the pool stopped accepting tasks. `isTerminated` stayed `false` while the two workers finished the four tasks. It became `true` only after the last task finished, which is what `awaitTermination` waited for.

For a clean shutdown, always use this order: `shutdown()`, then `awaitTermination(deadline)`, and `shutdownNow()` only if the deadline passes.

Since Java 19, an `ExecutorService` is also `AutoCloseable`. Its `close()` "invokes `shutdown()` and waits for tasks to complete" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ExecutorService.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.concurrent.ExecutorService.close() (since 19)">[1]</abbr></a>. So a `try`-with-resources block shuts the pool down for you, and the `Callable` example above used exactly that.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use an `ExecutorService` instead of raw `Thread`s:

- Submit tasks, and collect results through `Future`.
- Shut down deliberately: `shutdown()` → `awaitTermination` → `shutdownNow()`, or `try`-with-resources.
- For CPU-bound work, give a fixed pool about as many threads as there are cores.
- For work that mostly *blocks*, don't tune a bigger pool. Use the virtual threads from [Section 4](#4-virtual-threads) instead.

The cost is that you're responsible for the pool's lifecycle, and that you have to unwrap `ExecutionException`. The payoff is threads that you use again, tasks that wait in a queue, and exceptions that reach the caller instead of disappearing.

</div>

---

## 2. Atomics and concurrent collections

The [counter race](/synapse/programming-languages/java/advanced/concurrency-the-basics) has a fix that needs no lock: `AtomicInteger`. Its `incrementAndGet()` does the read-modify-write as one single operation. Four threads that use it reach the correct total, without any `synchronized`.

```java run
import java.util.concurrent.atomic.AtomicInteger;

import static java.lang.IO.println;

public class Main {
    static AtomicInteger counter = new AtomicInteger(0);
    public static void main(String[] args) throws InterruptedException {
        Thread[] threads = new Thread[4];
        for (int i = 0; i < 4; i++) {
            threads[i] = new Thread(() -> {
                for (int j = 0; j < 100000; j++) counter.incrementAndGet();
            });
            threads[i].start();
        }
        for (Thread t : threads) t.join();
        println(counter.get());
    }
}
```

**Output:**
```
400000
```

**Analysis.** It's always exactly 400,000. In [the basics lesson](/synapse/programming-languages/java/advanced/concurrency-the-basics), the same work with a plain `int++` gave random totals that were too small. `incrementAndGet()` is atomic, so no two threads can mix inside it, and no update is lost.

No thread blocks, either. The package describes itself as "a small toolkit of classes that support lock-free thread-safe programming on single variables" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/package-summary.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.concurrent.atomic package summary">[3]</abbr></a>.

An `AtomicInteger` holds a value, and updates it with the processor's atomic instructions. So each operation happens completely or not at all. Each one also has the memory effects of a `volatile` read or write <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/AtomicInteger.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.concurrent.atomic.AtomicInteger">[4]</abbr></a>. So it's both atomic *and* visible, without a lock.

**See it in action.** Each single *operation* is atomic, but not a pair of them. `get()` is atomic, and `set()` is atomic, but `counter.set(counter.get() + 1)` isn't. Another thread can change the value between the `get` and the `set`:

```java run
// ⚠️ ANTI-PATTERN — get() and set() are each atomic, but the pair is not.  Do not copy it.
import java.util.concurrent.atomic.AtomicInteger;

import static java.lang.IO.println;

public class Main {
    static AtomicInteger counter = new AtomicInteger(0);

    public static void main(String[] args) throws InterruptedException {
        Thread[] threads = new Thread[4];
        for (int i = 0; i < 4; i++) {
            threads[i] = new Thread(() -> {
                for (int j = 0; j < 100000; j++) counter.set(counter.get() + 1);
            });
            threads[i].start();
        }
        for (Thread t : threads) t.join();
        println(counter.get());
        println("violation: a read and a write, each atomic, are still a race together");
    }
}
```

**Output** *(illustrative — the count changes every run; three runs on JDK 25 printed `217786`, `206284`, `226295`):*
```
217786
violation: a read and a write, each atomic, are still a race together
```

For an update with several steps, use a single atomic method that does the whole thing:

- `compareAndSet(expected, next)` sets the new value only if the current value is still `expected`, and returns whether it did.
- `updateAndGet(f)` applies a function atomically, and tries again if another thread got there first.

```java run
import java.util.concurrent.atomic.AtomicInteger;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        AtomicInteger stock = new AtomicInteger(5);
        println(stock.compareAndSet(5, 4) + " -> " + stock.get());
        println(stock.compareAndSet(5, 3) + " -> " + stock.get());
        println(stock.updateAndGet(n -> n * 10));
    }
}
```

**Output:**
```
true -> 4
false -> 4
40
```

The second `compareAndSet` failed. It expected `5`, but the value was `4`. So it changed nothing, and returned `false`.

The same idea applies to collections. The `HashMap` docs require that a map that several threads change "must be synchronized externally" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashMap.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.HashMap">[5]</abbr></a>. **`ConcurrentHashMap`** is the safe replacement. It has methods that do several steps atomically, such as `merge` and `computeIfAbsent` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.concurrent.ConcurrentHashMap">[6]</abbr></a>.

Here, four threads count words into one shared map:

```java run
import java.util.Map;
import java.util.TreeMap;
import java.util.concurrent.ConcurrentHashMap;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        ConcurrentHashMap<String, Integer> counts = new ConcurrentHashMap<>();
        String[] words = {"red", "blue", "red", "green", "red", "blue"};
        Thread[] threads = new Thread[4];
        for (int i = 0; i < 4; i++) {
            threads[i] = new Thread(() -> {
                for (int j = 0; j < 10000; j++) {
                    for (String w : words) counts.merge(w, 1, Integer::sum);
                }
            });
            threads[i].start();
        }
        for (Thread t : threads) t.join();
        Map<String, Integer> sorted = new TreeMap<>(counts);
        println(sorted);
    }
}
```

**Output:**
```
{blue=80000, green=40000, red=120000}
```

Each `merge` reads the old count and writes the new one in a single atomic step. `red` appears 3 times in `words`, so 4 threads × 10,000 rounds × 3 gives exactly `120000`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use atomics (`AtomicInteger`, `AtomicLong`, `AtomicReference`) for single shared values, and concurrent collections (`ConcurrentHashMap`) for shared maps. Save `synchronized` for critical sections with several steps.

The cost is that atomics make only *individual* operations atomic. For logic with several steps, you need `compareAndSet`, `updateAndGet`, `merge`, or a lock. The payoff is correct results without blocking, for the common case of one shared counter or reference.

</div>

---

## 3. `CompletableFuture`

With a plain `Future`, you can only *block* while you wait for a result. With **`CompletableFuture`**, you can *combine* asynchronous work instead. You describe a pipeline of steps (`supplyAsync` → `thenApply` → …). Each step runs when the one before it completes, and nothing blocks until the very end.

```java run
import java.util.concurrent.CompletableFuture;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws Exception {
        CompletableFuture<Integer> future = CompletableFuture
            .supplyAsync(() -> 21)
            .thenApply(n -> n * 2);
        println(future.get());
    }
}
```

**Output:**
```
42
```

**Analysis.** `supplyAsync(() -> 21)` ran a task on a pool, and produced `21`. That pool is the `ForkJoinPool.commonPool()`, unless you pass in an executor <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletableFuture.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.concurrent.CompletableFuture.supplyAsync(Supplier)">[7]</abbr></a>. `thenApply(n -> n * 2)` added a *next step* that runs once the first one completes, which gave `42`.

The pipeline reads like a [stream](/synapse/programming-languages/java/advanced/functional-java-and-streams), but over *asynchronous* values. Each stage starts when the one before it completes, so nothing blocks until the final `get()`.

It gets more useful when the pipeline splits and joins again:

- `thenCombine` **joins two independent** async results.
- `thenCompose` **chains a dependent** async call. The next call needs the previous result, and returns a `CompletableFuture` itself. `thenCompose` gives you that one, instead of a future inside a future.
- `exceptionally` catches a failure anywhere earlier in the pipeline, and supplies a fallback value.

Here are all three in one pipeline:

```java run
import java.util.concurrent.CompletableFuture;

import static java.lang.IO.println;

public class Main {
    static CompletableFuture<String> fetchUser(int id) {
        return CompletableFuture.supplyAsync(() -> "user-" + id);
    }
    static CompletableFuture<Integer> fetchScore(String label) {
        return CompletableFuture.supplyAsync(() -> label.length() * 10);
    }

    public static void main(String[] args) throws Exception {
        CompletableFuture<String> name = fetchUser(7);
        CompletableFuture<String> plan = CompletableFuture.supplyAsync(() -> "premium");

        CompletableFuture<String> pipeline = name
            .thenCombine(plan, (n, p) -> n + " (" + p + ")")      // join two independent results
            .thenCompose(label -> fetchScore(label)               // chain a dependent async call
                .thenApply(score -> label + " -> score " + score))
            .exceptionally(e -> "fallback: " + e.getCause().getMessage());

        println(pipeline.get());
    }
}
```

**Output:**
```
user-7 (premium) -> score 160
```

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
  A["supplyAsync<br/>fetch user"] --> C["thenCombine<br/>join into label"]
  B["supplyAsync<br/>fetch plan"] --> C
  C --> D["thenCompose<br/>dependent async call"]
  D --> E["thenApply<br/>format result"]
  A -. any failure .-> X["exceptionally<br/>fallback value"]
  C -. any failure .-> X
  D -. any failure .-> X
```

**Analysis.** The two `supplyAsync` calls ran *at the same time*, and neither waited for the other.

- `thenCombine` ran only once both results were ready.
- `thenCompose` then started the score lookup, which *needed* the combined label. `"user-7 (premium)"` is 16 characters, which gives 160.
- The diagram shows which step depends on which. Each step runs as soon as its inputs arrive, and no thread is blocked between stages.

When a stage fails, the error takes the dotted path instead:

```java run
import java.util.concurrent.CompletableFuture;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws Exception {
        CompletableFuture<String> pipeline = CompletableFuture
            .<String>supplyAsync(() -> { throw new IllegalStateException("service down"); })
            .thenApply(s -> s + "!")            // skipped — there is no value to transform
            .exceptionally(e -> "fallback: " + e.getCause().getMessage());

        println(pipeline.get());
    }
}
```

**Output:**
```
fallback: service down
```

The `thenApply` stage never ran. A stage that fails completes the future *exceptionally*. Java then skips the later stages that need a value, and passes the exception along until `exceptionally` turns it back into a value. The handler gets it wrapped in a `CompletionException`, which is why the code calls `getCause()`.

Without the handler, you would get the exception from `get()`, wrapped in `ExecutionException`, as in [Section 1](#1-executorservice-and-future).

A `CompletableFuture` stands for a value that will be ready later, plus the steps that depend on it. `thenApply`, `thenCompose` and `thenCombine` register callbacks that run when it completes. So instead of blocking one thread after another, you describe the dependencies, and the executor runs them. Failures travel the same way as values: every stage completes either *normally* or *exceptionally*.

**See it in action.** Here's the classic mistake: `thenApply` where you meant `thenCompose`. If the function that you apply returns a `CompletableFuture` itself, `thenApply` wraps it again, and you get a future *of a future*:

```java run
import java.util.concurrent.CompletableFuture;

import static java.lang.IO.println;

public class Main {
    static CompletableFuture<Integer> fetchScore(String label) {
        return CompletableFuture.supplyAsync(() -> label.length() * 10);
    }

    public static void main(String[] args) throws Exception {
        CompletableFuture<CompletableFuture<Integer>> nested = CompletableFuture.supplyAsync(() -> "user-7")
            .thenApply(label -> fetchScore(label));
        CompletableFuture<Integer> flat = CompletableFuture.supplyAsync(() -> "user-7")
            .thenCompose(label -> fetchScore(label));
        println("thenApply:   " + nested.get().getClass().getSimpleName());
        println("thenCompose: " + flat.get());
    }
}
```

**Output:**
```
thenApply:   CompletableFuture
thenCompose: 60
```

`nested.get()` returned another future, not a number. If you declare the result as `CompletableFuture<Integer>` but still use `thenApply`, javac refuses:

```java run
import java.util.concurrent.CompletableFuture;

import static java.lang.IO.println;

public class Main {
    static CompletableFuture<Integer> fetchScore(String label) {
        return CompletableFuture.supplyAsync(() -> label.length() * 10);
    }

    public static void main(String[] args) throws Exception {
        CompletableFuture<Integer> score = CompletableFuture.supplyAsync(() -> "user-7")
            .thenApply(label -> fetchScore(label));
        println(score.get());
    }
}
```

**Compiler error:**
```
Main.java:12: error: incompatible types: inference variable U has incompatible bounds
            .thenApply(label -> fetchScore(label));
                      ^
    equality constraints: Integer
    lower bounds: CompletableFuture<Integer>
```

It's the same difference as between [`map` and `flatMap` on streams](/synapse/programming-languages/java/advanced/functional-java-and-streams).

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `CompletableFuture` to combine several asynchronous operations (calling services, joining results) without blocking between them. A plain `Future.get()` is fine for a single result that you need right away. Use `thenCompose` whenever the next step returns a future.

The cost is a larger API, and careful exception handling (`exceptionally`, `handle`). The payoff is pipelines that don't block, and that scale far better than a thread that blocks at every step.

</div>

---

## 4. Virtual threads

A platform thread uses an OS thread, with a large stack: 1024 KB or 2048 KB by default, depending on the platform ([the basics lesson](/synapse/programming-languages/java/advanced/concurrency-the-basics) lists them). So you can have thousands of them, but not millions.

A **virtual thread**, final since JDK 21 <a href="https://openjdk.org/jeps/444" target="_blank" rel="noopener noreferrer"><abbr title="JEP 444: Virtual Threads (JDK 21)">[8]</abbr></a>, is different. The JVM schedules it onto a small pool of OS threads, called its **carriers**. Whenever it blocks, it *unmounts* from its carrier (it lets go of it). So blocking is nearly free, and you can run **millions** of virtual threads.

Here, 10,000 of them each sleep for 10 ms:

```java run
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        AtomicInteger done = new AtomicInteger(0);
        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < 10000; i++) {
                executor.submit(() -> {
                    try { Thread.sleep(10); } catch (InterruptedException e) {}
                    done.incrementAndGet();
                });
            }
        }
        println("completed: " + done.get());
    }
}
```

**Output** *(completed near-instantly — on JDK 25 the whole process, JVM start-up included, took 0.09 s):*
```
completed: 10000
```

**Analysis.** Ten thousand threads each blocked for 10 ms, and all of them finished. The whole program took a fraction of a second.

- Virtual threads make the blocking `Thread.sleep` cheap. Each one unmounts from its carrier while it sleeps, so a few OS threads can serve all 10,000.
- `newVirtualThreadPerTaskExecutor()` gives each task its own virtual thread, and `close()`, which `try`-with-resources calls, waits for all of them.
- With platform threads, the same work would need 10,000 OS threads, or a pool that runs them in batches.

Those batches cost real time. Here are the same 10,000 sleeps, timed inside the program, on virtual threads and then on a pool of 100 platform threads:

```java run
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

import static java.lang.IO.println;

public class Main {
    static long run(ExecutorService ex) {
        AtomicInteger done = new AtomicInteger();
        long t0 = System.nanoTime();
        try (ex) {
            for (int i = 0; i < 10000; i++) ex.submit(() -> {
                try { Thread.sleep(10); } catch (InterruptedException e) {}
                done.incrementAndGet();
            });
        }
        return (System.nanoTime() - t0) / 1_000_000;
    }
    public static void main(String[] args) {
        println("virtual:        " + run(Executors.newVirtualThreadPerTaskExecutor()) + " ms");
        println("100 platform:   " + run(Executors.newFixedThreadPool(100)) + " ms");
    }
}
```

**Output** *(illustrative — timings vary per machine; three runs on a 10-core machine printed 64/1390, 61/1369 and 64/1388 ms):*
```
virtual:        64 ms
100 platform:   1390 ms
```

100 platform threads run the sleeps in batches of 100, and 100 batches × 10 ms is at least 1 second. The virtual threads all slept at once.

A virtual thread is still a `Thread`. `Thread.ofVirtual()` builds one, and `isVirtual()` tells you which type you have. But one difference can surprise you: "Virtual threads are daemon threads" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.Thread, &quot;Virtual threads&quot;">[9]</abbr></a>, so they don't keep the JVM alive. Always `join` them, or close their executor:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Thread vt = Thread.ofVirtual().name("vt-1").unstarted(() ->
            println("inside: isVirtual=" + Thread.currentThread().isVirtual()));
        Thread pt = new Thread(() -> {});
        println("vt-1: isVirtual=" + vt.isVirtual() + " isDaemon=" + vt.isDaemon());
        println("platform: isVirtual=" + pt.isVirtual() + " isDaemon=" + pt.isDaemon());
        vt.start();
        vt.join();
    }
}
```

**Output:**
```
vt-1: isVirtual=true isDaemon=true
platform: isVirtual=false isDaemon=false
inside: isVirtual=true
```

Sometimes a virtual thread can't unmount. Then it's **pinned** to its carrier. If it blocks while it's pinned, it keeps that OS thread for the whole wait. So without any warning, you lose the scalability that you wanted.

In JDK 21, the common cause was `synchronized`. A virtual thread was pinned "when it executes code inside a `synchronized` block or method" <a href="https://openjdk.org/jeps/444" target="_blank" rel="noopener noreferrer"><abbr title="JEP 444: Virtual Threads, &quot;Pinning&quot;">[8]</abbr></a>. JDK 24 changed how monitors work inside the JVM, so a virtual thread that blocks inside `synchronized` now unmounts like any other <a href="https://openjdk.org/jeps/491" target="_blank" rel="noopener noreferrer"><abbr title="JEP 491: Synchronize Virtual Threads without Pinning (JDK 24)">[10]</abbr></a>.

This program shows the difference. It limits the JVM to **one** carrier thread, and then runs 100 virtual threads that each sleep for 50 ms while they hold a monitor:

```java run
import java.util.concurrent.Executors;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        // one carrier thread, so a pinned virtual thread blocks everyone else
        System.setProperty("jdk.virtualThreadScheduler.parallelism", "1");

        long start = System.nanoTime();
        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < 100; i++) {
                Object lock = new Object();
                executor.submit(() -> {
                    synchronized (lock) {           // holding a monitor...
                        try { Thread.sleep(50); }   // ...while blocking
                        catch (InterruptedException e) {}
                    }
                });
            }
        }
        long ms = (System.nanoTime() - start) / 1_000_000;
        println("100 sleeps of 50 ms on 1 carrier");
        println("overlapped (under 1 s): " + (ms < 1000));
    }
}
```

**Output:**
```
100 sleeps of 50 ms on 1 carrier
overlapped (under 1 s): true
```

On JDK 25, each virtual thread unmounted while it slept, even inside `synchronized`. So the 100 sleeps overlapped on the single carrier.

We ran the same program on JDK 21, and it printed `overlapped (under 1 s): false`. There, each thread stayed pinned for its whole sleep. So the sleeps ran one after another, and the run took about 5.4 s.

Pinning hasn't gone away completely. A virtual thread is still pinned when it blocks inside native code that calls back into Java, and in a few cases while Java loads and initializes classes <a href="https://openjdk.org/jeps/491" target="_blank" rel="noopener noreferrer"><abbr title="JEP 491: Synchronize Virtual Threads without Pinning (JDK 24)">[10]</abbr></a>.

These cases are rare in application code. To find them, record a JDK Flight Recorder (JFR) session, and look for `jdk.VirtualThreadPinned` events. The JDK 21 flag `-Djdk.tracePinnedThreads` no longer does anything.

A virtual thread uses a carrier only while it runs code. When it blocks (on I/O, `sleep`, or a lock), the JVM *unmounts* it, and another virtual thread can use the carrier. So what waits is a cheap object, not an expensive OS thread, and memory limits the number of threads, not the OS.

A native frame (a call into native code) on the stack prevents the unmount. On JDK 21, so did a monitor that the thread held.

**See it in action.** Virtual threads speed up **I/O-bound** and other blocking work, where each thread spends most of its time waiting. They don't speed up **CPU-bound** work, because a million threads that only compute still share the same few cores.

Pinning is the second problem. If your code runs on JDK 21, a library that blocks inside `synchronized` can leave you with a few pinned carriers, instead of your million threads. Nothing warns you.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use virtual threads (one per task, with `newVirtualThreadPerTaskExecutor`) when a lot of tasks *block* at the same time. Examples are servers that handle thousands of requests, or code that makes many I/O calls at once. Write simple blocking code instead of chains of callbacks.

The cost is that they don't help with CPU-bound work. Also, on JDK 21, blocking inside a monitor pins the carrier (there, use a `ReentrantLock` around blocking calls).

The payoff is large. You write blocking code with one thread per request, and it scales to millions of concurrent tasks on a few cores.

</div>

**Scoped values: context without parameters.** Code that handles a request often needs some context, such as the current user, deep inside the methods that it calls. It's noisy to pass that as a parameter through every method.

A **scoped value**, final since JDK 25, binds a value for the duration of one call <a href="https://openjdk.org/jeps/506" target="_blank" rel="noopener noreferrer"><abbr title="JEP 506: Scoped Values (JDK 25)">[12]</abbr></a>. Every method that this call reaches can read it, and nothing outside it can:

```java run
import static java.lang.IO.println;

public class Main {
    static final ScopedValue<String> USER = ScopedValue.newInstance();

    static void handleRequest(String action) {
        audit(action);                       // no user parameter anywhere
    }

    static void audit(String action) {
        println(USER.get() + " did: " + action);
    }

    public static void main(String[] args) {
        ScopedValue.where(USER, "alice").run(() -> handleRequest("read report"));
        ScopedValue.where(USER, "bob").run(() -> handleRequest("delete report"));
        println("after run, bound: " + USER.isBound());
        audit("sneak in");
    }
}
```

**Output** *(prints three lines, then a thrown exception):*
```
alice did: read report
bob did: delete report
after run, bound: false
Exception in thread "main" java.util.NoSuchElementException: ScopedValue not bound
```

`where(USER, "alice").run(…)` bound `USER` only while `run` was executing. `audit` read it with `get()`, two calls deep, without a parameter.

Once `run` returned, the binding was gone, so the last `audit` call threw. The binding also can't change. Code inside `run` can read `USER`, but it can't change it for its caller. That's why it's safe to share a scoped value with millions of virtual threads.

**Structured concurrency.** There's one more thing to know, because you'll meet it in code review. `StructuredTaskScope` is still a *preview* API in JDK 25 <a href="https://openjdk.org/jeps/505" target="_blank" rel="noopener noreferrer"><abbr title="JEP 505: Structured Concurrency (Fifth Preview) (JDK 25)">[11]</abbr></a>. It needs `--enable-preview`, so this block has no Run button here. A scope owns the subtasks that it starts, in the way that a `try` block owns a resource:

```java
// requires: --enable-preview (a preview API in JDK 25), and fetchUser/fetchScore from your code
import static java.lang.IO.println;

try (var scope = StructuredTaskScope.open()) {
    var user  = scope.fork(() -> fetchUser());     // both run concurrently,
    var score = scope.fork(() -> fetchScore());    // on virtual threads
    scope.join();                                  // wait; throws if either failed
    println(user.get() + ": " + score.get());
}
```

We ran this with a `fetchUser` that returned `"alice"` and a `fetchScore` that returned `42`, and it printed `alice: 42`. When `fetchScore` threw an `IllegalStateException` instead, `join()` cancelled the other subtask, and threw a `StructuredTaskScope.FailedException` that wrapped it.

The concurrent tasks start together and end together, and no thread is left running by accident. The API has changed between previews. In JDK 21, you used `new StructuredTaskScope.ShutdownOnFailure()` and `throwIfFailed()`, so code for one preview may not compile on another. Learn to recognize the pattern, even before the API is final.

---

## 5. Mental-model summary

| Principle | Consequence |
|---|---|
| An `ExecutorService` pools threads; `submit` returns a `Future` | Reuse threads, queue tasks, retrieve results; `get()` re-throws task exceptions wrapped in `ExecutionException` |
| A `Callable` returns a value and may throw checked exceptions; a `Runnable` does neither | `submit(runnable).get()` is `null`; `Thread.sleep` in a `Runnable` needs a `try` |
| Executor shutdown is three methods: `shutdown` / `awaitTermination` / `shutdownNow` | Close intake, wait with a deadline, then escalate; `close()` calls `shutdown`, then waits with no deadline |
| `AtomicInteger` makes a single update atomic, without a lock | Fixes the counter race; `set(get() + 1)` still races; use `compareAndSet`/`updateAndGet` |
| `ConcurrentHashMap` is the shared map; `merge` is one atomic step | A shared `HashMap` must be synchronized externally |
| `CompletableFuture` composes async steps without blocking | `thenCompose` for a step that returns a future; `thenApply` nests it |
| A virtual thread unmounts when it blocks | Blocking is cheap — run millions; ideal for I/O-bound concurrency |
| Virtual threads are daemon threads | `join` them or close their executor, or the JVM may exit first |
| Since JDK 24, `synchronized` no longer pins; native frames still do | On JDK 21, use `ReentrantLock` around blocking calls; find pins with JFR's `jdk.VirtualThreadPinned` |
| A scoped value is bound for one call, and read-only inside it | Pass context without parameters; `get()` outside the binding throws |
| Virtual threads don't speed CPU-bound work | They scale *waiting*, not computation; cores still bound throughput |

## 6. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| The program won't exit after submitting tasks | the executor was never shut down; its threads keep the JVM alive | `shutdown()`, or `try`-with-resources |
| A submitted task's exception "disappeared" | it is stored in the `Future` | `get()` throws `ExecutionException`; unwrap with `getCause()` |
| `unreported exception InterruptedException` inside a task lambda | the lambda is a `Runnable`, which cannot throw checked exceptions | return a value so it is a `Callable`, or catch the exception |
| An atomic counter is still wrong | two atomic calls combined (`set(get() + 1)`) | `incrementAndGet`, `updateAndGet`, `compareAndSet`, or a lock |
| A shared `HashMap` corrupted under threads | `HashMap` is not thread-safe | `ConcurrentHashMap`, with `merge`/`computeIfAbsent` |
| `thenApply` gave a `CompletableFuture<CompletableFuture<…>>`, or `inference variable U has incompatible bounds` | the function itself returns a future | `thenCompose` |
| Virtual threads didn't speed up CPU-bound work | they scale blocking, not computation | a fixed pool sized to the cores |
| Virtual threads scaled worse than promised | on JDK 21, something blocks inside `synchronized` and pins its carrier; on JDK 24+, a native frame does | find it with JFR's `jdk.VirtualThreadPinned` event; on JDK 21, use `ReentrantLock`, or move the blocking call out |
| `NoSuchElementException: ScopedValue not bound` | `get()` ran outside any `where(…).run(…)` | read it only inside the call that binds it, or check `isBound()` |
| A virtual thread's output never appears | virtual threads are daemons; the JVM exited first | `join()` it, or close its executor |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "What does f.get() return after the task runs?", "input": "Future<?> f = pool.submit(() -> System.out.println(\"hi\"));", "lang": "java", "options": ["\"hi\"", "null", "It does not compile: a Runnable has no result"], "answer": "null"}
```

```quiz
{"prompt": "An executor's shutdown() has returned, and the queued tasks are still running. What does isTerminated() report now?", "options": ["false: shutdown() only closes intake; it does not wait", "true: shutdown() waits for the tasks", "It throws IllegalStateException"], "answer": "false: shutdown() only closes intake; it does not wait"}
```

```quiz
{"prompt": "Four threads each run counter.set(counter.get() + 1) 100,000 times on one AtomicInteger. What is printed?", "options": ["Always 400000, because AtomicInteger is thread-safe", "A number usually below 400000, different each run", "It does not compile"], "answer": "A number usually below 400000, different each run"}
```

```quiz
{"prompt": "fetchScore(label) returns CompletableFuture<Integer>. Which call gives a CompletableFuture<Integer> from a CompletableFuture<String>?", "options": ["thenApply(label -> fetchScore(label))", "thenCombine(label -> fetchScore(label))", "thenCompose(label -> fetchScore(label))"], "answer": "thenCompose(label -> fetchScore(label))"}
```

```quiz
{"prompt": "10,000 virtual threads each compute a large prime, with no blocking, on an 8-core machine. Compared with a pool of 8 platform threads, the virtual threads are…", "options": ["about 1,000 times faster", "no faster: the work is CPU-bound, and there are still 8 cores", "slower, because every virtual thread is pinned"], "answer": "no faster: the work is CPU-bound, and there are still 8 cores"}
```

---

## 📚 Sources

1. `java.util.concurrent.ExecutorService` and `Future`, Java SE 25 API (`shutdown`, `shutdownNow`, `awaitTermination`; `close()` since 19) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ExecutorService.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ExecutorService.html</a>
2. `java.util.concurrent.Callable`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Callable.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Callable.html</a>
3. `java.util.concurrent.atomic` package summary, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/package-summary.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/package-summary.html</a>
4. `java.util.concurrent.atomic.AtomicInteger`, Java SE 25 API (memory effects as `VarHandle.getVolatile`/`setVolatile`; `compareAndSet`; `updateAndGet`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/AtomicInteger.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/AtomicInteger.html</a>
5. `java.util.HashMap`, Java SE 25 API ("it must be synchronized externally") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashMap.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashMap.html</a>
6. `java.util.concurrent.ConcurrentHashMap`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html</a>
7. `java.util.concurrent.CompletableFuture`, Java SE 25 API (`supplyAsync` runs in `ForkJoinPool.commonPool()`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletableFuture.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletableFuture.html</a>
8. JEP 444: Virtual Threads (JDK 21; "Pinning") — <a href="https://openjdk.org/jeps/444" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/444</a>
9. `java.lang.Thread`, Java SE 25 API ("Virtual threads are daemon threads") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html</a>
10. JEP 491: Synchronize Virtual Threads without Pinning (JDK 24; the remaining pinning cases; `jdk.VirtualThreadPinned`; `jdk.tracePinnedThreads` "is no longer needed") — <a href="https://openjdk.org/jeps/491" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/491</a>
11. JEP 505: Structured Concurrency (Fifth Preview) (JDK 25; `StructuredTaskScope.open()`) — <a href="https://openjdk.org/jeps/505" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/505</a>
12. JEP 506: Scoped Values (JDK 25) — <a href="https://openjdk.org/jeps/506" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/506</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. You submit `() -> "a".repeat(3)` and `() -> 2 + 2` to a pool, and print each `Future.get()`. Predict the two lines.
2. Each of 5 threads increments one `AtomicInteger` 100,000 times. Predict whether it prints exactly `500000`, and explain why.
3. 100,000 virtual threads that each do `Thread.sleep(100)` finish in under a second, not in 100,000 × 100 ms. Explain why, in terms of mounting and unmounting. Then explain why 100,000 platform threads couldn't.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. Two `Future`s from a pool**

The two tasks return `aaa` and `4`. Each `get()` blocks until its task finishes, and then returns the task's result.

```java run
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws Exception {
        try (ExecutorService pool = Executors.newFixedThreadPool(2)) {
            println(pool.submit(() -> "a".repeat(3)).get());
            println(pool.submit(() -> 2 + 2).get());
        }
    }
}
```

**Output:**
```
aaa
4
```

**2. Five threads on an `AtomicInteger`**

Yes, exactly `500000`, every run. `incrementAndGet()` is one atomic read-modify-write, so no two threads can read the same value, and no update is lost.

```java run
import java.util.concurrent.atomic.AtomicInteger;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws Exception {
        AtomicInteger counter = new AtomicInteger();
        Thread[] threads = new Thread[5];
        for (int i = 0; i < 5; i++) {
            threads[i] = new Thread(() -> {
                for (int j = 0; j < 100000; j++) counter.incrementAndGet();
            });
            threads[i].start();
        }
        for (Thread t : threads) t.join();
        println(counter.get());
    }
}
```

**Output:**
```
500000
```

**3. 100,000 sleeping virtual threads**

In three runs on JDK 25, 100,000 virtual threads that each slept for 100 ms finished in 659–703 ms, not in 100,000 × 100 ms.

- A virtual thread **unmounts** from its carrier thread while it sleeps, so the carrier is free to run another virtual thread.
- So all the sleeps overlap, on a few carriers. The rest of the time goes into creating and scheduling 100,000 threads.
- 100,000 platform threads would each need an OS thread, with its own large stack.

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
