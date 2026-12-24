---
title: Input & Output
summary: Input and output are method calls on stream objects: System.out for formatted output with printf, and a Scanner over System.in that turns typed characters into typed values. Covers what next, nextLine and nextInt each consume, the leftover-newline trap and its fix, Integer.parseInt, the read→compute→output skeleton, and the exception each kind of bad input throws. Builds on every earlier First Steps lesson.
prereqs: []
---

# Input & Output — Talking With the User

A program becomes useful the moment it can take input from a person and respond. In Java, you do both with **method calls on stream objects**. A **stream** is a flow of characters in one direction: out to the screen, or in from the keyboard.

- `System.out` is the object that sends your text out. `println` is a shortcut for printing to it. For formatted output, you call `printf` on it directly.
- A `Scanner` wraps `System.in`, the keyboard. It turns the characters that someone types into typed *values*.

One idea ties together this chapter, and First Steps as a whole. Reading input is **parsing**, which means turning text into a value of a type.

`Scanner`'s `nextInt()` hands you a real `int`, ready for the arithmetic of [Numbers and arithmetic](/synapse/programming-languages/java/first-steps/numbers-and-arithmetic). If the typed text isn't a number, the parse fails loudly.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- Input and output are **method calls on stream objects**: `System.out`, and a `Scanner` over `System.in`.
- Reading input is **parsing**: `nextInt()` turns typed characters into a real `int`.
- When the typed text is not a number, the parse **fails loudly**.

</div>

Every output below came from compiling and running the code on Java 25.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **A note on the Run button and typed input.** The sandbox behind ▶ Run compiles and runs your code, but it can't pause to let you type.

- So each real `Scanner(System.in)` example appears as **static** code, which has no Run button. Below it is the exact output it produces *for a stated entry*. We checked each one by running it with that input.
- Next to each one, a **runnable twin** points the Scanner at a fixed piece of text instead of the keyboard. The methods behave the same way, so you can click Run and experiment.

On your own machine, `Scanner(System.in)` pauses and waits for you to type.

</div>

**You'll be able to:** write a `printf` call whose placeholders match their values, with a fixed number of decimals; read a word, a line and a number with `Scanner`, and predict what each call consumes; explain why a `nextLine()` after `nextInt()` comes back empty, and fix it; convert typed text to a number with `nextInt` or `Integer.parseInt`, so that `+` adds; name the exception that each type of bad input throws.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [Building output with `printf`](#1-building-output-with-printf)
2. [Reading input with `Scanner`](#2-reading-input-with-scanner)
3. [Reading numbers: `nextInt` and `nextDouble`](#3-reading-numbers-nextint-and-nextdouble)
4. [A first interactive program](#4-a-first-interactive-program)
5. [When the input is bad](#5-when-the-input-is-bad)
6. [Mental-model summary](#6-mental-model-summary)
7. [Gotcha checklist](#7-gotcha-checklist)
8. [Check yourself](#-check-yourself)
9. [Sources](#-sources)

---

## 1. Building output with `printf`

You already have `println` for plain lines. Sometimes you need *formatted* output, such as a number with two decimals, or values placed into a template. For that, Java gives you `printf` and its sibling `String.format`. `IO` has only `print` and `println`, so you call `printf` on `System.out` itself.

You give `printf` a **format string**, which holds placeholders. The values that fill them follow, in order <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Formatter.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Formatter">[1]</abbr></a>:

- `%s` is any value, as text.
- `%d` is a whole number, and `%f` a decimal.
- `%n` is a line break, and `%%` a literal `%` sign.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String name = "Ada";
        int score = 95;
        double pi = 3.14159;
        System.out.printf("%s scored %d points%n", name, score);
        System.out.printf("pi to 2 places: %.2f%n", pi);
        String line = String.format("%s = %d", "score", score);
        println(line);
    }
}
```

**Output:**
```
Ada scored 95 points
pi to 2 places: 3.14
score = 95
```

**Analysis.**

- `printf` filled `%s` with `name` (`"Ada"`) and `%d` with `score` (`95`), and `%n` ended the line.
- `%.2f` printed `pi`, rounded to two decimals: `3.14`.
- `String.format` does the same formatting, but it *returns* the result as a String instead of printing it. Use it when you want to keep the text.

`%n` prints the line break that the platform itself uses <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Formatter.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Formatter">[1]</abbr></a>, so prefer it to `\n` in a format string.

Mechanically, `printf` walks through the format string from left to right. At each `%…`, it takes the next argument (the next value you passed) and prints it as the **specifier** says. `%d` prints a whole number, and `%.2f` prints a decimal with two digits after the point.

**See it in action.** The specifier must match the argument's type. If it doesn't, `printf` throws at run time <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Formatter.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Formatter">[1]</abbr></a>:

```java run
public class Main {
    public static void main(String[] args) {
        System.out.printf("%d%n", "not a number");
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.util.IllegalFormatConversionException: d != java.lang.String
```

`%d` needs a whole number, but it got a String, so `printf` throws `IllegalFormatConversionException`. Read the message as "`d` does not fit a `String`".

The reverse fails too. `printf("%.2f%n", 5)` throws `f != java.lang.Integer`, because `5` is an `int`. Write `5.0`, or divide by `2.0` first.

**Watch out: a bare `%` sign.** A `%` always starts a specifier. So `printf` reads the `% d` in `"50% done"` as a specifier, and there's no value to fill it:

```java run
public class Main {
    public static void main(String[] args) {
        System.out.printf("50% done%n");
    }
}
```

**Output** *(prints `50`, then a thrown exception):*
```
50Exception in thread "main" java.util.MissingFormatArgumentException: Format specifier '% d'
```

`printf` printed `50`, and then reached `% d` with no argument left. The exception's message starts on the same line, because nothing had ended that line yet. For a literal percent sign, write `%%`: `printf("%d%% done%n", 50)` prints `50% done`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Match each specifier to its value's type:

- `%d` for whole numbers, `%f` for decimals, and `%s` for anything
- `%.Nf` to fix the number of decimals
- `%n` for a line break, and `%%` for a percent sign

`printf` is powerful, but the price is that a mismatch is a *run-time* error. The compiler doesn't check a format string against its arguments, so a wrong `%d` or `%s` shows up only when that line runs.

</div>

---

## 2. Reading input with `Scanner`

To read what a person types, make a `Scanner` over `System.in` (the keyboard), and ask it for input.

- `Scanner` is part of Java's library, and its full name is `java.util.Scanner`. The `import` line at the top of the file lets you use its short name, `Scanner`.
- `new Scanner(System.in)` builds a new Scanner object. [Classes and objects](/synapse/programming-languages/java/classes-and-objects/classes-and-objects) teaches `new`.
- `nextLine()` returns the whole line that someone typed.
- `next()` returns the next **token**: a run of characters up to a space or a line break <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Scanner.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Scanner">[2]</abbr></a>.

```java
import java.util.Scanner;

import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        print("What's your name? ");
        String name = sc.nextLine();
        println("Hello, " + name + "!");
    }
}
```

**Output** *(when you type `Ada` and press Enter):*
```
What's your name? Hello, Ada!
```

**Analysis.** `new Scanner(System.in)` built a Scanner that reads the keyboard. `nextLine()` waited for a line and returned it as a String, and then we greeted that name.

The prompt and the greeting run together here because this page doesn't show what you typed. In a terminal, you'd see `Ada` where you typed it, between the prompt and the greeting.

Here's the **runnable twin**. The only change is that its Scanner reads a fixed String, so you can click Run:

```java run
import java.util.Scanner;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner("Ada");   // a fixed source, instead of the keyboard
        String name = sc.nextLine();
        println("Hello, " + name + "!");
    }
}
```

**Output:**
```
Hello, Ada!
```

**`next()` versus `nextLine()`.** `next()` stops at the first space, while `nextLine()` takes everything to the end of the line <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Scanner.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Scanner">[2]</abbr></a>. The `\n` in the source below is a line break, from [Strings, the basics](/synapse/programming-languages/java/first-steps/strings-the-basics):

```java run
import java.util.Scanner;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner("Ada Lovelace\nLondon");
        String first = sc.next();       // one word: stops at the space
        String rest = sc.nextLine();    // the rest of that line
        String city = sc.nextLine();    // the whole next line
        println("[" + first + "]");
        println("[" + rest + "]");
        println("[" + city + "]");
    }
}
```

**Output:**
```
[Ada]
[ Lovelace]
[London]
```

Each call picked up where the last one stopped:

1. `next()` returned `Ada` and left the Scanner at the space.
2. The first `nextLine()` returned the *rest of that line*, `" Lovelace"`, including the space.
3. The second `nextLine()` returned `London`.

The brackets show exactly where each value starts and ends.

A `Scanner` reads from a **source**. `new Scanner(System.in)` reads the keyboard, and `new Scanner("Ada")` reads a fixed string. `nextLine`, `next` and `nextInt` behave the same with either one. The Scanner remembers its position in the source, and each call consumes a little more from there.

**See it in action.** If you ask for input that isn't there, the Scanner throws:

```java run
import java.util.Scanner;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner("");   // empty source — nothing to read
        String line = sc.nextLine();
        println(line);
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.util.NoSuchElementException: No line found
```

The source is empty, so `nextLine()` has nothing to return, and it throws `NoSuchElementException`. A `Scanner(System.in)` program would fail on this page for the same reason: there's no keyboard to read. That's why this page shows the real examples as static code.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** For real input, create one Scanner over `System.in`. Point a Scanner at a String only for a demo or a test.

The cost is that a Scanner assumes input exists, so if you read past the end, it throws. A robust program checks `hasNextLine()` or `hasNextInt()` first. You'll write that check once you know [conditionals](/synapse/programming-languages/java/control-flow/conditionals).

</div>

---

## 3. Reading numbers: `nextInt` and `nextDouble`

`nextInt()` reads the next token and parses it as an `int`, and `nextDouble()` parses a `double`. The Scanner converts the text to a number for you, so you get back a real number, ready for arithmetic.

```java
import java.util.Scanner;

import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        print("Enter your age: ");
        int age = sc.nextInt();
        println("Next year you'll be " + (age + 1));
    }
}
```

**Output** *(when you type `36`):*
```
Enter your age: Next year you'll be 37
```

**Analysis.** `nextInt()` read `36` and returned the **int** `36`, not the text `"36"`. So `age + 1` is real arithmetic: `37`.

The parentheses matter too. As [Strings, the basics](/synapse/programming-languages/java/first-steps/strings-the-basics) showed, `"… be " + age + 1` would join into `"… be 361"`. `(age + 1)` makes the addition run first.

The runnable twin reads the number from a fixed source:

```java run
import java.util.Scanner;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner("36");
        int age = sc.nextInt();
        println("Next year you'll be " + (age + 1));
    }
}
```

**Output:**
```
Next year you'll be 37
```

`nextInt()` reads characters up to the next space or line break, and parses them into an `int`. It stops *before* the line break that ends the line. In other words, it consumes the number token, not the whole line.

**See it in action.** That leftover line break causes the famous Scanner trap. A `nextLine()` after a `nextInt()` doesn't read the next line. It reads the *rest of the number's line*, which is empty:

```java run
import java.util.Scanner;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner("36\nAda\n");
        int age = sc.nextInt();
        String name = sc.nextLine();   // surprise: the rest of the "36" line — empty
        println("age=" + age + " name=[" + name + "]");
    }
}
```

**Output:**
```
age=36 name=[]
```

`nextInt()` read `36` and stopped before its line break. The `nextLine()` that followed returned everything left on that same line, which is nothing. So `name` is empty (`[]`), not `"Ada"`. The API says that `nextLine()` "returns the rest of the current line" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Scanner.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Scanner">[2]</abbr></a>, and here that rest was empty.

The fix is one extra `sc.nextLine()` after the `nextInt()`. It reads the leftover line break and throws it away:

```java run
import java.util.Scanner;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner("36\nAda\n");
        int age = sc.nextInt();
        sc.nextLine();                 // swallow the rest of the "36" line
        String name = sc.nextLine();   // now the next line: Ada
        println("age=" + age + " name=[" + name + "]");
    }
}
```

**Output:**
```
age=36 name=[Ada]
```

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** `nextInt` and `nextDouble` read one *token*. They leave the rest of the line unread, including the line break. When you mix them with `nextLine`, consume that leftover line break first.

This trap is the price of the way Scanner reads tokens. Whenever a `nextLine()` after a `nextInt()` comes back empty, this is why.

</div>

---

## 4. A first interactive program

Let's put it all together: read two numbers, add them, and report the result. Countless programs follow this **read → compute → output** pattern.

```java
import java.util.Scanner;

import static java.lang.IO.print;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        print("First number: ");
        int a = sc.nextInt();
        print("Second number: ");
        int b = sc.nextInt();
        System.out.printf("%d + %d = %d%n", a, b, a + b);
    }
}
```

**Output** *(when you type `7`, then `5`):*
```
First number: Second number: 7 + 5 = 12
```

**Analysis.** Two `nextInt()` calls read `7` and `5` as `int`s, and then `printf` reported the sum. Because `nextInt` returns numbers, not text, `a + b` is arithmetic (`12`), not concatenation (`"75"`).

The runnable twin gets both numbers from one fixed source, with a single space between the two tokens:

```java run
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner("7 5");   // imagine these were typed
        int a = sc.nextInt();
        int b = sc.nextInt();
        System.out.printf("%d + %d = %d%n", a, b, a + b);
    }
}
```

**Output:**
```
7 + 5 = 12
```

`nextInt()` skips leading spaces and reads one whole-number token. So with `"7 5"`, the first call gives `7`, and the second gives `5`. This read → compute → output pattern is the backbone of interactive programs.

**See it in action.** If you read the numbers as text and then use `+`, you get concatenation again:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String a = "7", b = "5";   // as text, not numbers
        println(a + b);
    }
}
```

**Output:**
```
75
```

Joining two strings gives `"75"`, not `12`. When you already have the text, convert it with `Integer.parseInt`, or with `Double.parseDouble` for a decimal <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.Integer">[3]</abbr></a>. That's the deliberate conversion that [Variables and primitive types](/synapse/programming-languages/java/first-steps/variables-and-primitive-types) promised:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String a = "7", b = "5";                  // text, as typed
        int x = Integer.parseInt(a);              // "7" becomes the int 7
        int y = Integer.parseInt(b);
        println(x + y);
        double d = Double.parseDouble("2.5");
        println(d * 2);
    }
}
```

**Output:**
```
12
5.0
```

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Build interactive programs in this order: read → convert → compute → output. Read numbers *as numbers* with `nextInt` or `nextDouble`, or convert text you already have with `Integer.parseInt`. Then `+` stays arithmetic.

If you keep numbers as text and convert them late, the cost is the concatenation bug. So convert at the boundary, where the text comes in.

</div>

---

## 5. When the input is bad

Parsing can fail, and with real input that happens often:

- `nextInt()` accepts only a token that *is* an `int`. If it gets a word, a decimal, or a number past `2147483647`, it throws `InputMismatchException` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Scanner.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Scanner">[2]</abbr></a>.
- `Integer.parseInt` throws `NumberFormatException` when the String isn't a whole number <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.Integer">[3]</abbr></a>.

```java run
import java.util.Scanner;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner("seven");
        int n = sc.nextInt();
        println(n);
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.util.InputMismatchException
```

`nextInt()` found `seven`, which isn't an integer, and threw. The program stopped before it printed anything. Any user who types `seven` instead of `7` runs into this.

A number that's too big for an `int` fails in the same way: `nextInt()` on `3000000000` throws `InputMismatchException: For input string: "3000000000"`. You get a similar failure when you parse a String yourself:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println(Integer.parseInt("42"));
        println(Integer.parseInt("3.5"));
    }
}
```

**Output** *(prints `42`, then a thrown exception):*
```
42
Exception in thread "main" java.lang.NumberFormatException: For input string: "3.5"
```

`Integer.parseInt("42")` worked, and the program printed `42`. Then `Integer.parseInt("3.5")` failed with `NumberFormatException`, because `"3.5"` isn't a *whole* number, and that stopped the program.

`parseInt` is strict about spaces too. `Integer.parseInt(" 42")` fails with `For input string: " 42"`, so strip the text first.

Both `nextInt` and `Integer.parseInt` check the text as they parse it. If the characters don't form an `int`, there's no value to return, so they throw instead of guessing.

**See it in action.** The outputs above already show it: `42` prints, then the bad parse throws and the program stops. Real user input is unpredictable, so this isn't a rare case. It happens on an ordinary day.

**Decimals and your computer's language.** A Scanner reads numbers in the format of your computer's language settings <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Scanner.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Scanner">[2]</abbr></a>, and so does `printf`. The outputs on this page come from a computer set to US English, where the decimal mark is a point. On a computer set to German, two things change:

- `nextDouble()` expects `3,5`, and rejects `3.5` with `InputMismatchException`.
- `printf("%.2f%n", 3.14159)` prints `3,14`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Convert at the boundary, and assume that conversion *can* fail on real input. If you don't handle bad input, the cost is a crash right at the parse, and the program skips everything after it.

To recover, for example by asking again instead of crashing, you need `try`/`catch`. [Exceptions](/synapse/programming-languages/java/robust-oop/exceptions) teaches it. For now, know that this failure happens, and where.

</div>

---

## 6. Mental-model summary

| Principle | Consequence |
|---|---|
| Output and input are method calls on stream objects | `System.out.printf(...)` formats; `new Scanner(System.in)` reads |
| `printf` placeholders must match argument types; `%` always starts one | `%d` with a String, or `%f` with an `int`, throws at run time; write `%%` for a percent sign |
| A `Scanner` reads tokens from a source on demand | `next()` stops at a space, `nextLine()` at the line's end; reading past the end throws `NoSuchElementException` |
| `nextInt`/`nextDouble` parse a number you can compute with | `age + 1` adds; text would join (`"36" + 1` → `"361"`); `Integer.parseInt` converts held text |
| `nextInt` leaves the line's line break unread | A following `nextLine()` returns empty; call `nextLine()` once more to consume it |
| Parsing validates and throws on bad input | `nextInt` on `seven` throws `InputMismatchException`; `parseInt("3.5")` throws `NumberFormatException` |
| Scanner and `printf` follow the computer's language settings | On a German-language computer, `3,5` is a decimal and `3.5` is not |

## 7. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `IllegalFormatConversionException: d != java.lang.String` | `%d` was given a String | fix the specifier (`%s`) or the argument |
| `IllegalFormatConversionException: f != java.lang.Integer` | `%f` was given an `int` | pass a `double`: `5.0`, or `total / 2.0` |
| `MissingFormatArgumentException: Format specifier '% d'` | a bare `%` in the format string | write `%%` for a percent sign |
| A `nextLine()` after `nextInt()` is empty | the leftover line break of the number's line | call `sc.nextLine()` once after the `nextInt()` |
| `next()` returned only the first word | `next()` stops at a space | use `nextLine()` for the whole line |
| `InputMismatchException` from `nextInt()` | the token is a word, a decimal, or past the `int` range | read it differently, or check with `hasNextInt()` first |
| `InputMismatchException` from `nextDouble()` on `3.5` | the computer's language uses a decimal comma | type `3,5`, or set the Scanner's locale |
| `NumberFormatException: For input string: "…"` | `Integer.parseInt` got text that is not a whole number, spaces included | check or `strip()` the text; handle the exception ([Exceptions](/synapse/programming-languages/java/robust-oop/exceptions)) |
| `+` joined the input instead of adding | the value was kept as text | read with `nextInt`/`nextDouble`, or parse before computing |
| `NoSuchElementException` on Run | a `Scanner(System.in)` program has no keyboard here | use the runnable-twin pattern (a String source) |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "What does this line print?", "input": "System.out.printf(\"%.2f%n\", 2.0 / 3);", "lang": "java", "options": ["0.66", "0.67", "0.6666666666666666"], "answer": "0.67"}
```

```quiz
{"prompt": "A Scanner reads the text \"Ada Lovelace\". What does its first call to next() return?", "options": ["Ada", "Ada Lovelace", "Lovelace"], "answer": "Ada"}
```

A Scanner reads `"36\nAda\n"`. Two questions:

1. Why does `nextLine()` after `nextInt()` return an empty String?
2. How do you get `Ada`?

<details>
<summary>Show the answer</summary>

1. `nextInt()` consumes the token `36` and stops before the line break. `nextLine()` returns the rest of the current line <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Scanner.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Scanner">[2]</abbr></a>, and the rest of the `36` line is empty.
2. Call `sc.nextLine()` once after `nextInt()` to consume that leftover line break. The next `nextLine()` then returns `Ada`.

</details>

```quiz
{"prompt": "Given these two strings, which line prints 12?", "input": "String a = \"7\", b = \"5\";", "lang": "java", "options": ["System.out.println(a + b);", "System.out.println(Integer.parseInt(a) + Integer.parseInt(b));", "System.out.println(\"\" + a + b);"], "answer": "System.out.println(Integer.parseInt(a) + Integer.parseInt(b));"}
```

```quiz
{"prompt": "Which exception does Integer.parseInt(\"3.5\") throw?", "options": ["InputMismatchException", "ArithmeticException", "NumberFormatException"], "answer": "NumberFormatException"}
```

---

## 📚 Sources

1. Java SE 25 API, `java.util.Formatter` (conversions `%s`, `%d`, `%f`, `%n`, `%%`; `IllegalFormatConversionException`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Formatter.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Formatter.html</a>
2. Java SE 25 API, `java.util.Scanner` (tokens, `next`, `nextLine`, `nextInt`, `InputMismatchException`, localized numbers) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Scanner.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Scanner.html</a>
3. Java SE 25 API, `java.lang.Integer` (`parseInt`, `NumberFormatException`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.** Start from the [Section 4](#4-a-first-interactive-program) runnable twin:

1. Predict its output if the source string were `"10 20"` instead of `"7 5"`.
2. Predict what happens if the source were `"ten 20"`. Which line throws, and with what exception?
3. Change the twin to read two numbers and print their **average** to two decimals with `printf`. Build it, and confirm that it works.

Hint for the third one: as you saw in [Numbers and arithmetic](/synapse/programming-languages/java/first-steps/numbers-and-arithmetic), `nextInt` gives you `int`s. So force floating-point division before the `%.2f`. Or use `nextDouble` if you want to read decimals directly.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. The source `"10 20"`**

It prints `10 + 20 = 30`. Only the input changed, so the same two `nextInt()` calls read `10`, and then `20`.

**2. The source `"ten 20"`**

The first `nextInt()` throws `java.util.InputMismatchException`, because `ten` isn't a whole number. The program prints nothing, because it crashes before the `printf`.

```java run
// expects-exception: "ten" is not a whole number, so nextInt() throws
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner("ten 20");
        int a = sc.nextInt();
        int b = sc.nextInt();
        System.out.printf("%d + %d = %d%n", a, b, a + b);
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.util.InputMismatchException
```

**3. The average to two decimals**

`a` and `b` are `int`s, so `(a + b) / 2` would truncate. Divide by `2.0` to force floating-point division:

```java run
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner("7 5");
        int a = sc.nextInt();
        int b = sc.nextInt();
        System.out.printf("average = %.2f%n", (a + b) / 2.0);
    }
}
```

**Output:**
```
average = 6.00
```

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
