---
title: Modern Java Idioms & the Type System
summary: The modern features aren't separate tricks. They combine into one design. Records (immutable data), sealed types (closed type sets) and pattern matching (consume by shape) give you data-oriented programming with compiler-checked exhaustiveness, and a default branch throws that check away. Optional is a return type for "no result", never a null field. An unmodifiable view isn't a copy, and var with a diamond infers Object. A synthesis of Core Libraries, Robust OOP and Functional Java, shown with verified output.
prereqs: []
---

# Modern Java Idioms & the Type System, Holistically

You've met the modern features one at a time:

- [records](/synapse/programming-languages/java/core-libraries/enums-and-records) and [sealed types with pattern matching](/synapse/programming-languages/java/robust-oop/sealed-classes-and-pattern-matching)
- [`Optional` and streams](/synapse/programming-languages/java/advanced/functional-java-and-streams)
- [`var`](/synapse/programming-languages/java/first-steps/variables-and-primitive-types) and [immutable classes](/synapse/programming-languages/java/classes-and-objects/encapsulation-and-access-modifiers)

This lesson shows that they aren't a collection of separate tricks, but a **coherent design**:

- **`record` + `sealed` + pattern matching** give you *data-oriented programming*. You model your data as a closed set of immutable shapes, and the compiler forces you to handle every one.
- **`Optional`** keeps `null` out of your domain (the core of your program), because you deal with it at the edges.
- **Immutability** makes objects safe to share, and **`var`** removes type names that you don't need to repeat.

The main point is composition, which means how well the features work together. Each one is useful on its own. But when you combine them, you get code that's concise, safe, and checked by the compiler.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- The modern features aren't separate tricks. They combine into **one coherent design**.
- **`record` + `sealed` + pattern matching** give you data-oriented programming, and the compiler checks that you handle every case.
- **`Optional`** keeps `null` at the edges, **immutability** makes objects safe to share, and **`var`** cuts noise.
- The power comes from **composition**: how the features fit together.

</div>

This lesson builds on the chapters [Core Libraries](/synapse/programming-languages/java/core-libraries/enums-and-records) and [Robust OOP](/synapse/programming-languages/java/robust-oop/sealed-classes-and-pattern-matching), and on [Functional Java & the Streams API](/synapse/programming-languages/java/advanced/functional-java-and-streams). Every output below came from compiling and running the code.

**You'll be able to:** predict whether a pattern `switch` over a sealed type still compiles after a new case is added, and explain why a `default` branch hides the new case; choose `Optional` as a return type, and predict what a `null` `Optional` field and a failing `map` do; choose between an unmodifiable view and a copy, and predict what `var` infers from a diamond; write a program that composes records, a sealed interface, a pattern `switch`, a stream and `Optional`.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [Data-oriented design: records + sealed + patterns](#1-data-oriented-design-records--sealed--patterns)
2. [`Optional` over `null`](#2-optional-over-null)
3. [Immutability and `var`](#3-immutability-and-var)
4. [Composing it all](#4-composing-it-all)
5. [Mental-model summary](#5-mental-model-summary)
6. [Gotcha checklist](#6-gotcha-checklist)
7. [Check yourself](#-check-yourself)
8. [Sources](#-sources)

---

## 1. Data-oriented design: records + sealed + patterns

These three features work closely together:

- A **`sealed`** interface defines a closed set of cases.
- Each case is an immutable **`record`**.
- A **pattern `switch`** handles the cases, and takes each record apart into its components. Because the set is closed, the compiler checks that the `switch` is exhaustive (that it covers every case). So you don't need a `default`.

A plain class that implements a sealed interface must say `final`, `sealed` or `non-sealed`. Otherwise, javac reports `sealed, non-sealed or final modifiers expected`. A record needs none of the three, because a record class is implicitly `final` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.1.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.1.1.2">[2]</abbr></a>.

```java run viz=array:shapes
sealed interface Shape permits Circle, Rectangle, Triangle {}
record Circle(double radius) implements Shape {}
record Rectangle(double width, double height) implements Shape {}
record Triangle(double base, double height) implements Shape {}

public class Main {
    static double area(Shape s) {
        return switch (s) {
            case Circle(double r) -> Math.PI * r * r;
            case Rectangle(double w, double h) -> w * h;
            case Triangle(double b, double h) -> 0.5 * b * h;
        };
    }

    public static void main(String[] args) {
        Shape[] shapes = { new Circle(2), new Rectangle(3, 4), new Triangle(6, 8) };
        for (Shape s : shapes) {
            System.out.printf("%s -> %.2f%n", s.getClass().getSimpleName(), area(s));
        }
    }
}
```

**Output:**
```
Circle -> 12.57
Rectangle -> 12.00
Triangle -> 24.00
```

```d2
direction: down

record: "record\nimmutable data shape" { shape: rectangle }
sealed: "sealed\nclosed set of cases" { shape: rectangle }
pattern: "pattern switch\nconsume + destructure" { shape: rectangle }
exhaustive: "exhaustiveness\ncompiler-checked" { shape: rectangle }

dop: "data-oriented design" {
  shape: package
}

record -> dop: "the shapes"
sealed -> dop: "the closed set"
pattern -> dop: "the operations"
dop -> exhaustive: "guarantees"
```

**Analysis.**

- Each shape is a one-line `record`. It has private `final` fields, accessors, and generated `equals`/`hashCode`/`toString` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.10.3">[1]</abbr></a>.
- `sealed` declares the *complete* set.
- The pattern `switch` takes each shape apart (`Circle(double r)`) to compute its area, with **no `default`** <a href="https://openjdk.org/jeps/440" target="_blank" rel="noopener noreferrer"><abbr title="JEP 440: Record Patterns (JDK 21)">[5]</abbr></a> <a href="https://openjdk.org/jeps/441" target="_blank" rel="noopener noreferrer"><abbr title="JEP 441: Pattern Matching for switch (JDK 21)">[6]</abbr></a>.

The data is in the records, while the behavior is in the `switch`, outside the data. And the type system guarantees that you handle every case. That's data-oriented programming: a closed set of data types, with operations that you add from outside.

`sealed` gives the compiler the full list of subtypes. If the cases of a `switch` cover every permitted subtype, it's **exhaustive** <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.1.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.11.1.1">[3]</abbr></a>. A `switch` *expression* that isn't exhaustive is a compile-time error <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.28.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.28.1">[4]</abbr></a>.

**See it in action.** The payoff is that the compiler becomes your checklist. Here, we add a fourth permitted shape, `Pentagon`, but don't change `area`:

```java run
import static java.lang.IO.println;

sealed interface Shape permits Circle, Rectangle, Triangle, Pentagon {}
record Circle(double radius) implements Shape {}
record Rectangle(double width, double height) implements Shape {}
record Triangle(double base, double height) implements Shape {}
record Pentagon(double side) implements Shape {}

public class Main {
    static double area(Shape s) {
        return switch (s) {
            case Circle(double r) -> Math.PI * r * r;
            case Rectangle(double w, double h) -> w * h;
            case Triangle(double b, double h) -> 0.5 * b * h;
        };
    }

    public static void main(String[] args) {
        println(area(new Pentagon(1)));
    }
}
```

**Compiler error:**
```
Main.java:11: error: the switch expression does not cover all possible input values
        return switch (s) {
               ^
1 error
```

Every such `switch` in the program stops compiling until it handles `Pentagon`. You first met this error in [Sealed Classes & Pattern Matching](/synapse/programming-languages/java/robust-oop/sealed-classes-and-pattern-matching).

**Watch out: a `default` over a sealed type.** A `default` makes any `switch` exhaustive <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.1.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.11.1.1">[3]</abbr></a>. But that also turns off the check above:

```java run
// ⚠️ ANTI-PATTERN — a default branch over a sealed type.  Do not copy it.
import static java.lang.IO.println;

sealed interface Shape permits Circle, Rectangle, Triangle, Pentagon {}
record Circle(double radius) implements Shape {}
record Rectangle(double width, double height) implements Shape {}
record Triangle(double base, double height) implements Shape {}
record Pentagon(double side) implements Shape {}

public class Main {
    static double area(Shape s) {
        return switch (s) {
            case Circle(double r) -> Math.PI * r * r;
            case Rectangle(double w, double h) -> w * h;
            case Triangle(double b, double h) -> 0.5 * b * h;
            default -> 0.0;
        };
    }

    public static void main(String[] args) {
        Shape[] shapes = { new Circle(2), new Pentagon(3) };
        for (Shape s : shapes) {
            System.out.printf("%s -> %.2f%n", s.getClass().getSimpleName(), area(s));
        }
        println("Pentagon compiled, and its area is silently wrong");
    }
}
```

**Output:**
```
Circle -> 12.57
Pentagon -> 0.00
Pentagon compiled, and its area is silently wrong
```

The `default` caught `Pentagon`, so a pentagon with side 3 got an area of `0.00`. Without the `default`, the compile error would have pointed you straight to this `switch`. With it, you got a wrong number at run time.

Compare this with the [inheritance](/synapse/programming-languages/java/robust-oop/inheritance-and-polymorphism) alternative, where you'd write an `abstract double area()` and override it in each subclass:

- Use polymorphism when the set of subtypes is open, and the behavior belongs *with* each subtype.
- Use sealed types + patterns when the set of types is *closed*, and you add operations from outside.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `record` + `sealed` + pattern `switch` to model closed sets of structured data, and to handle every case. Examples are results, events, protocol messages, and AST nodes (the parts of parsed code). Leave out the `default`, so that a new case gives you a compile error instead of a silent wrong answer.

- The cost is that you have to choose between this style and class polymorphism, and maintain the `permits` list (which the compiler enforces).
- The payoff is concise, immutable data, and operations that the compiler proves complete. Bugs where you "forgot a case" disappear.

</div>

---

## 2. `Optional` over `null`

Tony Hoare, who invented `null`, called it his "billion dollar mistake" <a href="https://www.infoq.com/presentations/Null-References-The-Billion-Dollar-Mistake-Tony-Hoare/" target="_blank" rel="noopener noreferrer"><abbr title="Tony Hoare, Null References: The Billion Dollar Mistake, QCon 2009">[12]</abbr></a>. The type doesn't show it, and using it as if it were an object crashes the program ([References, Equality & the Object Model](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model)). The idiom is to keep `null` out of your domain completely:

- At the boundary, wrap a value that might be absent in an `Optional`.
- Chain `map`/`filter`/`orElse` to handle absence declaratively.

```java run viz=hashmap:config
import java.util.Optional;
import java.util.Map;

import static java.lang.IO.println;

public class Main {
    static Optional<String> lookup(Map<String, String> m, String key) {
        return Optional.ofNullable(m.get(key));
    }

    public static void main(String[] args) {
        Map<String, String> config = Map.of("host", "localhost", "port", "8080");
        String host = lookup(config, "host").map(String::toUpperCase).orElse("UNKNOWN");
        String region = lookup(config, "region").orElse("us-east");
        int port = lookup(config, "port").map(Integer::parseInt).orElse(80);
        println(host);
        println(region);
        println(port);
    }
}
```

**Output:**
```
LOCALHOST
us-east
8080
```

**Analysis.** The result of `map.get` might be `null`, so `lookup` wraps it in `Optional.ofNullable`. An absent value becomes an `Optional.empty()`, which has a type. A raw `null` never gets out into the program. So the callers can *combine* steps:

- `host` was present, so `map(String::toUpperCase)` ran, and its result was used instead of the `orElse` default.
- `region` was absent, so `orElse("us-east")` supplied the default.
- `port` was present, so `map` parsed it.

There's no `if (x != null)`, and no `NullPointerException`, because the chain handles absence for you.

`Optional` makes "might be absent" part of the *type*. An `Optional<String>` isn't a `String`, so the compiler makes you unwrap it before you can use it as one. `map` transforms the value only if there is one, and `orElse`/`orElseGet` supply defaults.

The unsafe way to unwrap it is `get()`. On an empty `Optional`, it throws `NoSuchElementException` (as [Functional Java & the Streams API](/synapse/programming-languages/java/advanced/functional-java-and-streams) shows).

**See it in action.** `Optional` is meant as a return type. Its API says it's "primarily intended for use as a method return type where there is a clear need to represent 'no result'" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Optional.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Optional">[7]</abbr></a>. The same note adds that a variable of type `Optional` "should never itself be `null`".

**Watch out: an `Optional` field left `null`.** A field of type `Optional` starts out as `null`, like any other reference field:

```java run
// ⚠️ ANTI-PATTERN — an Optional field left null.  Do not copy it.
import java.util.Optional;

import static java.lang.IO.println;

class User {
    Optional<String> nickname;   // never assigned, so it holds null

    String display() {
        return nickname.orElse("none");
    }
}

public class Main {
    public static void main(String[] args) {
        println("display:");
        println(new User().display());
    }
}
```

**Output** *(prints `display:`, then a thrown exception):*
```
display:
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.Optional.orElse(Object)" because "this.nickname" is null
```

The code *looks* safe from `null`, yet it crashed with the very exception that `Optional` is supposed to prevent. For a field, use a plain reference that can be `null`, or a real default value. Then return an `Optional` from the getter.

**Edge: `Optional` handles absence, not failure.** `orElse` covers only the empty case. If the function inside `map` throws, the exception goes straight through:

```java run
import java.util.Map;
import java.util.Optional;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Map<String, String> config = Map.of("port", "abc");
        println("parsing...");
        int port = Optional.ofNullable(config.get("port")).map(Integer::parseInt).orElse(80);
        println(port);
    }
}
```

**Output** *(prints `parsing...`, then a thrown exception):*
```
parsing...
Exception in thread "main" java.lang.NumberFormatException: For input string: "abc"
```

`"abc"` was present, so `map` called `Integer.parseInt("abc")`. That threw, and `orElse(80)` never ran. Validate the text first, or catch the exception inside the mapping function.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Return `Optional<T>` from methods that may find nothing. Build it with `ofNullable` at the boundaries, and read it with `map`/`filter`/`orElse`. Keep `null` out of your domain logic.

- The cost is that you wrap and unwrap values, and that you have to be careful where you use `Optional` (in return types, not fields).
- The payoff is that "absent" becomes a case with a type, which you can combine with other steps. It isn't a crash at run time anymore.

</div>

---

## 3. Immutability and `var`

Modern Java relies a lot on **immutable** objects: `record`s and `final` fields. If an object can't change, you can safely share it, cache it, and use it as a key. You don't need defensive copies, and there are no surprises when two variables refer to the same object.

**`var`** removes type names that you don't need, wherever the right-hand side already states the type.

```java run
import java.util.List;

import static java.lang.IO.println;

public class Main {
    record Point(int x, int y) {
        Point translate(int dx, int dy) { return new Point(x + dx, y + dy); }
    }

    public static void main(String[] args) {
        var origin = new Point(0, 0);
        var moved = origin.translate(3, 4);
        println(origin);
        println(moved);
        var names = List.of("Ada", "Linus");
        println(names.size());
    }
}
```

**Output:**
```
Point[x=0, y=0]
Point[x=3, y=4]
2
```

**Analysis.**

- `Point` is immutable, so `translate` doesn't change anything. Instead, it returns a *new* `Point`. `origin` stays the same (`Point[x=0, y=0]`), and `moved` holds the new value (`Point[x=3, y=4]`).
- This is the immutable idiom: you transform a value by creating a new one, as the methods of `String` do.
- `var` inferred the types from the initializers: `Point`, `Point`, `List<String>`. The [static type](/synapse/programming-languages/java/first-steps/variables-and-primitive-types) is still there, but you didn't write it.

`var` changes nothing about scope. A `var` local belongs to its block, like any other local variable ([Methods, Section 3](/synapse/programming-languages/java/control-flow/methods#3-scope-where-parameters-and-local-variables-live)). It also shadows a field by the same rules ([Classes & Objects](/synapse/programming-languages/java/classes-and-objects/classes-and-objects)).

The state of an immutable object is fixed when you construct it, and a "change" creates a new object. Because no code can change it behind your back, it does no harm to have several references to it.

The fields of a record are `private final` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.10.3">[1]</abbr></a>, and `final` fields make it safe to pass an object between threads <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 17.5">[13]</abbr></a> ([The Java Memory Model & Performance](/synapse/programming-languages/java/advanced/the-java-memory-model-and-performance)). `var` is inference at compile time: the variable has a concrete type, which you didn't write out <a href="https://openjdk.org/jeps/286" target="_blank" rel="noopener noreferrer"><abbr title="JEP 286: Local-Variable Type Inference (JDK 10)">[11]</abbr></a>.

**See it in action: `final` is shallow.** A `final` field in a record fixes the *reference*, not the object that it points to. So if a record holds an `ArrayList` from the caller, the record changes whenever the caller changes the list. [Enums & Records](/synapse/programming-languages/java/core-libraries/enums-and-records) shows this problem and the fix: `List.copyOf` in a compact constructor.

**Watch out: an unmodifiable view is not a copy.** `Collections.unmodifiableList` looks like the same fix. But it returns a **view**, whose reads "read through" to the original list <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collections.html#unmodifiableList(java.util.List)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Collections.unmodifiableList">[8]</abbr></a>. `List.copyOf` is different. It returns an unmodifiable list that "will not reflect" later changes <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html#copyOf(java.util.Collection)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.List.copyOf">[9]</abbr></a>:

```java run
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<String> source = new ArrayList<>(List.of("Ada"));
        List<String> view = Collections.unmodifiableList(source);
        List<String> copy = List.copyOf(source);
        source.add("Linus");
        println("view: " + view);
        println("copy: " + copy);
        try {
            view.add("Grace");
        } catch (UnsupportedOperationException e) {
            println("view.add: " + e.getClass().getSimpleName());
        }
    }
}
```

**Output:**
```
view: [Ada, Linus]
copy: [Ada]
view.add: UnsupportedOperationException
```

You can't change the list *through* `view`, because `add` threw. But you could still change it through `source`, and `view` then showed `Linus`. The copy kept `[Ada]`.

**Watch out: `var` with a diamond.** `var` takes its type from the initializer. With `new ArrayList<>()`, there's nothing to infer an element type from, so you get `ArrayList<Object>`. OpenJDK's style guide calls this "DANGEROUS" <a href="https://openjdk.org/projects/amber/guides/lvti-style-guide" target="_blank" rel="noopener noreferrer"><abbr title="OpenJDK, Local Variable Type Inference: Style Guidelines, G6">[10]</abbr></a>:

```java run
import java.util.ArrayList;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        var names = new ArrayList<>();
        names.add("Ada");
        String first = names.get(0);
        println(first);
    }
}
```

**Compiler error:**
```
Main.java:9: error: incompatible types: Object cannot be converted to String
        String first = names.get(0);
                                ^
1 error
```

`names` is an `ArrayList<Object>`, so `get(0)` returns an `Object`. To fix it, write the type argument: `var names = new ArrayList<String>();`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** For data that you share or use as keys, choose immutability by default: `record`s, `final` fields, new objects instead of changes, and `List.copyOf` for any list that you keep. Use `var` where the initializer makes the type obvious, but never with a bare diamond.

- The cost of immutability is extra objects, and long code when you update nested data. The cost of `var` is hidden types, if you use it too much.
- The payoff is data that you can safely share without defensive copies, and code with fewer repeated types.

</div>

---

## 4. Composing it all

These features are most useful *together*. The small payments program below uses:

- `sealed` + `record`s for the data
- a pattern `switch` for behavior
- a [stream](/synapse/programming-languages/java/advanced/functional-java-and-streams) to add up the fees
- `Optional` for a query that might find nothing

```java run viz=array:payments
import java.util.List;
import java.util.Optional;

import static java.lang.IO.println;

public class Main {
    sealed interface Payment permits Cash, Card {}
    record Cash(double amount) implements Payment {}
    record Card(double amount, String last4) implements Payment {}

    static double fee(Payment p) {
        return switch (p) {
            case Cash c -> 0.0;
            case Card c -> c.amount() * 0.03;
        };
    }
    static double amountOf(Payment p) {
        return switch (p) {
            case Cash c -> c.amount();
            case Card c -> c.amount();
        };
    }

    public static void main(String[] args) {
        List<Payment> payments = List.of(
            new Cash(100), new Card(200, "1234"), new Card(50, "9999"));
        double totalFees = payments.stream().mapToDouble(Main::fee).sum();
        Optional<Payment> biggest = payments.stream()
            .max((a, b) -> Double.compare(amountOf(a), amountOf(b)));
        System.out.printf("total fees: %.2f%n", totalFees);
        println("biggest: " + biggest.map(p -> p.getClass().getSimpleName()).orElse("none"));
    }
}
```

**Output:**
```
total fees: 7.50
biggest: Card
```

**Analysis.** That's five features in one short program:

- `sealed Payment` is a closed set of `record`s (immutable data).
- A pattern `switch` computes the `fee` of each payment. Cash is free, and a card costs 3%, so `6.00 + 1.50 = 7.50`.
- `stream().mapToDouble(...).sum()` adds up the fees.
- `stream().max(...)` returns an `Optional<Payment>`, and `map(...).orElse("none")` reads it.

The compiler checks that both switches are exhaustive, and there's no `null` anywhere. You need `amountOf` only because `Payment` declares no methods. The ✅ section shows how a record's accessor can replace it.

Why do the features work so well together? Because they share the same ideas:

- Make data explicit and immutable (records).
- Make the set of cases closed, so that the compiler can check it (sealed).
- Make operations declarative (patterns, streams).
- Make absence a type (`Optional`).

**See it in action.** This is data-oriented Java. It's declarative, like the [stream pipelines](/synapse/programming-languages/java/advanced/functional-java-and-streams) from earlier in this chapter, and the compiler checks types and exhaustiveness everywhere.

The hard part is knowing when to use it. This style works very well for processing data, and for modeling closed domains. Classic OOP, with encapsulated mutable objects and polymorphic behavior, is still the better fit for designs that are open-ended and hold state.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Combine the modern features when you model and transform data. Use sealed records for the data, pattern switches and streams for the operations, and `Optional` for absence. Use classic object-oriented design (mutable state, inheritance) when behavior and identity matter most.

- The cost is that you need the judgment to know which style fits.
- The payoff is that, for the many problems that are mostly about data, modern Java is concise and immutable, and the compiler checks it from end to end.

</div>

---

## 5. Mental-model summary

| Principle | Consequence |
|---|---|
| `record` + `sealed` + pattern `switch` = data-oriented design | Immutable data, a closed case set, and compiler-checked exhaustive operations |
| Exhaustiveness over a sealed type is compiler-enforced | Add a case and every non-exhaustive `switch` stops compiling — a built-in checklist |
| A `default` makes any `switch` exhaustive | Over a sealed type it swallows a new case at run time; leave it out |
| `Optional` makes absence a type; keep `null` out of the domain | `ofNullable` at boundaries; `map`/`orElse` to handle absence; a return type, not a field |
| `orElse` covers absence, not failure | An exception inside `map` passes straight through |
| Immutability makes objects safe to share; `final` is shallow | Transform-by-new; `List.copyOf` for kept lists; an unmodifiable view still shows the source's changes |
| `var` copies the initializer's type | `var` where the type is obvious; `new ArrayList<>()` gives `ArrayList<Object>` |
| The features compose by shared philosophy | Data-oriented Java is concise and checked; classic OOP fits stateful, open designs |

## 6. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `the switch expression does not cover all possible input values` | a new permitted subtype has no `case` | add the `case`; don't add a `default` |
| A new subtype compiles, but its result is wrong (`0.00`) | a `default` branch over a sealed type caught it | remove the `default`, so the compiler lists the missing case |
| A pattern `switch` needs a `default` you don't want | the selector's type is open | model the cases as a `sealed` type |
| `NullPointerException: Cannot invoke "java.util.Optional.orElse(Object)"` | an `Optional` field or variable holds `null` | never store `null` in an `Optional`; use `Optional` as a return type |
| `NoSuchElementException: No value present` | `get()` on an empty `Optional` | `orElse`, `orElseGet` or `orElseThrow` |
| `NumberFormatException` despite `orElse(...)` | the function inside `map` threw; `orElse` covers only empty | validate, or catch inside the mapping function |
| An "unmodifiable" list changed | `Collections.unmodifiableList` is a view of a list someone else changed | keep `List.copyOf(...)` instead |
| `UnsupportedOperationException` on `add` | the list is unmodifiable (`List.of`, `List.copyOf`, a view) | copy it: `new ArrayList<>(list)` |
| `incompatible types: Object cannot be converted to String` after `var x = new ArrayList<>()` | `var` with a bare diamond infers `ArrayList<Object>` | write the type argument: `new ArrayList<String>()` |
| A "modified" record didn't change | records are immutable; `translate`-style methods return a *new* record | capture the result |
| A record's list changed after construction | `final` fixes the reference, not the list | `List.copyOf` in a compact constructor |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "Shape is sealed and permits Circle and Square. area(Shape) is a switch expression with one case for each, and no default. You add a third permitted record, Hexagon, and change nothing else. What happens?", "options": ["It compiles, and area(new Hexagon(..)) throws at run time", "javac rejects area: the switch expression does not cover all possible input values", "It compiles, and area(new Hexagon(..)) returns 0.0"], "answer": "javac rejects area: the switch expression does not cover all possible input values"}
```

```quiz
{"prompt": "The same area switch has a branch default -> 0.0. You add Hexagon to the permits list. What happens?", "options": ["javac rejects area until Hexagon has a case", "It compiles, and area(new Hexagon(..)) returns 0.0", "It compiles, and area(new Hexagon(..)) throws MatchException"], "answer": "It compiles, and area(new Hexagon(..)) returns 0.0"}
```

```quiz
{"prompt": "A class declares this field and never assigns it. What does email.orElse(\"none\") do?", "input": "Optional<String> email;", "lang": "java", "options": ["Returns \"none\"", "Returns null", "Throws NullPointerException"], "answer": "Throws NullPointerException"}
```

```quiz
{"prompt": "What do view and copy print?", "input": "List<String> source = new ArrayList<>(List.of(\"Ada\"));\nList<String> view = Collections.unmodifiableList(source);\nList<String> copy = List.copyOf(source);\nsource.add(\"Linus\");", "lang": "java", "options": ["view [Ada], copy [Ada]", "view [Ada, Linus], copy [Ada]", "view [Ada, Linus], copy [Ada, Linus]"], "answer": "view [Ada, Linus], copy [Ada]"}
```

```quiz
{"prompt": "What happens?", "input": "var names = new ArrayList<>();\nnames.add(\"Ada\");\nString first = names.get(0);", "lang": "java", "options": ["first is \"Ada\"", "javac rejects it: Object cannot be converted to String", "ClassCastException at run time"], "answer": "javac rejects it: Object cannot be converted to String"}
```

In [Section 4](#4-composing-it-all), how many payments are cards? Count them with a stream and `instanceof`. Then make `amountOf` unnecessary.

<details>
<summary>Show the answer</summary>

There are two. Now declare `double amount();` in `Payment`. Each record already has a public accessor `amount()` with exactly that name and return type <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.10.3">[1]</abbr></a>, so it implements the interface method with no extra code. `Payment::amount` can then replace `amountOf`:

```java run
import java.util.List;

import static java.lang.IO.println;

public class Main {
    sealed interface Payment permits Cash, Card {
        double amount();
    }
    record Cash(double amount) implements Payment {}
    record Card(double amount, String last4) implements Payment {}

    public static void main(String[] args) {
        List<Payment> payments = List.of(
            new Cash(100), new Card(200, "1234"), new Card(50, "9999"));
        long cards = payments.stream().filter(p -> p instanceof Card).count();
        double total = payments.stream().mapToDouble(Payment::amount).sum();
        println("cards: " + cards);
        println("total: " + total);
    }
}
```

**Output:**
```
cards: 2
total: 350.0
```

</details>

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 8.10.3 "Record Members" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10.3</a>
2. *The Java Language Specification, Java SE 25*, Section 8.1.1.2 "`sealed`, `non-sealed`, and `final` Classes" ("a record class is implicitly `final`") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.1.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.1.2</a>
3. *The Java Language Specification, Java SE 25*, Section 14.11.1.1 "Exhaustive Switch Blocks" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.1.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.1.1</a>
4. *The Java Language Specification, Java SE 25*, Section 15.28.1 "The Switch Block of a `switch` Expression" ("It is a compile-time error if a `switch` expression is not exhaustive") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.28.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.28.1</a>
5. JEP 440: Record Patterns (JDK 21) — <a href="https://openjdk.org/jeps/440" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/440</a>
6. JEP 441: Pattern Matching for `switch` (JDK 21) — <a href="https://openjdk.org/jeps/441" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/441</a>
7. `java.util.Optional`, Java SE 25 API (class API note) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Optional.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Optional.html</a>
8. `java.util.Collections.unmodifiableList`, Java SE 25 API ("unmodifiable view"; queries "read through") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collections.html#unmodifiableList(java.util.List)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collections.html#unmodifiableList(java.util.List)</a>
9. `java.util.List.copyOf`, Java SE 25 API ("will not reflect such modifications") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html#copyOf(java.util.Collection)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html#copyOf(java.util.Collection)</a>
10. OpenJDK, *Local Variable Type Inference: Style Guidelines*, G6 "Take care when using var with diamond or generic methods" — <a href="https://openjdk.org/projects/amber/guides/lvti-style-guide" target="_blank" rel="noopener noreferrer">https://openjdk.org/projects/amber/guides/lvti-style-guide</a>
11. JEP 286: Local-Variable Type Inference (JDK 10) — <a href="https://openjdk.org/jeps/286" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/286</a>
12. Tony Hoare, "Null References: The Billion Dollar Mistake", QCon 2009 (InfoQ) — <a href="https://www.infoq.com/presentations/Null-References-The-Billion-Dollar-Mistake-Tony-Hoare/" target="_blank" rel="noopener noreferrer">https://www.infoq.com/presentations/Null-References-The-Billion-Dollar-Mistake-Tony-Hoare/</a>
13. *The Java Language Specification, Java SE 25*, Section 17.5 "`final` Field Semantics" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.5" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.5</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Add a `Pentagon(double side)` to the [Section 1](#1-data-oriented-design-records--sealed--patterns) `Shape` hierarchy. Predict what the compiler says about `area` until you add its case.
2. Suppose that `config` in [Section 2](#2-optional-over-null) held `"port" -> "abc"`, and that you parsed it with `.map(Integer::parseInt)`. Predict what the program prints. Would `orElse(80)` save you?
3. Extend [Section 4](#4-composing-it-all) to print the *count* of `Card` payments, using a stream `filter` with `p instanceof Card`. Predict the result.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. A `Pentagon` with no case in `area`**

javac rejects `area`, because the switch expression no longer covers every `Shape`. The interface is `sealed`, so javac knows the full list of cases, and sees that `Pentagon` is missing:

```java run
sealed interface Shape permits Circle, Rectangle, Triangle, Pentagon {}
record Circle(double radius) implements Shape {}
record Rectangle(double width, double height) implements Shape {}
record Triangle(double base, double height) implements Shape {}
record Pentagon(double side) implements Shape {}

public class Main {
    static double area(Shape s) {
        return switch (s) {
            case Circle(double r) -> Math.PI * r * r;
            case Rectangle(double w, double h) -> w * h;
            case Triangle(double b, double h) -> 0.5 * b * h;
        };
    }

    public static void main(String[] args) {
        System.out.printf("%.2f%n", area(new Pentagon(1)));
    }
}
```

**Compiler error:**
```
Main.java:9: error: the switch expression does not cover all possible input values
        return switch (s) {
               ^
1 error
```

If you add the case, the program compiles. The area of a regular pentagon is `0.25 × √(5(5 + 2√5)) × side²`:

```java run
sealed interface Shape permits Circle, Rectangle, Triangle, Pentagon {}
record Circle(double radius) implements Shape {}
record Rectangle(double width, double height) implements Shape {}
record Triangle(double base, double height) implements Shape {}
record Pentagon(double side) implements Shape {}

public class Main {
    static double area(Shape s) {
        return switch (s) {
            case Circle(double r) -> Math.PI * r * r;
            case Rectangle(double w, double h) -> w * h;
            case Triangle(double b, double h) -> 0.5 * b * h;
            case Pentagon(double a) -> 0.25 * Math.sqrt(5 * (5 + 2 * Math.sqrt(5))) * a * a;
        };
    }

    public static void main(String[] args) {
        System.out.printf("%.2f%n", area(new Pentagon(1)));
    }
}
```

**Output:**
```
1.72
```

**2. `"port" -> "abc"` with `.map(Integer::parseInt)`**

The program crashes with a `NumberFormatException`, and `orElse(80)` doesn't save you. The value `"abc"` is present, so `map` calls `Integer.parseInt("abc")`, which throws. `orElse` handles only an *empty* `Optional`, and here it never runs:

```java run
import java.util.Map;
import java.util.Optional;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Map<String, String> config = Map.of("port", "abc");
        println("parsing...");
        int port = Optional.ofNullable(config.get("port")).map(Integer::parseInt).orElse(80);
        println(port);
    }
}
```

**Output** *(prints `parsing...`, then a thrown exception):*
```
parsing...
Exception in thread "main" java.lang.NumberFormatException: For input string: "abc"
```

**3. The count of `Card` payments**

It prints `2`. Of the three payments, `Card(200, "1234")` and `Card(50, "9999")` pass the `instanceof Card` filter, and `Cash(100)` doesn't:

```java run
import java.util.List;

import static java.lang.IO.println;

public class Main {
    sealed interface Payment permits Cash, Card {}
    record Cash(double amount) implements Payment {}
    record Card(double amount, String last4) implements Payment {}

    public static void main(String[] args) {
        List<Payment> payments = List.of(
            new Cash(100), new Card(200, "1234"), new Card(50, "9999"));
        long cards = payments.stream().filter(p -> p instanceof Card).count();
        println("cards: " + cards);
    }
}
```

**Output:**
```
cards: 2
```

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
