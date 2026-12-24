---
title: What Java Is & Running Code
summary: Java is a compiled language. You write source code, javac translates the whole file into portable bytecode, and the JVM runs it. So running Java is always compile-then-run, and it can fail at either step. Covers your first program, the javac, java and jshell tools, why public static void main looks the way it does, println, and comments. Every example is compiled and run.
prereqs: []
---

# What Java Is & Running Code — Your First Program

Java is a **compiled** language. That one fact shapes everything you're about to do.

- You write **source code**: plain text, like the program below.
- A tool called the **compiler** reads the *whole* file and checks it for mistakes.
- If the file passes, the compiler translates it into **bytecode**. Bytecode is a set of instructions for an imaginary computer called the **Java Virtual Machine** (the **JVM**).
- The JVM itself is a real program on your machine. It reads the bytecode and carries out the instructions.

So running Java always takes two steps: **compile, then run**. The payoff is portability: the same compiled program runs unchanged on Windows, macOS or Linux. That works because bytecode targets the *virtual* machine, not your laptop <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-1.html#jvms-1.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Virtual Machine Specification, Java SE 25, Section 1.2">[4]</abbr></a>.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- You write **source code**, and a **compiler** translates the whole file into **bytecode**.
- The **JVM** runs that bytecode. So running Java is always **compile, then run**.
- Bytecode targets a *virtual* machine, so the same program runs unchanged anywhere.

</div>

This chapter gets you running real Java. You'll see both steps, including what each one looks like when it says *no*. Java says no in two very different ways.

You don't need to install anything. Every block with a ▶ Run button compiles and runs in a sandbox: an isolated **Java 25** environment. Every `Output:` block below came from compiling and running its code.

**You'll be able to:** predict whether a broken program prints anything, based on where its mistake is; compile and run a program from a terminal, naming the class rather than the file; use the JVM's launch message to find the mistake in a `main` declaration, and say which shortened forms JDK 25 accepts; predict the lines that a mix of `print` and `println` produces; explain why a commented-out line never runs, and why one block comment can't hold another.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [A first Java program](#1-a-first-java-program)
2. [Compile, then run: `javac`, bytecode, and the JVM](#2-compile-then-run-javac-bytecode-and-the-jvm)
3. [Reading `public static void main(String[] args)`](#3-reading-public-static-void-mainstring-args)
4. [`println` — how a program talks back](#4-println--how-a-program-talks-back)
5. [Comments — notes for humans](#5-comments--notes-for-humans)
6. [Mental-model summary](#6-mental-model-summary)
7. [Gotcha checklist](#7-gotcha-checklist)
8. [Check yourself](#-check-yourself)
9. [Sources](#-sources)

---

## 1. A first Java program

A **program** is a list of **instructions**, also called **statements**, that run in order. In Java, each piece of code has to live inside another:

- Every statement lives inside a **method**, which is a named block of statements.
- Every method lives inside a **class**, which is a named container.

That's more surrounding code than some languages ask for. [Section 3](#3-reading-public-static-void-mainstring-args) explains every word of it. For now, here's a small, complete Java program. Go ahead and run it.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println("Hello, world!");
    }
}
```

**Output:**
```
Hello, world!
```

**Analysis.** The program has three parts, one inside the other:

- The outer `public class Main { ... }` is the **class**: a container named `Main`.
- Inside the class, `public static void main(String[] args) { ... }` is the **method** named `main`. The JVM runs this method first.
- Inside the *method* is a single statement, `println("Hello, world!");`, which prints a line of text.

Java prints the text between the double quotes exactly as you wrote it, without the quotes themselves. The `;` ends the statement, the way a period ends a sentence.

The `import static java.lang.IO.println;` line above the class makes the name `println` available. For now, read `println` as "print a line". [Section 4](#4-println--how-a-program-talks-back) explains where it comes from.

Under the hood, running this program takes two phases, not one:

1. The **compiler** (`javac`) reads the entire file and translates it to bytecode. Its job is to check everything *before* anything runs.
2. Only if that succeeds does the **JVM** start running `main`, one statement at a time, from top to bottom.

**See it in action.** Compiling is a gate, so a single missing `;` means the program never runs at all. You get no partial output, only a compiler error that points at the spot. Click Run and see for yourself:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println("Hello, world!")
    }
}
```

**Compiler error:**
```
Main.java:5: error: ';' expected
        println("Hello, world!")
                                ^
1 error
```

The compiler read the whole file and found no `;` at the end of the statement on line 5, so it refused to produce bytecode. Nothing ran. That's why you don't see `Hello, world!` anywhere.

**Watch out: a mistake the compiler can't see.** Some mistakes get past the compiler and show up only while the program runs. Dividing a whole number by zero is one of them. The compiler accepts `10 / 0`, but the JVM refuses to compute it.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println("before");
        println(10 / 0);
        println("after");
    }
}
```

**Output** *(prints `before`, then a thrown exception):*
```
before
Exception in thread "main" java.lang.ArithmeticException: / by zero
```

This time, `before` *did* print. The program compiled, so the JVM started running it, line by line. It stopped at the line it couldn't carry out, so `after` never printed.

You've now seen both kinds of failure:

- The division by zero is a **run-time** failure: the JVM refused while it was running the program.
- The missing `;` was a **compile-time** failure: `javac` refused while it was checking the file.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Java checks first and runs second, so the two failures look different:

- A program that doesn't compile produces **no** output, not even from the lines before the mistake.
- When a program fails at run time, every line before the failure has already run.

The cost is strictness up front: you have to satisfy the compiler before you see anything happen. But the payoff grows with every chapter. The compiler catches a whole category of mistakes *before* your program touches real data. It's a proof-checker that you get to run for free.

</div>

---

## 2. Compile, then run: `javac`, bytecode, and the JVM

You've seen the two phases as error messages. Now see them as commands. When you install Java, you install the **JDK** (Java Development Kit), which is a toolbox. Two of its tools matter here:

- `javac` is the **compiler**.
- `java` is the **launcher**, which starts the JVM.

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
flowchart LR
  SRC["Main.java<br/>the source code you write"]
  JAVAC["javac<br/>the compiler"]
  BC["Main.class<br/>bytecode for the JVM"]
  JVM["java<br/>starts the JVM"]
  OUT["Output<br/>Hello, world!"]
  SRC -->|"compile (once)"| JAVAC --> BC
  BC -->|"run (anywhere)"| JVM --> OUT
```

You type these commands in a **terminal**: a window where you type a command, press Enter, and read its text reply. macOS calls it Terminal, and Windows has PowerShell. In a terminal, you run each step yourself, with its own command:

```
javac Main.java   # compile: reads Main.java, writes Main.class (bytecode)
java Main          # run: starts the JVM, which executes Main.class
```

The first command compiles, and the second one runs:

- `javac` turns your `Main.java` into a new file, `Main.class`, which holds bytecode.
- `java Main` hands that bytecode to the JVM, which runs it.

Note that it's `java Main`, not `java Main.class`: you name the **class**, not the file <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html" target="_blank" rel="noopener noreferrer"><abbr title="The java command, JDK 25 documentation">[5]</abbr></a>. If you name the file instead, the JVM looks for a class called `Main.class`, which doesn't exist:

```
$ java Main.class
Error: Could not find or load main class Main.class
Caused by: java.lang.ClassNotFoundException: Main.class
```

The Run buttons here do the same two steps for you. They compile your code as `Main.java` with `javac`, then start it with `java`.

There's also a one-step shortcut, `java Main.java`:

- **Since Java 11**, it works for a single file. It compiles the file in memory and runs it, leaving no `.class` file behind <a href="https://openjdk.org/jeps/330" target="_blank" rel="noopener noreferrer"><abbr title="JEP 330: Launch Single-File Source-Code Programs (JDK 11)">[6]</abbr></a>.
- **Since JDK 22**, it also finds the other source files your program uses. So a small multi-file program runs without a separate `javac` step <a href="https://openjdk.org/jeps/458" target="_blank" rel="noopener noreferrer"><abbr title="JEP 458: Launch Multi-File Source-Code Programs (JDK 22)">[9]</abbr></a>.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println("compiled to bytecode,");
        println("then run by the JVM.");
    }
}
```

**Output:**
```
compiled to bytecode,
then run by the JVM.
```

**Analysis.** Behind the Run button, two things happened in order. First, `javac` checked both statements and translated them into bytecode. Then the JVM ran them from top to bottom: the first line, then the second. In a terminal, you'd type `javac Main.java` and then `java Main` to get the same two lines.

`java` doesn't run your *source*. It runs the *bytecode* that the compiler produced. The JVM knows nothing about the Java language, only about the class-file format, which is how a `.class` file is laid out <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-1.html#jvms-1.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Virtual Machine Specification, Java SE 25, Section 1.2">[4]</abbr></a>. By the time the launcher loads a class, the `.java` text no longer matters.

**See it in action.** If you ask the JVM to run a class that you never compiled, it has nothing to load:

```
java Ghost
```
```
Error: Could not find or load main class Ghost
Caused by: java.lang.ClassNotFoundException: Ghost
```

There's no `Ghost.class`, so the JVM stops before it runs a single instruction. The complaint comes from the JVM, so this is a *run-time* failure, not a *compile-time* one.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Compiling and running are separate steps, and each one fails in its own way:

- `javac` rejects bad *source*, at compile time.
- The JVM rejects missing or broken *bytecode*, at run time.

The cost of two steps is that you have to compile before you can run. The payoff is **portability**: `Main.class` is plain bytecode, so the same file runs on any machine with a JVM. That's why a program built on a developer's Mac runs unchanged on a Linux server.

</div>

**You can't give the file any name you like.** `javac` requires a `public` class to be in a file with the same name, plus `.java` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.6" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 7.6">[2]</abbr></a>. So `public class Main` belongs in `Main.java`. If you put `public class Hello` in a file named `Main.java` on your own machine, `javac` refuses to compile it:

```
$ javac Main.java
Main.java:1: error: class Hello is public, should be declared in a file named Hello.java
public class Hello {
       ^
1 error
```

Here, the file was `Main.java` but the class was `Hello`, so rename one to match the other. (The Run buttons hide this rule from you, because they rename the first class to `Main` before compiling.)

For quick experiments, there's a third tool, **jshell**. It's a Java REPL (Read–Eval–Print Loop). It evaluates one expression (a piece of code that produces a value) at a time, with no class and no `main`.

```
jshell> 1 + 1
$1 ==> 2
jshell> "Java" + "!"
$2 ==> "Java!"
```

Type an expression, press Enter, and jshell shows the result. It makes up the names `$1` and `$2` for those results. This is the fastest way to answer "what does this do?" Real programs are compiled classes, though, and that's what the rest of this book writes.

---

## 3. Reading `public static void main(String[] args)`

Nearly every Java program repeats this one line of setup, so it's worth understanding rather than copying on faith. Each word tells the JVM *how* to start, and none of it is decoration. Here's a short look at each part. Later chapters come back to most of them:

- `public` is an **access level**. It means that code outside the class can call this method. The JVM starts your program from *outside* the class, so it must be able to reach the entry point (the method where the program starts). *([Access levels](/synapse/programming-languages/java/classes-and-objects/encapsulation-and-access-modifiers) come later.)*
- `static` means that this method belongs to the **class itself**, not to an **object** built from it. So the JVM can call it straight away, before your program has created any objects. *([Objects](/synapse/programming-languages/java/classes-and-objects/classes-and-objects) come later.)*
- `void` is the **return type**. It means that `main` hands no value back when it finishes. *([Methods and return types](/synapse/programming-languages/java/control-flow/methods).)*
- `main` is the **name** the JVM looks for, spelled exactly `main`. Java is **case-sensitive**: it treats capital and small letters as different. So `Main` (the class) and `main` (the method) are different names. The class is the container, and the method is the starting point.
- `String[] args` is a **parameter**: a slot for **command-line arguments**, the extra words you type after `java Main`. They arrive as a list of text values. You rarely need them at first, but the JVM always passes them. *([Arrays](/synapse/programming-languages/java/control-flow/arrays).)*

Read as a whole, the line describes a public, class-level method named `main`. It returns nothing and takes a list of text arguments. The JVM is built to find a method named `main` and call it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.1.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 12.1.4">[1]</abbr></a>.

Every version of Java accepts this full form. Two details are yours to choose:

- the parameter's name, because `args` is only a convention
- whether you write `String... args` instead of `String[] args`

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println("The JVM called main.");
    }
}
```

**Output:**
```
The JVM called main.
```

**Analysis.** The JVM loaded `Main`, found a method shaped `public static void main(String[] args)`, and called it. For that call to happen, the name, the return type and the parameter type all had to match. Before JDK 25, the modifiers (`public` and `static`) had to match too.

The JVM doesn't run "the class". It looks for a method named `main` with an acceptable declaration (the line that introduces the method), and calls *that*. The name and shape form a contract. If you miss a required part of it, the JVM has nothing to call.

**See it in action.** Rename `main` to `greet`. The class still **compiles**, because it's a perfectly legal class. But at run time, the JVM can't find its entry point:

```java run
import static java.lang.IO.println;

public class Main {
    public static void greet(String[] args) {
        println("never printed");
    }
}
```

**Output** *(a launch error — the JVM finds no `main`, so nothing runs):*
```
Error: Main method not found in class Main, please define the main method as:
   public static void main(String[] args)
or a JavaFX application class must extend javafx.application.Application
```

The class compiled, because the method is valid Java. But `greet` never ran, because the JVM only ever calls `main`. The error even reminds you of the shape the JVM wants.

Until JDK 25, the contract was strict: `main` had to be `public`, `static`, return `void` and take a `String[]`. JDK 25 relaxed it <a href="https://openjdk.org/jeps/512" target="_blank" rel="noopener noreferrer"><abbr title="JEP 512: Compact Source Files and Instance Main Methods (JDK 25; first previewed in JDK 21 as JEP 445)">[7]</abbr></a>:

- `main` must still be named `main` and return `void`.
- `public` and `static` are now optional, and so is the parameter.

Of the access levels, only `private` is ruled out <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.1.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 12.1.4 (&quot;The form of a candidate main method expanded significantly in Java SE 25&quot;)">[1]</abbr></a>. Here's what the JDK 25 launcher does with each variation. Every one of them compiles:

| You wrote | What happens on JDK 25 |
|---|---|
| `public static void main(String[] args)` | runs: the classic form, accepted by every version |
| `static void main(String[] args)` (no `public`) | runs |
| `void main(String[] args)` (no `static`) | runs: the JVM first creates a `Main` object, then calls `main` on it |
| `void main()` (no parameter) | runs |
| `private static void main(String[] args)` | `Main method not found in class Main` |
| `public static int main(String[] args)` | `Main method not found in class Main` |
| `public static void main(String args)` | `Main method not found in class Main` |
| `public static void greet(String[] args)` | `Main method not found in class Main` |

Here's the shortest form, `void main()`, inside a class:

```java run
import static java.lang.IO.println;

class Main {
    void main() {
        println("No public, no static, no args.");
    }
}
```

**Output:**
```
No public, no static, no args.
```

This `main` isn't `static`, so it belongs to an *object*. The JVM made that object by calling `new Main()`, and then called `main` on it. If a class has both a `main(String[] args)` and a `main()`, the JVM picks the one with the parameter.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** The entry point is a method named `main` that returns `void` and isn't `private`.

The cost: a mistake in the *declaration* gives you no compile error, only a launch error. The method you wrote is legal Java, but it isn't one that the JVM calls. When a program compiles but won't start, read the launch message. Then check the name, the return type and the parameter.

</div>

**Compact source files.** JDK 25 goes one step further: you can leave out the class too. A file that holds only methods and fields (a class's own variables) is a **compact source file**. The compiler wraps it in a class for you, and names that class after the file <a href="https://openjdk.org/jeps/512" target="_blank" rel="noopener noreferrer"><abbr title="JEP 512: Compact Source Files and Instance Main Methods (JDK 25)">[7]</abbr></a>.

The new `IO` class in `java.lang` gives these programs a short way to print. A static import lets you call `println` by its bare name:

```java run
import static java.lang.IO.println;

void main() {
    println("Hello from a compact source file");
}
```

**Output:**
```
Hello from a compact source file
```

That's a whole program. This form is handy for small scripts and first experiments.

This book uses the classic `public static void main(String[] args)` inside `class Main`. Nearly all existing code uses that form. It also runs on every version of Java, including older ones you'll meet at work.

The Run buttons use **JDK 25**, so both forms run here. JDK 25 is a long-term-support release from September 2025 <a href="https://openjdk.org/projects/jdk/25/" target="_blank" rel="noopener noreferrer"><abbr title="OpenJDK, JDK 25 project page">[8]</abbr></a>, which means that vendors keep updating it for years.

---

## 4. `println` — how a program talks back

A program that can't show anything is useless, and `println` is the statement that prints. It's a method of `IO`, a class in `java.lang` that is new in JDK 25 <a href="https://openjdk.org/jeps/512" target="_blank" rel="noopener noreferrer"><abbr title="JEP 512: Compact Source Files and Instance Main Methods (JDK 25)">[7]</abbr></a>.

The line `import static java.lang.IO.println;` is at the top of almost every program in this book. It lets you write the short name `println` instead of `IO.println`. Read the call piece by piece:

- `println` is an action: "print this, then move to the next line."
- The value you want to print goes inside the parentheses.
- Behind the scenes, `IO.println` hands the text to `System.out`. That's the program's standard text **output**: the console.

Older code, and most code you'll meet at work, skips `IO` and writes `System.out.println("...")` directly. It does the same job.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println("first line");
        println("second line");
    }
}
```

**Output:**
```
first line
second line
```

**Analysis.** Two `println` calls produced two lines. Each call printed its text and then ended the line, so the second call started fresh below the first. We never wrote anything about a line break: the "ln" in `println` *is* that automatic newline.

There are two related actions:

- `println` prints its argument (the value in the parentheses) **and** ends the line.
- `print` (with no "ln") prints its argument and **stops there**. Whatever comes next goes on the same line.

**See it in action.** Mix the two, and you can see the difference. `print` stays on the same line, while `println` ends it:

```java run
import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        print("a");
        print("b");
        println("c");
        println("d");
    }
}
```

**Output:**
```
abc
d
```

The `a`, `b` and `c` all landed on one line (`abc`), because only the `println` at `c` ended it. Then `d` printed on the next line. If you swap an earlier `print` for a `println`, the line splits sooner.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `println` when you want each piece on its own line. Use `print` when you're building a line in parts.

Mixing them up only changes how the output looks, but it's a common mistake:

- A row of `print` calls runs your output together (`abc`).
- A stray `println` breaks a line you meant to keep whole.

When in doubt, `println` is the safe default, because most output is one line at a time.

</div>

---

## 5. Comments — notes for humans

Not every line in a file is meant for the computer. A **comment** is a note for the people who read the code, and the compiler skips it entirely. Java has two forms of comment <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.7">[3]</abbr></a>:

- `//` tells the compiler to ignore the rest of *that line*.
- `/* ... */` tells it to ignore everything between the markers, across as many lines as you like.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        // This whole line is a comment — the compiler ignores it
        println("code runs");  // an inline comment, ignored too
        /* a block comment
           spanning two lines, also ignored */
        // println("this line is commented out, so it never runs");
    }
}
```

**Output:**
```
code runs
```

**Analysis.** Inside `main`, four whole lines are comments, and only one statement printed anything:

- The first `//` line did nothing.
- The compiler ignored the inline `// ...` after the working statement, but the statement itself ran.
- The `/* ... */` block vanished, across both of its lines.
- The last line is a real `println` with `//` in front of it, so it never ran.

Putting `//` in front of a line to disable it is called **commenting out** the line.

While it reads your source, the compiler throws away two things before it translates anything:

- everything from `//` to the end of the line
- everything between `/*` and `*/`

Commented text never becomes bytecode, so it can't run.

**See it in action.** The missing line is the proof: the output is `code runs`, and nothing more. The commented-out `println` was legal code, but it sat behind `//`. So the compiler never saw it as a statement, and it printed nothing.

**Watch out: a block comment inside a block comment.** Comments don't nest, so you can't put one block comment inside another <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.7">[3]</abbr></a>. A `/* ... */` comment ends at the **first** `*/`, wherever that is. If you wrap a line that already has a block comment, the outer comment ends too early:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println("start");
        /* switch off the next line:
        println("hidden"); /* old note */
        */
    }
}
```

**Compiler error:**
```
Main.java:8: error: illegal start of expression
        */
        ^
```

The comment that opened on line 6 closed at `old note */` on line 7. That left the `*/` on line 8 on its own, as code, and `*/` isn't Java. To switch off lines that hold block comments, put `//` in front of each line instead.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use comments to explain **why**, not to repeat **what** the code plainly does. To disable a line while you experiment, "comment it out" with `//`.

The cost is that nothing checks your comments against the code. The compiler ignores them, so an out-of-date comment states something false with total confidence. Keep your comments honest, or delete them.

</div>

---

## 6. Mental-model summary

| Principle | Consequence |
|---|---|
| Java runs in two phases: compile (`javac`), then run (the JVM) | A program that doesn't compile produces no output at all |
| A run-time failure stops the program where it happens | Every line before it has already run and printed |
| `javac` turns source into portable **bytecode** (`.class`); the JVM runs the bytecode | The same compiled class runs on any machine with a JVM — "write once, run anywhere" |
| `java` takes a **class** name; a `public` class lives in a file of the same name | `java Main`, not `java Main.class`; `public class Main` goes in `Main.java` |
| Every statement lives in a method, inside a class; statements run top to bottom | The `main` method is required; a compact source file (JDK 25) lets the compiler supply the class |
| The JVM calls a non-`private` method named `main` that returns `void` | A wrong declaration compiles but won't start; `public static void main(String[] args)` runs on every version |
| `println` ends the line; `print` does not | A row of `print`s runs together; `println` is the line-at-a-time default |
| `//` and `/* */` are ignored by the compiler; block comments do not nest | Comments are for humans; "commenting out" disables code; out-of-date comments can lie |

## 7. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `error: ';' expected`, and nothing printed | a statement is missing its `;` | add it where the caret `^` points |
| Some lines printed, then `Exception in thread "main"` | a run-time failure: the program compiled, then stopped at one line | read the exception's name, then the `at Main.main(Main.java:N)` line under it: line N failed |
| `Could not find or load main class X` | there is no `X.class`: you didn't compile, mistyped the name, or typed `java X.class` | run `javac X.java`, then `java X` — the class name, not the file |
| `class X is public, should be declared in a file named X.java` | the file name and the `public` class name differ | rename the file or the class so they match |
| `Main method not found in class Main` | the method isn't named `main`, is `private`, doesn't return `void`, or its parameter isn't `String[]` | declare it as `public static void main(String[] args)` |
| `no non-private zero argument constructor found in class Main` | `main` isn't `static`, so the JVM must call `new Main()`, but the class has no such constructor | add `static`, or give the class a no-argument constructor |
| Output runs together on one line | `print` where you meant `println` | use `println`; the "ln" is the line break |
| A line you expected to run did nothing | it is behind `//` or inside `/* */` | remove the comment markers |
| `illegal start of expression` at a lone `*/` | a block comment inside a block comment | disable the lines with `//` instead |
| Edited the code, but the output didn't change (on a terminal) | you re-ran `java` without re-running `javac`, so the old `.class` ran | recompile after every edit, or run the source with `java Main.java`, which compiles it every time (the Run button recompiles for you) |
| `UnsupportedClassVersionError: Main has been compiled by a more recent version of the Java Runtime` | the `.class` file came from a newer `javac` than the `java` that runs it, usually because two JDKs are installed | compare `javac -version` with `java -version`, and use one JDK for both |

</div>

**Go deeper:** [Why Does the Same Java Code Get Faster While It Runs?](/synapse/programming-languages/java/deep-dives/interpreter-jit-and-class-loading) follows the `.class` file past the `java` command. It covers:

- the interpreter, which acts out bytecode
- the JIT compiler, which turns hot methods (ones that have run many times) into machine code
- classes that load only when first used
- what the class file version in the `UnsupportedClassVersionError` above means

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "A program's first statement prints \"one\". Its second statement is missing its semicolon. What does running it print?", "options": ["one", "one, then an error", "Nothing: javac rejects the file, so no statement runs"], "answer": "Nothing: javac rejects the file, so no statement runs"}
```

```quiz
{"prompt": "You compiled Main.java into Main.class. Which command runs it?", "options": ["java Main.class", "java Main", "javac Main"], "answer": "java Main"}
```

```quiz
{"prompt": "On JDK 25, which of these main declarations does the launcher reject?", "options": ["void main()", "static void main(String[] args)", "public static int main(String[] args)"], "answer": "public static int main(String[] args)"}
```

```quiz
{"prompt": "What does this print?", "input": "System.out.print(\"x\");\nSystem.out.println(\"y\");\nSystem.out.print(\"z\");", "lang": "java", "options": ["x, y and z on three lines", "xyz on one line", "xy on one line, then z on the next"], "answer": "xy on one line, then z on the next"}
```

Two questions this time:

1. What does `System.out.println("// not a comment");` print, and why?
2. Why does wrapping `/* old note */` in another `/* ... */` break the build?

<details>
<summary>Show the answer</summary>

1. It prints `// not a comment`. Comments don't occur inside string literals (text in double quotes), so `//` is only two characters of text there <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.7">[3]</abbr></a>.
2. A block comment ends at the first `*/`. The inner `old note */` closes the outer comment, so the outer `*/` is left over as code. `javac` rejects it.

</details>

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 12.1.4 "Invoke a `main` Method" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.1.4" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.1.4</a>
2. *The Java Language Specification, Java SE 25*, Section 7.6 "Top Level Class and Interface Declarations" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.6" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.6</a>
3. *The Java Language Specification, Java SE 25*, Section 3.7 "Comments" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.7" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.7</a>
4. *The Java Virtual Machine Specification, Java SE 25*, Section 1.2 "The Java Virtual Machine" — <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-1.html#jvms-1.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-1.html#jvms-1.2</a>
5. The `java` command, JDK 25 documentation — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html</a>
6. JEP 330: Launch Single-File Source-Code Programs (JDK 11) — <a href="https://openjdk.org/jeps/330" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/330</a>
7. JEP 512: Compact Source Files and Instance Main Methods (JDK 25) — <a href="https://openjdk.org/jeps/512" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/512</a>
8. OpenJDK, JDK 25 (general availability 16 September 2025; "a long-term support (LTS) release from most vendors") — <a href="https://openjdk.org/projects/jdk/25/" target="_blank" rel="noopener noreferrer">https://openjdk.org/projects/jdk/25/</a>
9. JEP 458: Launch Multi-File Source-Code Programs (JDK 22) — <a href="https://openjdk.org/jeps/458" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/458</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.** Look again at the [Section 3](#3-reading-public-static-void-mainstring-args) program whose method is named `greet` instead of `main`. Before you run it again, answer two questions:

- Does it **compile**?
- Does it **run**?

Then fix it by renaming `greet` to `main`, and predict the output before you click Run.

If you can explain why the broken version compiles but won't start, you've got the most important idea in this chapter. **Java checks your program at compile time and again at run time, and the two stages fail in different ways.**

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. Does the `greet` version compile, and does it run?**

It compiles, but it doesn't run. `javac` only checks that the class is valid Java, and a method named `greet` is valid. The launcher then looks for a method named `main`, finds none, and stops before any of your code runs:

```java run
import static java.lang.IO.println;

public class Main {
    public static void greet(String[] args) {
        println("never printed");
    }
}
```

**Output** *(a launch error — the JVM finds no `main`, so nothing runs):*
```
Error: Main method not found in class Main, please define the main method as:
   public static void main(String[] args)
or a JavaFX application class must extend javafx.application.Application
```

**2. The output after renaming `greet` to `main`**

It prints `never printed`. We wrote that text for the broken version, but the method now has the name the JVM looks for. So its body finally runs:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println("never printed");
    }
}
```

**Output:**
```
never printed
```

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
