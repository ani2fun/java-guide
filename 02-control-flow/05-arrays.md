---
title: Arrays
summary: An array is a fixed-size block of same-typed slots, indexed from 0 to length-1. Its size is set at creation and never changes, and an out-of-range index throws at run time, not compile time. Covers creation and defaults, indexing, iteration, multidimensional and jagged arrays, and why a fixed array isn't a growable list. Every behavior is shown with verified output.
prereqs: []
---

# Arrays — A Fixed Block of Slots

So far, each variable has held one value. An **array** holds *many* values of the **same type** in a single block of fixed size: `scores[0]`, `scores[1]`, and so on. You reach each value by its **index**, an integer that counts from zero.

Two properties define an array, and they cause every array bug:

- Its **size is set when you create it and never changes**.
- Its indices run from `0` to `length - 1`. If you go outside that range, the program fails at *run time*, because the compiler can't know the index in advance.

Arrays are the foundation: raw, fast and fixed. The growable collections in [The Collections Framework](/synapse/programming-languages/java/core-libraries/the-collections-framework) are built on top of this idea.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- An **array** holds many values of the **same type** in one fixed-size block. You reach each one by an integer **index** that starts at zero.
- Its **size is set at creation and never changes**.
- Indices run from `0` to `length - 1`. If you go outside that range, the program fails at **run time**.

</div>

This lesson uses the [loops](/synapse/programming-languages/java/control-flow/loops) that go through an array, and the [accumulation patterns](/synapse/programming-languages/java/control-flow/loop-control-and-patterns) that summarize one. Every output below came from compiling and running the code.

**You'll be able to:** create an array with `new` or a literal, and predict the default in each slot you did not fill; predict which index throws `ArrayIndexOutOfBoundsException`, and write the last index as `a.length - 1`; pick the classic or the enhanced `for` for a job, and walk an array backwards; walk a jagged 2D array using each row's own length; print, compare and grow an array with `Arrays.toString`, `Arrays.equals` and `Arrays.copyOf`.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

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

- `new int[n]` makes an array with `n` slots, each set to a **default** value (`0` for `int`).
- An array **literal**, `{…}`, makes an array that's already filled.

Either way, `.length` gives you the number of slots, whether or not you've assigned them.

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

**Analysis.** `new int[3]` reserved three `int` slots, all `0`. We set two of them. We never touched `scores[2]`, so it printed its default, `0`.

The literal filled `primes` from the start. `scores.length` is `3`, and `primes.length` is `4`. The diagram shows the shape: `primes` is one block of four numbered slots.

You've used an array since your very first program. `main(String[] args)` receives one, which holds the words that you type after `java Main`. The Run button doesn't type any, so here it's empty:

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

An array is one object that holds `length` slots of its type, numbered from `0`. `new T[n]` fills every slot with the type's default <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.12.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.12.5">[2]</abbr></a>, while a literal fills it with what you wrote. The specification doesn't say how the slots must sit in memory, so that's up to the JVM <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Virtual Machine Specification, Java SE 25, Section 2.7">[3]</abbr></a>.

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

A `String[]` slot starts as **`null`**, which means "no object yet". [References, Equality & the Object Model](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model) covers `null` in full.

**See it in action.** The size is fixed at creation. `.length` is a property of the array, and you can't change it. (You'll run into that limit yourself in [Section 5](#5-arrays-are-not-growable-lists).)

For now, the point is that every slot exists from the start. An unassigned `int` slot is `0`, not "empty" or "undefined".

**Watch out: a literal assigned later.** The `{…}` shorthand works only in a declaration <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html#jls-10.6" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 10.6">[1]</abbr></a>. If you declare the array first and assign the braces later, javac can't parse the line (read it as valid Java):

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

To fix it, name the type in front of the braces. With `a = new int[] {1, 2, 3};`, the program compiles and prints `3`. But don't give a size as well. javac rejects `new int[3] {1, 2, 3}` with `array creation with both dimension expression and initialization is illegal`.

**Seeing an array.** If you pass an array to `println`, it doesn't print the values. It prints a type code and a number:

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

`[I` is Java's name for "array of `int`". The hex digits come from the object's hash code, a number that Java computes for the object <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#toString()" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.Object.toString">[5]</abbr></a>. To see the contents, add `import java.util.Arrays;` and pass the array to `Arrays.toString` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Arrays">[4]</abbr></a>:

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

The first loop assigned to a copy, as in [Loops](/synapse/programming-languages/java/control-flow/loops), so the array printed unchanged. The second loop wrote through the index, so every slot became `0`. [Section 3](#3-iterating-an-array) comes back to that choice.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Choose the form by what you know:

- If you have the values up front, use a literal.
- If you'll fill the slots later, use `new T[n]`, and rely on the `0`/`false`/`null` defaults until you do.

To print an array, use `Arrays.toString`.

The cost of the defaults is that a slot you *forgot* to fill is `0`, with no error to warn you. So a half-filled array looks like one full of `0`s.

</div>

---

## 2. Indexing: reading and writing slots

`array[i]` is the slot at index `i`. You can read it in an expression, or assign to it to change that slot. Indices start at `0`, so an array of length 3 has the valid indices `0`, `1` and `2`.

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

**Analysis.** `a[1] = 99` overwrote the middle slot, and left `a[0]` and `a[2]` alone. Reading and writing both use the same `a[i]` notation. On the left of `=`, it names the slot to change. Anywhere else, it gives you the slot's value.

Java checks every array access at run time <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html#jls-10.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 10.4">[6]</abbr></a>. If an index is below `0`, or is `length` or above, Java refuses it with an exception. So you can never read or write past the ends of an array.

**See it in action.** If the index is past the end (or below `0`), the program throws an exception. That happens at run time, because nobody knows the index until then:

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

`a` has length `3`, so the valid indices are `0`, `1` and `2`, and `a[3]` is one past the end. The compiler accepted the code, because the index could have come from anywhere. The JVM caught the problem when the line ran.

The message names both the bad index and the length. `a[-1]` fails the same way, with `Index -1 out of bounds for length 3`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Index from `0` to `length - 1`. The last element is `a[a.length - 1]`, never `a[a.length]`.

The cost of run-time checking is that you find an out-of-range index late: only when that line runs, often with real data. So when the index comes from a calculation or from input, check it against `length` before you use it.

</div>

---

## 3. Iterating an array

You can go through an array with either of two loops:

- The classic `for` gives you the **index**, so you can read `a[i]`, compare neighbours, or write back.
- The enhanced `for` gives you each **value** directly. Use it when you'd ignore the index anyway.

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

**Analysis.** The first loop took `i` from `0` to `nums.length - 1`, and printed each index next to `nums[i]`. The second loop visited the values `5, 10, 15` with no index at all.

Notice that the test is `i < nums.length`, not a hard-coded `3`. When you tie the boundary to the array, it stays correct even if you edit the code to use an array of a different size.

On each pass, the classic `for` reads `nums[i]`, using the index that it controls. The enhanced `for` goes through `0..length-1` for you and gives you each value <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.14.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.14.2">[7]</abbr></a>. That value is a copy, as [Loops](/synapse/programming-languages/java/control-flow/loops) showed. Both loops visit the same elements, but they reach them in different ways.

**See it in action.** The choice is about more than style, because only the indexed `for` can write back. You saw this in the `Arrays.toString` run in [Section 1](#1-creating-arrays). `for (int n : nums) n = 0;` left `[5, 10, 15]`, while the indexed loop gave `[0, 0, 0]`.

You also need the index to walk backwards. Start at the last index, `length - 1`, and stop after `0`: `for (int i = a.length - 1; i >= 0; i--)`. Two mistakes are easy to make:

- If you start at `a.length`, it throws an exception at once.
- If you stop at `i > 0`, you skip the first element.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use the enhanced `for` when you only read each value. Use the classic `for` when you need the index: to change a slot, to walk backwards, or to compare an element with its neighbour.

Each choice has a cost:

- If you use the index when you don't need it, you bring back the off-by-one risk that the enhanced `for` removes.
- If you use the enhanced `for` when you *do* need the index, you can't write back.

</div>

---

## 4. Multidimensional and jagged arrays

An array's elements can themselves be arrays. `int[][]` means "an array of `int` arrays". It's a grid, and you reach each element as `grid[row][col]`. To go through it, you need [nested loops](/synapse/programming-languages/java/control-flow/loop-control-and-patterns).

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

**Analysis.** The first three lines come from the grid's shape and contents:

- `grid.length` is the number of **rows** (`2`).
- Each row is itself an array, so `grid[0].length` is the length of that row (`3`).
- `grid[1][2]` is the element at row 1, column 2 (`6`).

The nested for-each went through every row, and then through every cell in that row. The cells add up to `21`.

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

A 2D array is a one-dimensional array whose elements are other arrays. Nothing forces those inner arrays to have the same length. A **jagged** array, where the rows differ in size, is perfectly legal.

**See it in action.** So the bounds of one row tell you nothing about another row. If you assume a rectangle, the program throws an exception:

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

Row `0` has four elements, but row `1` has only one, so `jagged[1][1]` is out of bounds for *that* row. Each row has its own `length`, so there's no single "column count" that you can trust.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Treat a 2D array as rows that each have their own `length`. When you loop, use `grid[i].length` for each row, not one shared width. When you want a rectangle, use `new int[rows][cols]`.

If you assume that every row has the same length, the cost is exactly this per-row `ArrayIndexOutOfBoundsException`. It shows up only when you index a short row past its end.

</div>

---

## 5. Arrays are not growable lists

Now we come back to the limit that defines an array: its `length` is fixed forever at creation. You can't append, insert or remove. There's no `add`, and no `length = …`.

To "grow" an array, you create a bigger one and copy the values across. [The Collections Framework](/synapse/programming-languages/java/core-libraries/the-collections-framework) replaces exactly that rigidity with `List`s that can grow.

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

**Analysis.** `a.length()`, with parentheses as if it were a method, doesn't compile. An array's `length` is a **field** (a value stored in the array), so you write `a.length` with no parentheses. (With a `String`, on the other hand, [`s.length()`](/synapse/programming-languages/java/first-steps/strings-the-basics) *is* a method.) The slip is a compile error, so you catch it right away.

`length` is a `final` field that's fixed when the array is created <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html#jls-10.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 10.7">[8]</abbr></a>. It isn't a method, and you can't reassign it. No operation changes an array's size, because Java created the array with exactly that many slots.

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

`a` is unchanged. Each time you "add" to a full array, you pay for a new array plus a copy of every element. That's O(N) work, which means that the cost grows with the number of elements.

**Watch out: `=` doesn't copy.** When you assign one array variable to another, the two share one array. Java doesn't make a second one:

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

`a` and `b` name the same array, so a change through `b` shows up through `a`. [References, Equality & the Object Model](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model) explains why. For a real copy, use `Arrays.copyOf(a, a.length)`.

The same sharing explains how `==` works on arrays. It asks "the same array?", not "the same contents?":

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

💡 **Key Point.** Use an array when the size is known and fixed. As soon as the collection needs to grow or shrink, use an `ArrayList`, which [The Collections Framework](/synapse/programming-languages/java/core-libraries/the-collections-framework) covers. Copy with `Arrays.copyOf` and compare with `Arrays.equals`, never with `=` or `==`.

If you force a problem that grows into an array, the cost is that you allocate and copy over and over. If you choose an array only when the size is truly fixed, you pay for that fixed size only once, when you pick it.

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
| `cannot find symbol` / `method length()` on an array | `length` is a field | `a.length`, without parentheses (`s.length()` is for a `String`) |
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

1. Start with `int[] a = new int[4];`, and then run `a[0] = 5; a[3] = 9;`. Predict `a.length` and `a[1]`, and what `a[4]` does.
2. Predict the output when you sum `{ {1,2}, {3,4,5} }` with a nested for-each. If that array is called `m`, what would `m[0][2]` do?
3. Write a loop that reverses the *printing* of `{1, 2, 3, 4}`, so that it goes from last to first. Which form of loop do you need, and what is the starting index?

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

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

The sum is `1 + 2 + 3 + 4 + 5 = 15`. The nested for-each visits each row at its own length, so it doesn't matter that the rows have different sizes.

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

A for-each always goes forward, so use the classic `for` with an index. Start at the last index, `v.length - 1`, and count down to `0`:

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

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
