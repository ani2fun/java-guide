---
title: Encapsulation & Access Modifiers
summary: Encapsulation hides an object's data behind a controlled interface. Fields go private, and only methods that can enforce invariants reach them. private, package-private, protected and public set visibility, getters and setters gate access, and final fields with no setters make an object immutable and safe to share. Every rule is shown as real output or a real compiler error.
prereqs: []
---

# Encapsulation & Access Modifiers — Controlling Access

If a class exposes its raw fields, it can't defend itself. Anyone can set `balance` to `-999`, and the class has no way to object.

**Encapsulation** is the fix. You hide the data (`private`), and expose only methods that *control* how it changes. The class can then enforce its own rules. These rules are called **invariants**: facts about its fields that must hold after every operation.

The **access modifiers** are `private`, `protected` and `public`. You can also write none at all, which is called package-private. Together, they give you four levels of who can see each field and method.

If you push encapsulation to its limit, you get **immutable** objects: data that's set once at construction and never changes. You can share such objects without the aliasing surprise from [Classes & Objects](/synapse/programming-languages/java/classes-and-objects/classes-and-objects).

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- **Encapsulation** hides data (`private`) behind methods that control how it changes, so a class can enforce its **invariants**.
- The **access modifiers** set four levels of who can see each field and method.
- At its limit, encapsulation gives you **immutable** objects, which are set once, never change, and are safe to share.

</div>

This lesson builds on [classes and objects](/synapse/programming-languages/java/classes-and-objects/classes-and-objects), and especially on aliasing, the problem that immutability solves. Every output below came from compiling and running the code.

**You'll be able to:** predict whether code that reads a `private` field compiles, from the class it sits in; write a method that guards an invariant, and name the path that still bypasses the guard; pick the narrowest access level for a member, from who needs it; explain why `final` fields alone may not make a class immutable, and fix a leaked array with a copy.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [Hiding data with `private`](#1-hiding-data-with-private)
2. [Getters, setters, and invariants](#2-getters-setters-and-invariants)
3. [The four access levels](#3-the-four-access-levels)
4. [Immutability by design](#4-immutability-by-design)
5. [Mental-model summary](#5-mental-model-summary)
6. [Gotcha checklist](#6-gotcha-checklist)
7. [Check yourself](#-check-yourself)
8. [Sources](#-sources)

---

## 1. Hiding data with `private`

When you mark a field `private`, only code *inside* its own class can touch it. Code anywhere else has to go through the methods that the class chooses to expose. One example is a **getter**, a method that reads the field for you.

```java run
import static java.lang.IO.println;

class Account {
    private int balance;
    Account(int initial) { balance = initial; }
    int getBalance() { return balance; }
}

public class Main {
    public static void main(String[] args) {
        Account acct = new Account(100);
        println(acct.getBalance());
    }
}
```

**Output:**
```
100
```

**Analysis.** `balance` is `private`, so `main` can't read it directly. Instead, it calls `getBalance()`, a method that the `Account` class provides on purpose. The class now stands between its data and the outside world, and every access goes through code that the class controls.

The **compiler** enforces `private`. You can use a `private` member (a field or method) only inside the top-level class that contains it, which means the outermost class <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.6.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 6.6.1">[1]</abbr></a>. If code anywhere else uses it, the compiler rejects that code before the program ever runs.

**See it in action.** If you use the field directly, the code won't compile:

```java run
import static java.lang.IO.println;

class Account {
    private int balance;
    Account(int initial) { balance = initial; }
}

public class Main {
    public static void main(String[] args) {
        Account acct = new Account(100);
        println(acct.balance);
    }
}
```

**Compiler error:**
```
Main.java:11: error: balance has private access in Account
        println(acct.balance);
                    ^
1 error
```

The compiler rejects `acct.balance` because `balance` is `private` to `Account`, and `main` is outside that class. The compiler checks this wall for you. It isn't a convention that you can quietly ignore.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Make fields `private` by default. Expose what an object can do, not its data.

The cost is some extra code: accessor methods for the data that you *do* want to share. The payoff is that the ways to touch a field shrink from "everywhere" to "the few methods in this class". That's what lets you enforce the invariants in the next section.

</div>

---

## 2. Getters, setters, and invariants

Sending access through methods pays off, because a method can **check**. A **setter** (a method that changes a field) can reject or adjust bad input, so the object never ends up in an invalid state. A field on its own can never do that. This book names a getter `getX` and a setter `setX`.

```java run
import static java.lang.IO.println;

class Account {
    private int balance;
    Account(int initial) { balance = initial; }
    int getBalance() { return balance; }
    void deposit(int amount) {
        if (amount <= 0) {
            println("ignored invalid deposit: " + amount);
            return;
        }
        balance += amount;
    }
}

public class Main {
    public static void main(String[] args) {
        Account acct = new Account(100);
        acct.deposit(50);
        acct.deposit(-30);
        println(acct.getBalance());
    }
}
```

**Output:**
```
ignored invalid deposit: -30
150
```

**Analysis.** `deposit(50)` passed the check and raised the balance to `150`. The guard caught `deposit(-30)` and rejected it, so the balance didn't change.

The method enforced the invariant "deposits must be positive". The class can guarantee it because `balance` is `private`, and `deposit` is the only way to add money. (Real code usually *throws an exception* here instead of printing. [Exceptions](/synapse/programming-languages/java/robust-oop/exceptions) shows how.)

A method that changes state works like a gate. It checks the input before it changes anything, so the invariants hold after every call. When a field is `private`, the class's own methods and constructors are the only paths to it. If you guard every one of them, no path leads to an invalid value.

**See it in action.** A `public` field has no gate, so it accepts anything:

```java run
import static java.lang.IO.println;

class Account {
    public int balance;
}

public class Main {
    public static void main(String[] args) {
        Account acct = new Account();
        acct.balance = -999;
        println(acct.balance);
    }
}
```

**Output:**
```
-999
```

With `balance` public, `acct.balance = -999` succeeds. The class never gets a chance to object, and a "bank account" now holds `-999`. No method can enforce a rule, because the assignment skips the methods entirely.

**Watch out: a guard the constructor skips.** The constructor is a way in too. Here, `deposit` has a guard, but the constructor stores whatever you give it:

```java run
import static java.lang.IO.println;

class Account {
    private int balance;
    Account(int initial) { balance = initial; }
    int getBalance() { return balance; }
    void deposit(int amount) {
        if (amount <= 0) {
            println("ignored invalid deposit: " + amount);
            return;
        }
        balance += amount;
    }
}

public class Main {
    public static void main(String[] args) {
        Account acct = new Account(-50);
        acct.deposit(-30);
        println(acct.getBalance());
    }
}
```

**Output:**
```
ignored invalid deposit: -30
-50
```

The guard in `deposit` worked, yet the account is still invalid, because `new Account(-50)` never went through it. Put the same check in the constructor. An invariant holds only if *every* way in checks it, and that includes construction.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Let other code change your data only through methods that check it, not through public fields. Check in the constructor as well. Then the class checks its invariants at the few places where state changes.

The cost is more code than a public field: a getter and a guarded setter, instead of a single variable. The payoff is that "an account can't break its rules" is built into the class. You don't have to hope that every caller behaves.

</div>

---

## 3. The four access levels

A **package** is a named group of classes, such as `java.util`. A file with no `package` line, like every program in this book, belongs to the **unnamed package** <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.4.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 7.4.2">[2]</abbr></a>. [Packages, Modules & the Build](/synapse/programming-languages/java/robust-oop/packages-modules-and-the-build) shows how to name your own.

Every field, method and constructor has one of four levels of visibility <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.6.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 6.6.1">[1]</abbr></a>. Here they are, from most to least restrictive:

| Modifier | Visible to | Use for |
|---|---|---|
| `private` | code inside the same top-level class | internal state and helpers |
| *(none)*: package-private | classes in the same package | package-internal collaboration |
| `protected` | the same package, **and** subclasses | members subclasses need ([Inheritance & Polymorphism](/synapse/programming-languages/java/robust-oop/inheritance-and-polymorphism)) |
| `public` | everyone (with modules, only if the package is exported) | the class's intended interface |

A member with no modifier is package-private. All the classes in one Run-button program share the unnamed package, so they can see each other's package-private members.

`private` works per **class**, not per file. Another top-level class in the same file can't see a `private` member:

```java run
class Account {
    private int balance = 100;
}

class Auditor {
    int peek(Account a) { return a.balance; }
}

public class Main {
    public static void main(String[] args) { }
}
```

**Compiler error:**
```
Main.java:6: error: balance has private access in Account
    int peek(Account a) { return a.balance; }
                                  ^
1 error
```

**Analysis.** `Auditor` is a *different class*, so it can't read the `private` `balance` of `Account`, even from the same file. Privacy belongs to the class that declares the member. Sitting nearby in the file gives you no access.

For each access, the compiler compares the member's modifier with the place where the access happens: the same class, the same package, or a subclass. `protected` adds access for subclasses, which matters only once classes inherit from each other.

**See it in action.** The check works per class, **not per object**. A method of `Account` can read the `private` field of *another* `Account`:

```java run
import static java.lang.IO.println;

class Account {
    private int balance;
    Account(int initial) { balance = initial; }
    boolean richerThan(Account other) {
        return balance > other.balance;
    }
}

public class Main {
    public static void main(String[] args) {
        Account ann = new Account(300);
        Account bob = new Account(200);
        println(ann.richerThan(bob));
        println(bob.richerThan(ann));
    }
}
```

**Output:**
```
true
false
```

`other.balance` compiled, because the code sits inside `Account`. `private` protects a class's data from *other classes*. It doesn't protect one object from another object of the same class.

A top-level class itself can be only `public` or package-private. If you write `private class Helper` at the top of a file, you get `modifier private not allowed here` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.1.1">[3]</abbr></a>.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `private` by default, and widen access only as far as other code needs:

- package-private for helpers in the same package
- `protected` for what subclasses must reach
- `public` only for what you want everyone to use

If you start narrow, the cost is that you may have to widen later. If you start `public`, every member becomes part of your contract. Once other code depends on it, you can't quietly take it back.

</div>

---

## 4. Immutability by design

The strongest form of encapsulation allows no changes at all. You can assign a `final` field exactly once, at its declaration or in the constructor, and never again. If all the fields of a class are `final`, and it has no setters, its state is fixed for life.

Its objects are **immutable**, as long as the fields hold primitives or other immutable objects. (The "Watch out" below shows why.)

```java run
import static java.lang.IO.println;

class Point {
    final int x;
    final int y;
    Point(int x, int y) { this.x = x; this.y = y; }
}

public class Main {
    public static void main(String[] args) {
        Point p = new Point(3, 4);
        println(p.x + "," + p.y);
    }
}
```

**Output:**
```
3,4
```

**Analysis.** `x` and `y` are `final`, and the constructor sets each one once. After that, you can read a `Point` but never change it. There's no setter, and you can't reassign the `final` fields. The object is frozen as soon as construction finishes.

When you mark a field `final`, the compiler guarantees that it's assigned only once. It checks that every constructor assigns the field <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.3.1.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.3.1.2">[4]</abbr></a>, and it rejects any later assignment. If you forget to assign one, the error points at the constructor's closing brace:

```java run
import static java.lang.IO.println;

class Point {
    final int x;
    final int y;
    Point(int x, int y) {
        this.x = x;
    }
}

public class Main {
    public static void main(String[] args) {
        println(new Point(3, 4).x);
    }
}
```

**Compiler error:**
```
Main.java:8: error: variable y might not have been initialized
    }
    ^
1 error
```

**See it in action.** If you add a method that tries to change a `final` field, it won't compile:

```java run
class Point {
    final int x;
    Point(int x) { this.x = x; }
    void moveTo(int newX) { x = newX; }
}

public class Main {
    public static void main(String[] args) { }
}
```

**Compiler error:**
```
Main.java:4: error: cannot assign a value to final variable x
    void moveTo(int newX) { x = newX; }
                            ^
1 error
```

`moveTo` tries to reassign `x`. But `x` is `final`, and the constructor has already assigned it, so the compiler refuses. To "move" an immutable point, you don't change it. You build a *new* `Point`.

**Watch out: a `final` field that holds an array.** `final` freezes the *reference*, not the object it points to <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.12.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.12.4">[5]</abbr></a>. This class has only `private final` fields and no setters, yet its data changes twice:

```java run
import static java.lang.IO.println;

class Scores {
    private final int[] values;
    Scores(int[] values) { this.values = values; }
    int[] getValues() { return values; }
    int first() { return values[0]; }
}

public class Main {
    public static void main(String[] args) {
        int[] input = {90, 80, 70};
        Scores s = new Scores(input);
        input[0] = 0;
        println(s.first());
        s.getValues()[0] = -1;
        println(s.first());
    }
}
```

**Output:**
```
0
-1
```

- The constructor stored the caller's own array, so `input[0] = 0` changed the `Scores` object too.
- The getter handed out that same array, so `s.getValues()[0] = -1` changed it again.

`values` still points at the same array, as `final` promised. But the contents of the array changed. The fix is a **defensive copy**: you copy the array on the way in, and again on the way out:

```java run
import java.util.Arrays;

import static java.lang.IO.println;

class Scores {
    private final int[] values;
    Scores(int[] values) { this.values = Arrays.copyOf(values, values.length); }
    int[] getValues() { return Arrays.copyOf(values, values.length); }
    int first() { return values[0]; }
}

public class Main {
    public static void main(String[] args) {
        int[] input = {90, 80, 70};
        Scores s = new Scores(input);
        input[0] = 0;
        println(s.first());
        s.getValues()[0] = -1;
        println(s.first());
    }
}
```

**Output:**
```
90
90
```

Now the object owns an array that no one else can reach, and the caller's changes affect only copies.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Make a class immutable whenever you can, especially for values that you'll share. That takes four things:

- `private final` fields
- no setters
- everything set in the constructor
- a defensive copy of any mutable (changeable) object that the class takes in or hands out

The cost is that to "change" an immutable object, you create a new one. That means more allocations, and changes deep inside an object take a lot of code. The payoff is that you can alias an immutable object freely. The aliasing surprise from [Classes & Objects](/synapse/programming-languages/java/classes-and-objects/classes-and-objects) can't happen, because nothing can change without you knowing.

([Enums & Records](/synapse/programming-languages/java/core-libraries/enums-and-records) shows `record`, which declares the private fields, the constructor and the accessor methods of such a class for you <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.10.1">[6]</abbr></a>.)

</div>

---

## 5. Mental-model summary

| Principle | Consequence |
|---|---|
| `private` hides a member from all code outside its top-level class | `acct.balance` from elsewhere is a compile error; go through methods |
| Access is checked per class, not per object | An `Account` method may read `other.balance` |
| Mutating methods can validate; public fields cannot | A guarded `deposit` rejects `-30`; a public `balance = -999` always succeeds |
| An invariant holds only if every way in checks it | A constructor that skips the check lets `new Account(-50)` through |
| Four access levels, narrowest first: private → package → protected → public | Default to `private`; a top-level class is only `public` or package-private |
| `final` fields are assigned once, by every constructor | A missed field is `might not have been initialized`; reassigning one won't compile |
| `final` freezes the reference, not the object | A `final` array can still change; copy it in and out |
| Immutable objects are safe to share | Aliasing can't surprise you when nothing can mutate |

## 6. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `balance has private access in Account` | a `private` member used from another class, even one in the same file | call a method of the class instead |
| `modifier private not allowed here` on a class | a top-level class declared `private` | leave it package-private, or make it `public` |
| An object is in an invalid state despite a guarded setter | the constructor (or another method) skips the check | validate on every path in, the constructor included |
| A field holds a value no method would allow | the field is `public` | make it `private`; gate changes through a method |
| Other code depends on a field you meant to keep internal | it was `public` from the start | start `private` and widen deliberately |
| `cannot assign a value to final variable x` | a `final` field changed after construction | build a new object, or drop `final` if it must change |
| `variable y might not have been initialized` at a constructor's `}` | a `final` field that the constructor never assigns | assign every `final` field in every constructor |
| An "immutable" object's data changed | a `final` field holds a mutable array or object that was shared | copy it in the constructor and in the getter |
| A shared object changed unexpectedly | it is mutable and aliased | make it immutable so sharing is safe |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "Inside class Account, whose balance field is private, a method returns balance > other.balance, where other is another Account. What happens?", "options": ["It compiles and compares the two balances", "It does not compile: balance has private access", "It compiles, but other.balance reads as 0"], "answer": "It compiles and compares the two balances"}
```

```quiz
{"prompt": "deposit(int amount) ignores amounts ≤ 0, and the constructor Account(int initial) stores initial as it is. What does new Account(-50), then deposit(-30), then getBalance() print last?", "options": ["0", "-80", "-50"], "answer": "-50"}
```

```quiz
{"prompt": "A helper method is called only by other methods of its own class. Which access level fits it?", "options": ["public", "private", "protected"], "answer": "private"}
```

A class has one field, `private final int[] values`. It's set from the constructor's argument, and a getter returns it. Two questions this time:

1. Is the class immutable?
2. What would you change?

<details>
<summary>Show the answer</summary>

1. No. `final` stops `values` from pointing at a different array, but the contents of the array can still change. The caller kept its own reference to the array it passed in, and the getter gives that same array to everyone who calls it.
2. Copy the array in the constructor and in the getter, for example with `Arrays.copyOf(values, values.length)`. The programs in [Section 4](#4-immutability-by-design) show the difference: `0` / `-1` without the copies, and `90` / `90` with them.

</details>

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 6.6.1 "Determining Accessibility" (`private`: access "from within the body of the top level class") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.6.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.6.1</a>
2. *The Java Language Specification, Java SE 25*, Section 7.4.2 "Unnamed Packages" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.4.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.4.2</a>
3. *The Java Language Specification, Java SE 25*, Section 8.1.1 "Class Modifiers" ("The access modifiers protected and private pertain only to member classes") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.1</a>
4. *The Java Language Specification, Java SE 25*, Section 8.3.1.2 "`final` Fields" (a blank `final` instance variable "must be definitely assigned … at the end of every constructor") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.3.1.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.3.1.2</a>
5. *The Java Language Specification, Java SE 25*, Section 4.12.4 "`final` Variables" (the object's state "may be changed", but the variable "will always refer to the same object") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.12.4" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.12.4</a>
6. *The Java Language Specification, Java SE 25*, Section 8.10.1 "Record Components" (each component gives "a private field declared implicitly, and a public accessor method") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10.1</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Give `Account` a `withdraw(int amount)` that refuses to let the balance go negative. Predict the output of `new Account(100)`, then `withdraw(150)`, then `getBalance()`.
2. Predict how the compiler reacts to `acct.balance -= 10;` in `main` when `balance` is `private`.
3. Suppose `Point` were *not* immutable, and two variables were aliases for the same `Point`. What could go wrong that immutability prevents?

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. `withdraw(150)` on an account holding 100**

The guard refuses the withdrawal, so the balance doesn't change. If the guard prints `refused: ` and the amount, the run prints `refused: 150`, and then `100`:

```java run
import static java.lang.IO.println;

class Account {
    private int balance;
    Account(int initial) { balance = initial; }
    int getBalance() { return balance; }

    void withdraw(int amount) {
        if (amount > balance) {
            println("refused: " + amount);
            return;
        }
        balance -= amount;
    }
}

public class Main {
    public static void main(String[] args) {
        Account acct = new Account(100);
        acct.withdraw(150);
        println(acct.getBalance());
    }
}
```

**Output:**
```
refused: 150
100
```

**2. `acct.balance -= 10;` from `main`**

It doesn't compile. `balance` is `private`, and `main` is outside `Account`. To see javac reject it, delete the first `//` on the marked line:

```java run
import static java.lang.IO.println;

class Account {
    private int balance;
    Account(int initial) { balance = initial; }
    int getBalance() { return balance; }
}

public class Main {
    public static void main(String[] args) {
        Account acct = new Account(100);
        // acct.balance -= 10;   // ✗ javac: balance has private access in Account
        println(acct.getBalance());
    }
}
```

**Output:**
```
100
```

**3. Two variables aliasing a mutable `Point`**

If you make a change through one variable, it shows up through the other, where nobody expected it. With `final` fields, you can't even write that change:

```java run
import static java.lang.IO.println;

class MutablePoint {
    int x, y;
    MutablePoint(int x, int y) { this.x = x; this.y = y; }
}

class Point {
    final int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
}

public class Main {
    public static void main(String[] args) {
        MutablePoint p = new MutablePoint(1, 2);
        MutablePoint q = p;   // q and p alias the same object
        q.x = 9;
        println("p.x = " + p.x);

        Point safe = new Point(1, 2);
        Point alias = safe;
        // alias.x = 9;       // ✗ javac: cannot assign a value to final variable x
        println("safe.x = " + safe.x);
    }
}
```

**Output:**
```
p.x = 9
safe.x = 1
```

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
