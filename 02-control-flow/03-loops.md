---
title: Loops
summary: A loop repeats a block while a boolean condition holds. while tests first, so it may run zero times, and do-while tests after, so it runs at least once. The classic for packs init, test and update into one line, and the enhanced for (for-each) walks elements without an index. Covers off-by-one boundaries, loop-variable scope and the for-each "copy" surprise, all with verified output.
prereqs: []
---

# Loops — Repeating Work

Computers are great at doing the same thing over and over. A **loop** is how you ask for that: it repeats a block of code while a `boolean` condition stays true.

Java gives you four kinds of loop. They differ only in *when* they check the condition and *what* drives the repetition:

- `while` checks before each pass.
- `do-while` checks after each pass.
- The classic `for` puts a counter's setup, test and step on one line.
- The enhanced `for` goes through a collection of values directly.

Once you've mastered the counter and the boundary (the point where the loop stops), every loop you'll meet is a variation on these.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- A **loop** repeats a block while a `boolean` condition stays true.
- Java's four kinds of loop differ only in *when* they check the condition and *what* drives the repetition.
- Once you've mastered the **counter and the boundary**, every loop is a variation on these.

</div>

This lesson builds on [boolean conditions](/synapse/programming-languages/java/control-flow/booleans-and-logic). The same `<`, `==` and `&&` that drive an `if` also drive a loop. Every output below came from compiling and running the code.

**You'll be able to:** predict how many times a `while`, `do-while` or `for` loop runs, from its start value and its boundary; rewrite a counting `while` as a `for`, and name where the `for` variable stops existing; find why a loop never ends, or runs its body when it should not; walk every element with the enhanced `for`, and explain why assigning to its variable changes nothing; explain why a `double` counter from `0.0` to `1.0` in steps of `0.1` runs 11 times, and count with an `int` instead.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [`while`: test before each pass](#1-while-test-before-each-pass)
2. [`do-while`: test after each pass](#2-do-while-test-after-each-pass)
3. [The classic `for`](#3-the-classic-for)
4. [The enhanced `for` (for-each)](#4-the-enhanced-for-for-each)
5. [Mental-model summary](#5-mental-model-summary)
6. [Gotcha checklist](#6-gotcha-checklist)
7. [Check yourself](#-check-yourself)
8. [Sources](#-sources)

---

## 1. `while`: test before each pass

A `while` loop checks its condition. If the condition is `true`, the loop runs the body and then checks again. It carries on like this until the condition becomes `false` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.12" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.12">[1]</abbr></a>. Something in the body has to move toward that end, or the loop never stops.

```java run
import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int i = 0;
        while (i < 5) {
            print(i + " ");
            i++;
        }
        println();
    }
}
```

**Output:**
```
0 1 2 3 4 
```

**Analysis.** `i` starts at `0`. The loop printed `0`, added one to `i`, checked `1 < 5` (true), and carried on that way until it had printed `0 1 2 3 4`. When `i` reached `5`, the test `5 < 5` was `false`, so the loop stopped *before* printing `5`. The `i++` is what moved the counter toward the exit.

`while (cond)` evaluates `cond` *before* each pass, and the body runs only if it's true. If the body never changes anything that `cond` depends on, the condition stays true forever. That's an **infinite loop**.

**Watch out: the missing update.** If you leave out the `i++`, nothing ever makes `i < 3` false:

```java run
// expects-hang: the body never changes i, so i < 3 stays true forever
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int i = 0;
        int total = 0;
        println("before the loop");
        while (i < 3) {
            total += i;
        }
        println("after the loop: " + total);
    }
}
```

**Output** *(prints one line, then runs until it is stopped; the sandbox stops it at its time limit):*
```
before the loop
```

There's no error message. The program keeps running, and `after the loop` never prints. To stop a runaway program in a terminal, press Ctrl+C.

**See it in action.** The boundary is where loops go wrong. If you change `<` to `<=`, the loop runs one extra time:

```java run
import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int i = 0;
        while (i <= 5) {
            print(i + " ");
            i++;
        }
        println();
    }
}
```

**Output:**
```
0 1 2 3 4 5 
```

With `<=`, the same loop prints `0` through `5`. That's six numbers, not five. To count five things starting at zero, write `i < 5` (indices `0..4`). `i <= 5` is an **off-by-one** error: it runs one pass too many.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Write the condition so that the body moves toward making it false, and choose the boundary deliberately: `i < n` counts `n` times from `0`.

The cost of a careless boundary is an off-by-one: one pass too many or too few. The cost of forgetting the update *entirely* is an infinite loop. You get no wrong output and no error, only a program that never returns.

</div>

---

## 2. `do-while`: test after each pass

A `do-while` runs the body **first**, and then checks the condition <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.13" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.13">[2]</abbr></a>. So the body always runs at least once, even when the condition is false from the start.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int n = 10;
        while (n < 5) { println("while body"); n++; }
        println("while done");

        int m = 10;
        do { println("do body"); m++; } while (m < 5);
        println("do done");
    }
}
```

**Output:**
```
while done
do body
do done
```

**Analysis.** Both loops start with their variable at `10`, and their condition, `< 5`, is already false.

- The `while` checked first, found that `10 < 5` was false, and ran its body **zero** times. So `while body` never printed.
- The `do-while` ran its body **once** before it checked, so `do body` printed. Then `11 < 5` was false, and it stopped.

Notice the `;` after `while (m < 5)`. A `do-while` must end with one. If you leave it out, javac reports `';' expected`.

The only difference is the order of the test and the body:

- `while` tests and then runs the body, so it makes zero or more passes.
- `do-while` runs the body and then tests, so it makes one or more passes.

**See it in action.** If you declare a variable *inside* the `do` body, it ends at the body's closing brace. The condition comes after that brace, so it can't see the variable:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        do {
            int tries = 1;
            println("try " + tries);
        } while (tries < 3);
    }
}
```

**Compiler error:**
```
Main.java:8: error: cannot find symbol
        } while (tries < 3);
                 ^
  symbol:   variable tries
  location: class Main
1 error
```

A variable lives from its declaration to the end of the block that holds it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 6.3">[5]</abbr></a>. If you declare `tries` before the `do`, the condition can read it.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `do-while` only when the body *must* run once before any test makes sense. One example is a prompt for input that you then validate.

The cost of using it out of habit is a body that runs even when it shouldn't. `while` (or `for`) is the right default, because most loops should be able to run zero times.

</div>

---

## 3. The classic `for`

A counting loop has three moving parts: a starting value, a condition for carrying on, and a step. The `for` loop puts all three on one line: `for (init; test; update)` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.14.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.14.1">[3]</abbr></a>. It's the same logic as the `while` in [Section 1](#1-while-test-before-each-pass), gathered in one place.

```java run
import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        for (int i = 1; i <= 5; i++) {
            print(i + " ");
        }
        println();
    }
}
```

**Output:**
```
1 2 3 4 5 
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
  I["init: int i = 1"] --> T{"test: i &lt;= 5 ?"}
  T -->|"true"| B["body: print i"]
  B --> U["update: i++"]
  U --> T
  T -->|"false"| E["done"]
```

**Analysis.** `int i = 1` ran once, at the start. Then the cycle began: test `i <= 5`, run the body if it's true, do `i++`, and test again. This time the boundary is `<= 5` *because* the count starts at `1`, so the loop prints `1 2 3 4 5`. The init, test and update sit side by side, so you can see at a glance what the loop does.

The first and last parts can each hold more than one thing, separated by commas. The test in the middle is always a single condition. Here, two counters move toward each other:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        for (int i = 0, j = 5; i < j; i++, j--) {
            println(i + " " + j);
        }
    }
}
```

**Output:**
```
0 5
1 4
2 3
```

After the third pass, `i` is `3` and `j` is `2`, so `i < j` fails.

Each part is also optional. `for (;;)` has no test at all, so it runs until something inside it leaves the loop. [Loop Control & Patterns](/synapse/programming-languages/java/control-flow/loop-control-and-patterns) shows how.

The `init` runs once. After that, the loop repeats `test`, `body` and `update` until `test` is false. A variable that you declare in `init` lives **only inside the loop**. Its scope (the part of the program that can use it) is the `for` and its body, and nothing after that <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 6.3">[5]</abbr></a>.

**See it in action.** If you use the loop variable after the loop, the compiler can't find it:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        for (int i = 0; i < 3; i++) {
            println(i);
        }
        println(i);
    }
}
```

**Compiler error:**
```
Main.java:8: error: cannot find symbol
        println(i);
                ^
  symbol:   variable i
  location: class Main
1 error
```

`i` exists only within the `for`. After the closing brace it's gone, so using it is a compile error. If you need the final value afterward, declare the variable *before* the loop:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int i;
        for (i = 0; i < 3; i++) {
            println(i);
        }
        println("after: " + i);
    }
}
```

**Output:**
```
0
1
2
after: 3
```

The last value is `3`, not `2`. The loop stops only when the test fails, and that happens at `3`.

**Watch out: a stray semicolon.** As with `if` in [Conditionals](/synapse/programming-languages/java/control-flow/conditionals), a `;` right after the header becomes the whole body:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        for (int i = 0; i < 3; i++); {
            println("hi");
        }
    }
}
```

**Output:**
```
hi
```

The loop ran three times with an empty body. Then the block after it ran once, on its own. (A `while (i < 3);` is even worse. Its empty body never changes `i`, so it never ends.)

**Watch out: a `double` counter.** A counter that goes up in steps of `0.1` has the same rounding problem that you saw in [Numbers & Arithmetic](/synapse/programming-languages/java/first-steps/numbers-and-arithmetic):

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int passes = 0;
        for (double x = 0.0; x < 1.0; x += 0.1) {
            passes++;
        }
        println(passes);
    }
}
```

**Output:**
```
11
```

Ten steps of `0.1` should reach `1.0`. But the sum ends up slightly below it, at `0.9999999999999999`, so `x < 1.0` passes an eleventh time. Count with an `int` instead, and compute the `double` from it:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int passes = 0;
        for (int tenths = 0; tenths < 10; tenths++) {
            double x = tenths / 10.0;
            passes++;
        }
        println(passes);
    }
}
```

**Output:**
```
10
```

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use a `for` when you know up front how the counting works, such as a fixed range and a step. Declare its variable in the `for`, so that it exists only inside the loop. Count with an `int`, never a `double`.

The cost is that the counter disappears when the loop ends. The payoff is that you can't read a leftover loop counter later by accident, and two loops side by side can both use `i` without clashing.

</div>

---

## 4. The enhanced `for` (for-each)

When you want *each element* of a collection, use the enhanced `for` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.14.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.14.2">[4]</abbr></a>. Read `for (T x : items)` as "for each `x` in `items`". It gives you the elements one at a time, with no counter or index to manage.

Here we loop over an **array**, a fixed list of values. [Arrays](/synapse/programming-languages/java/control-flow/arrays) covers them fully. For now, read `int[] nums = {2, 4, 6}` as "a list of numbers".

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] nums = {2, 4, 6};
        int sum = 0;
        for (int n : nums) {
            sum += n;
        }
        println(sum);
    }
}
```

**Output:**
```
12
```

**Analysis.** The loop ran once per element. `n` was `2`, then `4`, then `6`, and the body added each one to `sum` (`0 → 2 → 6 → 12`).

There's no index and no boundary to get wrong. The loop visits every element exactly once, and then stops. It's the safest loop when "every element, in order" is all you need.

**Watch out: a `String` isn't a list here.** A `String` holds characters, but the enhanced `for` can't go through them directly. It accepts only an array or an `Iterable`, the type behind Java's collections:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String word = "abc";
        for (char c : word) {
            println(c);
        }
    }
}
```

**Compiler error:**
```
Main.java:6: error: for-each not applicable to expression type
        for (char c : word) {
                      ^
  required: array or java.lang.Iterable
  found:    String
1 error
```

`word.toCharArray()` gives you the characters as an array, and the loop accepts that:

```java run
import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String word = "abc";
        for (char c : word.toCharArray()) {
            print(c + "-");
        }
        println();
    }
}
```

**Output:**
```
a-b-c-
```

On each pass, the loop copies the next element into the loop variable <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.14.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.14.2">[4]</abbr></a>. That variable is a **copy** of the element, not the slot it came from. So when you assign to it, you change the copy, never the array.

**See it in action.** If you try to change the elements through the loop variable, nothing happens:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] nums = {1, 2, 3};
        for (int n : nums) {
            n = n * 10;   // changes the copy, not the array
        }
        int sum = 0;
        for (int n : nums) {
            sum += n;
        }
        println(sum);
    }
}
```

**Output:**
```
6
```

The first loop "multiplied each element by 10", yet the second loop adds up to `6` (`1 + 2 + 3`), not `60`. That proves the array never changed. On each pass, `n = n * 10` updated a copy that was then thrown away.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use the enhanced `for` whenever you need each element and nothing more. It removes the index, and the off-by-one bugs go with it.

The cost is exactly what it hides:

- You get no index, so you can't say "the 3rd element" or compare neighbours.
- You can't write *back* into the array through the loop variable.

When you need the position, or want to change elements in place, use the classic `for` with `nums[i]`.

</div>

---

## 5. Mental-model summary

| Principle | Consequence |
|---|---|
| `while` tests before the body | It can run zero times; the body must advance toward the exit, or it loops forever |
| `do-while` tests after the body | It always runs at least once; its condition cannot see variables declared in the body |
| `for` bundles init/test/update; its variable is loop-scoped | Tidy counting in one line; the counter doesn't exist after the loop |
| The boundary (`<` vs `<=`) sets the count | `i < n` from `0` runs `n` times; `<=` is the classic off-by-one |
| A `;` after a loop header is the whole body | The block after it runs once, after the loop; `while (…);` can hang |
| A `double` counter drifts | Count with an `int`; compute the `double` from it |
| The enhanced `for` gives each element as a copy | No index, and assigning to the loop variable doesn't change the array; a `String` needs `toCharArray()` |

## 6. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| The loop runs one time too many or too few | off-by-one at the boundary | `i < n` from `0` counts `n` times |
| The program hangs and prints nothing more | an infinite loop: the body never changes what the condition depends on | make the body advance the counter; stop the program with Ctrl+C |
| A loop body runs once, whatever the condition | a `;` straight after `for ( … )` | delete the `;` |
| `cannot find symbol` using the counter after the loop | a `for`-declared variable is scoped to the loop | declare it before the loop |
| `cannot find symbol` in a `do-while` condition | the variable was declared inside the `do` body | declare it before the `do` |
| `';' expected` after `while ( … )` | a `do-while` is missing its closing `;` | `} while (cond);` |
| A body that should sometimes be skipped always runs once | you used `do-while` | switch to `while` or `for`, so zero passes is possible |
| A `double` loop runs one extra time | the counter drifted below the limit | count with an `int` |
| `for-each not applicable to expression type` | a `String` (or a number) after the `:` | loop over `word.toCharArray()` |
| Modifying elements in a for-each has no effect | the loop variable is a copy | the classic `for` with `nums[i]` |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "What does it print?", "input": "int i = 1;\nwhile (i < 20) {\n    i *= 3;\n}\nSystem.out.println(i);", "lang": "java", "options": ["9", "27", "81"], "answer": "27"}
```

```quiz
{"prompt": "What happens?", "input": "for (int i = 0; i < 3; i++) {\n}\nSystem.out.println(i);", "lang": "java", "options": ["It prints 3", "It prints 2", "It does not compile: cannot find symbol i"], "answer": "It does not compile: cannot find symbol i"}
```

```quiz
{"prompt": "How many times does hi print?", "input": "for (int i = 0; i < 3; i++); {\n    System.out.println(\"hi\");\n}", "lang": "java", "options": ["Once", "Three times", "Never"], "answer": "Once"}
```

```quiz
{"prompt": "After this loop, the same array is summed. What is the sum?", "input": "int[] nums = {1, 2, 3};\nfor (int n : nums) {\n    n = 0;\n}", "lang": "java", "options": ["0", "6", "It does not compile"], "answer": "6"}
```

```quiz
{"prompt": "What is passes afterwards?", "input": "int passes = 0;\nfor (double x = 0.0; x < 1.0; x += 0.1) {\n    passes++;\n}", "lang": "java", "options": ["10", "11", "The loop never ends"], "answer": "11"}
```

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 14.12 "The `while` Statement" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.12" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.12</a>
2. *The Java Language Specification, Java SE 25*, Section 14.13 "The `do` Statement" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.13" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.13</a>
3. *The Java Language Specification, Java SE 25*, Section 14.14.1 "The basic `for` Statement" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.14.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.14.1</a>
4. *The Java Language Specification, Java SE 25*, Section 14.14.2 "The enhanced `for` statement" (an array, or an `Iterable`) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.14.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.14.2</a>
5. *The Java Language Specification, Java SE 25*, Section 6.3 "Scope of a Declaration" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.3</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Predict the exact output of `for (int i = 10; i > 0; i -= 2) System.out.print(i + " ");`. How many numbers does it print, and which ones?
2. Predict how many times each loop body runs when the variable starts at `3` and the condition is `< 3`. Do it for a `while`, then for a `do-while`.
3. Rewrite the [Section 1](#1-while-test-before-each-pass) `while` (which prints `0 1 2 3 4`) as a `for` loop, and confirm that it prints the same line.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. The countdown by 2**

It prints five numbers: `10 8 6 4 2`. After `2`, `i` becomes `0`. The test `0 > 0` fails, so `0` never prints.

```java run
import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        for (int i = 10; i > 0; i -= 2) print(i + " ");
        println();
    }
}
```

**Output:**
```
10 8 6 4 2
```

**2. Starting at 3 with the condition `< 3`**

| Loop | Body runs | Why |
|---|---|---|
| `while` | **0** times | It tests *before* each pass, and `3 < 3` is already `false`. |
| `do-while` | **1** time | It runs the body first and tests *after*. |

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int runs = 0;
        int i = 3;
        while (i < 3) {
            runs++;
            i++;
        }
        println("while runs:    " + runs);

        runs = 0;
        i = 3;
        do {
            runs++;
            i++;
        } while (i < 3);
        println("do-while runs: " + runs);
    }
}
```

**Output:**
```
while runs:    0
do-while runs: 1
```

**3. The Section 1 `while` as a `for`**

The three parts of the `while` (start, test and step) move into the `for` header:

```java run
import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        for (int i = 0; i < 5; i++) {
            print(i + " ");
        }
        println();
    }
}
```

**Output:**
```
0 1 2 3 4
```

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
