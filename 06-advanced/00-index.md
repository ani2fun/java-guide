---
title: "Advanced & Idiomatic: Overview"
summary: Chapter 6 of the Java book: functional Java, concurrency and the memory model, I/O, modern idioms, shipping and localization. Covers the Streams API, threads and the happens-before rule, high-level concurrency and virtual threads, the JIT and GC, NIO.2 files, how the modern features combine into data-oriented design, testing, builds and packaging, and localization with Locale, resource bundles and MessageFormat. Every example is compiled and run.
prereqs: []
---

# Advanced & Idiomatic: Overview

Welcome to Chapter 6, the last big step. You now know the full language and the standard library. These nine lessons cover what separates competent Java from idiomatic Java that's ready for production:

- processing data declaratively with streams
- the hard parts of concurrency: races, coordination, and the Java Memory Model
- how the JVM runs your code and reclaims its memory
- modern file I/O
- how the modern features of the type system combine into one consistent style
- the testing, tooling and packaging that get your code to users
- localization, so that your code speaks its readers' languages

There are nine lessons, in this order:

1. [**Functional Java & the Streams API**](/synapse/programming-languages/java/advanced/functional-java-and-streams) — lazy pipelines, collectors, `Optional`, and the danger in parallel streams.
2. [**Concurrency: the Basics**](/synapse/programming-languages/java/advanced/concurrency-the-basics) — what a thread is, race conditions, `synchronized`, and happens-before.
3. [**Concurrency: Coordination**](/synapse/programming-languages/java/advanced/concurrency-coordination) — `wait`/`notify`, a real deadlock and two ways out of it, `ReentrantLock`, latches, semaphores, and `BlockingQueue`.
4. [**Concurrency: High-Level & Virtual Threads**](/synapse/programming-languages/java/advanced/concurrency-high-level-and-virtual-threads) — executors, atomics, `CompletableFuture`, and virtual threads.
5. [**The Java Memory Model & Performance**](/synapse/programming-languages/java/advanced/the-java-memory-model-and-performance) — `volatile`, happens-before in depth, safe publication, the JIT, and garbage collection.
6. [**I/O, Files & NIO.2**](/synapse/programming-languages/java/advanced/io-files-and-nio2) — `Path`/`Files`, two different things called "stream", and bytes vs characters.
7. [**Modern Java Idioms & the Type System**](/synapse/programming-languages/java/advanced/modern-java-idioms) — records + sealed + patterns as one data-oriented design.
8. [**Testing, Tooling & Packaging**](/synapse/programming-languages/java/advanced/testing-tooling-and-packaging) — JUnit 5, build tools, dependencies, and executable JARs.
9. [**Localization**](/synapse/programming-languages/java/advanced/localization) — `Locale`, `NumberFormat`, localized dates, resource bundles, and `MessageFormat`.

Every code block with a ▶ Run button is live. Some behavior changes from run to run, or needs a whole project. For those cases, the concurrency, performance and tooling lessons show real captured runs instead (a data race, JIT and GC logs, a `mvn test` summary).

The habit that matters most in this chapter is **knowing the cost**. Streams, parallelism, immutability and abstractions all have trade-offs. Good judgment means that you choose among them deliberately.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>
