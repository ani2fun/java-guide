---
title: "Concurrency: the Basics"
summary: A thread runs code concurrently. Share mutable state across threads without coordination, and you get race conditions: lost updates and stale reads that are silent and nondeterministic. Covers start() vs run(), the six thread states, synchronized methods and blocks on one consistent lock, and the Java Memory Model's happens-before rule, which makes one thread's writes visible to another. Every behavior is shown with verified output, including a real race captured across runs.
prereqs: []
---

# Concurrency: the Basics — Threads and Shared State

A **thread** is an independent path of execution. With several of them, your program can do things *at the same time*, and on a machine with several cores, they do run in parallel. That's powerful, and it's also dangerous.

- As soon as two threads touch the same mutable data without coordination, you get a **race condition**. Their steps mix, one update overwrites another, and one thread may not even *see* what another one wrote.
- These bugs are silent, and they don't happen on every run. They often pass every test, and then fail in production.
- The fix is coordination. **`synchronized`** lets only one thread at a time run a critical section (**mutual exclusion**). Through the happens-before rule of the **Java Memory Model**, it also makes one thread's writes visible to the next.

This lesson covers the basics. Next comes [coordination between threads](/synapse/programming-languages/java/advanced/concurrency-coordination) (waiting, multiple locks, the synchronizers). After that come the [higher-level tools](/synapse/programming-languages/java/advanced/concurrency-high-level-and-virtual-threads) and [the memory model in depth](/synapse/programming-languages/java/advanced/the-java-memory-model-and-performance).

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- A **thread** runs code at the same time as other threads, and in parallel on several cores.
- If threads share mutable state without coordination, you get a **race condition**, which is silent and changes from run to run.
- **`synchronized`** gives you mutual exclusion. Through **happens-before**, it *also* makes one thread's writes visible to another.

</div>

This lesson combines [shared references](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model), [lambdas as `Runnable`s](/synapse/programming-languages/java/robust-oop/nested-and-anonymous-classes-and-lambdas), and the [parallel-stream race](/synapse/programming-languages/java/advanced/functional-java-and-streams) from the last lesson. You can't predict how threads are scheduled, so some outputs below change from run to run. Those are **labeled illustrative**, and each one shows a single real captured run.

**You'll be able to:** start a thread and wait for it, and predict what `run()` does instead of `start()`; name a thread's state from what it's doing, and trace its lifecycle; explain why an unsynchronized `counter++` from several threads loses updates; fix the race with `synchronized` on one shared lock, and predict what happens with a lock per thread; name the happens-before edges that make one thread's write visible to another.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [Threads and `Runnable`](#1-threads-and-runnable)
2. [The six thread states](#2-the-six-thread-states)
3. [Race conditions](#3-race-conditions)
4. [`synchronized`](#4-synchronized)
5. [The Java Memory Model and happens-before](#5-the-java-memory-model-and-happens-before)
6. [Mental-model summary](#6-mental-model-summary)
7. [Gotcha checklist](#7-gotcha-checklist)
8. [Check yourself](#-check-yourself)
9. [Sources](#-sources)

---

## 1. Threads and `Runnable`

Before the API, let's look at what a thread is. Your program runs inside a **process**. The operating system (OS) gives it a private memory space and at least one **thread**.

- A thread is the unit that the OS *schedules*. It's a call stack plus a saved position in the code.
- The OS can pause and resume a thread at any moment, without asking. That's called **preemptive** scheduling.
- The default size of the stack depends on the platform. The `java` docs list 1024 KB for Linux/x64 and 2048 KB for macOS/Aarch64 <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html" target="_blank" rel="noopener noreferrer"><abbr title="The java command, JDK 25 documentation, -Xss">[1]</abbr></a>.
- A Java `Thread` created with `new Thread(…)` is a **platform thread**, "typically mapped 1:1 to kernel threads scheduled by the operating system" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.Thread, &quot;Platform threads&quot;">[2]</abbr></a>.

So two Java threads on two cores do run at the same instant. Everything in this lesson follows from one fact. The JVM's heap "is shared among all Java Virtual Machine threads", while each thread has "a private Java Virtual Machine stack" <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Virtual Machine Specification, Java SE 25, Section 2.5.2 and Section 2.5.3">[3]</abbr></a>. In short, stacks are separate, and objects are shared.

You can see this for yourself. There's one process id, and several thread ids:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        println("main   -> pid=" + ProcessHandle.current().pid()
                + " threadId=" + Thread.currentThread().threadId());
        Thread t = new Thread(() -> println("worker -> pid=" + ProcessHandle.current().pid()
                + " threadId=" + Thread.currentThread().threadId()), "worker-1");
        t.start();
        t.join();
    }
}
```

**Output** *(illustrative — the pid and thread ids vary per run; this is one real run):*
```
main   -> pid=82858 threadId=1
worker -> pid=82858 threadId=20
```

**Analysis.** The `pid` is the same, and the `threadId`s are different. Both threads live inside one process, so they see the same heap: the same objects, and the same `static` fields.

The worker isn't a copy of your program. It's a second path of execution *through the same memory*. Because of that shared heap, it costs nothing to pass data between threads, but it's dangerous to *change* shared data.

Now for the API. A `Thread` runs a `Runnable`, which is a functional interface, so you can write it as a lambda. `start()` launches it alongside the caller, and `join()` waits for it to finish.

`main` declares `throws InterruptedException` because `join()` can throw that checked exception. It does so if another thread *interrupts* the waiting thread, which is a polite request to stop <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.Thread.join() and interrupt()">[2]</abbr></a>. You'll see one in [Section 2](#2-the-six-thread-states).

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Runnable task = () -> println("worker thread: " + Thread.currentThread().getName());
        Thread t = new Thread(task, "worker-1");
        t.start();
        t.join();
        println("main thread: " + Thread.currentThread().getName());
    }
}
```

**Output:**
```
worker thread: worker-1
main thread: main
```

**Analysis.** `t.start()` ran `task` on a new thread named `worker-1`. `t.join()` made `main` wait until that thread finished, so the two lines printed in a fixed order. Without `join`, `main` could print first, and you could see the lines in either order.

`start()` asks the JVM to schedule a new thread that runs the `run()` method of the `Runnable`. The scheduler decides when each thread runs, and can switch between them at any time. So *nothing guarantees the order between threads*, unless you coordinate them, for example with `join`.

**See it in action.** `start()` and `run()` are different methods. `t.run()` is only an ordinary method call on the *current* thread. It creates no new thread, and nothing runs at the same time.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Runnable task = () -> println("running on: " + Thread.currentThread().getName());
        Thread t = new Thread(task, "worker-1");
        t.run();
        println("after run(), state = " + t.getState());
    }
}
```

**Output:**
```
running on: main
after run(), state = NEW
```

The task ran on `main`, and the `Thread` object is still `NEW`, because it never started. The code "works", but one step after another. So you may not notice the mistake until you need the two tasks to run at the same time.

**Watch out: starting a thread twice.** "A thread can be started at most once" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.Thread.start()">[2]</abbr></a>. Once a thread finishes, you can't restart it:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Thread t = new Thread(() -> println("worker ran"));
        t.start();
        t.join();
        t.start();
    }
}
```

**Output** *(prints `worker ran`, then a thrown exception):*
```
worker ran
Exception in thread "main" java.lang.IllegalThreadStateException
```

To run the task again, create a new `Thread`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Create threads with a `Runnable`, `start()` each one exactly once, and use `join()` to wait for them.

The cost is that you now have to coordinate the threads. If you don't, nothing defines their order, or what each one sees of the others' writes. The payoff is that work can run in parallel.

In practice, you'll rarely manage raw `Thread`s, because the [executors](/synapse/programming-languages/java/advanced/concurrency-high-level-and-virtual-threads) do it better. But they're all built on the model that you see here.

</div>

---

## 2. The six thread states

At any moment, a thread is in exactly one of six states. They're the constants of the enum `Thread.State` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.State.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.Thread.State">[4]</abbr></a>:

| State | The thread is… |
|---|---|
| `NEW` | created, not yet started |
| `RUNNABLE` | running, or ready to run when the scheduler picks it |
| `BLOCKED` | waiting to acquire a lock, to enter a `synchronized` block or method ([Section 4](#4-synchronized)) |
| `WAITING` | waiting with no time limit, for example inside `join()` |
| `TIMED_WAITING` | waiting with a time limit, for example inside `Thread.sleep(ms)` |
| `TERMINATED` | finished: `run()` returned or threw |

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
stateDiagram-v2
  [*] --> NEW: new Thread()
  NEW --> RUNNABLE: start()
  RUNNABLE --> BLOCKED: wants a lock another thread holds
  BLOCKED --> RUNNABLE: lock acquired
  RUNNABLE --> WAITING: join() / wait()
  WAITING --> RUNNABLE: joined thread ends
  WAITING --> BLOCKED: notified, must re-acquire the lock
  RUNNABLE --> TIMED_WAITING: sleep(ms) / join(ms)
  TIMED_WAITING --> RUNNABLE: time up / interrupted
  RUNNABLE --> TERMINATED: run() returns
  TERMINATED --> [*]
```

`Thread.sleep(ms)` pauses the current thread for that many milliseconds. The [next lesson](/synapse/programming-languages/java/advanced/concurrency-coordination) covers `wait()` and how to wake a waiting thread. Note that a thread that wakes from `wait()` goes to `BLOCKED`, not `RUNNABLE`, because it must get the lock back first <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.State.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.Thread.State.BLOCKED">[4]</abbr></a>.

`t.getState()` reports a thread's state. The program below puts a thread into each state and prints it. Each `while` loop waits until the other thread has reached the state that we want. `Thread.onSpinWait()` is a hint to the JVM that the loop is only waiting.

```java run
import static java.lang.IO.println;

public class Main {
    static final Object lock = new Object();

    public static void main(String[] args) throws InterruptedException {
        Thread sleeper = new Thread(() -> {
            try {
                Thread.sleep(60_000);
            } catch (InterruptedException e) {
                println("sleeper interrupted");
            }
        });
        println("before start:     " + sleeper.getState());
        sleeper.start();
        while (sleeper.getState() != Thread.State.TIMED_WAITING) Thread.onSpinWait();
        println("while sleeping:   " + sleeper.getState());
        println("main itself:      " + Thread.currentThread().getState());

        Thread blocked = new Thread(() -> { synchronized (lock) { } });
        Thread joiner = new Thread(() -> {
            try { sleeper.join(); } catch (InterruptedException e) { }
        });
        synchronized (lock) {
            blocked.start();
            while (blocked.getState() != Thread.State.BLOCKED) Thread.onSpinWait();
            println("waiting for lock: " + blocked.getState());
        }
        joiner.start();
        while (joiner.getState() != Thread.State.WAITING) Thread.onSpinWait();
        println("inside join():    " + joiner.getState());

        sleeper.interrupt();
        sleeper.join();
        joiner.join();
        blocked.join();
        println("after it ends:    " + sleeper.getState());
    }
}
```

**Output:**
```
before start:     NEW
while sleeping:   TIMED_WAITING
main itself:      RUNNABLE
waiting for lock: BLOCKED
inside join():    WAITING
sleeper interrupted
after it ends:    TERMINATED
```

**Analysis.** Each line shows one state:

- `sleeper` was `NEW` until `start()`, and then `TIMED_WAITING` inside a `sleep` of 60 seconds.
- `main` asked about itself while it was running, so it saw `RUNNABLE`.
- `blocked` tried to enter `synchronized (lock)` while `main` held that lock, so it was `BLOCKED`.
- `joiner` waited in `sleeper.join()`, which has no time limit, so it was `WAITING`.
- `sleeper.interrupt()` ended the sleep early. `sleep` threw `InterruptedException`, the catch printed its line, and `run()` returned. After that, `sleeper` was `TERMINATED`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** When a program hangs, check the state of each thread. `BLOCKED` means that it's waiting for a lock that another thread holds. `WAITING` means that it's waiting for another thread to act.

The cost is that a state is only a snapshot, and it may change right after you read it. That's why the program above waits in a loop for each state, instead of reading it once. The payoff is that you have exact words for "stuck". You'll need them for the deadlocks in the next lesson.

</div>

---

## 3. Race conditions

When several threads update the same shared variable without coordination, their steps mix, and updates get lost. Here, four threads each add one to a shared `counter` 100,000 times. The correct total is 400,000.

```java run
import static java.lang.IO.println;

public class Main {
    static int counter = 0;
    public static void main(String[] args) throws InterruptedException {
        Thread[] threads = new Thread[4];
        for (int i = 0; i < 4; i++) {
            threads[i] = new Thread(() -> {
                for (int j = 0; j < 100000; j++) counter++;
            });
            threads[i].start();
        }
        for (Thread t : threads) t.join();
        println(counter);
    }
}
```

**Output** *(illustrative — the value is wrong and **changes every run**; four runs on JDK 25 printed `142847`, `181377`, `174854`, `128340`):*
```
142847
```

Here's a single lost update, step by step. The run above lost more than 250,000 updates in this way:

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
sequenceDiagram
  participant A as Thread A
  participant C as counter (shared)
  participant B as Thread B
  Note over C: counter = 5
  A->>C: read counter
  C-->>A: 5
  B->>C: read counter
  C-->>B: 5
  A->>A: compute 5 + 1
  B->>B: compute 5 + 1
  A->>C: write 6
  B->>C: write 6 (overwrites A's write)
  Note over A,B: two increments, one effect — counter ends at 6, not 7
```

**Analysis.** The result is far below 400,000, and it's different on each run. The cause is that `counter++` is *not atomic* (not one single step). It's three steps: read `counter`, add one, and write it back.

- The diagram shows one collision. Both threads read `5` before either one writes, and both compute `6`. Then B's write overwrites A's.
- The scheduler can pause a thread *between any two of those steps*. That's exactly what preemptive scheduling ([Section 1](#1-threads-and-runnable)) means.
- Out of 400,000 increments, most were lost. Yet nothing threw. The program "succeeded", and printed a wrong number.

`counter++` is a read-modify-write. With no coordination, the steps of different threads can mix in any order. When one thread's write is overwritten by another thread that read the old value, that's called a **lost update**. The same lack of coordination can also cause a **stale read**, where a thread doesn't see another thread's recent write at all ([Section 5](#5-the-java-memory-model-and-happens-before)).

**See it in action.** Those changing outputs below 400,000 are the race itself. It's the [parallel-stream data race](/synapse/programming-languages/java/advanced/functional-java-and-streams) from the last lesson, now with raw threads. It's also why "it passed in testing" means little for concurrent code. A race might show up once in a thousand runs, and then all the time under production load.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Treat *any* unsynchronized access to shared mutable state from several threads as a bug, even if it seems to work.

The cost is that you have to be suspicious of all shared state. The payoff is that you avoid the hardest type of bug, where data goes wrong at random and your tests don't notice. The next section shows you how to coordinate the threads.

</div>

---

## 4. `synchronized`

`synchronized` turns a method or block into a **critical section**. Only one thread at a time can hold its lock and run it. If you put the increment in a `synchronized` method, the updates happen one after another, and the race disappears.

```java run
import static java.lang.IO.println;

public class Main {
    static int counter = 0;
    static synchronized void increment() { counter++; }

    public static void main(String[] args) throws InterruptedException {
        Thread[] threads = new Thread[4];
        for (int i = 0; i < 4; i++) {
            threads[i] = new Thread(() -> {
                for (int j = 0; j < 100000; j++) increment();
            });
            threads[i].start();
        }
        for (Thread t : threads) t.join();
        println(counter);
    }
}
```

**Output:**
```
400000
```

**Analysis.** Now the total is **always** exactly 400,000, run after run. `synchronized` lets only one thread run `increment()` at a time, so each read-modify-write completes before the next one begins. No two threads mix inside it, so no update is lost. One keyword turned random wrong answers into a result that's correct every time.

"Each object in Java is associated with a monitor, which a thread can lock or unlock. Only one thread at a time may hold a lock on a monitor" <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 17.1">[5]</abbr></a>. A monitor is also called an object's intrinsic **lock**.

- A `synchronized` method locks a monitor when it starts, and unlocks it when it ends. A `static` method uses the monitor of its class's `Class` object, while an instance method uses `this` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.3.6" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.4.3.6">[6]</abbr></a>.
- A `synchronized (obj) { … }` **block** locks the monitor of the object that you name <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.19" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.19">[7]</abbr></a>.
- If a second thread tries to lock a monitor that another thread holds, it's `BLOCKED` ([Section 2](#2-the-six-thread-states)) until the monitor is free.

The block form, with one shared lock object, is as correct as the method:

```java run
import static java.lang.IO.println;

public class Main {
    static int counter = 0;
    static final Object lock = new Object();

    public static void main(String[] args) throws InterruptedException {
        Thread[] threads = new Thread[4];
        for (int i = 0; i < 4; i++) {
            threads[i] = new Thread(() -> {
                for (int j = 0; j < 100000; j++) {
                    synchronized (lock) { counter++; }
                }
            });
            threads[i].start();
        }
        for (Thread t : threads) t.join();
        println(counter);
    }
}
```

**Output:**
```
400000
```

**See it in action: a lock per thread.** `synchronized` excludes only threads that lock the *same* monitor. If you give each thread its own lock object, each thread excludes only itself:

```java run
// ⚠️ ANTI-PATTERN — each thread locks its own object, so nothing is excluded.  Do not copy it.
import static java.lang.IO.println;

public class Main {
    static int counter = 0;

    public static void main(String[] args) throws InterruptedException {
        Thread[] threads = new Thread[4];
        for (int i = 0; i < 4; i++) {
            Object myLock = new Object();
            threads[i] = new Thread(() -> {
                for (int j = 0; j < 100000; j++) {
                    synchronized (myLock) { counter++; }
                }
            });
            threads[i].start();
        }
        for (Thread t : threads) t.join();
        println(counter);
        println("violation: four locks guard one counter, so updates are still lost");
    }
}
```

**Output** *(illustrative — the count changes every run; three runs on JDK 25 printed `157614`, `157749`, `162158`):*
```
157614
violation: four locks guard one counter, so updates are still lost
```

The code *looks* synchronized, yet it still loses updates. Every single access must use a lock, and it must be the same lock every time. One write without the lock, or with the wrong one, brings the race back.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Protect every read and write of shared mutable state with synchronization on *one consistent* lock. Use a `synchronized` method or block, or one of the [higher-level tools](/synapse/programming-languages/java/advanced/concurrency-high-level-and-virtual-threads).

The cost is that threads wait in line at the lock, so less work runs in parallel. If you hold several locks carelessly, you also risk deadlock, which the next lesson covers. The payoff is correct data: each critical section runs as one unit.

</div>

---

## 5. The Java Memory Model and happens-before

`synchronized` did two jobs: mutual exclusion *and* **visibility**. The **Java Memory Model** (JMM) defines when one thread is guaranteed to see what another thread wrote. It does that through the **happens-before** relation <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 17.4.5">[8]</abbr></a>.

Without such a relationship, a thread may read an older value. With one, it's guaranteed to see the other thread's writes.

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
sequenceDiagram
  participant A as Thread A
  participant L as lock (monitor)
  participant B as Thread B
  A->>A: counter = 1
  A->>L: release (exit synchronized)
  Note over A,B: release happens-before acquire
  L->>B: acquire (enter synchronized)
  B->>B: reads counter, sees 1
```

**Analysis.** The diagram shows the second rule, besides mutual exclusion, that makes [Section 4](#4-synchronized) correct:

- Thread A *unlocks* a monitor, and Thread B later *locks the same monitor*.
- "An unlock on a monitor happens-before every subsequent lock on that monitor" <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 17.4.5">[8]</abbr></a>.
- So B sees, after it locks, every write that A made before it unlocked.

That's why each `increment()` sees the running total. The lock makes the updates happen one after another, *and* it makes each one visible to the next thread. Without a happens-before edge (a link between two actions), as in the [Section 3](#3-race-conditions) race, the JMM allows B to read an older value of `counter`.

To make programs faster, the JMM lets compilers and processors reorder and cache memory operations. So another thread doesn't automatically see what one thread writes. Happens-before edges are the guarantees that you do get. The four that this book uses most are in JLS Section 17.4.5 <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 17.4.5">[8]</abbr></a>:

1. An unlock of a monitor happens-before every later lock of that monitor.
2. A write to a `volatile` field happens-before every later read of that field.
3. A call to `start()` happens-before any action in the started thread.
4. Every action in a thread happens-before another thread returns from `join()` on it.

If there's no edge, there's no guarantee.

**See it in action.** This is why every program in this lesson reads `counter` only after `join()`. Edge 4 makes the writes of all four threads visible to `main`.

It's also why a loop on a shared flag can run forever, if the flag has no `volatile` and no lock:

- One thread sets `stop = true`. But the reader has no edge, so it may keep reading `false`.
- The bug isn't about atomicity (a `boolean` write is atomic). It's about *visibility*.

[The memory-model lesson](/synapse/programming-languages/java/advanced/the-java-memory-model-and-performance) runs that bug, and fixes it with `volatile`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Make sure that there's a happens-before relationship for *every* piece of state that threads share. Use `synchronized`, `volatile`, `start`/`join`, or the `java.util.concurrent` tools. That guarantees visibility. To prevent lost updates too, you need a lock or an atomic operation, because `volatile` alone doesn't make `counter++` atomic.

The cost is that you have to think in happens-before edges, instead of "the variable has a value." The payoff is that you read the values that you depend on, instead of older ones.

</div>

---

## 6. Mental-model summary

| Principle | Consequence |
|---|---|
| A platform thread maps to an OS thread: own stack, shared heap, paused at any moment | Data passes between threads for free — and changes collide unless coordinated |
| `start()` runs a `Runnable` concurrently; `join()` waits for it | Order between threads is undefined without coordination; `run()` is a plain call; a thread starts at most once |
| A thread is in one of six states: `NEW`, `RUNNABLE`, `BLOCKED`, `WAITING`, `TIMED_WAITING`, `TERMINATED` | `BLOCKED` waits for a lock; `WAITING` waits for another thread |
| Shared mutable state without coordination races | `counter++` (read-modify-write) loses updates — silent, nondeterministic |
| `synchronized` serializes a critical section on one monitor | Only threads locking the *same* monitor exclude each other |
| The JMM's happens-before defines visibility between threads | Unlock→lock, `volatile` write→read, `start`, `join` publish writes |
| No happens-before edge → a thread may read an older value | A shared flag without `volatile` or a lock can loop forever |

## 7. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| A concurrent counter or total is wrong, and varies per run | a race on shared state | guard every update with `synchronized` on one lock (or an atomic) |
| The task ran on `main`; the thread is still `NEW` | you called `run()`, not `start()` | call `start()` |
| `IllegalThreadStateException` from `start()` | the thread was already started | create a new `Thread` for each run |
| `synchronized` "didn't help" | threads lock *different* monitors, or one access is unsynchronized | use one lock object for every access |
| `unreported exception InterruptedException` at `join()` or `sleep()` | both throw a checked exception | declare `throws InterruptedException`, or catch it |
| A thread is stuck `BLOCKED` | another thread holds the lock it needs | find the holder; keep critical sections short |
| A thread does not see another's update (loops forever) | no happens-before edge: a visibility bug | make the field `volatile`, or read and write it under one lock |
| It works in tests, fails under load | races are nondeterministic | reason about happens-before; do not rely on tests alone |
| An assertion on thread ids or output order fails | ids and interleavings vary per run | assert order only after a coordination point such as `join` |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "What does it print?", "input": "Thread t = new Thread(\n    () -> System.out.println(Thread.currentThread().getName()),\n    \"w\");\nt.run();", "lang": "java", "options": ["w", "main", "Nothing: the thread was never started"], "answer": "main"}
```

```quiz
{"prompt": "Thread B tries to enter synchronized (lock) while thread A holds lock. What does B.getState() report?", "options": ["WAITING", "RUNNABLE", "BLOCKED"], "answer": "BLOCKED"}
```

```quiz
{"prompt": "Four threads each run counter++ 100,000 times on a shared static int, with no synchronization. What is printed after joining them all?", "options": ["Always 400000", "A number that is usually below 400000 and changes between runs", "It throws ConcurrentModificationException"], "answer": "A number that is usually below 400000 and changes between runs"}
```

```quiz
{"prompt": "Each of the four threads runs this in its loop. Is the count correct?", "input": "synchronized (new Object()) {\n    counter++;\n}", "lang": "java", "options": ["No: each lock is different, so no thread excludes another", "Yes: every increment is inside synchronized", "Yes, but it runs slower"], "answer": "No: each lock is different, so no thread excludes another"}
```

```quiz
{"prompt": "data is a plain int field, and ready is a volatile boolean field. Thread A runs the first two lines; thread B runs the loop, then reads data. What is B guaranteed to read?", "input": "// thread A\ndata = 42;\nready = true;\n\n// thread B\nwhile (!ready) { }\nint seen = data;", "lang": "java", "options": ["42", "0 or 42", "0"], "answer": "42"}
```

---

## 📚 Sources

1. The `java` command, JDK 25 documentation, `-Xss` ("The default value depends on the platform") — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html</a>
2. `java.lang.Thread`, Java SE 25 API ("Platform threads"; `start()`: "A thread can be started at most once"; `join()`, `interrupt()`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html</a>
3. *The Java Virtual Machine Specification, Java SE 25*, Section 2.5.2 "Java Virtual Machine Stacks" and Section 2.5.3 "Heap" — <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5.3</a>
4. `java.lang.Thread.State`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.State.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.State.html</a>
5. *The Java Language Specification, Java SE 25*, Section 17.1 "Synchronization" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.1</a>
6. *The Java Language Specification, Java SE 25*, Section 8.4.3.6 "`synchronized` Methods" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.3.6" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.3.6</a>
7. *The Java Language Specification, Java SE 25*, Section 14.19 "The `synchronized` Statement" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.19" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.19</a>
8. *The Java Language Specification, Java SE 25*, Section 17.4.5 "Happens-before Order" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4.5" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4.5</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Two threads each run `counter += 1` a million times, without synchronization. Predict whether they can ever print exactly `2000000`, and explain why they usually won't.
2. Predict the difference between `t.start()` and `t.run()` for a task that prints the current thread's name.
3. One thread sets a `boolean running` flag, and another one checks it in a loop. Explain, in terms of happens-before, why the flag should be `volatile`, even though a boolean write is atomic.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. Two threads, a million unsynchronized increments each**

It *can* print exactly `2000000`, if no two read-modify-writes happen to overlap. But it usually won't. With two million chances, the collision from [Section 3](#3-race-conditions) happens often. The [Section 3](#3-race-conditions) runs lost most of their 400,000 updates.

The cause is that `counter += 1` is three steps: read, add, write. Two threads can read the same value, and then one write overwrites the other.

**2. `t.start()` against `t.run()`**

| Call | What runs the task | Prints |
|---|---|---|
| `t.start()` | a **new** thread | the new thread's name, such as `Thread-0` |
| `t.run()` | the **calling** thread, like any method call | `main` |

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Thread t = new Thread(() -> println("running in " + Thread.currentThread().getName()));
        t.start();
        t.join();
        t.run();
    }
}
```

**Output:**
```
running in Thread-0
running in main
```

**3. Why a `running` flag should be `volatile`**

A `boolean` write is atomic, but atomicity isn't the problem. **Visibility** is.

- Without a happens-before edge, the thread that checks the flag may never see the write. It may keep reading an old `true` forever.
- A `volatile` write happens-before every later read of that field (edge 2 in [Section 5](#5-the-java-memory-model-and-happens-before)). So after the write, the reader sees `false`, and the loop stops.

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
