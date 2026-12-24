---
title: Variables & Primitive Types
summary: Java is statically typed: every variable gets a type when you declare it, and the compiler checks that type on every line. The eight primitives hold their values directly. Covers declarations, names, definite assignment, final, exact ranges, literals and their types, and var (inferred, not dynamic), with every trap shown as a real compiler error.
prereqs: []
---

# Variables & Primitive Types — Typed Boxes for Values

A **variable** is a named place to keep a value, so you can use it again. In Java, that place also has a **type**, and the type shapes everything you write:

- The type says what the variable may hold: a whole number, a decimal or text.
- You fix the type when you **declare** the variable, and it never changes.
- The compiler checks every line that uses the variable against that type.

Java is **statically typed**. Here, *static* means that the type is decided before the program runs. You tell the compiler, "this name holds an `int`." From then on, it refuses to compile any line that breaks that promise.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- A variable is a named place to keep a value.
- Its **type** is fixed when you declare it, and the compiler checks it on every line.
- **Statically typed** means the type is decided *before the program runs*.

</div>

The simplest values are the **primitives**: eight built-in types for numbers, true/false, and single characters. A primitive variable holds its value **directly**. In other words, the box *is* the number.

That word "directly" will matter later. Java has a second family of variable, the **reference**, which holds the location of a value, not the value itself. [References, equality and the object model](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model) teaches it. For now, remember that primitives hold their value.

Every output below came from compiling and running the code on Java 25.

**You'll be able to:** declare a variable with a type and a legal name, and say why `2nd` and `class` are rejected; fix "might not have been initialized" by giving a variable a value before it's read; choose a primitive type for a value based on the exact ranges; predict whether a declaration compiles, based on the literal's own type and the variable's type; explain why a `var` variable still has one fixed type, and name where `var` isn't allowed.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [Declaring a variable: type, name, value](#1-declaring-a-variable-type-name-value)
2. [Static typing: the type is fixed and checked](#2-static-typing-the-type-is-fixed-and-checked)
3. [The eight primitive types](#3-the-eight-primitive-types)
4. [Literals: how you write a value fixes its type](#4-literals-how-you-write-a-value-fixes-its-type)
5. [`var`: inferred, not dynamic](#5-var-inferred-not-dynamic)
6. [Mental-model summary](#6-mental-model-summary)
7. [Gotcha checklist](#7-gotcha-checklist)
8. [Check yourself](#-check-yourself)
9. [Sources](#-sources)

---

## 1. Declaring a variable: type, name, value

You **declare** a variable by writing its type, then its name, then `=` and a starting value. Read `int age = 25;` as "make an `int` named `age`, starting at `25`." The type comes first, and you can't leave it out. Here the type is `int`, a whole number.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int age = 25;
        println(age);
    }
}
```

**Output:**
```
25
```

**Analysis.** `int age = 25;` created a box of type `int`, named it `age`, and put `25` in it. Then `println(age)` looked up what `age` holds, which is `25`, and printed it.

Notice that `println(age)` has no quotes, so it prints the variable's value, not the word "age". The box holds the number itself, not a pointer to it (a note that says where to find it).

```d2
direction: right

name: "age  (a name)" {
  shape: oval
}

value: "int 25  (the value, held directly in the box)" {
  shape: rectangle
}

name -> value: "labels a box holding"
```

A declaration does two things at once:

- It tells the compiler the variable's **type**, so the compiler can check every later use.
- It reserves a **box** that holds the value directly.

The type is decided right here, in the source, before the program runs.

**See it in action.** If you leave out the type, the compiler has no idea what `age` is. There's no box, and no permission to make one:

```java run
public class Main {
    public static void main(String[] args) {
        age = 25;
    }
}
```

**Compiler error:**
```
Main.java:3: error: cannot find symbol
        age = 25;
        ^
  symbol:   variable age
  location: class Main
1 error
```

"cannot find symbol" means that the compiler looked for a declared variable named `age` and didn't find one.

Some languages, such as Python, are **dynamically typed**: they decide types while the program runs. There, `age = 25` would create the variable on the spot. Java insists that you declare it first, with a type.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Declare a variable before you assign to it, and declare it *with a type*: `int age = 25;`. The cost is a few more keystrokes than in a language that creates variables on first use. The payoff is that the compiler now knows `age`'s type. It catches every later line that misuses `age`, at compile time.

</div>

### Declaring now, giving the value later

The starting value is optional. `int age;` makes the box and leaves it empty, and a later line **assigns** it a value with `=`. A variable that you declare inside a method is called a **local variable**. Every variable in this lesson is one.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int age;         // declared: a box, no value yet
        age = 25;        // assigned: now it holds 25
        println(age);
    }
}
```

**Output:**
```
25
```

**Watch out: reading the box before anything is in it.** The compiler checks that each local variable has definitely been given a value before any line reads it. Java calls this **definite assignment** <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-16.html" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, chapter 16">[1]</abbr></a>. If you read an empty box, the program doesn't compile:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int x;
        println(x);
    }
}
```

**Compiler error:**
```
Main.java:6: error: variable x might not have been initialized
        println(x);
                ^
1 error
```

"Initialized" means "given its first value." Java doesn't quietly fill an empty local variable with `0`. Instead, it refuses to compile, so you catch a missing value before the program runs. To fix it, assign the variable on some line before the one that reads it.

### Naming a variable

A variable's name is called an **identifier**. The language itself sets the rules for it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.8" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.8">[2]</abbr></a>:

- It is made of letters, digits, `_` and `$`.
- It must **not start with a digit**: `score2` is fine, `2nd` is not.
- It must not be a **keyword** <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.9" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.9">[3]</abbr></a>. Keywords are words that Java reserves for itself, such as `class`, `int` or `public`.
- Case matters: `age` and `Age` are two different names.

By convention, Java variable names use **camelCase**: start in lower case, and capitalize each later word, as in `totalScore`. If you break the "no leading digit" rule, javac's message doesn't even mention the name:

```java run
public class Main {
    public static void main(String[] args) {
        int 2nd = 5;
    }
}
```

**Compiler error:**
```
Main.java:3: error: not a statement
        int 2nd = 5;
        ^
Main.java:3: error: ';' expected
        int 2nd = 5;
           ^
2 errors
```

A name can't start with a digit, so javac doesn't read `2nd` as a name at all. It reads `int` on its own as a broken statement, and then trips over the rest. `int class = 5;` starts with the same two messages, `not a statement` and `';' expected`. So when a declaration line gives you these errors, check the name first.

---

## 2. Static typing: the type is fixed and checked

Once a variable has a type, that type is fixed. You can change its *value* by reassigning it, but the compiler checks the new value on every assignment. The new value must do one of two things:

- be of the variable's type
- be of a type that Java converts automatically, such as an `int` going into a `double`

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int score = 10;
        score = 25;      // fine: 25 is an int, just like score
        println(score);
    }
}
```

**Output:**
```
25
```

**Analysis.** `score` started at `10`, and then we reassigned it to `25`. Both are `int`s, so the compiler allowed it, and the box now holds `25` instead of `10`. Reassignment changes the value, but never the type.

Notice that the second line has no `int`. If you wrote `int score = 25;` again, you'd declare a second `score`, and javac rejects that with `variable score is already defined`.

The type belongs to the variable, not to the value you assign to it. On every assignment, the compiler compares the new value's type with the variable's declared type. It rejects any mismatch before the program runs.

**See it in action.** If you try to put text into an `int`, the compiler refuses. This is the classic Java type error:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int n = "hello";
        println(n);
    }
}
```

**Compiler error:**
```
Main.java:5: error: incompatible types: String cannot be converted to int
        int n = "hello";
                ^
1 error
```

`"hello"` is text, and Java's type for text is `String`. `String` isn't one of the eight primitives. [Strings, the basics](/synapse/programming-languages/java/first-steps/strings-the-basics) teaches it.

`n` is an `int`, and Java has no automatic way to turn any piece of text into a whole number. So the compiler stops you right here, at compile time.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** A variable holds only its declared type, and the compiler checks that on every assignment. So it catches a whole class of "wrong type of value" bugs before the program runs.

The cost is that you can't mix types freely. To turn text into a number, you have to convert it on purpose, using a method you'll meet in [Input and output](/synapse/programming-languages/java/first-steps/input-and-output).

</div>

### `final`: a value that never changes

Some values should never change once you've set them, such as the number of days in a week, or a tax rate. Put `final` before the type, and the compiler allows exactly one assignment <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.12.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.12.4">[4]</abbr></a>. By convention, you write a constant's name in capitals, with `_` between words.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        final int DAYS_IN_WEEK = 7;
        int weeks = 3;
        println(weeks * DAYS_IN_WEEK);
    }
}
```

**Output:**
```
21
```

**Watch out: reassigning a `final` variable.** The type isn't the only promise you can make. With `final`, the value is a promise too, and the compiler holds you to it:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        final int DAYS_IN_WEEK = 7;
        DAYS_IN_WEEK = 8;
        println(DAYS_IN_WEEK);
    }
}
```

**Compiler error:**
```
Main.java:6: error: cannot assign a value to final variable DAYS_IN_WEEK
        DAYS_IN_WEEK = 8;
        ^
1 error
```

Mark a variable `final` when its value must not change. That way, if you reassign it by accident, you get a compile error instead of a wrong answer.

---

## 3. The eight primitive types

Java has exactly eight **primitive** types. You'll use `int`, `double`, `boolean` and `char` constantly. The other four are variants of a different size, and you'll need them only occasionally. Here are six of the eight at work:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int count = 42;                    // whole number (the default integer type)
        long population = 8_000_000_000L;  // bigger whole numbers; note the L
        double price = 19.99;              // decimal number (the default)
        float ratio = 0.5f;                // smaller decimal; note the f
        boolean ready = true;              // true or false, nothing else
        char grade = 'A';                  // a single character, in single quotes
        println(count);
        println(population);
        println(price);
        println(ratio);
        println(ready);
        println(grade);
    }
}
```

**Output:**
```
42
8000000000
19.99
0.5
true
A
```

**Analysis.** Each declaration made a box of a different type, and each `println` printed one box's value. The output shows three things:

- `long` and `int` both print as plain digits. The `L` on `8_000_000_000L` tells the compiler, "this value is a `long`." It has to be a `long`, because the value is too big for an `int`.
- The underscores in `8_000_000_000L` only group the digits for the reader. The compiler ignores them.
- `char grade = 'A'` uses **single** quotes for one character, and prints as `A`.

Java counts each type's size in **bits**. A bit is one binary digit, a 0 or a 1, and more bits can hold a wider range of values. Here's the whole set, grouped by family:

| Type | Holds | Example literal | Size | Range |
|---|---|---|---|---|
| `byte` | whole number | `120` | 8 bits | −128 to 127 |
| `short` | whole number | `1000` | 16 bits | −32768 to 32767 |
| `int` | whole number *(default)* | `42` | 32 bits | −2147483648 to 2147483647 |
| `long` | big whole number | `42L` | 64 bits | −9223372036854775808 to 9223372036854775807 |
| `float` | decimal | `0.5f` | 32 bits | fewer digits than `double` |
| `double` | decimal *(default)* | `19.99` | 64 bits | the default precision |
| `char` | one character | `'A'` | 16 bits | character codes 0 to 65535 |
| `boolean` | true / false | `true` | not specified | `true` or `false` |

The language fixes the whole-number ranges and the `char` range <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.2.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.2.1">[5]</abbr></a>. `boolean` has exactly two values, and its size in bits isn't defined <a href="https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html" target="_blank" rel="noopener noreferrer"><abbr title="The Java Tutorials, Primitive Data Types">[6]</abbr></a>. You don't need to memorize the ranges, either. Each whole-number type carries its own limits as `MIN_VALUE` and `MAX_VALUE`:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println(Byte.MIN_VALUE);
        println(Byte.MAX_VALUE);
        println(Short.MIN_VALUE);
        println(Short.MAX_VALUE);
        println(Integer.MIN_VALUE);
        println(Integer.MAX_VALUE);
        println(Long.MIN_VALUE);
        println(Long.MAX_VALUE);
    }
}
```

**Output:**
```
-128
127
-32768
32767
-2147483648
2147483647
-9223372036854775808
9223372036854775807
```

Each primitive reserves a fixed number of bits, so it can represent only a fixed range of values. A `byte` has 8 bits, an `int` has 32, and a `long` has 64. So the type isn't only a label. It also decides how many bits the box has.

**See it in action.** Because the size is fixed, a value outside a type's range won't fit, and the compiler tells you so:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        byte b = 200;
        println(b);
    }
}
```

**Compiler error:**
```
Main.java:5: error: incompatible types: possible lossy conversion from int to byte
        byte b = 200;
                 ^
1 error
```

`200` is an ordinary `int`, but the largest value a `byte` can hold is `127`. Storing `200` would lose information, so the compiler calls it a "lossy conversion" and refuses.

**Why `byte b = 100;` compiles.** `100` is an `int` literal too (a value written directly in the source), yet this line compiles. That's because Java makes one exception for a fixed value written in the source, called a **constant**.

You can put a constant `int` into a `byte`, `short` or `char` variable when the value fits that type's range <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 5.2">[7]</abbr></a>. The compiler checks the value itself, `100`, and it fits:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        byte small = 100;      // 100 is an int literal, but it fits in a byte
        short medium = 30000;  // fits in a short
        char letter = 65;      // fits in a char: code 65 is 'A'
        double wide = 7;       // an int value goes into a double without loss
        println(small);
        println(medium);
        println(letter);
        println(wide);
    }
}
```

**Output:**
```
100
30000
A
7.0
```

The last line shows the other direction. An `int` goes into a `double` without needing any exception, because every `int` value fits. [Numbers and arithmetic](/synapse/programming-languages/java/first-steps/numbers-and-arithmetic) covers these conversions in full.

**Watch out: the same value, in a variable.** The exception applies to constants only. If you put `100` into an ordinary `int` variable first, the compiler no longer checks the value. It checks the type instead, and an `int` doesn't always fit in a `byte`:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int n = 100;
        byte b = n;
        println(b);
    }
}
```

**Compiler error:**
```
Main.java:6: error: incompatible types: possible lossy conversion from int to byte
        byte b = n;
                 ^
1 error
```

Adding `final` brings the exception back. A `final` variable counts as a constant when you declare it with a constant value <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.12.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.12.4">[4]</abbr></a>, so the compiler can check the value again:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        final int n = 100;   // final, and the value is written right here: a constant
        byte b = n;
        println(b);
    }
}
```

**Output:**
```
100
```

You need both parts: `final`, and the value in the declaration. If you split it into `final int n;` and `n = 100;`, then `n` is no longer a constant. So `byte b = n;` fails with the same error as before.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Choose the type based on the range you need:

- `int` for ordinary whole numbers, and `long` when they can pass 2147483647
- `double` for decimals
- `boolean` for true/false, and `char` for a single character
- `byte`, `short` or `float` only when memory or an external format demands them

A wrong choice costs you in one of two ways:

- A value that's too big gives you a compile error.
- Worse, you can get a silent **overflow** at run time. That happens when arithmetic pushes a value past the type's range, without any warning. [Numbers and arithmetic](/synapse/programming-languages/java/first-steps/numbers-and-arithmetic) shows that trap.

</div>

---

## 4. Literals: how you write a value fixes its type

A **literal** is a value written directly in the source, like `25` or `'A'`. The way you write it fixes *its own* type, whatever variable you put it in. That type must then be compatible with the place where you put it.

- A plain whole number is an `int`, and a number with a decimal point is a `double` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.10.2">[9]</abbr></a>.
- A suffix (a letter at the end) picks a different type: `L` for `long` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.10.1">[8]</abbr></a>, `f` for `float`.
- Single quotes make a `char`, and double quotes make a `String`.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println(25);      // an int literal
        println(25L);     // a long literal (the L)
        println(3.14);    // a double literal
        println(3.14f);   // a float literal (the f)
        println('A');     // a char literal (single quotes)
        println("A");     // a String literal (double quotes)
    }
}
```

**Output:**
```
25
25
3.14
3.14
A
A
```

**Analysis.** The printed values look the same in pairs, but the *types* differ:

- `25` is an `int`, and `25L` a `long`.
- `3.14` is a `double`, and `3.14f` a `float`.
- `'A'` is a `char`, and `"A"` a `String`.

You can't see the type in the output, but it matters to the compiler. A lower-case `l` also makes a `long`, but it looks like the digit `1`. That's why the language specification itself prefers `L` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.10.1">[8]</abbr></a>.

The compiler gives every literal a type based on how you wrote it, before it looks at where the literal goes. A whole-number literal with no suffix is always an `int`, even when the variable next to it is a `long`.

**See it in action.** That's why a number too big for an `int` is an error, even when you "meant" a `long`:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int big = 3000000000;
        println(big);
    }
}
```

**Compiler error:**
```
Main.java:5: error: integer number too large
        int big = 3000000000;
                  ^
1 error
```

`3000000000` is larger than an `int`'s maximum of 2147483647. The literal is an `int` by default, so the compiler rejects it before it ever reaches the variable. To fix it, add `L` to make it a `long` literal, and store it in a `long` box:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        long big = 3_000_000_000L;
        println(big);
    }
}
```

**Output:**
```
3000000000
```

**Watch out: a decimal without its `f`.** The same rule catches people out with `float`. `0.5` is a `double` literal, and a `double` doesn't always fit in a `float`:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        float ratio = 0.5;
        println(ratio);
    }
}
```

**Compiler error:**
```
Main.java:5: error: incompatible types: possible lossy conversion from double to float
        float ratio = 0.5;
                      ^
1 error
```

To fix it, add the suffix: `float ratio = 0.5f;`, as in [Section 3](#3-the-eight-primitive-types).

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Write the literal in the form of the type you want:

- `L` for `long`, and `f` for `float`
- single quotes for `char`, and double quotes for `String`
- a plain whole number for `int`, and a plain decimal for `double`

If you forget, the cost is a compile error like "integer number too large". But that error helps you. It catches, at compile time, a mismatch that would otherwise turn into a wrong number at run time.

</div>

---

## 5. `var`: inferred, not dynamic

Writing a type out twice can get tedious. Since Java 10, you can write `var`, and the compiler will **infer** (work out) a local variable's type from its **initializer**, the value after `=` <a href="https://openjdk.org/jeps/286" target="_blank" rel="noopener noreferrer"><abbr title="JEP 286: Local-Variable Type Inference (JDK 10)">[10]</abbr></a>. This is a convenience, not a new form of typing. The variable still has one fixed type, even though you didn't write it out.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        var count = 42;       // compiler infers: int
        var price = 19.99;    // compiler infers: double
        var name = "Ada";     // compiler infers: String
        println(count);
        println(price);
        println(name);
    }
}
```

**Output:**
```
42
19.99
Ada
```

**Analysis.** `var count = 42` is exactly the same as `int count = 42`. The compiler reads the initializer `42`, an `int` literal, and fixes `count`'s type to `int`.

In the same way, `price` becomes a `double` (from `19.99`), and `name` becomes a `String` (from `"Ada"`). `var` copied the type from the value on the right. It didn't make the variable typeless.

The compiler deals with `var` at **compile time**. It looks at the initializer, works out its type, and gives the variable that type, as if you'd typed it yourself. The compiled bytecode is identical to the version with the type written out. No `var` is left at run time.

**See it in action.** So `var` isn't dynamic typing: an inferred type is as fixed as a written one. If you try to reassign the variable to another type, it fails exactly as a written-out `int` would:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        var x = 42;     // inferred: int
        x = "hello";    // x is an int — it can't hold text
        println(x);
    }
}
```

**Compiler error:**
```
Main.java:6: error: incompatible types: String cannot be converted to int
        x = "hello";    // x is an int — it can't hold text
            ^
1 error
```

The error names `int`, even though you wrote `var`. That's the proof that `x`'s type was fixed to `int` the moment you initialized it.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `var` when the initializer already makes the type obvious (`var total = 0;`, `var name = "Ada";`). Write the type out wherever naming it helps the reader. The cost of `var` is that you can use it only in some places <a href="https://openjdk.org/jeps/286" target="_blank" rel="noopener noreferrer"><abbr title="JEP 286: Local-Variable Type Inference (JDK 10)">[10]</abbr></a>:

- `var` needs an initializer on the same line. Without one, the compiler has nothing to infer from.
- The initializer must have a type. `var n = null;` fails with `cannot infer type for local variable n`.
- `var` works only for local variables. On a variable declared outside every method, or on a method's parameter, you get `'var' is not allowed here`.

</div>

**Watch out: `var` with no initializer.** If you leave out the initializer, the compiler can't even guess:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        var y;
        y = 42;
        println(y);
    }
}
```

**Compiler error:**
```
Main.java:5: error: cannot infer type for local variable y
        var y;
            ^
  (cannot use 'var' on variable without initializer)
1 error
```

---

## 6. Mental-model summary

| Principle | Consequence |
|---|---|
| Java is statically typed: every variable's type is fixed at declaration | Declare with a type before use; the compiler checks every assignment |
| A local variable must be given a value before it is read | Reading an empty one is a compile error, never a silent `0` |
| A name is letters, digits, `_` and `$`, never starting with a digit, never a keyword | `2nd` and `class` give `not a statement`, not a message about the name |
| A primitive variable holds its value directly | The box *is* the number; references hold a location instead |
| The type is fixed; only the value can change, and `final` fixes the value too | `int n = "hello"` and reassigning a `final` are compile errors |
| There are 8 primitives, each with a fixed size and range | `byte b = 200` won't compile; `int` stops at 2147483647 |
| A constant that fits may go into a `byte`, `short` or `char` | `byte b = 100` compiles; `byte b = n` does not, even when `n` is `100` |
| A literal's form fixes its own type | `25` is an `int`, `25L` a `long`, `3.14` a `double`, `'A'` a `char`, `"A"` a `String` |
| `var` infers the type at compile time | Convenience only: the type is still fixed; `var x = 42; x = "hi"` won't compile |

## 7. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `cannot find symbol … variable X` | `X` was never declared, or its spelling or case differs from the declaration (`Age` vs `age`) | declare it with a type, or match the declared name exactly |
| `variable x might not have been initialized` | the variable is read before any line gives it a value | assign it before the line that reads it, or give it a starting value in the declaration |
| `not a statement`, then `';' expected`, on a declaration | the name starts with a digit (`2nd`) or is a keyword (`class`) | rename it: `second`, `className` |
| `variable x is already defined in method main(String[])` | `x` was declared twice, often by writing its type again on a reassignment | drop the type on the second line: `x = 2;` |
| `incompatible types: String cannot be converted to int` | text went into a number box (or a reassignment crossed types) | fix the value, or convert it deliberately |
| `possible lossy conversion from int to byte` | the value is out of range, or it is a variable rather than a constant | use a wider type (`int`, `long`), or a cast ([Numbers and arithmetic](/synapse/programming-languages/java/first-steps/numbers-and-arithmetic)) |
| `possible lossy conversion from double to float` | a decimal literal without `f` went into a `float` | add `f` (`0.5f`), or use `double` |
| `integer number too large` | a whole-number literal is past 2147483647 | add `L`, and store it in a `long` |
| `cannot assign a value to final variable X` | a `final` variable was reassigned | remove the reassignment, or drop `final` if the value must change |
| `cannot infer type for local variable` | `var` with no initializer, or with `null` | give it a typed starting value, or write the type |
| `'var' is not allowed here` | `var` on a variable outside a method, or on a parameter | write the type |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "Which of these is a legal variable name?", "options": ["2nd", "secondPlace", "class"], "answer": "secondPlace"}
```

```quiz
{"prompt": "What happens with these two lines inside main?", "input": "int total;\nSystem.out.println(total);", "lang": "java", "options": ["It prints 0", "It throws an exception at run time", "javac rejects it: variable total might not have been initialized"], "answer": "javac rejects it: variable total might not have been initialized"}
```

```quiz
{"prompt": "Which type should hold the number of people on Earth, about 8 billion?", "options": ["int", "short", "long"], "answer": "long"}
```

```quiz
{"prompt": "Which of these compiles?", "options": ["byte b = 200;", "int n = 100; byte b = n;", "byte b = 100;"], "answer": "byte b = 100;"}
```

Two questions this time:

1. After `var d = 5;`, why does `d = 5.5;` fail?
2. Why can't you declare a method's parameter with `var`?

<details>
<summary>Show the answer</summary>

1. `var d = 5;` gives `d` the type `int`, from the `int` literal `5`. `5.5` is a `double`, so javac says `incompatible types: possible lossy conversion from double to int`. `var` fixed the type as firmly as writing `int` would have.
2. `var` needs an initializer to copy a type from, and a parameter doesn't have one. `var` works only for local variables, so on a parameter javac says `'var' is not allowed here` <a href="https://openjdk.org/jeps/286" target="_blank" rel="noopener noreferrer"><abbr title="JEP 286: Local-Variable Type Inference (JDK 10)">[10]</abbr></a>.

</details>

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, chapter 16 "Definite Assignment" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-16.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-16.html</a>
2. *The Java Language Specification, Java SE 25*, Section 3.8 "Identifiers" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.8" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.8</a>
3. *The Java Language Specification, Java SE 25*, Section 3.9 "Keywords" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.9" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.9</a>
4. *The Java Language Specification, Java SE 25*, Section 4.12.4 "`final` Variables" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.12.4" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.12.4</a>
5. *The Java Language Specification, Java SE 25*, Section 4.2.1 "Integral Types and Values" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.2.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.2.1</a>
6. *The Java Tutorials*, "Primitive Data Types" (`boolean`: "its 'size' isn't something that's precisely defined") — <a href="https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html</a>
7. *The Java Language Specification, Java SE 25*, Section 5.2 "Assignment Contexts" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.2</a>
8. *The Java Language Specification, Java SE 25*, Section 3.10.1 "Integer Literals" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.1</a>
9. *The Java Language Specification, Java SE 25*, Section 3.10.2 "Floating-Point Literals" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.2</a>
10. JEP 286: Local-Variable Type Inference (JDK 10) — <a href="https://openjdk.org/jeps/286" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/286</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.** Write these four declarations:

- `int a = 5;`
- `int b = 5.0;`
- `byte c = 5;`
- `var d = 5; d = 5.5;`

For each one, predict whether it compiles. If it doesn't, predict what the error says. Two compile and two don't. Decide which, and why, before you run them.

Hint: think about each literal's *own* type, `5` versus `5.0`, and which box it's going into.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**Which two compile**

| Declaration | Compiles? | Why |
|---|---|---|
| `int a = 5;` | yes | `5` is an `int` literal, going into an `int`. |
| `int b = 5.0;` | **no** | `5.0` is a `double` literal, and a `double` doesn't fit in an `int` without a cast. |
| `byte c = 5;` | yes | `5` is an `int`, but it's a constant that fits in a `byte` (−128 to 127), so javac allows it. |
| `var d = 5; d = 5.5;` | **no** | `var` gave `d` the type `int`, from `5`. Then `5.5` is a `double`. |

Both failures give the same error:

```
possible lossy conversion from double to int
```

**Run it.** The two illegal lines are commented out. Delete the first `//` on either one, and Run shows you javac's rejection:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int a = 5;
        byte c = 5;
        // int b = 5.0;   // ✗ javac: possible lossy conversion from double to int
        var d = 5;
        // d = 5.5;       // ✗ javac: possible lossy conversion from double to int
        println("a = " + a);
        println("c = " + c);
        println("d = " + d);
    }
}
```

**Output:**
```
a = 5
c = 5
d = 5
```

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
