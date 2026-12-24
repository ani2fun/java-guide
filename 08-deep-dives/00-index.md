---
title: "Deep Dives: Overview"
summary: "Optional, blog-style deep dives that take one surprising Java behavior and explain it from first principles, with runnable code and, in some, interactive labs you can play with right in the page. They sit beside the main book: read any of them whenever its topic comes up."
essential: false
prereqs: []
---

# Deep Dives: Overview

The main chapters of this book move in a straight line: each lesson builds on the one before it. This chapter is different. Each deep dive is a **stand-alone story** about one surprising thing Java does. It starts from first principles, and its code runs, so you can change it and run it again.

Some deep dives also have **interactive labs** built into the page. There you can flip switches, run experiments and break things, then read the real Java code that does the same.

Read them in any order, whenever the topic comes up. Each one says which lessons it assumes.

1. [**Why Does 0.1 + 0.2 = 0.30000000000000004 in Java?! And How Big Banks Actually Count Money**](/synapse/programming-languages/java/deep-dives/floating-point-and-money): how a `double` stores decimals, and why some of them can never be exact. Then the two ways real payment systems keep every cent: `long` cents, and `BigDecimal` with banker's rounding.
2. [**Why Does 120 + 10 = -126 in Java?! The Secret Life of Bits**](/synapse/programming-languages/java/deep-dives/byte-overflow-and-twos-complement): how 8 switches store negative numbers with two's complement. You'll see the hidden cast inside `big += 10` that wraps 130 to −126, and how `& 0xFF` gets the 130 back for colours, network addresses and files. Then the same cliff at 32 bits: why `Math.abs(key.hashCode()) % n` crashes, and the counters that overflowed in production.
3. [**Why Does the Same Java Code Get Faster While It Runs? The Interpreter, the JIT and Lazy Class Loading**](/synapse/programming-languages/java/deep-dives/interpreter-jit-and-class-loading): what the JVM does after `javac`. Bytecode is the instruction set of a pretend CPU, and the interpreter acts it out. The JIT compiles hot methods to machine code during the run, then throws that code away again when a bet goes wrong.
4. [**Why Does the Stack Trace Blame the Wrong Method? Reading Stack Traces and Using the Debugger**](/synapse/programming-languages/java/deep-dives/stack-traces-and-the-debugger): why the top frame is where a problem was noticed, not where it began. You'll walk down the frames to the line that made the bad value, and read chained exceptions. You'll also see what breakpoints, stepping and the debugger do.
5. [**Why Does Splitting $115 Three Ways Lose a Cent? Integer Division, Remainders and Rounding for Money**](/synapse/programming-languages/java/deep-dives/integer-division-and-splitting-money): why dividing too early loses money, and why integer division gives you two numbers. You'll hand out leftover cents to the first or the last people without an off-by-one. Then you'll round negative amounts, and do banker's rounding in plain `long`s.

Every code block with a ▶ Run button is live: it compiles and runs real Java, and the output printed under it is what a run produced. The labs are real too. They compute with the same arithmetic Java uses, so the numbers they show are the numbers Java prints.
