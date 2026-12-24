---
title: Strings in Depth
summary: A String is immutable, so every "change" allocates a new object. That makes building a string with + in a loop quadratic, and StringBuilder is the O(n) fix. Also covers intern(), why StringBuilder doesn't override equals, splitting on a regex and joining, formatted(), and multi-line text blocks (JDK 15). Every behavior is shown with verified output.
prereqs: []
---

# Strings in Depth — Immutability and Its Cost

In [Strings, the Basics](/synapse/programming-languages/java/first-steps/strings-the-basics) you learned that a `String` is immutable: every method that seems to edit it returns a *new* object. That was a fact about correctness. Here, it becomes a fact about *performance*:

- Each concatenation (joining with `+`) that runs builds a brand-new String. So if you concatenate in a loop, the work grows as O(N²).
- `StringBuilder`, a mutable (changeable) buffer of characters, is the O(N) fix.

This lesson also adds `intern()` to what you know about the [String pool](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model), shows why `StringBuilder` doesn't compare by contents, and covers splitting and joining. It ends with the modern tools for building text: `formatted()` and multi-line **text blocks**.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- A `String` is **immutable**, so every "edit" creates a new object.
- That makes `+=` in a loop quietly **O(N²)**. `StringBuilder` is the O(N) fix.
- You'll also meet `intern()`, `split` and `join`, and text blocks, and see why `StringBuilder` doesn't compare by contents.

</div>

This lesson takes a deeper look at [Strings, the Basics](/synapse/programming-languages/java/first-steps/strings-the-basics). Every output below came from compiling and running the code on Java 25.

**You'll be able to:** explain why `+=` in a loop is O(N²), and rewrite it with a `StringBuilder`; predict `equals` for two builders with the same text, and compare their contents correctly; predict `==` before and after `intern()`; predict what `split` returns for a `.` separator, and fix it; place a text block's closing `"""` to get the indentation and final newline you want.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [Immutability and the cost of `+`](#1-immutability-and-the-cost-of-)
2. [`StringBuilder`: the O(n) fix](#2-stringbuilder-the-on-fix)
3. [The pool and `intern()`](#3-the-pool-and-intern)
4. [Splitting and joining](#4-splitting-and-joining)
5. [Formatting and text blocks](#5-formatting-and-text-blocks)
6. [Mental-model summary](#6-mental-model-summary)
7. [Gotcha checklist](#7-gotcha-checklist)
8. [Check yourself](#-check-yourself)
9. [Sources](#-sources)

---

## 1. Immutability and the cost of `+`

A `String` never changes, so `s = s + "b"` does **not** extend `s`. It builds a new String, and points `s` at it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.18.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.18.1">[1]</abbr></a>.

You can detect the new object with `System.identityHashCode`. It returns a number for an object, and the same object always gives the same number <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/System.html#identityHashCode(java.lang.Object)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, Object.hashCode and System.identityHashCode">[2]</abbr></a>. So two different numbers mean two different objects:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String s = "a";
        int h1 = System.identityHashCode(s);
        s = s + "b";
        int h2 = System.identityHashCode(s);
        println(s);
        println(h1 == h2);
    }
}
```

**Output:**
```
ab
false
```

**Analysis.** After `s = s + "b"`, `s` reads `"ab"`. But `h1 == h2` is `false`, because `s` now refers to a *different* object. The `+` didn't modify the original `"a"`. It created a new `"ab"`.

The numbers themselves vary from run to run, which is why we compare them instead of printing them. (It doesn't work the other way around. Java promises different numbers for different objects only "as far as is reasonably practical" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/System.html#identityHashCode(java.lang.Object)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, Object.hashCode and System.identityHashCode">[2]</abbr></a>, so equal numbers prove nothing.)

The Java Language Specification (JLS) says that the result of `+` on strings is a **newly created** String, unless the whole expression is a constant <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.18.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.18.1">[1]</abbr></a>.

- Inside one expression such as `a + b + c`, Java may skip the Strings in between and build the result in one step. Since JDK 9, javac hands that step to a library method that Java chooses at run time <a href="https://openjdk.org/jeps/280" target="_blank" rel="noopener noreferrer"><abbr title="JEP 280: Indify String Concatenation">[3]</abbr></a>.
- A *loop* is different. Each pass runs the expression again, and each new String copies every character built so far.

**See it in action.** Suppose you append one character `N` times with `out += "x"`. Pass `k` copies `k` characters, so the total is `1 + 2 + … + N`, which is about N²/2 copies. That's **quadratic**: the work grows with the square of `N`.

The result is correct, so nothing warns you. Only the time grows. If you double `N`, the `+=` time should become roughly four times as long. Your times will differ from these:

```java run
import static java.lang.IO.println;

public class Main {
    static long plusEquals(int n) {
        long t0 = System.nanoTime();
        String out = "";
        for (int i = 0; i < n; i++) {
            out += "x";
        }
        return (System.nanoTime() - t0) / 1_000_000;
    }

    static long builder(int n) {
        long t0 = System.nanoTime();
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < n; i++) {
            sb.append("x");
        }
        String out = sb.toString();
        return (System.nanoTime() - t0) / 1_000_000;
    }

    public static void main(String[] args) {
        for (int n = 50_000; n <= 200_000; n *= 2) {
            println(n + " pieces: += " + plusEquals(n) + " ms, StringBuilder " + builder(n) + " ms");
        }
    }
}
```

**Output** *(illustrative — the times vary by machine and by run):*
```
50000 pieces: += 87 ms, StringBuilder 2 ms
100000 pieces: += 279 ms, StringBuilder 1 ms
200000 pieces: += 943 ms, StringBuilder 0 ms
```

Each time `N` doubled, `+=` took more than three times as long, getting closer to the four times that N² predicts. `StringBuilder` stayed near zero. Small sizes give noisy times while the JVM warms up, so look at the trend.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** `+` is fine for a *fixed, small* number of pieces in one expression. It's readable, and Java may build the result in one step. Never build a string with `+=` inside a loop.

If you ignore this rule, the cost is a program that works in tests and crawls on large input. It's a performance bug with no error message. The next section fixes it.

</div>

---

## 2. `StringBuilder`: the O(n) fix

`StringBuilder` is a *mutable* sequence of characters <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.StringBuilder">[4]</abbr></a>. `append` adds to it **in place**, without a new object for each step. `toString()` produces the final `String` once, at the end. So the total work is linear: it grows in step with the number of characters.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 5; i++) {
            sb.append(i);
        }
        String result = sb.toString();
        println(result);
        println(result.length());
    }
}
```

**Output:**
```
01234
5
```

**Analysis.** The loop appended `0` to `4` to one growing buffer, and `toString()` produced `"01234"` at the end. That creates one String, instead of one for every step.

A builder can do more than append. It's mutable, so its methods change it in place. Most of them return the same builder, so you can chain calls:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder("stressed");
        sb.reverse();
        println(sb);
        sb.insert(0, "[").append("]");
        println(sb);
        sb.deleteCharAt(0).setLength(sb.length() - 1);
        println(sb);
        sb.setCharAt(0, 'D');
        println(sb);
        StringBuilder same = sb.append("!");
        println(same == sb);
        println(new StringBuilder().capacity());
    }
}
```

**Output:**
```
desserts
[desserts]
desserts
Desserts
true
16
```

**Analysis.**

- `reverse`, `insert`, `deleteCharAt`, `setLength` and `setCharAt` all edited the one object `sb`.
- `same == sb` is `true`, because `append` returned the builder that you called it on. That's why `sb.append(x).append(y)` works.
- `println(sb)` printed the text. `println` turns any object into text with `String.valueOf`, which calls the object's `toString()` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/PrintStream.html#println(java.lang.Object)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, PrintStream.println(Object)">[17]</abbr></a>.
- A new, empty builder has room for 16 characters before it must grow <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.StringBuilder">[4]</abbr></a>.

A `StringBuilder` keeps its characters in an internal array that has spare room. The size of that array is its **capacity**. `append` writes into the spare room.

When the room runs out, the builder "is automatically made larger" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.StringBuilder">[4]</abbr></a>. OpenJDK grows it to twice its size plus 2 (16, 34, 70, 142 in a run). So it rarely has to copy, and N appends cost O(N) in total.

(Since JDK 9, that array holds bytes, not `char`s, to save memory on Latin-1 text, such as English <a href="https://openjdk.org/jeps/254" target="_blank" rel="noopener noreferrer"><abbr title="JEP 254: Compact Strings">[5]</abbr></a>. The API is the same.)

**See it in action.** `StringBuilder` does **not** override `equals` (it doesn't supply its own version) <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html#compareTo(java.lang.StringBuilder)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, StringBuilder.compareTo, API Note">[6]</abbr></a>. It uses the `equals` it gets from `Object`, which checks identity. You saw arrays do the same in [References, Equality & the Object Model](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model):

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        StringBuilder a = new StringBuilder("hi");
        StringBuilder b = new StringBuilder("hi");
        println(a.equals(b));
        println(a.toString().equals(b.toString()));
    }
}
```

**Output:**
```
false
true
```

`a.equals(b)` is `false`, because two builders are never "equal" unless they're the same object. To compare *contents*, convert both to `String` first. There are also two shortcuts that skip the conversion:

- `"hi".contentEquals(a)` compares a String with any sequence of characters <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#contentEquals(java.lang.CharSequence)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, String.contentEquals(CharSequence)">[7]</abbr></a>.
- `a.compareTo(b) == 0` compares two builders by their characters (since Java 11) <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html#compareTo(java.lang.StringBuilder)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, StringBuilder.compareTo, API Note">[6]</abbr></a>.

Why does a class compare by identity unless it overrides `equals`? [equals & hashCode](/synapse/programming-languages/java/core-libraries/equals-and-hashcode) explains that.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `StringBuilder` to assemble a string across many steps, and call `toString()` once to finish. Compare its contents through a `String`, never with `StringBuilder.equals`.

The cost is a little extra code, and a mutable object to manage. The payoff is that the time grows only in step with the length. There's also a clear dividing line: the builder is "in progress", and the `String` you hand out is finished and immutable.

</div>

You may run into `StringBuffer` in older code. It has the same methods, but they're synchronized (only one thread at a time can run them), so several threads can share one buffer safely <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuffer.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.StringBuffer">[16]</abbr></a>. The API recommends `StringBuilder` when only one thread uses it, because "it will be faster under most implementations" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.StringBuilder">[4]</abbr></a>.

---

## 3. The pool and `intern()`

In [References, Equality & the Object Model](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model), you saw that Java **interns** string literals and constant expressions, so equal ones are the same object <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.10.5">[8]</abbr></a>. A string computed at run time is a fresh object. `intern()` takes a string like that and hands back the shared one from the pool.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String a = "he";
        String b = a + "llo";   // built at run time from a variable — not pooled
        String c = "hello";
        println(b == c);
        println(b.intern() == c);
        println(b.equals(c));
    }
}
```

**Output:**
```
false
true
true
```

**Analysis.**

- `b` is built from the *variable* `a`, so it's a new object. That's why `b == c` is `false`, though both read `"hello"`.
- `b.intern()` returns the pooled `"hello"`. The literal `c` points at the same object, so `b.intern() == c` is `true`.
- `b.equals(c)` compares characters, so it's `true` either way.

If you write it as two literals, `"he" + "llo"` is a constant expression, so Java pools it. The variable `a` is what makes `b` a run-time string.

The class `String` keeps a private pool, "initially empty" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#intern()" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, String.intern()">[9]</abbr></a>. When you call `intern()`, it looks for an equal string there.

If it finds one, it returns that one. Otherwise, it adds this string and returns it. Java interns literals "as if by execution of the method `String.intern`" <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.10.5">[8]</abbr></a>.

**See it in action.** `b == c` is `false`, which is the identity trap again. Only pooled strings share identity, and a string built from a variable isn't pooled. `intern()` *can* make `==` work. But if you need it to compare strings, that's a sign that you should use `.equals`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Compare string contents with `.equals`. Use `intern()` only as a deliberate way to save memory, when you have many equal run-time strings and want to keep only one of them.

Never use `intern()` to make `==` "work". The cost is a pool lookup on every call. The payoff, in the rare case where it fits, is one shared object instead of thousands of duplicates.

</div>

---

## 4. Splitting and joining

Two methods take you from one string to many, and back:

- `split(regex)` cuts a string into an array at each separator <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#split(java.lang.String)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, String.split(String)">[10]</abbr></a>.
- `String.join(separator, parts…)` puts pieces together, with the separator between them <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#join(java.lang.CharSequence,java.lang.CharSequence...)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, String.join and String.repeat">[11]</abbr></a>.

```java run
import java.util.Arrays;
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String csv = "red,green,blue";
        String[] parts = csv.split(",");
        println(parts.length);
        println(Arrays.toString(parts));
        println(String.join(" | ", parts));
        println(String.join("-", List.of("2026", "09", "28")));
        println("ab".repeat(3));
    }
}
```

**Output:**
```
3
[red, green, blue]
red | green | blue
2026-09-28
ababab
```

**Analysis.** `split(",")` produced three parts, and `Arrays.toString` printed the array. (A plain `println` of an array prints only its type and hash.) `String.join` accepts an array or a `List`. `repeat(3)` (Java 11) joins three copies <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#join(java.lang.CharSequence,java.lang.CharSequence...)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, String.join and String.repeat">[11]</abbr></a>.

The argument to `split` isn't plain text. It's a **regular expression** (regex), a small pattern language in which some characters have special meanings <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/regex/Pattern.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.regex.Pattern">[18]</abbr></a>. Letters and `,` match themselves. But `.` means "any character", and `|` means "or".

**See it in action.** If you split a version number on `.`, every character counts as a separator:

```java run
import java.util.Arrays;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String version = "21.0.4";
        println(version.split(".").length);
        println(Arrays.toString(version.split("\\.")));
        println(Arrays.toString("a,b,,".split(",")));
        println(Arrays.toString("a,b,,".split(",", -1)));
    }
}
```

**Output:**
```
0
[21, 0, 4]
[a, b]
[a, b, , ]
```

**Analysis.**

- `split(".")` matched *every* character, so every part was empty. `split` drops trailing empty strings <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#split(java.lang.String)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, String.split(String)">[10]</abbr></a>, so the result has length `0`.
- `"\\."` is the fix. The regex `\.` means "a literal dot", and in a Java string you write the backslash as `\\`.
- `"a,b,,"` split on `,` lost its two empty fields at the end. To keep them, pass a negative limit: `split(",", -1)`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Treat the argument to `split` as a regex. Escape `. | * + ? ( ) [ ] { } ^ $ \` with `\\`, and pass `-1` as the limit when empty fields count.

The cost is one more rule to remember. The payoff is that one call can split on patterns, such as `" +"` for "one or more spaces".

</div>

---

## 5. Formatting and text blocks

Two modern tools make it easier to build readable text:

- `formatted(...)` (Java 15) does the same job as [`String.format`](/synapse/programming-languages/java/first-steps/input-and-output), with the same `%s` and `%d` placeholders <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#formatted(java.lang.Object...)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, String.formatted(Object...)">[12]</abbr></a>. The difference is that you call it on the string itself.
- A **text block** (`"""…"""`, Java 15) is a string literal that spans several lines. It keeps the line breaks, and strips the indentation that the lines have in common <a href="https://openjdk.org/jeps/378" target="_blank" rel="noopener noreferrer"><abbr title="JEP 378: Text Blocks">[13]</abbr></a>.

```java run
import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String name = "Ada";
        int score = 95;
        String report = """
            Name:  %s
            Score: %d
            """.formatted(name, score);
        print(report);
        println("[end]");
    }
}
```

**Output:**
```
Name:  Ada
Score: 95
[end]
```

**Analysis.**

- The text block covers the lines between the two `"""` delimiters.
- Java stripped the 12 spaces of indentation that the content lines and the closing `"""` have in common.
- The block ended with a newline, because the closing `"""` sits on its own line. So `[end]` printed on a line of its own.
- `.formatted(name, score)` then filled in the placeholders.

With text blocks, you no longer have to write `"line1\n" + "line2\n"` for multi-line text such as SQL, JSON and HTML.

A text block is an ordinary `String`, written in a friendlier way <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.6" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.10.6">[14]</abbr></a>. The compiler processes its content in three steps:

1. It turns every line ending into `\n`.
2. It removes **incidental white space**: the indentation that all lines have in common, and the trailing spaces on every line.
3. It interprets escape sequences such as `\n` and `\t`.

Nothing can follow the opening `"""` on its line <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.6" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.10.6">[14]</abbr></a>. So a text block on one line doesn't compile:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String s = """hello""";
        println(s);
    }
}
```

**Compiler error:**
```
Main.java:5: error: illegal text block open delimiter sequence, missing line terminator
        String s = """hello""";
                      ^
```

**See it in action.** The compiler strips the *smallest* indentation that all the lines share. The closing `"""` counts too, when it sits on its own line. If you move it to the far left, the compiler strips nothing:

```java run
import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String json = """
            {
              "key": 1
            }
""";
        print(json);
        println("[end]");
    }
}
```

**Output:**
```
            {
              "key": 1
            }
[end]
```

The closing `"""` sat at column 0, so the shared indentation was zero, and every line kept its 12 leading spaces. Two escape sequences give you finer control <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.10.7">[15]</abbr></a>:

```java run
import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String noNewline = """
            one
            two""";
        println("[" + noNewline + "]");
        String joined = """
            one \
            two
            """;
        print("[" + joined);
        String kept = """
            tab\s
            """;
        println(kept.length());
    }
}
```

**Output:**
```
[one
two]
[one two
5
```

**Analysis.**

- `two"""` put the closing delimiter on the last content line, so the block has no final newline.
- A `\` at the end of a line joins it to the next one, so `one two` is one line.
- `\s` is a space that the compiler never strips. `"tab\s"` plus its newline is 5 characters. Without the `\s`, the compiler would strip a space at the end of the line.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use text blocks for any multi-line literal, and `formatted()` to fill them in. Put the closing `"""` on its own line, aligned with the content. That strips the indentation and ends the text with a newline.

The cost is that you have to remember what the position of the closing delimiter does. The payoff is multi-line strings that look like the text they represent, without escape clutter.

</div>

---

## 6. Mental-model summary

| Principle | Consequence |
|---|---|
| Every concatenation that runs creates a new String | `+=` in a loop is O(N²); `+` in one expression is fine |
| `StringBuilder` mutates one buffer; `toString()` finishes | Building piece by piece is O(N); the right tool for loops |
| `StringBuilder` doesn't override `equals` | Two builders compare by identity; compare contents through `String`, `contentEquals` or `compareTo` |
| Literals and constant expressions are pooled; runtime strings are not | `b == "hello"` is false for a variable-built `b`; `intern()` returns the pooled one |
| `split` takes a regex and drops trailing empty strings | Escape a `.` separator as `"\\."`; pass `-1` to keep empty fields |
| A text block strips the common indentation and trailing spaces | The closing `"""` sets the indentation and the final newline |

## 7. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| Building a string is slow on large input, with no error | `+=` in a loop copies everything built so far, every pass | append to one `StringBuilder`, then call `toString()` once |
| Two `StringBuilder`s with the same text are not `equals` | `StringBuilder` does not override `equals` | `a.toString().equals(b.toString())`, `"…".contentEquals(a)` or `a.compareTo(b) == 0` |
| A method that needs a `String` rejects a builder | a `StringBuilder` is not a `String` | call `toString()` |
| A runtime-built string `== "literal"` is `false` | only literals and constant expressions are pooled | use `.equals`; keep `intern()` for memory savings |
| `split(".")` returns an empty array | `.` is the regex for "any character" | `split("\\.")` |
| Trailing empty fields vanish from `split` | `split` drops trailing empty strings | `split(",", -1)` |
| `illegal text block open delimiter sequence, missing line terminator` | text after the opening `"""` on the same line | start the content on the next line |
| A text block keeps unwanted leading spaces | the closing `"""` is left of the content | align the closing `"""` with the content |
| A text block has no final newline | the closing `"""` is on the last content line | move it to a line of its own |
| Trailing spaces in a text block disappear | incidental white space includes trailing spaces | end the line with `\s` |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "About how many characters are copied in total?", "input": "String out = \"\";\nfor (int i = 0; i < N; i++) {\n    out += \"x\";\n}", "lang": "java", "options": ["About N", "About N²/2", "About N log N"], "answer": "About N²/2"}
```

```quiz
{"prompt": "What does it print?", "input": "StringBuilder a = new StringBuilder(\"x\");\nStringBuilder b = new StringBuilder(\"x\");\nSystem.out.println(a.equals(b));", "lang": "java", "options": ["true", "It does not compile", "false"], "answer": "false"}
```

```quiz
{"prompt": "What do the two lines print, in order?", "input": "String a = \"he\";\nString b = a + \"llo\";\nSystem.out.println(b == \"hello\");\nSystem.out.println(b.intern() == \"hello\");", "lang": "java", "options": ["false true", "true true", "false false"], "answer": "false true"}
```

```quiz
{"prompt": "What does \"1.2.3\".split(\".\").length return?", "options": ["3", "0", "5"], "answer": "0"}
```

```quiz
{"prompt": "A text block's closing \"\"\" sits on its own line, 4 columns left of the content lines. What happens to the content's indentation?", "options": ["All of it is stripped", "It keeps 4 leading spaces per line", "It does not compile"], "answer": "It keeps 4 leading spaces per line"}
```

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 15.18.1 "String Concatenation Operator `+`" ("The String object is newly created … unless the expression is a constant expression") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.18.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.18.1</a>
2. `java.lang.System.identityHashCode(Object)` and `java.lang.Object.hashCode()`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/System.html#identityHashCode(java.lang.Object)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/System.html#identityHashCode(java.lang.Object)</a>
3. JEP 280: Indify String Concatenation (JDK 9) — <a href="https://openjdk.org/jeps/280" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/280</a>
4. `java.lang.StringBuilder`, Java SE 25 API (capacity 16; "automatically made larger"; "no guarantee of synchronization") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html</a>
5. JEP 254: Compact Strings (JDK 9) — <a href="https://openjdk.org/jeps/254" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/254</a>
6. `java.lang.StringBuilder.compareTo(StringBuilder)`, Java SE 25 API (since 11; "does not override equals") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html#compareTo(java.lang.StringBuilder)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html#compareTo(java.lang.StringBuilder)</a>
7. `java.lang.String.contentEquals(CharSequence)`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#contentEquals(java.lang.CharSequence)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#contentEquals(java.lang.CharSequence)</a>
8. *The Java Language Specification, Java SE 25*, Section 3.10.5 "String Literals" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.5" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.5</a>
9. `java.lang.String.intern()`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#intern()" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#intern()</a>
10. `java.lang.String.split(String)`, Java SE 25 API ("Trailing empty strings are therefore not included") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#split(java.lang.String)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#split(java.lang.String)</a>
11. `java.lang.String.join` (since 1.8) and `String.repeat` (since 11), Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#join(java.lang.CharSequence,java.lang.CharSequence...)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#join(java.lang.CharSequence,java.lang.CharSequence...)</a>
12. `java.lang.String.formatted(Object...)`, Java SE 25 API (since 15) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#formatted(java.lang.Object...)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#formatted(java.lang.Object...)</a>
13. JEP 378: Text Blocks (JDK 15) — <a href="https://openjdk.org/jeps/378" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/378</a>
14. *The Java Language Specification, Java SE 25*, Section 3.10.6 "Text Blocks" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.6" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.6</a>
15. *The Java Language Specification, Java SE 25*, Section 3.10.7 "Escape Sequences" (`\s`; line continuation) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.7" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.7</a>
16. `java.lang.StringBuffer`, Java SE 25 API ("The methods are synchronized where necessary") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuffer.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuffer.html</a>
17. `java.io.PrintStream.println(Object)`, Java SE 25 API ("calls at first String.valueOf(x)") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/PrintStream.html#println(java.lang.Object)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/PrintStream.html#println(java.lang.Object)</a>
18. `java.util.regex.Pattern`, Java SE 25 API (`.` is "Any character"; `X|Y` is "Either X or Y") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/regex/Pattern.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/regex/Pattern.html</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Build `"0123456789"` two ways, and print the length of each. First, start from `String out = "";` and run `out += i;` for `i` from 0 to 9. Then build the same text with a `StringBuilder`.
2. Predict `new StringBuilder("x").equals(new StringBuilder("x"))`.
3. Write a text block that holds three lines of JSON: `{` on its own line, a `"key": 1` line, and `}` on its own line. Predict where the closing `"""` must go so that `{` and `}` sit at the left margin.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. Building `"0123456789"` two ways**

Both ways build the same string, so both lengths are `10`. They differ in cost, not in result. Each `+=` copies the whole string into a new one, while the `StringBuilder` appends to one growing buffer.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String out = "";
        for (int i = 0; i < 10; i++) out += i;

        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 10; i++) sb.append(i);

        println(out + " length " + out.length());
        println(sb + " length " + sb.length());
    }
}
```

**Output:**
```
0123456789 length 10
0123456789 length 10
```

**2. Two builders and `equals`**

It's `false`. `StringBuilder` doesn't override `equals`, so it keeps the identity check from `Object`, and these are two separate objects. To compare contents, compare `sb1.toString()` with `sb2.toString()`.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        StringBuilder a = new StringBuilder("x");
        StringBuilder b = new StringBuilder("x");
        println(a.equals(b));
        println(a.toString().equals(b.toString()));
    }
}
```

**Output:**
```
false
true
```

**3. Where the closing `"""` goes**

Put the closing `"""` on its own line, in the same column as `{` and `}`.

The compiler strips the indentation that all lines share, and the closing `"""` line counts too. Here, that shared indentation is the indentation of `{`. So `{` and `}` print at the left margin, and `"key"` keeps its 2 extra spaces.

```java run
import static java.lang.IO.print;

public class Main {
    public static void main(String[] args) {
        String json = """
            {
              "key": 1
            }
            """;
        print(json);
    }
}
```

**Output:**
```
{
  "key": 1
}
```

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
