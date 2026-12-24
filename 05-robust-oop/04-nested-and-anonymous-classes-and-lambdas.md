---
title: Nested & Anonymous Classes; Lambdas
summary: Classes can nest inside other classes: static nested, or inner, where every inner object gets a link to its enclosing instance when it's created. An anonymous class implements an interface inline. A lambda is a compact implementation of a functional interface (one abstract method), turning behavior into a value you can pass and store. Lambdas capture only effectively final locals, java.util.function supplies Predicate, Function, Supplier and Consumer, and method references, in four forms, shorten lambdas that just call a method. The bridge from objects to functional style, shown with verified output.
prereqs: []
---

# Nested & Anonymous Classes; Lambdas — Behavior as a Value

Until now, you've fixed a method's *behavior* at the place where you wrote it. In this lesson, you turn behavior into something that you can **pass around**. To get there, we'll look at Java's ways of defining a class in a smaller scope:

- **Nested classes**: a class inside a class.
- **Anonymous classes**: a class with no name, which implements an interface right where you use it.
- **Lambdas**: a compact implementation, also with no name, of a **functional interface** (an interface with exactly one abstract method).

A lambda turns "what to do" into a value. You can store it in a variable, pass it to a method, and call it later. Often, a lambda does nothing but call an existing method, and a **method reference** is a shorter way to write that. Together, they're the bridge from object-oriented to functional Java, and the basis for [streams](/synapse/programming-languages/java/advanced/functional-java-and-streams).

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- These tools turn **behavior into a value** that you can pass, store, and call later.
- With **nested** and **anonymous** classes, you define a class in a smaller scope.
- A **lambda** is a compact implementation of a **functional interface** (one abstract method).
- A **method reference** is a shorter way to write a lambda that only calls a method.

</div>

This lesson builds on [methods](/synapse/programming-languages/java/control-flow/methods) and [interfaces](/synapse/programming-languages/java/robust-oop/abstract-classes-and-interfaces). Every output below came from compiling and running the code on Java 25.

**You'll be able to:** create objects of a `static` nested class and of an inner class, and predict which outer fields each one reads; write an anonymous class and the equivalent lambda for a one-method interface, and predict when a lambda is rejected; predict whether a lambda that uses a local variable compiles; choose `Predicate`, `Function`, `Supplier` or `Consumer` for a task; rewrite a one-call lambda as a method reference, and name the lambda that a method reference stands for.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [Nested classes](#1-nested-classes)
2. [Anonymous classes](#2-anonymous-classes)
3. [Lambdas](#3-lambdas)
4. [The built-in functional interfaces](#4-the-built-in-functional-interfaces)
5. [Method references](#5-method-references)
6. [Mental-model summary](#6-mental-model-summary)
7. [Gotcha checklist](#7-gotcha-checklist)
8. [Check yourself](#-check-yourself)
9. [Sources](#-sources)

---

## 1. Nested classes

You can declare a class inside another class. Java has four kinds of nested class <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.1.3">[1]</abbr></a>:

- A **`static` nested class** belongs to its enclosing class, but has no link to any instance of it.
- A non-static **inner class** (a *member* class) is linked to an enclosing *instance*, so it can read that instance's fields.
- A **local class** is one that you declare inside a block, such as a method body, like a local variable <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.3">[2]</abbr></a>.
- An **anonymous class** has no name at all ([Section 2](#2-anonymous-classes)).

```java run
import static java.lang.IO.println;

class Outer {
    private int x = 10;

    static class StaticNested {
        int triple(int n) { return n * 3; }
    }

    class Inner {
        int addX(int n) { return n + x; }   // reads the outer instance's x
    }
}

public class Main {
    public static void main(String[] args) {
        Outer.StaticNested sn = new Outer.StaticNested();
        println(sn.triple(5));

        Outer outer = new Outer();
        Outer.Inner inner = outer.new Inner();
        println(inner.addX(5));
    }
}
```

**Output:**
```
15
15
```

**Analysis.**

- `StaticNested` needs no `Outer` instance: `new Outer.StaticNested()`.
- It can't see `x`, because `x` belongs to an `Outer` object, and `StaticNested` doesn't have one. If you write `n + x` inside it, you get `non-static variable x cannot be referenced from a static context`.
- You create an `Inner` *from* an `Outer` instance (`outer.new Inner()`), and it reads that instance's `x`. So `addX(5)` is `5 + 10 = 15`.

The `static` keyword means the same on a nested class as on a field or method. `static` means "no enclosing instance", and non-static means "tied to one."

Java ties each inner object to exactly one enclosing object, at the moment that you create the inner object <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.1.3">[1]</abbr></a>. Through that link, it reaches `x`. So if you make two inner objects from two different outer objects, they read two different sets of fields:

```java run
import static java.lang.IO.println;

class Counter {
    private int count;
    Counter(int start) { count = start; }

    class Step {
        int next() { return ++count; }
    }
}

public class Main {
    public static void main(String[] args) {
        Counter a = new Counter(0);
        Counter b = new Counter(100);
        Counter.Step sa = a.new Step();
        Counter.Step sb = b.new Step();
        Counter.Step sa2 = a.new Step();
        println(sa.next());
        println(sb.next());
        println(sa2.next());
    }
}
```

**Output:**
```
1
101
2
```

`sa` and `sa2` share the `count` in `a`, so the second step on `a` gives `2`. `sb` works on the `count` in `b`, which starts from `100`.

A `static` nested class has no such link. It's still a member of `Outer`, so it can use the `private` members of `Outer`:

- It can use `private static` members without any `Outer` object.
- It can reach `private` instance members only through an `Outer` object that you give it.

**See it in action.** An inner object can't exist without its outer object. `new Outer.Inner()` in `main` names no enclosing instance, so javac refuses:

```java run
import static java.lang.IO.println;

class Outer {
    private int x = 10;

    class Inner {
        int addX(int n) { return n + x; }
    }
}

public class Main {
    public static void main(String[] args) {
        Outer.Inner inner = new Outer.Inner();
        println(inner.addX(5));
    }
}
```

**Compiler error:**
```
Main.java:13: error: an enclosing instance that contains Outer.Inner is required
        Outer.Inner inner = new Outer.Inner();
                            ^
1 error
```

Write `outer.new Inner()` instead, or make the class `static` if it never needs `x`. The practical rule is to make a nested class `static`, unless it needs the enclosing instance.

There's a memory reason too. When an inner class uses its outer object, each inner object holds a reference to it. That keeps the outer object alive for as long as the inner one lives. (On Java 25, javac usually leaves the reference out if the inner class never uses it.)

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Nest a helper class inside the class that it serves, to keep it scoped and private. Make it `static` unless it must use the state of the enclosing instance.

- The cost of a non-static inner class is the hidden reference to the outer object. It can use memory, and it ties the two classes together.
- The payoff of nesting is that the helper lives exactly where you use it, instead of as a separate top-level class.

</div>

---

## 2. Anonymous classes

Sometimes you want to implement an [interface](/synapse/programming-languages/java/robust-oop/abstract-classes-and-interfaces) only once, right where you need it. For that, you can write an **anonymous class**. The expression `new Interface() { ... }` does two things at once. It defines a class with no name that implements the interface, and it creates an object of that class.

```java run
import static java.lang.IO.println;

interface Greeter { String greet(String name); }

public class Main {
    public static void main(String[] args) {
        Greeter g = new Greeter() {
            @Override
            public String greet(String name) { return "Hello, " + name; }
        };
        println(g.greet("Ada"));
    }
}
```

**Output:**
```
Hello, Ada
```

**Analysis.** `new Greeter() { ... }` created an object of a class with no name. That class implements `Greeter`, and supplies `greet` right there. We never declared a named `class`, and the implementation exists only as this one object.

Before lambdas, this was how Java passed behavior around. You wrapped it in an anonymous class that implemented an interface.

Behind the scenes, the compiler generates a real class with a made-up name, and the program creates an object of it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.9.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.9.5">[3]</abbr></a>. You can see it if you compile the program above in a terminal, and list the class files:

```text
$ javac Main.java
$ ls *.class
Greeter.class
Main$1.class
Main.class
```

`Main$1` is the anonymous class. It can read the local variables of the enclosing method, as long as they're effectively final ([Section 3](#3-lambdas) defines the term). So it holds its behavior and the data that it needs in one object.

**See it in action.** The problem is how much you have to write: four lines (`new Greeter() { @Override public String greet... }`) for one line of logic. For an interface with a *single* method, almost all of that is noise. A lambda removes exactly that noise.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use an anonymous class when you need an implementation once, and it has *multiple* methods or needs its own fields. Otherwise, prefer the lambda from the next section.

- The cost is a lot of code for a small job, plus a separate generated class.
- The payoff is a complete implementation in place, for when a lambda isn't enough.

</div>

---

## 3. Lambdas

An interface with exactly **one** abstract method is a **functional interface** <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.8" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 9.8">[4]</abbr></a>. For such an interface, you can write the implementation as a **lambda**: `parameters -> body`. It does the same job as the anonymous class from [Section 2](#2-anonymous-classes), without the extra code around it, and it makes behavior a value.

```java run
import static java.lang.IO.println;

interface Greeter { String greet(String name); }

public class Main {
    public static void main(String[] args) {
        Greeter g = name -> "Hello, " + name;
        println(g.greet("Ada"));

        Runnable r = () -> println("running");
        r.run();
    }
}
```

**Output:**
```
Hello, Ada
running
```

**Analysis.** `name -> "Hello, " + name` is a `Greeter`. It has the same behavior as the anonymous class from [Section 2](#2-anonymous-classes), written as a single expression.

- The compiler works out that `name` is the parameter of `greet`, and that the expression is its return value.
- `Runnable` (a built-in functional interface with `void run()`) works in the same way, with `()` for no parameters.
- The lambda *is* an object. You stored one in `g` and one in `r`, and called them later. That's behavior as a value.

The body of a lambda can also be a block with a `return`, and you can write the types of its parameters <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.27" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.27">[5]</abbr></a>:

```java run
import static java.lang.IO.println;

interface IntOp { int apply(int a, int b); }

public class Main {
    public static void main(String[] args) {
        IntOp add = (a, b) -> a + b;
        IntOp max = (int a, int b) -> {
            if (a > b) {
                return a;
            }
            return b;
        };
        println(add.apply(3, 4));
        println(max.apply(3, 4));
    }
}
```

**Output:**
```
7
4
```

With two parameters, you need parentheses. An expression body returns its value automatically, while a block body needs an explicit `return`.

A lambda implements a functional interface. There's only one abstract method, so the compiler knows exactly which method the lambda body defines. It works out the parameter types and the return type from the signature of that method.

A lambda isn't an anonymous class, though. The compiler writes no extra class file for it, so no `Main$2.class` appears. Inside a lambda, `this` and every other name mean exactly what they mean in the code around it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.27.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.27.2">[6]</abbr></a>. Inside an anonymous class, `this` is the anonymous object instead.

**See it in action.** "Exactly one abstract method" is a strict rule. You can't use a lambda for an interface with two:

```java run
import static java.lang.IO.println;

interface TwoMethods { void a(); void b(); }

public class Main {
    public static void main(String[] args) {
        TwoMethods t = () -> println("?");
    }
}
```

**Compiler error:**
```
Main.java:7: error: incompatible types: TwoMethods is not a functional interface
        TwoMethods t = () -> println("?");
                       ^
    multiple non-overriding abstract methods found in interface TwoMethods
```

`TwoMethods` has two abstract methods, so a single lambda body can't say which one it implements. For more than one method, use an anonymous class.

Also, mark your own one-method interfaces with `@FunctionalInterface`. Then javac reports the mistake at the interface itself, before anyone writes a lambda <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.6.4.9" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 9.6.4.9">[7]</abbr></a>:

```java run
@FunctionalInterface
interface TwoMethods { void a(); void b(); }

public class Main {
    public static void main(String[] args) { }
}
```

**Compiler error:**
```
Main.java:1: error: Unexpected @FunctionalInterface annotation
@FunctionalInterface
^
  TwoMethods is not a functional interface
    multiple non-overriding abstract methods found in interface TwoMethods
1 error
```

**Watch out: changing a variable the lambda uses.** A lambda may use a local variable of its method only if that variable is **effectively final**. That means you never assign it again after its first value <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.27.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.27.2">[6]</abbr></a>. A single later assignment breaks the rule, even one that comes after the lambda:

```java run
import static java.lang.IO.println;

interface Greeter { String greet(String name); }

public class Main {
    public static void main(String[] args) {
        String greeting = "Hello";
        Greeter g = name -> greeting + ", " + name;
        greeting = "Bye";
        println(g.greet("Ada"));
    }
}
```

**Compiler error:**
```
Main.java:8: error: local variables referenced from a lambda expression must be final or effectively final
        Greeter g = name -> greeting + ", " + name;
                            ^
1 error
```

The lambda might run much later, long after `greeting` has changed. The JLS (the Java Language Specification) gives the reason: capturing a changing local "would likely introduce concurrency problems" <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.27.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.27.2">[6]</abbr></a>. To fix it, delete the second assignment, or copy the value into a new variable that never changes.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use a lambda as a compact way to implement a functional interface. For example, use one when you pass behavior to `sort`, to `forEach`, or to any method that calls it back later.

- The cost is that it works only for interfaces with one abstract method, and that it captures only effectively final locals.
- The payoff is that logic becomes a value that you can store and pass. The whole [Streams API](/synapse/programming-languages/java/advanced/functional-java-and-streams) is built on that idea.

</div>

---

## 4. The built-in functional interfaces

In practice, you rarely need to write `Greeter` or `IntOp` yourself. The `java.util.function` package has functional interfaces for all the common shapes <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/function/package-summary.html" target="_blank" rel="noopener noreferrer"><abbr title="java.util.function, Java SE 25 API">[8]</abbr></a>, and four of them cover most uses:

| Interface | Its one method | Shape |
|---|---|---|
| `Predicate<T>` | `boolean test(T t)` | a yes/no question about a value |
| `Function<T, R>` | `R apply(T t)` | turns a `T` into an `R` |
| `Supplier<T>` | `T get()` | produces a value from nothing |
| `Consumer<T>` | `void accept(T t)` | does something with a value, returns nothing |

```java run
import java.util.function.Function;
import java.util.function.Predicate;
import java.util.function.Supplier;
import java.util.function.Consumer;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Predicate<String> isLong = s -> s.length() > 4;
        Function<String, Integer> length = s -> s.length();
        Supplier<String> greeting = () -> "hi";
        Consumer<String> shout = s -> println(s.toUpperCase());

        println(isLong.test("Ada"));
        println(isLong.test("Grace"));
        println(length.apply("Linus"));
        println(greeting.get());
        shout.accept("done");
    }
}
```

**Output:**
```
false
true
5
hi
DONE
```

**Analysis.** Each lambda has the shape of the one method in its interface:

- `isLong` answers `true` or `false`.
- `length` turns a `String` into an `Integer`.
- `greeting` takes no argument at all.
- `shout` returns nothing. It only prints.

The package also has many variants of these four. For example, `BiFunction<T, U, R>` takes two arguments, and `IntPredicate` takes an `int` without boxing (wrapping it in an `Integer` object).

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Before you declare a functional interface, look for one in `java.util.function`. Ask yourself two questions: how many arguments go in, and does a value come out?

- The cost is that the general names (`apply`, `test`, `get`, `accept`) say less about your program than `greet` does.
- The payoff is that every library method that takes a `Predicate` or a `Function`, streams included, accepts your lambda directly.

</div>

---

## 5. Method references

When a lambda does nothing but call one existing method, you can write it even more briefly as a **method reference**: `Type::method`. It names the method directly, instead of wrapping it in `x -> x.method()`.

```java run viz=array:names
import java.util.List;
import java.util.ArrayList;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>(List.of("Charlie", "alice", "Bob"));
        names.sort(String::compareToIgnoreCase);
        println(names);
        names.forEach(System.out::println);
    }
}
```

**Output:**
```
[alice, Bob, Charlie]
alice
Bob
Charlie
```

**Analysis.**

- `names.sort(String::compareToIgnoreCase)` sorted the list, and ignored upper and lower case. Here, `String::compareToIgnoreCase` stands for the lambda `(a, b) -> a.compareToIgnoreCase(b)`, used as a `Comparator`.
- `names.forEach(System.out::println)` printed each name. `System.out::println` stands for the lambda `s -> System.out.println(s)`.

Both are shorter ways to write a lambda that only calls a single method.

A method reference refers to a method without calling it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.13" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.13">[9]</abbr></a>. The compiler checks that the shape of that method fits the method in the functional interface. There are four forms:

| Form | Example | The lambda it stands for |
|---|---|---|
| `Type::staticMethod` | `Integer::parseInt` | `s -> Integer.parseInt(s)` |
| `object::instanceMethod` | `prefix::concat` | `s -> prefix.concat(s)` |
| `Type::instanceMethod` | `String::length` | `s -> s.length()` — the first argument is the object |
| `Type::new` | `ArrayList::new` | `() -> new ArrayList<>()` |

```java run
import java.util.ArrayList;
import java.util.List;
import java.util.function.BiFunction;
import java.util.function.Function;
import java.util.function.Supplier;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Function<String, Integer> parse = Integer::parseInt;
        String prefix = "Dr. ";
        Function<String, String> title = prefix::concat;
        Function<String, Integer> length = String::length;
        BiFunction<String, String, Boolean> same = String::equalsIgnoreCase;
        Supplier<List<String>> fresh = ArrayList::new;

        println(parse.apply("42") + 1);
        println(title.apply("Ada"));
        println(length.apply("Grace"));
        println(same.apply("java", "JAVA"));
        List<String> list = fresh.get();
        list.add("new");
        println(list);
    }
}
```

**Output:**
```
43
Dr. Ada
5
true
[new]
```

`String::equalsIgnoreCase` with two arguments shows the third form clearly: `same.apply("java", "JAVA")` runs `"java".equalsIgnoreCase("JAVA")`.

**See it in action.** A method reference says only what you *intend*. `sort(String::compareToIgnoreCase)` says "sort by case-insensitive comparison," without any parameters to read.

But there's a limit. A method reference works only when the lambda is *exactly* one call with matching arguments. For any extra logic, such as a condition, you need a full lambda.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Prefer a method reference when the whole body of a lambda is one method call with matching arguments (`String::toUpperCase`, `System.out::println`, `Objects::nonNull`). Use a full lambda as soon as there's any extra logic.

- The cost is learning the four forms.
- The payoff is short, readable code that names the operation directly, especially in the stream pipelines ahead.

</div>

---

## 6. Mental-model summary

| Principle | Consequence |
|---|---|
| A `static` nested class has no enclosing instance; an inner class does | Inner classes read the outer instance's fields (and hold a hidden reference to it when they use it) |
| Each inner object is tied to the outer object it was created from | `outer.new Inner()`; `new Outer.Inner()` from `main` does not compile |
| An anonymous class implements an interface inline, unnamed | A real generated class (`Main$1`); good for one-off multi-method implementations |
| A lambda implements a functional interface (one abstract method) | `params -> body` is behavior as a value you store, pass, and call |
| A lambda's target must have exactly one abstract method | Two methods → "not a functional interface"; `@FunctionalInterface` reports it at the interface |
| A lambda captures only effectively final locals | If you assign a captured variable again anywhere, the code does not compile |
| `java.util.function` supplies the common shapes | `Predicate` tests, `Function` maps, `Supplier` produces, `Consumer` accepts |
| A method reference replaces a lambda that only calls one method | Four forms: `Type::static`, `obj::method`, `Type::method`, `Type::new` |

## 7. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `an enclosing instance that contains Outer.Inner is required` | an inner class created with no outer object | `outer.new Inner()`, or make the class `static` |
| `non-static variable x cannot be referenced from a static context`, inside a nested class | a `static` nested class reading an instance field | make it an inner class, or pass it an `Outer` object |
| A nested class holds its outer object alive unexpectedly | it's a non-static inner class that uses its outer object | make it `static`, and pass it only the values it needs |
| `incompatible types: X is not a functional interface` | the target interface has more than one abstract method | use an anonymous class, or reduce it to one method |
| `Unexpected @FunctionalInterface annotation` | the annotated interface has two abstract methods | remove one, or remove the annotation |
| `local variables referenced from a lambda expression must be final or effectively final` | the captured variable is reassigned somewhere | don't reassign it; copy it into a new variable |
| `this` inside a lambda is not the object you expected | a lambda's `this` is the enclosing object, unlike an anonymous class's | use an anonymous class if the code needs its own `this` |
| A method reference won't compile where a lambda would | the method's shape doesn't match the interface, or there's extra logic | write the full lambda |
| Reached for an anonymous class for a one-method interface | — | a lambda is shorter; reserve anonymous classes for multi-method or stateful cases |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "next() returns ++count of its Counter. What do sa.next(), sb.next(), sa2.next() print, in order?", "input": "Counter a = new Counter(0);\nCounter b = new Counter(100);\nStep sa = a.new Step(), sb = b.new Step(), sa2 = a.new Step();", "lang": "java", "options": ["1, 101, 1", "1, 101, 2", "1, 2, 3"], "answer": "1, 101, 2"}
```

```quiz
{"prompt": "What happens?", "input": "interface TwoMethods {\n    void a();\n    void b();\n}\n\nTwoMethods t = () -> System.out.println(\"?\");", "lang": "java", "options": ["It implements a() only", "It implements both a() and b()", "It does not compile: TwoMethods is not a functional interface"], "answer": "It does not compile: TwoMethods is not a functional interface"}
```

```quiz
{"prompt": "What happens?", "input": "String greeting = \"Hello\";\nGreeter g = name -> greeting + \", \" + name;\ngreeting = \"Bye\";", "lang": "java", "options": ["It prints Hello, Ada", "It does not compile: greeting is not effectively final", "It prints Bye, Ada"], "answer": "It does not compile: greeting is not effectively final"}
```

```quiz
{"prompt": "You need a lambda that takes a String and answers whether it is empty. Which built-in interface fits?", "options": ["Supplier<String>", "Consumer<String>", "Predicate<String>"], "answer": "Predicate<String>"}
```

```quiz
{"prompt": "Which method reference stands for the lambda s -> s.length()?", "options": ["String::length", "s::length", "String.length()"], "answer": "String::length"}
```

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 8.1.3 "Inner Classes and Enclosing Instances" (member, local and anonymous inner classes; the immediately enclosing instance is fixed at creation) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.3</a>
2. *The Java Language Specification, Java SE 25*, Section 14.3 "Local Class and Interface Declarations" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.3</a>
3. *The Java Language Specification, Java SE 25*, Section 15.9.5 "Anonymous Class Declarations" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.9.5" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.9.5</a>
4. *The Java Language Specification, Java SE 25*, Section 9.8 "Functional Interfaces" (one abstract method, "aside from the methods of Object") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.8" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.8</a>
5. *The Java Language Specification, Java SE 25*, Section 15.27 "Lambda Expressions" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.27" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.27</a>
6. *The Java Language Specification, Java SE 25*, Section 15.27.2 "Lambda Body" (captured locals "must either be final or effectively final"; `this` as in the surrounding context) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.27.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.27.2</a>
7. *The Java Language Specification, Java SE 25*, Section 9.6.4.9 "`@FunctionalInterface`" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.6.4.9" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.6.4.9</a>
8. `java.util.function`, Java SE 25 API ("Functional interfaces provide target types for lambda expressions and method references") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/function/package-summary.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/function/package-summary.html</a>
9. *The Java Language Specification, Java SE 25*, Section 15.13 "Method Reference Expressions" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.13" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.13</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Write a functional interface `IntOp { int apply(int a, int b); }`. Predict what `IntOp add = (a, b) -> a + b; System.out.println(add.apply(3, 4));` prints.
2. Rewrite the [Section 2](#2-anonymous-classes) anonymous `Greeter` as a lambda, and confirm that the output is identical.
3. Sort `["banana","Apple","cherry"]` with `String::compareToIgnoreCase`, and then print it with `forEach(System.out::println)`. Predict the output. Explain which lambda each method reference stands for.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. `IntOp` and `add.apply(3, 4)`**

It prints `7`. `IntOp` has exactly one abstract method, so it's a functional interface, and the lambda `(a, b) -> a + b` implements that method.

```java run
import static java.lang.IO.println;

interface IntOp { int apply(int a, int b); }

public class Main {
    public static void main(String[] args) {
        IntOp add = (a, b) -> a + b;
        IntOp times = (a, b) -> a * b;
        println(add.apply(3, 4));
        println(times.apply(3, 4));
    }
}
```

**Output:**
```
7
12
```

**2. The anonymous `Greeter` as a lambda**

The output is identical. The lambda is a shorter way to write the same thing: an object that implements `greet`.

```java run
import static java.lang.IO.println;

interface Greeter { String greet(String name); }

public class Main {
    public static void main(String[] args) {
        Greeter anonymous = new Greeter() {
            @Override
            public String greet(String name) { return "Hello, " + name; }
        };
        Greeter lambda = name -> "Hello, " + name;

        println(anonymous.greet("Ada"));
        println(lambda.greet("Ada"));
    }
}
```

**Output:**
```
Hello, Ada
Hello, Ada
```

**3. The case-insensitive sort**

It prints `Apple`, `banana`, `cherry`. The sort ignores case, so `Apple` comes first because of its letter `a`, not because of its capital.

| Method reference | Stands for |
|---|---|
| `String::compareToIgnoreCase` | `(a, b) -> a.compareToIgnoreCase(b)` |
| `System.out::println` | `s -> System.out.println(s)` |

```java run
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> fruit = new ArrayList<>(List.of("banana", "Apple", "cherry"));
        fruit.sort(String::compareToIgnoreCase);
        fruit.forEach(System.out::println);
    }
}
```

**Output:**
```
Apple
banana
cherry
```

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
