---
title: "First Steps: Overview"
summary: Chapter 1 of the Java book, for readers with zero programming background. In five lessons you go from "what is a program?" to a working interactive program. You'll compile and run code, meet values and the eight primitives, learn arithmetic and its traps, work with text, and handle input and output. Every example is compiled and run, and every compiler error is real.
prereqs: []
---

# First Steps: Overview

Welcome to Chapter 1, the very beginning. It assumes that you've **never programmed before**, in any language. By the end of these five lessons, you'll have written, compiled and run real Java. Your programs will do arithmetic, build text, read what a person types, and print answers back.

Along the way, you'll meet the idea that runs through the whole book: Java checks your program **twice**. The compiler checks it when it reads your code, and the JVM checks it again when it runs your program. You'll learn to read both kinds of message.

There are five lessons, in this order:

1. [**What Java Is & Running Code**](/synapse/programming-languages/java/first-steps/what-java-is-and-running-code) — what a program is, how you compile and then run it (`javac` and the JVM), and why `public static void main` looks the way it does. You also meet `println`, the command that lets a program talk back.
2. [**Variables & Primitive Types**](/synapse/programming-languages/java/first-steps/variables-and-primitive-types) — how to name values so you can reuse them, what static typing means, and the eight built-in types: whole numbers, decimals, true/false, and single characters.
3. [**Numbers & Arithmetic**](/synapse/programming-languages/java/first-steps/numbers-and-arithmetic) — the operators, why integer division truncates (drops the fraction), and why an `int` can silently wrap past its range to a negative number.
4. [**Strings, the Basics**](/synapse/programming-languages/java/first-steps/strings-the-basics) — how to build and reshape text, why a String can never change, and why comparing text with `==` instead of `.equals` is a trap.
5. [**Input & Output**](/synapse/programming-languages/java/first-steps/input-and-output) — how to format output with `printf`, read typed input with `Scanner`, turn text into numbers, and write a first interactive program.

Every code block with a ▶ Run button is live. Click it, change the code, and run it again.

The fastest way to learn in this chapter is to **change examples that work**. Change a number, swap a word, or break something on purpose, and see what the compiler or the JVM says. You can't harm anything. The worst that can happen is an error message, and these lessons teach you to read those too.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>
