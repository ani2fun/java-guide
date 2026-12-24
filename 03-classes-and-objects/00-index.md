---
title: "Classes & Objects: Overview"
summary: Chapter 3 of the Java book, the leap to objects. Four lessons take you from procedural code to classes: defining them, hiding state behind a controlled interface, the class-vs-instance split, and the reference model (stack and heap, == vs .equals, null) behind every Java surprise. Every example is compiled and run.
prereqs: []
---

# Classes & Objects: Overview

Welcome to Chapter 3, where Java becomes object-oriented. [Control Flow](/synapse/programming-languages/java/control-flow/booleans-and-logic) gave you decisions, loops, arrays and methods, which are the building blocks of procedural code (code written as a series of steps). Now the way you design a program changes. Instead of methods that act on loose data, you bundle data and behavior together into **classes**, and build **objects** from them.

The chapter ends with the lesson that everything else rests on: the reference model. It turns the "surprises" of earlier chapters into results that you can predict.

There are four lessons, in this order:

1. [**Defining Classes & Creating Objects**](/synapse/programming-languages/java/classes-and-objects/classes-and-objects) — how a class bundles fields and methods into a blueprint, plus `new`, constructors, `this`, and independent instances.
2. [**Encapsulation & Access Modifiers**](/synapse/programming-languages/java/classes-and-objects/encapsulation-and-access-modifiers) — `private`, getters and setters that enforce invariants (rules that must always hold), the four access levels, and immutability by design.
3. [**`static` vs Instance**](/synapse/programming-languages/java/classes-and-objects/static-vs-instance) — state that the whole class shares vs state that each object owns, why a `static` method has no `this`, `static final` constants, and `static` blocks.
4. [**References, Equality & the Object Model**](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model) — the most important lesson of the chapter: stack vs heap, values vs references, `==` vs `.equals` (with the Integer cache and String pool), and `null`.

Every code block with a ▶ Run button is live. In this chapter, the most valuable habit you can build is to **draw the references**. Whenever an example aliases two variables or compares two objects, sketch which variables point at which heap objects. Do that before you predict the output. The reference-model lesson gives you that picture explicitly.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>
