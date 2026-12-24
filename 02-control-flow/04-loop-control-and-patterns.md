---
title: Loop Control & Patterns
summary: break leaves a loop early, continue skips to the next pass, and a labeled break escapes nested loops. Each one affects only the innermost loop unless you name another. Also covers the accumulation idioms most loops are built from (running sum, count, max) and the trap of seeding an accumulator wrong. Every behavior is shown with verified output.
prereqs: []
---

# Loop Control & Patterns — Steering the Repetition

A plain loop runs its body from start to finish on every pass. Real loops need to *steer*. They stop as soon as they've found what they're looking for, skip the passes that don't apply, or leave a nested search entirely.

Java gives you three controls:

- `break` leaves the loop now.
- `continue` skips to the next pass.
- A **labeled** `break` or `continue` acts on an *outer* loop.

One rule governs all of them: each one affects only the **innermost** loop, unless you name another. This lesson also covers a few **accumulation patterns**, which build up a result pass by pass. Almost every loop turns out to be one of them: sum, count, max, or "found it?".

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- Real loops need to **steer**. `break` leaves now, `continue` skips to the next pass, and a **labeled** `break` leaves an *outer* loop.
- Each control affects only the **innermost** loop, unless you name another.
- Most loops follow one of a few **accumulation patterns**: sum, count, max, or "found it?".

</div>

This lesson builds on [loops](/synapse/programming-languages/java/control-flow/loops) and on the [boolean conditions](/synapse/programming-languages/java/control-flow/booleans-and-logic) that control them. Every output below came from compiling and running the code.

**You'll be able to:** predict what a loop prints when `break` or `continue` runs inside it, with nested loops and a `switch` included; leave or skip an outer loop with a labeled `break` or `continue`; place a `while` loop's update so that a `continue` cannot skip it; write sum, count, max, min and found-it loops, each seeded with the right starting value; compute an average with a fraction, and guard it against empty input.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [`break`: leave the loop now](#1-break-leave-the-loop-now)
2. [`continue`: skip to the next pass](#2-continue-skip-to-the-next-pass)
3. [Labeled `break` and `continue`: nested loops](#3-labeled-break-and-continue-nested-loops)
4. [Accumulation patterns](#4-accumulation-patterns)
5. [Mental-model summary](#5-mental-model-summary)
6. [Gotcha checklist](#6-gotcha-checklist)
7. [Check yourself](#-check-yourself)
8. [Sources](#-sources)

---

## 1. `break`: leave the loop now

`break` stops a loop immediately and jumps to the code after it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.15" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.15">[1]</abbr></a>. That's how you write a search: look until you find a match, and then stop, because there's no point carrying on.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int found = -1;
        for (int i = 21; i < 100; i++) {
            if (i % 7 == 0) {
                found = i;
                break;
            }
        }
        println(found);
    }
}
```

**Output:**
```
21
```

**Analysis.** The loop checked `21` first. `21 % 7 == 0` is true, so it stored `21` in `found`. Then `break` ended the loop right there, so it never tested `22`, `23` or any later number. `break` turns "look at everything" into "look until you find it".

`found` starts at `-1`, a value that the search can never produce. If the loop ends without a match, `-1` tells you so. A value that you use this way, to mean "nothing", is called a **sentinel**.

A statement right after `break`, in the same block, can never run, so javac rejects it with `unreachable statement` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.22" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.22">[5]</abbr></a>. A `break` outside any loop or `switch` fails too, with `break outside switch or loop`.

A loop inside another loop is called a **nested loop**. The inner loop runs all of its passes for *each* pass of the outer one:

```java run
import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        for (int i = 1; i <= 2; i++) {
            for (int j = 1; j <= 3; j++) {
                print(i + "," + j + "  ");
            }
            println();
        }
    }
}
```

**Output:**
```
1,1  1,2  1,3  
2,1  2,2  2,3  
```

Two outer passes times three inner passes makes six pairs. The `println` after the inner loop ends each row.

`break` leaves the **innermost** loop or `switch` that contains it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.15" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.15">[1]</abbr></a>. It doesn't leave the method, and in nested loops it doesn't leave the outer loop.

**See it in action.** If you put a `break` in an inner loop, the outer loop carries on:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        for (int i = 1; i <= 3; i++) {
            for (int j = 1; j <= 3; j++) {
                if (j == 2) break;
                println(i + "," + j);
            }
        }
    }
}
```

**Output:**
```
1,1
2,1
3,1
```

For each `i`, the inner loop printed `j = 1`, and then reached the `break` at `j == 2`. But that `break` ended only the *inner* loop. The outer loop moved on to the next `i` and started a fresh inner loop, three times in all. So `break` stopped the inner search, not the whole thing.

**Watch out: `break` inside a `switch`.** A colon-style `switch` from [Conditionals](/synapse/programming-languages/java/control-flow/conditionals) uses `break` to end each case. Inside a loop, that `break` leaves the `switch`, not the loop:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        for (int i = 1; i <= 4; i++) {
            switch (i) {
                case 2: println("found 2"); break;
                default: println("checked " + i);
            }
        }
    }
}
```

**Output:**
```
checked 1
found 2
checked 3
checked 4
```

The search found `2` and kept going. The `break` belonged to the `switch`, so it had no effect on the loop. To leave the loop from there, you need a labeled `break`, which comes up in [Section 3](#3-labeled-break-and-continue-nested-loops).

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `break` to stop a search as soon as its job is done. Remember that it leaves only the innermost loop or `switch`.

That limit has a cost. If you want a `break` to abandon a *nested* search, it stops only the inner loop, and the outer one carries on with no warning. The labeled `break` in [Section 3](#3-labeled-break-and-continue-nested-loops) fixes exactly that.

</div>

---

## 2. `continue`: skip to the next pass

`continue` abandons the *rest of the current pass* and jumps straight to the loop's next step, the update and test <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.16" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.16">[2]</abbr></a>. That's how you filter. You skip the elements that don't qualify, and keep looping for the ones that do.

```java run
import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        for (int i = 0; i < 5; i++) {
            if (i == 2) continue;
            print(i + " ");
        }
        println();
    }
}
```

**Output:**
```
0 1 3 4 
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
  T{"loop test"} -->|"false"| EXIT["after the loop"]
  T -->|"true"| BODY["body runs"]
  BODY --> C{"continue?"}
  C -->|"yes"| UPD["update, then test again"]
  C -->|"no"| K{"break?"}
  K -->|"yes"| EXIT
  K -->|"no"| REST["rest of body"]
  REST --> UPD
  UPD --> T
```

**Analysis.** When `i` was `2`, `continue` skipped the `print` and went to the next pass. So `2` is missing, but the loop did **not** stop. It went on to print `3` and `4`.

The diagram shows why. `continue` goes back to the update and test, while `break` leaves the loop entirely.

`continue` jumps over everything *below* it in the body, and goes on to the loop's update and test. So the position of the update matters:

- In a `for`, the update (`i++`) still runs, so the loop always moves forward.
- In a `while`, the update is part of the body. If a `continue` comes *before* it, the `continue` skips it.

**See it in action.** All that `continue` does is skip the rest of the body. The lines after it run only on passes that don't `continue`:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        for (int i = 0; i < 4; i++) {
            println("checking " + i);
            if (i % 2 == 0) continue;
            println("  " + i + " is odd");
        }
    }
}
```

**Output:**
```
checking 0
checking 1
  1 is odd
checking 2
checking 3
  3 is odd
```

`checking i` prints on every pass, because it's *above* the `continue`. `i is odd` prints only for odd `i`, because the `continue` skips it when `i` is even. The `continue` cut the body short without ending the loop.

**Watch out: `continue` in a `while`, above the update.** Here, the `i++` sits below the `continue`:

```java run
// expects-hang: continue skips the i++, so i stays 2 and the loop never ends
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int i = 0;
        while (i < 5) {
            if (i == 2) continue;
            println(i);
            i++;
        }
    }
}
```

**Output** *(prints two lines, then runs until it is stopped; the sandbox stops it at its time limit):*
```
0
1
```

At `i == 2`, `continue` jumped back to the test and skipped `i++`. So `i` stayed `2`, and the same `continue` ran again and again, forever. To fix it, move the update above the `continue`:

```java run
import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int i = 0;
        while (i < 5) {
            i++;
            if (i == 3) continue;
            print(i + " ");
        }
        println();
    }
}
```

**Output:**
```
1 2 4 5 
```

Now the counter goes up on every pass, so the loop skips `3` and still ends.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `continue` to skip the passes that don't apply. It keeps the body flat, so you don't have to wrap it all in an `if`.

The cost is that `for` and `while` behave differently here. A `for` always runs its update. But if the update in a `while` sits below a `continue`, the loop skips it and runs forever. So in a `while`, advance the counter *before* any `continue`.

</div>

---

## 3. Labeled `break` and `continue`: nested loops

Sometimes a `break` needs to leave more than the innermost loop. For that, give the outer loop a **label**, which is a name followed by `:` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.7">[3]</abbr></a>. Then write `break label`, which leaves the named loop and everything inside it.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        outer:
        for (int i = 1; i <= 3; i++) {
            for (int j = 1; j <= 3; j++) {
                if (i * j == 4) {
                    println("stop at " + i + "," + j);
                    break outer;
                }
                println(i + "," + j);
            }
        }
        println("done");
    }
}
```

**Output:**
```
1,1
1,2
1,3
2,1
stop at 2,2
done
```

**Analysis.** The loops ran until `i * j == 4` (at `i = 2, j = 2`). Then `break outer` left **both** loops at once, and execution jumped past the outer loop to `done`. A plain `break` there would have ended only the inner loop, and the outer one would have carried on to `i = 3`. The label is what made it abandon the whole nested search.

A label also fixes the `switch` trap from [Section 1](#1-break-leave-the-loop-now). Name the loop, and `break search` leaves it from inside the `switch`:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        search:
        for (int i = 1; i <= 4; i++) {
            switch (i) {
                case 2: println("found 2"); break search;
                default: println("checked " + i);
            }
        }
    }
}
```

**Output:**
```
checked 1
found 2
```

`continue` takes a label too. `continue rows` ends the current pass of the loop named `rows` and starts its next pass <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.16" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.16">[2]</abbr></a>. Here, each row prints only the pairs where `j` is not bigger than `i`:

```java run
import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        rows:
        for (int i = 1; i <= 3; i++) {
            for (int j = 1; j <= 3; j++) {
                if (j > i) continue rows;
                print(i + "," + j + "  ");
            }
        }
        println();
    }
}
```

**Output:**
```
1,1  2,1  2,2  3,1  3,2  3,3  
```

For `i = 1`, the pair `1,2` is the first one where `j` is bigger than `i`. So `continue rows` abandoned the inner loop and moved `i` on to `2`. A plain `continue` would have skipped only `1,2`, and then tried `1,3` for no reason.

A label names a statement. `break label` leaves *that* statement, and `continue label` starts that loop's next pass. The label must be on an **enclosing** statement, one that contains the `break` or `continue`, and a `continue` needs that statement to be a loop. You can't break to a label that isn't above you in the nesting.

**See it in action.** If you use a label that doesn't enclose the `break`, the code won't compile:

```java run
public class Main {
    public static void main(String[] args) {
        outer:
        for (int i = 0; i < 2; i++) {
            for (int j = 0; j < 2; j++) {
                break inner;
            }
        }
    }
}
```

**Compiler error:**
```
Main.java:6: error: undefined label: inner
                break inner;
                ^
1 error
```

No enclosing loop has the label `inner` (the only label is `outer`), so the compiler rejects it. Because the compiler checks labels, it catches a mistyped one right away.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use a labeled `break` or `continue` only when you need to leave or skip nested loops in one move. Name the label for what it leaves (`search:`, `rows:`).

The cost is that labels are rare enough to surprise the next reader. If you overuse them, you bring back the tangled "goto" control flow that structured loops were meant to replace. Java has no `goto` statement at all <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.7">[3]</abbr></a>.

So once that tool is available, prefer to move the nested search into its own [method](/synapse/programming-languages/java/control-flow/methods) and `return` from it.

</div>

---

## 4. Accumulation patterns

Most loops do one of a few jobs:

- build up a **sum**
- keep a **count**
- track a running **max** or **min**
- set a **flag** when something turns up

The structure is always the same. Before the loop, you give an **accumulator** (the variable that collects the result) its starting value. Then you update it on each pass.

```java run viz=array:data
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] data = {4, 8, 15, 16, 23, 42};
        int sum = 0, count = 0, max = Integer.MIN_VALUE;
        for (int x : data) {
            sum += x;
            count++;
            if (x > max) max = x;
        }
        println("sum=" + sum + " count=" + count + " max=" + max);
    }
}
```

**Output:**
```
sum=108 count=6 max=42
```

**Analysis.** One run through the data fills three accumulators:

- `sum` adds each value, and ends at `108`.
- `count` goes up by one per element, and ends at `6`.
- `max` keeps the largest value seen so far, and ends at `42`.

Each one starts at a value that's correct for "nothing seen yet". `sum` and `count` start at `0`. `max` starts at `Integer.MIN_VALUE`, the smallest `int` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html#MIN_VALUE" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.Integer.MIN_VALUE">[4]</abbr></a>, so no element can be smaller than it.

**An average** is `sum / count`. Both are `int`s, so the division truncates (drops the fraction), as [Numbers & Arithmetic](/synapse/programming-languages/java/first-steps/numbers-and-arithmetic) showed. To keep the fraction, cast one side:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] data = {7, 8};
        int sum = 0, count = 0;
        for (int x : data) {
            sum += x;
            count++;
        }
        println(sum / count);
        println((double) sum / count);
    }
}
```

**Output:**
```
7
7.5
```

**A flag** answers "is there any …?". It starts as `false`. The first match sets it to `true` and stops the loop:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] data = {4, 8, 15, 16, 23, 42};
        boolean hasOdd = false;
        for (int x : data) {
            if (x % 2 != 0) {
                hasOdd = true;
                break;
            }
        }
        println(hasOdd);
    }
}
```

**Output:**
```
true
```

`15` is the first odd value, so the loop never looked at `16`, `23` or `42`.

An accumulator's **initial value** must be the right answer for an empty sequence. `0` adds nothing to a sum, and the smallest possible `int` can never beat a real value in a `max`. The loop then combines each element with that running result.

**See it in action.** If you start a `max` at `0`, data that's all negative gives you the wrong answer:

```java run viz=array:temps
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] temps = {-5, -2, -9, -1};
        int max = 0;
        for (int t : temps) {
            if (t > max) max = t;
        }
        println(max);
    }
}
```

**Output:**
```
0
```

The real maximum is `-1`, but the loop reported `0`, a value that isn't even in `temps`. No negative element could beat that starting value. The logic is right. The *seed* (the starting value) was wrong.

**Watch out: no data at all.** An empty list breaks the accumulators in a different way, because the loop body never runs:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] data = {};
        int sum = 0, count = 0, max = Integer.MIN_VALUE;
        for (int x : data) {
            sum += x;
            count++;
            if (x > max) max = x;
        }
        println("count=" + count + " max=" + max);
        println(sum / count);
    }
}
```

**Output** *(prints a line, then a thrown exception):*
```
count=0 max=-2147483648
Exception in thread "main" java.lang.ArithmeticException: / by zero
```

`max` kept its seed, a number that isn't in the data. `sum / count` divided by `0` and threw an exception. Check `count > 0` before you report a max or divide by the count.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Seed an accumulator with the right answer for "nothing seen yet":

- `0` for a sum or a count
- `Integer.MIN_VALUE` (or the first element) for a max, and `Integer.MAX_VALUE` for a min
- `false` for a found-it flag

Never seed a max or min with a "convenient" `0` that happens to be a valid value. The cost of a wrong seed is a wrong answer with no warning. A max seeded with `0` survives every test with positive data, and breaks only on the negative or empty case you forgot.

</div>

---

## 5. Mental-model summary

| Principle | Consequence |
|---|---|
| `break` leaves the innermost loop or `switch` and jumps past it | A `break` in a nested loop stops only the inner one; in a `switch` inside a loop, it leaves only the `switch` |
| `continue` skips the rest of the body, then updates and tests | In a `for` the update still runs; in a `while`, advance before any `continue` |
| A labeled `break` leaves the named enclosing loop; a labeled `continue` starts its next pass | The one move that escapes or skips nested loops; an undefined label won't compile |
| Loops are accumulation: init before, update each pass | Sum, count, max, min, average and flag are the recurring shapes |
| The accumulator's seed must be correct for "nothing seen" | `max = 0` breaks on all-negative data; seed with `Integer.MIN_VALUE` |
| Empty input leaves every accumulator at its seed | Check `count > 0` before dividing or reporting a max |

## 6. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| A nested search keeps running after a match | a plain `break` left only the inner loop | a labeled `break`, or a method that `return`s |
| A loop keeps going after a `switch` case's `break` | that `break` left the `switch`, not the loop | label the loop and `break` the label |
| A `while` with `continue` hangs | the increment sits below the `continue` and gets skipped | advance the counter before any `continue` |
| `undefined label: inner` | the label isn't on an enclosing loop (a typo, or the wrong loop) | label the loop that encloses the `break` |
| `break outside switch or loop` / `continue outside of loop` | the statement is not inside any loop (or `switch`, for `break`) | move it into the loop, or use `return` in a method |
| `unreachable statement` | a statement sits straight after `break` or `continue` in the same block | move it above, or delete it |
| A max or min comes back as `0`, a value not in the data | the accumulator was seeded with `0` | `Integer.MIN_VALUE` / `Integer.MAX_VALUE`, or the first element |
| A max is `-2147483648` | the input was empty, so the seed was never replaced | check `count > 0` first |
| An average loses its fraction (`7` for 7 and 8) | `int / int` truncates | `(double) sum / count` |
| `ArithmeticException: / by zero` computing an average | `count` is `0`: the input was empty | check `count > 0` before dividing |
| `continue` skipped a line you expected to run | code below `continue` runs only on passes that don't continue | move it above, or invert the condition |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "How many lines does it print?", "input": "for (int i = 1; i <= 4; i++) {\n    switch (i) {\n        case 2:\n            System.out.println(\"found 2\");\n            break;\n        default:\n            System.out.println(\"checked \" + i);\n    }\n}", "lang": "java", "options": ["2", "4", "1"], "answer": "4"}
```

```quiz
{"prompt": "How many pairs print?", "input": "rows:\nfor (int i = 1; i <= 3; i++) {\n    for (int j = 1; j <= 3; j++) {\n        if (j > i) continue rows;\n        System.out.println(i + \",\" + j);\n    }\n}", "lang": "java", "options": ["3", "9", "6"], "answer": "6"}
```

```quiz
{"prompt": "What happens?", "input": "int i = 0;\nwhile (i < 5) {\n    if (i == 2) continue;\n    System.out.println(i);\n    i++;\n}", "lang": "java", "options": ["It prints 0, 1, 3 and 4", "It prints 0 and 1, then never ends", "It does not compile"], "answer": "It prints 0 and 1, then never ends"}
```

```quiz
{"prompt": "What does it print?", "input": "int[] v = {7, 3, 9};\nint min = 0;\nfor (int x : v) {\n    if (x < min) min = x;\n}\nSystem.out.println(min);", "lang": "java", "options": ["0", "3", "9"], "answer": "0"}
```

```quiz
{"prompt": "What does it print?", "input": "int sum = 15, count = 2;\nSystem.out.println(sum / count);", "lang": "java", "options": ["7.5", "8", "7"], "answer": "7"}
```

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 14.15 "The `break` Statement" ("the innermost enclosing `switch`, `while`, `do`, or `for` statement") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.15" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.15</a>
2. *The Java Language Specification, Java SE 25*, Section 14.16 "The `continue` Statement" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.16" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.16</a>
3. *The Java Language Specification, Java SE 25*, Section 14.7 "Labeled Statements" ("the Java programming language has no `goto` statement") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.7" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.7</a>
4. Java SE 25 API, `java.lang.Integer` (`MIN_VALUE`, `MAX_VALUE`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html#MIN_VALUE" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html#MIN_VALUE</a>
5. *The Java Language Specification, Java SE 25*, Section 14.22 "Unreachable Statements" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.22" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.22</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Take a nested loop where `i` and `j` each run from 1 to 3. The inner body runs `break` when `i + j == 3`, and otherwise prints `i + "," + j`. First, predict the output with a plain `break`. Then label the outer loop `outer:`, and predict the output with `break outer` instead.
2. Predict what `for (int i = 0; i < 6; i++) { if (i % 3 != 0) continue; System.out.print(i + " "); }` prints.
3. Write a loop that finds the **minimum** of `{7, 3, 9, 2, 8}`. Decide what to seed the accumulator with, so that it would still be correct for all-negative data.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. The nested loop: plain `break` vs `break outer`**

The inner loop stops when `i + j == 3`. Here's what the plain `break` does, one row at a time:

| `i` | What happens | Prints |
|---|---|---|
| 1 | `j = 1` prints. At `j = 2` the sum is 3, so `break` ends the inner loop. | `1,1` |
| 2 | At `j = 1` the sum is already 3, so `break` runs before any print. | nothing |
| 3 | No `j` makes the sum 3, so the inner loop runs to the end. | `3,1  3,2  3,3` |

With `break outer`, the first `break` (at `i = 1`, `j = 2`) leaves **both** loops, so only `1,1` prints.

Run both versions side by side:

```java run
import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        print("plain break: ");
        for (int i = 1; i <= 3; i++) {
            for (int j = 1; j <= 3; j++) {
                if (i + j == 3) break;
                print(i + "," + j + "  ");
            }
        }
        println();

        print("break outer: ");
        outer:
        for (int i = 1; i <= 3; i++) {
            for (int j = 1; j <= 3; j++) {
                if (i + j == 3) break outer;
                print(i + "," + j + "  ");
            }
        }
        println();
    }
}
```

**Output:**
```
plain break: 1,1  3,1  3,2  3,3
break outer: 1,1
```

**2. The `continue` loop**

It prints `0 3`. The `continue` skips the print for every `i` that is not divisible by 3:

- `i = 0` and `i = 3` reach the print.
- `i = 1, 2, 4, 5` hit `continue`, and the `for` goes straight to `i++`.

**3. The minimum**

Seed `min` with `Integer.MAX_VALUE`. No `int` is bigger, so the first element either replaces the seed or equals it. The same loop is then correct for any data, including negative values:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] v = {7, 3, 9, 2, 8};
        int min = Integer.MAX_VALUE;
        for (int x : v) {
            if (x < min) min = x;
        }
        println("min of {7, 3, 9, 2, 8}  = " + min);

        int[] negatives = {-4, -11, -6};
        min = Integer.MAX_VALUE;
        for (int x : negatives) {
            if (x < min) min = x;
        }
        println("min of {-4, -11, -6}    = " + min);

        int badMin = 0;
        for (int x : v) {
            if (x < badMin) badMin = x;
        }
        println("seed 0 on {7, 3, 9, 2, 8} = " + badMin + "  (wrong: 0 is not in the data)");
    }
}
```

**Output:**
```
min of {7, 3, 9, 2, 8}  = 2
min of {-4, -11, -6}    = -11
seed 0 on {7, 3, 9, 2, 8} = 0  (wrong: 0 is not in the data)
```

Seeding with the first element (`int min = v[0];`) also works, but only when the array is not empty.

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
