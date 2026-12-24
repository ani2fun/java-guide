---
title: Generics
summary: Generics parameterize code over a type, so a List<String> is guaranteed at compile time to hold only Strings. Covers generic classes and methods, raw types, type inference (the diamond and var), bounded types (T extends Comparable) that unlock the bound's methods, and wildcards (? extends, ? super, PECS) for flexible APIs. Type erasure makes generics compile-time only, so List<String> and List<Integer> are one class at run time. Every behavior and limit is shown with verified output.
prereqs: []
---

# Generics — Type Safety Without Casts

You've used generics ever since [the Collections Framework](/synapse/programming-languages/java/core-libraries/the-collections-framework), where `List<Integer>` means "a list of `Integer`". Generics let a class or method work with *a* type that the caller chooses, and the compiler enforces that choice. So a `List<String>` accepts only `String`s and gives you back only `String`s, and you never need a cast (a forced type conversion, such as `(String) x`).

There's a catch, and it's the second half of this lesson. Generics exist only at **compile time**. The compiler **erases** them, so at run time `List<String>` and `List<Integer>` are the *same* class.

This is called **type erasure**. It explains why generics cost you no extra classes. It also explains what they can't do, such as `new T[10]`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- With generics, you write code for **a type that the caller picks**, such as `List<String>`, with no casts.
- The compiler enforces that type, because generics work at **compile time**.
- The compiler then **erases** the type, so `List<String>` and `List<Integer>` are one class at run time. That makes generics free, but limited.

</div>

Every output below came from compiling and running the code on Java 25.

**You'll be able to:** write a generic class and a generic method, and predict when the compiler rejects a misuse; predict the type the compiler infers for a diamond, a `var` and a generic call; add a bound when a method needs `compareTo`, and read the error you get when the bound is missing; choose `? extends T` or `? super T` for a parameter, and predict which calls compile; explain what erasure removes, and predict which forms of `instanceof` and `new T[]` compile.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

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

A class can declare a **type parameter**, written `<T>`, and then use `T` in place of a real type throughout its body <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.1.2">[1]</abbr></a>. The caller fills in the real type with a **type argument**, such as `String` in `Box<String>` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.5">[2]</abbr></a>. From then on, the compiler enforces that type everywhere.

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

**Analysis.** `Box<String>` made `T` mean `String`. So `get()` returned a `String`, and you could call `toUpperCase` on it without a cast. In the same way, `get()` on the `Box<Integer>` returned an `Integer`, ready for arithmetic. You write the class once, and use it safely with two types.

`new Box<>("hello")` uses the diamond that you met in [the Collections Framework](/synapse/programming-languages/java/core-libraries/the-collections-framework). The compiler infers (works out) `String` from the variable's type. [Section 2](#2-generic-methods-and-bounded-types) shows more of this **type inference**.

The compiler checks every use of a `Box<String>` as if `T` were `String`. So if your code makes a `Box<String>` hold or return something other than a `String`, it doesn't compile. (There's one exception, raw types, which you'll see below.)

**See it in action.** If you misuse the box, you get a compile error right away:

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

The compiler knows that `sb.get()` is a `String`, so it refuses to assign it to an `Integer`. The type argument carried `String` all the way through to the return type. Notice *when* the error arrives: at compile time, not as a `ClassCastException` at run time.

**Watch out: a raw type.** If you leave out the type argument, you get a **raw type**: `List` instead of `List<String>`. The JLS allows raw types "only as a concession to compatibility of legacy code", which means code written before Java 5 added generics <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.8" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.8">[3]</abbr></a>. With a raw type, the compiler doesn't check what you put in:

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

javac compiled this with nothing more than a note: `Main.java uses unchecked or unsafe operations.` Nothing checked the `42` when it went in. The crash came much later, and far from the mistake, when the loop tried to read it as a `String`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Give a container or wrapper class a type parameter `<T>`, so that its callers get type safety and never need a cast. Never write a raw type in new code.

The cost is a more abstract class definition, plus one restriction: `T` must be a reference type. `Box<int>` won't compile, but `Box<Integer>` will. The payoff is that misuse becomes a compile error instead of a failed cast at run time.

</div>

---

## 2. Generic methods and bounded types

A *method* can have its own type parameter too. You declare it right before the return type: `<T> T pick(...)` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.4.4">[4]</abbr></a>. You can also add a **bound**, `<T extends Something>`, which restricts `T` to subtypes of `Something`. In exchange, you can call the methods of `Something` on `T`.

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

**Analysis.** `max` works for any `T` that is `Comparable<T>`. So a single definition found both the larger `Integer` (`7`) and the `String` that comes later in the alphabet (`"banana"`). The bound `T extends Comparable<T>` is what lets the body call `a.compareTo(b)`. Without it, the compiler knows nothing about `T` beyond the methods of `Object`.

Notice that we never wrote `<Integer>` in the call. The compiler **inferred** `T` from the arguments <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-18.html" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 18 Type Inference">[5]</abbr></a>. You can still write it out if you like: `Main.<Integer>max(3, 7)` prints `7`.

A bound is a promise, checked at compile time, about what `T` can do. `T extends Comparable<T>` tells the compiler that every `T` has `compareTo`, so it accepts the call. In return, callers can pass only `Comparable` types.

**See it in action.** If you drop the bound, the method can't call `compareTo`:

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

Without a bound, all the compiler knows about `a` is that it's an `Object`. `Object` has no `compareTo`, so the call won't compile. The bound isn't decoration. It's exactly what gives you the methods of `T`.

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

**Watch out: `var` with a diamond.** The diamond infers its type from the variable's declared type. With `var`, there's no declared type, so the compiler uses the widest type, `Object`:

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

`list` turned out to be an `ArrayList<Object>`. That's why it accepted both `"a"` and `1`, and why `get` returns `Object`. To fix it, write `var list = new ArrayList<String>();`, or `List<String> list = new ArrayList<>();`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use a generic method when one algorithm works for many types. Add a bound (`extends`) exactly when the body needs methods beyond those of `Object`. Let the compiler infer type arguments, but give it a declared type to infer from.

The cost of a bound is that it narrows what callers can pass. The payoff is that the body can *do* something with `T` (compare it, or call the methods of its interface), and the code stays type-safe.

</div>

---

## 3. Wildcards and PECS

`Integer` is a subtype of `Number`.

But here's a surprise. `List<Integer>` is **not** a `List<Number>`. In the words of the JLS, "subtyping does not extend through parameterized types" <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.10" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.10">[6]</abbr></a>. Generics are *invariant*, which means that a method that takes a `List<Number>` rejects a `List<Integer>`.

**Wildcards** give you the flexibility back <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.5.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.5.1">[7]</abbr></a>. `? extends Number` means "some unknown subtype of `Number`", so it accepts `List<Integer>`, `List<Double>`, and so on.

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

**Analysis.** `sum` accepts `List<? extends Number>`, so it could add up both a `List<Integer>` (`6.0`) and a `List<Double>` (`4.0`). Every element is *some* subtype of `Number`, and that's all `sum` needs in order to call `doubleValue()`. The wildcard widened the parameter from "exactly `List<Number>`" to "a list of any subtype of `Number`".

Without a wildcard, `List<Number>` matches only `List<Number>`. It has to work that way. Otherwise, you could pass in a `List<Integer>`, and the method could put a `Double` into it.

- `? extends Number` is a **producer**. You can *read* `Number`s out of it. But you can't *add* to it, because the compiler doesn't know the exact element type.
- `? super Integer` is the opposite, a **consumer**. You can *add* `Integer`s to it, but you can read only `Object`s back.

You can remember this as **PECS**: *Producer `extends`, Consumer `super`*. Here's a consumer in action:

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

`addOnes` accepted both a `List<Number>` and a `List<Object>`, because both can hold an `Integer`. A producer, on the other hand, refuses to let you add anything, even a value that looks perfectly safe:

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

`CAP#1` is javac's name for "the unknown type behind `?`". As far as the compiler knows, the list might be a `List<Double>`, so it doesn't let any `Integer` in.

**See it in action.** If you declare the parameter as `List<Number>`, which is invariant, the compiler rejects the same call:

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

`List<Integer>` is not a `List<Number>`, so `sum(ints)` won't compile. That's what invariance does, and the `? extends Number` wildcard is the fix.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `? extends T` for parameters that you only **read** from (producers), and `? super T` for parameters that you only **write** to (consumers). That's PECS.

The cost is the wildcard syntax, and a restriction: you can't add to a `? extends` list. The payoff is methods that accept a whole family of related generic types, instead of one exact match.

</div>

---

## 4. Type erasure

Generics exist only at compile time. The compiler checks the types, and then **erases** them <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.6" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.6">[8]</abbr></a>. By run time, there's only `ArrayList`. `ArrayList<String>` and `ArrayList<Integer>` are the *same* class.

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

**Analysis.** Both lists report the *same* class, `ArrayList`, so comparing the two `getClass()` results gives `true`. At run time, the `<String>` and `<Integer>` are gone. The compiler enforced the generics, and then erased them. That's why generics need no extra classes, and also why they can't do some things.

Erasure replaces each type variable with the erasure of its bound, or with `Object` when there's no bound <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.6" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.6">[8]</abbr></a>. Wherever the code needs the real type, the compiler inserts a cast. You can see both effects if you run `javap -c`, the JDK's bytecode printer, on the [Section 1](#1-generic-classes-type-parameters) `Box<String>` program:

```text
$ javap -c Main
      11: invokevirtual #14                 // Method Box.get:()Ljava/lang/Object;
      14: checkcast     #18                 // class java/lang/String
```

In the bytecode, `Box.get` returns `Object`, and a `checkcast` to `String` follows the call. That cast can't fail here, because the compiler has already proved the types. A raw type, as in [Section 1](#1-generic-classes-type-parameters), skips that proof, and the inserted cast is exactly what threw.

**See it in action.** The type argument is gone at run time, so the JVM can't check it. That's why `instanceof` accepts `List<String>` only when the compiler can prove the `<String>` part in advance <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.20.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.20.2">[9]</abbr></a>. If you start from an `Object`, it can't:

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

At run time there's only `List`, so nothing can check `obj instanceof List<String>`, and the compiler rejects it. But if you start from a `Collection<String>`, the same test compiles, because the compiler already knows the `<String>` part:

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

If you start from an `Object`, test `instanceof List<?>` instead, which means "some list". The same reasoning explains why you can't create an array of a type variable <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.10.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.10.1">[10]</abbr></a>. At run time there's no `T`, so Java can't tell what type of array to create:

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

💡 **Key Point.** Rely on generics for safety at compile time, but remember that the type argument doesn't exist at run time. So you can't write `instanceof List<String>` on an `Object`, and you can't write `new T[]`.

The cost of erasure is these gaps, plus the "unchecked" warnings that you get when you mix in raw types. The payoff is compatibility. Generic code runs on the very same classes as code written before generics existed.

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
2. Predict whether `static <T> T firstOrNull(List<T> xs)` compiles. Then predict whether it still compiles if you add `xs.get(0).compareTo(...)` inside it.
3. Predict `new ArrayList<String>().getClass() == new ArrayList<Double>().getClass()`.
4. Explain in one sentence why the compiler rejects `obj instanceof Map<String,Integer>` when `obj` is an `Object`.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. `Pair<A, B>` and `second() + 1`**

It evaluates to `2`. `second()` returns `B`, which is `Integer` here, and Java unboxes that `Integer` for the `+`.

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

- `static <T> T firstOrNull(List<T> xs)` compiles, because it only stores and returns `T` values.
- If you add `xs.get(0).compareTo(...)`, it does **not** compile: `cannot find symbol`. Without a bound, `T` could be any type, so the compiler knows only the methods of `Object`. The bound `<T extends Comparable<T>>` from [Section 2](#2-generic-methods-and-bounded-types) fixes it.

To see javac reject it, delete the first `//` on the marked line:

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

It's `true`. Erasure removes the type arguments when the code compiles. So at run time, both lists are plain `ArrayList`, which is one class.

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

The JVM keeps no type arguments at run time, so it can't check `<String,Integer>`. The compiler can't prove it either, because it starts from a plain `Object`. So javac rejects it with `Object cannot be safely cast to Map<String,Integer>`. Test `obj instanceof Map<?, ?>` instead.

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
