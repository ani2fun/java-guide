---
title: Booleans & Logic
summary: Java's boolean is its own type, with exactly two values and no truthiness. A condition must be a real boolean, so boolean b = 1 and if (1) won't compile, and the compiler catches the =/== slip. Covers comparisons, the logical operators &&, || and !, short-circuit evaluation as a guard, precedence, and the floating-point equality trap. Every example is compiled and run.
prereqs: []
---

# Booleans & Logic — Yes/No as a Real Type

Every decision in a program comes down to a yes-or-no question. Java gives those questions their own type, `boolean`, with exactly two values: `true` and `false`.

- **Nothing else counts as a yes or no.** `1` isn't "true", `0` isn't "false", and the compiler rejects code that mixes them up. This surprises newcomers from C or Python, where numbers can also act as conditions.
- You build conditions from **comparisons** (`<`, `==`, …), and you combine them with the **logical operators** `&&`, `||` and `!`.
- `&&` and `||` **short-circuit**: they stop as soon as they know the answer.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- `boolean` is its own type, with exactly two values: `true` and `false`.
- **Nothing else counts** as a yes or no, so `1` and `0` are not conditions.
- You build conditions from **comparisons**, combine them with `&&`, `||` and `!`, and rely on **short-circuit** evaluation.

</div>

This lesson builds on two earlier ones: the [primitive types](/synapse/programming-languages/java/first-steps/variables-and-primitive-types), because `boolean` is one of the eight, and the [comparison of `==` vs `.equals`](/synapse/programming-languages/java/first-steps/strings-the-basics) from strings. Every output below came from compiling and running the code.

**You'll be able to:** predict the value of a comparison or a `&&`/`||`/`!` expression, including a compound one with a `!` in front; explain why `boolean b = 1` and `1 < x < 10` do not compile, and fix each; put a guard on the left of `&&`, and predict when the right side never runs; add the parentheses a condition needs where `!`, `+` and a comparison meet; compare two `double` values with a tolerance instead of `==`.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [The `boolean` type: no truthiness](#1-the-boolean-type-no-truthiness)
2. [Comparisons produce booleans](#2-comparisons-produce-booleans)
3. [The logical operators `&&`, `||`, `!`](#3-the-logical-operators---)
4. [Short-circuit evaluation](#4-short-circuit-evaluation)
5. [Precedence and a floating-point caveat](#5-precedence-and-a-floating-point-caveat)
6. [Mental-model summary](#6-mental-model-summary)
7. [Gotcha checklist](#7-gotcha-checklist)
8. [Check yourself](#-check-yourself)
9. [Sources](#-sources)

---

## 1. The `boolean` type: no truthiness

A `boolean` holds one of exactly two values, `true` or `false` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.2.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.2.5">[1]</abbr></a>. You write them in lowercase, without quotes.

They're **boolean literals**: values that you write straight into the code, like `42` or `'A'`. They aren't text, and they aren't keywords either <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.9" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.9">[2]</abbr></a>. And that's the whole type.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        boolean isReady = true;
        boolean done = false;
        println(isReady);
        println(done);
    }
}
```

**Output:**
```
true
false
```

**Analysis.** We made two `boolean` variables with two values, and they printed as `true` and `false`. There's no third option, and no number can stand in for either one. A `boolean` is *only* ever `true` or `false`.

`boolean` is a separate type, with no link to the integers. C and Python treat zero as false and any other number as true. Java can't convert a number to a `boolean` at all.

**See it in action.** So if you assign a number to a `boolean`, Java doesn't read it as "0 is false, 1 is true". The code doesn't compile:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        boolean b = 1;
        println(b);
    }
}
```

**Compiler error:**
```
Main.java:5: error: incompatible types: int cannot be converted to boolean
        boolean b = 1;
                    ^
1 error
```

`1` is an `int` and `b` is a `boolean`, and Java has no rule that turns one into the other. For the same reason, Java will reject `if (count)` when you meet `if` in the [next chapter](/synapse/programming-languages/java/control-flow/conditionals). A condition must be a `boolean`, never a number.

If you compare a `boolean` with a number, that fails too, with its own message:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        boolean done = true;
        println(done == 1);
    }
}
```

**Compiler error:**
```
Main.java:6: error: incomparable types: boolean and int
        println(done == 1);
                     ^
1 error
```

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** In Java, a condition must be a real `boolean`. To ask "is this non-zero?", write the comparison: `count != 0` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.2.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.2.5">[1]</abbr></a>.

The cost is a few more characters than the bare `count`. The payoff is that a whole family of C bugs can't happen, where a stray integer gets read as true or false. The compiler forbids the mix-up.

</div>

---

## 2. Comparisons produce booleans

You'll rarely write the literals `true` and `false`. Instead, you *compute* booleans by comparing values. Java has six comparison operators. Each one takes two values and produces a `boolean`:

- `<`, `>`, `<=` and `>=` compare sizes.
- `==` asks "equal?", and `!=` asks "not equal?".

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println(3 < 5);
        println(3 == 3);
        println(3 != 3);
        int age = 20;
        boolean adult = age >= 18;
        println(adult);
    }
}
```

**Output:**
```
true
true
false
true
```

**Analysis.** `3 < 5` is `true`, `3 == 3` is `true`, and `3 != 3` is `false`. The last lines show a useful pattern: `age >= 18` makes the comparison, and `adult` stores the resulting `boolean`, ready for a later decision.

On primitives like these, `==` compares values. On *objects*, it compares identity, as [Strings, the Basics](/synapse/programming-languages/java/first-steps/strings-the-basics) showed.

When you compare two different numeric types, Java promotes them first, in the same way that [arithmetic](/synapse/programming-languages/java/first-steps/numbers-and-arithmetic) does <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.20.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.20.1 and Section 15.21.1">[3]</abbr></a>. In a comparison, a `char` counts as its number:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println(5 == 5.0);
        println('a' < 'b');
        println('a' == 97);
    }
}
```

**Output:**
```
true
true
true
```

Java turned `5` into `5.0` before the test, so the two are equal. `'a'` is the number `97`, and `'b'` is `98`.

A comparison is an expression, and its result is a `boolean`. Two operators look alike here. `==` (two equals signs) is the *question* "are these equal?", while `=` (one equals sign) is the *action* "assign".

- A comparison produces a `boolean`.
- An assignment produces the value it assigned <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.26" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.26">[4]</abbr></a>.

**See it in action.** C accepts `if (x = 5)`, with a warning at most, and treats the `5` as true. That's a classic silent bug. Java catches the slip at compile time, because the result of this assignment is an `int`, not a `boolean`:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int x = 3;
        boolean ok = (x = 5);
        println(ok);
    }
}
```

**Compiler error:**
```
Main.java:6: error: incompatible types: int cannot be converted to boolean
        boolean ok = (x = 5);
                        ^
1 error
```

`(x = 5)` assigns `5` to `x`, and its result is the `int` `5`. You can't store that in a `boolean`, so the code doesn't compile. The same typo that compiles and misbehaves in C is a compile error here.

**Watch out: the slip the compiler can't see.** The types are what protect you. When the variable is itself a `boolean`, the assignment produces a `boolean`, so the typo compiles:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        boolean done = false;
        boolean finished = (done = true);
        println(finished);
        println(done);
    }
}
```

**Output:**
```
true
true
```

The line was meant to ask "is `done` true?". Instead, it *set* `done` to `true`, and that's the only reason the answer came out as `true`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `==` to compare and `=` to assign. With numbers, the compiler catches the slip wherever a `boolean` is required.

With a `boolean` variable, it can't. So never compare one with `true` or `false`. Use the variable itself: `done`, or `!done` for "not done". Then there's no `==` to mistype.

</div>

---

## 3. The logical operators `&&`, `||`, `!`

To combine yes/no answers, use the three logical operators:

- `&&` ("and") is true only if **both** sides are true.
- `||` ("or") is true if **either** side is true.
- `!` ("not") flips a `boolean`.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        boolean a = true, b = false;
        println(a && b);
        println(a || b);
        println(!a);
    }
}
```

**Output:**
```
false
true
false
```

**Analysis.** Each line follows its operator's rule:

- `a && b` is `false`, because "and" needs both sides and `b` is false.
- `a || b` is `true`, because "or" needs only one side and `a` is true.
- `!a` flips `true` to `false`.

You build every compound condition (one made of several smaller conditions) from these three operators. Here are all four cases for `&&` and `||`:

| `a` | `b` | `a && b` | `a \|\| b` |
|---|---|---|---|
| `true` | `true` | `true` | `true` |
| `true` | `false` | `false` | `true` |
| `false` | `true` | `false` | `true` |
| `false` | `false` | `false` | `false` |

**Watch out: a chained comparison.** In maths, you write "x is between 1 and 10" as 1 < x < 10. Java rejects that:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int x = 5;
        println(1 < x < 10);
    }
}
```

**Compiler error:**
```
Main.java:6: error: bad operand types for binary operator '<'
        println(1 < x < 10);
                      ^
  first type:  boolean
  second type: int
1 error
```

Java reads `1 < x < 10` as `(1 < x) < 10` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.20" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.20">[5]</abbr></a>. The first `<` gives a `boolean`, and the second `<` then tries to compare that `boolean` with `10`. The message names the two types it got: `boolean` and `int`. To test a range, write two comparisons and join them with `&&`:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int x = 5;
        println(1 < x && x < 10);
        x = 42;
        println(1 < x && x < 10);
    }
}
```

**Output:**
```
true
false
```

Each operator combines `boolean`s into a `boolean`. `!` binds tightest, then `&&`, then `||`. So `!` applies only to the term right after it, not to a whole expression.

**See it in action.** It's easy to get `!` wrong with a compound condition. "Not (a and b)" is **not** the same as "not-a and not-b":

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println(!(true && false));
        println(!true && !false);
    }
}
```

**Output:**
```
true
false
```

Work through the two lines:

- `!(true && false)` is `!(false)`, which is `true`.
- `!true && !false` is `false && true`, which is `false`.

When you negate a compound condition, *and* flips to *or*, and *or* flips to *and*. This is **De Morgan's law**:

- `!(a && b)` equals `!a || !b`.
- `!(a || b)` equals `!a && !b`.

A working-age check shows the second law in action. You can write "not a child and not retired" in either form:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int age = 70;
        boolean working = !(age < 18 || age >= 65);
        boolean same = age >= 18 && age < 65;
        println(working + " " + same);
        age = 30;
        working = !(age < 18 || age >= 65);
        same = age >= 18 && age < 65;
        println(working + " " + same);
    }
}
```

**Output:**
```
false false
true true
```

The two forms agree for both ages. To get from one to the other, `||` became `&&`, and each comparison flipped: `<` to `>=`, and `>=` to `<`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Build conditions from `&&`, `||` and `!`. Write a range as two comparisons joined by `&&`. When you negate a compound test, use De Morgan's law: `!(a && b)` means `!a || !b`.

If you forget the law, the cost is a condition that looks negated but tests the wrong thing. When in doubt, wrap the whole expression in `!( … )`. Don't try to apply the `!` to each part by hand.

</div>

---

## 4. Short-circuit evaluation

`&&` and `||` are **short-circuiting**: they evaluate the left side first, and stop as soon as they know the answer <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.23" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.23">[6]</abbr></a> <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.24" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.24">[7]</abbr></a>.

- `false && anything` is `false`, so Java never looks at the right side.
- `true || anything` is `true`, for the same reason.

This does more than save time. It also lets the left side protect the right side, like a guard:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int x = 0;
        boolean ok = (x != 0) && (10 / x > 0);
        println(ok);
    }
}
```

**Output:**
```
false
```

**Analysis.** `x` is `0`, so `x != 0` is `false`, and `&&` stops there. Java **never evaluates** the right side, `10 / x`, so the divide-by-zero never happens. The whole expression is `false`, and the program runs cleanly. The first test guarded the second.

The two operators mirror each other:

- `&&` evaluates its right side only when the left side is `true`.
- `||` evaluates its right side only when the left side is `false`.

The single-character versions, `&` and `|`, do **not** short-circuit. They always evaluate both sides <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.23" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.23">[6]</abbr></a>.

**See it in action.** If you swap `&&` for `&`, the guard is gone. Both sides run, and `10 / 0` throws:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int x = 0;
        boolean ok = (x != 0) & (10 / x > 0);
        println(ok);
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.lang.ArithmeticException: / by zero
```

`&` evaluated `10 / x` even though `x != 0` was already `false`, and dividing by zero threw an `ArithmeticException`. The logic is the same, but with one character missing you get a crash instead of a clean `false`.

When Java skips the right side, it skips *everything* in it, including any updates. Here, `++n` sits on the right of each operator:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int n = 0;
        boolean a = (n > 5) && (++n > 0);
        println(a + " " + n);
        boolean b = (n > 5) & (++n > 0);
        println(b + " " + n);
    }
}
```

**Output:**
```
false 0
false 1
```

With `&&`, `n > 5` was `false`, so `++n` never ran and `n` stayed `0`. With `&`, both sides ran, and `n` became `1`. Both conditions gave the same result, but they left `n` with different values.

The third operator that doesn't short-circuit is `^`, "exclusive or". It's `true` when the two sides differ <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.22.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.22.2">[8]</abbr></a>. On booleans, it gives the same answer as `!=`:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println(true ^ false);
        println(true ^ true);
        println(true != false);
    }
}
```

**Output:**
```
true
false
true
```

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** For conditions, use `&&` and `||`, not `&` and `|`. Put the cheap, protective test first: `x != 0 && 10 / x > 0`. Keep updates such as `++n` out of conditions. Then whether they run never depends on the left side.

The cost is that order now matters. Short-circuiting protects the right side only when the guard is on the left. If you get the order wrong, the condition loses its protection and can still crash.

(The same guard protects text: `s != null && s.length() > 0`. [References, Equality & the Object Model](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model) introduces `null` properly.)

</div>

---

## 5. Precedence and a floating-point caveat

When you mix `&&` and `||`, `&&` binds tighter, so `a || b && c` means `a || (b && c)`. One comparison also needs an early warning. Java stores decimals only approximately, so `==` on floating-point numbers can give you the wrong answer.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println(true || false && false);
        println((true || false) && false);
    }
}
```

**Output:**
```
true
false
```

**Analysis.** `&&` binds tighter than `||`, so the two lines group differently:

- `true || false && false` groups as `true || (false && false)`. That's `true || false`, which is `true`.
- `(true || false) && false` uses parentheses to force the other grouping. That's `true && false`, which is `false`.

The parentheses changed the answer.

Here's the full order for the operators you know so far, tightest first <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Chapter 15">[9]</abbr></a>:

| Level | Operators |
|---|---|
| 1 (tightest) | `!`, unary `-`, `++`, `--` |
| 2 | `*`, `/`, `%` |
| 3 | `+`, `-` (and `+` joining text) |
| 4 | `<`, `>`, `<=`, `>=` |
| 5 | `==`, `!=` |
| 6 | `&`, then `^`, then `\|` |
| 7 | `&&` |
| 8 | `\|\|` |
| 9 (loosest) | `=`, `+=`, and the other assignments |

Precedence is fixed by Java's grammar. Three facts from the table matter most:

- The comparisons bind tighter than `&&` and `||`, so `a < b && c < d` already means `(a < b) && (c < d)`.
- `!` is on the top level.
- `+` binds tighter than any comparison.

**See it in action.** Two everyday lines run into those last two facts. Both look fine, and neither compiles:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int age = 20;
        println(!age >= 18);
    }
}
```

**Compiler error:**
```
Main.java:6: error: bad operand type int for unary operator '!'
        println(!age >= 18);
                ^
1 error
```

`!` applied to `age` before `>=` ran, and `!` works only on a `boolean` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.15.6" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.15.6">[10]</abbr></a>. Write `!(age >= 18)`, or better, `age < 18`. Here's the second line:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int age = 20;
        println("adult: " + (age >= 18));
        println("adult: " + age >= 18);
    }
}
```

**Compiler error:**
```
Main.java:7: error: bad operand types for binary operator '>='
        println("adult: " + age >= 18);
                                ^
  first type:  String
  second type: int
1 error
```

`+` ran first and built the text `"adult: 20"`. Then `>=` tried to compare that `String` with `18`. Line 6 shows the fix. With its parentheses, it would print `adult: true`.

**A floating-point caveat.** [Numbers & Arithmetic](/synapse/programming-languages/java/first-steps/numbers-and-arithmetic) showed that `0.1 + 0.2` isn't exactly `0.3`. If you test with `==`, that tiny error becomes a wrong answer:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println(0.1 + 0.2 == 0.3);
        println(0.1 + 0.2);
    }
}
```

**Output:**
```
false
0.30000000000000004
```

`0.1 + 0.2` is `0.30000000000000004`, not `0.3`, so `== 0.3` is `false`. Nothing is broken. `double` stores approximations, and `==` compares them exactly. To fix it, ask "are these *close*?" instead:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        double sum = 0.1 + 0.2;
        println(sum == 0.3);
        println(Math.abs(sum - 0.3) < 1e-9);
    }
}
```

**Output:**
```
false
true
```

`Math.abs(sum - 0.3)` is the size of the difference. It's far below `1e-9` (0.000000001), so we count the two as equal.

Pick a tolerance (the largest difference you'll accept) that suits the size of your values. Near `1e9`, neighbouring `double`s are about `1.2e-7` apart, so `1e-9` would be too strict there <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html#ulp(double)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.Math.ulp">[13]</abbr></a>.

One `double` isn't even equal to itself: **NaN**, the "not a number" that `0.0 / 0` produces. The rule is fixed: `==` with NaN is always `false` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.21.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.21.1">[11]</abbr></a>.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        double bad = 0.0 / 0;
        println(bad == bad);
        println(Double.isNaN(bad));
    }
}
```

**Output:**
```
false
true
```

To test for NaN, call `Double.isNaN` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Double.html#isNaN(double)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.Double.isNaN">[12]</abbr></a>.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Add parentheses in three places:

- whenever you mix `&&` and `||`
- whenever `!` negates a comparison
- whenever a comparison sits inside a `+` chain

Never compare `double`s with `==`. Instead, test that the difference is within a small tolerance: `Math.abs(a - b) < 1e-9`.

If you trust `==` on floating-point numbers, the cost is a comparison that's *false* for values you consider equal, with no error to warn you. It's a silent wrong answer, like [integer overflow](/synapse/programming-languages/java/first-steps/numbers-and-arithmetic).

</div>

---

## 6. Mental-model summary

| Principle | Consequence |
|---|---|
| `boolean` is its own type; there is no truthiness | `boolean b = 1` and `done == 1` won't compile; conditions must be real booleans |
| Comparisons produce a `boolean`; `==` asks, `=` assigns | `boolean ok = (x = 5)` is a compile error, but `(done = true)` on a `boolean` compiles, so use `done` itself |
| Comparisons do not chain | `1 < x < 10` won't compile; write `1 < x && x < 10` |
| `&&`/`\|\|`/`!` combine booleans; `!` binds tightest | `!(a && b)` equals `!a \|\| !b` (De Morgan), not `!a && !b` |
| `&&`/`\|\|` short-circuit; `&`/`\|`/`^` do not | A left-hand guard (`x != 0 && 10/x > 0`) protects the right side; a skipped side skips its updates |
| `!` and `+` bind tighter than comparisons; `&&` tighter than `\|\|` | `!age >= 18` and `"adult: " + age >= 18` won't compile; parenthesise |
| Floats are approximate, and NaN equals nothing | Compare `double`s with a tolerance; test NaN with `Double.isNaN` |

## 7. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `incompatible types: int cannot be converted to boolean` | a number where a condition belongs (`boolean b = 1`), or `=` written for `==` | write a comparison: `count != 0`, `x == 5` |
| `incomparable types: boolean and int` | a `boolean` compared with a number (`done == 1`) | use the `boolean` itself: `done` |
| A `boolean` variable changed when you only meant to test it | `done = true` where you meant `done == true`; it compiles | test `done` or `!done`, never `== true` |
| `bad operand types for binary operator '<'`, with `first type: boolean` | a chained comparison, `1 < x < 10` | `1 < x && x < 10` |
| `bad operand type int for unary operator '!'` | `!age >= 18`: `!` reached the number first | `!(age >= 18)`, or `age < 18` |
| `bad operand types for binary operator '>='`, with `first type: String` | `"adult: " + age >= 18`: `+` joined the text first | `"adult: " + (age >= 18)` |
| A negated compound condition tests the wrong thing | the `!` was distributed without flipping `&&` and `\|\|` | De Morgan: `!(a && b)` is `!a \|\| !b`; or keep the whole `!( … )` |
| `ArithmeticException: / by zero` despite a guard | `&`/`\|` in place of `&&`/`\|\|`, or the guard on the right | use `&&`/`\|\|` with the guard first |
| A counter in a condition did not change | its `++` sat on a right side that short-circuiting skipped | update the variable on its own line |
| A mixed `&&`/`\|\|` condition groups unexpectedly | `&&` binds tighter than `\|\|` | add parentheses |
| Two equal-looking decimals compare as unequal | floating-point approximation | `Math.abs(a - b) < 1e-9` |
| `x == x` is `false` | `x` is NaN | `Double.isNaN(x)` |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "What does it print?", "input": "int x = 5;\nSystem.out.println(!(x > 3 && x < 4));", "lang": "java", "options": ["false", "true", "It does not compile"], "answer": "true"}
```

```quiz
{"prompt": "Which of these lines compiles?", "options": ["boolean b = 1;", "boolean b = 1 < 2 < 3;", "boolean b = 1 < 2 && 2 < 3;"], "answer": "boolean b = 1 < 2 && 2 < 3;"}
```

```quiz
{"prompt": "What does it print?", "input": "int n = 0;\nboolean a = (n > 5) && (++n > 0);\nSystem.out.println(a + \" \" + n);", "lang": "java", "options": ["false 1", "false 0", "true 1"], "answer": "false 0"}
```

```quiz
{"prompt": "What happens?", "input": "int age = 20;\nSystem.out.println(\"adult: \" + age >= 18);", "lang": "java", "options": ["It prints adult: true", "It prints adult: 20", "It does not compile: + joins the text first, then >= compares a String with an int"], "answer": "It does not compile: + joins the text first, then >= compares a String with an int"}
```

Two questions this time:

1. Why is `0.1 + 0.2 == 0.3` false?
2. What test answers true for those two values?

<details>
<summary>Show the answer</summary>

1. A `double` stores the nearest binary fraction, not the exact decimal. `0.1 + 0.2` gives `0.30000000000000004`, and `==` compares exactly.
2. Ask whether the difference is tiny instead: `Math.abs((0.1 + 0.2) - 0.3) < 1e-9` is `true`.

</details>

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 4.2.5 "The `boolean` Type and `boolean` Values" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.2.5" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.2.5</a>
2. *The Java Language Specification, Java SE 25*, Section 3.9 "Keywords" ("`true` and `false` are not keywords"; they are boolean literals) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.9" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.9</a>
3. *The Java Language Specification, Java SE 25*, Section 15.20.1 "Numerical Comparison Operators" and Section 15.21.1 "Numerical Equality Operators" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.20.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.20.1</a>
4. *The Java Language Specification, Java SE 25*, Section 15.26 "Assignment Operators" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.26" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.26</a>
5. *The Java Language Specification, Java SE 25*, Section 15.20 "Relational Operators" (`a<b<c` "is always a compile-time error") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.20" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.20</a>
6. *The Java Language Specification, Java SE 25*, Section 15.23 "Conditional-And Operator `&&`" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.23" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.23</a>
7. *The Java Language Specification, Java SE 25*, Section 15.24 "Conditional-Or Operator `||`" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.24" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.24</a>
8. *The Java Language Specification, Java SE 25*, Section 15.22.2 "Boolean Logical Operators `&`, `^`, and `|`" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.22.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.22.2</a>
9. *The Java Language Specification, Java SE 25*, Chapter 15 "Expressions" ("Precedence among operators is managed by a hierarchy of grammar productions") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html</a>
10. *The Java Language Specification, Java SE 25*, Section 15.15.6 "Logical Complement Operator `!`" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.15.6" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.15.6</a>
11. *The Java Language Specification, Java SE 25*, Section 15.21.1 "Numerical Equality Operators `==` and `!=`" ("If either operand is NaN, then the result of `==` is false") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.21.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.21.1</a>
12. Java SE 25 API, `java.lang.Double.isNaN` — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Double.html#isNaN(double)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Double.html#isNaN(double)</a>
13. Java SE 25 API, `java.lang.Math.ulp` (the distance to the next `double`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html#ulp(double)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html#ulp(double)</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.** Predict each line's output before you run it:

- `System.out.println(5 > 3);`
- `System.out.println(5 > 3 && 2 > 4);`
- `System.out.println(5 > 3 || 2 > 4);`
- `System.out.println(!(5 > 3));`

Then try a harder one. With `int n = 0;`, what does `System.out.println(n != 0 && 100 / n > 0);` print? What would change if you wrote `&` instead of `&&`? Before you run that second version, explain your answer in terms of short-circuiting.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. The four warm-up lines**

| Expression | Prints | Why |
|---|---|---|
| `5 > 3` | `true` | A comparison yields a `boolean`. |
| `5 > 3 && 2 > 4` | `false` | `&&` needs both sides `true`, and `2 > 4` is `false`. |
| `5 > 3 \|\| 2 > 4` | `true` | `\|\|` needs only one side `true`. |
| `!(5 > 3)` | `false` | `!` flips `true` to `false`. |

**2. `n != 0 && 100 / n > 0` with `n = 0`**

It prints `false`, and nothing crashes. The left side, `n != 0`, is `false`, so `&&` already knows the answer and **short-circuits**. It never evaluates `100 / n`.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println(5 > 3);
        println(5 > 3 && 2 > 4);
        println(5 > 3 || 2 > 4);
        println(!(5 > 3));

        int n = 0;
        println(n != 0 && 100 / n > 0);
    }
}
```

**Output:**
```
true
false
true
false
false
```

**3. The same line with `&`**

`&` never short-circuits. It evaluates both sides, whatever the left one gave, so `100 / 0` runs and throws:

```java run
// expects-exception: & evaluates both sides, so 100 / 0 runs
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int n = 0;
        println(n != 0 & 100 / n > 0);
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.lang.ArithmeticException: / by zero
```

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
