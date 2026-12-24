---
title: "Why Does the Stack Trace Blame the Wrong Method? Reading Stack Traces and Using the Debugger"
summary: "A story-driven deep dive into the evidence a crashing Java program leaves behind. What a stack trace records and why its top frame is where a problem was noticed, not where it began; walking down the frames to the line that made the bad value; chained exceptions and '... 1 more'; what an IDE really does when you press Run or Debug; conditional and exception breakpoints; why a crash that depends on chance can't be debugged; and stack traces in production, including the exceptions HotSpot throws with no trace at all."
essential: false
prereqs: []
---

# Why Does the Stack Trace Blame the Wrong Method? Reading Stack Traces and Using the Debugger

Imagine a parcel arrives at your door with the wrong item inside. The courier who handed it to you is where you *found* the problem, but nobody would blame the courier. To find out what went wrong, you trace the handovers backwards. The courier got it from the depot, and the depot got it from the warehouse, where someone packed the wrong item.

A Java stack trace is that list of handovers, newest first. Its top line names the method where Java *noticed* the problem. Beginners stop there and "fix" the courier.

This deep dive is about reading the rest of the list. You find the frame that packed the wrong item, then prove it with a debugger instead of guessing.

This deep dive builds on [Methods](/synapse/programming-languages/java/control-flow/methods), [Arrays](/synapse/programming-languages/java/control-flow/arrays) and [Exceptions](/synapse/programming-languages/java/robust-oop/exceptions), where you met `try`, `catch`, `throw` and your first stack trace.

**You'll be able to:** read any stack trace with four questions; walk down the frames to the line that made a bad value; find the root cause in a chained trace and explain `... 1 more`; say what an IDE adds when you press Run or Debug, and which box a JVM option belongs in; choose between a conditional line breakpoint and an exception breakpoint, and write a condition that describes the failure; explain why a crash that depends on chance can't be debugged; and handle production traces, including exceptions that arrive with no stack trace at all.

## Contents

1. [What a stack trace records](#chapter-1-what-a-stack-trace-records)
2. [Walking down the frames](#chapter-2-walking-down-the-frames)
3. [Chained exceptions](#chapter-3-chained-exceptions)
4. [What Run and Debug really do](#chapter-4-what-run-and-debug-really-do)
5. [Breakpoints that stop at the right moment](#chapter-5-breakpoints-that-stop-at-the-right-moment)
6. [Case study: a playlist that crashes on purpose](#chapter-6-case-study-a-playlist-that-crashes-on-purpose)
7. [Stack traces in production](#chapter-7-stack-traces-in-production)
8. [Check yourself](#-check-yourself)

---

## Chapter 1: What a Stack Trace Records

### Frames, unwinding and the trace

Every method call pushes a **stack frame**: a small record that holds the call's parameters, its local variables and the place to return to. Returning from the method pops the frame. Each thread has its own stack. So at any moment, the stack is the list of calls that have started but not finished.

An **exception** is an object Java creates when something goes wrong, such as dividing an `int` by zero <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.17.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.17.2 Division Operator /">[1]</abbr></a> or reading past the end of an array <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.10.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.10.4 Run-Time Evaluation of Array Access Expressions">[2]</abbr></a>. When Java creates it, it records the thread's current frames. That recording is the **stack trace** <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Throwable.html" target="_blank" rel="noopener noreferrer"><abbr title="java.lang.Throwable, Java SE 25 API">[3]</abbr></a>.

Java then **unwinds** the stack: it pops frames one by one, looking for a `catch` that handles the exception. If nothing does, the thread ends and Java prints the trace.

Here's a report that works for one subject and crashes on the next:

```java run
import static java.lang.IO.println;

class Grades {
    static void printReport(String subject, int[] scores) {
        int avg = average(scores);                  // this frame waits on this line while average runs
        println(subject + " average: " + avg);
    }

    static int average(int[] scores) {
        int sum = 0;
        for (int i = 0; i < scores.length; i++) {
            sum += scores[i];
        }
        return sum / scores.length;                 // int division by 0 throws ArithmeticException
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        int[] mathScores = {80, 90, 70};
        int[] artScores = {};                       // length 0: no art scores yet
        Grades.printReport("math", mathScores);     // call 1: fine
        Grades.printReport("art", artScores);       // call 2: hands the empty array down
        println("done");                            // never printed: the exception ends main first
    }
}
```

**Output** *(prints one line, then a thrown exception):*
```
math average: 80
Exception in thread "main" java.lang.ArithmeticException: / by zero
	at Grades.average(Main.java:14)
	at Grades.printReport(Main.java:5)
	at Main.main(Main.java:24)
```

Each `at` line is one frame: `Class.method(File.java:line)`. Every class in these examples lives in one file, `Main.java`, so every frame names that file. In a real project, each class usually has its own file, and the trace names it. The frames print in the same order as the stack itself:

<svg xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto" viewBox="0 0 760 340" width="760" font-family="Helvetica, Arial, sans-serif" role="img" aria-label="The call stack at the moment of the throw, beside the stack trace Java prints">
  <defs>
    <marker id="arrST" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#4a5568"/></marker>
  </defs>
  <rect x="1" y="1" width="758" height="338" rx="12" fill="#fbfcfe" stroke="#cbd5e0"/>
  <text x="30" y="36" font-size="16" font-weight="bold" fill="#1f2933">Call stack when the exception is thrown</text>
  <text x="420" y="36" font-size="16" font-weight="bold" fill="#1f2933">What Java prints</text>
  <rect x="30" y="56" width="340" height="68" rx="8" fill="#fde8e4" stroke="#c0392b" stroke-width="2"/>
  <text x="44" y="82" font-size="14" font-weight="bold" fill="#7b241c">average(scores)</text>
  <text x="250" y="82" font-size="13" fill="#7b241c">paused at line 14</text>
  <text x="44" y="108" font-size="13" fill="#1f2933" font-family="Menlo, Consolas, monospace">scores = int[0], sum = 0</text>
  <rect x="30" y="136" width="340" height="68" rx="8" fill="#eaf0f8" stroke="#4a6fa5" stroke-width="2"/>
  <text x="44" y="162" font-size="14" font-weight="bold" fill="#24415f">printReport("art", scores)</text>
  <text x="250" y="162" font-size="13" fill="#24415f">paused at line 5</text>
  <text x="44" y="188" font-size="13" fill="#1f2933" font-family="Menlo, Consolas, monospace">subject = "art", scores</text>
  <rect x="30" y="216" width="340" height="68" rx="8" fill="#eaf0f8" stroke="#4a6fa5" stroke-width="2"/>
  <text x="44" y="242" font-size="14" font-weight="bold" fill="#24415f">main(args)</text>
  <text x="250" y="242" font-size="13" fill="#24415f">paused at line 24</text>
  <text x="44" y="268" font-size="13" fill="#1f2933" font-family="Menlo, Consolas, monospace">mathScores, artScores</text>
  <text x="420" y="64" font-size="12" fill="#4a5568" font-family="Menlo, Consolas, monospace">ArithmeticException: / by zero</text>
  <line x1="372" y1="90" x2="412" y2="90" stroke="#4a5568" stroke-width="2" marker-end="url(#arrST)"/>
  <text x="420" y="95" font-size="13" fill="#7b241c" font-family="Menlo, Consolas, monospace">at Grades.average(Main.java:14)</text>
  <text x="420" y="114" font-size="12" fill="#4a5568">where it was thrown</text>
  <line x1="372" y1="170" x2="412" y2="170" stroke="#4a5568" stroke-width="2" marker-end="url(#arrST)"/>
  <text x="420" y="175" font-size="13" fill="#24415f" font-family="Menlo, Consolas, monospace">at Grades.printReport(Main.java:5)</text>
  <text x="420" y="194" font-size="12" fill="#4a5568">the line that called average</text>
  <line x1="372" y1="250" x2="412" y2="250" stroke="#4a5568" stroke-width="2" marker-end="url(#arrST)"/>
  <text x="420" y="255" font-size="13" fill="#24415f" font-family="Menlo, Consolas, monospace">at Main.main(Main.java:24)</text>
  <text x="420" y="274" font-size="12" fill="#4a5568">the line that called printReport</text>
  <text x="30" y="316" font-size="13" fill="#1f2933">Top = newest frame. Every frame is a call that hasn't finished yet.</text>
</svg>

Only the top frame's line failed. In every lower frame, the line is the *call* that the frame was waiting on.

Two details follow from that picture:

- **The trace shows only calls that were still open.** The first `printReport("math", …)` call finished before the crash, so it isn't listed. A stack trace is a snapshot of the stack, not the program's history.
- **A lower frame's line number shows where it made the call.** That is not always where the trouble began. Chapter 2 is about exactly that.

If you know C, compare what a crash gives you there. It's typically `Segmentation fault (core dumped)` and nothing more, unless you load the core dump into `gdb` and type `bt`. Java hands you the list of open calls for free, on every uncaught exception.

### Four questions for any stack trace

1. **What happened?** Read the first line: the exception class and its message.
2. **Where was it thrown?** Read the top `at` line. In a large application, find the first `at` line in *your* code.
3. **How did we get there?** Walk down the frames, and ask which caller supplied the bad value.
4. **Is there a deeper cause?** Jump to the last `Caused by`, and ask questions 1 to 3 again.

Then confirm your theory in the debugger instead of trusting it.

Here are the answers for `Grades`:

1. It was an integer division by zero.
2. It happened on line 14 of `average`, so `scores.length` was 0.
3. `printReport` passed its `scores` along from line 5, and `main` passed `artScores`, the empty array, from line 24.
4. There's no `Caused by`.

Notice also that `math average: 80` printed. The same code works or fails depending on its data.

### Where the fix belongs

The average of zero numbers doesn't exist, so it's reasonable that `average` fails loudly. Changing it to `return 0` would be a silent lie, because an average of 0 looks like real data in a report. The report is the code that knows what to *say* when there are no scores:

```java run
import static java.lang.IO.println;

class Grades {
    static void printReport(String subject, int[] scores) {
        if (scores.length == 0) {                   // the report decides what "no data" looks like
            println(subject + ": no scores yet");
            return;                                 // leave before average is ever called
        }
        int avg = average(scores);
        println(subject + " average: " + avg);
    }

    static int average(int[] scores) {
        int sum = 0;
        for (int i = 0; i < scores.length; i++) {
            sum += scores[i];
        }
        return sum / scores.length;                 // still fails loudly if someone else calls it with nothing
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        int[] mathScores = {80, 90, 70};
        int[] artScores = {};
        Grades.printReport("math", mathScores);
        Grades.printReport("art", artScores);
        println("done");
    }
}
```

**Output:**
```
math average: 80
art: no scores yet
done
```

---

## Chapter 2: Walking Down the Frames

### Values travel up; you read down

Every frame is a call that hasn't finished, and each one is paused on exactly one line:

- The top frame is paused on the line that **failed**.
- Every other frame is paused on the line where it **called the frame above it**.

Values travel *up* the trace. A caller makes a value and passes it to the method it calls, which may pass it on again. But you *read* a trace from the top, so the top frame is the last method to receive the bad value. It's the courier: where the problem was noticed, not necessarily where it began.

**The procedure:**

1. Use the top frame and the message to name the bad value.
2. Go one frame down and look at its line. Which argument did it pass for that value?
3. Did this frame **make** the value (compute it, write it as a literal, read it from input), or did the value **arrive** as a parameter? If it arrived, go down another frame and ask again.
4. Stop at the frame that made the value. That's the origin, the warehouse. The frames below it are innocent.

### Example: the origin is a middle frame

```java run
import static java.lang.IO.println;

class Shop {
    static void printLast(int[] prices) {
        int lastIndex = prices.length;
        println("last price: " + priceAt(prices, lastIndex));
    }

    static int priceAt(int[] prices, int index) {
        return prices[index];
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        int[] prices = {120, 45, 300};
        Shop.printLast(prices);
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 3 out of bounds for length 3
	at Shop.priceAt(Main.java:10)
	at Shop.printLast(Main.java:6)
	at Main.main(Main.java:18)
```

```mermaid
flowchart LR
  M["main · line 18<br/>passes a valid 3-element array"] -->|prices| P["printLast · line 5<br/>makes lastIndex = prices.length = 3"]
  P -->|"index = 3"| Q["priceAt · line 10<br/>prices[3] fails"]
```

The value flows left to right in this picture. The trace lists the frames the other way round, right to left, newest first.

| Frame | Paused on | What it did with the index | Verdict |
| --- | --- | --- | --- |
| `priceAt` | line 10, `return prices[index];` | received `index = 3` as a parameter and used it | where it failed, but it did what it was told |
| `printLast` | line 6, the call `priceAt(prices, lastIndex)` | **made** `lastIndex = prices.length` on line 5 | **the origin**: the last valid index is `length - 1` |
| `main` | line 18, the call `printLast(prices)` | passed a valid array and no index at all | innocent |

Two lessons hide in this example:

- **The origin can be a middle frame.** You walk down until you find where the value was made. Then you stop, even if frames remain below.
- **A lower frame's line number shows the call, not always the bug.** The trace says line 6, but the bad value was made on line 5. So read the code directly above each call too.

### Try it: `Totals`

```java run
import static java.lang.IO.println;

class Totals {
    static int sumFirst(int[] values, int count) {
        int sum = 0;
        for (int i = 0; i < count; i++) {
            sum += values[i];
        }
        return sum;
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        int[] week = {5, 3, 8, 2};
        println("total: " + Totals.sumFirst(week, 4));
        println("total: " + Totals.sumFirst(week, 5));
    }
}
```

**Output** *(prints one line, then a thrown exception):*
```
total: 18
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 4 out of bounds for length 4
	at Totals.sumFirst(Main.java:7)
	at Main.main(Main.java:18)
```

In C, `values[4]` would quietly read whatever memory sits after the array, which is undefined behaviour. Java checks every array access and throws instead.

1. Which frame and line made the bad value, and what was it?
2. Write a breakpoint condition for line 7 that stops only on the failing iteration, for *any* array and *any* count.
3. Predict what the debugger's Variables pane shows when it stops.

<details>
<summary>Answers</summary>

1. `main`, on line 18, passed `5` as `sumFirst`'s `count`, for an array of length 4. `sumFirst` itself did only what `count` told it to.
2. `i >= values.length`. A condition like `i == 4` describes this run's numbers, not the failure. Chapter 5 explains why that matters.
3. `count = 5`, `i = 4`, `sum = 18` and `values = int[4]`. Click the `main` frame, and you see it paused on line 18, the second call.

</details>

---

## Chapter 3: Chained Exceptions

### The root cause is the last `Caused by`

Code often catches a low-level exception and throws a higher-level one that carries the first as its **cause**. Here, a configuration loader expects a port number, but it meets `"8O8O"`, with the letter O instead of zero:

```java run
import static java.lang.IO.println;

class Config {
    static int loadPort(String text) {
        try {
            return Integer.parseInt(text);
        } catch (NumberFormatException e) {                               // catch the low-level problem...
            throw new IllegalStateException("bad port in config", e);     // ...and wrap it, keeping it as the cause
        }
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        int port = Config.loadPort("8O8O");                               // the letter O, not zero
        println("port " + port);
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.lang.IllegalStateException: bad port in config
	at Config.loadPort(Main.java:8)
	at Main.main(Main.java:16)
Caused by: java.lang.NumberFormatException: For input string: "8O8O"
	at java.base/java.lang.NumberFormatException.forInputString(NumberFormatException.java:67)
	at java.base/java.lang.Integer.parseInt(Integer.java:565)
	at java.base/java.lang.Integer.parseInt(Integer.java:662)
	at Config.loadPort(Main.java:6)
	... 1 more
```

- **The root cause is the last `Caused by`**: the input `"8O8O"`. The top line says only "bad port". Wrapping is the parcel's packing slip saying "damaged in transit". The slip underneath says *why*.
- **`... 1 more`** means that the remaining frame is identical to the bottom frame of the exception above it, so Java doesn't repeat it. Here it stands for `Main.main(Main.java:16)`. The `Throwable` documentation describes this shorthand. It appears in the common case where code throws the wrapping exception from the same method that caught the cause <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Throwable.html" target="_blank" rel="noopener noreferrer"><abbr title="java.lang.Throwable, Java SE 25 API, printStackTrace()">[3]</abbr></a>.
- **`java.base/`** names the module the JDK class lives in. JDK line numbers such as `Integer.java:565` change between Java versions. These are from JDK 25.

### Try it: `Importer`

```java run
import static java.lang.IO.println;

class Importer {
    static int importAll(String[] lines) {
        int total = 0;
        for (int i = 0; i < lines.length; i++) {
            try {
                total += parseAmount(lines[i]);
            } catch (NumberFormatException e) {
                throw new IllegalArgumentException("line " + (i + 1) + " is invalid", e);
            }
        }
        return total;
    }

    static int parseAmount(String text) {
        return Integer.parseInt(text);
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        String[] lines = {"10", "20", " 42", "7"};
        println("total: " + Importer.importAll(lines));
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.lang.IllegalArgumentException: line 3 is invalid
	at Importer.importAll(Main.java:10)
	at Main.main(Main.java:25)
Caused by: java.lang.NumberFormatException: For input string: " 42"
	at java.base/java.lang.NumberFormatException.forInputString(NumberFormatException.java:67)
	at java.base/java.lang.Integer.parseInt(Integer.java:565)
	at java.base/java.lang.Integer.parseInt(Integer.java:662)
	at Importer.parseAmount(Main.java:17)
	at Importer.importAll(Main.java:8)
	... 1 more
```

1. What is the root cause, and what exactly is wrong with the input?
2. Where was the bad value made?
3. What does `... 1 more` stand for?

<details>
<summary>Answers</summary>

1. `NumberFormatException: For input string: " 42"`. The string has a leading space, and `Integer.parseInt` doesn't trim whitespace.
2. In `main`, on **line 24**, where the array is written. The trace shows `main` at line 25, because that's the call it's waiting on. The value was made one line above.
3. `at Main.main(Main.java:25)`, the bottom frame shared with the exception above.

In real systems, input files often contain stray spaces. Experienced teams clean or validate data where it *enters* the program, as they read each line. They don't let it travel three calls deep and fail inside a library.

</details>

---

## Chapter 4: What Run and Debug Really Do

### Pressing Run

An **IDE** (integrated development environment), such as IntelliJ IDEA, puts your editor, compiler, runner and debugger in one window. Nothing new happens underneath: the compiler and the JVM are the same ones you use in a terminal.

```mermaid
flowchart LR
  R["You press Run"] --> B["Build:<br/>javac compiles the<br/>changed .java files"]
  B --> C[".class files in the<br/>output folder"]
  C --> J["java, with the options<br/>from the run configuration"]
  J --> O["The Console shows the output<br/>and any stack trace"]
```

The only thing the IDE adds is the **run configuration**: a saved recipe for launching one program (Run ▸ Edit Configurations…). Each field becomes part of a `java` command:

| Field in the run configuration | What it becomes |
| --- | --- |
| JDK: `25` | which `java` program runs, such as `/…/jdk-25/bin/java` |
| VM options: `-Xmx256m -XX:+PrintCompilation` | options for the JVM, placed **before** the class name |
| (the classpath, set by the IDE) | `-classpath …/out/production/my-project` |
| Main class: `Main` | the class whose `main` runs |
| Program arguments: `art 5` | placed **after** the class name, so `args[0]` is `"art"` and `args[1]` is `"5"` |
| Working directory: the project folder | the folder the process starts in, where a relative path such as `"scores.txt"` is resolved |
| Before launch: Build | recompile changed files before every run |

**Before launch: Build** removes a whole class of confusion. In a terminal, `java Main` runs whatever `Main.class` you compiled last, even if you've edited `Main.java` since. Then the line numbers in a trace point at code that no longer exists. The IDE recompiles first, so the code that runs is always the code you see.

Since version 2025.3, IntelliJ IDEA ships as a single download, in place of the old Community and Ultimate editions. Its free features cover everything in this deep dive <a href="https://lp.jetbrains.com/intellij-idea-unified-faq/" target="_blank" rel="noopener noreferrer"><abbr title="JetBrains, Unified IntelliJ IDEA FAQ">[4]</abbr></a>.

### Putting an option in the wrong box

The VM options box and the program arguments box are easy to mix up, and each mistake fails differently. Suppose you want a 256 MB heap (`-Xmx256m`) and a program that reads the file named in `args[0]`, `march.csv`:

- **`march.csv` in VM options:** it lands before the class name, so the JVM takes it as the name of the class to run:

  ```text
  $ java march.csv Main
  Error: Could not find or load main class march.csv
  Caused by: java.lang.ClassNotFoundException: march.csv
  ```

- **`-Xmx256m` in Program arguments:** the program runs normally, but the option arrives as `args[0]`, a plain string. The JVM never sees it, and nothing warns you.

### Pressing Debug

When you press Debug instead of Run, the IDE adds one option to the `java` command: `-agentlib:jdwp=…` <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html" target="_blank" rel="noopener noreferrer"><abbr title="The java command, JDK 25 documentation, -agentlib">[5]</abbr></a>. That loads a debugging **agent** into the JVM. The agent speaks **JDWP**, the Java Debug Wire Protocol, over a local socket <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/jdwp/jdwp-spec.html" target="_blank" rel="noopener noreferrer"><abbr title="Java Debug Wire Protocol, Java SE 25">[6]</abbr></a>. The IDE and your program are two separate processes in conversation:

```mermaid
sequenceDiagram
  participant I as IntelliJ (the debugger)
  participant V as Your program's JVM
  I->>V: launches java -agentlib:jdwp=… Main
  I->>V: set a breakpoint at Main.java line 14
  V-->>I: thread main reached line 14 and is suspended
  I->>V: what are the variables in frame 0?
  V-->>I: scores = int[0], sum = 0
  I->>V: step over (F8)
  V-->>I: suspended again on the next line
```

The JVM does the stopping and the reading. The IDE only asks and displays.

If you know `gdb`: it sets a breakpoint by patching a trap instruction into your machine code. In Java, the JVM itself watches for the line.

A breakpoint can also land in a method the JIT has already compiled. Then HotSpot throws the compiled code away and runs that method in the interpreter again. It's the same **deoptimization** that the [interpreter and JIT deep dive](/synapse/programming-languages/java/deep-dives/interpreter-jit-and-class-loading) shows happening on its own.

### Debug information: `javac -g`

`gcc -g` stores variable names so `gdb` can show them, and `javac -g` does the same <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/javac.html" target="_blank" rel="noopener noreferrer"><abbr title="The javac command, JDK 25 documentation, -g">[7]</abbr></a>. Java's helpful `NullPointerException` messages use them too <a href="https://openjdk.org/jeps/358" target="_blank" rel="noopener noreferrer"><abbr title="JEP 358: Helpful NullPointerExceptions">[8]</abbr></a>. By default, `javac` keeps line numbers but not local variable names, and Synapse's Run button compiles with plain `javac`:

```java run
import static java.lang.IO.println;

class Main {
    public static void main(String[] args) {
        String name = args.length > 0 ? args[0] : null;   // Run passes no arguments, so name is null
        println(name.length());
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "String.length()" because "<local1>" is null
	at Main.main(Main.java:6)
```

Without the names, the JVM knows only that the value came from local-variable slot 1 (slot 0 is `args`). Compile the same file with `-g`, and the message names the variable:

```text
$ javac -g Main.java
$ java Main
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "String.length()" because "name" is null
	at Main.main(Main.java:6)
```

IntelliJ, Gradle and Maven compile with debug information on by default, so you'll see the variable names there.

---

## Chapter 5: Breakpoints That Stop at the Right Moment

### Kinds of breakpoint

| Kind | How to set it in IntelliJ | Use it when |
| --- | --- | --- |
| Line | click the gutter left of the line (a red dot appears) | you want to stop at that line |
| Conditional | right-click the red dot and type a condition, such as `i >= values.length`; the dot gains a small **?** | only one hit out of many matters |
| Exception | Run ▸ View Breakpoints ▸ **+** ▸ Java Exception Breakpoints, then a class name | you want to stop the moment it's thrown, before the stack unwinds |
| Non-suspending (a logpoint) | a breakpoint with Suspend turned off and "Evaluate and log" set | you want to print a value without editing code |

The full list of options is in IntelliJ's breakpoint documentation <a href="https://www.jetbrains.com/help/idea/using-breakpoints.html" target="_blank" rel="noopener noreferrer"><abbr title="IntelliJ IDEA documentation, Breakpoints">[9]</abbr></a>.

### Stepping

Say you're paused on line 5 of `Grades`, `int avg = average(scores);` <a href="https://www.jetbrains.com/help/idea/debugging-code.html" target="_blank" rel="noopener noreferrer"><abbr title="IntelliJ IDEA documentation, Debug code">[10]</abbr></a>:

| Action | What happens |
| --- | --- |
| Step Over (F8) | run `average()` completely and stop on line 6 |
| Step Into (F7) | enter `average()` and stop on its first line |
| Step Out (⇧F8) | finish `printReport` and stop in `main`, on the line that called it |
| Run to Cursor | run until the line your text cursor is on |
| Resume | run until the next breakpoint, or the end |

While the program is paused, you have three tools:

- The **Frames** list shows the call stack, newest on top.
- The **Variables** pane shows the variables of one frame. Click any frame to see *its* variables.
- **Evaluate Expression** runs any Java expression right there. It runs real code, so if you evaluate something that changes state, you change your program.

| Action | macOS | Windows / Linux |
| --- | --- | --- |
| Run / Debug | ⌃R / ⌃D | Shift+F10 / Shift+F9 |
| Toggle line breakpoint | ⌘F8 | Ctrl+F8 |
| View all breakpoints | ⌘⇧F8 | Ctrl+Shift+F8 |
| Step Over / Into / Out | F8 / F7 / ⇧F8 | F8 / F7 / Shift+F8 |
| Run to Cursor | ⌥F9 | Alt+F9 |
| Resume | ⌘⌥R | F9 |
| Evaluate Expression | ⌥F8 | Alt+F8 |

These are the default keymaps. Confirm yours in Settings ▸ Keymap. On a Mac, the F keys may need Fn.

In the Console, each `(Main.java:14)` in a stack trace is a link to that line. For a trace copied from a log file, Find Action ▸ "Analyze Stack Trace" turns it into the same links.

### Conditional breakpoints

A condition is a Java expression that is **true or false**, built from the variables that exist on that line. Each time the thread reaches the line, the JVM pauses it and the debugger evaluates the condition. The thread stays paused only if the result is true.

**A good condition describes the failure, not the numbers you happen to see in one run.** In `Totals`, `i == 4` works for that one array. Now picture a 6-element array with `count = 7`. `i == 4` stops on a perfectly valid iteration, and runs straight past the failing one at `i == 6`. The condition `i >= values.length` stops exactly when the next read would fail, for any array and any count.

**Cover both ends when you can.** `index < 0 || index >= songs.length` catches an index that's too small as well as one that's too big. `||` stops early: if the left side is true, the right side never runs.

**A breakpoint with no condition stops on every hit.** In a loop that runs 10,000 times, a condition is the difference between one stop and an afternoon of clicking.

**Conditions aren't free.** The thread stops at the line on *every* pass while the debugger checks the condition. So a conditional breakpoint inside a busy loop can slow the program a lot.

### Exception breakpoints

You can make the debugger pause the moment an `ArrayIndexOutOfBoundsException` is thrown, without knowing which line will throw it. Press Debug, and it pauses on the throwing line *before* the stack unwinds. Every frame is still there to inspect.

| | Conditional line breakpoint | Exception breakpoint |
| --- | --- | --- |
| What you choose | a **place**: one line, plus a condition | an **event**: "an exception of this class was thrown" |
| Do you need to know the line? | yes | no: it stops wherever the throw happens |
| What it can catch | any state you can describe, even a wrong value that never throws | only problems that throw an exception |
| Cost | the thread stops at the line on every pass while the condition is checked | almost nothing until an exception is actually thrown |

**How it works underneath:** over the JDWP connection, the IDE registers interest in an *event*, "exceptions of this class", rather than in a location. When your JVM throws one, it pauses the thread. It reports where the exception was thrown, and where it will be caught, or that nothing will catch it. The IDE then decides whether to stay paused, based on two checkboxes:

- **Uncaught exceptions:** the ones that will end the thread. This is usually what you want.
- **Caught exceptions:** the ones that some `catch` block will handle. Use this carefully, because the JDK throws and catches exceptions internally as part of normal work. Class loading, for example, asks one class loader after another, and each miss throws a `ClassNotFoundException` that the next one catches. The breakpoint's **Class filters** option limits it to your own package.

**Exceptions come in families.** `ArrayIndexOutOfBoundsException` is one type of `IndexOutOfBoundsException`, and so is `StringIndexOutOfBoundsException`. A breakpoint on `IndexOutOfBoundsException` stops on all of them.

```mermaid
flowchart TD
  A{"Does the bug throw<br/>an exception?"} -->|yes| B{"Do you know which<br/>line throws it?"}
  A -->|"no: it's a wrong value"| C["Conditional line breakpoint<br/>that describes the wrong value"]
  B -->|no| D["Exception breakpoint<br/>on that exception class"]
  B -->|yes| E["Line breakpoint with a condition<br/>that describes the failure"]
```

Only a condition can catch a bug that never throws, such as an average that comes out negative.

---

## Chapter 6: Case Study: A Playlist That Crashes on Purpose

**The exercise:** write a program whose crash ends with exactly this trace (the line numbers are up to you):

```text
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 5 out of bounds for length 5
	at Playlist.songAt(Main.java:__)
	at Playlist.playNext(Main.java:__)
	at Main.main(Main.java:__)
```

The rules:

- There are five song names in a `String[]`.
- `main` calls `playNext`, which calls `songAt`, which only returns `songs[index]`.
- At least two lines starting `now playing: ` print before the crash.
- `playNext` must **make** the bad index. `main` must not hand it over ready-made.

### First attempt: let chance make the bad index

```java run
// expects-nondeterministic: Math.random picks a different index on every run
// ⚠️ ANTI-PATTERN — a crash that depends on chance cannot be predicted or debugged.  Do not copy it.
import static java.lang.IO.println;

class Playlist {
    static String playNext(String[] songs) {
        int randomIndex = (int) (Math.random() * 10);    // 0 to 9: half of them are past the end
        return songAt(songs, randomIndex);
    }

    static String songAt(String[] songs, int index) {
        return songs[index];
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        String[] songs = {"song 1", "song 2", "song 3", "song 4", "song 5"};
        for (int i = 0; i < 20; i++) {
            println("now playing: " + Playlist.playNext(songs));
        }
        println("no crash in 20 calls");
    }
}
```

**Output** *(illustrative — a different crash on almost every run; this is one real run):*
```
now playing: song 4
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 6 out of bounds for length 5
	at Playlist.songAt(Main.java:12)
	at Playlist.playNext(Main.java:8)
	at Main.main(Main.java:21)
```

`Math.random()` returns a `double` from 0.0 up to, but not including, 1.0 <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html#random()" target="_blank" rel="noopener noreferrer"><abbr title="java.lang.Math.random(), Java SE 25 API">[11]</abbr></a>. Multiplying by 10 gives 0.0 up to 9.99…, and the `(int)` cast cuts off the fraction. So the index is a whole number from 0 to 9, and each is equally likely:

```text
index:   0    1    2    3    4  |  5    6    7    8    9
songs: [s 1][s 2][s 3][s 4][s 5]|  past the end → exception
```

Half the possible values are past the end, so **every** call has a 50% chance of crashing. That gives the odds for one run of the program:

| What a run prints | Chance |
| --- | --- |
| a crash on the first call, no `now playing` lines | 1 in 2 |
| exactly 1 line, then the crash | 1 in 4 |
| 2 or more lines, then the crash | just under 1 in 4 |
| all 20 lines and no crash | about 1 in a million |
| **the target: 2 or more lines, then `Index 5`** | **about 1 in 20** |

Only 1 crash in 5 says `Index 5`. The rest say 6, 7, 8 or 9. Run it a few times, and you'll rarely see the target.

**This is why randomness and debugging don't mix.** You can't predict a program whose output depends on chance, and you can't debug a crash you can't make happen again. A prediction such as "it prints some random song, then crashes" can never be wrong, so it can never tell you anything.

At work, a bug that appears in 5% of runs can take days to pin down. A test that sometimes passes and sometimes fails with no code change is called a **flaky test**, and it's one of the most expensive problems a team can have. The standard cure is to find the input you don't control, whether it's chance or the clock, and replace it with one you do.

### Second attempt: the same output every run

```java run
import static java.lang.IO.println;

class Playlist {
    static void playNext(String[] songs, int currentIndex) {
        int nextIndex = currentIndex + 1;                // the bad value is made here, in playNext
        String nextSong = songAt(songs, nextIndex);
        println("now playing: " + nextSong);
    }

    static String songAt(String[] songs, int index) {
        return songs[index];
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        String[] songs = {"song 1", "song 2", "song 3", "song 4", "song 5"};
        Playlist.playNext(songs, 2);                     // all three are valid indexes for 5 songs
        Playlist.playNext(songs, 3);
        Playlist.playNext(songs, 4);                     // the last song: "next" is past the end
    }
}
```

**Output** *(prints two lines, then a thrown exception):*
```
now playing: song 4
now playing: song 5
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 5 out of bounds for length 5
	at Playlist.songAt(Main.java:11)
	at Playlist.playNext(Main.java:6)
	at Main.main(Main.java:21)
```

This program is deterministic: it does the same thing on every run. So you can predict its output exactly, line numbers included, before you run it. It's also a realistic bug: "play the song after the current one" breaks only when the current song is the last one.

That's an **off-by-one at the end of a list**: the logic is right everywhere except at the boundary. A real music app has to decide what happens there. It either wraps round to the first song, or it stops.

`playNext` calls `songAt`, which is declared *below* it. C would reject that without a declaration first, because a C compiler reads top to bottom. `javac` reads the whole class before it checks any calls. So methods can go in any order, and many teams put the big-picture method first.

### Inside the debugger

Set a breakpoint on line 11 with the condition `index < 0 || index >= songs.length`, then press Debug:

- **It pauses once**, on the third call.
- **The Console shows two `now playing` lines.** In `println("now playing: " + nextSong)`, nothing prints until `songAt` has returned. On the failing call it never returns, so `println` never starts. That's also why no `println` frame appears in the trace.
- **Clicking each frame in the Frames list shows its own variables.** This is what a real IntelliJ session showed, relabelled with the line numbers of the program above:

<svg xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto" viewBox="0 0 760 330" width="760" font-family="Helvetica, Arial, sans-serif" role="img" aria-label="The debugger's Variables pane for each of the three frames, paused in songAt">
  <rect x="1" y="1" width="758" height="328" rx="12" fill="#fbfcfe" stroke="#cbd5e0"/>
  <text x="24" y="34" font-size="16" font-weight="bold" fill="#1f2933">Variables pane, after clicking each frame (paused on line 11)</text>
  <rect x="20" y="52" width="232" height="200" rx="8" fill="#fde8e4" stroke="#c0392b" stroke-width="2"/>
  <text x="34" y="78" font-size="14" font-weight="bold" fill="#7b241c">songAt : 11</text>
  <text x="34" y="106" font-size="12" fill="#1f2933" font-family="Menlo, Consolas, monospace">songs = {String[5]<tspan fill="#1d6b62" font-weight="bold">@1200</tspan>}</text>
  <text x="34" y="128" font-size="12" fill="#1f2933" font-family="Menlo, Consolas, monospace">index = 5</text>
  <text x="34" y="158" font-size="12" fill="#4a5568" font-style="italic">evaluated by the IDE:</text>
  <text x="34" y="178" font-size="12" fill="#1f2933" font-family="Menlo, Consolas, monospace">songs[index] =</text>
  <text x="34" y="198" font-size="12" fill="#c0392b" font-family="Menlo, Consolas, monospace">Invalid array range:</text>
  <text x="34" y="216" font-size="12" fill="#c0392b" font-family="Menlo, Consolas, monospace">5 to 5</text>
  <rect x="264" y="52" width="232" height="200" rx="8" fill="#eaf0f8" stroke="#4a6fa5" stroke-width="2"/>
  <text x="278" y="78" font-size="14" font-weight="bold" fill="#24415f">playNext : 6</text>
  <text x="278" y="106" font-size="12" fill="#1f2933" font-family="Menlo, Consolas, monospace">songs = {String[5]<tspan fill="#1d6b62" font-weight="bold">@1200</tspan>}</text>
  <text x="278" y="128" font-size="12" fill="#1f2933" font-family="Menlo, Consolas, monospace">currentIndex = 4</text>
  <text x="278" y="150" font-size="12" fill="#1f2933" font-family="Menlo, Consolas, monospace">nextIndex = 5</text>
  <text x="278" y="180" font-size="12" fill="#4a5568" font-style="italic">nextSong is not listed:</text>
  <text x="278" y="198" font-size="12" fill="#4a5568" font-style="italic">its scope starts only after</text>
  <text x="278" y="216" font-size="12" fill="#4a5568" font-style="italic">songAt returns</text>
  <rect x="508" y="52" width="232" height="200" rx="8" fill="#eaf0f8" stroke="#4a6fa5" stroke-width="2"/>
  <text x="522" y="78" font-size="14" font-weight="bold" fill="#24415f">main : 21</text>
  <text x="522" y="106" font-size="12" fill="#1f2933" font-family="Menlo, Consolas, monospace">args = {String[0]}</text>
  <text x="522" y="128" font-size="12" fill="#1f2933" font-family="Menlo, Consolas, monospace">songs = {String[5]<tspan fill="#1d6b62" font-weight="bold">@1200</tspan>}</text>
  <text x="24" y="282" font-size="13" fill="#1f2933">The same <tspan fill="#1d6b62" font-weight="bold">@1200</tspan> in all three frames: one array, with three variables referring to it.</text>
  <text x="24" y="306" font-size="13" fill="#1f2933">The ID is handed out per debug session; another session showed @1114 for the same array.</text>
</svg>

The frames hold different variables, but `songs` in every frame is the same object. Three things in that picture deserve a closer look.

**The `@` number is an ID, not an address.** In C, you might print a pointer with `%p`. Java's garbage collector can move objects around in memory, so an address wouldn't stay valid. Instead, the debugger gives each object an ID. Equal IDs in one session mean the same object, but you can't compare IDs from *different* sessions.

**Why `nextSong` is missing.** With debug information on, `javac` records each local variable's **scope**: the stretch of bytecode where it exists. `nextSong`'s scope begins once its value has been stored, which can't happen until `songAt` returns. While the program is paused inside `songAt`, the variable doesn't exist yet.

**Two messages for one array access.** The program's own error says `Index 5 out of bounds for length 5`. The debugger showed `Invalid array range: 5 to 5` for `songs[index]`. They come from different places:

- **The program's message** comes from your JVM. It runs the bytecode on line 11, which checks the index before it reads the array.
- **The debugger's message** comes from the IDE's side. To show `songs[index]`, IntelliJ doesn't run your line 11. It asks the paused JVM, over JDWP, for "1 element starting at index 5". The JDK's debugger library, JDI (the Java Debug Interface), rejects that request in its own words <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/jpda/jpda.html" target="_blank" rel="noopener noreferrer"><abbr title="Java Platform Debugger Architecture, Java SE 25">[12]</abbr></a>. Your program never sees that exception. It crashes only when you press Resume and line 11 runs.

### Edge cases at the boundary

Because `nextIndex = currentIndex + 1`, the program fails when `currentIndex >= songs.length - 1` or `currentIndex < -1`. Try three cases, one per run, since the first uncaught exception ends the program. Before each run, predict the exception's first line and the top frame.

| Case | `songs` in `main` | the one call in `main` |
| --- | --- | --- |
| A | `{}` (empty) | `Playlist.playNext(songs, -1)` |
| B | `null` | `Playlist.playNext(songs, 0)` |
| C | the five songs | `Playlist.playNext(songs, -2)` |

<details>
<summary>Answers</summary>

- **A:** `ArrayIndexOutOfBoundsException: Index 0 out of bounds for length 0`, thrown in `songAt`. Every index is out of bounds for an empty array, even 0.
- **B:** `NullPointerException: Cannot load from object array because "<parameter1>" is null`, thrown in `songAt`. There's no array at all, so there's nothing to check the index against. If you compile with `javac -g`, the message names it: `because "songs" is null`.
- **C:** `ArrayIndexOutOfBoundsException: Index -1 out of bounds for length 5`, thrown in `songAt`. Unlike C, Java rejects negative indexes too.

</details>

---

## Chapter 7: Stack Traces in Production

### Logs, not debuggers

**In production, you rarely get a debugger. You get logs.** In a web server, an uncaught exception doesn't kill the server. The framework catches it, returns an HTTP 500 error to that one user, writes the stack trace to the log and carries on serving everyone else.

Those traces are often 100 frames or more, mostly framework code. Find the first frame in your own package (`com.shop.orders`, say) and the last `Caused by`.

**Log the whole exception.** Code that logs only `e.getMessage()` throws the stack trace away. And as the next section shows, the message can even be `null`.

### Exceptions with no stack trace

Some production logs fill with thousands of lines that say only `java.lang.NullPointerException`: no message, no frames. Here's how that happens. This program throws an `ArithmeticException` 200,000 times from one small method, and counts the ones that arrive with no frames:

```java run
// expects-nondeterministic: when C2 compiles divide depends on timing, so the counts vary per run
import static java.lang.IO.println;

class FastThrow {
    static int divide(int a, int b) {
        return a / b;                                    // b is always 0 here, so this always throws
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        int withoutTrace = 0;
        int firstAt = -1;
        for (int i = 0; i < 200_000; i++) {
            try {
                FastThrow.divide(i, 0);
            } catch (ArithmeticException e) {            // catch it so the loop keeps going
                if (e.getStackTrace().length == 0) {     // an exception with no frames at all
                    withoutTrace++;
                    if (firstAt < 0) {
                        firstAt = i;
                        println("first trace-less exception at throw " + i + ", message = " + e.getMessage());
                    }
                }
            }
        }
        println("thrown: 200000, without a stack trace: " + withoutTrace);
    }
}
```

**Output** *(illustrative — the counts vary per run; this is one real run on JDK 25):*
```
first trace-less exception at throw 1125, message = null
thrown: 200000, without a stack trace: 155867
```

Here is the same program under different JVM flags, with three default runs and one run of each of the others:

| Run on JDK 25 | First exception with no trace | Exceptions with no trace (of 200,000) |
| --- | --- | --- |
| default | after 1,108 to 1,149 throws | 154,860 to 155,867 |
| interpreter only (`-Xint`) | never | 0 |
| C1 compiler only (`-XX:TieredStopAtLevel=1`) | never | 0 |
| `-XX:-OmitStackTraceInFastThrow` | never | 0 |

Once HotSpot's optimizing compiler, C2, had compiled `divide`, it stopped building new exceptions there. Instead, it threw a preallocated one with **no stack trace and no message**. HotSpot's source describes the flag that controls this as omitting "backtraces for some 'hot' exceptions in optimized code" <a href="https://github.com/openjdk/jdk25u/blob/master/src/hotspot/share/runtime/globals.hpp" target="_blank" rel="noopener noreferrer"><abbr title="OpenJDK 25 source, src/hotspot/share/runtime/globals.hpp, OmitStackTraceInFastThrow">[13]</abbr></a>. The interpreter and C1 never do it.

It applies only to exceptions the JVM throws by itself:

- dereferencing `null`
- integer division by zero
- a bad array index
- a bad cast
- storing the wrong type into an array

An exception your code creates with `throw new …` always keeps its trace.

There are two ways to find the source:

1. **Search the logs for the first occurrences**, from before the code got hot. Those still have full traces. This fails if old log files have already been deleted on schedule (log rotation).
2. **Restart one instance with `-XX:-OmitStackTraceInFastThrow`.** Every throw then builds a full trace again. That costs real CPU if it happens thousands of times a second. So try it first on a **canary**: one instance out of many, which takes a change before the rest.

### Watching changes what you watch

**Pausing changes behaviour.** IntelliJ's default breakpoint suspends *all* threads. While you study a variable, timeouts elsewhere can fire, and timing-dependent bugs can vanish. A bug that disappears when you observe it is nicknamed a **heisenbug**. Logs and thread dumps don't hold your program at a line like that.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Never open a debug port in production.** You can start a JVM with `-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005`, which lets an IDE attach to it. That's handy for a container on your own laptop.

In production, one breakpoint freezes real users' requests. And a JDWP port has no authentication: anyone who can reach it can run code inside your JVM.

</div>

### Common traps

| Trap | What it looks like | The habit that avoids it |
| --- | --- | --- |
| Stopping at the top frame | "It failed in `sumFirst`, so the bug is in `sumFirst`" | Walk down the frames until you reach the one that *made* the bad value |
| Reading only the call line | Blaming line 6 when the value was made on line 5 | Read the lines just above each call too |
| Treating the first exception as the cause | Fixing "bad port" instead of `"8O8O"` | Go to the last `Caused by` |
| A condition that names this run's numbers | `i == 4` | Describe the failure: `i >= values.length` |
| A condition that isn't true or false | "index access songs[index]" | Write a boolean expression from the variables on that line |
| Forgetting to attach the condition | The breakpoint pauses on every call | Check the red dot shows a **?** before pressing Debug |
| A prediction that can't be wrong | "It prints some random song" | Predict exact lines, values and line numbers |
| Writing down expected values as observations | Filling in an `@` number without clicking the frame | Record only what the tool showed in this run, and label anything else as a guess |
| Debugging a program that depends on chance | Output changes from run to run | Make it deterministic first, so the bug happens every time |
| Line numbers that point at the wrong code | The trace describes an older version of the file | Recompile after every edit, or let the IDE build before launch |
| Options in the wrong box | `Could not find or load main class march.csv` | VM options before the class name, program arguments after it |
| "Works in the IDE, file not found in the terminal" | A relative path like `"scores.txt"` fails | Relative paths resolve from the working directory |
| Logging only the message | Logs with no trace, or a `null` message | Log the whole exception |

---

## ✅ Check yourself

```quiz
{"prompt": "A trace's top frame is priceAt(Main.java:10), and the next is printLast(Main.java:6). printLast computed the bad index on line 5. Where is the bug?", "options": ["priceAt, line 10", "printLast, line 5", "printLast, line 6", "main"], "answer": "printLast, line 5"}
```

```quiz
{"prompt": "In a chained stack trace, where is the root cause?", "options": ["The first line of the trace", "The top at line", "The last Caused by", "The frame marked ... 1 more"], "answer": "The last Caused by"}
```

```quiz
{"prompt": "A run configuration has -Xmx1g under Program arguments. What happens?", "options": ["The JVM starts with a 1 GB heap", "The JVM refuses to start", "The program runs, and args[0] is the string \"-Xmx1g\"", "javac rejects the program"], "answer": "The program runs, and args[0] is the string \"-Xmx1g\""}
```

```quiz
{"prompt": "A loop sometimes produces a negative average but never throws. Which breakpoint can catch it?", "options": ["An exception breakpoint on ArithmeticException", "A conditional line breakpoint whose condition describes the negative average", "A line breakpoint with no condition", "None: a debugger can only stop on exceptions"], "answer": "A conditional line breakpoint whose condition describes the negative average"}
```

```quiz
{"prompt": "Production logs fill with java.lang.NullPointerException lines that have no message and no frames. What is the most likely reason?", "options": ["The logger is misconfigured", "C2 compiled the throwing code and HotSpot now throws a preallocated exception without a trace", "The exception was thrown with throw new NullPointerException()", "The JVM ran out of memory"], "answer": "C2 compiled the throwing code and HotSpot now throws a preallocated exception without a trace"}
```

What does IntelliJ actually do when you press Run?

<details>
<summary>Show the answer</summary>

It compiles the changed `.java` files with `javac` ("Before launch: Build"). Then it starts `java` with everything saved in the run configuration: the JDK, VM options, classpath, main class, program arguments and working directory. Debug adds `-agentlib:jdwp=…` and connects to the JVM over JDWP.

</details>

Why doesn't the first, successful `printReport("math", …)` call appear in the `Grades` trace?

<details>
<summary>Show the answer</summary>

It had already returned. A stack trace records only the frames still on the stack at the moment of the throw, not the program's history.

</details>

Why does `javac -g` change a `NullPointerException` message from `"<local1>"` to `"name"`?

<details>
<summary>Show the answer</summary>

`-g` stores local variable names in the `.class` file, as `gcc -g` does for `gdb`. Without them, the JVM knows only the variable's slot number.

</details>

How would you debug a production error you can't reproduce?

<details>
<summary>Show the answer</summary>

1. **Start from the evidence you have.** Find the first frame in your own code and the last `Caused by`. Look for the earliest occurrence in the logs, which still has a full trace.
2. **Make the failure reproducible** before you reach for a debugger. Often that means capturing the input that caused it and replaying it in a test.

Never attach a debugger to a production JVM.

</details>

Why can't you usefully predict or debug the random-index `Playlist`, and what's the general fix?

<details>
<summary>Show the answer</summary>

Its output depends on chance. Each call crashes half the time, and the target output appears in only about 1 run in 20. Replace the input you can't control with one you can, so the program behaves the same way every time.

</details>

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 15.17.2 "Division Operator /" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.17.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.17.2</a>
2. *The Java Language Specification, Java SE 25*, Section 15.10.4 "Run-Time Evaluation of Array Access Expressions" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.10.4" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.10.4</a>
3. `java.lang.Throwable`, Java SE 25 API (stack traces, causes and the `... n more` notation) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Throwable.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Throwable.html</a>
4. JetBrains, *Unified IntelliJ IDEA FAQ* — <a href="https://lp.jetbrains.com/intellij-idea-unified-faq/" target="_blank" rel="noopener noreferrer">https://lp.jetbrains.com/intellij-idea-unified-faq/</a>
5. *The java command*, JDK 25 documentation (`-agentlib`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html</a>
6. *Java Debug Wire Protocol*, Java SE 25 — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/jdwp/jdwp-spec.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/jdwp/jdwp-spec.html</a>
7. *The javac command*, JDK 25 documentation (`-g`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/javac.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/man/javac.html</a>
8. JEP 358: Helpful NullPointerExceptions — <a href="https://openjdk.org/jeps/358" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/358</a>
9. IntelliJ IDEA documentation, *Breakpoints* — <a href="https://www.jetbrains.com/help/idea/using-breakpoints.html" target="_blank" rel="noopener noreferrer">https://www.jetbrains.com/help/idea/using-breakpoints.html</a>
10. IntelliJ IDEA documentation, *Debug code* — <a href="https://www.jetbrains.com/help/idea/debugging-code.html" target="_blank" rel="noopener noreferrer">https://www.jetbrains.com/help/idea/debugging-code.html</a>
11. `java.lang.Math.random()`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html#random()" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html#random()</a>
12. *Java Platform Debugger Architecture*, Java SE 25 — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/jpda/jpda.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/jpda/jpda.html</a>
13. OpenJDK 25 source, `src/hotspot/share/runtime/globals.hpp` (`OmitStackTraceInFastThrow`) — <a href="https://github.com/openjdk/jdk25u/blob/master/src/hotspot/share/runtime/globals.hpp" target="_blank" rel="noopener noreferrer">https://github.com/openjdk/jdk25u/blob/master/src/hotspot/share/runtime/globals.hpp</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.** Try two changes:

1. In the deterministic `Playlist`, change the last call to `Playlist.playNext(songs, 5)`. Predict the exact exception line and all three frames, line numbers included, before you press Run.
2. Change `Shop.printLast` so it prints the last price correctly. Predict what the trace looks like if `main` passes an empty array instead.

Then run them, and walk each trace like a parcel. Which frame packed the wrong item?

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. The last call becomes `Playlist.playNext(songs, 5)`**

The first two calls still play songs 4 and 5. The third makes `nextIndex = 6`, so the exception line reads `Index 6 out of bounds for length 5`. No line moved, so the frames keep the same line numbers: `songAt` at 11, `playNext` at 6 and `main` at 21.

The wrong item was packed twice. `main` passed `5`, which is already past the end, and `playNext` then added 1 to it on line 5. `songAt` only delivered the parcel:

```java run
import static java.lang.IO.println;

class Playlist {
    static void playNext(String[] songs, int currentIndex) {
        int nextIndex = currentIndex + 1;
        String nextSong = songAt(songs, nextIndex);
        println("now playing: " + nextSong);
    }

    static String songAt(String[] songs, int index) {
        return songs[index];
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        String[] songs = {"song 1", "song 2", "song 3", "song 4", "song 5"};
        Playlist.playNext(songs, 2);
        Playlist.playNext(songs, 3);
        Playlist.playNext(songs, 5);
    }
}
```

**Output** *(prints two lines, then a thrown exception):*
```
now playing: song 4
now playing: song 5
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 6 out of bounds for length 5
	at Playlist.songAt(Main.java:11)
	at Playlist.playNext(Main.java:6)
	at Main.main(Main.java:21)
```

**2. The fixed `printLast`, given an empty array**

The fix is `prices.length - 1`, and it prints `last price: 300` for the three prices. For an empty array, `lastIndex` becomes `-1`. So the trace reads `Index -1 out of bounds for length 0`, with the same three frames as before.

`printLast` packed the wrong item again. The last index of an array with no elements doesn't exist, so `printLast` must check for an empty array first:

```java run
import static java.lang.IO.println;

class Shop {
    static void printLast(int[] prices) {
        int lastIndex = prices.length - 1;
        println("last price: " + priceAt(prices, lastIndex));
    }

    static int priceAt(int[] prices, int index) {
        return prices[index];
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        Shop.printLast(new int[] {120, 45, 300});
        Shop.printLast(new int[] {});
    }
}
```

**Output** *(prints one line, then a thrown exception):*
```
last price: 300
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index -1 out of bounds for length 0
	at Shop.priceAt(Main.java:10)
	at Shop.printLast(Main.java:6)
	at Main.main(Main.java:18)
```

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
