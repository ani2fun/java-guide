---
title: Conditionals
summary: if/else picks a path from a boolean, and an else-if chain picks one of many, in order. A switch statement selects on a value and falls through without break. A switch expression (arrow form) returns a value, never falls through, and must be exhaustive. The ternary ?: is a conditional that yields a value. Every branch is shown with verified output, including the missing-braces, misordered-chain and fall-through traps.
prereqs: []
---

# Conditionals — Choosing a Path

A program that always does the same thing is like a calculator with one button. **Conditionals** let a program choose: run this code when a condition holds, and that code when it doesn't. Every choice depends on a `boolean`, the [yes/no type from the last chapter](/synapse/programming-languages/java/control-flow/booleans-and-logic).

Java gives you four ways to branch:

- `if`/`else` for one decision
- `else if` chains for many
- `switch` for selecting among constant values
- the ternary `?:` for a choice that *produces a value*

The newest form, the `switch` **expression**, is designed so that the oldest `switch` trap can't happen.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- **Conditionals** let a program choose which code to run.
- Every choice depends on a `boolean`.
- Java gives you four forms: `if`/`else`, `else if` chains, `switch`, and the ternary `?:`.

</div>

Every output below came from compiling and running the code.

**You'll be able to:** predict which branch of an `if`/`else if` chain runs, and order a chain so the narrow test comes first; name the statement that a braceless `if`, a stray semicolon or a dangling `else` controls, and fix it with braces; predict what a `switch` statement prints with and without `break`, and name the types a `switch` accepts; write a `switch` expression with several labels per case and a `yield`, and explain why it must cover every value; use `?:` to choose a value, and predict its type when the two branches differ.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [`if` and `else`](#1-if-and-else)
2. [`else if` chains](#2-else-if-chains)
3. [The `switch` statement](#3-the-switch-statement)
4. [`switch` expressions](#4-switch-expressions)
5. [The ternary operator `?:`](#5-the-ternary-operator-)
6. [Mental-model summary](#6-mental-model-summary)
7. [Gotcha checklist](#7-gotcha-checklist)
8. [Check yourself](#-check-yourself)
9. [Sources](#-sources)

---

## 1. `if` and `else`

An `if` runs its block only when a `boolean` condition is `true`. You can add an `else`, which runs when the condition is `false`.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int temp = 5;
        if (temp < 10) {
            println("cold");
        } else {
            println("warm");
        }
    }
}
```

**Output:**
```
cold
```

**Analysis.** `temp < 10` is `true`, so the `if` block ran, and Java skipped the `else` block. Exactly one of the two blocks runs, never both.

The condition must be a `boolean` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.9" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.9">[1]</abbr></a>. [Booleans & Logic](/synapse/programming-languages/java/control-flow/booleans-and-logic) promised that Java refuses a number, and here's the refusal:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int count = 3;
        if (count) {
            println("some");
        }
    }
}
```

**Compiler error:**
```
Main.java:6: error: incompatible types: int cannot be converted to boolean
        if (count) {
            ^
1 error
```

Write the full question instead: `if (count != 0)`.

What an `if` controls depends on the braces:

- `if (cond) { … }` guards a **block**, which is everything inside the braces.
- `if (cond) stmt;`, without braces, guards only the *single statement* right after it. The statement after that isn't part of the `if` at all, however you indent it.

**See it in action.** That single-statement rule becomes a classic trap when the indentation is misleading:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        boolean cold = false;
        if (cold) println("wear a coat");
            println("leave the house");
    }
}
```

**Output:**
```
leave the house
```

`cold` is `false`, so Java correctly skipped `wear a coat`. But `leave the house` printed anyway. The indentation suggests that the `if` guards both lines, but it guards only the first one. An `if` without braces controls exactly one statement, so the second line runs no matter what.

**Watch out: a stray semicolon.** A `;` on its own is a statement too. It's called the **empty statement**, and it does nothing <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.6" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.6">[3]</abbr></a>. If you put one right after the condition, that empty statement is all the `if` guards:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int temp = 25;
        if (temp < 10); {
            println("cold");
        }
    }
}
```

**Output:**
```
cold
```

`25 < 10` is `false`, yet `cold` printed anyway. The `if` ended at the `;`, so the braces after it form an ordinary block that always runs.

**The dangling `else`.** When you write two `if`s without braces, an `else` belongs to the **nearest** `if`, whatever the indentation suggests <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.5">[2]</abbr></a>:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        boolean member = false;
        boolean sale = true;
        if (member)
            if (sale) println("member sale price");
        else
            println("full price");
        println("done");
    }
}
```

**Output:**
```
done
```

The indentation says that a non-member pays `full price`. But the `else` belongs to `if (sale)`, and that inner `if` sits inside `if (member)`. `member` is `false`, so neither line ran. Braces put the `else` where the indentation meant it to go:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        boolean member = false;
        boolean sale = true;
        if (member) {
            if (sale) println("member sale price");
        } else {
            println("full price");
        }
    }
}
```

**Output:**
```
full price
```

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Always use braces, even for a one-line body: `if (cond) { … }`. The cost is two extra characters.

The payoff is that "what does this `if` control?" has one answer: the block. Without braces, the answer depends on where the semicolons are and which `if` is nearest. That's how a guarded line and a line that always runs can end up looking the same.

</div>

---

## 2. `else if` chains

To choose among more than two paths, chain them with `else if`. Java tests each condition in order. It runs the **first** block whose condition is `true`, and skips the rest.

`else if` isn't a keyword of its own. It's an `else` whose one statement happens to be another `if` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.9" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.9">[1]</abbr></a>. So a chain is a set of `if`s nested inside `else`s, written without the extra indentation.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int score = 85;
        if (score >= 90) println("A");
        else if (score >= 80) println("B");
        else if (score >= 70) println("C");
        else println("F");
    }
}
```

**Output:**
```
B
```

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
  S["score = 85"] --> Q1{"score &gt;= 90 ?"}
  Q1 -->|"true"| A["print A"]
  Q1 -->|"false"| Q2{"score &gt;= 80 ?"}
  Q2 -->|"true"| B["print B"]
  Q2 -->|"false"| Q3{"score &gt;= 70 ?"}
  Q3 -->|"true"| C["print C"]
  Q3 -->|"false"| F["print F"]
```

**Analysis.** `score` is `85`. The chain checks `>= 90` (false), then `>= 80` (true), so it prints `B`. It skips the remaining tests, including `>= 70`, which would also have been true. The first match wins, and the rest never run.

This chain leaves out the braces so that each branch fits on one line. That's safe here, because every branch is a single statement. If you add a second statement to any branch, you'll need the braces.

Java works through the chain from top to bottom, and it's finished as soon as one condition matches. So it reaches a later condition only when every earlier one was false. In other words, the order sets the priority.

**See it in action.** If you put a broad condition before a narrow one, the narrow one never gets a chance to run:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int score = 95;
        if (score >= 70) println("C");
        else if (score >= 90) println("A");
        else println("F");
    }
}
```

**Output:**
```
C
```

`95` deserves an `A`, but Java checks `score >= 70` first, and that matches. So the program prints `C` and never reaches `>= 90`. The compiler sees nothing wrong. The code is legal, but the conditions are in the wrong order.

**Watch out: a chain with no final `else`.** People often use a chain to set a variable. Without a final `else`, there may be a path that sets nothing, and the compiler spots it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-16.html" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Chapter 16">[10]</abbr></a>:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int score = 85;
        String grade;
        if (score >= 90) {
            grade = "A";
        } else if (score >= 80) {
            grade = "B";
        }
        println(grade);
    }
}
```

**Compiler error:**
```
Main.java:12: error: variable grade might not have been initialized
        println(grade);
                ^
1 error
```

`score` is `85` here, so `grade` would be `"B"`. But the compiler doesn't run the program. It checks every path, and a score below `80` fails both tests and leaves `grade` unset.

You met this rule in [Variables & Primitive Types](/synapse/programming-languages/java/first-steps/variables-and-primitive-types): a variable must have a value before you read it. To close the gap, add a final `else { grade = "F"; }`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** In an `else if` chain, the first match wins, so put the conditions in order from narrowest to broadest. If a chain sets a variable, end it with an `else`.

The cost of a wrong order is a *silent* wrong result, not an error. When ranges overlap, read the chain as "first true wins", and put the tightest test on top.

</div>

---

## 3. The `switch` statement

When you want to match one value against several constants, a `switch` is easier to read than a long chain.

- Each `case` labels a constant.
- `break` ends the chosen branch.
- `default` catches everything else.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int day = 3;
        switch (day) {
            case 1: println("Mon"); break;
            case 2: println("Tue"); break;
            case 3: println("Wed"); break;
            default: println("other");
        }
    }
}
```

**Output:**
```
Wed
```

**Analysis.** `day` is `3`, so execution jumped to `case 3` and printed `Wed`, and then `break` ended the `switch`. Java skipped the other cases entirely.

A `switch` statement *jumps* to the matching `case` label, and then runs **straight down** until it reaches a `break` or the end <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.11.3">[5]</abbr></a>. So the `break` matters. Without it, execution "falls through": it runs into the next case's code and ignores that case's label.

**See it in action.** If you leave out the `break`s, one match runs several cases:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int day = 1;
        switch (day) {
            case 1: println("Mon");
            case 2: println("Tue");
            case 3: println("Wed"); break;
            default: println("other");
        }
    }
}
```

**Output:**
```
Mon
Tue
Wed
```

`day` is `1`, so execution entered at `case 1` and printed `Mon`. With no `break` there, it fell through into `case 2` (`Tue`) and `case 3` (`Wed`), and stopped only at the `break`. One value printed three lines.

**What a `switch` can test.** The value in `switch ( … )` is called the **selector**. It can be a `char`, `byte`, `short` or `int`, or an object such as a `String` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.11">[4]</abbr></a>. Java matches a `String` case with `.equals`, so upper and lower case matter:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String command = "stop";
        switch (command) {
            case "go": println("moving"); break;
            case "stop": println("halted"); break;
            default: println("unknown: " + command);
        }
        command = "Stop";
        switch (command) {
            case "go": println("moving"); break;
            case "stop": println("halted"); break;
            default: println("unknown: " + command);
        }
    }
}
```

**Output:**
```
halted
unknown: Stop
```

Java refuses a `long`, `float`, `double` or `boolean` selector:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        long id = 3L;
        switch (id) {
            case 1: println("one"); break;
            default: println("other");
        }
    }
}
```

**Compiler error:**
```
Main.java:6: error: primitive patterns are a preview feature and are disabled by default.
        switch (id) {
               ^
  (use --enable-preview to enable primitive patterns)
Main.java:7: error: constant label of type int is not compatible with switch selector type long
            case 1: println("one"); break;
                 ^
2 errors
```

The first message hints at where Java is heading. JDK 25 has a *preview* feature that would allow these selectors <a href="https://openjdk.org/jeps/507" target="_blank" rel="noopener noreferrer"><abbr title="JEP 507: Primitive Types in Patterns, instanceof, and switch (Third Preview) (JDK 25)">[12]</abbr></a>.

A preview feature isn't part of the standard language yet. It works only with the `--enable-preview` flag, and it can still change. Without that flag, a `long` selector is an error.

Each `case` label must also be a **constant**: a literal, or a `final` variable set from one <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.11">[4]</abbr></a>. If you put an ordinary variable after `case`, you get `constant expression required`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** End every `case` of a `switch` *statement* with `break` (or `return`), unless you want fall-through on purpose.

The cost of this older form, with its colons and `break`s, is exactly this trap. If you forget a `break`, you get no warning, and too much code runs. The arrow form in the next section removes the trap.

</div>

---

## 4. `switch` expressions

Since JDK 14, a `switch` can be an **expression** that produces a value. You write it with `case … ->` arrows <a href="https://openjdk.org/jeps/361" target="_blank" rel="noopener noreferrer"><abbr title="JEP 361: Switch Expressions (JDK 14)">[8]</abbr></a>. It has no fall-through, and you can assign the whole thing to a variable.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int day = 3;
        String name = switch (day) {
            case 1 -> "Mon";
            case 2 -> "Tue";
            case 3 -> "Wed";
            default -> "other";
        };
        println(name);
    }
}
```

**Output:**
```
Wed
```

**Analysis.** The `switch (day) { … }` produced `"Wed"`, and that value went into `name`. Each arrow case gives a value, and *only* the matching case runs. So you need no `break`, and fall-through can't happen. The `;` at the end finishes the assignment statement.

One case can list several values, separated by commas. The arrow form also works in a plain `switch` statement, one that produces no value:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int day = 6;
        String kind = switch (day) {
            case 1, 2, 3, 4, 5 -> "weekday";
            case 6, 7 -> "weekend";
            default -> "no such day";
        };
        println(kind);
        switch (day) {
            case 6, 7 -> println("sleep in");
            default -> println("alarm at 7");
        }
    }
}
```

**Output:**
```
weekend
sleep in
```

When a case needs more than one expression, give it a block in braces. The block then hands back its value with **`yield`** <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.21" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.21">[7]</abbr></a>:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int day = 6;
        String plan = switch (day) {
            case 6, 7 -> {
                String base = "rest";
                yield base + " (weekend)";
            }
            default -> "work";
        };
        println(plan);
    }
}
```

**Output:**
```
rest (weekend)
```

If you forget the `yield`, the block ends with no value to hand back:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int day = 6;
        String plan = switch (day) {
            case 6, 7 -> {
                String base = "rest";
            }
            default -> "work";
        };
        println(plan);
    }
}
```

**Compiler error:**
```
Main.java:9: error: switch rule completes without providing a value
            }
            ^
  (switch rules in switch expressions must either provide a value or throw)
1 error
```

An arrow `case X -> value` runs only its right-hand side, and that gives the whole `switch` its value. Because the code *uses* that value (assigns it, returns it or prints it), the compiler insists that the `switch` is **exhaustive**. That means it must cover every possible input, or it won't compile <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.28.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.28.1">[6]</abbr></a>.

**See it in action.** If you leave a gap and have no `default`, the compiler refuses:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int day = 3;
        String name = switch (day) {
            case 1 -> "Mon";
            case 2 -> "Tue";
        };
        println(name);
    }
}
```

**Compiler error:**
```
Main.java:6: error: the switch expression does not cover all possible input values
        String name = switch (day) {
                      ^
1 error
```

An `int` can be many values besides `1` and `2`, and a `switch` *expression* must always produce a value. So the missing cases give you a compile error, not a surprise at run time. Add a `default ->`, and it compiles.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use an arrow `switch` expression when you're computing a value from one of several cases. It can't fall through, and the compiler checks for you that it's exhaustive.

The cost is that you must handle every case, or add a `default`. But that's the whole point: the compiler turns "I forgot a branch" from a run-time bug into a build error.

Java 21 extends this to `sealed` types and pattern matching <a href="https://openjdk.org/jeps/441" target="_blank" rel="noopener noreferrer"><abbr title="JEP 441: Pattern Matching for switch (JDK 21)">[11]</abbr></a>. [Sealed Classes & Pattern Matching](/synapse/programming-languages/java/robust-oop/sealed-classes-and-pattern-matching) covers both.

</div>

---

## 5. The ternary operator `?:`

The smallest choice is to pick one of two *values*, based on a condition. For that, use the ternary operator, `cond ? a : b`. It's a conditional that is itself an expression. It gives you `a` when `cond` is true, and `b` when it isn't <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.25" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.25">[9]</abbr></a>.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int age = 20;
        String status = age >= 18 ? "adult" : "minor";
        println(status);
        int a = 7, b = 3;
        println(a > b ? a : b);
    }
}
```

**Output:**
```
adult
7
```

**Analysis.** `age >= 18` is true, so the first ternary produced `"adult"`. In the second one, `a > b` is true, so it produced `a` (`7`). That's a one-line "max". Because a ternary *gives you a value*, it can sit on the right of `=` or inside a `println`.

When the two values have different numeric types, the result takes the wider type, as in [arithmetic](/synapse/programming-languages/java/first-steps/numbers-and-arithmetic) <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.25" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.25.2">[9]</abbr></a>. Even the value that was chosen changes type:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        boolean whole = true;
        println(whole ? 1 : 2.5);
    }
}
```

**Output:**
```
1.0
```

The condition chose `1`, and `1` became `1.0`, because the whole expression has one type, `double`.

`?:` is an **expression**, so it has a value. `if` is a **statement**, so it doesn't. That's why you can assign or print a ternary directly, but you can't do that with an `if`.

**See it in action.** If you use `if` where Java needs a value, the code doesn't compile, because a statement has no value to assign:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        boolean cond = true;
        String s = if (cond) "yes" else "no";
        println(s);
    }
}
```

**Compiler error** *(first of several as the parser recovers):*
```
Main.java:6: error: illegal start of expression
        String s = if (cond) "yes" else "no";
                   ^
```

An expression can't start with `if`, so Java rejects `String s = if …`. Use the ternary instead, because it's an expression: `String s = cond ? "yes" : "no";`.

**Watch out: a ternary inside a `+` chain.** `?:` binds more loosely than `+` and every comparison. So without parentheses, the text joins the number first:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int age = 20;
        println("status: " + age >= 18 ? "adult" : "minor");
    }
}
```

**Compiler error:**
```
Main.java:6: error: bad operand types for binary operator '>='
        println("status: " + age >= 18 ? "adult" : "minor");
                                 ^
  first type:  String
  second type: int
1 error
```

`"status: " + age` became the text `"status: 20"`, and `>=` can't compare text with `18`. Put the ternary in parentheses: `"status: " + (age >= 18 ? "adult" : "minor")` prints `status: adult`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `?:` to choose between two *values* in one expression (`max = a > b ? a : b`). Use `if` to choose between two *actions*. Put a ternary in parentheses whenever it sits inside a longer expression.

The cost of `?:` is readability. Nested ternaries (`a ? b : c ? d : e`) quickly become unreadable. Keep each one to a single, simple choice, and use `if`/`else` or a `switch` expression for anything with more branches.

</div>

---

## 6. Mental-model summary

| Principle | Consequence |
|---|---|
| `if` guards a block; braceless `if` guards one statement | Always use braces, or an "indented" line runs unconditionally |
| `;` is a statement; `else` belongs to the nearest `if` | `if (c);` guards nothing; braces decide which `if` owns an `else` |
| An `else if` chain runs the first true branch, then stops | Order conditions narrowest-first; end with `else` when the chain sets a variable |
| A `switch` *statement* falls through without `break` | A forgotten `break` runs into the next case — end each with `break` |
| A `switch` tests `char`, `byte`, `short`, `int` or an object such as `String` | `long`, `double` and `boolean` selectors do not compile; `case` labels are constants |
| A `switch` *expression* (`->`) yields a value, no fall-through | It must be exhaustive; a block case hands its value back with `yield` |
| `?:` is an expression (has a value); `if` is a statement | Use `?:` to choose a value; its type is the wider of the two branches |

## 7. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `incompatible types: int cannot be converted to boolean` on an `if` | a number as the condition, `if (count)` | `if (count != 0)` |
| A line runs even though the `if` was false | no braces: the `if` guarded only the statement before it | add `{ }` |
| A block runs whatever the condition | a `;` straight after `if ( … )` | delete the `;` |
| An `else` runs for the wrong case, or never | a dangling `else` attached to the nearest `if` | braces around the inner `if` |
| A value gets the wrong branch in an `else if` chain | a broader condition listed before a narrower one | reorder narrowest-first |
| `variable grade might not have been initialized` after a chain | some path through the chain sets nothing | add a final `else` that sets it |
| `cannot find symbol` for a variable set inside an `if` | it was declared inside the block, so it ends with the block | declare it before the `if` |
| A `switch` prints several cases for one value | missing `break`s caused fall-through | add `break`, or use the arrow form |
| A `String` case never matches | the text differs in letter case (`"Stop"` vs `"stop"`) | make the cases match the input exactly |
| `primitive patterns are a preview feature` on a `switch` | a `long`, `double`, `float` or `boolean` selector | an `if` chain, or an `int` selector |
| `constant expression required` | a plain variable after `case` | a literal, or a `final` constant |
| `the switch expression does not cover all possible input values` | an arrow `switch` used as a value isn't exhaustive | add the missing cases or a `default ->` |
| `switch rule completes without providing a value` | a block case with no `yield` | end the block with `yield value;` |
| `illegal start of expression` on an `if` | `if` used where a value was needed | the ternary `cond ? a : b` |
| A ternary prints `1.0` where you expected `1` | the other branch is a `double`, so both are | make both branches the same type |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "What does it print?", "input": "int score = 85;\nif (score >= 70) {\n    System.out.println(\"C\");\n} else if (score >= 90) {\n    System.out.println(\"A\");\n} else {\n    System.out.println(\"F\");\n}", "lang": "java", "options": ["A", "F", "C"], "answer": "C"}
```

```quiz
{"prompt": "What does it print?", "input": "int temp = 25;\nif (temp < 10); {\n    System.out.println(\"cold\");\n}", "lang": "java", "options": ["Nothing", "cold", "It does not compile"], "answer": "cold"}
```

```quiz
{"prompt": "Which selector type does javac 21 reject in switch ( … )?", "options": ["String", "char", "long"], "answer": "long"}
```

```quiz
{"prompt": "A switch expression on an int has cases 1 -> \"Mon\" and 2 -> \"Tue\", and no default. What happens?", "options": ["It does not compile: the switch expression does not cover all possible input values", "It compiles, and returns null for other days", "It compiles, and throws for other days"], "answer": "It does not compile: the switch expression does not cover all possible input values"}
```

```quiz
{"prompt": "What does it print?", "input": "boolean whole = true;\nSystem.out.println(whole ? 1 : 2.5);", "lang": "java", "options": ["1", "1.0", "2.5"], "answer": "1.0"}
```

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 14.9 "The `if` Statement" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.9" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.9</a>
2. *The Java Language Specification, Java SE 25*, Section 14.5 "Statements" (the dangling `else`: "an `else` clause belongs to the innermost `if` to which it might possibly belong") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.5" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.5</a>
3. *The Java Language Specification, Java SE 25*, Section 14.6 "The Empty Statement" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.6" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.6</a>
4. *The Java Language Specification, Java SE 25*, Section 14.11 "The `switch` Statement" (selector types; case constants; `String` cases use `equals`) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11</a>
5. *The Java Language Specification, Java SE 25*, Section 14.11.3 "Execution of a `switch` Statement" (fall through) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.3</a>
6. *The Java Language Specification, Java SE 25*, Section 15.28.1 "The Switch Block of a `switch` Expression" ("It is a compile-time error if a switch expression is not exhaustive") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.28.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.28.1</a>
7. *The Java Language Specification, Java SE 25*, Section 14.21 "The `yield` Statement" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.21" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.21</a>
8. JEP 361: Switch Expressions (JDK 14) — <a href="https://openjdk.org/jeps/361" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/361</a>
9. *The Java Language Specification, Java SE 25*, Section 15.25 "Conditional Operator `? :`" and Section 15.25.2 "Numeric Conditional Expressions" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.25" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.25</a>
10. *The Java Language Specification, Java SE 25*, Chapter 16 "Definite Assignment" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-16.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-16.html</a>
11. JEP 441: Pattern Matching for `switch` (JDK 21) — <a href="https://openjdk.org/jeps/441" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/441</a>
12. JEP 507: Primitive Types in Patterns, `instanceof`, and `switch` (Third Preview) (JDK 25) — <a href="https://openjdk.org/jeps/507" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/507</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. For the [Section 2](#2-else-if-chains) grade chain, predict the printed letter for `score = 90`, then `score = 70`, then `score = 69`.
2. Take the [Section 3](#3-the-switch-statement) `switch` and predict the output for `day = 2` **with** the `break`s, and again **without** them.
3. Rewrite the grade chain as a `switch` expression that assigns the letter to a `String` and prints it. Decide what its `default` should be. Build it, and confirm that it works.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. The grade chain**

The chain checks from the top and stops at the first test that passes:

| `score` | First test that passes | Prints |
|---|---|---|
| 90 | `score >= 90` | `A` |
| 70 | `score >= 70` | `C` |
| 69 | none, so the final `else` runs | `F` |

**2. The `switch` with `day = 2`**

- **With** every `break`: it prints `Tue`, and then the `break` leaves the `switch`.
- **Without** the `break`s: it enters at `case 2` and **falls through** every case below it. It prints `Tue`, `Wed` and `other`.

**3. The chain as a `switch` expression**

A `case` needs a constant, not a range like `>= 90`. So switch on the tens digit instead. `score / 10` is integer division, which turns 85 into `8`.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int score = 85;
        String grade = switch (score / 10) {
            case 10, 9 -> "A";
            case 8 -> "B";
            case 7 -> "C";
            default -> "F";
        };
        println(score + " -> " + grade);
    }
}
```

**Output:**
```
85 -> B
```

Change `score` and click Run again. It gives `A` for 100 and 90, `C` for 70, and `F` for 69.

The `default` is the fail grade. A `switch` expression must cover every value, and `default` does that for you. It also catches bad input: `-5` gives `F`.

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
