---
title: "Why Does the Same Java Code Get Faster While It Runs? The Interpreter, the JIT and Lazy Class Loading"
summary: "A story-driven deep dive into what the JVM does after javac. Bytecode is the instruction set of a pretend CPU; the interpreter acts it out with prebuilt handlers; the JIT translates hot methods into machine code during the run, and throws that code away again when a bet goes wrong. Real -XX:+PrintCompilation output, a toy interpreter you can run, lazy class loading caught in the act, and what all of it means for deploys, version errors and benchmarks."
essential: false
prereqs: []
---

# Why Does the Same Java Code Get Faster While It Runs? The Interpreter, the JIT and Lazy Class Loading

Imagine you time a small job in Java: the same method, on the same input, eight times in a row. The answer is identical every time. The time is not. The first round takes about 700 microseconds, and by the eighth round the very same code takes about 130.

Nothing in your program changed between rounds, so something *underneath* your program did.

By the end of this deep dive, you'll know exactly what changed:

- who wrote the machine code your CPU ran in round 1
- who wrote different machine code for round 8
- why a missing class can hide in a running service for a week before it crashes

This deep dive builds on [What Java Is & Running Code](/synapse/programming-languages/java/first-steps/what-java-is-and-running-code), where you met `javac`, `.class` files and the `java` launcher, and on [Methods](/synapse/programming-languages/java/control-flow/methods). The [Java Memory Model & Performance](/synapse/programming-languages/java/advanced/the-java-memory-model-and-performance) lesson meets the JIT again later in the book, from the performance side. You don't need it first.

**You'll be able to:** say who writes the machine code the CPU runs at each moment of a Java program; read bytecode with `javap -c` and trace it on the operand stack; explain the difference between interpreting and compiling, and why the JVM does both; read a `-XX:+PrintCompilation` log, including `%` and `made not entrant`; explain deoptimization; predict when a class is loaded and when a missing one fails; and fix an `UnsupportedClassVersionError`.

## Contents

1. [The same loop gets five times faster](#chapter-1-the-same-loop-gets-five-times-faster)
2. [Who writes the machine code?](#chapter-2-who-writes-the-machine-code)
3. [The interpreter acts it out](#chapter-3-the-interpreter-acts-it-out)
4. [The JIT translates hot code](#chapter-4-the-jit-translates-hot-code)
5. [Classes load only when needed](#chapter-5-classes-load-only-when-needed)
6. [In production](#chapter-6-in-production)
7. [Check yourself](#-check-yourself)

---

## Chapter 1: The Same Loop Gets Five Times Faster

Here is the experiment. `work` does the same arithmetic every time it's called. `main` calls it eight times, and times each call:

```java run
import static java.lang.IO.println;

class Main {
    // The same small job, every round: mix some bits, 100,000 times.
    static long work(int n) {
        long sum = 0;
        for (int i = 0; i < n; i++) {
            sum += (i ^ (i >>> 3)) % 7;
        }
        return sum;
    }

    // ── Driver ──────────────────────────────────────────────
    public static void main(String[] args) {
        for (int round = 1; round <= 8; round++) {
            long start = System.nanoTime();
            long result = work(100_000);
            long micros = (System.nanoTime() - start) / 1_000;
            println("round " + round + ": " + micros + " µs (result " + result + ")");
        }
    }
}
```

**Output** *(illustrative — timings vary per machine and per run; this is one real run on JDK 25):*
```
round 1: 691 µs (result 300001)
round 2: 222 µs (result 300001)
round 3: 216 µs (result 300001)
round 4: 164 µs (result 300001)
round 5: 136 µs (result 300001)
round 6: 127 µs (result 300001)
round 7: 126 µs (result 300001)
round 8: 126 µs (result 300001)
```

The result never changes, but round 8 is more than five times faster than round 1. Now the control experiment. The flag `-Xint` tells the JVM to run "in interpreted-only mode" <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html" target="_blank" rel="noopener noreferrer"><abbr title="The java command, JDK 25 documentation, -Xint">[1]</abbr></a>, which switches off the thing that made round 8 fast. The sandbox can't pass JVM flags, so this is a terminal run of the same program:

```text
$ java -Xint Main
round 1: 793 µs (result 300001)
round 2: 790 µs (result 300001)
round 3: 789 µs (result 300001)
round 4: 789 µs (result 300001)
round 5: 792 µs (result 300001)
round 6: 819 µs (result 300001)
round 7: 849 µs (result 300001)
round 8: 816 µs (result 300001)
```

With `-Xint`, every round stays as slow as round 1. So round 1 is what Java costs *without* help, and rounds 2 to 8 show the help arriving. That help is the **JIT compiler** (just-in-time compiler). To see what it does, we first need to know what the CPU is running before it arrives.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **The story we'll use: a new cook in a busy kitchen.** On their first night, a new cook makes every dish by reading the recipe card, one step at a time. It works, but it's slow. After a few hundred orders for the same dish, the cook stops reading the card and sets up a prepared station for it. Everything is chopped, measured and in reach.

That dish now flies out. And the cook never fetches an ingredient from the storeroom until an order needs it. Keep this kitchen in mind: every part of the JVM in this deep dive has a place in it.

</div>

---

## Chapter 2: Who Writes the Machine Code?

### The CPU runs only one thing

A CPU runs exactly one thing: **machine code**. That's the bytes that encode instructions for one CPU family, such as x86-64 in most PCs, or ARM in Apple Silicon and phones. A CPU can't read Java source, and it can't read bytecode either.

So the useful question at every moment of a Java program is: **who wrote the machine code the CPU is running right now?**

When you installed "Java", you installed three things, nested inside each other:

<svg xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto" width="760" height="330" viewBox="0 0 760 330" font-family="Helvetica, Arial, sans-serif" role="img" aria-label="The JDK contains the runtime, which contains the JVM">
  <rect x="0" y="0" width="760" height="330" rx="14" fill="#fbfaf7" stroke="#d9d6cc"/>
  <rect x="20" y="20" width="720" height="290" rx="12" fill="#eaf0f8" stroke="#4a6fa5" stroke-width="2"/>
  <text x="38" y="48" font-size="17" font-weight="bold" fill="#24415f">JDK · Java Development Kit (what you installed)</text>
  <text x="38" y="72" font-size="13" fill="#24415f" font-family="Menlo, Consolas, monospace">developer tools: javac  java  jshell  javap  jar  jcmd  jlink …</text>
  <rect x="40" y="88" width="680" height="202" rx="10" fill="#f1ecf8" stroke="#6b5b95" stroke-width="2"/>
  <text x="58" y="114" font-size="15" font-weight="bold" fill="#47386b">Runtime ("JRE"): enough to run Java, not to compile it</text>
  <text x="58" y="136" font-size="13" fill="#47386b" font-family="Menlo, Consolas, monospace">standard library: java.lang  java.util  java.io  java.net …</text>
  <rect x="60" y="152" width="640" height="118" rx="10" fill="#e4f4f1" stroke="#2a9d8f" stroke-width="2"/>
  <text x="78" y="178" font-size="15" font-weight="bold" fill="#1d6b62">JVM · Java Virtual Machine (a native program, mostly C++)</text>
  <g font-size="13" fill="#1f2933" text-anchor="middle">
    <rect x="78" y="196" width="112" height="50" rx="8" fill="#ffffff" stroke="#2a9d8f"/>
    <text x="134" y="226">class loader</text>
    <rect x="202" y="196" width="112" height="50" rx="8" fill="#ffffff" stroke="#2a9d8f"/>
    <text x="258" y="226">verifier</text>
    <rect x="326" y="196" width="112" height="50" rx="8" fill="#ffffff" stroke="#2a9d8f"/>
    <text x="382" y="226">interpreter</text>
    <rect x="450" y="196" width="112" height="50" rx="8" fill="#ffffff" stroke="#2a9d8f"/>
    <text x="506" y="226">JIT compiler</text>
    <rect x="574" y="196" width="112" height="50" rx="8" fill="#ffffff" stroke="#2a9d8f"/>
    <text x="630" y="218">garbage</text>
    <text x="630" y="235">collector</text>
  </g>
</svg>

- **The JVM (Java Virtual Machine)** is a native program, written mostly in C++, that runs bytecode on your real CPU. Inside it are the class loader, the verifier, the interpreter, the JIT compiler and the garbage collector. This deep dive is about the class loader, the interpreter and the JIT compiler.
- **The runtime**, often called the **JRE** (Java Runtime Environment), is the JVM plus the standard library. It can *run* Java programs, but not compile them.
- **The JDK (Java Development Kit)** adds the developer tools, including the compiler, `javac`. If `java -version` works but `javac` is missing, you've installed only a runtime.

The JVM you're almost certainly running is **HotSpot**, the JVM inside the usual OpenJDK builds (Temurin, Oracle JDK, Corretto and others). Everything in this deep dive describes HotSpot.

### Three authors of machine code

Three candidates could have written the machine code, and they work at very different times:

```mermaid
flowchart LR
  cpp["C++ compiler<br/>(when the JDK was built)"] -->|"machine code"| jvm["the java program<br/>(the JVM, incl. the interpreter)"]
  you["your Main.java"] --> javac["javac<br/>(before the run)"]
  javac -->|"bytecode"| cls["Main.class on disk"]
  cls -->|"read as data"| jvm
  jvm -->|"JIT, during the run,<br/>for hot methods only"| mc["new machine code<br/>(in memory, the code cache)"]
```

| Who writes machine code | When | What that machine code is |
| --- | --- | --- |
| a C/C++ compiler | when the JDK was built, long before your program existed | the JVM itself, including the interpreter |
| `javac` | **never**: it writes only bytecode | nothing |
| the JIT compiler, inside the JVM | during your run, after a method has run many times | your hot methods |

The middle row surprises people who come from C, where `gcc` turns source straight into machine code. `javac` is a different compiler. It writes **bytecode**: instructions for a CPU that doesn't exist in hardware.

### What `javac` really makes

Take a method as small as a method can be:

```java run
import static java.lang.IO.println;

class Main {
    static int add(int a, int b) {
        return a + b;
    }

    // ── Driver ──────────────────────────────────────────────
    public static void main(String[] args) {
        int n = 1_000_000;                  // how many times to call add
        long total = 0;
        for (int i = 0; i < n; i++) {
            total += add(i, 1);             // use each result, so the JIT can't throw the work away
        }
        println("total = " + total);
    }
}
```

**Output:**
```
total = 500000500000
```

The JDK's disassembler, `javap`, shows what `javac` wrote into `Main.class`. With `-c`, it prints the bytecode of each method <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/javap.html" target="_blank" rel="noopener noreferrer"><abbr title="The javap command, JDK 25 documentation">[2]</abbr></a>. Here is `add`:

```text
$ javac Main.java
$ javap -c Main
  ...
  static int add(int, int);
    Code:
       0: iload_0
       1: iload_1
       2: iadd
       3: ireturn
  ...
```

That's four instructions, one byte each. The JVM is a **stack machine**: instead of using registers, its instructions push values onto an **operand stack** and pop them off again. Each method call also gets numbered **local-variable slots** for its parameters and locals <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.6" target="_blank" rel="noopener noreferrer"><abbr title="The Java Virtual Machine Specification, Java SE 25, Section 2.6 Frames">[3]</abbr></a>.

Here is `add(2, 3)`, one instruction at a time:

| Instruction | Operand stack afterwards | What happened |
| --- | --- | --- |
| (start) | empty | slot 0 holds 2 (`a`), slot 1 holds 3 (`b`) |
| `iload_0` | 2 | pushed slot 0 |
| `iload_1` | 2, 3 | pushed slot 1 |
| `iadd` | 5 | popped 2 and 3, pushed 5 |
| `ireturn` | (returns 5) | returned the top of the stack |

One line of source, `return a + b;`, became four instructions. The `i` in each name means `int`. There are matching `l`, `f`, `d` and `a` versions for `long`, `float`, `double` and object references <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.11.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Virtual Machine Specification, Java SE 25, Section 2.11.1 Types and the Java Virtual Machine">[4]</abbr></a>.

The first eight bytes of the `.class` file also record which Java version it was compiled for. Every class file starts with the magic number `CAFEBABE`, then a minor and a major version number <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Virtual Machine Specification, Java SE 25, Section 4.1 The ClassFile Structure">[5]</abbr></a>. A program can read its own class file and show you:

```java run
import java.io.DataInputStream;
import java.io.IOException;

import static java.lang.IO.println;

class Main {
    public static void main(String[] args) throws IOException {
        // Main.class is the bytecode javac just wrote. Read its first 8 bytes.
        try (var in = new DataInputStream(Main.class.getResourceAsStream("Main.class"))) {
            int magic = in.readInt();               // bytes 0-3
            int minor = in.readUnsignedShort();     // bytes 4-5
            int major = in.readUnsignedShort();     // bytes 6-7
            println("magic number: " + Integer.toHexString(magic).toUpperCase());
            println("class-file version: " + major + "." + minor);
            println("compiled for Java " + (major - 44));
        }
    }
}
```

**Output:**
```
magic number: CAFEBABE
class-file version: 69.0
compiled for Java 25
```

Major version 69 means Java 25, Java 21 is 65, and Java 8 is 52. Each feature release adds one, which is why `major - 44` gives the Java version. That number will matter in production (Chapter 6).

---

## Chapter 3: The Interpreter Acts It Out

### Interpreting means performing, not translating

In everyday English, an interpreter translates. In computing, an **interpreter performs**: it reads each instruction and does what it says. It produces no translation at all.

You already use one. When you run `bash backup.sh`, bash reads each line of the script and runs it. Your script never becomes machine code: the CPU runs *bash's* machine code the whole time, and your script only steers it. The JVM's interpreter is bash, and your bytecode is the script.

That's the new cook reading the recipe card. The card is not food, and reading it produces no food on its own. The cook's own skills (chop, stir, fry) do the work, and the card says only which skill comes next.

### A toy interpreter you can run

The best way to believe this is to build one. Here is a complete interpreter for the four instructions `add` needs. The opcode numbers (each instruction's code) are the real ones from the JVM specification <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-7.html" target="_blank" rel="noopener noreferrer"><abbr title="The Java Virtual Machine Specification, Java SE 25, Chapter 7 Opcode Mnemonics by Opcode">[6]</abbr></a>, and the input is the exact bytecode `javap` showed:

```java run
import java.util.Arrays;

import static java.lang.IO.println;

class ToyInterpreter {
    // The real JVM opcode numbers for the four instructions add needs.
    static final int ILOAD_0 = 0x1a, ILOAD_1 = 0x1b, IADD = 0x60, IRETURN = 0xac;

    static int run(int[] code, int[] locals) {
        int[] stack = new int[4];                  // the operand stack
        int sp = 0;                                // the next free slot on the stack
        for (int pc = 0; ; pc++) {                 // pc: which instruction comes next
            int op = code[pc];
            switch (op) {                          // one "handler" per opcode
                case ILOAD_0 -> stack[sp++] = locals[0];
                case ILOAD_1 -> stack[sp++] = locals[1];
                case IADD -> {
                    sp--;
                    stack[sp - 1] = stack[sp - 1] + stack[sp];
                }
                case IRETURN -> { }                // nothing to do here: it returns below
                default -> throw new IllegalStateException("unknown opcode " + op);
            }
            println(String.format("  %-8s stack %s", name(op), Arrays.toString(Arrays.copyOf(stack, sp))));
            if (op == IRETURN) {
                return stack[sp - 1];
            }
        }
    }

    static String name(int op) {
        return switch (op) {
            case ILOAD_0 -> "iload_0";
            case ILOAD_1 -> "iload_1";
            case IADD -> "iadd";
            case IRETURN -> "ireturn";
            default -> "?";
        };
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        int[] addBytecode = {0x1a, 0x1b, 0x60, 0xac};   // the four bytes javap showed for add
        int[] locals = {2, 3};                          // slot 0 = a, slot 1 = b
        println("acting out add(2, 3):");
        int result = ToyInterpreter.run(addBytecode, locals);
        println("result = " + result);
    }
}
```

**Output:**
```
acting out add(2, 3):
  iload_0  stack [2]
  iload_1  stack [2, 3]
  iadd     stack [5]
  ireturn  stack [5]
result = 5
```

Look at what *didn't* happen. Nothing in this program wrote any machine code for `add`. The CPU ran `ToyInterpreter`'s own code, the `switch`, and the four bytes of `add` only chose which `case` ran next. The program *performed* `add`, and never *translated* it.

### HotSpot's interpreter: a playlist of handlers

HotSpot's real interpreter works the same way, only faster. It's called the **template interpreter**. When the JVM starts, it generates a small piece of real machine code, a **handler**, for each of the roughly 200 bytecode instructions. It also builds a table that maps each opcode to its handler.

Running `add` then goes like this:

1. Read the first bytecode, `iload_0`, and jump to its handler.
2. The handler's machine code does the work (pushes `a`). Then it reads the next bytecode and jumps straight to *that* instruction's handler.
3. Repeat until `ireturn`.

Jumping straight from handler to handler skips the `switch`'s trip back to the top of the loop, which is why it beats our toy. But the idea is identical.

Think of a **playlist**. The songs (the handlers) are already recorded, and the playlist (your bytecode) contains no music at all. It says only which song plays next. Pressing play records nothing new.

<svg xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto" width="800" height="400" viewBox="0 0 800 400" font-family="Helvetica, Arial, sans-serif" role="img" aria-label="The interpreter acts out bytecode with prebuilt handlers; the JIT translates hot bytecode into new machine code">
  <defs>
    <marker id="arrB" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="#555"/>
    </marker>
  </defs>
  <rect x="0" y="0" width="800" height="400" rx="14" fill="#fbfaf7" stroke="#d9d6cc"/>
  <text x="30" y="46" font-size="17" font-weight="bold" fill="#a85a12">Interpreter: acts it out</text>
  <text x="30" y="66" font-size="12.5" fill="#5b4a3a">on every call, using handlers the JVM built at start-up</text>
  <text x="40" y="98" font-size="12" fill="#47386b">add's bytecode (data)</text>
  <text x="230" y="98" font-size="12" fill="#a85a12">handlers (machine code)</text>
  <g font-family="Menlo, Consolas, monospace" font-size="13" text-anchor="middle" fill="#1f2933">
    <rect x="40" y="108" width="120" height="34" rx="6" fill="#ece6f6" stroke="#6b5b95"/>
    <text x="100" y="130">iload_0</text>
    <rect x="40" y="152" width="120" height="34" rx="6" fill="#ece6f6" stroke="#6b5b95"/>
    <text x="100" y="174">iload_1</text>
    <rect x="40" y="196" width="120" height="34" rx="6" fill="#ece6f6" stroke="#6b5b95"/>
    <text x="100" y="218">iadd</text>
    <rect x="40" y="240" width="120" height="34" rx="6" fill="#ece6f6" stroke="#6b5b95"/>
    <text x="100" y="262">ireturn</text>
    <rect x="230" y="108" width="150" height="34" rx="6" fill="#fde3c5" stroke="#d98a2b"/>
    <text x="305" y="130">iload_0 handler</text>
    <rect x="230" y="152" width="150" height="34" rx="6" fill="#fde3c5" stroke="#d98a2b"/>
    <text x="305" y="174">iload_1 handler</text>
    <rect x="230" y="196" width="150" height="34" rx="6" fill="#fde3c5" stroke="#d98a2b"/>
    <text x="305" y="218">iadd handler</text>
    <rect x="230" y="240" width="150" height="34" rx="6" fill="#fde3c5" stroke="#d98a2b"/>
    <text x="305" y="262">ireturn handler</text>
  </g>
  <g stroke="#555" stroke-width="1.6" marker-end="url(#arrB)">
    <line x1="162" y1="125" x2="226" y2="125"/>
    <line x1="162" y1="169" x2="226" y2="169"/>
    <line x1="162" y1="213" x2="226" y2="213"/>
    <line x1="162" y1="257" x2="226" y2="257"/>
  </g>
  <rect x="230" y="284" width="150" height="30" rx="6" fill="none" stroke="#d98a2b" stroke-dasharray="4 3"/>
  <text x="305" y="304" font-size="12" text-anchor="middle" fill="#a85a12">… ~200 handlers in all</text>
  <text x="30" y="342" font-size="13.5" font-weight="bold" fill="#1f2933">No machine code is made for add.</text>
  <text x="30" y="362" font-size="13" fill="#1f2933">Bytecode only picks which handler runs next.</text>
  <line x1="405" y1="30" x2="405" y2="368" stroke="#c9c4b6" stroke-dasharray="5 4"/>
  <text x="430" y="46" font-size="17" font-weight="bold" fill="#1d6b62">JIT: translates it</text>
  <text x="430" y="66" font-size="12.5" fill="#2f4f4a">once, after add has run many times</text>
  <rect x="485" y="98" width="230" height="40" rx="6" fill="#ece6f6" stroke="#6b5b95"/>
  <text x="600" y="123" font-size="13" text-anchor="middle" fill="#1f2933">add's bytecode (data)</text>
  <line x1="600" y1="140" x2="600" y2="174" stroke="#555" stroke-width="1.6" marker-end="url(#arrB)"/>
  <text x="612" y="162" font-size="12" font-style="italic" fill="#555">add got hot</text>
  <rect x="485" y="178" width="230" height="44" rx="6" fill="#d4efea" stroke="#2a9d8f"/>
  <text x="600" y="205" font-size="13" text-anchor="middle" fill="#1f2933">JIT compiler (inside the running JVM)</text>
  <line x1="600" y1="224" x2="600" y2="254" stroke="#555" stroke-width="1.6" marker-end="url(#arrB)"/>
  <rect x="485" y="258" width="230" height="52" rx="6" fill="#2a9d8f" stroke="#1d6b62"/>
  <text x="600" y="280" font-size="13.5" font-weight="bold" text-anchor="middle" fill="#ffffff">NEW machine code for add</text>
  <text x="600" y="299" font-size="12" text-anchor="middle" fill="#ffffff">kept in memory (the code cache)</text>
  <text x="430" y="342" font-size="13.5" font-weight="bold" fill="#1f2933">Every later call jumps straight here:</text>
  <text x="430" y="362" font-size="13" fill="#1f2933">no handlers, no dispatch.</text>
  <text x="400" y="390" font-size="12.5" text-anchor="middle" fill="#555">javac never makes machine code: it only writes bytecode (.class files).</text>
</svg>

The left half of this picture is round 1 of the experiment. The interpreter starts instantly, because the handlers already exist. But it pays for every instruction twice: once to do the work, and once to find the next handler. The right half is the JIT, which is next.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Common trap: "the interpreter converts bytecode into machine code."** It doesn't. It *executes* bytecode with handlers that already exist, and it produces no code at all. Only the JIT writes machine code. Keep three authors apart:

- A **C/C++ compiler** built the JVM, long ago.
- **`javac`** writes `.class` files to **disk**, before the run.
- The **JIT** writes machine code into **memory** during the run, and that code is gone when the program exits.

</div>

---

## Chapter 4: The JIT Translates Hot Code

### Counting, then compiling

While the interpreter runs, it keeps two counts: how many times each method is **called**, and how many times each loop **jumps back** to its start (a *backedge*). When a count passes a threshold, the **JIT (just-in-time) compiler** writes brand-new machine code for that method. It stores that code in an area of memory called the **code cache**.

From then on, calls jump straight to that code, and the handlers are out of the picture.

That's the cook, who sets up a prepared station after a few hundred orders for the same dish. Setting up the station takes effort, so the cook does it only for dishes that keep coming.

HotSpot has two JIT compilers. By default, it uses both, in a scheme called **tiered compilation** <a href="https://docs.oracle.com/en/java/javase/25/gctuning/ergonomics1.html" target="_blank" rel="noopener noreferrer"><abbr title="HotSpot Virtual Machine Garbage Collection Tuning Guide, Release 25, Ergonomics">[7]</abbr></a>:

- **C1** compiles quickly with light optimization. It adds counters that record how the code behaves: which branches go which way, and which types show up. Its profiling level is **tier 3**.
- **C2** compiles slowly, uses that profile, and optimizes hard. It's **tier 4**.
- The interpreter is **tier 0**.

HotSpot's source describes tier 3 as "C1, invocation & backedge counters + mdo", where the *mdo* is the profile it records, and tier 4 as C2 <a href="https://github.com/openjdk/jdk25u/blob/master/src/hotspot/share/compiler/compilerDefinitions.hpp" target="_blank" rel="noopener noreferrer"><abbr title="OpenJDK 25 source, src/hotspot/share/compiler/compilerDefinitions.hpp, enum CompLevel">[8]</abbr></a>. Roughly, a method reaches C1 after a few hundred calls and C2 after a few thousand. The exact thresholds are tunable flags, and they vary with load.

| | Interpreter | JIT |
| --- | --- | --- |
| What it produces | no code, only results (`add(2, 3)` gives 5) | new machine code |
| When it does its work | on every single call | once, when a method gets hot |
| Strength | starts instantly | fast code, optimized for what actually happens at run time |
| Weakness | slow: dispatch overhead on every instruction | compiling takes time, so it's worth it only for hot code |

### Why not compile everything up front?

If the JIT's code is so much faster, why not compile the whole program before it starts, the way C does? Three reasons:

- **Most code is cold.** In a real service, most methods run rarely or never. Compiling all of them would make start-up slow and fill memory with machine code nobody runs.
- **The JIT knows more than `javac` does.** It compiles *while watching the program run*. So it knows which branches are taken, and which concrete types appear behind an interface. It also knows which methods are small enough to **inline** (copy into the caller, so the call costs nothing). `javac` sees only the source, so it can't make these bets.
- **Bytecode stays portable.** The JIT makes the machine code on the machine that runs it, for that exact CPU, at the moment it's needed.

### Watching the JIT with your own eyes

HotSpot can tell you every time it compiles a method: `-XX:+PrintCompilation` prints "a message to the console every time a method is compiled" <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html" target="_blank" rel="noopener noreferrer"><abbr title="The java command, JDK 25 documentation, -XX:+PrintCompilation">[1]</abbr></a>. Here's the `add` program from Chapter 2, which calls `add` a million times. The `grep` keeps only the lines about our own class:

```text
$ java -XX:+PrintCompilation Main | grep 'Main::'
19    8       3       Main::add (4 bytes)
19    9       4       Main::add (4 bytes)
20    8       3       Main::add (4 bytes)   made not entrant: not used
20   10 %     3       Main::main @ 8 (40 bytes)
21   11       3       Main::main (40 bytes)
21   12 %     4       Main::main @ 8 (40 bytes)
22   10 %     3       Main::main @ 8 (40 bytes)   made not entrant: OSR invalidation of lower level
22   12 %     4       Main::main @ 8 (40 bytes)   made not entrant: uncommon trap
```

Change `n` to `10` and run it again, and the same command prints nothing at all. Ten calls never make `add` hot, so the interpreter handles the whole run.

**How to read one line,** using `19    8       3       Main::add (4 bytes)`:

| Part | Meaning |
| --- | --- |
| `19` | milliseconds since the JVM started |
| `8` | the compile's ID number |
| `3` | the tier: 3 is C1 with profiling, 4 is C2 |
| `Main::add (4 bytes)` | the method, and the size of its *bytecode*: the four one-byte instructions from Chapter 2 |
| `%` (on other lines) | **on-stack replacement (OSR)**: a loop that was *already running* was switched over to compiled code partway through |
| `@ 8` | the bytecode position where that loop starts |
| `made not entrant` | this compiled version is retired: no new calls may enter it |

The `@ 8` is worth checking. In `javap -c Main`, the loop inside `main` starts at instruction 8: `iload 4`, which loads `i` for the test `i < n`. The loop's last instruction is `27: goto 8`. That `goto` is the backedge the JVM was counting.

### What the run did, as a story

<svg xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto" width="820" height="330" viewBox="0 0 820 330" font-family="Helvetica, Arial, sans-serif" role="img" aria-label="Timeline of the add program: add and main's loop move from interpreted to C1 to C2 machine code; main's loop deoptimizes when it ends">
  <rect x="0" y="0" width="820" height="330" rx="14" fill="#fbfaf7" stroke="#d9d6cc"/>
  <text x="24" y="38" font-size="16" font-weight="bold" fill="#1f2933">One run of the add program, as a timeline</text>
  <text x="24" y="58" font-size="12" fill="#666">Built from the -XX:+PrintCompilation output above. Widths inside each millisecond are not to scale.</text>
  <text x="24" y="123" font-size="14" font-weight="bold" font-family="Menlo, Consolas, monospace" fill="#1f2933">add</text>
  <text x="24" y="203" font-size="14" font-weight="bold" font-family="Menlo, Consolas, monospace" fill="#1f2933">main's</text>
  <text x="24" y="219" font-size="14" font-weight="bold" font-family="Menlo, Consolas, monospace" fill="#1f2933">loop</text>
  <rect x="130" y="100" width="222" height="36" fill="#fde3c5" stroke="#d98a2b"/>
  <text x="241" y="123" font-size="12.5" text-anchor="middle" fill="#1f2933">interpreted (handlers)</text>
  <rect x="352" y="100" width="20" height="36" fill="#bfe6df" stroke="#2a9d8f"/>
  <text x="362" y="92" font-size="11.5" text-anchor="middle" fill="#1d6b62">tier 3 (C1), briefly</text>
  <rect x="372" y="100" width="418" height="36" fill="#2a9d8f" stroke="#1d6b62"/>
  <text x="581" y="123" font-size="12.5" text-anchor="middle" fill="#ffffff">C2 machine code (tier 4): every later call runs here</text>
  <rect x="130" y="180" width="340" height="36" fill="#fde3c5" stroke="#d98a2b"/>
  <text x="300" y="203" font-size="12.5" text-anchor="middle" fill="#1f2933">interpreted: the loop starts running</text>
  <rect x="470" y="180" width="110" height="36" fill="#bfe6df" stroke="#2a9d8f"/>
  <text x="525" y="203" font-size="12" text-anchor="middle" fill="#1f2933">C1 loop (OSR %)</text>
  <rect x="580" y="180" width="110" height="36" fill="#2a9d8f" stroke="#1d6b62"/>
  <text x="635" y="203" font-size="12" text-anchor="middle" fill="#ffffff">C2 loop (OSR %)</text>
  <rect x="690" y="180" width="100" height="36" fill="#fde3c5" stroke="#d98a2b"/>
  <text x="740" y="203" font-size="12" text-anchor="middle" fill="#1f2933">interpreted</text>
  <line x1="690" y1="172" x2="690" y2="224" stroke="#c0392b" stroke-width="3"/>
  <text x="786" y="239" font-size="12" text-anchor="end" fill="#c0392b">22 ms: uncommon trap, the loop ended → deoptimized</text>
  <g stroke="#555" stroke-width="1.4">
    <line x1="130" y1="254" x2="294" y2="254"/>
    <line x1="306" y1="254" x2="790" y2="254"/>
    <line x1="289" y1="262" x2="297" y2="246"/>
    <line x1="301" y1="262" x2="309" y2="246"/>
    <line x1="130" y1="249" x2="130" y2="259"/>
    <line x1="360" y1="249" x2="360" y2="259"/>
    <line x1="470" y1="249" x2="470" y2="259"/>
    <line x1="580" y1="249" x2="580" y2="259"/>
    <line x1="690" y1="249" x2="690" y2="259"/>
  </g>
  <g font-size="12" text-anchor="middle" fill="#333">
    <text x="160" y="274">0 ms: JVM starts</text>
    <text x="360" y="274">19 ms</text>
    <text x="470" y="274">20 ms</text>
    <text x="580" y="274">21 ms</text>
    <text x="690" y="274">22 ms</text>
  </g>
  <g font-size="12.5" fill="#1f2933">
    <rect x="24" y="294" width="16" height="16" fill="#fde3c5" stroke="#d98a2b"/>
    <text x="46" y="307">interpreted (handlers)</text>
    <rect x="224" y="294" width="16" height="16" fill="#bfe6df" stroke="#2a9d8f"/>
    <text x="246" y="307">C1 machine code, tier 3</text>
    <rect x="434" y="294" width="16" height="16" fill="#2a9d8f" stroke="#1d6b62"/>
    <text x="456" y="307">C2 machine code, tier 4</text>
    <rect x="644" y="294" width="4" height="16" fill="#c0392b"/>
    <text x="656" y="307">deoptimization</text>
  </g>
</svg>

1. **Before 19 ms,** `add` ran thousands of times with no machine code of its own. The handlers acted it out.
2. **At 19 ms,** C1 compiled `add` at tier 3, and almost at once C2 compiled an optimized version at tier 4. The JVM then retired the tier-3 version: `made not entrant: not used`.
3. **At 20-21 ms,** the loop in `main` got hot. `main` is called only once, so it could never get hot by being *called*. Its loop got hot by jumping back a million times. The JIT switched the running loop over to compiled code while it was still running, first C1 and then C2. Those are the `%` lines. When the C2 version arrived, the JVM retired the C1 one (`OSR invalidation of lower level`).
4. **At 22 ms,** the JVM threw the C2 loop code away with `uncommon trap`. That's **deoptimization**, and it deserves its own section.

### Deoptimization: when a bet goes wrong

When C2 compiled the loop, the profile said something striking. In all the iterations seen so far, the test `i < n` had never once been false. The loop had never ended.

So C2 made a bet. It compiled only the path where the loop keeps going. In place of the exit path, it left a small check called an **uncommon trap**: "if this ever happens, stop running my code."

When `i` reached 1,000,000, the loop *did* end. The trap fired, and the JVM threw that compiled code away. It rebuilt the loop's state for the interpreter, and `main` finished its last few instructions there.

Losing the bet cost a little time once. Winning it made the million iterations before it faster, because C2 didn't have to plan for an exit that never came.

Now picture the cook with a prepared station who gets an order they've never seen: "the burger, but without the bun." The station can't make it, so the cook goes back to the recipe card for that one order. Later, if the odd order keeps coming, the cook sets up a new station that handles it.

In general, the life of a hot method looks like this:

```mermaid
stateDiagram-v2
  direction LR
  state "tier 0: interpreted (handlers)" as T0
  state "tier 3: C1, quick + profiling" as T3
  state "tier 4: C2, optimized" as T4
  [*] --> T0 : first calls
  T0 --> T3 : called often
  T3 --> T4 : still hot
  T4 --> T0 : an assumption broke (deoptimization)
```

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Insight.** Now the experiment in Chapter 1 makes sense. Add `-XX:+PrintCompilation` to it, and the log lines land between the rounds:

- **Round 1:** `work` started in the interpreter. Then C1 switched its running loop to compiled code (OSR) and compiled the whole method. That's why round 1 took ~700 µs instead of the ~800 µs of a fully interpreted round.
- **Rounds 2 to 4** ran a mix of C1's code and C2's loop-only (OSR) version.
- **From round 5 on,** every call ran C2's compile of the whole `work` method, which arrived around round 4.

Under `-Xint`, every round stayed in the handlers.

</div>

---

## Chapter 5: Classes Load Only When Needed

### First use, not start-up

The JVM doesn't load your whole program at start-up. It loads each class **by name, the first time a line of code needs it**. Before a class runs any code, it goes through three steps <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-5.html" target="_blank" rel="noopener noreferrer"><abbr title="The Java Virtual Machine Specification, Java SE 25, Chapter 5 Loading, Linking, and Initializing">[9]</abbr></a>:

```mermaid
flowchart TD
  F["RefundHandler.class (bytecode)"] --> L["Load<br/>the class loader finds the bytes by name"]
  L --> K["Link<br/>verify the bytecode · give static fields default values · resolve names"]
  K --> I["Initialize<br/>run the static initializers, once"]
  I --> X["Execute<br/>tier 0 interpreter → tier 3 C1 → tier 4 C2"]
```

The Java Language Specification pins down exactly when the last step happens. Java initializes a class immediately before its first static method call, its first instance creation, or its first use of a non-constant static field <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.4.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 12.4.1 When Initialization Occurs">[10]</abbr></a>.

A `static { }` block runs during initialization, so we can use one to watch the moment arrive. This service gets no refunds on days 1 and 2:

```java run
import static java.lang.IO.println;

class RefundHandler {
    static {                                       // runs once, the moment the class is initialized
        println("  [RefundHandler is loaded and initialized now]");
    }

    static String refund(int orderId) {
        return "  refunded order " + orderId;
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        println("service started");
        int[] refundsPerDay = {0, 0, 1, 1};        // no refunds on days 1 and 2
        for (int day = 1; day <= refundsPerDay.length; day++) {
            println("day " + day);
            if (refundsPerDay[day - 1] > 0) {
                println(RefundHandler.refund(100 + day));   // the first use of RefundHandler
            }
        }
        println("service stopped");
    }
}
```

**Output:**
```
service started
day 1
day 2
day 3
  [RefundHandler is loaded and initialized now]
  refunded order 103
day 4
  refunded order 104
service stopped
```

`RefundHandler` was compiled into the same file and sat on disk from the start, but nothing touched it until day 3. And Java initialized it only once: day 4 reused it.

A static block shows *initialization*. To see *loading* itself, use HotSpot's unified logging, which can print every class it loads <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html" target="_blank" rel="noopener noreferrer"><abbr title="The java command, JDK 25 documentation, -Xlog">[1]</abbr></a>. Here is the same program in a terminal, with the JDK's own classes filtered out:

```text
$ java -Xlog:class+load Main | grep -v 'java\.\|jdk\.\|sun\.'
[0.018s][info][class,load] Main source: file:/home/dev/lazy/
service started
day 1
day 2
day 3
[0.023s][info][class,load] RefundHandler source: file:/home/dev/lazy/
  [RefundHandler is loaded and initialized now]
  refunded order 103
day 4
  refunded order 104
service stopped
```

`Main` loaded at 18 ms, before `main` could run. `RefundHandler` loaded 5 ms later, between "day 3" and the refund. The class loader went to disk for it only when the line that uses it ran. That's the cook, who fetches an ingredient from the storeroom only when the first order for that dish comes in.

### The class that isn't there

Lazy loading has a sharp edge. Here's a smaller version of the service. It gets a refund only when you pass an argument, so you can choose:

```java run
import static java.lang.IO.println;

class RefundHandler {
    static String refund(int orderId) { return "refunded order " + orderId; }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        println("service started");
        if (args.length > 0) {                          // a refund arrives only when you pass an argument
            println(RefundHandler.refund(42));
        }
        println("service stopped");
    }
}
```

**Output:**
```
service started
service stopped
```

Run passes no arguments, so no refund arrives. Now take the program to a terminal, compile it, and "forget" to deploy one of the two class files:

```text
$ javac Main.java
$ rm RefundHandler.class
$ java Main
service started
service stopped
$ java Main refund
service started
Exception in thread "main" java.lang.NoClassDefFoundError: RefundHandler
	at Main.main(Main.java:12)
Caused by: java.lang.ClassNotFoundException: RefundHandler
	at java.base/jdk.internal.loader.BuiltinClassLoader.loadClass(BuiltinClassLoader.java:580)
	at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:490)
	... 1 more
```

The first run is completely healthy. The JVM never looks for a class that is never needed, so its absence is invisible. The second run crashes at exactly line 12, the first line that needs `RefundHandler`.

The error has two layers, and both carry information:

- `ClassNotFoundException: RefundHandler` is the class loader saying, "I searched the classpath and found no `RefundHandler.class`."
- `NoClassDefFoundError: RefundHandler` is what the JVM throws at your code: "this class existed when you compiled, but it can't be loaded now."

The **Caused by** line says that the first is the reason for the second. The [stack traces deep dive](/synapse/programming-languages/java/deep-dives/stack-traces-and-the-debugger) is all about reading layered traces like this one.

```mermaid
sequenceDiagram
  participant Sh as You (shell)
  participant JVM
  participant CL as Class loader
  Sh->>JVM: java Main refund
  JVM->>CL: load class Main
  CL-->>JVM: Main.class found
  JVM->>Sh: prints "service started"
  Note over JVM: line 12 runs: the first use of RefundHandler
  JVM->>CL: load class RefundHandler
  CL-->>JVM: ClassNotFoundException
  JVM-->>Sh: NoClassDefFoundError at Main.main(Main.java:12)
  Note over Sh,CL: Without an argument, line 12 never runs, RefundHandler is never requested, and the program finishes normally.
```

If you know C, compare when each language discovers the missing piece:

| Setup | When the missing code is discovered |
| --- | --- |
| C, static linking: `gcc main.c` without `refund.o` | at **build time**: "undefined reference", and no executable is produced |
| C, dynamic linking: `librefund.so` is missing on the server | at **start-up**, before `main` runs: "error while loading shared libraries" |
| Java: `RefundHandler.class` is missing at run time | at **first use**, which may be weeks after start-up, or never |

**Why Java works this way.** Loading on demand, by name, buys three things: fast start-up (only what's used gets loaded), plug-ins, and code that can arrive while the program runs. The price is that a missing piece surfaces late.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Common trap: "it started fine, so every class is there."** Start-up proves only that the classes start-up needed are there. Imagine a refund handler that runs once a week and uses a library nobody packaged with the service. It passes every deploy and every health check, then crashes on the first refund. Two habits prevent this:

- Package every dependency with the build. The [testing, tooling & packaging](/synapse/programming-languages/java/advanced/testing-tooling-and-packaging) lesson shows `NoClassDefFoundError` from a JAR.
- Make your tests exercise the rare paths, not only the common one.

</div>

---

## Chapter 6: In Production

### The version mismatch

CI (your build server) builds your service with JDK 25, so every class file says major version 69. The server's container image still runs Java 21, which accepts versions up to 65. The service dies at start-up, before a single line of your code runs:

```text
$ java Main
Error: LinkageError occurred while loading main class Main
	java.lang.UnsupportedClassVersionError: Main has been compiled by a more recent version of the Java Runtime (class file version 69.0), this version of the Java Runtime only recognizes class file versions up to 65.0
```

The message hands you both numbers: 69.0 is Java 25, and 65.0 is Java 21. There are two fixes:

- **Run the Java version you build with.** This is usually the right answer: update the image.
- **Compile for the older target with `javac --release 21`.** `--release` compiles "for the specified Java SE release" <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/javac.html" target="_blank" rel="noopener noreferrer"><abbr title="The javac command, JDK 25 documentation, --release">[11]</abbr></a>. It writes version-65 class files, *and* it rejects any language feature or API that only Java 25 has. That second half matters. The class-file reader from Chapter 2 uses `java.lang.IO`, which arrived in Java 25. So `--release 21` refuses it at compile time, instead of letting it fail on the server:

```text
$ javac --release 21 Main.java
Main.java:4: error: cannot find symbol
import static java.lang.IO.println;
                       ^
  symbol:   class IO
  location: package java.lang
```

Older advice says `-source 21 -target 21`. Prefer `--release`. The older flags change the class-file version, but they still compile against the newer JDK's library. So a method call that exists only in Java 25 slips through, and fails at run time.

### The cold JVM

Right after a deploy, every server starts cold. The JVM boots, loads classes on first use, and interprets bytecode until the JIT has compiled the hot paths. The first requests are round 1 of Chapter 1's experiment. So **p99 latency** (the time within which 99% of requests finish) is bad for the first minute or so.

Teams handle this in three ways:

- **Warm up before taking traffic.** Send synthetic requests through the hot paths, or hold real traffic back until a readiness check passes.
- **Roll out gradually,** so only a fraction of traffic ever hits a cold instance.
- **Save the warm-up work between runs.** Project Leyden's ahead-of-time cache does this. A training run records which classes were loaded and linked (JEP 483, JDK 24) <a href="https://openjdk.org/jeps/483" target="_blank" rel="noopener noreferrer"><abbr title="JEP 483: Ahead-of-Time Class Loading & Linking">[12]</abbr></a>. From JDK 25, it also records the method profiles the JIT needs (JEP 515) <a href="https://openjdk.org/jeps/515" target="_blank" rel="noopener noreferrer"><abbr title="JEP 515: Ahead-of-Time Method Profiling">[13]</abbr></a>. Production runs then start closer to warm. JEP 514 made creating that cache a one-step command <a href="https://openjdk.org/jeps/514" target="_blank" rel="noopener noreferrer"><abbr title="JEP 514: Ahead-of-Time Command-Line Ergonomics">[14]</abbr></a>.

### Benchmarks that lie

Every measurement you take of Java code includes the phases from Chapter 4: interpreted, then C1, then C2, sometimes with a deoptimization in the middle. A naive loop around `System.nanoTime()` averages all of those together. So it measures how long the JIT took to arrive as much as how fast your code is.

That's why the standard tool for Java benchmarks, **JMH** <a href="https://github.com/openjdk/jmh" target="_blank" rel="noopener noreferrer"><abbr title="OpenJDK Code Tools: JMH, the Java Microbenchmark Harness">[15]</abbr></a>, does three things:

- It runs explicit warm-up iterations.
- It forks fresh JVMs.
- It guards against the JIT deleting work whose result nobody uses.

(That last point is also why the `add` program adds every result into `total`. Unused results invite the JIT to skip the work entirely.)

### Making Java fast at work

1. **Measure before changing anything.** Slowness is rarely where you'd guess. A profiler, such as the JDK's built-in Flight Recorder, shows where the time goes.
2. **Write plain, idiomatic code.** The JIT is tuned for it. It inlines small hot methods, so splitting code into small, well-named methods costs nothing once it's hot. Clever tricks aimed at the JIT usually gain less than you'd hope, and they cost readability.
3. **Don't optimize cold code.** The JIT never compiles it, and nobody waits for it.
4. **Look for the big wins elsewhere.** In backend work, they usually don't come from the JIT. They come from the right algorithm and data structure, fewer allocations, fewer database round trips, and correctly sized thread and connection pools.

### Common traps

| Trap | What's actually true |
| --- | --- |
| "The interpreter converts bytecode into machine code" | The interpreter executes bytecode with prebuilt handlers. Only the JIT writes machine code, during the run, for hot methods |
| "`javac` is like `gcc`" | `javac` writes portable bytecode to disk before the run. The JIT writes machine code into memory during the run |
| "Java is interpreted, so it's slow" | Cold code is interpreted. Hot code runs as machine code optimized with run-time profiles |
| "It started fine, so every class is there" | Classes load on first use. A missing class fails the first time a line needs it, possibly weeks later |
| Timing a method once | You measured the interpreter and the JIT's arrival, not your code. Warm up, or use JMH |
| `-source`/`-target` to build for an older Java | Use `--release N`, which also rejects APIs the older Java lacks |
| An unused result in a benchmark loop | The JIT may remove the work. Use every result, or let JMH consume it |

---

## ✅ Check yourself

```quiz
{"prompt": "The first time add(2, 3) is called, who wrote the machine code the CPU runs?", "options": ["javac", "The JIT compiler", "The interpreter's prebuilt handlers, part of the JVM", "The operating system"], "answer": "The interpreter's prebuilt handlers, part of the JVM"}
```

```quiz
{"prompt": "In -XX:+PrintCompilation output, what does a % on a line mean?", "options": ["The method failed to compile", "On-stack replacement: a loop that was already running switched to compiled code", "The method was inlined into its caller", "The percentage of time spent in the JIT"], "answer": "On-stack replacement: a loop that was already running switched to compiled code"}
```

```quiz
{"prompt": "A log line says Main::main @ 8 (40 bytes) made not entrant: uncommon trap. What happened?", "options": ["main threw an exception at bytecode 8", "Compiled code met a case it had bet would never happen, so the JVM threw that code away and fell back to the interpreter", "The JIT ran out of code cache", "main was recompiled because its source changed"], "answer": "Compiled code met a case it had bet would never happen, so the JVM threw that code away and fell back to the interpreter"}
```

```quiz
{"prompt": "You deploy Main.class but forget RefundHandler.class. When does the program fail?", "options": ["At start-up, before main runs", "At compile time", "The first time a line that uses RefundHandler runs", "Never: the JVM skips a missing class"], "answer": "The first time a line that uses RefundHandler runs"}
```

```quiz
{"prompt": "CI compiles with JDK 25 and the server runs Java 21. What happens?", "options": ["It runs, but slower", "Start-up fails with UnsupportedClassVersionError", "The JIT translates the bytecode down to Java 21", "Only the Java 25 features fail, when they run"], "answer": "Start-up fails with UnsupportedClassVersionError"}
```

Is Java compiled or interpreted?

<details>
<summary>Show the answer</summary>

Both, and it's compiled twice. `javac` compiles source to bytecode before the run. During the run, the interpreter executes cold bytecode with the JVM's prebuilt handlers. The JIT compiles hot methods into new machine code, which the CPU then runs directly.

</details>

What does the JIT know that `javac` doesn't?

<details>
<summary>Show the answer</summary>

What happens at run time:

- which branches are taken
- which concrete types appear behind an interface or a virtual call
- which loops are hot
- which small methods are worth inlining

It optimizes for exactly that, and deoptimizes when one of its bets turns out wrong. `javac` sees only the source.

</details>

Why is a Java service slow for the first minute after a deploy?

<details>
<summary>Show the answer</summary>

The JVM starts cold. It loads classes on first use and interprets bytecode, and the JIT compiles the hot paths only later. Until then, requests run slower, so p99 latency is high. Warm-up traffic, gradual rollout and Leyden's ahead-of-time cache all attack this.

</details>

`main` is called only once. How did it end up in the JIT log?

<details>
<summary>Show the answer</summary>

Its loop got hot, not the method. The JVM counts loop backedges as well as calls, and a loop that jumps back a million times is hot even though its method ran once. On-stack replacement (the `%` lines) switched the loop to compiled code while `main` was still inside it.

</details>

---

## 📚 Sources

1. *The java command*, JDK 25 documentation (`-Xint`, `-Xlog`, `-XX:+PrintCompilation`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html</a>
2. *The javap command*, JDK 25 documentation — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/javap.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/man/javap.html</a>
3. *The Java Virtual Machine Specification, Java SE 25*, Section 2.6 "Frames" (local variables and the operand stack) — <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.6" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.6</a>
4. *The Java Virtual Machine Specification, Java SE 25*, Section 2.11.1 "Types and the Java Virtual Machine" — <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.11.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.11.1</a>
5. *The Java Virtual Machine Specification, Java SE 25*, Section 4.1 "The ClassFile Structure" (magic number and version numbers) — <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.1</a>
6. *The Java Virtual Machine Specification, Java SE 25*, Chapter 7 "Opcode Mnemonics by Opcode" — <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-7.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-7.html</a>
7. *HotSpot Virtual Machine Garbage Collection Tuning Guide, Release 25*, "Ergonomics" (tiered compiler, using both C1 and C2) — <a href="https://docs.oracle.com/en/java/javase/25/gctuning/ergonomics1.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/gctuning/ergonomics1.html</a>
8. OpenJDK 25 source, `src/hotspot/share/compiler/compilerDefinitions.hpp`, `enum CompLevel` — <a href="https://github.com/openjdk/jdk25u/blob/master/src/hotspot/share/compiler/compilerDefinitions.hpp" target="_blank" rel="noopener noreferrer">https://github.com/openjdk/jdk25u/blob/master/src/hotspot/share/compiler/compilerDefinitions.hpp</a>
9. *The Java Virtual Machine Specification, Java SE 25*, Chapter 5 "Loading, Linking, and Initializing" — <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-5.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-5.html</a>
10. *The Java Language Specification, Java SE 25*, Section 12.4.1 "When Initialization Occurs" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.4.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.4.1</a>
11. *The javac command*, JDK 25 documentation (`--release`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/javac.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/man/javac.html</a>
12. JEP 483: Ahead-of-Time Class Loading & Linking — <a href="https://openjdk.org/jeps/483" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/483</a>
13. JEP 515: Ahead-of-Time Method Profiling — <a href="https://openjdk.org/jeps/515" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/515</a>
14. JEP 514: Ahead-of-Time Command-Line Ergonomics — <a href="https://openjdk.org/jeps/514" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/514</a>
15. OpenJDK Code Tools: JMH, the Java Microbenchmark Harness — <a href="https://github.com/openjdk/jmh" target="_blank" rel="noopener noreferrer">https://github.com/openjdk/jmh</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.** Before you run anything, predict three things:

1. In the refund service, what prints if `refundsPerDay` is `{0, 0, 0, 0}`?
2. What if it's `{1, 0, 0, 1}`? On which day does the bracketed line appear, and how many times?
3. In the warm-up experiment, change `work(100_000)` to `work(100)`. What happens to the gap between round 1 and round 8?

Then run them, and explain each answer with the kitchen. Which dish has a prepared station, and when did the cook first visit the storeroom?

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. `refundsPerDay` is `{0, 0, 0, 0}`**

The bracketed line never prints. No day has a refund, so no line ever uses `RefundHandler`, and the JVM never loads or initializes it. The cook never needed that ingredient, so they never went to the storeroom:

```java run
import static java.lang.IO.println;

class RefundHandler {
    static {
        println("  [RefundHandler is loaded and initialized now]");
    }

    static String refund(int orderId) {
        return "  refunded order " + orderId;
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        println("service started");
        int[] refundsPerDay = {0, 0, 0, 0};
        for (int day = 1; day <= refundsPerDay.length; day++) {
            println("day " + day);
            if (refundsPerDay[day - 1] > 0) {
                println(RefundHandler.refund(100 + day));
            }
        }
        println("service stopped");
    }
}
```

**Output:**
```
service started
day 1
day 2
day 3
day 4
service stopped
```

**2. `refundsPerDay` is `{1, 0, 0, 1}`**

The bracketed line appears once, on day 1, just before the first refund. Day 4's refund reuses the class, which is already initialized:

```java run
import static java.lang.IO.println;

class RefundHandler {
    static {
        println("  [RefundHandler is loaded and initialized now]");
    }

    static String refund(int orderId) {
        return "  refunded order " + orderId;
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        println("service started");
        int[] refundsPerDay = {1, 0, 0, 1};
        for (int day = 1; day <= refundsPerDay.length; day++) {
            println("day " + day);
            if (refundsPerDay[day - 1] > 0) {
                println(RefundHandler.refund(100 + day));
            }
        }
        println("service stopped");
    }
}
```

**Output:**
```
service started
day 1
  [RefundHandler is loaded and initialized now]
  refunded order 101
day 2
day 3
day 4
  refunded order 104
service stopped
```

**3. The warm-up experiment with `work(100)`**

The gap mostly disappears: every round takes about 1 µs. Eight rounds of 100 steps is far too little work for the JIT to count `work` as hot. So it never compiles `work`, and every round runs in the interpreter. A dish ordered eight times never gets a prepared station.

On JDK 25, `java -XX:+PrintCompilation Main` lists no compilation of `Main::work` at all:

```java run
import static java.lang.IO.println;

class Main {
    static long work(int n) {
        long sum = 0;
        for (int i = 0; i < n; i++) {
            sum += (i ^ (i >>> 3)) % 7;
        }
        return sum;
    }

    // ── Driver ──────────────────────────────────────────────
    public static void main(String[] args) {
        for (int round = 1; round <= 8; round++) {
            long start = System.nanoTime();
            long result = work(100);
            long micros = (System.nanoTime() - start) / 1_000;
            println("round " + round + ": " + micros + " µs (result " + result + ")");
        }
    }
}
```

**Output** *(illustrative — timings vary per machine and per run; this is one real run on JDK 25):*
```
round 1: 1 µs (result 301)
round 2: 1 µs (result 301)
round 3: 1 µs (result 301)
round 4: 1 µs (result 301)
round 5: 1 µs (result 301)
round 6: 1 µs (result 301)
round 7: 1 µs (result 301)
round 8: 1 µs (result 301)
```

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
