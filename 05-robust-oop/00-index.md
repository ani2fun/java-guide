---
title: "Robust OOP & Error Handling: Overview"
summary: Chapter 5 of the Java book: the full object model, and the tools for robust, well-structured programs. Covers inheritance and dynamic dispatch, abstract classes and interfaces, exceptions, lambdas and functional interfaces, sealed types with pattern matching, and how real projects are packaged and built. Every example is compiled and run.
prereqs: []
---

# Robust OOP & Error Handling: Overview

Welcome to Chapter 5. Here you complete the object model, and meet Java's tools for modern, functional, well-structured code. In this chapter, you'll:

- specialize types with [inheritance](/synapse/programming-languages/java/robust-oop/inheritance-and-polymorphism), and watch polymorphism pick the right behavior at run time
- define contracts with abstract classes and interfaces
- handle failure deliberately with exceptions
- turn behavior into values with lambdas
- model closed sets of data with sealed types, and take them apart with pattern matching
- learn how packages, modules and build tools organize and ship real code

There are six lessons, in this order:

1. [**Inheritance & Polymorphism**](/synapse/programming-languages/java/robust-oop/inheritance-and-polymorphism) — `extends`, overriding, `super`, dynamic dispatch, `final`, and the `Object` methods.
2. [**Abstract Classes & Interfaces**](/synapse/programming-languages/java/robust-oop/abstract-classes-and-interfaces) — abstract methods, interfaces, `default` methods, and why a class extends one class but implements many interfaces.
3. [**Exceptions**](/synapse/programming-languages/java/robust-oop/exceptions) — checked vs unchecked, `try`/`catch`/`finally`, custom exceptions, and try-with-resources.
4. [**Nested & Anonymous Classes; Lambdas**](/synapse/programming-languages/java/robust-oop/nested-and-anonymous-classes-and-lambdas) — nested classes, anonymous classes, lambdas, functional interfaces, and method references.
5. [**Sealed Classes & Pattern Matching**](/synapse/programming-languages/java/robust-oop/sealed-classes-and-pattern-matching) — `sealed`, pattern matching for `instanceof`, switch patterns, and record patterns.
6. [**Packages, Modules & the Build**](/synapse/programming-languages/java/robust-oop/packages-modules-and-the-build) — packages and the classpath, the module system (JPMS), JAR files, and Maven/Gradle.

Every code block with a ▶ Run button is live. The final lesson works with whole projects, so most of its examples are real terminal sessions instead.

The most valuable habit you can build in this chapter is to **ask "what's the right tool for this shape of problem"**. Inheritance, interfaces and sealed types each fit a different situation. Much of good design is choosing well between them.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>
