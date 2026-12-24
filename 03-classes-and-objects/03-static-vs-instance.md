---
title: static vs Instance
summary: static members belong to the class, as one shared copy, while instance members belong to each object. A static method has no this, so it can't touch instance fields. static final makes shared constants, and a static block sets up class state once, lazily, when the class is first used. Every distinction is shown with verified output.
prereqs: []
---

# `static` vs Instance — the Class vs the Object

You've used `static` since `main`, and you met it again on helper methods. Now it's time to define it precisely. A **`static`** member (a field or method) belongs to the **class itself**, so there's exactly one copy, and everything shares it. An **instance** member belongs to each **object**, so every `new` gets a fresh copy.

That one distinction decides where a value lives, who can see it, and what a method can touch. A `static` method has no object. That means it has no `this`, so it can't reach instance fields.

The same keyword also gives you **constants** for the whole class (`static final`), and class setup that runs once (a `static` block).

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- A **`static`** member belongs to the **class**, as one shared copy, while an **instance** member belongs to each **object**.
- A `static` method has no `this`, so it can't touch instance fields.
- The same keyword gives you **constants** for the whole class (`static final`), and class setup that runs once.

</div>

This lesson takes a deeper look at [the `static` you've used on methods](/synapse/programming-languages/java/control-flow/methods), and compares it with the [instance state of objects](/synapse/programming-languages/java/classes-and-objects/classes-and-objects). Every output below came from compiling and running the code.

**You'll be able to:** predict the value of a `static` field after several objects are built, and name which fields the objects share; fix `non-static variable … cannot be referenced from a static context`, and decide whether a method should be `static`; write a `static final` constant, and explain why reading it may leave its class uninitialized; predict the order in which static initializers, instance initializers and constructor bodies run.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

- [`static` vs Instance — the Class vs the Object](#static-vs-instance--the-class-vs-the-object)
  - [Table of contents](#table-of-contents)
  - [1. `static` fields are shared](#1-static-fields-are-shared)
  - [2. `static` vs instance methods](#2-static-vs-instance-methods)
  - [3. `static final` constants](#3-static-final-constants)
  - [4. `static` initialization blocks](#4-static-initialization-blocks)
  - [5. Instance initializers and the order of construction](#5-instance-initializers-and-the-order-of-construction)
  - [6. Mental-model summary](#6-mental-model-summary)
  - [7. Gotcha checklist](#7-gotcha-checklist)
  - [✅ Check yourself](#-check-yourself)
  - [📚 Sources](#-sources)
  - [Your Turn](#your-turn)

---

## 1. `static` fields are shared

Java stores a `static` field on the **class**, so every object sees the same one. It stores an instance field on each **object**, so each object has its own. Here, all the widgets share `count` (how many widgets exist), while each widget has its own `id`:

```java run
import static java.lang.IO.println;

class Widget {
    static int count = 0;   // one copy, shared by all Widgets
    int id;                 // a separate copy in each Widget

    Widget() {
        count++;
        id = count;
    }
}

public class Main {
    public static void main(String[] args) {
        Widget a = new Widget();
        Widget b = new Widget();
        Widget c = new Widget();
        println("ids: " + a.id + " " + b.id + " " + c.id);
        println("count: " + Widget.count);
    }
}
```

**Output:**
```
ids: 1 2 3
count: 3
```

```d2
direction: right

cls: "class Widget\nstatic count = 3   (one shared copy)" {
  shape: package
}
a: "a : Widget\nid = 1" { shape: rectangle }
b: "b : Widget\nid = 2" { shape: rectangle }
c: "c : Widget\nid = 3" { shape: rectangle }

a -> cls
b -> cls
c -> cls
```

**Analysis.** Each constructor increased the one shared `count` (`1`, `2`, `3`), and copied it into its own `id`. So the three widgets have different ids, `1, 2, 3`. But `count` is a single value, `3`, which you reach through the class as `Widget.count`.

The diagram shows three objects, each with its own `id`. All of them point at one class, which holds the single `count`.

A `static` field has exactly one copy, however many objects exist, even if there are none <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.3.1.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.3.1.1">[1]</abbr></a>. It lives with the class. Java creates an instance field with each object, on that object. So `Widget.count` names the class's copy, and `a.id` names the copy in that object.

**See it in action.** All the objects share the static field, so a change through *any* path shows up for *everyone*. `count` reached `3` because three different constructor calls all increased the same variable. That's the useful part (one tally for the whole class). It's also the danger (shared state that any instance can change).

**Watch out: a `static` field read through an object.** Java lets you write `a.count`, which looks like a field of `a`. It isn't:

```java run
import static java.lang.IO.println;

class Widget {
    static int count = 0;
    Widget() { count++; }
}

public class Main {
    public static void main(String[] args) {
        Widget a = new Widget();
        Widget b = new Widget();
        println(a.count + " " + b.count + " " + Widget.count);
    }
}
```

**Output:**
```
2 2 2
```

`a.count`, `b.count` and `Widget.count` are all one variable. If you compile with `javac -Xlint:static`, javac warns: `static variable should be qualified by type name, Widget, instead of by an expression`. Write `Widget.count`, so that the reader can see it's shared.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use a `static` field for state that belongs to the class as a whole, such as a counter, a shared cache or a registry. Use an instance field for anything that differs from object to object.

The cost of `static` state that can change comes from sharing it, because it acts as a global variable. A change from anywhere shows up everywhere, which makes the code hard to reason about. It's also unsafe when several threads change it at once. [Concurrency: the Basics](/synapse/programming-languages/java/advanced/concurrency-the-basics) comes back to that.

</div>

---

## 2. `static` vs instance methods

An instance method runs *on an object*, so it reaches that object's fields through the implicit `this`. A `static` method runs *on the class*. It has no object and no `this`, so there are no instance fields for it to reach.

```java run
import static java.lang.IO.println;

class Widget {
    static int count = 0;
    int id;
    Widget() { count++; id = count; }

    void describe() { println("id " + id + " of " + count); }  // instance: sees both
    static int total() { return count; }                                   // static: only static
}

public class Main {
    public static void main(String[] args) {
        new Widget();
        Widget w = new Widget();
        w.describe();
        println(Widget.total());
    }
}
```

**Output:**
```
id 2 of 2
2
```

**Analysis.** Compare the two methods:

- `describe()` is an instance method, and we called it on `w`. So it sees both `w.id` (`2`) and the shared `count` (`2`).
- `total()` is `static`, and we called it as `Widget.total()`, with no object. It can read `count`, because `count` is also `static`. But it has no `id` to read.

Instance methods can touch everything. Static methods can touch only static members, unless someone hands them an object.

An instance method receives a hidden `this`. When you write a field name on its own, Java looks for it on that `this`. A `static` method has no `this` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.3.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.4.3.2">[2]</abbr></a>, so there's nowhere to look for an *instance* field, and the compiler rejects the code.

**See it in action.** If you read an instance field from a static method, you get a compile error:

```java run
import static java.lang.IO.println;

class Widget {
    int id = 5;
    static void show() {
        println(id);
    }
}

public class Main {
    public static void main(String[] args) {
        Widget.show();
    }
}
```

**Compiler error:**
```
Main.java:6: error: non-static variable id cannot be referenced from a static context
        println(id);
                ^
1 error
```

`show()` is `static`, so there's no `this`, and no particular widget whose `id` it could print. `this.id` doesn't help either. javac says `non-static variable this cannot be referenced from a static context`.

You met the same rule when `Rectangle.area()` failed in [Classes & Objects](/synapse/programming-languages/java/classes-and-objects/classes-and-objects): instance state needs an instance. A static method *can* read `w.id` if it gets a `Widget w` as a parameter.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Make a method `static` when it doesn't depend on any one object's state, such as a utility that works only from its arguments. Make it an instance method when it works on the fields of `this` object.

If you choose wrong, the cost is a compile error as soon as a static method reaches for instance state. The payoff is a signature that tells the truth. A `static` method clearly needs no object, so you can call it without making one.

</div>

---

## 3. `static final` constants

Combine `static` (one shared copy) with `final` (assigned once, and never reassigned), and you get a **constant**: a single value for the whole class that you can't replace. By convention, you name constants in `UPPER_SNAKE_CASE`.

```java run
import static java.lang.IO.println;

class Circle {
    static final double PI = 3.14159;
    double radius;
    Circle(double radius) { this.radius = radius; }
    double area() { return PI * radius * radius; }
}

public class Main {
    public static void main(String[] args) {
        Circle c = new Circle(2.0);
        println(c.area());
        println(Circle.PI);
    }
}
```

**Output:**
```
12.56636
3.14159
```

**Analysis.** `PI` is one shared value, because there's no point in giving every circle its own copy of a constant. `final` means that nothing can change it. `area()` reads it like any other field, and `Circle.PI` reads it through the class. (The JDK already has a more precise one, `Math.PI`.)

So `static` means one copy, and `final` means that you can't reassign it once it's initialized. Some of these fields need a closer look.

Take a `static final` field of a primitive type or `String`, and set it to a compile-time constant (a value that javac can work out by itself), such as `100`. That's called a **constant variable** <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.12.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.12.4">[3]</abbr></a>. javac copies its value into every place that reads it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-13.html#jls-13.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 13.1">[4]</abbr></a>. [Section 4](#4-static-initialization-blocks) shows what follows from that.

**See it in action.** If you try to reassign a `static final` field, javac rejects it, as it does for an instance `final` field:

```java run
class Config {
    static final int MAX = 100;
    static void raise() { MAX = 200; }
}

public class Main {
    public static void main(String[] args) { }
}
```

**Compiler error:**
```
Main.java:3: error: cannot assign a value to static final variable MAX
    static void raise() { MAX = 200; }
                          ^
1 error
```

`MAX` is `static final`, and its declaration already set it, so `raise()` won't compile when it tries to change it. No method can move a constant.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `static final` for fixed, shared values: limits, conversion factors, and configuration that never changes at run time. Name them in `UPPER_SNAKE_CASE`, so readers know that they're constants.

For values that are truly fixed, there's no cost. You do need the discipline to save it for things that never vary. If a `static final` value later needs to vary, you have to redesign.

</div>

---

## 4. `static` initialization blocks

You can set a field to a simple value on the line that declares it. But sometimes a class's `static` state needs *computation* to set up. For that, write a **`static` block**, `static { … }`. It does the work once, when Java initializes the class <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.7">[5]</abbr></a>.

```java run viz=array:SQUARES
import static java.lang.IO.println;

class Lookup {
    static final int[] SQUARES = new int[5];
    static {
        for (int i = 0; i < SQUARES.length; i++) {
            SQUARES[i] = i * i;
        }
        println("static block ran");
    }
}

public class Main {
    public static void main(String[] args) {
        println("main start");
        println(Lookup.SQUARES[3]);
        println(Lookup.SQUARES[4]);
    }
}
```

**Output:**
```
main start
static block ran
9
16
```

**Analysis.** Look at the order: `main start` printed *first*, and only then `static block ran`. Java doesn't initialize the `Lookup` class until something first *uses* it, which happens when `main` reaches `Lookup.SQUARES`.

At that point, the `static` block ran once and filled `SQUARES` (`0, 1, 4, 9, 16`). The reads that followed returned `9` and `16`. Think of a `static` block as a constructor for state that belongs to the class.

Java initializes a class **lazily**, which means at the last moment: immediately before the first of these <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.4.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 12.4.1">[6]</abbr></a>:

- Something creates an object of the class.
- Something calls a `static` method of the class.
- Something assigns a `static` field of the class.
- Something reads a `static` field of the class that is **not** a constant variable ([Section 3](#3-static-final-constants)).

During class initialization, Java sets up all `static` fields and runs any `static` blocks from top to bottom, in the exact order they appear in your code. Crucially, this happens **only once** per class <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.4.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 12.4.2">[7]</abbr></a>. Think of it this way: object construction happens every time you create a new instance, whereas class initialization is a one-time setup for the class itself. Because Java initializes the class holding `main` before starting `main` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.1.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 12.1.3">[8]</abbr></a>, any `static` block inside `Main` will execute—and print its output—before the very first line of `main` runs.

**See it in action.** The single `static block ran` line proves that the block runs only once. `main` used `Lookup` twice (`SQUARES[3]` and `SQUARES[4]`), yet the block ran only one time.

You can see the effect of the last rule in the list. When you read a constant variable, Java doesn't initialize its class, because javac has already copied the value into the code that reads it:

```java run
import static java.lang.IO.println;

class Config {
    static final int MAX = 100;
    static int calls = 0;
    static {
        println("Config initialized");
    }
}

public class Main {
    public static void main(String[] args) {
        println(Config.MAX);
        println("after MAX");
        println(Config.calls);
    }
}
```

**Output:**
```
100
after MAX
Config initialized
0
```

`Config.MAX` printed `100` with no initialization, because javac had already compiled the `100` into `Main`. `Config.calls` isn't a constant. So reading it initialized `Config`, and the block printed first.

**Watch out: a `static` block that throws.** A `static` block runs where something first uses the class, so if it fails, the failure shows up there too, wrapped in a new error:

```java run
import static java.lang.IO.println;

class Table {
    static int[] cells = new int[2];
    static {
        println("filling");
        cells[5] = 1;
    }
}

public class Main {
    public static void main(String[] args) {
        println("start");
        println(Table.cells.length);
    }
}
```

**Output** *(prints `start` and `filling`, then a thrown exception):*
```
start
filling
Exception in thread "main" java.lang.ExceptionInInitializerError
	at Main.main(Main.java:14)
Caused by: java.lang.ArrayIndexOutOfBoundsException: Index 5 out of bounds for length 2
	at Table.<clinit>(Main.java:7)
```

The real fault is on the `Caused by` line: index `5` in an array of length `2`. The JVM reports it as an `ExceptionInInitializerError`, at the line in `main` that first used `Table` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.4.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 12.4.2">[7]</abbr></a>. `<clinit>` is the JVM's name for all of a class's static initialization code, combined <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.9.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Virtual Machine Specification, Java SE 25, Section 2.9.2">[9]</abbr></a>.

The JVM now marks the class as failed. If anything uses it later, the JVM throws `NoClassDefFoundError: Could not initialize class Table`, and the block never runs again.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use a `static` block for class setup that needs more than a simple value. Examples are building a lookup table, checking configuration, or registering something. You can rely on the timing: it runs once, on first use.

The cost is that the *moment* it runs is easy to miss: at first use, not when the program starts. A `static` block can surprise you if it has side effects, or if it depends on other code running first. And if it fails, the whole class is broken. So keep these blocks simple.

</div>

---

## 5. Instance initializers and the order of construction

There's also a version of the `static` block for each object. An **instance initializer** is a plain block, `{ … }`, in the class body, and it runs every time you create an object <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.6" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.6">[10]</abbr></a>. This program logs every step of the class and object setup:

```java run
import static java.lang.IO.println;

class Order {
    static int created = log("static field initializer");
    static {
        log("static block");
    }

    int id = log("instance field initializer");
    {
        log("instance block");
    }

    Order() {
        log("constructor body");
    }

    static int log(String step) {
        println(step);
        return 0;
    }
}

public class Main {
    public static void main(String[] args) {
        println("-- first new");
        new Order();
        println("-- second new");
        new Order();
    }
}
```

**Output:**
```
-- first new
static field initializer
static block
instance field initializer
instance block
constructor body
-- second new
instance field initializer
instance block
constructor body
```

**Analysis.** The first `new Order()` made Java initialize the class: the static field initializer, and then the static block, in source order. Then it built the object. It ran the instance field initializer, then the instance block, again in source order, and finally the constructor body.

The second `new` skipped the static part, because the class was already initialized. It repeated only the three instance steps.

Mechanically, `new` works in a fixed order <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 12.5">[11]</abbr></a>:

1. Initialize the class, if this is its first use. `static` initializers and `static` blocks run once, top to bottom.
2. Set aside memory for the object. Every field holds its default (`0`, `false`, `null`).
3. Run the instance field initializers and instance blocks, top to bottom.
4. Run the rest of the constructor body.

In both steps, "top to bottom" means **textual order**: the order of the lines in the file.

**Watch out: reading a field before its declaration.** Static initializers run from top to bottom. So if an initializer reads a field that you declare further down, javac rejects it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.3.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.3.3">[12]</abbr></a>:

```java run
import static java.lang.IO.println;

public class Main {
    static int a = b + 1;
    static int b = 5;

    public static void main(String[] args) {
        println(a);
    }
}
```

**Compiler error:**
```
Main.java:4: error: illegal forward reference
    static int a = b + 1;
                   ^
1 error
```

When the initializer of `a` runs, nothing has set `b` to `5` yet. If you swap the two lines, `a` becomes `6`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Put object setup in the constructor. Use an instance block only for code that every constructor must share. Read a class's initializers from top to bottom, the way the JVM runs them.

If you spread initializers across a class, the cost is that their order depends on where the lines are, not on what makes sense. If you move a line, you change what runs first. One constructor that does the setup keeps the order in one place.

</div>

---

## 6. Mental-model summary

| Principle | Consequence |
|---|---|
| A `static` member belongs to the class; an instance member to each object | One shared `count` vs a per-object `id`; reach statics via `ClassName.x` |
| `a.count` on a `static` field still names the one shared field | `a.count`, `b.count` and `Widget.count` are the same variable |
| A `static` method has no `this` | It cannot read instance fields, unless it is handed an object |
| `static final` is a shared, unchangeable constant | Reassigning it won't compile; name it `UPPER_SNAKE_CASE` |
| A primitive or `String` `static final` with a constant value is copied into its readers | Reading it does not initialize its class |
| A class initializes once, on first use: `new`, a static call, or a non-constant static field | `static` blocks run then, in source order; a throw there is `ExceptionInInitializerError` |
| `new` runs instance initializers and instance blocks in source order, then the constructor body | Initializer order is textual; reading a later static field is an `illegal forward reference` |
| Shared mutable `static` state acts as a global variable | Convenient as a tally or cache, but hard to reason about and unsafe under threads |

## 7. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `non-static variable id cannot be referenced from a static context` | a `static` method (or `main`) used an instance field | make the method non-static, or pass it an object and read `w.id` |
| `non-static variable this cannot be referenced from a static context` | `this` inside a `static` method | same fix: a `static` method has no current object |
| `non-static method area() cannot be referenced from a static context` | `ClassName.method()` on an instance method | call it on an object |
| A counter or cache behaves "globally" across objects | it's a `static` field, shared by all instances | use an instance field for per-object state |
| `a.count` changed when you only touched `b` | `count` is `static`; the object prefix is misleading | write `Widget.count`; `-Xlint:static` flags the other form |
| `cannot assign a value to static final variable MAX` | code tried to change a constant | set it once; redesign if it must vary |
| A `static` block runs later than expected, or not at all | classes initialize on first use; a constant read does not count | don't rely on a `static` block's side effects happening early |
| `ExceptionInInitializerError`, `Caused by: …` | a `static` initializer or block threw | fix the `Caused by` line; later uses throw `NoClassDefFoundError` |
| `illegal forward reference` | an initializer reads a field declared below it | reorder the declarations |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "With the Section 1 Widget class (static int count = 0; the constructor does count++), what does this print?", "input": "new Widget();\nnew Widget();\nSystem.out.println(Widget.count);", "lang": "java", "options": ["1", "0", "2"], "answer": "2"}
```

```quiz
{"prompt": "Which of the two static methods compiles?", "input": "class Circle {\n    double radius;\n    static final double PI = Math.PI;\n\n    static double areaOf(double r) { return PI * r * r; }\n    static double area() { return PI * radius * radius; }\n}", "lang": "java", "options": ["areaOf compiles; area does not", "Both compile", "Neither compiles"], "answer": "areaOf compiles; area does not"}
```

```quiz
{"prompt": "main prints only Config.MAX. What appears?", "input": "class Config {\n    static final int MAX = 100;\n\n    static {\n        System.out.println(\"Config initialized\");\n    }\n}\n\n// in main:\nSystem.out.println(Config.MAX);", "lang": "java", "options": ["Config initialized, then 100", "100 only", "100, then Config initialized"], "answer": "100 only"}
```

A class has, in this order: a static block that prints `S`, an instance block that prints `I`, and a constructor that prints `C`. `main` calls `new` on it twice. Two questions this time:

1. What prints?
2. In the [Section 4](#4-static-initialization-blocks) program, would `static block ran` print if `main` never mentioned `Lookup`?

<details>
<summary>Show the answer</summary>

1. `S`, `I`, `C`, and then `I`, `C`. Java initializes the class once, on the first `new`. Each object then runs its instance block, followed by its constructor body. The program in [Section 5](#5-instance-initializers-and-the-order-of-construction) shows the same order, with field initializers added.
2. No. Java initializes `Lookup` only when something first uses it. If `main` never touches a class, Java never initializes it, so its `static` block never runs.

</details>

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 8.3.1.1 "`static` Fields" ("exactly one incarnation of the field, no matter how many instances") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.3.1.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.3.1.1</a>
2. *The Java Language Specification, Java SE 25*, Section 8.4.3.2 "`static` Methods" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.3.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.3.2</a>
3. *The Java Language Specification, Java SE 25*, Section 4.12.4 "`final` Variables" (constant variable) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.12.4" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.12.4</a>
4. *The Java Language Specification, Java SE 25*, Section 13.1 "The Form of a Binary" (a constant variable "must be resolved at compile time") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-13.html#jls-13.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-13.html#jls-13.1</a>
5. *The Java Language Specification, Java SE 25*, Section 8.7 "Static Initializers" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.7" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.7</a>
6. *The Java Language Specification, Java SE 25*, Section 12.4.1 "When Initialization Occurs" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.4.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.4.1</a>
7. *The Java Language Specification, Java SE 25*, Section 12.4.2 "Detailed Initialization Procedure" (initializers "in textual order"; `ExceptionInInitializerError`) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.4.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.4.2</a>
8. *The Java Language Specification, Java SE 25*, Section 12.1.3 "Initialize the Initial Class or Interface: Execute Initializers" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.1.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.1.3</a>
9. *The Java Virtual Machine Specification, Java SE 25*, Section 2.9.2 "Class Initialization Methods" — <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.9.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.9.2</a>
10. *The Java Language Specification, Java SE 25*, Section 8.6 "Instance Initializers" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.6" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.6</a>
11. *The Java Language Specification, Java SE 25*, Section 12.5 "Creation of New Class Instances" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.5" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.5</a>
12. *The Java Language Specification, Java SE 25*, Section 8.3.3 "Restrictions on Field References in Initializers" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.3.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.3.3</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Predict the output of `new Widget(); new Widget(); System.out.println(Widget.count);` for the [Section 1](#1-static-fields-are-shared) class.
2. Decide whether a method `static double areaOf(double r)` (which uses only `r` and `PI`) would compile inside `Circle`. Then decide the same for `static double area()` (which uses the instance field `radius`).
3. Predict whether `static block ran` would print if `main` *never* mentioned `Lookup` at all, and explain why.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. Two widgets, then `Widget.count`**

It prints `2`. `count` is `static`, so both constructor calls increase the same single copy:

```java run
import static java.lang.IO.println;

class Widget {
    static int count = 0;
    int id;

    Widget() {
        count++;
        id = count;
    }
}

public class Main {
    public static void main(String[] args) {
        new Widget();
        new Widget();
        println(Widget.count);
    }
}
```

**Output:**
```
2
```

**2. `static double areaOf(double r)` and `static double area()`**

`areaOf` compiles, and `area` doesn't. `areaOf` uses only its parameter and the shared `PI`. `area` reads `radius`, which belongs to an object, and a `static` method has no object. To see javac reject it, delete the first `//` on the marked line:

```java run
import static java.lang.IO.println;

class Circle {
    static final double PI = 3.14159;
    double radius;

    static double areaOf(double r) { return PI * r * r; }
    // static double area() { return PI * radius * radius; }   // ✗ javac: non-static variable radius cannot be referenced from a static context
}

public class Main {
    public static void main(String[] args) {
        println(Circle.areaOf(2.0));
    }
}
```

**Output:**
```
12.56636
```

**3. `main` never mentions `Lookup`**

No, it doesn't print. Java initializes a class when something first uses it, not when the program starts. If nothing uses `Lookup`, its `static` block never runs:

```java run
import static java.lang.IO.println;

class Lookup {
    static final int[] SQUARES = new int[5];
    static {
        for (int i = 0; i < SQUARES.length; i++) {
            SQUARES[i] = i * i;
        }
        println("static block ran");
    }
}

public class Main {
    public static void main(String[] args) {
        println("main start");
        println("main end");
    }
}
```

**Output:**
```
main start
main end
```

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
