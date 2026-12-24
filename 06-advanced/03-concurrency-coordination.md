---
title: "Concurrency: Coordination"
summary: Mutual exclusion is only half of concurrency, because threads also have to wait for each other. wait/notify implements guarded waiting on the monitor you already hold, and using if instead of while breaks it. ReentrantLock adds tryLock and timed acquisition, and leaks if unlock isn't in finally. ReadWriteLock lets readers share. CountDownLatch, Semaphore and CyclicBarrier are ready-made rendezvous points, and BlockingQueue gives you producer/consumer for free. Includes a real deadlock, captured with jstack, and its two escapes.
prereqs: []
---

# Concurrency: Coordination — Waiting, Multiple Locks & Synchronizers

[The last lesson](/synapse/programming-languages/java/advanced/concurrency-the-basics) solved *exclusion*: `synchronized` keeps two threads out of the same critical section at the same time. But most real concurrent programs need more than that. They need threads that **wait for each other**.

- A consumer has to wait until a producer has made something.
- A coordinator has to wait until all its workers finish.
- A pool has to make requests wait until a connection is free.

The main idea of this lesson is that **coordination means waiting until some condition on shared state becomes true**. Everything here (`wait`/`notify`, `Condition`, latches, semaphores, blocking queues) is that one idea, in forms that do more and more of the work for you.

If you learn the raw form first, the library forms stop looking like magic. You'll also see what goes wrong when a thread holds *two* locks (deadlock). That shows you why the library forms exist.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- Coordination = **wait until a condition on shared state becomes true**.
- `wait`/`notify`, `Condition`, latches, semaphores and blocking queues are all that one idea, and each does more of the work for you.
- If you learn the raw form, the library forms stop looking like magic.
- When threads hold *two* locks, they risk **deadlock**. That's why the library forms exist.

</div>

This lesson builds directly on [threads, races, and `synchronized`](/synapse/programming-languages/java/advanced/concurrency-the-basics). It also prepares you for the [executors and virtual threads](/synapse/programming-languages/java/advanced/concurrency-high-level-and-virtual-threads) in the next lesson, which are built from the tools you see here.

You can't predict how threads are scheduled, so several outputs below change from run to run. Those are **labeled illustrative**, and each one shows a single real captured run. The deadlock in [Section 2](#2-deadlock-the-price-of-multiple-locks) never finishes, so its output is a captured run too.

**You'll be able to:** write a guarded block with `while`, `wait()` and `notifyAll()`, and predict what an `if` guard does with two consumers; name the four conditions of a deadlock, and break one with lock ordering or a timed `tryLock`; release a `ReentrantLock` in `finally`, and predict what an exception does to a lock released without it; choose a latch, a semaphore, a barrier or a blocking queue for a coordination shape, and predict each one's lifecycle.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [Waiting for a condition: `wait`, `notify`, and guarded blocks](#1-waiting-for-a-condition-wait-notify-and-guarded-blocks)
2. [Deadlock: the price of multiple locks](#2-deadlock-the-price-of-multiple-locks)
3. [`ReentrantLock`: a lock as an object](#3-reentrantlock-a-lock-as-an-object)
4. [Synchronizers: `CountDownLatch`, `Semaphore`, `CyclicBarrier`](#4-synchronizers-countdownlatch-semaphore-cyclicbarrier)
5. [`BlockingQueue`: coordination you don't have to write](#5-blockingqueue-coordination-you-dont-have-to-write)
6. [Mental-model summary](#6-mental-model-summary)
7. [Gotcha checklist](#7-gotcha-checklist)
8. [Check yourself](#-check-yourself)
9. [Sources](#-sources)

---

## 1. Waiting for a condition: `wait`, `notify`, and guarded blocks

Suppose that a producer thread puts items into a bounded buffer (one with a maximum size), and a consumer thread takes them out. The producer must wait *while the buffer is full*, and the consumer must wait *while it's empty*.

`synchronized` alone can't handle this. Imagine a thread that waits inside a critical section for the buffer to change. It would hold the lock forever, so no other thread could ever get in to change the buffer.

The monitor from the last lesson has a built-in answer <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 17.2">[1]</abbr></a>:

- Every object has a **wait set**, next to its monitor.
- `wait()` releases the lock, and puts the thread to sleep in that wait set.
- `notifyAll()` wakes every thread that sleeps there, so that each one can check its condition again.

The standard form checks the condition in a `while` loop, and calls `wait()` as long as it's false. This is called a **guarded block**.

```java run
import static java.lang.IO.println;

public class Main {
    static class BoundedBuffer {
        private final java.util.ArrayDeque<Integer> items = new java.util.ArrayDeque<>();
        private final int capacity;
        BoundedBuffer(int capacity) { this.capacity = capacity; }

        synchronized void put(int item) throws InterruptedException {
            while (items.size() == capacity) {
                println("    producer waits (buffer full: " + items + ")");
                wait();                       // releases THIS buffer's lock, sleeps
            }
            items.addLast(item);
            println("put " + item + "   buffer=" + items);
            notifyAll();                      // wake anyone waiting for an item
        }

        synchronized int take() throws InterruptedException {
            while (items.isEmpty()) {
                println("    consumer waits (buffer empty)");
                wait();
            }
            int item = items.removeFirst();
            println("        take " + item + "  buffer=" + items);
            notifyAll();                      // wake anyone waiting for space
            return item;
        }
    }

    public static void main(String[] args) throws InterruptedException {
        BoundedBuffer buf = new BoundedBuffer(2);
        Thread producer = new Thread(() -> {
            try { for (int i = 1; i <= 5; i++) buf.put(i); }
            catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        });
        Thread consumer = new Thread(() -> {
            try { for (int i = 1; i <= 5; i++) { Thread.sleep(50); buf.take(); } }
            catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        });
        producer.start(); consumer.start();
        producer.join(); consumer.join();
    }
}
```

**Output** *(illustrative — the interleaving varies per run; this is one real run):*
```
put 1   buffer=[1]
put 2   buffer=[1, 2]
    producer waits (buffer full: [1, 2])
        take 1  buffer=[2]
put 3   buffer=[2, 3]
    producer waits (buffer full: [2, 3])
        take 2  buffer=[3]
put 4   buffer=[3, 4]
    producer waits (buffer full: [3, 4])
        take 3  buffer=[4]
put 5   buffer=[4, 5]
        take 4  buffer=[5]
        take 5  buffer=[]
```

**Analysis.** The fast producer fills the two-slot buffer, prints "producer waits", and sleeps *inside* `put`. Yet the consumer still gets into `take`, because `wait()` released the buffer's lock when the producer went to sleep.

- Each `take` calls `notifyAll()`. The producer wakes up, checks `items.size() == capacity` again (now false), and continues.
- The buffer never holds more than its capacity, and no thread wastes CPU time in a loop. Waiting threads sleep until another thread wakes them.
- Both methods synchronize on the *same* object, the buffer. Its lock gives mutual exclusion, *and* it's the place where waiting threads sleep.

Think of every monitor as having two rooms. The **entry queue** holds threads that are `BLOCKED`, trying to get the lock. The **wait set** holds threads that held the lock and then called `wait()`.

- `wait()` releases the lock and moves the thread into the wait set, in a single step.
- `notifyAll()` sends everyone in the wait set back toward the lock. They get it back one at a time. Because of the `while` loop, each one checks the condition again before it goes on.

**See it in action.** There are two classic mistakes. The first is to call `wait()` without holding the monitor, which fails immediately:

```java run
public class Main {
    public static void main(String[] args) throws InterruptedException {
        Object lock = new Object();
        lock.wait();   // not inside synchronized (lock) — we don't own the monitor
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.lang.IllegalMonitorStateException: current thread is not owner
```

The second mistake is far worse, because it *usually* works: guarding with `if` instead of `while`. A thread that wakes up gets the lock back *later*, after other threads may have run. In the meantime, another consumer may have emptied the buffer again.

The API also allows **spurious wakeups**: "A thread can wake up without being notified, interrupted, or timing out" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#wait(long,int)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.Object.wait(long, int)">[2]</abbr></a>.

The program below makes the `if` bug happen on every run. Two consumers wait on an empty queue, and `main` puts in only *one* item. A `static synchronized` method locks the `Main.class` monitor, so both the waiting and the notifying happen on `Main.class`.

```java run
// ⚠️ ANTI-PATTERN — the guard is an if, so a woken consumer never re-checks.  Do not copy it.
import java.util.ArrayDeque;

import static java.lang.IO.println;

public class Main {
    static final ArrayDeque<Integer> items = new ArrayDeque<>();

    static synchronized int take() throws InterruptedException {
        if (items.isEmpty()) {
            Main.class.wait();
        }
        int item = items.removeFirst();
        println("took " + item);
        return item;
    }

    static synchronized void put(int item) {
        items.addLast(item);
        Main.class.notifyAll();
    }

    public static void main(String[] args) throws InterruptedException {
        Runnable consumer = () -> {
            try {
                take();
            } catch (Exception e) {
                println("a consumer failed: " + e);
            }
        };
        Thread c1 = new Thread(consumer);
        Thread c2 = new Thread(consumer);
        c1.start();
        c2.start();
        while (c1.getState() != Thread.State.WAITING || c2.getState() != Thread.State.WAITING) {
            Thread.onSpinWait();
        }
        put(1);
        c1.join();
        c2.join();
        println("violation: one item, two woken consumers, and the if did not re-check");
    }
}
```

**Output:**
```
took 1
a consumer failed: java.util.NoSuchElementException
violation: one item, two woken consumers, and the if did not re-check
```

`notifyAll()` woke both consumers. The first one took the item. The second got the lock next, skipped the check, and called `removeFirst()` on an empty queue. If you change `if` to `while`, the second consumer checks the condition again, and goes back to waiting:

```java run
import java.util.ArrayDeque;

import static java.lang.IO.println;

public class Main {
    static final ArrayDeque<Integer> items = new ArrayDeque<>();

    static synchronized int take() throws InterruptedException {
        while (items.isEmpty()) {
            Main.class.wait();
        }
        int item = items.removeFirst();
        println("took " + item);
        return item;
    }

    static synchronized void put(int item) {
        items.addLast(item);
        Main.class.notifyAll();
    }

    public static void main(String[] args) throws InterruptedException {
        Runnable consumer = () -> {
            try {
                take();
            } catch (Exception e) {
                println("a consumer failed: " + e);
            }
        };
        Thread c1 = new Thread(consumer);
        Thread c2 = new Thread(consumer);
        c1.start();
        c2.start();
        while (c1.getState() != Thread.State.WAITING || c2.getState() != Thread.State.WAITING) {
            Thread.onSpinWait();
        }
        put(1);
        while (c1.isAlive() && c2.isAlive()) Thread.onSpinWait();
        println("one consumer took the item; the other went back to waiting");
        put(2);
        c1.join();
        c2.join();
    }
}
```

**Output:**
```
took 1
one consumer took the item; the other went back to waiting
took 2
```

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** The guarded block always has the same form: `synchronized` + `while (!condition) wait();` + `notifyAll()` after every change that could make another thread's condition true.

The cost is that it's long, and easy to get wrong in small ways (`if` vs `while`, `notify` vs `notifyAll`). Every waiting thread also wakes up to check again, even when the change doesn't concern it. That's why the rest of this lesson exists.

</div>

---

## 2. Deadlock: the price of multiple locks

With one lock, threads take turns. But two locks *held at the same time* can **deadlock**.

Thread 1 holds lock A and wants B, while thread 2 holds B and wants A. Neither can continue, and neither will ever let go. The program hangs forever, with no exception and no error.

This program deadlocked on every run that we tried. If you run it, it prints two lines and never finishes.

```java
// expects-hang: a deadlock — each thread waits forever for the lock the other holds
import static java.lang.IO.println;

public class Main {
    static final Object lockA = new Object();
    static final Object lockB = new Object();

    public static void main(String[] args) {
        new Thread(() -> {
            synchronized (lockA) {
                println("t1: holds A, wants B");
                pause();
                synchronized (lockB) { println("t1: got both"); }
            }
        }, "t1").start();

        new Thread(() -> {
            synchronized (lockB) {                      // opposite order!
                println("t2: holds B, wants A");
                pause();
                synchronized (lockA) { println("t2: got both"); }
            }
        }, "t2").start();
    }

    static void pause() { try { Thread.sleep(100); } catch (InterruptedException e) {} }
}
```

**Output** *(real captured run — the program printed two lines and then hung; we killed it after 3 seconds. Neither "got both" line will ever print):*
```
t1: holds A, wants B
t2: holds B, wants A
```

While it hung, we pointed the JDK's `jstack` tool at the process <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/jstack.html" target="_blank" rel="noopener noreferrer"><abbr title="The jstack command, JDK 25 documentation">[3]</abbr></a>. `jstack` prints the stack of every thread, and it finds the cycle:

```
Found one Java-level deadlock:
=============================
"t1":
  waiting to lock monitor 0x0000007bfcd0e4c0 (object 0x0000007020418048, a java.lang.Object),
  which is held by "t2"

"t2":
  waiting to lock monitor 0x0000007bfcd0e5a0 (object 0x0000007020418038, a java.lang.Object),
  which is held by "t1"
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
  T1["Thread t1"] -- holds --> LA["lock A"]
  T1 -. wants (blocked) .-> LB["lock B"]
  T2["Thread t2"] -- holds --> LB
  T2 -. wants (blocked) .-> LA
```

**Analysis.** The diagram shows the whole problem. The "holds" and "wants" edges form a **cycle**, where each thread waits for a lock that the next one holds. Threads in such a cycle can never continue. A deadlock needs four conditions at once <a href="https://doi.org/10.1145/356586.356588" target="_blank" rel="noopener noreferrer"><abbr title="Coffman, Elphick and Shoshani, &quot;System Deadlocks&quot;, ACM Computing Surveys 3(2), 1971">[4]</abbr></a>:

1. **Mutual exclusion:** a lock has one holder at a time.
2. **Hold and wait:** a thread keeps one lock while it waits for another.
3. **No preemption:** you can't take a lock away from its holder.
4. **Circular wait:** the cycle in the diagram.

If you break *any one* of them, you prevent deadlock. In practice, you break one with **order** or with a **timeout**. With order, both threads take A before B, so no cycle can form.

With a timeout, a thread stops waiting and releases what it holds, as [Section 3](#3-reentrantlock-a-lock-as-an-object) shows. Notice also what the output *doesn't* show: no exception, and no stack trace. A deadlocked server only stops answering.

Each `synchronized (x)` blocks until the monitor of `x` is free, while it *keeps* every monitor that the thread already holds. The JVM doesn't know what you intended. It puts t1 in the entry queue of B, and t2 in the entry queue of A.

A thread that waits there releases nothing, so the cycle is permanent. The JVM can *detect* the cycle afterwards (that's what `jstack` does), but it won't break it.

**See it in action.** This bug depends on timing. If you remove the two `pause()` calls, the program *usually* completes, because one thread gets both locks before the other even starts. Without the pauses, 119 of 120 runs on JDK 25 completed, and one hung, because the bug was still there. With them, 10 out of 10 hung.

That's what makes deadlock such a cruel bug. It passes tests for months, and then freezes production on the day that the load changes the timing.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Set a global **lock ordering**. Give every lock a fixed rank, and make all threads, everywhere, take locks in that order. Or never hold two locks at once.

The cost is that lock ordering is a rule that nobody can see, and that no compiler enforces. You have to document it, and check it in code review. That's why experienced designers prefer that a thread holds at most one lock.

</div>

---

## 3. `ReentrantLock`: a lock as an object

`synchronized` is a statement, so you can't ask it to "try to lock, but give up after 50 ms." **`java.util.concurrent.locks.ReentrantLock`** gives you the same mutual exclusion as an object, with more methods <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.concurrent.locks.ReentrantLock">[5]</abbr></a>:

- `lock()` and `unlock()`
- `tryLock()`, with an optional timeout
- a fairness option
- `newCondition()`, for separate wait sets

The price is that *you* must release the lock, always, in `finally`. Here's the deadlock from [Section 2](#2-deadlock-the-price-of-multiple-locks) again, but this time it can't hang. It has two locks, the same opposite order, and the same 100 ms overlap. A `tryLock` with a timeout breaks hold-and-wait:

```java run
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantLock;

import static java.lang.IO.println;

public class Main {
    static final ReentrantLock lockA = new ReentrantLock();
    static final ReentrantLock lockB = new ReentrantLock();

    static void acquireBoth(String name, ReentrantLock first, ReentrantLock second)
            throws InterruptedException {
        while (true) {
            first.lock();
            try {
                Thread.sleep(100);                       // same timing that deadlocked Section 2
                if (second.tryLock(50, TimeUnit.MILLISECONDS)) {
                    try { println(name + ": got both locks, working"); return; }
                    finally { second.unlock(); }
                }
                println(name + ": couldn't get the second lock, backing off");
            } finally { first.unlock(); }
            Thread.sleep((long) (Math.random() * 50));   // jittered retry
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread t1 = new Thread(() -> { try { acquireBoth("t1", lockA, lockB); } catch (InterruptedException e) {} });
        Thread t2 = new Thread(() -> { try { acquireBoth("t2", lockB, lockA); } catch (InterruptedException e) {} });
        t1.start(); t2.start(); t1.join(); t2.join();
        println("both finished — no deadlock");
    }
}
```

**Output** *(illustrative — the number of back-offs varies per run; this is one real run):*
```
t1: couldn't get the second lock, backing off
t2: couldn't get the second lock, backing off
t1: couldn't get the second lock, backing off
t2: got both locks, working
t1: got both locks, working
both finished — no deadlock
```

**Analysis.** Both threads run into the [Section 2](#2-deadlock-the-price-of-multiple-locks) collision: each holds its first lock, and wants the other's. But this time, `tryLock(50 ms)` *fails instead of waiting forever*.

- Each thread releases what it holds ("backing off"), which breaks hold-and-wait.
- It sleeps for a short random time, so that the two don't collide in the same way again, and then it tries again.
- After a few rounds, one thread gets both locks and finishes, and then the other one does.

The `try`/`finally` form isn't a matter of style. `synchronized` releases its monitor on *any* exit, whether normal or through an exception <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.19" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.19">[6]</abbr></a>. `ReentrantLock` doesn't.

**Reentrant** means that the thread that holds the lock can take it again, as with nested `synchronized` blocks on one object. `tryLock(timeout)` waits only until the deadline, and then returns `false`.

`newCondition()` gives you `await`/`signal`/`signalAll`. That's the wait set from [Section 1](#1-waiting-for-a-condition-wait-notify-and-guarded-blocks), as an object with a name. A lock can have several conditions, such as one for "not full" and one for "not empty". So you wake only the threads whose condition changed.

**See it in action: `unlock()` outside `finally`.** An exception between `lock()` and `unlock()` skips the unlock. The lock then stays held, even after the thread that took it has ended:

```java run
// ⚠️ ANTI-PATTERN — unlock() is not in a finally, so an exception skips it.  Do not copy it.
import java.util.concurrent.locks.ReentrantLock;

import static java.lang.IO.println;

public class Main {
    static final ReentrantLock lock = new ReentrantLock();

    static void update(int value) {
        lock.lock();
        if (value < 0) throw new IllegalArgumentException("negative: " + value);
        lock.unlock();
    }

    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            try {
                update(-1);
            } catch (IllegalArgumentException e) {
                println("worker caught: " + e.getMessage());
            }
        });
        worker.start();
        worker.join();
        println("worker state: " + worker.getState());
        println("lock still held: " + lock.isLocked());
        println("main can lock it: " + lock.tryLock());
        println("violation: the lock outlived the thread that took it");
    }
}
```

**Output:**
```
worker caught: negative: -1
worker state: TERMINATED
lock still held: true
main can lock it: false
violation: the lock outlived the thread that took it
```

The worker is `TERMINATED`, yet the lock is still held, so every later `lock()` would wait forever. Here's the same scenario, with the `try`/`finally` form that the `Lock` API itself recommends <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Lock.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.concurrent.locks.Lock">[7]</abbr></a>:

```java run
import java.util.concurrent.locks.ReentrantLock;

import static java.lang.IO.println;

public class Main {
    static final ReentrantLock lock = new ReentrantLock();

    static void update(int value) {
        lock.lock();
        try {
            if (value < 0) throw new IllegalArgumentException("negative: " + value);
        } finally {
            lock.unlock();
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            try {
                update(-1);
            } catch (IllegalArgumentException e) {
                println("worker caught: " + e.getMessage());
            }
        });
        worker.start();
        worker.join();
        println("worker state: " + worker.getState());
        println("lock still held: " + lock.isLocked());
        println("main can lock it: " + lock.tryLock());
    }
}
```

**Output:**
```
worker caught: negative: -1
worker state: TERMINATED
lock still held: false
main can lock it: true
```

**Edge: the back-off needs its random delay.** Without the random sleep, the back-off loop above can **livelock**. Two threads in perfect step could take a lock, fail and release it forever. They would always be busy, and never get anywhere. So the random delay is necessary, not decoration.

**Readers can share.** Programs read many structures far more often than they write them, and two readers can't corrupt each other. A `ReadWriteLock` holds a pair of locks: "The read lock may be held simultaneously by multiple reader threads, so long as there are no writers. The write lock is exclusive" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReadWriteLock.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.concurrent.locks.ReadWriteLock">[8]</abbr></a>.

```java run
import java.util.concurrent.locks.ReentrantReadWriteLock;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        ReentrantReadWriteLock rw = new ReentrantReadWriteLock();
        rw.readLock().lock();
        println("main holds the read lock");

        Thread other = new Thread(() -> {
            boolean read = rw.readLock().tryLock();
            println("another reader gets in: " + read);
            if (read) rw.readLock().unlock();
            println("a writer gets in:       " + rw.writeLock().tryLock());
        });
        other.start();
        other.join();

        rw.readLock().unlock();
        println("after main unlocks, a writer gets in: " + rw.writeLock().tryLock());
    }
}
```

**Output:**
```
main holds the read lock
another reader gets in: true
a writer gets in:       false
after main unlocks, a writer gets in: true
```

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Choose the simplest lock that does the job:

- Use `ReentrantLock` when you need something that `synchronized` can't do: a lock attempt that you can time out or interrupt, fairness, or several conditions per lock.
- Use `ReentrantReadWriteLock` when reads far outnumber writes.
- Otherwise, prefer `synchronized`. It's shorter, and it always releases its lock.

The cost of an explicit lock is that you can never forget: every `lock()` needs a `finally { unlock(); }`.

</div>

---

## 4. Synchronizers: `CountDownLatch`, `Semaphore`, `CyclicBarrier`

Most coordination comes down to a few patterns, and `java.util.concurrent` has them ready-made and tested. A **`CountDownLatch`** is a gate that opens once: threads `await()` until the count reaches zero. With two latches, you get the classic "start together, wait for all to finish" setup:

```java run
import java.util.concurrent.CountDownLatch;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        int workers = 3;
        CountDownLatch start = new CountDownLatch(1);
        CountDownLatch done  = new CountDownLatch(workers);

        for (int i = 1; i <= workers; i++) {
            int id = i;
            new Thread(() -> {
                try {
                    start.await();                      // block until the starting gun
                    println("worker " + id + " running");
                    done.countDown();
                } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
            }).start();
        }
        println("main: workers created, none has started");
        start.countDown();                              // fire the gun — all three go
        done.await();                                   // wait for all of them
        println("main: all workers done");
    }
}
```

**Output** *(illustrative — worker order varies per run; the first and last lines are guaranteed):*
```
main: workers created, none has started
worker 1 running
worker 3 running
worker 2 running
main: all workers done
```

A **`Semaphore`** limits *how many* threads can be inside a region at once. It holds N permits. `acquire()` takes one, and blocks if none are left. `release()` returns one.

Here, six threads compete for three permits, and the program records the highest number that were inside at once:

```java run
import java.util.concurrent.Semaphore;
import java.util.concurrent.atomic.AtomicInteger;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Semaphore permits = new Semaphore(3);           // e.g. 3 database connections
        AtomicInteger inside = new AtomicInteger();
        AtomicInteger maxSeen = new AtomicInteger();

        Thread[] threads = new Thread[6];
        for (int i = 0; i < 6; i++) {
            threads[i] = new Thread(() -> {
                try {
                    permits.acquire();                  // blocks if all 3 are taken
                    int now = inside.incrementAndGet();
                    maxSeen.accumulateAndGet(now, Math::max);
                    Thread.sleep(100);                  // hold the "connection"
                    inside.decrementAndGet();
                    permits.release();
                } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
            });
            threads[i].start();
        }
        for (Thread t : threads) t.join();
        println("6 threads ran; max inside at once: " + maxSeen.get());
    }
}
```

**Output:**
```
6 threads ran; max inside at once: 3
```

**Analysis.** These are two synchronizers with two different patterns:

- The latch demo separates coordination from work. `main` *created* all three workers first, and none could get past `start.await()`. Nothing ran until `main` opened the first gate. Then `done.await()` held `main` until every worker had finished.
- In the semaphore demo, six threads raced for three permits. The highest count, `maxSeen`, was exactly 3 on every run. The semaphore enforces the limit, so it isn't only likely.

The third synchronizer, **`CyclicBarrier`**, is a meeting point that a *fixed team* can use again and again. Each of N threads calls `await()` at the end of a phase. When all N have arrived, an optional **barrier action** runs once, the barrier releases all N together, and then it resets <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CyclicBarrier.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.concurrent.CyclicBarrier">[9]</abbr></a>.

It's a good fit for simulations that run in rounds, where round k+1 may start only once every thread has finished round k:

```java run
import java.util.concurrent.BrokenBarrierException;
import java.util.concurrent.CyclicBarrier;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        int[] round = {0};
        CyclicBarrier barrier = new CyclicBarrier(3,
            () -> println("all 3 arrived: round " + (++round[0]) + " done"));

        Thread[] team = new Thread[3];
        for (int i = 0; i < 3; i++) {
            team[i] = new Thread(() -> {
                try {
                    for (int r = 0; r < 2; r++) {
                        barrier.await();
                    }
                } catch (InterruptedException | BrokenBarrierException e) {
                    println("barrier failed: " + e);
                }
            });
            team[i].start();
        }
        for (Thread t : team) t.join();
        println("the same barrier served 2 rounds");
    }
}
```

**Output:**
```
all 3 arrived: round 1 done
all 3 arrived: round 2 done
the same barrier served 2 rounds
```

All three are the pattern from [Section 1](#1-waiting-for-a-condition-wait-notify-and-guarded-blocks) (state + lock + wait-until-condition). The loops and notifications are already written for you:

- The condition of a latch is `count == 0`, and it never resets.
- The condition of a semaphore is `permits > 0`, and `release()` makes it true again.
- The condition of a barrier is "all N have arrived", and then it resets.

**See it in action.** Choose by lifecycle, not because two of them look alike. The API documents both traps below, and both run without any error:

- A latch is "a one-shot phenomenon -- the count cannot be reset" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CountDownLatch.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.concurrent.CountDownLatch">[10]</abbr></a>. Once it reaches zero, `await()` returns immediately, forever. If you use it again for round two, round two doesn't wait at all.
- A semaphore has no owner: "There is no requirement that a thread that releases a permit must have acquired that permit" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Semaphore.html#release()" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.concurrent.Semaphore.release()">[11]</abbr></a>. If some path releases a permit that it never acquired, you've created an extra one.

```java run
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.Semaphore;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Semaphore permits = new Semaphore(3);
        permits.acquire();
        permits.release();
        permits.release();
        println("permits after one acquire and two releases: " + permits.availablePermits());

        CountDownLatch latch = new CountDownLatch(1);
        latch.countDown();
        latch.await();
        println("round 1 passed the latch");
        latch.await();
        println("round 2 passed at once: the count is " + latch.getCount());
    }
}
```

**Output:**
```
permits after one acquire and two releases: 4
round 1 passed the latch
round 2 passed at once: the count is 0
```

The semaphore now allows 4 threads, not 3, and it never complained. And if you need a gate to work a second time, you need a barrier instead.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Before you write a guarded block, check whether the library already has what you need:

- To wait for N things to finish, use a latch.
- To limit how many threads get in at once, use a semaphore.
- For a fixed team that meets between phases, use a barrier.

The cost is new names to learn, and rules about each one's lifecycle (once or reusable, permits without owners). That's far cheaper than debugging your own `wait`/`notify` under load.

</div>

---

## 5. `BlockingQueue`: coordination you don't have to write

Look back at [Section 1](#1-waiting-for-a-condition-wait-notify-and-guarded-blocks). It took about forty lines of careful code to build one bounded producer/consumer buffer. That pattern is so common that the library has it ready-made.

A **`BlockingQueue`** is a thread-safe queue. `put()` blocks while the queue is full, and `take()` blocks while it's empty <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/BlockingQueue.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.concurrent.BlockingQueue">[12]</abbr></a>. Here's [Section 1](#1-waiting-for-a-condition-wait-notify-and-guarded-blocks) again, with the library doing the work:

```java run
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

import static java.lang.IO.println;

public class Main {
    static final int POISON = -1;

    public static void main(String[] args) throws InterruptedException {
        BlockingQueue<Integer> queue = new ArrayBlockingQueue<>(2);

        Thread producer = new Thread(() -> {
            try {
                for (int i = 1; i <= 5; i++) {
                    queue.put(i);                       // blocks while the queue is full
                    println("produced " + i);
                }
                queue.put(POISON);                      // "no more items"
            } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        });

        Thread consumer = new Thread(() -> {
            try {
                while (true) {
                    int item = queue.take();            // blocks while the queue is empty
                    if (item == POISON) break;
                    Thread.sleep(50);                   // consume slower than we produce
                    println("        consumed " + item);
                }
                println("consumer: poison pill — shutting down");
            } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        });

        producer.start(); consumer.start();
        producer.join(); consumer.join();
    }
}
```

**Output** *(illustrative — the interleaving varies per run; this is one real run):*
```
produced 1
produced 2
produced 3
        consumed 1
produced 4
        consumed 2
produced 5
        consumed 3
        consumed 4
        consumed 5
consumer: poison pill — shutting down
```

```d2
direction: right

p1: "producer 1" {
  shape: oval
}
p2: "producer 2" {
  shape: oval
}
queue: "ArrayBlockingQueue\n(bounded: capacity 2)" {
  shape: rectangle
}
c1: "consumer 1" {
  shape: oval
}
c2: "consumer 2" {
  shape: oval
}

p1 -> queue: "put() — blocks when full"
p2 -> queue
queue -> c1: "take() — blocks when empty"
queue -> c2

```

**Analysis.** All the machinery from [Section 1](#1-waiting-for-a-condition-wait-notify-and-guarded-blocks) (the `while`/`wait` guards, the `notifyAll` calls, the capacity checks) is now inside `put` and `take`.

- The slow consumer applies **backpressure**: it slows the producer down, because the queue has a limited capacity. At most two items wait in the queue, and then the producer blocks. However fast the producer is, the queue can't fill up the memory.
- The **poison pill** is a special value that you put in the queue after the last real item. It travels the same way as the data. So the consumer first takes everything that was already produced, and *then* stops. You don't need to synchronize a separate "please stop" flag.
- One pill stops one `take()` loop, so put in one pill for each consumer.

Remember the shape in the diagram: the queue is the *only* shared state, and the library manages it.

In OpenJDK 25, `ArrayBlockingQueue` is a fixed ring buffer, protected by one `ReentrantLock` with two `Condition`s, `notEmpty` and `notFull` <a href="https://github.com/openjdk/jdk25u/blob/master/src/java.base/share/classes/java/util/concurrent/ArrayBlockingQueue.java" target="_blank" rel="noopener noreferrer"><abbr title="OpenJDK 25 source, java/util/concurrent/ArrayBlockingQueue.java">[13]</abbr></a>. So it uses the tools from [Section 3](#3-reentrantlock-a-lock-as-an-object) to build the design from [Section 1](#1-waiting-for-a-condition-wait-notify-and-guarded-blocks), and it wakes only the side whose condition changed. Two similar classes keep the same contract, with different trade-offs <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/BlockingQueue.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.concurrent.LinkedBlockingQueue and SynchronousQueue">[12]</abbr></a>:

- `LinkedBlockingQueue` can have a limit, but doesn't need one. Its source uses separate locks for the head and the tail, so a producer and a consumer don't compete for one lock.
- `SynchronousQueue` has no capacity at all: "each insert operation must wait for a corresponding remove operation by another thread". One thread hands the item directly to the other.

**See it in action.** You might be tempted to use a plain `ArrayDeque` with `synchronized`. But then *empty* and *full* become your problem again. `poll()` returns `null`, and you're back to checking in a sleep loop, or to your own `wait`/`notify`.

The blocking in a `BlockingQueue` isn't an extra. It *is* the coordination.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Design concurrent programs as **stages connected by blocking queues**. Each thread owns its own data, and the queue *transfers* that ownership, so threads don't share structures under locks. Use raw `wait`/`notify` only when no ready-made tool fits.

The cost is that each queue adds a delay between stages, and has a capacity that you need to tune. If it's too small, it slows the program down. If it's too large, it hides problems and uses a lot of memory.

You also need a plan for shutdown: poison pills, or the interruption that the [executors in the next lesson](/synapse/programming-languages/java/advanced/concurrency-high-level-and-virtual-threads) give you.

</div>

---

## 6. Mental-model summary

| Principle | Consequence |
|---|---|
| Coordination = "wait until a condition on shared state is true" | One idea under `wait`/`notify`, `Condition`, latches, semaphores, queues |
| `wait()` releases the monitor and sleeps; `notifyAll()` wakes the wait set to re-check | Guarded block: `synchronized` + `while (!cond) wait();` — always `while`, never `if` |
| Two locks + opposite acquisition order = cycle = deadlock | No exception, only silence; prevent with global lock ordering (or don't hold two) |
| A deadlock needs all four Coffman conditions | Break one: order the locks, or time out and release |
| `ReentrantLock` makes the lock an object: `tryLock(timeout)`, interruptible, several `Condition`s | Timed acquisition breaks hold-and-wait; the price is manual `finally { unlock(); }` |
| A `ReadWriteLock` shares the read lock, never the write lock | Readers run together; a writer waits for all readers to leave |
| Latch = one-shot countdown gate; semaphore = N ownerless permits; barrier = reusable team rendezvous | Check the shelf before writing a guarded block; respect each one's lifecycle |
| `BlockingQueue` packages the [Section 1](#1-waiting-for-a-condition-wait-notify-and-guarded-blocks) pattern: `put` blocks when full, `take` when empty | Stages + queues + transferred ownership beat shared structures + locks |

## 7. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `IllegalMonitorStateException: current thread is not owner` | `wait`/`notify` called without holding that object's monitor | call both inside `synchronized` on the same object |
| A woken thread finds its condition false, e.g. `NoSuchElementException` | the guard is an `if` | use `while`: wakeups are shared, late, and occasionally spurious |
| A thread waits forever after `notify()` | the one woken thread was not the one whose condition changed | use `notifyAll()` unless every waiter is interchangeable |
| The program stops, with no exception and no output | a deadlock | `jstack <pid>` shows the cycle; fix the lock ordering |
| A `ReentrantLock` is never released; later `lock()` calls hang | a return or exception skipped `unlock()` | `lock(); try { … } finally { unlock(); }` |
| Two threads back off and retry forever | livelock: they retry in step | add a random delay before the retry |
| A latch "stopped working" the second time | latches are one-shot | a `CyclicBarrier` for a reusable phase gate |
| A semaphore lets in more threads than its permits | `release()` on a path that never acquired | release only after a successful `acquire()` |
| With several consumers, some never shut down | one poison pill stops one consumer | enqueue one pill per consumer, or use executor shutdown |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "Two consumers run this. A producer adds one item and calls notifyAll(). What happens?", "input": "if (items.isEmpty()) {\n    wait();\n}\nitems.removeFirst();", "lang": "java", "options": ["One consumer takes the item; the other goes back to waiting", "One takes the item; the other calls removeFirst() on an empty queue and fails", "Neither wakes, because notifyAll() wakes only one"], "answer": "One takes the item; the other calls removeFirst() on an empty queue and fails"}
```

```quiz
{"prompt": "Thread t1 locks A, then B. Thread t2 locks B, then A. Which change removes the deadlock?", "options": ["Make t2 lock A, then B, like t1", "Make both methods synchronized", "Add Thread.sleep between the two locks"], "answer": "Make t2 lock A, then B, like t1"}
```

```quiz
{"prompt": "A worker calls lock.lock(), then throws before lock.unlock(), which is not in a finally. The worker thread ends. What does lock.tryLock() return in main afterwards?", "options": ["true: the lock is released when its thread ends", "It throws IllegalMonitorStateException", "false: the lock is still held"], "answer": "false: the lock is still held"}
```

```quiz
{"prompt": "Three worker threads must all finish round 1 before any starts round 2, for 10 rounds. Which tool fits?", "options": ["A CountDownLatch", "A CyclicBarrier", "A Semaphore with 3 permits"], "answer": "A CyclicBarrier"}
```

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 17.2 "Wait Sets and Notification" ("Every object, in addition to having an associated monitor, has an associated wait set") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.2</a>
2. `java.lang.Object.wait`, Java SE 25 API (spurious wakeups; `IllegalMonitorStateException`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#wait(long,int)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#wait(long,int)</a>
3. The `jstack` command, JDK 25 documentation — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/jstack.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/man/jstack.html</a>
4. E. G. Coffman, M. J. Elphick and A. Shoshani, "System Deadlocks", *ACM Computing Surveys* 3(2), 67–78, 1971 — <a href="https://doi.org/10.1145/356586.356588" target="_blank" rel="noopener noreferrer">https://doi.org/10.1145/356586.356588</a>
5. `java.util.concurrent.locks.ReentrantLock`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html</a>
6. *The Java Language Specification, Java SE 25*, Section 14.19 "The `synchronized` Statement" (the monitor is unlocked whether the body completes normally or abruptly) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.19" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.19</a>
7. `java.util.concurrent.locks.Lock`, Java SE 25 API (the `lock(); try { … } finally { unlock(); }` idiom) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Lock.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Lock.html</a>
8. `java.util.concurrent.locks.ReadWriteLock`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReadWriteLock.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReadWriteLock.html</a>
9. `java.util.concurrent.CyclicBarrier`, Java SE 25 API ("cyclic because it can be re-used after the waiting threads are released") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CyclicBarrier.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CyclicBarrier.html</a>
10. `java.util.concurrent.CountDownLatch`, Java SE 25 API ("a one-shot phenomenon") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CountDownLatch.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CountDownLatch.html</a>
11. `java.util.concurrent.Semaphore.release()`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Semaphore.html#release()" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Semaphore.html#release()</a>
12. `java.util.concurrent.BlockingQueue`, `LinkedBlockingQueue` and `SynchronousQueue`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/BlockingQueue.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/BlockingQueue.html</a>
13. OpenJDK 25 source, `ArrayBlockingQueue.java` (one `ReentrantLock`, `Condition`s `notEmpty` and `notFull`) — <a href="https://github.com/openjdk/jdk25u/blob/master/src/java.base/share/classes/java/util/concurrent/ArrayBlockingQueue.java" target="_blank" rel="noopener noreferrer">https://github.com/openjdk/jdk25u/blob/master/src/java.base/share/classes/java/util/concurrent/ArrayBlockingQueue.java</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Suppose that both `wait()` calls in the [Section 1](#1-waiting-for-a-condition-wait-notify-and-guarded-blocks) buffer used `if` instead of `while`, with *two* consumer threads. Which line can now throw, and in what order do the threads have to wake up?
2. Predict whether the program in [Section 2](#2-deadlock-the-price-of-multiple-locks) can ever complete normally on a lucky run. Which of the four deadlock conditions does the luck remove?
3. Suppose that one thread in the semaphore demo called `release()` twice. Predict `maxSeen`, and whether the `Semaphore` would object.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. `if` instead of `while`, with two consumers**

The line that throws is `items.removeFirst()` in `take`. This is the order that breaks it:

1. Both consumers find the buffer empty and `wait()`.
2. One item arrives, and `notifyAll()` wakes **both** consumers.
3. The first consumer that gets the lock back takes the item.
4. The second one doesn't check again, because `if` tested only once. It calls `removeFirst()` on an empty `ArrayDeque`, which throws `NoSuchElementException`.

With `while`, step 4 tests the condition again, finds the buffer empty, and waits. The [Section 1](#1-waiting-for-a-condition-wait-notify-and-guarded-blocks) anti-pattern shows the crash.

**2. Can [Section 2](#2-deadlock-the-price-of-multiple-locks)'s program get lucky?**

Yes. Without the `pause()` calls, 119 of 120 runs completed. The luck removes **circular wait**: one thread took both locks before the other took any, so no cycle formed.

**3. A semaphore released twice**

`maxSeen` can reach 4. The second `release()` adds a fourth permit, so four threads can now get in at once.

The `Semaphore` doesn't object. A permit has no owner, so any thread can release one, any number of times. The [Section 4](#4-synchronizers-countdownlatch-semaphore-cyclicbarrier) example prints `permits after one acquire and two releases: 4`.

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
