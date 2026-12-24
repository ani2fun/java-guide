---
title: Java
summary: A single, progressive Java book that takes you from absolute beginner to advanced. Thirty-seven lessons in six chapters, read in strict order. Each one derives the language's behaviour from one core idea instead of listing features. Every example is compiled and run, and every section explains the mechanics, shows them in action and earns its rule, so you can re-derive each rule yourself. The throughline: the compiler is a proof-checker you run before your program ever touches data.
prereqs: []
---

# Java

Most Java tutorials hand you a pile of features and ask you to remember them. This one does the opposite. It finds the **one generative idea** underneath each topic, the idea that produces the rest. Then it shows every rule as a *consequence* of that idea.

By the end of each lesson, you should be able to work the rules out again yourself, not only recite them. You should also be able to predict what a snippet prints, or *whether it even compiles*, before you run it.

The book is a single text, meant to be read from top to bottom. It starts by assuming **you've never written a line of code in any language**. It ends on concurrency, the memory model and modern idioms.

Early lessons introduce every term before using it. Later lessons assume you've done the earlier ones, and move at a fluent reader's pace.

The standard of explanation never changes: every claim is backed by code that was compiled and run, and every rule comes with its cost.

One idea runs from the first page to the last: **Java checks your program twice, at compile time and at run time, and the two stages fail in different ways**. So learning to read both kinds of message is learning the language.

## Reading conventions

- **Every code block with a Run button is real.** Synapse compiles and runs it in a sandboxed **Java 25 (OpenJDK)** runner. Click ▶ Run, edit the code, and run it again. The `Output:` block below it shows the output we verified.
- **When the lesson is a compile error, the block is labelled `Compiler error:`**. It shows the real message from `javac`, because in Java, many of the most important lessons happen *before* the program runs.
- **Blocks without a Run button are deliberate.** Some are short fragments. Others are programs or commands the sandbox can't run, for example because they need keyboard input. Their output is still shown, and still real.
- **Every lesson is built on a thesis** (one central claim), stated in its first paragraph. Its sections then follow a fixed rhythm:
  - concept → code → verified output
  - analysis ("what happened") → how it works (why it must be so)
  - **See it in action** → 💡 **Key Point**

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

This note repeats, word for word, at the top of the overviews of Chapters 1 to 6, so you can skip it when you meet it again.

---

## The six chapters

The book climbs through six chapters. Earlier chapters are prerequisites for later ones, and the topics that matter most come back later at greater depth. This is the **spiral**. For example, `==` vs `.equals` comes up three times:

- Chapter 1 introduces it gently, with strings.
- Chapter 3 treats it rigorously, as part of the "object model".
- Chapter 4 returns to it with the `equals`/`hashCode` contract.

Each pass refers back to the earlier ones instead of teaching them again.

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
flowchart TD
  T0["Chapter 1 — First Steps<br/>values · numbers · text · input/output"]
  T1["Chapter 2 — Control Flow<br/>booleans · if · loops · arrays · methods"]
  T2["Chapter 3 — Classes &amp; Objects<br/>classes · encapsulation · the reference model"]
  T3["Chapter 4 — Core Libraries &amp; Data Structures<br/>strings · collections · generics · equals/hashCode"]
  T4["Chapter 5 — Robust OOP &amp; Error Handling<br/>inheritance · interfaces · exceptions · lambdas"]
  T5["Chapter 6 — Advanced &amp; Idiomatic<br/>streams · concurrency · the memory model"]
  T0 --> T1 --> T2 --> T3 --> T4 --> T5
  T0 -. "compile-time vs run-time" .-> T4
  T2 -. "references deepen" .-> T3
  style T0 fill:#fef9c3,stroke:#eab308
```

---

## Curriculum map

**Chapter 1: First Steps** *(zero programming background)*. You compile and run your first program, and work with values, numbers, text, and I/O.

1. [What Java Is & Running Code](/synapse/programming-languages/java/first-steps/what-java-is-and-running-code)
2. [Variables & Primitive Types](/synapse/programming-languages/java/first-steps/variables-and-primitive-types)
3. [Numbers & Arithmetic](/synapse/programming-languages/java/first-steps/numbers-and-arithmetic)
4. [Strings, the Basics](/synapse/programming-languages/java/first-steps/strings-the-basics)
5. [Input & Output](/synapse/programming-languages/java/first-steps/input-and-output)

**Chapter 2: Control Flow** *(beginner)*. You make decisions, repeat work, and write your first real programs.

6. [Booleans & Logic](/synapse/programming-languages/java/control-flow/booleans-and-logic)
7. [Conditionals](/synapse/programming-languages/java/control-flow/conditionals)
8. [Loops](/synapse/programming-languages/java/control-flow/loops)
9. [Loop Control & Patterns](/synapse/programming-languages/java/control-flow/loop-control-and-patterns)
10. [Arrays](/synapse/programming-languages/java/control-flow/arrays)
11. [Methods](/synapse/programming-languages/java/control-flow/methods)

**Chapter 3: Classes & Objects** *(early intermediate: the OOP leap)*. You move from procedural code to objects, and learn the reference model underneath.

12. [Defining Classes & Creating Objects](/synapse/programming-languages/java/classes-and-objects/classes-and-objects)
13. [Encapsulation & Access Modifiers](/synapse/programming-languages/java/classes-and-objects/encapsulation-and-access-modifiers)
14. [`static` vs Instance](/synapse/programming-languages/java/classes-and-objects/static-vs-instance)
15. [References, Equality & the Object Model](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model)

**Chapter 4: Core Libraries & Data Structures** *(intermediate)*. You learn the standard data structures, and the contracts that make objects usable in them.

16. [Strings in Depth](/synapse/programming-languages/java/core-libraries/strings-in-depth)
17. [The Collections Framework](/synapse/programming-languages/java/core-libraries/the-collections-framework)
18. [Sets & Maps](/synapse/programming-languages/java/core-libraries/sets-and-maps)
19. [`equals` & `hashCode`](/synapse/programming-languages/java/core-libraries/equals-and-hashcode)
20. [Generics](/synapse/programming-languages/java/core-libraries/generics)
21. [Enums & Records](/synapse/programming-languages/java/core-libraries/enums-and-records)
22. [Dates & Times](/synapse/programming-languages/java/core-libraries/dates-and-times)

**Chapter 5: Robust OOP & Error Handling** *(intermediate → advanced)*. You learn the full object model: polymorphism, abstraction, errors, and the bridge to functional Java.

23. [Inheritance & Polymorphism](/synapse/programming-languages/java/robust-oop/inheritance-and-polymorphism)
24. [Abstract Classes & Interfaces](/synapse/programming-languages/java/robust-oop/abstract-classes-and-interfaces)
25. [Exceptions](/synapse/programming-languages/java/robust-oop/exceptions)
26. [Nested & Anonymous Classes; Lambdas](/synapse/programming-languages/java/robust-oop/nested-and-anonymous-classes-and-lambdas)
27. [Sealed Classes & Pattern Matching](/synapse/programming-languages/java/robust-oop/sealed-classes-and-pattern-matching)
28. [Packages, Modules & the Build](/synapse/programming-languages/java/robust-oop/packages-modules-and-the-build)

**Chapter 6: Advanced & Idiomatic** *(advanced)*. You learn functional Java, concurrency and the memory model, I/O, modern idioms, shipping, and localization.

29. [Functional Java & the Streams API](/synapse/programming-languages/java/advanced/functional-java-and-streams)
30. [Concurrency: the Basics](/synapse/programming-languages/java/advanced/concurrency-the-basics)
31. [Concurrency: Coordination](/synapse/programming-languages/java/advanced/concurrency-coordination)
32. [Concurrency: High-Level & Virtual Threads](/synapse/programming-languages/java/advanced/concurrency-high-level-and-virtual-threads)
33. [The Java Memory Model & Performance](/synapse/programming-languages/java/advanced/the-java-memory-model-and-performance)
34. [I/O, Files & NIO.2](/synapse/programming-languages/java/advanced/io-files-and-nio2)
35. [Modern Java Idioms & the Type System](/synapse/programming-languages/java/advanced/modern-java-idioms)
36. [Testing, Tooling & Packaging](/synapse/programming-languages/java/advanced/testing-tooling-and-packaging)
37. [Localization](/synapse/programming-languages/java/advanced/localization)

**Chapter 7: Next Steps** *(optional, after the book)*. This is where to go once the language is yours. It isn't part of the strict reading order.

- [Java Backend Engineer Roadmap](/synapse/programming-languages/java/next-steps/java-backend-engineer-roadmap): a module-by-module path from this book to a job-ready backend developer, then on to senior, staff and principal engineer.

**Chapter 8: Deep Dives** *(optional, in any order)*. Each one is a stand-alone story about one surprising thing Java does, and says which lessons it assumes.

- [Why Does 0.1 + 0.2 = 0.30000000000000004 in Java?!](/synapse/programming-languages/java/deep-dives/floating-point-and-money): how a `double` stores decimals, and how payment systems keep every cent.
- [Why Does 120 + 10 = -126 in Java?!](/synapse/programming-languages/java/deep-dives/byte-overflow-and-twos-complement): two's complement, hidden casts and overflow.
- [Why Does the Same Java Code Get Faster While It Runs?](/synapse/programming-languages/java/deep-dives/interpreter-jit-and-class-loading): the interpreter, the JIT and lazy class loading.
- [Why Does the Stack Trace Blame the Wrong Method?](/synapse/programming-languages/java/deep-dives/stack-traces-and-the-debugger): reading stack traces and using the debugger.
- [Why Does Splitting $115 Three Ways Lose a Cent?](/synapse/programming-languages/java/deep-dives/integer-division-and-splitting-money): integer division, remainders and rounding for money.

---

## Three reading paths

**Path A: Your first programming language ever.** Start at lesson 1 and walk straight through. Don't skip ahead: each lesson assumes the one before it. Type in every example, then change it. Predict the new output, or whether it still compiles, before you run it.

At first, Chapters 1–2 are the whole game: values, decisions, loops, methods. Everything after that is built on them.

**Path B: You program in another language, but you're new to Java.** Skim Chapter 1 for the syntax and the surprises: integer division truncates, `int` overflow wraps silently, and `==` differs from `.equals`. Then slow down at **Chapter 3: Classes & Objects**.

Java differs most from scripting languages in two places: the reference model (stack vs heap, values vs references, aliasing) and the equality/`hashCode` contract. That's also where assumptions from other languages cause the subtlest bugs.

**Path C: You know Java, and want to fill gaps.** Use the chapter map to find where your knowledge ends, and read forward from there. These deep passes pay off most:

- the object model (lesson 15)
- `equals`/`hashCode` (19)
- generics and erasure (20)
- the Streams API (29)
- concurrency with the memory model (30–33)

---

## A note on the runner

Every runnable block compiles and runs in an isolated **Java 25 (OpenJDK)** sandbox. There's no setup, no install and nothing to break. The sandbox compiles your code as a class named `Main`, so the examples here use that name.

Each block runs on its own, and nothing carries over from one block to the next. So self-contained examples repeat any setup they need.

You need to sign in to run code, and your runs count against an hourly quota.

One limit matters early: the sandbox can't pause to read keyboard input. So the interactive `Scanner(System.in)` programs in [Input & Output](/synapse/programming-languages/java/first-steps/input-and-output) have no Run button. Each one is paired with a runnable twin that reads from a fixed source.

You do **not** need Java installed on your computer to read this book. By Chapter 6, though, you'll want it: [Testing, Tooling & Packaging](/synapse/programming-languages/java/advanced/testing-tooling-and-packaging), near the end of the book, works with the command-line tools.
