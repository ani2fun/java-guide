---
title: Sealed Classes & Pattern Matching
summary: Pattern matching tests a value's type and binds it in one step (o instanceof Circle c), and the binding is in scope only where the test is known to be true. Switch pattern matching (JDK 21) dispatches on type, with when guards, case null, and dominance checks on case order. Record patterns take components apart directly, nesting as deep as the data. Over a sealed hierarchy, the switch is exhaustive with NO default, so a forgotten case is a compile error. Together, sealed types, records and pattern switches are Java's data-oriented design. An underscore (_) stands for a pattern or variable you never use. Every behavior is shown with verified output.
prereqs: []
---

# Sealed Classes & Pattern Matching — A Closed Set of Cases

[Enums & Records](/synapse/programming-languages/java/core-libraries/enums-and-records) introduced `sealed` (a closed set of subtypes) and `record` (a data carrier). This lesson is where they finally pay off:

- **Pattern matching** tests a value's type *and* binds it to a variable, all in one move. `o instanceof Circle c` replaces the test-then-cast you wrote for [`equals`](/synapse/programming-languages/java/core-libraries/equals-and-hashcode) and in [Inheritance & Polymorphism](/synapse/programming-languages/java/robust-oop/inheritance-and-polymorphism).
- **Switch pattern matching** (JDK 21) extends the [`switch`](/synapse/programming-languages/java/control-flow/conditionals) so it can dispatch on type. **Record patterns** let you deconstruct a record's components inline.
- Here's the keystone: over a **sealed** hierarchy, the compiler knows every possible subtype. So a `switch` that covers them all needs **no `default`**. Add a subtype the `switch` doesn't handle, and you get a compile error, not a silent fall-through.

That combination — `sealed` + `record` + pattern `switch` — is Java's answer to data-oriented programming.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- **Pattern matching** tests a type and binds it in one move — `o instanceof Circle c`.
- **Switch pattern matching** dispatches on type; **record patterns** deconstruct components inline.
- Over a **sealed** hierarchy, the `switch` is **exhaustive with no `default`** — a forgotten case is a compile error.
- Together, `sealed` + `record` + pattern `switch` make up Java's data-oriented design.

</div>

Every output below was produced by compiling and running the code on Java 25.

**You'll be able to:** rewrite a test-then-cast as an `instanceof` with a binding, and predict where the binding is in scope; write a pattern `switch` with a `when` guard and a `case null`, and predict which case runs; predict whether a `switch` over a sealed type compiles without a `default`, and name the error when a case is missing or dominated; deconstruct a nested record with record patterns, and replace the parts you don't need with `_`.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How to read the "The idea" boxes.** Each one is built in three moves:

1. **The mechanics** — what the compiler and the JVM *do*.
2. **A concrete bite** — a specific, runnable failure (often a real compiler error), shown so the trap is visible.
3. **The earned rule** — the decision heuristic, now justified rather than asserted, plus its cost.

</div>

---

## Table of contents

1. [Pattern matching for `instanceof`](#1-pattern-matching-for-instanceof)
2. [Switch pattern matching](#2-switch-pattern-matching)
3. [Exhaustiveness over a sealed hierarchy](#3-exhaustiveness-over-a-sealed-hierarchy)
4. [Record patterns](#4-record-patterns)
5. [Mental-model summary](#5-mental-model-summary)
6. [Gotcha checklist](#6-gotcha-checklist)
7. [Check yourself](#-check-yourself)
8. [Sources](#-sources)

---

## 1. Pattern matching for `instanceof`

A **type pattern** — `o instanceof Type var` — tests whether `o` is a `Type`, and if it is, binds it to `var`, already cast. It's been standard since Java 16 <a href="https://openjdk.org/jeps/394" target="_blank" rel="noopener noreferrer"><abbr title="JEP 394: Pattern Matching for instanceof (JDK 16)">[1]</abbr></a>. The binding is in scope wherever the test is known to be true, so test-and-cast becomes a single step.

```java run
import static java.lang.IO.println;

public class Main {
    static String describe(Object o) {
        if (o instanceof String s) {
            return "string of length " + s.length();
        } else if (o instanceof Integer i) {
            return "int doubled = " + (i * 2);
        }
        return "unknown";
    }
    public static void main(String[] args) {
        println(describe("hello"));
        println(describe(21));
        println(describe(3.14));
    }
}
```

**Output:**
```
string of length 5
int doubled = 42
unknown
```

**Analysis.** `o instanceof String s` did three things at once: it checked the type, cast the value, and bound `s`. That's why the branch could call `s.length()` without an explicit `(String) o`. Likewise, `i` was a ready-to-use `Integer`. Compare that with the old style from [`equals`](/synapse/programming-languages/java/core-libraries/equals-and-hashcode): `if (!(o instanceof Point)) return false; Point p = (Point) o;` The pattern collapses the redundant cast away.

**The idea.**
*The mechanics.* The compiler introduces the binding variable only where the pattern is provably true <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.3.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 6.3.1">[5]</abbr></a>. The cast is implicit and guaranteed safe, so you can't get a `ClassCastException` from a mismatched manual cast.

"Provably true" also covers the code *after* a negated test that returns. So the early-exit style works too:

```java run
import static java.lang.IO.println;

public class Main {
    static int length(Object o) {
        if (!(o instanceof String s)) {
            return -1;
        }
        return s.length();
    }
    public static void main(String[] args) {
        println(length("hello"));
        println(length(42));
    }
}
```

**Output:**
```
5
-1
```

The `if` returns whenever `o` isn't a `String`. So on the line after it, `o` must be a `String`, and `s` is in scope there <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.3.2.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 6.3.2.2">[10]</abbr></a>.

*Concrete bite.* The redundancy this removes is real. The classic `instanceof` + cast names the type twice, and the two can drift apart. The pattern names the type once and binds the result, so there's no second cast to get wrong.

*Watch out: a binding where the test may have failed.* With `||`, the right side runs only when the left side is `false` — which is exactly when `s` was never bound:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Object o = "hello";
        if (o instanceof String s || s.isEmpty()) {
            println("?");
        }
    }
}
```

**Compiler error:**
```
Main.java:6: error: cannot find symbol
        if (o instanceof String s || s.isEmpty()) {
                                     ^
  symbol:   variable s
  location: class Main
1 error
```

With `&&`, the same code compiles, because the right side runs only when the test succeeded. `o instanceof String s && s.isEmpty()` is the usual form.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Wherever you check a type and then use it, write `o instanceof Type var` instead of a separate test and cast.

- The cost is close to nothing: it's strictly less code.
- The payoff: no redundant cast, no chance of a mismatched one, and a binding scoped exactly to where it's valid. It's also the building block for the switch patterns coming up next.

</div>

---

## 2. Switch pattern matching

Since JDK 21, a `switch` can match on **type patterns** <a href="https://openjdk.org/jeps/441" target="_blank" rel="noopener noreferrer"><abbr title="JEP 441: Pattern Matching for switch (JDK 21)">[3]</abbr></a>: each `case Type var ->` handles values of that type and binds the variable. This turns a chain of `instanceof`/`else if` into a clean multi-way dispatch.

```java run
import static java.lang.IO.println;

public class Main {
    static String describe(Object o) {
        return switch (o) {
            case String s -> "string: " + s;
            case Integer i -> "int: " + i;
            default -> "other";
        };
    }
    public static void main(String[] args) {
        println(describe("hi"));
        println(describe(42));
        println(describe(3.14));
    }
}
```

**Output:**
```
string: hi
int: 42
other
```

**Analysis.** The `switch` matched each value against the type patterns: a `String` took the first case (binding `s`), an `Integer` took the second, and the `Double` fell through to `default`. This is the [arrow `switch` expression](/synapse/programming-languages/java/control-flow/conditionals), generalized from constants to *types*. Each case both tests the type and binds a usable variable, and the whole thing produces a value.

**The idea.**
*The mechanics.* The `switch` evaluates the selector once, then tries each `case` pattern from top to bottom, running the first one that matches and binding its variable. A pattern `switch` must be **exhaustive**: some case has to match every possible value <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.1.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.11.1.1">[7]</abbr></a>. That's true for a `switch` *statement* with patterns too, not just for an expression. With `Object` as the selector type, there are unboundedly many possible types, so you need a `default`.

Two more tools let you refine the cases <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.11.1">[6]</abbr></a>:

- A **guard**, `when condition`, adds a test after the type matches.
- `case null` handles a `null` selector, which otherwise matches no case.

```java run
import static java.lang.IO.println;

public class Main {
    static String classify(Object o) {
        return switch (o) {
            case null -> "nothing";
            case String s when s.isEmpty() -> "empty string";
            case String s when s.length() > 5 -> "long string: " + s;
            case String s -> "short string: " + s;
            case Integer i when i < 0 -> "negative int";
            case Integer i -> "int: " + i;
            default -> "other: " + o;
        };
    }
    public static void main(String[] args) {
        println(classify(""));
        println(classify("pattern"));
        println(classify("hi"));
        println(classify(-3));
        println(classify(7));
        println(classify(null));
        println(classify(2.5));
    }
}
```

**Output:**
```
empty string
long string: pattern
short string: hi
negative int
int: 7
nothing
other: 2.5
```

**Analysis.** `"hi"` matched `String s` three times, but the first two guards were `false`, so it reached the unguarded `case String s`. `null` went to `case null`. And `2.5` is a `Double`, which no case names, so it fell through to `default`.

*Concrete bite.* This replaces the verbose `if (o instanceof A a) … else if (o instanceof B b) …` ladder with a flat, value-producing form. The `default` is required *only* because the selector type (`Object`) is open. Close the type set with `sealed`, and the next section removes even that.

*Watch out: a `null` selector without `case null`.* `default` doesn't match `null`. Without a `case null`, a `null` selector throws a `NullPointerException` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.11.3">[8]</abbr></a>:

```java run
import static java.lang.IO.println;

public class Main {
    static String describe(Object o) {
        return switch (o) {
            case String s -> "string: " + s;
            case Integer i -> "int: " + i;
            default -> "other";
        };
    }
    public static void main(String[] args) {
        println(describe("hi"));
        println(describe(null));
    }
}
```

**Output** *(prints `string: hi`, then a thrown exception):*
```
string: hi
Exception in thread "main" java.lang.NullPointerException
```

To fix it, add `case null ->`, or check for `null` before the `switch`.

*Watch out: a general case before a specific one.* Cases are tried in order. Put `case CharSequence cs` first, and it takes every `String`, so a later `case String s` could never run. javac calls that later case **dominated**, and rejects it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.11.1">[6]</abbr></a>:

```java run
import static java.lang.IO.println;

public class Main {
    static String describe(Object o) {
        return switch (o) {
            case CharSequence cs -> "text: " + cs;
            case String s -> "string: " + s;
            default -> "other";
        };
    }
    public static void main(String[] args) {
        println(describe("hi"));
    }
}
```

**Compiler error:**
```
Main.java:7: error: this case label is dominated by a preceding case label
            case String s -> "string: " + s;
                 ^
1 error
```

The fix is to put `case String s` first. Note that a *guarded* case doesn't dominate, which is why `classify` could list `case String s when …` before `case String s`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Whenever you'd otherwise write an `instanceof` chain to dispatch on a value's type, use a pattern `switch`. It's flatter, it binds each case, and it yields a value.

- The cost: a `default` for open types, a `case null` when `null` can arrive, and care with ordering (specific before general).
- The payoff: readable type-based dispatch, which becomes exhaustive and `default`-free over a sealed hierarchy.

</div>

---

## 3. Exhaustiveness over a sealed hierarchy

When the selector is a [`sealed`](/synapse/programming-languages/java/core-libraries/enums-and-records) type, the compiler knows *every* permitted subtype. So a `switch` that covers them all is **exhaustive with no `default`** — and if it misses one, you get a compile error.

```java run
sealed interface Shape permits Circle, Square {}
record Circle(double radius) implements Shape {}
record Square(double side) implements Shape {}

public class Main {
    static double area(Shape s) {
        return switch (s) {
            case Circle c -> Math.PI * c.radius() * c.radius();
            case Square sq -> sq.side() * sq.side();
        };
    }
    public static void main(String[] args) {
        System.out.printf("%.2f%n", area(new Circle(2.0)));
        System.out.printf("%.2f%n", area(new Square(3.0)));
    }
}
```

**Output:**
```
12.57
9.00
```

```mermaid
classDiagram
  class Shape { <<sealed interface>> }
  class Circle { +double radius }
  class Square { +double side }
  Shape <|.. Circle
  Shape <|.. Square
```

**Analysis.** `Shape` permits exactly `Circle` and `Square`, so a `switch` that handles both is *complete*. No `default` was needed, and the compiler accepted it. Each case bound the matched shape and computed its area. This is the payoff of the whole design: the type system guarantees that the `switch` covers every case.

**The idea.**
*The mechanics.* Because `sealed` closes the subtype set <a href="https://openjdk.org/jeps/409" target="_blank" rel="noopener noreferrer"><abbr title="JEP 409: Sealed Classes (JDK 17)">[4]</abbr></a>, the compiler can verify that a `switch` handles every one of them <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.1.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.11.1.1">[7]</abbr></a>. Exhaustiveness is checked at compile time, so completeness is *proven*, not assumed.

*Concrete bite.* Leave out a permitted case, and it won't compile:

```java run
sealed interface Shape permits Circle, Square {}
record Circle(double radius) implements Shape {}
record Square(double side) implements Shape {}

public class Main {
    static double area(Shape s) {
        return switch (s) {
            case Circle c -> Math.PI * c.radius() * c.radius();
        };
    }
    public static void main(String[] args) { }
}
```

**Compiler error:**
```
Main.java:7: error: the switch expression does not cover all possible input values
        return switch (s) {
```

`Square` is missing, so the `switch` isn't exhaustive over `Shape`, and that's a compile error. Now here's the real win. Add a *third* permitted shape later, and *every* such `switch` stops compiling until you handle it. The compiler becomes your checklist of "places to update when the data model grows."

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Model a closed set of cases as a `sealed` hierarchy, and dispatch with a `default`-free `switch`, so exhaustiveness gets checked.

- The cost: keeping the `permits` list and the switches in step — though the compiler enforces that for you.
- The payoff: a new case can't silently slip through. A `default`, by contrast, would quietly swallow the new type at run time.

</div>

---

## 4. Record patterns

When the cases are [records](/synapse/programming-languages/java/core-libraries/enums-and-records), a **record pattern** can deconstruct them <a href="https://openjdk.org/jeps/440" target="_blank" rel="noopener noreferrer"><abbr title="JEP 440: Record Patterns (JDK 21)">[2]</abbr></a>. `case Circle(double r) ->` matches a `Circle` *and* binds its component `r` directly, so you skip the accessor call.

```java run
sealed interface Shape permits Circle, Rect {}
record Circle(double radius) implements Shape {}
record Rect(double w, double h) implements Shape {}

public class Main {
    static double area(Shape s) {
        return switch (s) {
            case Circle(double r) -> Math.PI * r * r;
            case Rect(double w, double h) -> w * h;
        };
    }
    public static void main(String[] args) {
        System.out.printf("%.2f%n", area(new Circle(2.0)));
        System.out.printf("%.2f%n", area(new Rect(3.0, 4.0)));
    }
}
```

**Output:**
```
12.57
12.00
```

**Analysis.** `case Circle(double r)` matched a `Circle` and bound its `radius` component to `r` in one step, with no `c.radius()` call. `Rect(double w, double h)` bound both components at once. The pattern mirrors the record's *shape*: you read its data by destructuring it, which is the inverse of constructing it.

**The idea.**
*The mechanics.* A record pattern matches the record type, then gets each component by invoking its accessor method <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.30.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.30.2">[9]</abbr></a>. Record patterns can nest, and `var` lets the compiler infer a component's type. So a single case can match and destructure nested data, and a guard can test the parts:

```java run
import static java.lang.IO.println;

record Point(int x, int y) {}
record Line(Point start, Point end) {}

public class Main {
    static String describe(Object o) {
        return switch (o) {
            case Line(Point(var x1, var y1), Point(var x2, var y2)) when x1 == x2 ->
                "vertical line at x = " + x1;
            case Line(Point(var x1, var y1), Point(var x2, var y2)) ->
                "line from (" + x1 + ", " + y1 + ") to (" + x2 + ", " + y2 + ")";
            default -> "not a line";
        };
    }
    public static void main(String[] args) {
        println(describe(new Line(new Point(2, 0), new Point(2, 9))));
        println(describe(new Line(new Point(0, 0), new Point(3, 4))));
        println(describe("text"));
    }
}
```

**Output:**
```
vertical line at x = 2
line from (0, 0) to (3, 4)
not a line
```

**Analysis.** The first `Line` has `x1 == x2`, so the guarded case took it. The second one failed the guard and fell through to the unguarded `Line` case. Four coordinates were bound in a single `case`, with no accessor calls and no casts.

**Unnamed patterns and variables.** The vertical-line case binds `y1` and `y2`, then never reads them. Since JDK 22, you can write an underscore, `_`, for any pattern or variable that you have to declare but never use <a href="https://openjdk.org/jeps/456" target="_blank" rel="noopener noreferrer"><abbr title="JEP 456: Unnamed Variables &amp; Patterns (JDK 22)">[11]</abbr></a>:

```java run
import java.util.List;

import static java.lang.IO.println;

record Point(int x, int y) {}
record Line(Point start, Point end) {}

public class Main {
    static String describe(Object o) {
        return switch (o) {
            case Line(Point(var x1, _), Point(var x2, _)) when x1 == x2 ->
                "vertical line at x = " + x1;
            case Line _ -> "some other line";
            default -> "not a line";
        };
    }
    public static void main(String[] args) {
        println(describe(new Line(new Point(2, 0), new Point(2, 9))));
        println(describe(new Line(new Point(0, 0), new Point(3, 4))));
        println(describe("text"));

        int count = 0;
        for (String _ : List.of("a", "b", "c")) count++;   // only the count matters
        println("count = " + count);

        try {
            Integer.parseInt("twelve");
        } catch (NumberFormatException _) {               // the exception isn't used
            println("not a number");
        }
    }
}
```

**Output:**
```
vertical line at x = 2
some other line
not a line
count = 3
not a number
```

**Analysis.** `Point(var x1, _)` matched a `Point` with any `y`, without naming it. `case Line _` matched every other `Line` and bound nothing. Outside patterns, `_` stood in for a loop variable and a `catch` parameter that the code never reads. `_` isn't a name, so you can't read it back: `System.out.println(_)` gives `error: underscore not allowed here`. What you gain is a declaration that says "unused" and that the compiler holds you to.

*Concrete bite.* This is the heart of data-oriented programming:

- `sealed` defines the set of shapes data can take.
- `record`s define each shape's fields.
- A pattern `switch` consumes them by destructuring, exhaustively.

Here, the behavior lives *outside* the data (in the `switch`) — the opposite of the polymorphism you saw in [inheritance](/synapse/programming-languages/java/robust-oop/inheritance-and-polymorphism). It's a better fit when the operations vary more than the data does.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Combine `sealed` + `record` + record-pattern `switch` to model and process closed sets of structured data: results, expressions, events, shapes.

- The cost: you have to choose this style over class polymorphism. Use polymorphism when *behavior* travels with each type and the subtypes are open. Use sealed types and patterns when the type set is *closed* and operations get added from outside.
- The payoff: concise, exhaustive, destructuring code that the compiler keeps complete.

</div>

---

## 5. Mental-model summary

| Principle | Consequence |
|---|---|
| `o instanceof Type var` tests and binds in one step | Replaces test-then-cast; the binding is scoped to where it's true |
| A binding exists only where its test is known to be true | After `!(o instanceof T t)` that returns, `t` is usable; on the right of `\|\|`, it is not |
| A pattern `switch` dispatches on type, binding each case | Flattens an `instanceof`/`else if` chain into a value-producing form |
| A pattern `switch` must be exhaustive, statement or expression | An open selector type needs `default` |
| `when` guards refine a case; `case null` handles `null` | Without `case null`, a `null` selector throws `NullPointerException`, `default` or not |
| A case that an earlier unguarded case covers is dominated | Specific cases before general ones, or javac rejects the switch |
| Over a `sealed` type, a covering `switch` needs no `default` | The compiler proves exhaustiveness; a missing case won't compile |
| Record patterns deconstruct components, and nest | `case Line(Point(var x1, var y1), Point p2)` binds parts directly |
| `_` declares a pattern or variable you never use (JDK 22) | `case Line(Point(var x, _), _)`; `catch (Exception _)`; `_` can't be read |

## 6. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| Still writing `(Type) o` after an `instanceof` | the old test-then-cast | use `o instanceof Type var` to bind the cast result once |
| `cannot find symbol … variable s` after an `instanceof String s` | the binding is used where the test may have failed (the right of `\|\|`, an `else`) | use `&&`, or the negated early-return form |
| `the switch statement does not cover all possible input values` | a pattern `switch` statement over an open type with no `default` | add `default`, or make the type `sealed` |
| `the switch expression does not cover all possible input values`, over a sealed type | a permitted subtype is unhandled | add its case (don't reach for `default`) |
| `this case label is dominated by a preceding case label` | a general case sits above a specific one | put the specific case first |
| `NullPointerException` from a `switch` that has a `default` | `default` does not match `null` | add `case null ->` |
| Adding a subtype silently does the wrong thing | a `default` swallows it | drop the `default` over a sealed type, so the compiler flags every switch |
| Calling accessors in every case | — | use a record pattern (`case Rect(double w, double h)`) to bind components directly |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "Does it compile?", "input": "Object o = \"hello\";\nif (o instanceof String s || s.isEmpty()) {\n    …\n}", "lang": "java", "options": ["Yes", "No: cannot find symbol s, because s is unbound when the left side is false", "Yes, but it throws NullPointerException"], "answer": "No: cannot find symbol s, because s is unbound when the left side is false"}
```

```quiz
{"prompt": "A pattern switch on Object has case String s, case Integer i and default, but no case null. What does passing null do?", "options": ["It throws NullPointerException", "It runs the default case", "It does not compile"], "answer": "It throws NullPointerException"}
```

```quiz
{"prompt": "The switch has no JNull case and no default. What happens?", "input": "sealed interface Json permits JNull, JNum, JStr {}\n\nString kind = switch (json) {\n    case JNum n -> \"number\";\n    case JStr s -> \"string\";\n};", "lang": "java", "options": ["It compiles; JNull falls through", "It compiles; JNull throws at run time", "the switch expression does not cover all possible input values"], "answer": "the switch expression does not cover all possible input values"}
```

```quiz
{"prompt": "With the Section 4 describe, what does this print?", "input": "record Point(int x, int y) {}\nrecord Line(Point start, Point end) {}\n\ndescribe(new Line(new Point(2, 0), new Point(2, 9)));", "lang": "java", "options": ["line from (2, 0) to (2, 9)", "vertical line at x = 2", "not a line"], "answer": "vertical line at x = 2"}
```

<details>
<summary>Answers to the 🧪 box at the end of this lesson (predict first, then open)</summary>

**1. `describe` as a pattern `switch`**

It prints the same three lines as the [Section 1](#1-pattern-matching-for-instanceof) `if` chain. Each `case` checks the type and binds the variable, just as `instanceof String s` did.

```java run
import static java.lang.IO.println;

public class Main {
    static String describe(Object o) {
        return switch (o) {
            case String s -> "string of length " + s.length();
            case Integer i -> "int doubled = " + (i * 2);
            default -> "unknown";
        };
    }

    public static void main(String[] args) {
        println(describe("hello"));
        println(describe(21));
        println(describe(3.14));
    }
}
```

**Output:**
```
string of length 5
int doubled = 42
unknown
```

**2. A `Json` switch that skips `JNull`**

It doesn't compile. `Json` permits `JNull`, so the compiler knows the `switch` leaves a value unhandled:

```java run
import static java.lang.IO.println;

sealed interface Json permits JNull, JNum, JStr {}
record JNull() implements Json {}
record JNum(double v) implements Json {}
record JStr(String s) implements Json {}

public class Main {
    static String show(Json j) {
        return switch (j) {
            case JNum n -> "number " + n.v();
            case JStr s -> "string " + s.s();
        };
    }

    public static void main(String[] args) {
        println(show(new JNum(1)));
    }
}
```

**Compiler error:**
```
Main.java:10: error: the switch expression does not cover all possible input values
        return switch (j) {
               ^
1 error
```

Add `case JNull n -> "null";` and it compiles.

**3. `area(new Rect(2, 5))`**

It prints `10.00`. No `default` is needed: `Shape` permits only `Circle` and `Rect`, and both have a case, so the compiler knows the `switch` is complete.

```java run
sealed interface Shape permits Circle, Rect {}
record Circle(double radius) implements Shape {}
record Rect(double w, double h) implements Shape {}

public class Main {
    static double area(Shape s) {
        return switch (s) {
            case Circle(double r) -> Math.PI * r * r;
            case Rect(double w, double h) -> w * h;
        };
    }

    public static void main(String[] args) {
        System.out.printf("%.2f%n", area(new Rect(2, 5)));
    }
}
```

**Output:**
```
10.00
```

</details>

---

## 📚 Sources

1. JEP 394: Pattern Matching for `instanceof` (JDK 16) — <a href="https://openjdk.org/jeps/394" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/394</a>
2. JEP 440: Record Patterns (JDK 21) — <a href="https://openjdk.org/jeps/440" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/440</a>
3. JEP 441: Pattern Matching for `switch` (JDK 21) — <a href="https://openjdk.org/jeps/441" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/441</a>
4. JEP 409: Sealed Classes (JDK 17) — <a href="https://openjdk.org/jeps/409" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/409</a>
5. *The Java Language Specification, Java SE 25*, Section 6.3.1 "Scope for Pattern Variables in Expressions" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.3.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.3.1</a>
6. *The Java Language Specification, Java SE 25*, Section 14.11.1 "Switch Blocks" (guards; `case null`; "It is a compile-time error if any switch label in a switch block is dominated") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.1</a>
7. *The Java Language Specification, Java SE 25*, Section 14.11.1.1 "Exhaustive Switch Blocks" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.1.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.1.1</a>
8. *The Java Language Specification, Java SE 25*, Section 14.11.3 "Execution of a `switch` Statement" (a `null` selector with no matching label throws `NullPointerException`) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.3</a>
9. *The Java Language Specification, Java SE 25*, Section 14.30.2 "Pattern Matching" ("Each record component of v is determined by invoking the accessor method") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.30.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.30.2</a>
10. *The Java Language Specification, Java SE 25*, Section 6.3.2.2 "`if` Statements" (a pattern variable introduced "when false" is in scope after an `if` whose body cannot complete normally) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.3.2.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.3.2.2</a>
11. JEP 456: Unnamed Variables & Patterns (JDK 22) — <a href="https://openjdk.org/jeps/456" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/456</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Rewrite the [Section 1](#1-pattern-matching-for-instanceof) `describe` as a pattern `switch`, and predict its three outputs.
2. Take `sealed interface Json permits JNull, JNum, JStr {}`, with records `JNull()`, `JNum(double v)` and `JStr(String s)`. Predict whether a `switch` handling only `JNum` and `JStr` compiles, and the error if not.
3. Predict the area printed by `area(new Rect(2, 5))` using the [Section 4](#4-record-patterns) record pattern, and explain why no `default` is needed.

</div>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
