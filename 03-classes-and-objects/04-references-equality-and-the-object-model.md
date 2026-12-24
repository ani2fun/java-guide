---
title: References, Equality & the Object Model
summary: Every variable is either a primitive that holds its value or a reference that holds the address of a heap object. That split governs assignment, aliasing, equality and null. == compares what the variable holds (a value or an address), while .equals compares meaning. The Integer cache and String pool make == seem to work, and dereferencing null throws. The flagship lesson, with a stack/heap picture and every trap shown live.
prereqs: []
---

# References, Equality & the Object Model

The last several lessons have been leading up to this one. Every variable in Java is one of exactly two things:

- a **primitive**, which holds its value directly
- a **reference**, which points at an object that lives in a memory area called the **heap**

That one distinction explains nearly every Java surprise you've met:

- When you assign an array, you share it. When you assign an `int`, you copy it.
- `==` sometimes misleads you.
- A method can change your object, but not your variable.
- `null` causes the most common crash in the language.

Once you have this picture right, the rules stop feeling arbitrary. You can work them out from the picture.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- Every variable is either a **primitive** that holds its value, or a **reference** that holds a heap object's **address**.
- That split governs assignment, aliasing, equality and `null`.
- Once you have this picture right, the rules stop feeling arbitrary. You can work them out from the picture.

</div>

This lesson takes a deeper look at four things you've met: [primitives](/synapse/programming-languages/java/first-steps/variables-and-primitive-types), [`==` vs `.equals` on strings](/synapse/programming-languages/java/first-steps/strings-the-basics), [pass-by-value](/synapse/programming-languages/java/control-flow/methods), and [aliasing](/synapse/programming-languages/java/classes-and-objects/classes-and-objects). Every output below came from compiling and running the code.

**You'll be able to:** predict what `=` copies for a primitive and for a reference, and draw which variables share one object; predict `==` and `.equals` for arrays, `Integer`s and `String`s, and pick the comparison that means "same contents"; predict which line throws `NullPointerException`, including a `null` `Integer` stored into an `int`; name the moment an object becomes unreachable, and what the garbage collector may then do.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [Two kinds of variable: values and references](#1-two-kinds-of-variable-values-and-references)
2. [`==` compares what the variable holds](#2--compares-what-the-variable-holds)
3. [`.equals` and the Integer cache trap](#3-equals-and-the-integer-cache-trap)
4. [The String pool](#4-the-string-pool)
5. [`null` and `NullPointerException`](#5-null-and-nullpointerexception)
6. [When an object becomes unreachable](#6-when-an-object-becomes-unreachable)
7. [Mental-model summary](#7-mental-model-summary)
8. [Gotcha checklist](#8-gotcha-checklist)
9. [Check yourself](#-check-yourself)
10. [Sources](#-sources)

---

## 1. Two kinds of variable: values and references

A primitive variable *is* its value: the bits sit right in the variable. A reference variable holds a **pointer** to an object that's stored somewhere else <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.3.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.3.1">[1]</abbr></a>. The object itself isn't in the variable.

So where do they live? Each running method has a **frame** (its own block of memory) on its thread's **stack**. The frame holds the method's local variables <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Virtual Machine Specification, Java SE 25, Section 2.5.2">[2]</abbr></a>.

Java allocates every object and array on the **heap**, one area that the whole program shares <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Virtual Machine Specification, Java SE 25, Section 2.5.3">[3]</abbr></a>. This lesson calls the pointer an **address**. The specification doesn't say how the JVM must store it <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Virtual Machine Specification, Java SE 25, Section 2.7">[4]</abbr></a>, but the picture holds.

Assignment copies whatever the variable holds. That's the whole story:

```java run viz=array:a
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int x = 5;
        int y = x;       // copies the value 5
        y = 99;
        println(x + " " + y);

        int[] a = {1, 2, 3};
        int[] b = a;     // copies the reference (the address), not the array
        b[0] = 99;
        println(a[0] + " " + b[0]);
    }
}
```

**Output:**
```
5 99
99 99
```

```d2
direction: right

stack: "Stack — what each variable holds" {
  x: "int x = 5\n(value)" { shape: rectangle }
  y: "int y = 99\n(value)" { shape: rectangle }
  a: "int[] a\n(reference)" { shape: rectangle }
  b: "int[] b\n(reference)" { shape: rectangle }
}

heap: "Heap — objects live here" {
  arr: "int[]\n{ 99, 2, 3 }" { shape: rectangle }
}

stack.a -> heap.arr
stack.b -> heap.arr
```

**Analysis.** `int y = x` copied the *value* `5` into `y`, so changing `y` to `99` left `x` at `5`. These are two independent values.

`int[] b = a` copied the *reference*. `a` and `b` now hold the same address, and they point at the **one** array. So `b[0] = 99` changed the array that they both see, and the program printed `99 99`.

The diagram is the model. These local variables sit on the stack. The primitives hold values, and the references hold addresses that point into the heap. Two references can point at the same object.

(A primitive *field* is different. It sits inside its object, on the heap.)

A variable is a slot of bits with a fixed size. For a primitive, those bits are the value. For a reference type (arrays, `String`, every class), they're the *address* of a heap object. `=` copies the slot (the value or the address), never the heap object itself.

**See it in action.** The two output lines show the contrast. When you copy a primitive, the copies are independent (`5 99`). When you copy a reference, both names share one object (`99 99`).

The same fact explains [pass-by-value of references](/synapse/programming-languages/java/control-flow/methods). A method gets a copy of the *reference*, so it can change the shared object.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Always ask "is this a value or a reference?". The answer tells you whether `=` (or a method call) makes an independent copy or shares an object.

The cost of references is that sharing can surprise you. The payoff is efficiency: when you pass an array of a million elements, Java copies one address, not a million `int`s. Every trap in the rest of this lesson follows from this one distinction.

</div>

---

## 2. `==` compares what the variable holds

`==` compares what the two variables hold. Primitives hold values, so `==` compares values. References hold *addresses*, so `==` asks "same object?". That's called **identity**, and it says nothing about contents <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.21.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.21.3">[5]</abbr></a>.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] a = {1, 2, 3};
        int[] b = {1, 2, 3};   // same contents, a brand-new object
        int[] c = a;           // the same object as a
        println(a == b);
        println(a == c);
        println(a[0] == b[0]);
    }
}
```

**Output:**
```
false
true
true
```

**Analysis.**

- `a == b` is `false`, even though both arrays hold `{1, 2, 3}`. They're *different objects* at different addresses, and `==` compares addresses.
- `a == c` is `true`, because we assigned `a` to `c`, so they share one address.
- `a[0] == b[0]` is `true`, because those are `int`s, and `==` on primitives compares values.

The operator is the same, but it has two meanings. The operands (the things on either side) decide which one you get: references or primitives.

So `==` always asks "do these two hold the same thing?". For primitives, that means equal values. For references, it means identity (the same object). There's no third behavior.

If two types can never be the same object, `==` between them doesn't compile. For example, `Integer == String` gives `incomparable types: Integer and String`.

**See it in action.** The trap is that `a == b` is `false` for two arrays that look identical. On references, `==` can't see contents, only identity.

**Watch out: `.equals` on arrays.** The usual advice is "compare contents with `.equals`". For arrays, that advice doesn't work:

```java run
import java.util.Arrays;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] a = {1, 2, 3};
        int[] b = {1, 2, 3};
        println(a.equals(b));
        println(Arrays.equals(a, b));
    }
}
```

**Output:**
```
false
true
```

An array uses the `.equals` that every object starts with, which it inherits (gets automatically) from the class `Object`. That version returns `true` only when both sides are the same object <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)" target="_blank" rel="noopener noreferrer"><abbr title="java.lang.Object.equals(Object), Java SE 25 API">[6]</abbr></a>.

Your own classes start out the same way. Two `new Box(7)` objects aren't `.equals` until the class defines what "equal" means, and [equals & hashCode](/synapse/programming-languages/java/core-libraries/equals-and-hashcode) shows how. To compare the contents of arrays, use `Arrays.equals`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `==` for primitives, and when you want to ask "same object?" on purpose. Never use it to compare the *contents* of two objects. For contents, use `.equals` on classes that define it (`String`, `Integer`), and `Arrays.equals` on arrays.

If you forget, the cost is a comparison that's `false` for objects that mean the same thing. Or, as the next sections show, it can be `true` by accident.

</div>

---

## 3. `.equals` and the Integer cache trap

Every primitive type has a matching **wrapper class**. A wrapper object holds one value of that type. `Integer` wraps an `int`, `Double` wraps a `double`, and `Boolean` wraps a `boolean`. Java converts between them automatically:

- **Boxing** turns an `int` into an `Integer` (`Integer a = 127;`) <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 5.1.7">[7]</abbr></a>.
- **Unboxing** turns an `Integer` back into an `int` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.8" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 5.1.8">[8]</abbr></a>.

`.equals` is a *method* that a class defines to compare objects by **meaning**. For `Integer`, it compares the wrapped numbers. The danger is that boxing small numbers reuses cached (stored) objects. So `==` agrees with `.equals` *by accident*, until it doesn't:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Integer a = 127, b = 127;   // small: from the shared cache
        Integer c = 128, d = 128;   // outside the cache: distinct objects
        println(a == b);
        println(c == d);
        println(c.equals(d));
        int e = 128, f = 128;       // primitives: compared by value
        println(e == f);
    }
}
```

**Output:**
```
true
false
true
true
```

**Analysis.**

- When Java boxes a number from −128 to 127, it takes the `Integer` from a cache. So `a` and `b` are the *same* cached object, and `a == b` is `true`.
- `128` is outside that cache. Here, `c` and `d` became *two distinct* objects, so `c == d` is `false`. `c.equals(d)` compares the wrapped values, so it's `true`.
- The primitives `e` and `f` hold `128` directly, so `e == f` compares values and gives `true`.

So `==` on the `Integer`s flipped from `true` to `false` between `127` and `128`.

`Integer` is a reference type, so `==` compares object identity. When Java boxes a value from −128 to 127, it always gives you the same object <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 5.1.7">[7]</abbr></a> <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html#valueOf(int)" target="_blank" rel="noopener noreferrer"><abbr title="java.lang.Integer.valueOf(int), Java SE 25 API">[9]</abbr></a>. Beyond that range, the JVM *may* reuse objects, but by default it doesn't <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html#valueOf(int)" target="_blank" rel="noopener noreferrer"><abbr title="java.lang.Integer.valueOf(int), Java SE 25 API">[9]</abbr></a>. So on this JVM, `==` is true for small values *by coincidence*, and false for larger ones.

If you compare an `Integer` with an `int`, `==` unboxes the `Integer` and compares the numbers <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.21.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.21.1">[10]</abbr></a>. With `Integer c = 128; int e = 128;`, `c == e` is `true`.

**See it in action.** If a test passes with `127` and fails with `128`, that's a clear sign of code that used `==` for object equality. The cache hides the bug in tests with small numbers, and the bug then appears in production.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Compare wrapper objects with `.equals`, and save `==` for primitives and identity.

The cost is that you have to stay alert. Boxing happens out of sight, so an `==` test that passes with a small value proves nothing. For objects, `.equals` is the comparison that means "same value". The String pool, coming next, works the same way.

</div>

---

## 4. The String pool

`String` is a reference type too, so `==` on strings means identity. But Java **interns** string *literals*, which means that identical literals share one object in a pool <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.10.5">[11]</abbr></a>. That makes `==` *look* right for literals and wrong for everything else.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String a = "hello";
        String b = "hello";
        String c = new String("hello");
        println(a == b);
        println(a == c);
        println(a.equals(c));
    }
}
```

**Output:**
```
true
false
true
```

**Analysis.** `a` and `b` are the same literal, `"hello"`, and the pool stores it once. So `a == b` is `true` *because of interning, not because Java compared the contents*. `new String("hello")` forces a separate object, so `a == c` is `false`. `a.equals(c)` compares characters, so it's `true`.

That's how the example in [Strings](/synapse/programming-languages/java/first-steps/strings-the-basics) works. `==` on strings is identity, and the pool makes literals share it.

Java interns literals, and more generally the values of compile-time **constant expressions**, into a shared pool. So equal ones are the same object <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.10.5">[11]</abbr></a>. A string built at run time is a fresh object. Examples are `new String(…)`, user input, and `+` with a variable.

**See it in action.** A string that you compute from a variable isn't in the pool, even when its characters match a literal:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String part = "ab";
        String computed = part + "c";
        String literal = "abc";
        println(computed == literal);
        println(computed.equals(literal));
    }
}
```

**Output:**
```
false
true
```

`computed` spells `abc`, but the program built it at run time from the variable `part`, so it's a new object. If a program compares typed-in or computed strings with `==`, it rejects correct matches.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Compare string contents with `.equals` (or `.equalsIgnoreCase`), never with `==`.

The cost of the pool is that `==` passes in quick tests with literals, and then fails on real strings. It's the trap of the Integer cache in a different form, and the lesson is the same: `==` is identity, and `.equals` is meaning.

</div>

---

## 5. `null` and `NullPointerException`

A reference can point at *no object*. That's the value `null` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.3.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.3.1">[1]</abbr></a>. You can legally hold it and print it. But if you try to *use* the object it points to (call a method, or read a field), there's no object, and the JVM throws `NullPointerException`.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String s = null;
        println(s);
        println(s.length());
    }
}
```

**Output** *(prints `null`, then throws):*
```
null
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "String.length()" because "<local1>" is null
```

**Analysis.** `println(s)` printed `null`, because `println` handles a null reference by writing the text "null". But `s.length()` tried to *follow* the reference to call a method, and there was no object to call it on. So the JVM threw `NullPointerException`.

Since Java 14, the message names what was null and what you tried to do <a href="https://openjdk.org/jeps/358" target="_blank" rel="noopener noreferrer"><abbr title="JEP 358: Helpful NullPointerExceptions (JDK 14)">[12]</abbr></a>. The variable appears as `<local1>` because the Run button compiles without the names of local variables. If you compile with `javac -g`, the message says `because "s" is null`.

`null` is the absence of an object: a reference that holds no address. You can safely read or print the *reference*. **Dereferencing** it (following it with `.method()` or `.field`) needs an object that isn't there, and that's what causes the `NullPointerException`.

**See it in action.** The `null` line works, and the `s.length()` line throws. The dividing line is *use*.

Fields of a reference type start as `null`. So do the slots of a new array of objects, and many "not found" results are `null` too. Any object that you didn't definitely set could be `null`, and the first method call on it crashes.

**Watch out: an NPE with no dot in sight.** (NPE is short for `NullPointerException`.) Unboxing is a hidden method call. If you store a `null` `Integer` into an `int`, the JVM must call `intValue()` on nothing <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.8" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 5.1.8">[8]</abbr></a>:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Integer count = null;
        println("before");
        int n = count;
        println(n);
    }
}
```

**Output** *(prints `before`, then a thrown exception):*
```
before
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.lang.Integer.intValue()" because "<local1>" is null
```

Line 7, `int n = count;`, has no `.` in it, yet the message names `Integer.intValue()`. When an NPE points at a line with no method call, look for an `Integer`, `Double` or `Boolean` that the code uses as a number or a `boolean`.

You can hit the same problem with `.equals`. `"hi".equals(s)` returns `false` when `s` is `null`, but `s.equals("hi")` throws. `java.util.Objects.equals(a, b)` is safe on either side <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Objects.html#equals(java.lang.Object,java.lang.Object)" target="_blank" rel="noopener noreferrer"><abbr title="java.util.Objects.equals(Object, Object), Java SE 25 API">[13]</abbr></a>.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** If a reference might be `null`, guard it before you dereference it: `if (s != null && s.length() > 0)`. The [short-circuit `&&`](/synapse/programming-languages/java/control-flow/booleans-and-logic) skips the right side when `s` is `null`.

The cost of `null` is that you always have to watch for it, and it's the most common crash in Java. There's an alternative, `Optional`, which makes "might be absent" visible in the type. [Modern Java Idioms](/synapse/programming-languages/java/advanced/modern-java-idioms) covers it.

</div>

---

## 6. When an object becomes unreachable

Java has no statement that deletes an object. In the words of the specification, objects are "never explicitly deallocated" <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Virtual Machine Specification, Java SE 25, Section 2.5.3">[3]</abbr></a>. Instead, the **garbage collector** takes back the heap memory of objects that the program can no longer reach.

An object is **reachable** as long as some running code can still get to it through a chain of references <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.6.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 12.6.1">[14]</abbr></a>. It becomes unreachable once the last such reference is gone. That can happen in three ways:

- You point the variable at another object (`a = new Counter();`).
- You set the variable to `null`.
- The method that holds the only local reference returns.

```java run
import static java.lang.IO.println;

class Counter {
    int count;
    void increment() { count++; }
}

public class Main {
    public static void main(String[] args) {
        Counter a = new Counter();
        a.increment();
        Counter keep = a;
        a = new Counter();
        println(a.count + " " + keep.count);
    }
}
```

**Output:**
```
0 1
```

```d2
direction: right

stack: "Stack" {
  a: "Counter a" { shape: rectangle }
  keep: "Counter keep" { shape: rectangle }
}

heap: "Heap" {
  first: "Counter\ncount = 1\n(reachable through keep)" { shape: rectangle }
  second: "Counter\ncount = 0" { shape: rectangle }
}

stack.a -> heap.second
stack.keep -> heap.first
```

**Analysis.** `a = new Counter()` pointed `a` at a second object, whose `count` is `0`. The first object survived, because `keep` still refers to it (`count` is `1`).

If you delete the line `Counter keep = a;` (and the use of `keep` below it), nothing refers to the first counter after the reassignment. It becomes unreachable, and the program can never read it again.

What counts is whether references lead to the object, not whether your code still uses a variable. As long as one live reference leads to an object, the object stays. When none does, the garbage collector *may* take back its memory. The specification doesn't say when, and a small program may end before any collection runs <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Virtual Machine Specification, Java SE 25, Section 2.5.3">[3]</abbr></a>.

**See it in action.** The bug you meet in real programs is the reverse. An object stays alive as long as *anything* refers to it, such as a forgotten entry in a long-lived `static` list. Java never collects that object, however useless it has become. That's a memory leak, in a language with a garbage collector.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** To let an object go, let go of the references to it. Keep variables in the smallest scope, and remove entries from long-lived collections when you're done with them. Never rely on *when* Java collects an object.

The cost of automatic memory management is that you don't control the timing. The payoff is that there's no "use after delete" bug, because Java never takes back an object that you can still reach.

</div>

---

## 7. Mental-model summary

| Principle | Consequence |
|---|---|
| A variable holds a value (primitive) or an address (reference) | `=` copies the value or the address, never the heap object |
| Locals live in stack frames; objects and arrays live on the heap | Two references can point at one heap object |
| `==` compares what the variables hold | Value equality for primitives; identity (same object) for references |
| `.equals` compares meaning, where the class defines it | Use it for `String` and wrappers; arrays and new classes start with identity — use `Arrays.equals` |
| Boxing wraps a primitive in an object; unboxing unwraps it | `Integer == int` compares numbers; a `null` `Integer` unboxed throws |
| The Integer cache (−128..127) and the String pool share objects | `==` is *accidentally* true for small Integers and pooled literals, false otherwise |
| `null` is a reference to no object; dereferencing it throws | Printing `null` is fine; `null.method()` is a `NullPointerException` |
| An object with no live reference to it is unreachable | The garbage collector may reclaim it, at no fixed time; a lingering reference keeps it alive |

## 8. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| Two objects with equal contents compare `false` with `==` | `==` is identity on references | use `.equals` for contents |
| `a.equals(b)` is `false` for two arrays with the same elements | arrays keep `Object`'s identity `.equals` | `Arrays.equals(a, b)` |
| `.equals` is `false` for two objects of your own class | the class does not define `.equals` | define it ([equals & hashCode](/synapse/programming-languages/java/core-libraries/equals-and-hashcode)) |
| An `Integer` or `String` `==` test passes for small values and fails for others | the Integer cache or the String pool | switch to `.equals` |
| `incomparable types: Integer and String` | `==` between types that can never be the same object | compare values of one type |
| `NullPointerException: Cannot invoke "…" because "…" is null` | a method called on a `null` reference | guard with `x != null &&`, or make sure it is set |
| `Cannot invoke "java.lang.Integer.intValue()"` on a line with no method call | a `null` `Integer` unboxed to `int` | check for `null` first, or use `int` when a value is always present |
| `because "<local1>" is null` | the class was compiled without local-variable names | count locals, or compile with `javac -g` to see the name |
| `s.equals("hi")` throws | `s` is `null` | `"hi".equals(s)` or `Objects.equals(s, "hi")` |
| A method changed your object (or array) through a parameter | the reference was copied, and the object shared | pass a copy to protect the original |
| Memory grows though the objects are no longer needed | something still refers to them, such as a `static` list | remove the reference |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "What does it print?", "input": "int[] a = {1, 2, 3};\nint[] b = a;\nb[0] = 99;\nSystem.out.println(a[0]);", "lang": "java", "options": ["1", "99", "It does not compile"], "answer": "99"}
```

```quiz
{"prompt": "On JDK 25 with default settings, what do the two lines print, in order?", "input": "Integer r = 200, s = 200;\nSystem.out.println(r == s);\nSystem.out.println(r.equals(s));", "lang": "java", "options": ["true true", "false false", "false true"], "answer": "false true"}
```

```quiz
{"prompt": "What does it print?", "input": "int[] a = {1, 2};\nint[] b = {1, 2};\nSystem.out.println(a.equals(b));", "lang": "java", "options": ["false", "true", "It does not compile"], "answer": "false"}
```

```quiz
{"prompt": "What happens?", "input": "Integer count = null;\nint n = count;", "lang": "java", "options": ["n is 0", "It does not compile", "NullPointerException at int n = count;"], "answer": "NullPointerException at int n = count;"}
```

```quiz
{"prompt": "Nothing else refers to the first Counter. What is true of it?", "input": "Counter a = new Counter();\na = new Counter();", "lang": "java", "options": ["It is unreachable, and the garbage collector may reclaim it", "It is deleted at once", "It stays alive until main ends"], "answer": "It is unreachable, and the garbage collector may reclaim it"}
```

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 4.3.1 "Objects" ("The reference values … are pointers to these objects, and a special null reference") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.3.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.3.1</a>
2. *The Java Virtual Machine Specification, Java SE 25*, Section 2.5.2 "Java Virtual Machine Stacks" — <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5.2</a>
3. *The Java Virtual Machine Specification, Java SE 25*, Section 2.5.3 "Heap" (reclaimed by a garbage collector; "objects are never explicitly deallocated") — <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5.3</a>
4. *The Java Virtual Machine Specification, Java SE 25*, Section 2.7 "Representation of Objects" — <a href="https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.7" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.7</a>
5. *The Java Language Specification, Java SE 25*, Section 15.21.3 "Reference Equality Operators `==` and `!=`" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.21.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.21.3</a>
6. `java.lang.Object.equals(Object)`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)</a>
7. *The Java Language Specification, Java SE 25*, Section 5.1.7 "Boxing Conversion" (−128 to 127: "It is always the case that a == b") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.7" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.7</a>
8. *The Java Language Specification, Java SE 25*, Section 5.1.8 "Unboxing Conversion" ("If r is null, unboxing conversion throws a NullPointerException") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.8" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.8</a>
9. `java.lang.Integer.valueOf(int)`, Java SE 25 API ("will always cache values in the range -128 to 127 … and may cache other values") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html#valueOf(int)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html#valueOf(int)</a>
10. *The Java Language Specification, Java SE 25*, Section 15.21.1 "Numerical Equality Operators `==` and `!=`" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.21.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.21.1</a>
11. *The Java Language Specification, Java SE 25*, Section 3.10.5 "String Literals" (constant-expression strings are "interned") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.5" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.5</a>
12. JEP 358: Helpful NullPointerExceptions (JDK 14; local names need `javac -g`) — <a href="https://openjdk.org/jeps/358" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/358</a>
13. `java.util.Objects.equals(Object, Object)`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Objects.html#equals(java.lang.Object,java.lang.Object)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Objects.html#equals(java.lang.Object,java.lang.Object)</a>
14. *The Java Language Specification, Java SE 25*, Section 12.6.1 "Implementing Finalization" ("A reachable object is any object that can be accessed in any potential continuing computation from any live thread") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.6.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.6.1</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Predict each line: `Integer p = 100, q = 100; System.out.println(p == q);`, then `Integer r = 200, s = 200; System.out.println(r == s);`, and then `System.out.println(r.equals(s));`.
2. For `String x = "ab" + "c";` and `String y = "abc";`, predict `x == y`. (Hint: is `"ab" + "c"` a compile-time constant?)
3. Predict what `String z = null; System.out.println(z + "!");` prints. Then predict what `z.toUpperCase()` would do instead.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. Boxed `Integer`s and `==`**

| Expression | Result | Why |
|---|---|---|
| `p == q` with `100` | `true` | `100` is inside the Integer cache (−128 to 127), so both variables hold the *same* cached object. |
| `r == s` with `200` | `false` | `200` is outside the cache, so each boxing makes a new object. |
| `r.equals(s)` | `true` | `.equals` compares the values. |

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Integer p = 100, q = 100;
        println("p == q      " + (p == q));
        Integer r = 200, s = 200;
        println("r == s      " + (r == s));
        println("r.equals(s) " + r.equals(s));
    }
}
```

**Output:**
```
p == q      true
r == s      false
r.equals(s) true
```

**2. `"ab" + "c" == "abc"`**

It's `true`. `"ab" + "c"` joins two literals, so it's a constant expression, and Java pools it like a literal <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.10.5">[11]</abbr></a>. If you built it from a variable, as in [Section 4](#4-the-string-pool), it would be `false`.

**3. `null` in a concatenation, and `null` as a target**

- `z + "!"` prints `null!`. When Java joins strings, it writes a `null` reference as the text `null`.
- `z.toUpperCase()` throws a `NullPointerException`, because there's no object to call the method on.

```java run
// expects-exception: z is null, so z.toUpperCase() throws
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String z = null;
        println(z + "!");
        println(z.toUpperCase());
    }
}
```

**Output** *(prints a line, then a thrown exception):*
```
null!
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "String.toUpperCase()" because "<local1>" is null
```

`<local1>` is `z`: slot `0` holds `args`, and `z` comes next.

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
