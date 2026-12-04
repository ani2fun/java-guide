---
title: Exceptions
summary: Exceptions keep error handling apart from normal logic. Java splits them into checked exceptions, which the compiler forces you to handle or declare (recoverable conditions), and unchecked ones (RuntimeException, for programming bugs). try/catch recovers, several catch clauses or one multi-catch handle different types, throw raises, throws declares, and finally always cleans up, running after the try has computed its return value but before the method actually returns. System.exit skips finally, so shutdown hooks handle cleanup at JVM exit. try-with-resources closes resources automatically in reverse order, before any catch or finally runs, and keeps close failures as suppressed exceptions instead of letting them mask the real error. Also covers the hierarchy, stack traces, custom exceptions and the return-in-finally trap, all with verified output.
prereqs: []
---

# Exceptions — Handling What Goes Wrong

You've already watched programs crash: a [NullPointerException](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model), an [ArithmeticException](/synapse/programming-languages/java/first-steps/numbers-and-arithmetic), a bad [parse](/synapse/programming-languages/java/first-steps/input-and-output). Now it's time to take control of them.

- An **exception** is Java's way of signaling "something went wrong". It *transfers control* to code that can deal with the problem, instead of returning error codes that callers forget to check.
- The defining design choice is a split. **Checked** exceptions are recoverable conditions that the *compiler forces* you to handle or declare. **Unchecked** ones (`RuntimeException`) signal programming bugs, and carry no such requirement.
- Around that split, you get `try`/`catch` to recover, `throw`/`throws` to raise and declare, `finally` to always clean up, and `try`-with-resources to close things automatically.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- An **exception** signals "something went wrong" and **transfers control** to code that can handle it.
- The defining split: **checked** (the compiler forces you to handle or declare them) vs **unchecked** (`RuntimeException`, for bugs).
- Around that split sit `try`/`catch`, `throw`/`throws`, `finally`, and `try`-with-resources.

</div>

Every output below was produced by compiling and running the code on Java 25.

**You'll be able to:** trace which statements run when a `try` block throws, and read from a stack trace which method threw; predict whether a call compiles based on whether its exception is checked, and fix `unreported exception` with `catch` or `throws`; write a custom exception, and catch two unrelated exception types in a single multi-catch clause; trace why `finally` *prints* before a value the `try` returned, and say when `finally` doesn't run at all; predict the order of opening, closing, `catch`, `finally` and suppressed exceptions in `try`-with-resources; explain why a `return` inside `finally`, or a failing `close()` in a hand-written `finally`, loses the real exception.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How to read the "The idea" boxes.** Each one is built in three moves:

1. **The mechanics** — what the compiler and the JVM *do*.
2. **A concrete bite** — a specific, runnable failure (often a real compiler error), shown so the trap is visible.
3. **The earned rule** — the decision heuristic, now justified rather than asserted, plus its cost.

</div>

---

## Table of contents

1. [`try`/`catch`: recover instead of crash](#1-trycatch-recover-instead-of-crash)
2. [The hierarchy: checked vs unchecked](#2-the-hierarchy-checked-vs-unchecked)
3. [Several `catch` clauses, and multi-catch](#3-several-catch-clauses-and-multi-catch)
4. [`throw`, `throws`, and custom exceptions](#4-throw-throws-and-custom-exceptions)
5. [`finally`: cleanup that always runs](#5-finally-cleanup-that-always-runs)
6. [`try`-with-resources](#6-try-with-resources)
7. [Mental-model summary](#7-mental-model-summary)
8. [Gotcha checklist](#8-gotcha-checklist)
9. [Check yourself](#-check-yourself)
10. [Sources](#-sources)

---

## 1. `try`/`catch`: recover instead of crash

Wrap risky code in a `try`. If it throws, control jumps to a matching `catch`, which handles the problem — so the program keeps going instead of dying.

```java run viz=array:inputs
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String[] inputs = { "42", "oops", "7" };
        for (String in : inputs) {
            try {
                int n = Integer.parseInt(in);
                println("parsed: " + n);
            } catch (NumberFormatException e) {
                println("bad input: " + in);
            }
        }
        println("done");
    }
}
```

**Output:**
```
parsed: 42
bad input: oops
parsed: 7
done
```

**Analysis.** `parseInt("oops")` threw a `NumberFormatException`. Back in [Input & Output](/synapse/programming-languages/java/first-steps/input-and-output), that crashed the program. This time, the `catch` handled it: it printed `bad input: oops`, and the loop carried on to `"7"`.

- The exception transferred control from the failing `parseInt` straight to the `catch`.
- It skipped the `println("parsed: ...")` for that iteration.
- One bad input no longer sinks the whole program.

**The idea.**
*The mechanics.* When code in a `try` throws, the JVM abandons the rest of the `try` block. It looks for a `catch` whose type matches the exception (here, `NumberFormatException`). If one matches, its body runs, and execution continues after the whole `try`/`catch`. The thrown object (`e`) carries the details: a message and a stack trace.

*Concrete bite.* The win here is targeted recovery. You guard only the operations that can fail, and the handler decides what "recover" means (skip, retry, use a default). Catch too broadly (`catch (Exception e)`), and you may swallow bugs you need to see. Catch the *specific* type, and unexpected exceptions still propagate.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Wrap exactly the operation that can fail in a `try`, and `catch` the *specific* exception you can handle.

- The cost is extra structure, plus the temptation to over-catch.
- The payoff: anticipated failures become recoverable events instead of crashes. The `catch`'s scope even documents which line was expected to fail.

</div>

---

## 2. The hierarchy: checked vs unchecked

Every exception is a `Throwable`, and the tree splits into `Error` and `Exception` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-11.html#jls-11.1.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 11.1.1">[1]</abbr></a>:

- An `Error` indicates "serious problems that a reasonable application should not try to catch" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Error.html" target="_blank" rel="noopener noreferrer"><abbr title="java.lang.Error, Java SE 25 API">[10]</abbr></a>, such as running out of memory.
- Within `Exception`, the subclass `RuntimeException` and all its descendants are **unchecked**, just like every `Error`.
- Everything else under `Exception` is **checked**.

The difference comes down to one compiler rule: checked exceptions *must* be caught or declared.

```mermaid
classDiagram
  class Throwable
  class Error
  class Exception
  class RuntimeException
  class IOException
  class NullPointerException
  class ArithmeticException
  Throwable <|-- Error
  Throwable <|-- Exception
  Exception <|-- IOException
  Exception <|-- RuntimeException
  RuntimeException <|-- NullPointerException
  RuntimeException <|-- ArithmeticException
```

An **unchecked** exception (a `RuntimeException` such as `ArithmeticException`) needs no declaration. The code compiles, and fails only at run time, if and when it throws:

```java run
import static java.lang.IO.println;

public class Main {
    static int divide(int a, int b) {
        return a / b;
    }
    public static void main(String[] args) {
        println(divide(10, 2));
        println(divide(10, 0));
    }
}
```

**Output** *(prints `5`, then crashes):*
```
5
Exception in thread "main" java.lang.ArithmeticException: / by zero
```

**Analysis.** `divide` can throw `ArithmeticException`. Since that's an *unchecked* exception, it needed no `throws` and no `try`. The code compiled without complaint, ran `divide(10, 2)` just fine (`5`), and then threw on `divide(10, 0)`. Unchecked exceptions represent bugs (a zero divisor, a null dereference, a bad index) that the compiler doesn't force you to anticipate everywhere.

**The idea.**
*The mechanics.* The compiler keeps track of *checked* exceptions: any code that can throw one must either `catch` it or declare it with `throws` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-11.html#jls-11.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 11.2">[2]</abbr></a>. `RuntimeException`s and `Error`s are exempt. They could happen almost anywhere, so requiring declarations for them would be unbearable.

*Concrete bite.* Call something that throws a *checked* exception without handling it, and the compiler refuses:

```java run
import java.io.IOException;

public class Main {
    static void risky() throws IOException {
        throw new IOException("disk error");
    }
    public static void main(String[] args) {
        risky();
    }
}
```

**Compiler error:**
```
Main.java:8: error: unreported exception IOException; must be caught or declared to be thrown
        risky();
             ^
```

`IOException` is checked, so calling `risky()` without a `try`/`catch` (or a `throws` on `main`) won't compile. Wrapping the call fixes it: `try { risky(); } catch (IOException e) { … }`.

The rule cuts the other way, too. A `catch` for a checked exception that its `try` block can never throw is also an error <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-11.html#jls-11.2.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 11.2.3">[3]</abbr></a>. For example, `catch (IOException e)` around a plain `println` gives `exception IOException is never thrown in body of corresponding try statement`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Use checked exceptions for recoverable, expected conditions that a caller should consciously handle (a missing file, a network timeout). Use unchecked ones (`RuntimeException`) for programming errors (null, a bad argument, a bad index): those are bugs to fix, not cases to handle.

- The cost is the famous friction of checked exceptions: they propagate up through every signature.
- The payoff is that the compiler guarantees anticipated failures aren't silently ignored.

</div>

---

## 3. Several `catch` clauses, and multi-catch

A `try` can have several `catch` clauses. The JVM tries them in order, from top to bottom, and runs the first one whose type matches. When two exceptions need the same handling, a single **multi-catch** clause can list both types, separated by `|` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.20">[4]</abbr></a>:

```java run
import static java.lang.IO.println;

public class Main {
    static int parseAt(String[] parts, int i) {
        return Integer.parseInt(parts[i]);
    }
    public static void main(String[] args) {
        String[] parts = { "10", "ten" };
        for (int i = 0; i < 3; i++) {
            try {
                println("value: " + parseAt(parts, i));
            } catch (NumberFormatException | ArrayIndexOutOfBoundsException e) {
                println("skipped " + i + ": " + e.getClass().getSimpleName());
            }
        }
    }
}
```

**Output:**
```
value: 10
skipped 1: NumberFormatException
skipped 2: ArrayIndexOutOfBoundsException
```

**Analysis.** Index 1 held `"ten"`, so `parseInt` threw a `NumberFormatException`. Index 2 is past the end of the two-element array, so `parts[i]` threw an `ArrayIndexOutOfBoundsException`. One clause caught both, and `e.getClass()` reported which one had arrived.

**The idea.**
*The mechanics.* In a multi-catch, `e` has the closest common supertype of the listed types, so you can call only the methods they share. `e` is also implicitly `final`, which means the handler can't assign to it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.20">[4]</abbr></a>.

*Concrete bite.* The alternatives may not be related by subclassing <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.20">[4]</abbr></a>. `NumberFormatException` extends `IllegalArgumentException`, so listing both is redundant — and javac tells you so:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        try {
            println(Integer.parseInt("ten"));
        } catch (NumberFormatException | IllegalArgumentException e) {
            println("bad number");
        }
    }
}
```

**Compiler error:**
```
Main.java:7: error: Alternatives in a multi-catch statement cannot be related by subclassing
        } catch (NumberFormatException | IllegalArgumentException e) {
                                         ^
  Alternative NumberFormatException is a subclass of alternative IllegalArgumentException
1 error
```

Keep only `IllegalArgumentException`, since it already catches its subclass.

*Watch out: a general `catch` before a specific one.* Clauses are tried in order. Put `catch (Exception e)` first, and it catches everything, so a later `catch (NumberFormatException e)` could never run. That's a compile-time error <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-11.html#jls-11.2.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 11.2.3">[3]</abbr></a>:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        try {
            println(Integer.parseInt("ten"));
        } catch (Exception e) {
            println("something failed");
        } catch (NumberFormatException e) {
            println("bad number");
        }
    }
}
```

**Compiler error:**
```
Main.java:9: error: exception NumberFormatException has already been caught
        } catch (NumberFormatException e) {
          ^
1 error
```

The fix: put the specific clause first, and the general one last.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Order `catch` clauses from specific to general. When two unrelated exceptions need the same handling, write one multi-catch clause instead of two identical bodies.

- The cost: inside a multi-catch, `e` offers only what the types share, and you can't reassign it.
- The payoff: one handler, no duplicated code, and a compiler that rejects clauses that could never run.

</div>

---

## 4. `throw`, `throws`, and custom exceptions

Three tools let you raise failures and give them names:

- `throw` raises an exception <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.18" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.18">[8]</abbr></a>.
- `throws` declares that a method may raise a checked exception <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.6" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.4.6">[9]</abbr></a>.
- Your own exception class extends either `Exception` (checked) or `RuntimeException` (unchecked).

A custom type gives the failure a name, and carries its data along.

```java run
import static java.lang.IO.println;

class InsufficientFundsException extends Exception {
    InsufficientFundsException(String msg) { super(msg); }
}

class Account {
    int balance = 100;
    void withdraw(int amount) throws InsufficientFundsException {
        if (amount > balance) {
            throw new InsufficientFundsException("need " + amount + ", have " + balance);
        }
        balance -= amount;
    }
}

public class Main {
    public static void main(String[] args) {
        Account acct = new Account();
        try {
            acct.withdraw(50);
            println("balance: " + acct.balance);
            acct.withdraw(100);
        } catch (InsufficientFundsException e) {
            println("denied: " + e.getMessage());
        }
    }
}
```

**Output:**
```
balance: 50
denied: need 100, have 50
```

**Analysis.**

- `withdraw(50)` succeeded (leaving a balance of `50`).
- `withdraw(100)` saw that `amount > balance` and threw an `InsufficientFundsException`. The exception unwound out of `withdraw` to the `catch`, which printed the message it carried.
- `InsufficientFundsException extends Exception`, so it's *checked*. That's why `withdraw` declares `throws InsufficientFundsException`, and why the caller must handle it.

The custom type turns the failure into a named, catchable thing with its own data.

**The idea.**
*The mechanics.* `throw` stops the current method and propagates the exception up the call stack. Each caller in turn is abandoned, until a matching `catch` turns up. If none does, the thread ends, and by default a **stack trace** is printed: first the exception, then one `at` line per method it passed through, innermost first. `throws` declares that propagation in the method's signature.

In this example, no method catches the exception, so the trace shows the whole path:

```java run
import static java.lang.IO.println;

public class Main {
    static int checkAge(int age) {
        if (age < 0) {
            throw new IllegalArgumentException("negative age: " + age);
        }
        return age;
    }
    static int register(int age) {
        return checkAge(age) + 1000;
    }
    public static void main(String[] args) {
        println(register(30));
        println(register(-5));
        println("never printed");
    }
}
```

**Output** *(prints `1030`, then a thrown exception):*
```
1030
Exception in thread "main" java.lang.IllegalArgumentException: negative age: -5
	at Main.checkAge(Main.java:6)
	at Main.register(Main.java:11)
	at Main.main(Main.java:15)
```

Read it from the top down. The first `at` line is where the exception was thrown: `checkAge`, line 6. Each line below it is a caller that was waiting: `register` at line 11, then `main` at line 15. When you're debugging, the first line under the message is the one to open first.

*Concrete bite.* A custom exception beats a generic one (`throw new Exception("...")`). Callers can `catch (InsufficientFundsException e)` specifically, and tell it apart from other failures. The type itself documents the condition, and the message (`super(msg)`) and any extra fields travel with it to the handler.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** `throw` a *specific* exception type (a custom one when no standard type fits), and declare checked ones with `throws`. Extend `Exception` for conditions callers should handle, and `RuntimeException` for misuse and bugs.

- The cost is a class per condition, plus the `throws` plumbing.
- The payoff: failures that are named, catchable by type, and self-documenting — far better than error codes or a bare boolean return.

</div>

---

## 5. `finally`: cleanup that always runs

A `finally` block attached to a `try` runs **no matter how the `try` exits** — normal completion, a caught exception, or even a `return`. That makes it the place for cleanup that must always happen.

```java run
import static java.lang.IO.println;

public class Main {
    static String process() {
        try {
            return "from try";
        } finally {
            println("finally ran");
        }
    }
    public static void main(String[] args) {
        println(process());
    }
}
```

**Output:**
```
finally ran
from try
```

**Analysis.** It *looks* as if `finally` ran before the `try`. It didn't. The `try` ran first, but its result is printed by `main`, and `main` can't print until `process()` hands the value back. Step by step:

1. `main` calls `process()`. Nothing is printed yet: `println(...)` needs its argument first.
2. The `try` evaluates `"from try"` and sets it aside as the pending return value. The method doesn't leave yet.
3. On the way out, `finally` runs and prints `finally ran` *itself*.
4. Only now does `process()` return the saved `"from try"`, and `main` prints it.

So running and printing are two different things. The `try` did its work first, quietly. Its words were spoken later, by `main`. Add a print inside the `try` and the true order shows up:

```java run
import static java.lang.IO.println;

public class Main {
    static String process() {
        try {
            println("try ran");
            return "from try";
        } finally {
            println("finally ran");
        }
    }
    public static void main(String[] args) {
        println(process());
    }
}
```

**Output:**
```
try ran
finally ran
from try
```

`finally` intercepts every exit path, including a `return` in the middle of the `try`. That's what makes it reliable for cleanup.

**The idea.**
*The mechanics.* Whatever ends the `try` — completion, an exception, or a `return` — the `finally` block runs on the way out <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.20.2">[5]</abbr></a>. For a `return`, the value is computed first, then `finally` runs, and then control leaves.

Because the value is computed *before* `finally` runs, changing the variable inside `finally` doesn't change what the method returns:

```java run
import static java.lang.IO.println;

public class Main {
    static int process() {
        int x = 1;
        try {
            return x;
        } finally {
            x = 2;
            println("finally set x to " + x);
        }
    }
    public static void main(String[] args) {
        println("returned: " + process());
    }
}
```

**Output:**
```
finally set x to 2
returned: 1
```

The `return x` had already copied `1` aside. `finally` changed the variable, not the saved value. (With an object, `finally` could still change the object's *contents*, since the saved value is a reference to the same object.)

*When `finally` doesn't run.* `finally` only runs when control *leaves* the `try`. So it's skipped whenever the thread never leaves:

- `System.exit` is called inside the `try`. It shuts down the JVM and never returns <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Runtime.html" target="_blank" rel="noopener noreferrer"><abbr title="java.lang.Runtime, Java SE 25 API (exit)">[11]</abbr></a>.
- The process is killed (for example `kill -9`), the JVM crashes, or the machine loses power.
- The `try` never ends: an infinite loop, or a thread stuck in a deadlock.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        try {
            println("in try");
            System.exit(0);
        } finally {
            println("finally ran");
        }
    }
}
```

**Output:**
```
in try
```

The JVM stopped inside the `try`, so there's no `finally ran`. Whatever you write in that `finally`, even a `return`, never executes.

If you need cleanup when the program exits, register a **shutdown hook**: a thread you hand to the JVM in advance, which it starts when it begins shutting down <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Runtime.html" target="_blank" rel="noopener noreferrer"><abbr title="java.lang.Runtime, Java SE 25 API (exit, addShutdownHook)">[11]</abbr></a>:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Runtime.getRuntime().addShutdownHook(
            new Thread(() -> println("hook: cleaning up"))
        );

        try {
            println("in try");
            System.exit(0);
        } finally {
            println("finally ran");
        }
    }
}
```

**Output:**
```
in try
hook: cleaning up
```

`main` registered the hook first; the JVM kept it aside without running it. `System.exit` began the shutdown, the JVM ran the hook, and then the program ended. `finally` still didn't get its chance, but the hook did. Hooks also run when the program ends normally or on Ctrl+C. They don't run on a hard kill or a crash, and nothing can.

*Concrete bite.* The surprise is that `finally ran` comes before `from try`, because people expect a `return` to leave immediately. It doesn't. `finally` always gets its turn first — and that's the whole point. You can release the lock or close the file, even if you bailed out early.

*Watch out: a `return` inside `finally`.* If `finally` itself ends abruptly, through a `return` or a `throw`, that outcome replaces the `try`'s, and the original exception is discarded <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.20.2">[5]</abbr></a>:

```java run
import static java.lang.IO.println;

public class Main {
    static String process() {
        try {
            throw new IllegalStateException("the real problem");
        } finally {
            return "from finally";
        }
    }
    public static void main(String[] args) {
        println(process());
    }
}
```

**Output:**
```
from finally
```

The `IllegalStateException` simply vanished: no crash, no trace, just an ordinary return value. javac compiles this without a word. Only if you pass the `-Xlint:finally` option does it warn you: `finally clause cannot complete normally`.

Think of it this way: the `try` has something ready to leave with, a value or an exception. If `finally` produces its *own* way out, a `return` or a new exception, that one overwrites the original. Java carries only one outcome out of a block. Keep this in mind for the next section: a `close()` that throws inside `finally` triggers exactly the same overwrite.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Put must-always-run cleanup in `finally`, and never `return` (or `throw`) from inside it. For cleanup at program exit, use a shutdown hook, since `System.exit` skips `finally`.

- The cost: `finally` runs on every path, so a misused one can mask the `try`'s outcome.
- The payoff: cleanup that's guaranteed no matter how the block exits. For *resources*, the next section's tool is even cleaner.

</div>

---

## 6. `try`-with-resources

Closing resources by hand in `finally` is verbose and easy to get wrong. With **`try`-with-resources**, you declare the resource in parentheses right after `try`. Any object that implements `AutoCloseable` is then **closed automatically** when the block exits, in the reverse order of opening <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.20.3">[6]</abbr></a>.

```java run
import static java.lang.IO.println;

class Resource implements AutoCloseable {
    String name;
    Resource(String name) { this.name = name; println("open " + name); }
    void use() { println("use " + name); }
    @Override public void close() { println("close " + name); }
}

public class Main {
    public static void main(String[] args) {
        try (Resource r = new Resource("file")) {
            r.use();
        }
        println("after");
    }
}
```

**Output:**
```
open file
use file
close file
after
```

**Analysis.** The resource opened and got used. Then `close()` ran *automatically* as the `try` block exited — before `after` printed, and with no explicit `finally`. Had `use()` thrown, `close()` would still have run. Think of `try`-with-resources as `finally`-based cleanup, specialized for anything `AutoCloseable` (files, streams, connections, locks), and generated correctly for you.

The only requirement is the type: `AutoCloseable` is an interface with a single method, `close()`. That's what `Resource implements AutoCloseable` promises.

With several resources, separate them with `;`. They close in the reverse order of opening, so `try (Resource a = new Resource("A"); Resource b = new Resource("B"))` prints open A, open B, then close B, close A. A later resource may depend on an earlier one (a reader built on a file), so it gets closed while the earlier one still works.

**The idea.**
*The mechanics.* The compiler expands `try (R r = ...)` into a `try`/`finally` that calls `r.close()` on exit <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20.3.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.20.3.1">[7]</abbr></a>. So there *is* a `finally` — you just don't write it. In outline, the compiler produces something like this (a simplified sketch, not something you'd write yourself):

```java
// requires: an enclosing method and the Resource class — a sketch of the compiler's expansion, not runnable
Resource r = new Resource("file");
Throwable primary = null;
try {
    r.use();
} catch (Throwable t) {
    primary = t;                      // remember the real error
    throw t;
} finally {
    if (primary != null) {
        try {
            r.close();
        } catch (Throwable closeError) {
            primary.addSuppressed(closeError);   // keep it, don't let it win
        }
    } else {
        r.close();
    }
}
```

The interesting part is the `primary` bookkeeping. That's what you'd most likely get wrong by hand, and it's what handles the edge cases: it closes the resource even if the body throws. And if the body threw *and* `close()` throws too, the `close()` exception is **suppressed**: it gets attached to the body's exception, which is the one you catch <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.20.3">[6]</abbr></a>:

```java run
import static java.lang.IO.println;

class Resource implements AutoCloseable {
    String name;
    Resource(String name) { this.name = name; println("open " + name); }
    @Override public void close() {
        println("close " + name);
        throw new IllegalStateException("close of " + name + " failed");
    }
}

public class Main {
    public static void main(String[] args) {
        try (Resource r = new Resource("file")) {
            throw new IllegalArgumentException("body failed");
        } catch (IllegalArgumentException e) {
            println("caught: " + e.getMessage());
            for (Throwable s : e.getSuppressed()) {
                println("suppressed: " + s.getMessage());
            }
        }
    }
}
```

**Output:**
```
open file
close file
caught: body failed
suppressed: close of file failed
```

**Analysis.** The resource was closed before the `catch` ran. The body's `body failed` is the exception that arrived, so the real cause isn't lost. The `close()` failure rode along with it, and `getSuppressed()` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Throwable.html" target="_blank" rel="noopener noreferrer"><abbr title="java.lang.Throwable, Java SE 25 API (getSuppressed)">[12]</abbr></a> returned it.

*Concrete bite.* The alternative — a manual `finally { r.close(); }` — is where leaks hide. Forget it, get the ordering wrong, or let `close()` itself throw and mask the real error, and a file handle or connection leaks.

The masking is the subtle one, so let's watch it happen. This fake log file simulates a real-world failure: writing fails because the disk is full, and then closing fails too, because the stream is now in a bad state. The same work is done twice, once closed by hand and once with `try`-with-resources:

```java run
import static java.lang.IO.println;

class LogFile implements AutoCloseable {
    LogFile() { println("open log.txt"); }

    void write(String text) {
        println("writing: " + text);
        throw new IllegalStateException("disk full");
    }

    @Override public void close() {
        println("closing log.txt");
        throw new IllegalStateException("stream closed");
    }
}

public class Main {
    static void manualClose() {
        LogFile log = new LogFile();
        try {
            log.write("order #42 saved");
        } finally {
            log.close();
        }
    }

    static void autoClose() {
        try (LogFile log = new LogFile()) {
            log.write("order #42 saved");
        }
    }

    public static void main(String[] args) {
        println("--- manual finally ---");
        try {
            manualClose();
        } catch (Exception e) {
            println("ERROR: " + e.getMessage());
        }

        println("--- try-with-resources ---");
        try {
            autoClose();
        } catch (Exception e) {
            println("ERROR: " + e.getMessage());
            for (Throwable s : e.getSuppressed()) {
                println("  also: " + s.getMessage());
            }
        }
    }
}
```

**Output:**
```
--- manual finally ---
open log.txt
writing: order #42 saved
closing log.txt
ERROR: stream closed
--- try-with-resources ---
open log.txt
writing: order #42 saved
closing log.txt
ERROR: disk full
  also: stream closed
```

**Analysis.** In the manual version, `write` threw `disk full`, and Java was carrying it out of the `try`. On the way, `finally` called `close()`, which threw `stream closed`. Java carries only one exception out of a block, and the new one from `finally` won — the same overwrite as a `return` inside `finally`. `disk full` was silently discarded.

Imagine reading that log in production. It says `stream closed`, so you go hunting for a stream-handling bug that doesn't exist, while the real problem — a full disk — stays invisible. In the `try`-with-resources version, the real cause is on top and the close failure rides along as a note. You'd know to free disk space immediately.

The work was identical in both. The only difference is who wrote the cleanup: you, or the compiler. `try`-with-resources removes that whole class of bug by construction. The close isn't optional, and it isn't yours to forget.

*Adding your own `catch` and `finally`.* A `try`-with-resources can still have its own `catch` and `finally` clauses. The key is the order: the resource is closed *first*, as soon as the body ends, and only then do your `catch` and `finally` run <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20.3.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.20.3.2">[13]</abbr></a>:

```java run
import static java.lang.IO.println;

class Resource implements AutoCloseable {
    String name;
    Resource(String name) { this.name = name; println("open " + name); }
    @Override public void close() { println("close " + name); }
}

public class Main {
    public static void main(String[] args) {
        try (Resource r = new Resource("file")) {
            println("body");
            throw new RuntimeException("oops");
        } catch (RuntimeException e) {
            println("catch: " + e.getMessage());
        } finally {
            println("my finally");
        }
    }
}
```

**Output:**
```
open file
body
close file
catch: oops
my finally
```

By the time your `catch` or `finally` runs, the resource is already closed. The compiler enforces this: the resource variable is in scope only inside the `try` body, so referring to `r` in `finally` doesn't compile:

```java run
import static java.lang.IO.println;

class Resource implements AutoCloseable {
    String name;
    Resource(String name) { this.name = name; println("open " + name); }
    @Override public void close() { println("close " + name); }
}

public class Main {
    public static void main(String[] args) {
        try (Resource r = new Resource("file")) {
            println("body");
        } finally {
            println("closed? " + r.name);
        }
    }
}
```

**Compiler error:**
```
Main.java:14: error: cannot find symbol
            println("closed? " + r.name);
                                 ^
  symbol:   variable r
  location: class Main
1 error
```

Use your own `catch` to handle the error, and your own `finally` for cleanup unrelated to the resource (logging "done", resetting a flag).

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Use `try`-with-resources for anything you must close — files, streams, sockets, connections, locks. Save a bare `finally` for cleanup that isn't an `AutoCloseable`.

- The cost: your resource type must implement `AutoCloseable`.
- The payoff: guaranteed, correctly ordered, exception-safe cleanup, with none of the manual `finally` boilerplate. [I/O, Files & NIO.2](/synapse/programming-languages/java/advanced/io-files-and-nio2) uses it for real file I/O.

</div>

---

## 7. Mental-model summary

| Principle | Consequence |
|---|---|
| `try`/`catch` transfers control to a handler on a throw | An anticipated failure becomes recoverable, not a crash |
| Checked exceptions must be caught or declared; unchecked need not | A checked call without handling won't compile; a `RuntimeException` only fails at run time |
| `catch` clauses are tried in order; multi-catch joins unrelated types with `\|` | Specific before general; related alternatives or an unreachable clause won't compile |
| `throw` raises, `throws` declares, custom types name the failure | Callers can `catch` a specific type and read its data |
| An uncaught exception unwinds every caller | The stack trace lists the thrower first, then each waiting caller |
| `finally` runs on every exit path, even a `return` | Reliable cleanup — but a `return`/`throw` inside it discards the `try`'s exception |
| A `return` value is computed and saved *before* `finally` runs | `finally` prints before the caller prints the value; reassigning the variable in `finally` doesn't change it |
| `finally` runs only when control leaves the `try` | `System.exit`, a kill or a crash skips it; shutdown hooks run on `System.exit` and normal exit |
| `try`-with-resources auto-closes any `AutoCloseable`, last opened first | Guaranteed, ordered close; a failing `close()` is kept as a suppressed exception |
| The resource closes before your own `catch`/`finally` run | The resource is already closed (and out of scope) in those clauses |
| A hand-written `finally { r.close(); }` that throws overwrites the body's exception | The real cause is lost; `try`-with-resources keeps it and suppresses the close failure |

## 8. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `unreported exception IOException; must be caught or declared to be thrown` | a checked exception isn't handled | wrap it in `try`/`catch`, or add `throws` to the method |
| `exception IOException is never thrown in body of corresponding try statement` | a `catch` for a checked exception the `try` cannot throw | remove the `catch`, or catch what the code does throw |
| `exception NumberFormatException has already been caught` | a general `catch` sits above a specific one | put the specific clause first |
| `Alternatives in a multi-catch statement cannot be related by subclassing` | one listed type extends another | keep only the supertype |
| An exception crashes despite a `catch` | the `catch` type doesn't match the thrown one | catch the actual type (the trace's first line names it) |
| `Exception in thread "main"` and a list of `at` lines | an exception no method caught | the first `at` line is where it was thrown; the first line naming your own code is where to look |
| The top `at` line is in a method that looks correct | the top frame is where a bad value was *noticed*; a caller further down *made* it and passed it in | walk down the `at` lines, asking at each one where the value came from, until you reach the line that made it |
| The trace ends with `Caused by:` lines | one exception was wrapped inside another | read the last `Caused by` first: it names the root cause |
| Cleanup didn't run on an early `return` | it was not in `finally` | put it in `finally`, or use `try`-with-resources |
| An exception "disappeared" | a `return` or `throw` inside `finally` replaced it | never exit from `finally`; compile with `-Xlint:finally` to be warned |
| `finally` didn't run | `System.exit` stopped the JVM inside the `try` | don't call `System.exit` where cleanup is pending; put exit-time cleanup in a shutdown hook |
| `finally` seems to run "before" the `try` | the `try`'s result is printed by the caller, after `finally` already printed | add a print inside the `try` to see the real order |
| Changing a variable in `finally` didn't change the return value | the value was saved when `return` ran | compute the final value before `return` |
| The log shows a `close()` error, but not the real failure | a hand-written `finally` called a `close()` that threw, overwriting the body's exception | use `try`-with-resources |
| A `close()` failure seems lost | it was suppressed behind the body's exception | read `e.getSuppressed()` |
| `cannot find symbol` for the resource in `catch`/`finally` | the resource variable is scoped to the `try` body, and is already closed | use it inside the body only |
| A file/stream/connection leaked | it was closed by hand, or not at all | use `try`-with-resources so `close()` is guaranteed |

</div>

**Go deeper:** [Why Does the Stack Trace Blame the Wrong Method?](/synapse/programming-languages/java/deep-dives/stack-traces-and-the-debugger) reads a stack trace with four questions, walks down the frames to the line that made a bad value, follows chained exceptions to their root cause, and shows what to do when a trace arrives in a production log.

---

## ✅ Check yourself

At least one check per objective. Answer before you open anything.

```quiz
{"prompt": "What is printed?", "input": "int total = 0;\nfor (String s : new String[] {\"1\", \"x\", \"3\"}) {\n    try {\n        total += Integer.parseInt(s);\n    } catch (NumberFormatException e) {\n        System.out.println(\"skipped \" + s);\n    }\n}\nSystem.out.println(\"total: \" + total);", "lang": "java", "options": ["skipped x, then total: 4", "total: 4 only", "a NumberFormatException stack trace"], "answer": "skipped x, then total: 4"}
```

```quiz
{"prompt": "What happens?", "input": "static void read() throws IOException { }\n\npublic static void main(String[] args) {\n    read();\n}", "lang": "java", "options": ["It compiles, and runs fine because read() never throws", "It compiles, then crashes at run time", "unreported exception IOException; must be caught or declared to be thrown"], "answer": "unreported exception IOException; must be caught or declared to be thrown"}
```

```quiz
{"prompt": "Does catch (NumberFormatException | IllegalArgumentException e) compile?", "options": ["Yes", "No: the alternatives are related by subclassing", "No: a multi-catch needs checked exceptions"], "answer": "No: the alternatives are related by subclassing"}
```

```quiz
{"prompt": "Each Resource prints on open and on close. In what order?", "input": "try (Resource a = new Resource(\"A\");\n     Resource b = new Resource(\"B\")) {\n    System.out.println(\"use both\");\n}", "lang": "java", "options": ["open A, open B, use both, close A, close B", "open A, open B, use both, close B, close A", "open A, use both, close A, open B, close B"], "answer": "open A, open B, use both, close B, close A"}
```

```quiz
{"prompt": "What does the caller see?", "input": "static String f() {\n    try {\n        throw new IllegalStateException();\n    } finally {\n        return \"from finally\";\n    }\n}", "lang": "java", "options": ["The IllegalStateException", "Both: the value, then the exception", "The value \"from finally\"; the exception is lost"], "answer": "The value \"from finally\"; the exception is lost"}
```

```quiz
{"prompt": "What does f() return?", "input": "static int f() {\n    int x = 1;\n    try {\n        return x;\n    } finally {\n        x = 2;\n    }\n}", "lang": "java", "options": ["1", "2", "It doesn't compile"], "answer": "1"}
```

```quiz
{"prompt": "main runs this. What is printed?", "input": "Runtime.getRuntime().addShutdownHook(new Thread(() -> println(\"hook\")));\ntry {\n    println(\"in try\");\n    System.exit(0);\n} finally {\n    println(\"finally\");\n}", "lang": "java", "options": ["in try, finally, hook", "in try, hook", "in try only"], "answer": "in try, hook"}
```

```quiz
{"prompt": "Resource prints on open and close. In what order?", "input": "try (Resource r = new Resource(\"file\")) {\n    throw new RuntimeException(\"oops\");\n} catch (RuntimeException e) {\n    println(\"catch\");\n} finally {\n    println(\"finally\");\n}", "lang": "java", "options": ["open, catch, close, finally", "open, close, catch, finally", "open, catch, finally, close"], "answer": "open, close, catch, finally"}
```

```quiz
{"prompt": "What does the caller's catch receive?", "input": "try {\n    // the body throws \"disk full\"\n} finally {\n    log.close();  // throws \"stream closed\"\n}", "lang": "java", "options": ["\"disk full\", with \"stream closed\" suppressed", "\"stream closed\"; \"disk full\" is lost", "Both, as two separate exceptions"], "answer": "\"stream closed\"; \"disk full\" is lost"}
```

<details>
<summary>Answers to the 🧪 box at the end of this lesson (predict first, then open)</summary>

**1. The total of `{"1", "x", "3"}`**

It prints `total: 4`. The `catch` handles `"x"` and the loop moves on, so only `1 + 3` is added.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int total = 0;
        for (String s : new String[] { "1", "x", "3" }) {
            try {
                total += Integer.parseInt(s);
            } catch (NumberFormatException e) {
                println("skipped " + s);
            }
        }
        println("total: " + total);
    }
}
```

**Output:**
```
skipped x
total: 4
```

**2. Calling `read() throws IOException` without a `try`**

It doesn't compile. `IOException` is **checked**, so the caller must catch it or declare it. Fix it with `throws IOException` on `main`, or wrap the call in a `try`.

Delete the first `//` on the marked line to see the rejection:

```java run
import java.io.IOException;

import static java.lang.IO.println;

public class Main {
    static void read() throws IOException {
        println("reading");
    }

    public static void main(String[] args) {
        // read();   // ✗ javac: unreported exception IOException; must be caught or declared to be thrown
        try {
            read();
        } catch (IOException e) {
            println("failed: " + e.getMessage());
        }
    }
}
```

**Output:**
```
reading
```

**3. Two resources, `A` then `B`**

They open in order, `A` then `B`, and close in **reverse** order, `B` then `A`. A resource opened later may depend on an earlier one (think of a reader built on a file), so it's closed while the earlier one still works.

```java run
import static java.lang.IO.println;

class Resource implements AutoCloseable {
    String name;
    Resource(String name) { this.name = name; println("open " + name); }
    @Override public void close() { println("close " + name); }
}

public class Main {
    public static void main(String[] args) {
        try (Resource a = new Resource("A"); Resource b = new Resource("B")) {
            println("use both");
        }
    }
}
```

**Output:**
```
open A
open B
use both
close B
close A
```

**4. `LogFile`: `stream closed` against `disk full`**

- **Manual version:** `write` threw `disk full`, then `finally` called `close()`, which threw `stream closed`. An exception thrown in `finally` replaces the one already on its way out, so `disk full` was lost.
- **`try`-with-resources version:** the body's exception stays the one you catch, so it reports `disk full`. The `close()` failure is attached to it as a **suppressed** exception, as the [Section 6](#6-try-with-resources) run shows.

</details>

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 11.1.1 "The Kinds of Exceptions" (the checked and unchecked exception classes) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-11.html#jls-11.1.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-11.html#jls-11.1.1</a>
2. *The Java Language Specification, Java SE 25*, Section 11.2 "Compile-Time Checking of Exceptions" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-11.html#jls-11.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-11.html#jls-11.2</a>
3. *The Java Language Specification, Java SE 25*, Section 11.2.3 "Exception Checking" (a `catch` the `try` cannot reach; a `catch` a preceding clause already covers) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-11.html#jls-11.2.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-11.html#jls-11.2.3</a>
4. *The Java Language Specification, Java SE 25*, Section 14.20 "The `try` statement" (multi-catch; alternatives may not be subtypes; the parameter is implicitly `final`) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20</a>
5. *The Java Language Specification, Java SE 25*, Section 14.20.2 "Execution of `try`-`finally` and `try`-`catch`-`finally`" (an abrupt `finally` discards the earlier reason) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20.2</a>
6. *The Java Language Specification, Java SE 25*, Section 14.20.3 "`try`-with-resources" ("closed in the reverse order"; a later exception "is suppressed") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20.3</a>
7. *The Java Language Specification, Java SE 25*, Section 14.20.3.1 "Basic `try`-with-resources" (the translation to `try`/`finally`) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20.3.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20.3.1</a>
8. *The Java Language Specification, Java SE 25*, Section 14.18 "The `throw` Statement" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.18" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.18</a>
9. *The Java Language Specification, Java SE 25*, Section 8.4.6 "Method Throws" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.6" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.6</a>
10. `java.lang.Error`, Java SE 25 API ("serious problems that a reasonable application should not try to catch") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Error.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Error.html</a>
11. `java.lang.Runtime`, Java SE 25 API (`exit`: "An invocation of this method never returns normally"; `addShutdownHook`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Runtime.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Runtime.html</a>
12. `java.lang.Throwable`, Java SE 25 API (`getSuppressed`: exceptions "suppressed, typically by the try-with-resources statement") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Throwable.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Throwable.html</a>
13. *The Java Language Specification, Java SE 25*, Section 14.20.3.2 "Extended `try`-with-resources" (resources are closed before any `catch` or `finally` clause runs) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20.3.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20.3.2</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Predict the output of a loop that `parseInt`s `{"1", "x", "3"}` inside a `try`/`catch`, sums the valid values, and prints the total.
2. Predict whether you can call a method `void read() throws IOException` from `main` without a `try`, and what error you get if you can't.
3. Predict the exact order of lines printed by a `try`-with-resources that opens two resources, `A` then `B` (each printing on open and on close). Explain why `B` closes before `A`.
4. Take the `LogFile` example from section 6 and explain, in one sentence each, why the manual version reports `stream closed` and the `try`-with-resources version reports `disk full`.

</div>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
