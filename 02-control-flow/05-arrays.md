---
title: Arrays
summary: An array is a fixed-size block of same-typed slots, indexed from 0 to length-1. Its size is set at creation and never changes, and an out-of-range index throws at run time, not compile time. Covers creation and defaults, indexing, iteration, multidimensional and jagged arrays, and why a fixed array isn't a growable list. Every behavior is shown with verified output.
prereqs: []
---

# Arrays — A Fixed Block of Slots

So far, each variable has held one value. An **array** holds *many* values of the **same type** in a single, fixed-size block: `scores[0]`, `scores[1]`, and so on. You reach each value by an integer **index** that counts from zero. Two properties define an array, and they cause every array bug:

- its **size is chosen when you create it and never changes**;
- indices run from `0` to `length - 1`, and stepping outside that range fails at *run time*, because the compiler can't know the index in advance.

Arrays are the raw, fast, fixed foundation. The growable collections in [The Collections Framework](/synapse/programming-languages/java/core-libraries/the-collections-framework) are built on top of this idea.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- An **array** holds many values of the **same type** in one fixed-size block, reached by an integer **index** from zero.
- Its **size is chosen at creation and never changes**.
- Indices run `0` to `length - 1`; stepping outside fails at **run time**.

</div>

This uses the [loops](/synapse/programming-languages/java/control-flow/loops) that walk an array and the [accumulation patterns](/synapse/programming-languages/java/control-flow/loop-control-and-patterns) that summarize one. Every output below was produced by compiling and running the code.

**You'll be able to:** create an array with `new` or a literal, and predict the default in each slot you did not fill; predict which index throws `ArrayIndexOutOfBoundsException`, and write the last index as `a.length - 1`; pick the classic or the enhanced `for` for a job, and walk an array backwards; walk a jagged 2D array using each row's own length; print, compare and grow an array with `Arrays.toString`, `Arrays.equals` and `Arrays.copyOf`.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How to read the "The idea" boxes.** Each one is built in three moves:

1. **The mechanics** — what the compiler and the JVM *do*.
2. **A concrete bite** — a specific, runnable failure (often a real compiler error), shown so the trap is visible.
3. **The earned rule** — the decision heuristic, now justified rather than asserted, plus its cost.

</div>

---

## Table of contents

1. [Creating arrays](#1-creating-arrays)
2. [Indexing: reading and writing slots](#2-indexing-reading-and-writing-slots)
3. [Iterating an array](#3-iterating-an-array)
4. [Multidimensional and jagged arrays](#4-multidimensional-and-jagged-arrays)
5. [Arrays are not growable lists](#5-arrays-are-not-growable-lists)
6. [Mental-model summary](#6-mental-model-summary)
7. [Gotcha checklist](#7-gotcha-checklist)
8. [Check yourself](#-check-yourself)
9. [Sources](#-sources)

---

## 1. Creating arrays

There are two ways to make an array <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html#jls-10.6" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 10.3 and Section 10.6">[1]</abbr></a>:

- `new int[n]` makes one with `n` slots, each set to a **default** (`0` for `int`);
- an array **literal** `{…}` makes one already filled.

Either way, `.length` gives the number of slots, whether or not you've assigned them.

```java run viz=array:scores
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] scores = new int[3];   // three slots, each default 0
        scores[0] = 90;
        scores[1] = 85;
        int[] primes = {2, 3, 5, 7}; // literal: four slots, already filled
        println(scores.length);
        println(scores[2]);   // never assigned → still 0
        println(primes.length);
        println(primes[0]);
    }
}
```

**Output:**
```
3
0
4
2
```

```d2
direction: right

primes: "int[] primes   (length = 4)" {
  grid-columns: 4
  s0: "[0]\n2"
  s1: "[1]\n3"
  s2: "[2]\n5"
  s3: "[3]\n7"
}
```

**Analysis.** `new int[3]` reserved three `int` slots, all `0`. We set two of them, and `scores[2]`, which we never touched, printed its default `0`.

`primes` came pre-filled by its literal. `scores.length` is `3`, and `primes.length` is `4`. The diagram shows the shape: `primes` is one block of four numbered slots.

You've actually used an array since your very first program. `main(String[] args)` receives one, holding the words typed after `java Main`. The Run button types none, so it's empty:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println(args.length);
    }
}
```

**Output:**
```
0
```

**The idea.**
*The mechanics.* An array is one object holding `length` slots of its type, numbered from `0`. `new T[n]` fills every slot with the type's default <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.12.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.12.5">[2]</abbr></a>, while a literal fills it with what you wrote. How the slots sit in memory is the JVM's business, because the specification doesn't pin it down <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Virtual Machine Specification, Java SE 25, Section 2.7">[3]</abbr></a>.

The default depends on the type:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        double[] d = new double[2];
        boolean[] flags = new boolean[2];
        String[] names = new String[2];
        println(d[0]);
        println(flags[0]);
        println(names[0]);
    }
}
```

**Output:**
```
0.0
false
null
```

A `String[]` slot starts as **`null`**: "no object yet". [References, Equality & the Object Model](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model) covers `null` in full.

*Concrete bite.* The size is fixed at creation: `.length` is a property of the array, not a target you can change. (You'll feel that limit firsthand in [Section 5](#5-arrays-are-not-growable-lists).) For now, the point is that every slot exists from the start. An unassigned `int` slot is `0`, not "empty" or "undefined".

*Watch out: a literal assigned later.* The `{…}` shorthand works only in a declaration <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html#jls-10.6" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 10.6">[1]</abbr></a>. Declare first and assign the braces later, and javac can't parse it:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] a;
        a = {1, 2, 3};
        println(a.length);
    }
}
```

**Compiler error** *(the first of three errors on that line):*
```
Main.java:6: error: illegal start of expression
        a = {1, 2, 3};
            ^
```

Name the type in front of the braces: `a = new int[] {1, 2, 3};` compiles and prints `3`. Don't give a size as well, though. javac rejects `new int[3] {1, 2, 3}` with `array creation with both dimension expression and initialization is illegal`.

**Seeing an array.** `println` on an array doesn't print its values. It prints a type code and a number:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] a = {1, 2, 3};
        println(a);
    }
}
```

**Output** *(illustrative — the part after `@` differs from run to run):*
```
[I@2a139a55
```

`[I` is Java's name for "array of `int`", and the hex digits come from the object's hash code <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#toString()" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.Object.toString">[5]</abbr></a>. To see the contents, pass the array to `Arrays.toString`, after `import java.util.Arrays;` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Arrays">[4]</abbr></a>:

```java run
import java.util.Arrays;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] nums = {5, 10, 15};
        for (int n : nums) {
            n = 0;
        }
        println(Arrays.toString(nums));
        for (int i = 0; i < nums.length; i++) {
            nums[i] = 0;
        }
        println(Arrays.toString(nums));
    }
}
```

**Output:**
```
[5, 10, 15]
[0, 0, 0]
```

The first loop assigned to a copy, as in [Loops](/synapse/programming-languages/java/control-flow/loops), so the array printed unchanged. The second wrote through the index, and every slot became `0`. [Section 3](#3-iterating-an-array) comes back to that choice.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Choose the form by what you know. Use a literal when you have the values up front. Use `new T[n]` when you'll fill the slots later, relying on the `0`/`false`/`null` defaults until you do. Print an array with `Arrays.toString`.

The defaults have a cost: a slot you *forgot* to fill is silently `0`, not an error. So a half-initialized array looks just like one full of `0`s.

</div>

---

## 2. Indexing: reading and writing slots

`array[i]` is the slot at index `i`. Read it in an expression, or assign to it to change that slot. Indices start at `0`, so a length-3 array has the valid indices `0`, `1`, `2`.

```java run viz=array:a
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] a = {10, 20, 30};
        a[1] = 99;
        println(a[0]);
        println(a[1]);
        println(a[2]);
    }
}
```

**Output:**
```
10
99
30
```

**Analysis.** `a[1] = 99` overwrote the middle slot, and `a[0]` and `a[2]` were untouched. Reading and writing both use the same `a[i]` notation. On the left of `=`, it names the slot to change. Anywhere else, it yields the slot's value.

**The idea.**
*The mechanics.* Every array access is checked at run time <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html#jls-10.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 10.4">[6]</abbr></a>. An index below `0`, or at `length` or above, gets refused with an exception. Java never lets you read or write past the ends of an array.

*Concrete bite.* Index past the end (or below `0`), and it throws. That happens at run time, because nobody knows the index until then:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] a = {10, 20, 30};
        println(a[3]);
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 3 out of bounds for length 3
```

`a` has length `3`, so the valid indices are `0`, `1`, `2`, and `a[3]` is one past the end. The compiler accepted it (the index could have come from anywhere), and the JVM caught it when the line ran. The message names both the offending index and the length. `a[-1]` fails the same way, with `Index -1 out of bounds for length 3`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Index from `0` to `length - 1`. The last element is `a[a.length - 1]`, never `a[a.length]`.

The price of run-time checking is that you find an out-of-range index late: when that line runs, often with real data. So when the index comes from a calculation or input, check it against `length` before you use it.

</div>

---

## 3. Iterating an array

Two loops walk an array.

- The classic `for` gives you the **index**, so you can read `a[i]`, compare neighbours, or write back.
- The enhanced `for` gives you each **value** directly, for when you'd ignore the index anyway.

```java run viz=array:nums
import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] nums = {5, 10, 15};
        for (int i = 0; i < nums.length; i++) {
            println(i + " -> " + nums[i]);
        }
        for (int n : nums) {
            print(n + " ");
        }
        println();
    }
}
```

**Output:**
```
0 -> 5
1 -> 10
2 -> 15
5 10 15 
```

**Analysis.** The first loop used `i` from `0` to `nums.length - 1`, printing each index alongside `nums[i]`. The second visited the values `5, 10, 15` with no index at all. Notice `i < nums.length` (not a hard-coded `3`). Tie the boundary to the array, so it stays correct if the array's size changes.

**The idea.**
*The mechanics.* The classic `for` reads `nums[i]` on each pass, using the index it controls. The enhanced `for` walks `0..length-1` for you and hands over each value <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.14.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.14.2">[7]</abbr></a>: a copy, as [Loops](/synapse/programming-languages/java/control-flow/loops) showed. Same traversal, different access.

*Concrete bite.* The choice matters beyond style, because only the indexed `for` can write back. [Section 1](#1-creating-arrays)'s `Arrays.toString` run showed it: `for (int n : nums) n = 0;` left `[5, 10, 15]`, while the indexed loop gave `[0, 0, 0]`.

Walking backwards needs the index too. Start at the last index, `length - 1`, and stop after `0`: `for (int i = a.length - 1; i >= 0; i--)`. Start at `a.length`, and it throws at once. Stop at `i > 0`, and you skip the first element.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Use the enhanced `for` when you only read each value. Use the classic `for` when you need the index: to modify a slot, walk backwards, or compare an element to its neighbour.

Each choice has a cost. Reach for the index when you don't need it, and you bring back the off-by-one risk that the enhanced `for` removes. Use the enhanced `for` when you *do* need the index, and you can't write back.

</div>

---

## 4. Multidimensional and jagged arrays

An array's elements can themselves be arrays. `int[][]` is "an array of `int` arrays", a grid you address as `grid[row][col]`. Iterating over it takes [nested loops](/synapse/programming-languages/java/control-flow/loop-control-and-patterns).

```java run viz=grid:grid
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[][] grid = {
            {1, 2, 3},
            {4, 5, 6}
        };
        println(grid.length);      // number of rows
        println(grid[0].length);   // length of row 0
        println(grid[1][2]);       // row 1, column 2
        int total = 0;
        for (int[] row : grid) {
            for (int cell : row) {
                total += cell;
            }
        }
        println(total);
    }
}
```

**Output:**
```
2
3
6
21
```

**Analysis.** `grid.length` is the number of **rows** (`2`). Each row is itself an array, so `grid[0].length` is that row's length (`3`), and `grid[1][2]` is the element at row 1, column 2 (`6`). The nested for-each walked every row, then every cell, summing to `21`.

`new int[rows][cols]` makes a rectangle of defaults:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[][] table = new int[3][4];
        println(table.length);
        println(table[2].length);
        println(table[2][3]);
    }
}
```

**Output:**
```
3
4
0
```

**The idea.**
*The mechanics.* A 2D array is a one-dimensional array whose elements are other arrays. Nothing forces those inner arrays to share a length. A **jagged** array, where rows differ in size, is perfectly legal.

*Concrete bite.* So the bounds of one row tell you nothing about another, and if you assume a rectangle, it throws:

```java run viz=grid:jagged
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[][] jagged = {
            {1, 2, 3, 4},
            {5}
        };
        println(jagged[0].length);
        println(jagged[1].length);
        println(jagged[1][1]);
    }
}
```

**Output** *(two lengths, then a thrown exception):*
```
4
1
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 1 out of bounds for length 1
```

Row `0` has four elements but row `1` has only one, so `jagged[1][1]` is out of bounds for *that* row. Each row carries its own `length`, and there's no single "column count" to trust.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Treat a 2D array as rows that each have their own `length`. Iterate with `grid[i].length` per row, not one shared width. Reach for `new int[rows][cols]` when you want a rectangle.

Assume every row is the same length, and you pay with exactly this per-row `ArrayIndexOutOfBoundsException`. It shows up only when you index a short row past its end.

</div>

---

## 5. Arrays are not growable lists

Now the defining limit comes back: an array's `length` is fixed forever at creation. You can't append, insert, or remove. There's no `add`, and no `length = …`. To "grow" an array, you allocate a bigger one and copy. That rigidity is exactly what [The Collections Framework](/synapse/programming-languages/java/core-libraries/the-collections-framework) replaces with growable `List`s.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] a = {1, 2, 3};
        println(a.length());
    }
}
```

**Compiler error:**
```
Main.java:6: error: cannot find symbol
        println(a.length());
                 ^
  symbol:   method length()
  location: variable a of type int[]
1 error
```

**Analysis.** Writing `a.length()`, with parentheses as if it were a method, fails. An array's `length` is a **field**, written `a.length` with no parentheses. (Contrast a `String`, where [`s.length()`](/synapse/programming-languages/java/first-steps/strings-the-basics) *is* a method.) The slip is a compile error, so you catch it right away.

**The idea.**
*The mechanics.* `length` is a `final` field fixed in the array at creation <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html#jls-10.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 10.7">[8]</abbr></a>. It isn't a method, and you can't reassign it. No operation changes an array's size, because the array was created with exactly that many slots.

**Growing by copying.** `Arrays.copyOf(a, n)` makes a *new* array of length `n`, copies `a` into it, and fills any extra slots with `0` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Arrays.copyOf">[4]</abbr></a>:

```java run
import java.util.Arrays;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] a = {1, 2, 3};
        int[] bigger = Arrays.copyOf(a, 5);
        bigger[3] = 4;
        println(Arrays.toString(a));
        println(Arrays.toString(bigger));
    }
}
```

**Output:**
```
[1, 2, 3]
[1, 2, 3, 4, 0]
```

`a` is unchanged. Each "add" to a full array costs a new array plus a copy of every element: O(N) work.

*Watch out: `=` doesn't copy.* Assigning one array variable to another shares the array. It doesn't make a second one:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] a = {1, 2, 3};
        int[] b = a;
        b[0] = 99;
        println(a[0]);
    }
}
```

**Output:**
```
99
```

`a` and `b` name the same array, so a change through `b` shows through `a`. [References, Equality & the Object Model](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model) explains why. For a real copy, use `Arrays.copyOf(a, a.length)`.

The same sharing explains `==` on arrays. It asks "the same array?", not "the same contents?":

```java run
import java.util.Arrays;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] a = {1, 2, 3};
        int[] b = {1, 2, 3};
        println(Arrays.toString(a));
        println(a == b);
        println(Arrays.equals(a, b));
    }
}
```

**Output:**
```
[1, 2, 3]
false
true
```

Two arrays with equal contents are still two arrays. `Arrays.equals` compares them slot by slot.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Use an array when the size is known and fixed. Reach for an `ArrayList`, in [The Collections Framework](/synapse/programming-languages/java/core-libraries/the-collections-framework), the moment the collection needs to grow or shrink. Copy with `Arrays.copyOf`, compare with `Arrays.equals`, and never with `=` or `==`.

Force a growable problem onto an array, and you pay for allocate-and-copy over and over. Choose an array only when the size is truly fixed, and you pay for its fixed size just once, when you pick it.

</div>

---

## 6. Mental-model summary

| Principle | Consequence |
|---|---|
| An array is a fixed-size block of same-typed slots, indexed from `0` | Valid indices are `0..length-1`; the last is `a[a.length - 1]` |
| `new T[n]` fills slots with the type's default; a literal fills them | An unassigned slot is silently `0`/`0.0`/`false`/`null`, not "empty" |
| A literal `{…}` works only in a declaration | Assign later with `new int[] {…}` |
| `println(a)` prints a type code and a hash, not the values | Print with `Arrays.toString(a)` |
| Index bounds are checked at run time, not compile time | An out-of-range index throws `ArrayIndexOutOfBoundsException` when it runs |
| A 2D array is an array of arrays; rows may differ in length (jagged) | Each row has its own `.length`; there is no shared column count |
| `length` is a fixed field, not a method, and never changes | `a.length` (no parens); grow with `Arrays.copyOf`, or use a `List` |
| `=` shares an array; `==` asks "the same array?" | Copy with `Arrays.copyOf`; compare with `Arrays.equals` |

## 7. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `ArrayIndexOutOfBoundsException: Index 3 out of bounds for length 3` | an index reached `length` (or went negative) | the last valid index is `length - 1`; check computed indices |
| A backwards loop throws at once | it started at `a.length` | start at `a.length - 1` and run while `i >= 0` |
| A slot reads as `0` (or `null`) you thought you set | `new T[n]` defaults; you didn't assign that slot | assign it, or use a literal |
| `[I@2a139a55` printed instead of the values | `println` on an array | `Arrays.toString(a)` |
| `illegal start of expression` at `a = {1, 2, 3};` | a literal assigned after the declaration | `a = new int[] {1, 2, 3};` |
| `array creation with both dimension expression and initialization is illegal` | `new int[3] {1, 2, 3}` | drop the size: `new int[] {1, 2, 3}` |
| `NegativeArraySizeException: -1` | a negative size in `new int[n]` | check `n` before creating the array |
| A for-each "edit" didn't stick | the loop variable is a copy | a classic `for` and `a[i] = …` |
| `cannot find symbol` / `method length()` on an array | `length` is a field | `a.length`, without parentheses (only `String` uses `s.length()`) |
| A 2D index throws on some rows | the array is jagged | use each row's own `grid[i].length` |
| Changing one array changed "another" | `b = a` shares the array | `b = Arrays.copyOf(a, a.length)` |
| `a == b` is `false` for equal contents | `==` compares identity | `Arrays.equals(a, b)` |
| You need to add or remove elements | an array can't grow | `Arrays.copyOf` to a new length, or an `ArrayList` |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "What does it print?", "input": "double[] d = new double[2];\nSystem.out.println(d[1]);", "lang": "java", "options": ["0", "null", "0.0"], "answer": "0.0"}
```

```quiz
{"prompt": "What happens?", "input": "int[] a = {10, 20, 30};\nSystem.out.println(a[a.length]);", "lang": "java", "options": ["It prints 30", "It throws ArrayIndexOutOfBoundsException: Index 3 out of bounds for length 3", "It does not compile"], "answer": "It throws ArrayIndexOutOfBoundsException: Index 3 out of bounds for length 3"}
```

```quiz
{"prompt": "Which loop header prints v from last to first, all four values?", "input": "int[] v = {1, 2, 3, 4};", "lang": "java", "options": ["for (int i = v.length; i >= 0; i--)", "for (int i = v.length - 1; i > 0; i--)", "for (int i = v.length - 1; i >= 0; i--)"], "answer": "for (int i = v.length - 1; i >= 0; i--)"}
```

```quiz
{"prompt": "What does it print?", "input": "int[][] m = { {1, 2}, {3, 4, 5} };\nSystem.out.println(m[1].length);", "lang": "java", "options": ["2", "3", "5"], "answer": "3"}
```

```quiz
{"prompt": "What does it print?", "input": "int[] a = {1, 2, 3};\nint[] b = {1, 2, 3};\nSystem.out.println(a == b);", "lang": "java", "options": ["true", "false", "It does not compile"], "answer": "false"}
```

<details>
<summary>Answers to the 🧪 box at the end of this lesson (predict first, then open)</summary>

**1. The length-4 array**

| Expression | Result | Why |
|---|---|---|
| `a.length` | `4` | The size given to `new int[4]`. |
| `a[1]` | `0` | Never assigned, so it keeps the default for `int`. |
| `a[4]` | throws | Valid indexes are `0` to `3`. |

```java run
// expects-exception: a[4] is one past the last index
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] a = new int[4];
        a[0] = 5;
        a[3] = 9;
        println("a.length = " + a.length);
        println("a[1] = " + a[1]);
        println("a[4] = " + a[4]);
    }
}
```

**Output** *(prints two lines, then a thrown exception):*
```
a.length = 4
a[1] = 0
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 4 out of bounds for length 4
```

**2. The jagged sum**

The sum is `1 + 2 + 3 + 4 + 5 = 15`. The nested for-each visits each row at its own length, so the rows' different sizes don't matter.

`m[0][2]` throws `Index 2 out of bounds for length 2`, because row `0` has only two slots.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[][] m = { {1, 2}, {3, 4, 5} };
        int sum = 0;
        for (int[] row : m) {
            for (int x : row) {
                sum += x;
            }
        }
        println("sum = " + sum);
    }
}
```

**Output:**
```
sum = 15
```

**3. Printing in reverse**

A for-each always walks forward, so use the classic `for` with an index. Start at the last index, `v.length - 1`, and count down to `0`:

```java run
import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] v = {1, 2, 3, 4};
        for (int i = v.length - 1; i >= 0; i--) {
            print(v[i] + " ");
        }
        println();
    }
}
```

**Output:**
```
4 3 2 1
```

</details>

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 10.3 "Array Creation" and Section 10.6 "Array Initializers" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html#jls-10.6" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html#jls-10.6</a>
2. *The Java Language Specification, Java SE 25*, Section 4.12.5 "Initial Values of Variables" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.12.5" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.12.5</a>
3. *The Java Virtual Machine Specification, Java SE 25*, Section 2.7 "Representation of Objects" ("does not mandate any particular internal structure for objects") — <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.7" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.7</a>
4. Java SE 25 API, `java.util.Arrays` (`toString`, `equals`, `copyOf`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html</a>
5. Java SE 25 API, `java.lang.Object.toString` ("`getClass().getName() + '@' + Integer.toHexString(hashCode())`") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#toString()" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#toString()</a>
6. *The Java Language Specification, Java SE 25*, Section 10.4 "Array Access" ("All array accesses are checked at run time") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html#jls-10.4" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html#jls-10.4</a>
7. *The Java Language Specification, Java SE 25*, Section 14.14.2 "The enhanced `for` statement" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.14.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.14.2</a>
8. *The Java Language Specification, Java SE 25*, Section 10.7 "Array Members" ("The `public final` field `length`") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html#jls-10.7" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html#jls-10.7</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. For `int[] a = new int[4];` then `a[0] = 5; a[3] = 9;`, predict `a.length`, `a[1]`, and what `a[4]` does.
2. Predict the output of summing `{ {1,2}, {3,4,5} }` with nested for-each, and what `m[0][2]` would do.
3. Write a loop that reverses the *printing* of `{1, 2, 3, 4}` (last to first). Which loop shape do you need, and what is the starting index?

</div>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
