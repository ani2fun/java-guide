---
title: "Core Libraries & Data Structures: Overview"
summary: Chapter 4 of the Java book: the standard data structures, and the contracts that make objects work inside them. Covers strings in depth and StringBuilder, the Collections Framework (List, Set, Map), the equals/hashCode contract, generics and type erasure, enums, records and sealed types for precise data modeling, and the java.time API for dates, times and time zones. Every example is compiled and run.
prereqs: []
---

# Core Libraries & Data Structures: Overview

Welcome to Chapter 4. You now know [the object model](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model). These seven lessons introduce the parts of the standard library that you'll use every day: collections that grow, collections that find things by hashing, and collections that stay sorted. They also cover the *contracts* (rules a class promises to follow) that make your own types behave correctly inside those collections.

Two ideas run through the chapter:

- A collection is only as good as the `equals`/`hashCode` of what you put in it.
- The modern type tools (generics, records, sealed) let you model data so that the compiler catches mistakes for you.

There are seven lessons, in this order:

1. [**Strings in Depth**](/synapse/programming-languages/java/core-libraries/strings-in-depth) — the cost of immutability, `StringBuilder`, interning, formatting, and text blocks.
2. [**The Collections Framework**](/synapse/programming-languages/java/core-libraries/the-collections-framework) — `List` and programming to the interface, the `Iterator`, and how to choose an implementation.
3. [**Sets & Maps**](/synapse/programming-languages/java/core-libraries/sets-and-maps) — uniqueness and key→value lookup, hash buckets vs ordering, and the counting idiom.
4. [**equals & hashCode**](/synapse/programming-languages/java/core-libraries/equals-and-hashcode) — the contract that lets you use objects as set elements and map keys.
5. [**Generics**](/synapse/programming-languages/java/core-libraries/generics) — type parameters, bounds, wildcards (PECS), and type erasure.
6. [**Enums & Records**](/synapse/programming-languages/java/core-libraries/enums-and-records) — fixed sets of constants, immutable data carriers, and a first look at `sealed`.
7. [**Dates & Times**](/synapse/programming-languages/java/core-libraries/dates-and-times) — `LocalDate` and the related classes, `Period` vs `Duration`, time zones, daylight saving, and `DateTimeFormatter`.

Every code block with a ▶ Run button is live. The most valuable habit in this chapter is to **respect the contracts**. Whenever you put your own type into a `HashSet`, or use it as a `HashMap` key, ask whether its `equals`/`hashCode` are correct. Better still, use a `record`, which gets them right for free.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>
