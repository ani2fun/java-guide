---
title: Enums & Records
summary: An enum is a fixed, type-safe set of named constant instances that can carry fields and methods. A record is a data carrier that generates its constructor, accessors, equals, hashCode and toString from its components, which makes the last lesson's contract free. It validates in a compact constructor, and its immutability is only shallow. A sealed type restricts which types may extend or implement it, so the compiler knows the whole family. Every feature is shown with verified output.
prereqs: []
---

# Enums & Records — Modeling Data Precisely

Three modern features let you model data so precisely that you can't even write some kinds of bugs:

- An **enum** is a fixed set of named constants. You list every value of the type up front, so an invalid one can't exist.
- A **record** (Java 16) is a class that carries data. You declare its *components*, and Java generates the constructor, the accessors (methods that read each value), and a correct [`equals`/`hashCode`](/synapse/programming-languages/java/core-libraries/equals-and-hashcode)/`toString` for you <a href="https://openjdk.org/jeps/395" target="_blank" rel="noopener noreferrer"><abbr title="JEP 395: Records">[1]</abbr></a>.
- A **sealed** type (Java 17) names exactly which classes may implement it, so its set of subtypes is closed and known <a href="https://openjdk.org/jeps/409" target="_blank" rel="noopener noreferrer"><abbr title="JEP 409: Sealed Classes">[2]</abbr></a>.

Together, they replace a lot of repetitive hand-written code, and the bugs that hide in it.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- An **enum** is a fixed set of named constants, so an invalid value can't exist.
- A **record** generates its constructor, accessors and `equals`/`hashCode`/`toString` from its components.
- A **sealed** type names exactly which subtypes may exist, so they form a closed, known set.
- Together, they replace hand-written code and the bugs that hide in it.

</div>

Every output below came from compiling and running the code on Java 25.

**You'll be able to:** declare an enum, and predict what `ordinal()`, `values()`, `valueOf` and an exhaustive `switch` over it do; give enum constants fields, a constructor and methods; declare a record, predict its `toString`, accessors and `equals`, and validate it in a compact constructor; explain why a record holding a `List` isn't fully immutable, and fix it; predict which classes may implement a sealed interface.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [Enums: a fixed set of constants](#1-enums-a-fixed-set-of-constants)
2. [Rich enums: fields and methods](#2-rich-enums-fields-and-methods)
3. [Records: immutable data carriers](#3-records-immutable-data-carriers)
4. [Sealed types: a first look](#4-sealed-types-a-first-look)
5. [Mental-model summary](#5-mental-model-summary)
6. [Gotcha checklist](#6-gotcha-checklist)
7. [Check yourself](#-check-yourself)
8. [Sources](#-sources)

---

## 1. Enums: a fixed set of constants

An `enum` declares a type whose only values are the named constants that you list. Each constant is the one and only object of its kind. That makes the type safe, because nobody can pass in a stray string. It also makes an enum a natural fit for a [`switch`](/synapse/programming-languages/java/control-flow/conditionals).

```java run
import static java.lang.IO.println;

enum Day { MON, TUE, WED, THU, FRI, SAT, SUN }

public class Main {
    public static void main(String[] args) {
        Day d = Day.WED;
        println(d);
        println(d.ordinal());
        String kind = switch (d) {
            case SAT, SUN -> "weekend";
            default -> "weekday";
        };
        println(kind);
        println(Day.values().length);
    }
}
```

**Output:**
```
WED
2
weekday
7
```

**Analysis.**

- `Day.WED` prints its own name.
- `ordinal()` is its position, counting from zero, so it's `2` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Enum.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.Enum">[3]</abbr></a>.
- The `switch` classified it as a `weekday`.
- `Day.values()` returns all seven constants.

A `Day` variable can hold *only* one of these seven, or `null`. There's no eighth day. You can't assign a misspelled one either, because the compiler checks every `Day` value against the declared set.

Java declares each constant for you as a `public static final` field that holds an instance of the enum type <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.9.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.9.3">[4]</abbr></a>. It creates those instances exactly once, when it initializes the enum class. A variable of the enum type can refer only to those instances, so the set of valid values is fixed at compile time.

Each constant is the only instance of its kind, so `==` is safe for enums. In fact, the JLS explicitly permits it "in place of the `equals` method" <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.9.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.9.1">[5]</abbr></a>.

**See it in action.** The set is closed, so the compiler can check that a `switch` *expression* over an enum covers every constant. If you cover only some of them, and write no `default`, it won't compile:

```java run
import static java.lang.IO.println;

enum Day { MON, TUE, WED, THU, FRI, SAT, SUN }

public class Main {
    public static void main(String[] args) {
        Day d = Day.WED;
        String s = switch (d) {
            case MON -> "monday";
            case TUE -> "tuesday";
        };
        println(s);
    }
}
```

**Compiler error:**
```
Main.java:8: error: the switch expression does not cover all possible input values
        String s = switch (d) {
                   ^
```

This `switch` handles only two of the seven days, yet it must produce a value. So the compiler demands the rest (or a `default`). With an enum, "I forgot a case" becomes a build error instead of a bug.

To turn text from outside the program into an enum constant, use `valueOf`. The text must match the name exactly, including upper and lower case:

```java run
import static java.lang.IO.println;

enum Day { MON, TUE, WED, THU, FRI, SAT, SUN }

public class Main {
    public static void main(String[] args) {
        println(Day.valueOf("WED"));
        println(Day.valueOf("WED") == Day.WED);
        println(Day.valueOf("wed"));
    }
}
```

**Output** *(prints two lines, then a thrown exception):*
```
WED
true
Exception in thread "main" java.lang.IllegalArgumentException: No enum constant Day.wed
```

`valueOf("WED")` returned the existing constant, so `==` is `true`. But `"wed"` doesn't exactly match any name, so it throws. If a person typed the text, clean it up first, for example with `toUpperCase()`. Be ready to handle the exception anyway.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use an enum, not `int` codes or `String`s, for any value that comes from a fixed, known set, such as states, directions, days or modes.

The cost is that you have to declare the type. The payoff is type safety (no invalid values), readable names, and a `switch` that points out a forgotten case at compile time.

</div>

---

## 2. Rich enums: fields and methods

Enum constants are real objects, so they can carry both **data** and **behavior**. Give the enum a constructor and some fields, and pass each constant its values in parentheses. Then add methods that use those values.

```java run
enum Planet {
    EARTH(9.81), MARS(3.71), MOON(1.62);

    private final double gravity;
    Planet(double gravity) { this.gravity = gravity; }
    double weightOf(double mass) { return mass * gravity; }
}

public class Main {
    public static void main(String[] args) {
        for (Planet p : Planet.values()) {
            System.out.printf("%s: %.1f%n", p, p.weightOf(10));
        }
    }
}
```

**Output:**
```
EARTH: 98.1
MARS: 37.1
MOON: 16.2
```

**Analysis.** Each constant passed a `gravity` value to the enum's constructor (`EARTH(9.81)`). The constructor stored it in a field, and `weightOf` used it. So `Planet` isn't only three names. It's three objects, each with a value and a method, and `values()` lets you loop over them.

We chose to make the field `final`, because nothing should change a planet's gravity. The JLS doesn't require it, though. An enum with a field that isn't `final` compiles fine, and any code that can reach the field can then change it. Keep enum fields `final`, because every part of the program shares the one instance.

`EARTH(9.81)` calls the enum's constructor when Java creates the constant. That happens once, when Java initializes the enum class <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.9.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.9.3">[4]</abbr></a>. The fields and methods turn each constant into a small object that describes itself. In other words, an enum is a class whose instances are fixed and named.

The constructor is private even when you write no modifier <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.9.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.9.2">[6]</abbr></a>, so no other code can create a new constant:

```java run
enum Planet {
    EARTH(9.81);

    private final double gravity;
    Planet(double gravity) { this.gravity = gravity; }
}

public class Main {
    public static void main(String[] args) {
        Planet p = new Planet(3.71);
    }
}
```

**Compiler error:**
```
Main.java:10: error: enum classes may not be instantiated
        Planet p = new Planet(3.71);
                   ^
```

**See it in action.** This pattern replaces code that breaks easily. Without it, you'd write something like `double gravityFor(int planetCode)`, with a `switch` on a code, or keep the values in separate arrays that must line up. You'd have to keep those in sync by hand.

With it, the data lives *on* the constant. To add a planet, you add one line, and nothing can get out of step.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Put the data and behavior of each constant *in* the enum (fields, a constructor, methods). Don't put them in a `switch` somewhere else.

The cost is a longer enum declaration. The payoff is that each constant is complete in itself. When you add or change one, you edit a single place.

</div>

---

## 3. Records: immutable data carriers

A **record** is a class whose whole job is to hold data. You declare its **components**, and Java generates the rest <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.10.3">[7]</abbr></a>:

- a `private final` field for each component
- a **canonical constructor** that takes every component, in order
- an accessor method for each component, with the same name as the component
- `equals`, `hashCode` and `toString`, over all the components

```java run
import static java.lang.IO.println;

record Point(int x, int y) {}

public class Main {
    public static void main(String[] args) {
        Point a = new Point(1, 2);
        Point b = new Point(1, 2);
        println(a);
        println(a.x() + "," + a.y());
        println(a.equals(b));
        println(a.hashCode() == b.hashCode());
    }
}
```

**Output:**
```
Point[x=1, y=2]
1,2
true
true
```

**Analysis.** That single line, `record Point(int x, int y) {}`, gave us all of this:

- a constructor: `new Point(1, 2)`
- accessors: `a.x()` and `a.y()`, with parentheses
- a readable `toString`: `Point[x=1, y=2]`
- a **correct** `equals`/`hashCode` pair: `a.equals(b)` is `true`, and their hash codes match

In [equals & hashCode](/synapse/programming-languages/java/core-libraries/equals-and-hashcode), you saw how much hand-written code that contract took. A record generates it from the components, the same way every time. (One warning: the format of `toString` is not a contract. The API says that it "is subject to change" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Record.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.Record">[8]</abbr></a>, so never write code that parses it.)

A record class is `final` without you writing it. Its superclass is always `java.lang.Record`, so it can't `extend` another class <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.10">[9]</abbr></a>. The compiler derives the members from the component list, and you can still add your own methods.

You can also check the values in a **compact constructor**. That's a constructor with no parameter list, which runs before Java assigns the fields <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10.4.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.10.4.2">[10]</abbr></a>:

```java run
import static java.lang.IO.println;

record Range(int low, int high) {
    Range {                                   // compact constructor: no parameter list
        if (low > high) {
            throw new IllegalArgumentException("low " + low + " > high " + high);
        }
    }

    int length() {
        return high - low;
    }
}

public class Main {
    public static void main(String[] args) {
        Range r = new Range(2, 5);
        println(r + " has length " + r.length());
        new Range(5, 2);
    }
}
```

**Output** *(prints one line, then a thrown exception):*
```
Range[low=2, high=5] has length 3
Exception in thread "main" java.lang.IllegalArgumentException: low 5 > high 2
```

The compact constructor rejected `(5, 2)`, so an invalid `Range` can never exist. `length()` is an ordinary method that we added to the record.

**See it in action.** You can't change a record's fields. They're `final`, and there are no setters, so you can't assign one after construction:

```java run
import static java.lang.IO.println;

record Point(int x, int y) {}

public class Main {
    public static void main(String[] args) {
        Point p = new Point(1, 2);
        p.x = 5;
        println(p);
    }
}
```

**Compiler error:**
```
Main.java:8: error: x has private access in Point
        p.x = 5;
         ^
1 error
```

The compiler rejects `p.x = 5`, because the field is `private` and `final`. From outside the record, you can read it only through the accessor, `p.x()`. To "change" a point, you build a new one.

**Watch out: a mutable component.** `final` protects the field, not the object that the field refers to. You saw the same with the `final` array in [Encapsulation & Access Modifiers](/synapse/programming-languages/java/classes-and-objects/encapsulation-and-access-modifiers). So a record that holds a `List` shares that list with whoever else has it:

```java run
import java.util.ArrayList;
import java.util.List;

import static java.lang.IO.println;

record Team(String name, List<String> members) {}

public class Main {
    public static void main(String[] args) {
        List<String> people = new ArrayList<>(List.of("Ada"));
        Team t = new Team("core", people);
        people.add("Linus");
        t.members().add("Grace");
        println(t);
    }
}
```

**Output:**
```
Team[name=core, members=[Ada, Linus, Grace]]
```

The "immutable" `Team` changed twice: once through the caller's `people` list, and once through its own accessor. The fix is to make a defensive copy in the compact constructor. `List.copyOf` makes a copy that nobody can modify:

```java run
import java.util.ArrayList;
import java.util.List;

import static java.lang.IO.println;

record Team(String name, List<String> members) {
    Team {
        members = List.copyOf(members);       // defensive, unmodifiable copy
    }
}

public class Main {
    public static void main(String[] args) {
        List<String> people = new ArrayList<>(List.of("Ada"));
        Team t = new Team("core", people);
        people.add("Linus");
        println(t);
        t.members().add("Grace");
    }
}
```

**Output** *(prints one line, then a thrown exception):*
```
Team[name=core, members=[Ada]]
Exception in thread "main" java.lang.UnsupportedOperationException
```

Now the caller's later `add` no longer reaches the record, and the list that you get from the accessor refuses changes.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use a record for any group of values that shouldn't change: coordinates, a name-and-email pair, or a `Map` key. Check the values in a compact constructor, and copy any mutable components there too.

The cost is that you can't change a record's fields, and a record can't extend a class. The payoff is a correct, short value type. A hand-written class would take dozens of lines of repetitive code.

</div>

---

## 4. Sealed types: a first look

A **sealed** interface or class limits which types may implement or extend it. Usually, a `permits` clause names them. You can leave the clause out when the subtypes are in the same file, and the compiler then works out the list itself <a href="https://openjdk.org/jeps/409" target="_blank" rel="noopener noreferrer"><abbr title="JEP 409: Sealed Classes">[2]</abbr></a>.

Either way, the set of subtypes is *closed*, so the compiler knows every possible one. That's what makes exhaustive pattern matching possible (a `switch` that covers every type), as you'll see in [Sealed Classes & Pattern Matching](/synapse/programming-languages/java/robust-oop/sealed-classes-and-pattern-matching).

```java run
import static java.lang.IO.println;

sealed interface Shape permits Circle, Square {}
record Circle(double radius) implements Shape {}
record Square(double side) implements Shape {}

public class Main {
    public static void main(String[] args) {
        Shape s = new Circle(2.0);
        println(s);
    }
}
```

**Output:**
```
Circle[radius=2.0]
```

```mermaid
classDiagram
  class Shape { <<sealed interface>> }
  class Circle { +double radius }
  class Square { +double side }
  Shape <|.. Circle
  Shape <|.. Square
```

**Analysis.** `Shape` permits exactly `Circle` and `Square`. Both are records here, because records and sealed types work well together. The diagram shows the closed family: a `Shape` is either a `Circle` or a `Square`, and nothing else can claim to be one. A plain interface can't promise that, because any class anywhere may implement it.

With `sealed … permits A, B`, you write the allowed subtypes into the type itself, and the compiler lets only those types extend or implement it. Each of them must then say whether the family stays closed below it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.1.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.1.1.2">[11]</abbr></a>:

- `final`: it has no subclasses (a record is always `final`).
- `sealed`: it has its own `permits` list.
- `non-sealed`: it's open again, to any subclass.

An interface can't be `final`, so a permitted interface must be `sealed` or `non-sealed`. If a plain class doesn't choose, the compiler rejects it: `class Square implements Shape {}` gives `error: sealed, non-sealed or final modifiers expected`.

**See it in action.** A type that isn't in the `permits` clause can't join the family:

```java run
sealed interface Shape permits Circle {}
record Circle(double radius) implements Shape {}
record Triangle(double base) implements Shape {}

public class Main {
    public static void main(String[] args) { }
}
```

**Compiler error:**
```
Main.java:3: error: class is not allowed to extend sealed class: Shape (as it is not listed in its 'permits' clause)
```

`Triangle` tried to implement `Shape` without permission, so the compiler rejected it. The family stays exactly `{Circle}`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Seal an interface or class when you want its subtypes to be *closed and known*. Examples are shapes, the nodes of a syntax tree, or the possible results of an operation. Use records for the individual cases.

The cost is that you have to list the permitted types, and update that list whenever you add one, or keep the whole family in one file. The payoff is a closed family that the compiler can reason about. It lets you write an exhaustive `switch` over the subtypes with no `default`, as you'll see in [Sealed Classes & Pattern Matching](/synapse/programming-languages/java/robust-oop/sealed-classes-and-pattern-matching).

</div>

---

## 5. Mental-model summary

| Principle | Consequence |
|---|---|
| An enum is a fixed, type-safe set of named constant instances | No invalid value; exhaustive `switch` flags a forgotten case; `==` is safe |
| `valueOf` matches a constant's name exactly | `valueOf("wed")` throws `IllegalArgumentException` for `WED` |
| Enum constants can carry fields and methods; the constructor is private | Per-constant data lives on the constant; `new Planet(…)` does not compile |
| A record generates fields, constructor, accessors, `equals`/`hashCode`/`toString` | A value type in one line, with the contract correct for free |
| Record fields are `private final`, read via `x()` accessors | You can't assign them; "change" means build a new record |
| `final` protects the field, not the object it refers to | Copy mutable components in a compact constructor (`List.copyOf`) |
| A `sealed` type's `permits` clause closes its subtype set | Only listed types may implement it, each `final`, `sealed` or `non-sealed` |

## 6. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `the switch expression does not cover all possible input values` on an enum | a constant is missing from the `switch` | add the missing constants, or a `default` |
| `IllegalArgumentException: No enum constant Day.wed` | `valueOf` is exact, case included | normalise the text first, and catch the exception for bad input |
| `enum classes may not be instantiated` | `new` on an enum | use a constant, or add one to the enum |
| `x has private access in Point` when assigning | record fields are `private final` | read with `x()`; build a new record to "change" it |
| A record's list changed after construction | `final` does not freeze the referenced object | `List.copyOf` in a compact constructor |
| `'{' expected` after `record … (…) extends` | a record cannot extend a class | implement an interface instead |
| `class is not allowed to extend sealed class` | the type is not in the `permits` clause | add it to `permits`, or leave it out of the family |
| `sealed, non-sealed or final modifiers expected` | a permitted class did not choose | declare it `final`, `sealed` or `non-sealed`, or make it a record |
| `int` or `String` codes for a fixed set of values | no enum | an enum, for type safety, names and `switch` checking |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "What does Day.FRI.ordinal() return?", "input": "enum Day { MON, TUE, WED, THU, FRI, SAT, SUN }", "lang": "java", "options": ["5", "4", "It throws"], "answer": "4"}
```

```quiz
{"prompt": "What does new Planet(3.71) do?", "input": "enum Planet {\n    EARTH(9.81);\n\n    Planet(double g) { … }\n}", "lang": "java", "options": ["Creates a second planet", "It does not compile", "IllegalArgumentException at run time"], "answer": "It does not compile"}
```

```quiz
{"prompt": "What does it print on JDK 25?", "input": "record Money(int cents, String currency) {}\n\nSystem.out.println(new Money(100, \"USD\"));", "lang": "java", "options": ["Money@1b6d3586", "Money[cents=100, currency=USD]", "100 USD"], "answer": "Money[cents=100, currency=USD]"}
```

```quiz
{"prompt": "Team has no compact constructor. What does team.members() show?", "input": "record Team(List<String> members) {}\n\nList<String> list = new ArrayList<>(List.of(\"Ada\"));\nTeam team = new Team(list);\nlist.add(\"Linus\");", "lang": "java", "options": ["The added element too", "Only the original elements", "It throws UnsupportedOperationException"], "answer": "The added element too"}
```

```quiz
{"prompt": "Does the record compile?", "input": "sealed interface Shape permits Circle, Square {}\n\nrecord Rectangle(double w, double h) implements Shape {}", "lang": "java", "options": ["Yes, records are always allowed", "Yes, but only with non-sealed", "No, Rectangle is not in the permits clause"], "answer": "No, Rectangle is not in the permits clause"}
```

---

## 📚 Sources

1. JEP 395: Records (Java 16) — <a href="https://openjdk.org/jeps/395" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/395</a>
2. JEP 409: Sealed Classes (Java 17) — <a href="https://openjdk.org/jeps/409" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/409</a>
3. `java.lang.Enum`, Java SE 25 API (`ordinal()`: "the initial constant is assigned an ordinal of zero"; `valueOf`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Enum.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Enum.html</a>
4. *The Java Language Specification, Java SE 25*, Section 8.9.3 "Enum Members" (each constant is an implicitly declared `public static final` field) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.9.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.9.3</a>
5. *The Java Language Specification, Java SE 25*, Section 8.9.1 "Enum Constants" (`==` "in place of the equals method") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.9.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.9.1</a>
6. *The Java Language Specification, Java SE 25*, Section 8.9.2 "Enum Body Declarations" (a constructor with no access modifier is `private`) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.9.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.9.2</a>
7. *The Java Language Specification, Java SE 25*, Section 8.10.3 "Record Members" (a component field "is private, final, and non-static") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10.3</a>
8. `java.lang.Record`, Java SE 25 API (the `toString` format "is subject to change") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Record.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Record.html</a>
9. *The Java Language Specification, Java SE 25*, Section 8.10 "Record Classes" (implicitly `final`; the direct superclass is `Record`) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10</a>
10. *The Java Language Specification, Java SE 25*, Section 8.10.4.2 "Compact Canonical Constructors" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10.4.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10.4.2</a>
11. *The Java Language Specification, Java SE 25*, Section 8.1.1.2 "`sealed`, `non-sealed`, and `final` Classes" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.1.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.1.2</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Give `Day` a `boolean isWeekend()` method, and predict what `Day.SAT.isWeekend()` and `Day.MON.isWeekend()` return.
2. For `record Money(int cents, String currency) {}`, predict what printing `new Money(100, "USD")` shows. Then predict what you get when you compare two equal `Money` values with `.equals`.
3. Given `sealed interface Shape permits Circle, Square {}`, predict whether `record Rectangle(double w, double h) implements Shape {}` compiles. What one change makes it compile?

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. `isWeekend()`**

`Day.SAT.isWeekend()` is `true`, and `Day.MON.isWeekend()` is `false`. It's safe to compare with `==` here, because each enum constant exists exactly once.

```java run
import static java.lang.IO.println;

enum Day {
    MON, TUE, WED, THU, FRI, SAT, SUN;

    boolean isWeekend() {
        return this == SAT || this == SUN;
    }
}

public class Main {
    public static void main(String[] args) {
        println(Day.SAT.isWeekend());
        println(Day.MON.isWeekend());
    }
}
```

**Output:**
```
true
false
```

**2. Printing and comparing `Money`**

- Printing shows the record's name and every component: `Money[cents=100, currency=USD]`.
- Two `Money` values with equal components are `equals`, because the record generated that method, and a `hashCode` to match.

```java run
import static java.lang.IO.println;

record Money(int cents, String currency) {}

public class Main {
    public static void main(String[] args) {
        Money a = new Money(100, "USD");
        Money b = new Money(100, "USD");
        println(a);
        println(a.equals(b));
        println(a == b);
    }
}
```

**Output:**
```
Money[cents=100, currency=USD]
true
false
```

**3. `Rectangle` and the sealed `Shape`**

It doesn't compile, because `Shape` permits only `Circle` and `Square`. To fix it, make one change: add `Rectangle` to the `permits` clause.

To see javac reject it, delete the first `//` on the marked line:

```java run
import static java.lang.IO.println;

sealed interface Shape permits Circle, Square {}
record Circle(double r) implements Shape {}
record Square(double side) implements Shape {}
// record Rectangle(double w, double h) implements Shape {}   // ✗ javac: class is not allowed to extend sealed class: Shape

public class Main {
    public static void main(String[] args) {
        println(new Square(2));
    }
}
```

**Output:**
```
Square[side=2.0]
```

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
