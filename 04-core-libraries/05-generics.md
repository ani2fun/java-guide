---
title: Generics
summary: Generics parameterize code over a type, so a List<String> is guaranteed at compile time to hold only Strings. Covers generic classes and methods, raw types, type inference (the diamond and var), bounded types (T extends Comparable) that unlock the bound's methods, and wildcards (? extends, ? super, PECS) for flexible APIs. Type erasure makes generics compile-time only, so List<String> and List<Integer> are one class at run time. Every behavior and limit is shown with verified output.
prereqs: []
---

# Generics — Type Safety Without Casts

You've been using generics ever since [the Collections Framework](/synapse/programming-languages/java/core-libraries/the-collections-framework): `List<Integer>` simply means "a list of `Integer`". Generics let a class or method work over *a* type that the caller chooses, and the compiler enforces that choice. So a `List<String>` accepts only `String`s and hands back only `String`s — no casting required.

Here's the catch, and it's the second half of this lesson: generics are a **compile-time** device. The compiler **erases** them, so at run time `List<String>` and `List<Integer>` are the *same* class. This **type erasure** explains why generics cost you no extra classes. It also explains what they can't do, such as `new T[10]`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- Generics parameterize code over **a type the caller picks** — think `List<String>`, with no casts.
- The compiler enforces that type, because generics are a **compile-time** device.
- The type is then **erased**, so `List<String>` and `List<Integer>` are one class at run time — free, but limited.

</div>

Every output below was produced by compiling and running the code on Java 25.

**You'll be able to:** write a generic class and a generic method, and predict when the compiler rejects a misuse; predict the type the compiler infers for a diamond, a `var` and a generic call; add a bound when a method needs `compareTo`, and read the error you get when the bound is missing; choose `? extends T` or `? super T` for a parameter, and predict which calls compile; explain what erasure removes, and predict which forms of `instanceof` and `new T[]` compile.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How to read the "The idea" boxes.** Each one is built in three moves:

1. **The mechanics** — what the compiler and the JVM *do*.
2. **A concrete bite** — a specific, runnable failure (often a real compiler error), shown so the trap is visible.
3. **The earned rule** — the decision heuristic, now justified rather than asserted, plus its cost.

</div>

---

## Table of contents

1. [Generic classes: type parameters](#1-generic-classes-type-parameters)
2. [Generic methods and bounded types](#2-generic-methods-and-bounded-types)
3. [Wildcards and PECS](#3-wildcards-and-pecs)
4. [Type erasure](#4-type-erasure)
5. [Mental-model summary](#5-mental-model-summary)
6. [Gotcha checklist](#6-gotcha-checklist)
7. [Check yourself](#-check-yourself)
8. [Sources](#-sources)

---

## 1. Generic classes: type parameters

A class can declare a **type parameter**, written `<T>`, and then use `T` as a stand-in type throughout its body <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.1.2">[1]</abbr></a>. The caller fills in the real type by supplying a **type argument**, such as `String` in `Box<String>` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.5">[2]</abbr></a>. From then on, the compiler enforces that type everywhere.

```java run
import static java.lang.IO.println;

class Box<T> {
    private T value;
    Box(T value) { this.value = value; }
    T get() { return value; }
}

public class Main {
    public static void main(String[] args) {
        Box<String> sb = new Box<>("hello");
        String s = sb.get();
        println(s.toUpperCase());
        Box<Integer> ib = new Box<>(42);
        println(ib.get() + 1);
    }
}
```

**Output:**
```
HELLO
43
```

**Analysis.** `Box<String>` made `T` mean `String`, so `get()` returned a `String` that you could use as one (`toUpperCase`) without a cast. Likewise, `Box<Integer>`'s `get()` returned an `Integer`, ready for arithmetic. One class definition, two type-safe uses.

`new Box<>("hello")` uses the diamond you met in [the Collections Framework](/synapse/programming-languages/java/core-libraries/the-collections-framework): the compiler infers `String` from the variable's type. You'll see more of this **type inference** in [Section 2](#2-generic-methods-and-bounded-types).

**The idea.**
*The mechanics.* The compiler checks every use of a `Box<String>` as if `T` were `String`. The guarantee is static: any code that makes a `Box<String>` hold or return something other than a `String` simply doesn't compile.

*Concrete bite.* You feel that guarantee as a compile error the moment you misuse the box:

```java run
import static java.lang.IO.println;

class Box<T> {
    private T value;
    Box(T value) { this.value = value; }
    T get() { return value; }
}

public class Main {
    public static void main(String[] args) {
        Box<String> sb = new Box<>("hi");
        Integer n = sb.get();
        println(n);
    }
}
```

**Compiler error:**
```
Main.java:12: error: incompatible types: String cannot be converted to Integer
        Integer n = sb.get();
                          ^
1 error
```

`sb.get()` is statically a `String`, so the compiler refuses to assign it to an `Integer`: the type argument carried `String` all the way through to the return type. Notice *when* the error arrives — at compile time, not as a `ClassCastException` at run time.

*Watch out: a raw type.* If you leave out the type argument, you get a **raw type**: `List` instead of `List<String>`. The JLS allows raw types "only as a concession to compatibility of legacy code" — code written before Java 5 added generics <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.8" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.8">[3]</abbr></a>. With a raw type, the compiler checks nothing:

```java run
import java.util.ArrayList;
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List names = new ArrayList();      // raw type: no <String>
        names.add("Ada");
        names.add(42);                     // nothing stops this
        List<String> typed = names;        // unchecked: allowed, with a warning
        for (String s : typed) {
            println(s.length());
        }
    }
}
```

**Output** *(prints one line, then a thrown exception):*
```
3
Exception in thread "main" java.lang.ClassCastException: class java.lang.Integer cannot be cast to class java.lang.String (java.lang.Integer and java.lang.String are in module java.base of loader 'bootstrap')
```

javac compiled this with nothing more than a note: `Main.java uses unchecked or unsafe operations.` The `42` went in unchecked. The crash came much later and far from the mistake, when the loop tried to read it as a `String`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Parameterize a container or wrapper with `<T>`, so its callers get type safety and never need a cast. Never write a raw type in new code.

The cost is a more abstract class definition, plus one restriction: `T` must be a reference type. `Box<int>` won't compile; only `Box<Integer>` will. The payoff is that misuse becomes a compile error instead of a run-time cast failure.

</div>

---

## 2. Generic methods and bounded types

A *method* can have its own type parameter too. You declare it just before the return type: `<T> T pick(...)` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.4.4">[4]</abbr></a>. Add a **bound**, `<T extends Something>`, and `T` is restricted to subtypes of `Something`. In exchange, you can call `Something`'s methods on `T`.

```java run
import static java.lang.IO.println;

public class Main {
    static <T extends Comparable<T>> T max(T a, T b) {
        return a.compareTo(b) >= 0 ? a : b;
    }

    public static void main(String[] args) {
        println(max(3, 7));
        println(max("apple", "banana"));
    }
}
```

**Output:**
```
7
banana
```

**Analysis.** `max` works for any `T` that is `Comparable<T>`. So a single definition found both the larger `Integer` (`7`) and the alphabetically later `String` (`"banana"`). The bound `T extends Comparable<T>` is what allows the body to call `a.compareTo(b)`. Without it, the compiler knows nothing about `T` beyond `Object`'s methods.

Notice that nobody wrote `<Integer>` at the call site. The compiler **inferred** `T` from the arguments <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-18.html" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 18 Type Inference">[5]</abbr></a>. You can still spell it out if you like: `Main.<Integer>max(3, 7)` prints `7`.

**The idea.**
*The mechanics.* A bound is a compile-time promise about what `T` can do. `T extends Comparable<T>` tells the compiler that every `T` has `compareTo`, so the call type-checks. In return, callers may pass only `Comparable` types.

*Concrete bite.* Drop the bound, and the method can't use anything type-specific:

```java run
public class Main {
    static <T> T max(T a, T b) {
        return a.compareTo(b) >= 0 ? a : b;
    }

    public static void main(String[] args) { }
}
```

**Compiler error:**
```
Main.java:3: error: cannot find symbol
        return a.compareTo(b) >= 0 ? a : b;
                ^
  symbol:   method compareTo(T)
```

With an unbounded `T`, all the compiler knows about `a` is that it's an `Object`. `Object` has no `compareTo`, so the call won't compile. The bound isn't decoration — it's exactly what makes `T`'s methods available.

Inference has its limits, too. `max(3, "banana")` asks for a single `T` that is both an `Integer` and a `String`:

```java run
import static java.lang.IO.println;

public class Main {
    static <T extends Comparable<T>> T max(T a, T b) {
        return a.compareTo(b) >= 0 ? a : b;
    }

    public static void main(String[] args) {
        println(Main.<Integer>max(3, 7));
        println(max(3, "banana"));
    }
}
```

**Compiler error:**
```
Main.java:10: error: method max in class Main cannot be applied to given types;
        println(max(3, "banana"));
                ^
  required: T,T
  found:    int,String
  reason: inference variable T has incompatible bounds
```

*Watch out: `var` with a diamond.* The diamond infers its type from the variable's declared type. With `var`, there is no declared type, so the compiler falls back to the widest type, `Object`:

```java run
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        var list = new ArrayList<>();
        list.add("a");
        list.add(1);
        String first = list.get(0);
    }
}
```

**Compiler error:**
```
Main.java:8: error: incompatible types: Object cannot be converted to String
        String first = list.get(0);
                               ^
```

`list` turned out to be an `ArrayList<Object>`. That's why it happily accepted both `"a"` and `1`, and why `get` returns `Object`. To fix it, write `var list = new ArrayList<String>();`, or `List<String> list = new ArrayList<>();`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Use a generic method when one algorithm applies across many types. Add a bound (`extends`) exactly when the body needs methods beyond `Object`'s. Let the compiler infer type arguments — but give it a declared type to infer from.

The cost of a bound is that it narrows what callers may pass. The payoff is that the body can actually *do* something with `T` (compare it, call its interface's methods) while staying type-safe.

</div>

---

## 3. Wildcards and PECS

`Integer` is a subtype of `Number`, but here's a surprise: `List<Integer>` is **not** a `List<Number>`. In the JLS's words, "subtyping does not extend through parameterized types" <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.10" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.10">[6]</abbr></a>. Generics are *invariant*, so a method that takes a `List<Number>` rejects a `List<Integer>`.

**Wildcards** bring the flexibility back <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.5.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.5.1">[7]</abbr></a>. `? extends Number` means "some unknown subtype of `Number`", so it accepts `List<Integer>`, `List<Double>`, and so on.

```java run
import java.util.List;
import java.util.ArrayList;

import static java.lang.IO.println;

public class Main {
    static double sum(List<? extends Number> nums) {
        double total = 0;
        for (Number n : nums) total += n.doubleValue();
        return total;
    }

    public static void main(String[] args) {
        List<Integer> ints = new ArrayList<>();
        ints.add(1); ints.add(2); ints.add(3);
        List<Double> dbls = new ArrayList<>();
        dbls.add(1.5); dbls.add(2.5);
        println(sum(ints));
        println(sum(dbls));
    }
}
```

**Output:**
```
6.0
4.0
```

**Analysis.** Because `sum` accepts `List<? extends Number>`, it could sum both a `List<Integer>` (`6.0`) and a `List<Double>` (`4.0`). Every element is *some* kind of `Number`, and that's all `sum` needs in order to call `doubleValue()`. The wildcard widened the parameter from "exactly `List<Number>`" to "a list of any `Number` subtype".

**The idea.**
*The mechanics.* Without a wildcard, `List<Number>` matches only `List<Number>`. It has to work that way: otherwise you could pass in a `List<Integer>` and then put a `Double` into it.

- `? extends Number` is a **producer**. You can *read* `Number`s out of it, but you can't *add* to it, because the exact element type is unknown.
- Its mirror image, `? super Integer`, is a **consumer**. You can *add* `Integer`s to it, but you can read only `Object`s back.

That gives us the mnemonic **PECS**: *Producer `extends`, Consumer `super`*. Here's a consumer in action:

```java run
import java.util.ArrayList;
import java.util.List;

import static java.lang.IO.println;

public class Main {
    static void addOnes(List<? super Integer> out, int n) {
        for (int i = 0; i < n; i++) out.add(1);
    }

    public static void main(String[] args) {
        List<Number> nums = new ArrayList<>();
        List<Object> objs = new ArrayList<>();
        addOnes(nums, 2);
        addOnes(objs, 3);
        println(nums);
        println(objs);
        Object first = objs.get(0);
        println(first);
    }
}
```

**Output:**
```
[1, 1]
[1, 1, 1]
1
```

`addOnes` accepted both a `List<Number>` and a `List<Object>`, since both can hold an `Integer`. The producer side, on the other hand, refuses to add anything — even a value that looks perfectly safe:

```java run
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<? extends Number> nums = new ArrayList<Integer>();
        nums.add(1);
    }
}
```

**Compiler error:**
```
Main.java:7: error: incompatible types: int cannot be converted to CAP#1
        nums.add(1);
                 ^
  where CAP#1 is a fresh type-variable:
    CAP#1 extends Number from capture of ? extends Number
```

`CAP#1` is javac's name for "the unknown type behind `?`". For all the compiler knows, the list might be a `List<Double>`, so no `Integer` is allowed in.

*Concrete bite.* Declare the parameter as the invariant `List<Number>`, and the same call is rejected:

```java run
import java.util.List;
import java.util.ArrayList;

import static java.lang.IO.println;

public class Main {
    static double sum(List<Number> nums) {
        double total = 0;
        for (Number n : nums) total += n.doubleValue();
        return total;
    }

    public static void main(String[] args) {
        List<Integer> ints = new ArrayList<>();
        ints.add(1);
        println(sum(ints));
    }
}
```

**Compiler error:**
```
Main.java:16: error: incompatible types: List<Integer> cannot be converted to List<Number>
        println(sum(ints));
                    ^
```

Since `List<Integer>` is not a `List<Number>`, `sum(ints)` won't compile. That's invariance in action, and the `? extends Number` wildcard is the fix.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Use `? extends T` for parameters you only **read** from (producers), and `? super T` for parameters you only **write** to (consumers). That's PECS.

The cost is the wildcard syntax and its restriction: you can't add to a `? extends` list. The payoff is APIs that accept a whole family of related generic types, instead of one exact match.

</div>

---

## 4. Type erasure

Generics exist only at compile time. The compiler checks the types and then **erases** them <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.6" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.6">[8]</abbr></a>. By run time, there is only `ArrayList`: `ArrayList<String>` and `ArrayList<Integer>` are the *same* class.

```java run
import java.util.List;
import java.util.ArrayList;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<String> ss = new ArrayList<>();
        List<Integer> is = new ArrayList<>();
        println(ss.getClass() == is.getClass());
        println(ss.getClass().getSimpleName());
    }
}
```

**Output:**
```
true
ArrayList
```

**Analysis.** Both lists report the *same* class, `ArrayList`, and `getClass() == getClass()` is `true`. At run time, the `<String>` and `<Integer>` are simply gone: generics were enforced during compilation, then erased. That's why generics need no extra classes — and why some things are impossible.

**The idea.**
*The mechanics.* Erasure replaces each type variable with the erasure of its bound, or with `Object` when there is no bound <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.6" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.6">[8]</abbr></a>. Wherever the code needs the real type, the compiler inserts a cast. You can see both effects with `javap -c`, the JDK's bytecode printer, on the [Section 1](#1-generic-classes-type-parameters) `Box<String>` program:

```text
$ javap -c Main
      11: invokevirtual #14                 // Method Box.get:()Ljava/lang/Object;
      14: checkcast     #18                 // class java/lang/String
```

In the bytecode, `Box.get` returns `Object`, and a `checkcast` to `String` follows the call. That cast can't fail here, because the compiler already proved the types. A raw type, as in [Section 1](#1-generic-classes-type-parameters), skips that proof — and the inserted cast is exactly what threw.

*Concrete bite.* Because the type argument is gone at run time, the JVM has no way to check it. So `instanceof` accepts `List<String>` only when the compiler can prove the `<String>` part in advance <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.20.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.20.2">[9]</abbr></a>. Starting from an `Object`, it can't:

```java run
import java.util.List;

import static java.lang.IO.println;

public class Main {
    static void check(Object obj) {
        if (obj instanceof List<String>) {
            println("yes");
        }
    }

    public static void main(String[] args) { }
}
```

**Compiler error:**
```
Main.java:7: error: Object cannot be safely cast to List<String>
        if (obj instanceof List<String>) {
            ^
```

At run time there's only `List`, so nothing can check `obj instanceof List<String>`, and the compiler rejects it. Start from a `Collection<String>`, though, and the same test compiles, because `<String>` is already known:

```java run
import java.util.ArrayList;
import java.util.Collection;
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Collection<String> c = new ArrayList<>();
        println(c instanceof List<String>);
        Object o = c;
        println(o instanceof List<?>);
    }
}
```

**Output:**
```
true
true
```

From an `Object`, test `instanceof List<?>` instead, which means "some list". The same reasoning explains why you can't create an array of a type variable <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.10.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.10.1">[10]</abbr></a>: there's no run-time `T` to allocate:

```java run
class Stack<T> {
    T[] items = new T[10];
}

public class Main {
    public static void main(String[] args) { }
}
```

**Compiler error:**
```
Main.java:2: error: generic array creation
    T[] items = new T[10];
                ^
```

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Rely on generics for compile-time safety, but remember the run-time blind spot: the type argument doesn't exist there. That means no `instanceof List<String>` on an `Object`, and no `new T[]`.

The cost of erasure is these gaps, plus the "unchecked" warnings you get when you mix in raw types. The payoff is compatibility: generic code runs on the very same classes as code written before generics existed.

</div>

---

## 5. Mental-model summary

| Principle | Consequence |
|---|---|
| A type parameter `<T>` lets one class/method work over a chosen type argument | `Box<String>` returns `String` with no cast; misuse is a compile error |
| A raw type (`List` with no `<…>`) turns the checks off | An unchecked note at compile time; a `ClassCastException` far from the mistake |
| The compiler infers type arguments from arguments and declared types | `max(3, 7)` needs no `<Integer>`; `var x = new ArrayList<>()` is `ArrayList<Object>` |
| A bound (`T extends X`) unlocks `X`'s methods on `T` | Unbounded `T` is `Object`; `a.compareTo(b)` needs the bound |
| Generics are invariant; wildcards widen them | `List<Integer>` is not a `List<Number>`; `? extends Number` accepts both |
| PECS: Producer `extends`, Consumer `super` | Read from `? extends T`; write to `? super T` |
| Type erasure: generics are compile-time only | One class at run time; inserted casts; no `instanceof List<String>` on an `Object`, no `new T[]` |

## 6. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `cannot find symbol`, `symbol: method compareTo(T)` | `T` is unbounded, so it is only `Object` | add a bound: `T extends Comparable<T>` |
| `incompatible types: List<Integer> cannot be converted to List<Number>` | generics are invariant | take `List<? extends Number>` for a read-only parameter |
| `int cannot be converted to CAP#1` on `add` | the list is a `? extends` producer | take `List<? super Integer>` if the method adds |
| `inference variable T has incompatible bounds` | the arguments need two different `T`s | pass arguments of one type |
| `Object cannot be converted to String` after `var x = new ArrayList<>()` | `var` gave the diamond nothing to infer from | `new ArrayList<String>()`, or a declared `List<String>` |
| `uses unchecked or unsafe operations`, then a distant `ClassCastException` | a raw type let a wrong element in | add the type argument everywhere |
| `Object cannot be safely cast to List<String>` | `instanceof` with a type argument that erasure removes | `instanceof List<?>` |
| `generic array creation` | `new T[…]` needs a run-time `T` | use a `List<T>` |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "What happens?", "input": "class Box<T> {\n    T get() { … }\n}\n\nBox<String> b = new Box<>(\"hi\");\nInteger n = b.get();", "lang": "java", "options": ["It does not compile", "ClassCastException at run time", "n is null"], "answer": "It does not compile"}
```

```quiz
{"prompt": "What is the type of list?", "input": "var list = new ArrayList<>();", "lang": "java", "options": ["ArrayList<String>", "ArrayList<Object>", "It does not compile"], "answer": "ArrayList<Object>"}
```

```quiz
{"prompt": "What happens?", "input": "static <T> T max(T a, T b) {\n    return a.compareTo(b) >= 0 ? a : b;\n}", "lang": "java", "options": ["It compiles and works for any T", "It compiles but throws for non-Comparable T", "cannot find symbol: method compareTo(T)"], "answer": "cannot find symbol: method compareTo(T)"}
```

```quiz
{"prompt": "A method must add Integers to whatever list it is given: a List<Integer>, a List<Number> or a List<Object>. Which parameter type?", "options": ["List<? super Integer>", "List<? extends Integer>", "List<Number>"], "answer": "List<? super Integer>"}
```

```quiz
{"prompt": "Which of these compiles in Java 25?", "options": ["Object o; o instanceof List<String>", "Collection<String> c; c instanceof List<String>", "new T[10] inside a generic class"], "answer": "Collection<String> c; c instanceof List<String>"}
```

<details>
<summary>Answers to the 🧪 box at the end of this lesson (predict first, then open)</summary>

**1. `Pair<A, B>` and `second() + 1`**

It evaluates to `2`. `second()` returns `B`, which is `Integer` here, and an `Integer` unboxes for the `+`.

```java run
import static java.lang.IO.println;

class Pair<A, B> {
    private final A first;
    private final B second;
    Pair(A first, B second) { this.first = first; this.second = second; }
    A first() { return first; }
    B second() { return second; }
}

public class Main {
    public static void main(String[] args) {
        Pair<String, Integer> p = new Pair<>("x", 1);
        println(p.first());
        println(p.second() + 1);
    }
}
```

**Output:**
```
x
2
```

**2. `firstOrNull`, with and without `compareTo`**

- `static <T> T firstOrNull(List<T> xs)` compiles: it only stores and returns `T` values.
- Adding `xs.get(0).compareTo(...)` does **not** compile: `cannot find symbol`. An unbounded `T` could be any type, so the compiler knows only `Object`'s methods. The bound `<T extends Comparable<T>>` from [Section 2](#2-generic-methods-and-bounded-types) fixes it.

Delete the first `//` on the marked line to see the rejection:

```java run
import java.util.List;

import static java.lang.IO.println;

public class Main {
    static <T> T firstOrNull(List<T> xs) {
        // int c = xs.get(0).compareTo(xs.get(0));   // ✗ javac: cannot find symbol
        return xs.isEmpty() ? null : xs.get(0);
    }

    public static void main(String[] args) {
        println(firstOrNull(List.of("a", "b")));
        println(firstOrNull(List.of()));
    }
}
```

**Output:**
```
a
null
```

**3. The two `getClass()` calls**

It's `true`. Erasure removes the type arguments when the code compiles, so at run time both lists are plain `ArrayList`: one class.

```java run
import java.util.ArrayList;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println(new ArrayList<String>().getClass() == new ArrayList<Double>().getClass());
        println(new ArrayList<String>().getClass().getName());
    }
}
```

**Output:**
```
true
java.util.ArrayList
```

**4. `obj instanceof Map<String,Integer>`**

The JVM keeps no type arguments at run time, so it can't check `<String,Integer>` — and starting from a plain `Object`, the compiler can't prove it either. javac rejects it with `Object cannot be safely cast to Map<String,Integer>`. Test `obj instanceof Map<?, ?>` instead.

</details>

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 8.1.2 "Generic Classes and Type Parameters" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.2</a>
2. *The Java Language Specification, Java SE 25*, Section 4.5 "Parameterized Types" (type arguments) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.5" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.5</a>
3. *The Java Language Specification, Java SE 25*, Section 4.8 "Raw Types" ("only as a concession to compatibility of legacy code") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.8" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.8</a>
4. *The Java Language Specification, Java SE 25*, Section 8.4.4 "Generic Methods" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.4" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.4</a>
5. *The Java Language Specification, Java SE 25*, Chapter 18 "Type Inference" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-18.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-18.html</a>
6. *The Java Language Specification, Java SE 25*, Section 4.10 "Subtyping" ("Subtyping does not extend through parameterized types") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.10" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.10</a>
7. *The Java Language Specification, Java SE 25*, Section 4.5.1 "Type Arguments of Parameterized Types" (wildcards) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.5.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.5.1</a>
8. *The Java Language Specification, Java SE 25*, Section 4.6 "Type Erasure" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.6" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.6</a>
9. *The Java Language Specification, Java SE 25*, Section 15.20.2 "The `instanceof` Operator" (the operand "must be checked cast compatible") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.20.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.20.2</a>
10. *The Java Language Specification, Java SE 25*, Section 15.10.1 "Array Creation Expressions" (the element type must be reifiable) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.10.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.10.1</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Write a `Pair<A, B>` class with two type parameters, plus a `first()` and a `second()`. Predict what `new Pair<String, Integer>("x", 1).second() + 1` evaluates to.
2. Predict whether `static <T> T firstOrNull(List<T> xs)` compiles, and whether adding `xs.get(0).compareTo(...)` inside it does.
3. Predict `new ArrayList<String>().getClass() == new ArrayList<Double>().getClass()`.
4. Explain in one sentence why `obj instanceof Map<String,Integer>` is rejected when `obj` is an `Object`.

</div>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
