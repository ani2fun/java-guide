---
title: Inheritance & Polymorphism
summary: A subclass extends a superclass to inherit and specialize it. Its constructor runs the superclass constructor first, and private members stay behind. Overriding replaces a method, and super reaches the parent's version. The payoff is dynamic dispatch: calling an overridden method through a superclass reference runs the version for the object's actual run-time type, not the declared type. Fields and static methods don't dispatch, a downcast is checked at run time and can throw ClassCastException, final stops overriding, and every object inherits Object's methods. Shown with verified output.
prereqs: []
---

# Inheritance & Polymorphism — One Reference, Many Behaviors

[Classes](/synapse/programming-languages/java/classes-and-objects/classes-and-objects) let you model one type of thing. **Inheritance** lets you build one class on top of another:

- A **subclass** `extends` a **superclass**. It inherits the superclass's fields and methods, and adds its own.
- It can **override** an inherited method. That means it declares the method again, and its own version replaces the parent's.
- The biggest benefit is **polymorphism**. When you call an overridden method through a *superclass* reference, Java runs the version that belongs to the object's *actual* type at run time.

Imagine a loop over an `Animal[]` that holds a `Dog` and a `Cat`: each one speaks in its own voice. The mechanism is called **dynamic dispatch**. With it, you can write code for a general type, and that code still runs specialized behavior that it has never seen.

This lesson also shows you where dispatch stops: at fields and `static` methods, at casts back to the specific type, and at `final`. It ends with the methods that *every* object inherits from `Object`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- A subclass `extends` a superclass. It **inherits** the superclass's members, and can **override** its methods.
- The benefit is **polymorphism**: an overridden call through a superclass reference runs the version for the object's type at run time.
- The mechanism is **dynamic dispatch**, which lets general code run specialized behavior.
- It has limits: fields don't dispatch, and `final` turns it off.
- Every object inherits from `Object`.

</div>

This lesson takes a deeper look at [classes & objects](/synapse/programming-languages/java/classes-and-objects/classes-and-objects). Every output below came from compiling and running the code on Java 25.

**You'll be able to:** trace the order in which a subclass's constructors run, and fix a missing `super(...)` call; predict which version runs when you reach an overridden method, a hidden field or a `static` method through a superclass reference; predict whether a reference cast compiles, succeeds or throws `ClassCastException`, and guard it with `instanceof`; name the compiler error for a misspelled override, a narrowed access level, and an override of a `final` method; choose between inheritance and composition using the "is-a" test.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [`extends`: inheriting and adding](#1-extends-inheriting-and-adding)
2. [Overriding and `super`](#2-overriding-and-super)
3. [Dynamic dispatch: polymorphism](#3-dynamic-dispatch-polymorphism)
4. [Reference casting: `instanceof` and `ClassCastException`](#4-reference-casting-instanceof-and-classcastexception)
5. [`final` and the `Object` methods](#5-final-and-the-object-methods)
6. [Mental-model summary](#6-mental-model-summary)
7. [Gotcha checklist](#7-gotcha-checklist)
8. [Check yourself](#-check-yourself)
9. [Sources](#-sources)

---

## 1. `extends`: inheriting and adding

A subclass declares `extends Superclass`, and it automatically gets the superclass's fields and methods. (`private` ones are different, as you'll see below.) Its constructor calls the superclass constructor with `super(...)`. The subclass can also add members of its own.

```java run
import static java.lang.IO.println;

class Animal {
    String name;
    Animal(String name) { this.name = name; }
    String describe() { return name + " is an animal"; }
}

class Dog extends Animal {
    Dog(String name) { super(name); }
    String fetch() { return name + " fetches the ball"; }
}

public class Main {
    public static void main(String[] args) {
        Dog d = new Dog("Rex");
        println(d.describe());
        println(d.fetch());
    }
}
```

**Output:**
```
Rex is an animal
Rex fetches the ball
```

```mermaid
classDiagram
  class Animal {
    String name
    String describe()
  }
  class Dog {
    String fetch()
  }
  Animal <|-- Dog
```

**Analysis.**

- `Dog` inherited `name` and `describe()` from `Animal`, so `d.describe()` worked even though `Dog` never defines it.
- `Dog` added its own `fetch()`.
- The `Dog` constructor called `super(name)` to run the `Animal` constructor, which sets `name`.
- The arrow in the diagram (`<|--`) reads "Dog *is an* Animal."

Java sets up the superclass part of the object before the subclass part. Before JDK 25, the language enforced this: `super(...)` had to be the first statement in the constructor. Since JDK 25, you can put statements before `super(...)`, as long as they don't use the object that's being built <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.8.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.8.7">[3]</abbr></a> <a href="https://openjdk.org/jeps/513" target="_blank" rel="noopener noreferrer"><abbr title="JEP 513: Flexible Constructor Bodies (JDK 25)">[15]</abbr></a>. Later in this section, you'll see why that matters.

`new Dog("Rex")` creates **one** object, with room for the fields declared in `Animal` and the ones declared in `Dog` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 12.5">[17]</abbr></a>. Java builds it from the top down. The `Animal` constructor initializes the inherited fields first, and then the `Dog` constructor finishes the job.

What if you don't write `super(...)` at all? Then javac inserts `super();` as the first statement, which calls the superclass's constructor with no arguments <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.8.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.8.7">[3]</abbr></a>. You can see the order when each constructor prints something:

```java run
import static java.lang.IO.println;

class Animal {
    Animal() { println("1. Animal's constructor"); }
}

class Dog extends Animal {
    Dog() { println("2. Dog's constructor"); }
}

public class Main {
    public static void main(String[] args) {
        new Dog();
    }
}
```

**Output:**
```
1. Animal's constructor
2. Dog's constructor
```

`Dog()` never mentions `Animal`, yet the `Animal` constructor ran first, because the inserted `super();` called it.

**See it in action.** That inserted call works only if the superclass has a no-argument constructor. `Animal` below has only `Animal(String name)`, so the inserted `super();` has nothing to call:

```java run
import static java.lang.IO.println;

class Animal {
    String name;
    Animal(String name) { this.name = name; }
}

class Dog extends Animal {
    Dog(String name) { }
}

public class Main {
    public static void main(String[] args) {
        println(new Dog("Rex").name);
    }
}
```

**Compiler error:**
```
Main.java:9: error: constructor Animal in class Animal cannot be applied to given types;
    Dog(String name) { }
                     ^
  required: String
  found:    no arguments
  reason: actual and formal argument lists differ in length
```

The caret points at the body of the `Dog` constructor, which is where the invisible `super();` sits. The fix is the `super(name);` from the first example. Note that you don't inherit constructors either: `Dog` gets no `Dog(String)` unless it declares one itself <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.2">[2]</abbr></a>.

**Watch out: a superclass constructor calls an overridden method.** The `Animal` constructor calls `describe()`, and `Dog` overrides it. The call runs the `Dog` version, before the `Dog` constructor has set `name`:

```java run
import static java.lang.IO.println;

class Animal {
    Animal() {
        describe();
    }

    void describe() { println("an animal"); }
}

class Dog extends Animal {
    private final String name;

    Dog(String name) {
        super();
        this.name = name;
    }

    @Override
    void describe() { println("a dog named " + name); }
}

public class Main {
    public static void main(String[] args) {
        new Dog("Rex");
    }
}
```

**Output:**
```
a dog named null
```

The field was still `null`, its default value, even though it's `final` and the constructor sets it. Java builds the object from the top down. So `Animal()` ran, and called `describe()`, before the line `this.name = name;`.

Since JDK 25, a constructor may assign its *own* fields before it calls `super(...)` <a href="https://openjdk.org/jeps/513" target="_blank" rel="noopener noreferrer"><abbr title="JEP 513: Flexible Constructor Bodies (JDK 25)">[15]</abbr></a>. If you move the assignment up, the field is ready by the time the superclass needs it:

```java run
import static java.lang.IO.println;

class Animal {
    Animal() {
        describe();
    }

    void describe() { println("an animal"); }
}

class Dog extends Animal {
    private final String name;

    Dog(String name) {
        this.name = name;
        super();
    }

    @Override
    void describe() { println("a dog named " + name); }
}

public class Main {
    public static void main(String[] args) {
        new Dog("Rex");
    }
}
```

**Output:**
```
a dog named Rex
```

The code before `super(...)` can assign fields, check arguments and compute values. It can't *read* a field or call an instance method of the object, because the object isn't ready yet. If it tries, javac rejects it with `cannot reference … before supertype constructor has been called`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Don't call an overridable method from a constructor, because the subclass version runs before the subclass is set up. If you can't avoid it, assign the fields that the method needs *before* `super(...)` (JDK 25+).

</div>

**Watch out: a `private` field is not inherited.** A subclass doesn't inherit `private` members <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.2">[2]</abbr></a>. The field still exists inside a `Dog` object, but the code of `Dog` can't refer to it by name:

```java run
import static java.lang.IO.println;

class Animal {
    private String secret = "hidden";
}

class Dog extends Animal {
    String reveal() { return secret; }
}

public class Main {
    public static void main(String[] args) {
        println(new Dog().reveal());
    }
}
```

**Compiler error:**
```
Main.java:8: error: secret has private access in Animal
    String reveal() { return secret; }
                             ^
1 error
```

To fix it, give the superclass a method that returns the value. Or mark the field `protected`, so that subclasses can see it ([access levels](/synapse/programming-languages/java/classes-and-objects/encapsulation-and-access-modifiers)).

**Watch out: inheriting only to reuse code.** Before you inherit, test whether the "is-a" relationship is true. A `Dog` *is an* `Animal`.

But the JDK's own `java.util.Stack` fails this test: it `extends Vector`, which is a growable list <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Stack.html" target="_blank" rel="noopener noreferrer"><abbr title="java.util.Stack, Java SE 25 API">[14]</abbr></a>. So a `Stack` gets every list method too. One of them inserts at any position, which breaks "last in, first out":

```java run
import java.util.Stack;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Stack<String> stack = new Stack<>();
        stack.push("first");
        stack.push("second");
        stack.add(0, "sneaked in");
        println(stack);
        println(stack.pop());
        println(stack.get(0));
    }
}
```

**Output:**
```
[sneaked in, first, second]
second
sneaked in
```

`add(0, …)` put an element *under* the stack, and `get(0)` read the bottom. A real stack should allow neither.

In fact, the API page of `Stack` itself recommends the `Deque` interface instead <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Stack.html" target="_blank" rel="noopener noreferrer"><abbr title="java.util.Stack, Java SE 25 API">[14]</abbr></a>. A stack *has* a list, but it isn't one. When you hold the list in a `private` field, that's called **composition**, and you expose only the operations that you choose to write.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `extends` only when the subclass truly "is a" special case of the superclass. Call `super(...)` to initialize the inherited state.

- The cost of inheritance is that it ties the two classes together. The subclass depends on how the superclass works inside, and inherits everything that it exposes.
- The payoff is real specialization, plus the polymorphism that comes with it.
- So use inheritance for "is-a", and prefer composition ("has-a") everywhere else.

</div>

---

## 2. Overriding and `super`

A subclass **overrides** an inherited method by declaring it again with the same signature. For objects of that subclass, its version replaces the superclass's version. When you need both, `super.method()` still reaches the superclass's version.

```java run
import static java.lang.IO.println;

class Animal {
    String speak() { return "..."; }
}

class Dog extends Animal {
    @Override
    String speak() { return "Woof"; }
    String both() { return super.speak() + " / " + speak(); }
}

public class Main {
    public static void main(String[] args) {
        Dog d = new Dog();
        println(d.speak());
        println(d.both());
    }
}
```

**Output:**
```
Woof
... / Woof
```

**Analysis.**

- `Dog.speak()` overrode `Animal.speak()`, so `d.speak()` is `"Woof"`.
- Inside `both()`, `super.speak()` called the `Animal` version (`"..."`), while a plain `speak()` called the `Dog` version (`"Woof"`). Together, they give `"... / Woof"`.

`super` gets you back to the parent's behavior. You'll often use it to *extend* that behavior: "do what the parent does, plus this."

An override must have the same **signature** as the inherited method: the same name and the same parameter types <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.4.2">[4]</abbr></a>. The `@Override` annotation asks the compiler to check that for you. If the method doesn't override anything, that's an error <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.6.4.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 9.6.4.4">[5]</abbr></a>. That way, you catch typos and wrong signatures.

**See it in action.** If you misspell the method name (or get the parameters wrong), you've written a *new* method, not an override. `@Override` turns that silent mistake into a compile error:

```java run
class Animal { String speak() { return "..."; } }

class Dog extends Animal {
    @Override
    String speakk() { return "Woof"; }
}

public class Main {
    public static void main(String[] args) { }
}
```

**Compiler error:**
```
Main.java:4: error: method does not override or implement a method from a supertype
    @Override
    ^
```

`speakk` (note the typo) overrides nothing, so `@Override` reports it. Without the annotation, this would compile as a brand-new method that nobody ever calls. `speak()` would quietly keep the parent's behavior.

**Watch out: an override that narrows access.** An override must give at least as much access as the method that it replaces <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.8.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.4.8.3">[6]</abbr></a>. `Object.toString()` is `public`. If you leave `public` off, the name and parameters still match, but the compiler rejects the override:

```java run
import static java.lang.IO.println;

class Animal {
    @Override
    String toString() { return "an animal"; }
}

public class Main {
    public static void main(String[] args) {
        println(new Animal());
    }
}
```

**Compiler error:**
```
Main.java:5: error: toString() in Animal cannot override toString() in Object
    String toString() { return "an animal"; }
           ^
  attempting to assign weaker access privileges; was public
1 error
```

The fix is to declare it `public String toString()`, as [Section 5](#5-final-and-the-object-methods) does. The return type can differ in one way: an override may return a *subtype* of the original's return type <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.8.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.4.8.3">[6]</abbr></a>.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Always mark overrides with `@Override`, and use `super.method()` when you need to build on the parent's behavior.

The cost is a single annotation. The payoff is that a mistake in the name or the parameters becomes a compile error that you can fix right away. Without the annotation, the "override" would silently do nothing.

</div>

---

## 3. Dynamic dispatch: polymorphism

The *declared* type of a variable can be a superclass, while the object that it points to is a subclass. That's what makes polymorphism work.

- When you assign a `Dog` to an `Animal` variable, that's called an **upcast**. You don't need to write a cast, because every `Dog` is an `Animal`.
- When you call an overridden method, Java runs the version for the object's **actual type at run time**, not the declared type. This is **dynamic dispatch**.

```java run viz=array:animals
import static java.lang.IO.println;

class Animal {
    String name;
    Animal(String name) { this.name = name; }
    String speak() { return "..."; }
}
class Dog extends Animal {
    Dog(String name) { super(name); }
    @Override String speak() { return "Woof"; }
}
class Cat extends Animal {
    Cat(String name) { super(name); }
    @Override String speak() { return "Meow"; }
}

public class Main {
    public static void main(String[] args) {
        Animal[] animals = { new Dog("Rex"), new Cat("Felix"), new Animal("Thing") };
        for (Animal a : animals) {
            println(a.name + ": " + a.speak());
        }
    }
}
```

**Output:**
```
Rex: Woof
Felix: Meow
Thing: ...
```

**Analysis.** We declared every element as an `Animal`, yet each `a.speak()` ran the *object's* own version: `Woof` for the `Dog`, `Meow` for the `Cat`, and `...` for the `Animal`. The loop is written against `Animal`, and knows nothing about `Dog` or `Cat`, yet it runs their specialized behavior.

That's polymorphism. There's one method to call (`speak()` on `Animal`) and many implementations, and the actual type chooses between them at run time.

Here's how it works. Every call involves two types, and each one decides one thing:

- The **declared** type decides, at compile time, which methods you can call at all.
- For an instance method, the **object's class** decides, at run time, which override runs <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.12.4.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.12.4.4">[7]</abbr></a>.

That's why the loop's `Animal` reference can run `Dog.speak()`. But the first rule can catch you out. You can't reach the extra method of `Dog` through an `Animal` variable, even when the object is a `Dog`:

```java run
import static java.lang.IO.println;

class Animal {
    String speak() { return "..."; }
}

class Dog extends Animal {
    @Override String speak() { return "Woof"; }
    String fetch() { return "fetches the ball"; }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        println(a.speak());
        println(a.fetch());
    }
}
```

**Compiler error:**
```
Main.java:16: error: cannot find symbol
        println(a.fetch());
                 ^
  symbol:   method fetch()
  location: variable a of type Animal
1 error
```

The compiler looked for `fetch()` in `Animal`, the declared type, and didn't find it. [Section 4](#4-reference-casting-instanceof-and-classcastexception) shows you how to reach it.

**See it in action.** The dynamic rule applies to **methods**, not **fields**. When you read a field, Java uses the *declared* type, at compile time:

```java run
import static java.lang.IO.println;

class Animal { String kind = "animal"; String speak() { return "generic"; } }
class Dog extends Animal { String kind = "dog"; @Override String speak() { return "Woof"; } }

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        println(a.speak());
        println(a.kind);
    }
}
```

**Output:**
```
Woof
animal
```

`a.speak()` dispatched to `Dog` at run time (`"Woof"`), but `a.kind` read the field from `Animal` (`"animal"`). Java uses only the declared type to pick the field, never the object's class <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.11.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.11.1">[8]</abbr></a>.

The `kind` in `Dog` **hides** the one in `Animal`, and both fields exist side by side in the object. Don't hide a field like this, because it causes exactly this confusion. Override *methods*, but don't hide fields.

**Watch out: a `static` method does not dispatch.** A `static` method belongs to the class, not to an object. So if a subclass has a `static` method with the same signature, it **hides** the parent's method instead of overriding it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.8.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.4.8.2">[9]</abbr></a>. As with a field, the declared type picks it:

```java run
import static java.lang.IO.println;

class Animal {
    static String kind() { return "animal"; }
    String speak() { return "..."; }
}

class Dog extends Animal {
    static String kind() { return "dog"; }
    @Override String speak() { return "Woof"; }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        println(a.speak());
        println(a.kind());
    }
}
```

**Output:**
```
Woof
animal
```

`a.kind()` compiled, but it ran `Animal.kind()`. Call a `static` method through its class name instead (`Dog.kind()`), so that the code says exactly what it does.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Write your code against the general type (the supertype), and let overridden *methods* dispatch to the right behavior. That way, you can add new subclasses without changing the code.

- The cost is that fields and `static` methods don't follow the same rule. Java picks them by the declared type, so never rely on "overriding" them.
- The payoff is code that works with subclasses that somebody writes long afterwards, as long as they override the methods that it calls.

</div>

---

## 4. Reference casting: `instanceof` and `ClassCastException`

You met casts on numbers in [Numbers & Arithmetic](/synapse/programming-languages/java/first-steps/numbers-and-arithmetic), and `instanceof` paired with a cast in [equals & hashCode](/synapse/programming-languages/java/core-libraries/equals-and-hashcode). On references, a cast changes only the **declared** type. It never changes the object itself.

- An **upcast** (`Dog` to `Animal`) is always safe, so it happens automatically.
- A **downcast** (`Animal` to `Dog`) needs the cast syntax, `(Dog) a`. With it, you promise that the object is a `Dog`, and the JVM checks that promise at run time <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.6" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 5.1.6">[10]</abbr></a>.
- `a instanceof Dog` asks the same question without the risk. It's `true` when you could cast the object to `Dog`, and `false` for `null` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.20.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.20.2">[12]</abbr></a>.

```mermaid
flowchart LR
  C["(Dog) a"] --> Q1{"compile time:<br/>could an Animal<br/>be a Dog?"}
  Q1 -->|"no (unrelated types)"| E1["compiler error:<br/>incompatible types"]
  Q1 -->|yes| Q2{"run time:<br/>is the object<br/>a Dog?"}
  Q2 -->|yes| OK["the cast succeeds"]
  Q2 -->|no| E2["ClassCastException"]
```

If you guard the downcast with `instanceof`, you can call `fetch()` again:

```java run
import static java.lang.IO.println;

class Animal {
    String speak() { return "..."; }
}

class Dog extends Animal {
    @Override String speak() { return "Woof"; }
    String fetch() { return "fetches the ball"; }
}

class Cat extends Animal {
    @Override String speak() { return "Meow"; }
}

public class Main {
    public static void main(String[] args) {
        Animal[] animals = { new Dog(), new Cat() };
        for (Animal a : animals) {
            if (a instanceof Dog) {
                Dog d = (Dog) a;
                println(a.speak() + ", then " + d.fetch());
            } else {
                println(a.speak() + ", and no fetch");
            }
        }
    }
}
```

**Output:**
```
Woof, then fetches the ball
Meow, and no fetch
```

**Analysis.** The `Dog` passed the `instanceof` test, so the cast was safe. `d.fetch()` compiled because we declared `d` as a `Dog`. The `Cat` failed the test, so the code never tried the cast. `a.speak()` dispatched as usual, because only `fetch()` needs the cast.

Java checks a downcast twice:

- First, the compiler rejects any cast between two types that no object could belong to at once.
- Then the JVM checks the object's class at the moment of the cast. If the object isn't a `Dog` (or a subclass of `Dog`), the cast throws a `ClassCastException` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.16" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.16">[11]</abbr></a>.

**See it in action.** This cast compiles, because an `Animal` *could* be a `Dog`. But this one is a `Cat`:

```java run
import static java.lang.IO.println;

class Animal { }
class Dog extends Animal { }
class Cat extends Animal { }

public class Main {
    public static void main(String[] args) {
        Animal a = new Cat();
        println("about to cast");
        Dog d = (Dog) a;
        println("never printed");
    }
}
```

**Output** *(prints `about to cast`, then a thrown exception):*
```
about to cast
Exception in thread "main" java.lang.ClassCastException: class Cat cannot be cast to class Dog (Cat and Dog are in unnamed module of loader 'app')
```

The message names both classes: the object's actual class (`Cat`), and the class that we tried to cast it to (`Dog`). It fails at run time, on line 11. In a real program, that can be far from the line that put a `Cat` into `a`.

**Watch out: a cast between unrelated types.** A `Dog` can never be a `String`. Both are classes, and neither one extends the other, so the compiler refuses the cast completely:

```java run
class Animal { }
class Dog extends Animal { }

public class Main {
    public static void main(String[] args) {
        Dog d = new Dog();
        String s = (String) d;
    }
}
```

**Compiler error:**
```
Main.java:7: error: incompatible types: Dog cannot be converted to String
        String s = (String) d;
                            ^
1 error
```

A cast can't turn an object into an object of a different class. If you want text from a `Dog`, call a method that builds it, such as `toString()`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Before a downcast, test with `instanceof`, or know the object's class for certain. Better still, avoid the downcast. Move the behavior into an overridden method, and let dispatch pick it.

- The cost of a downcast is a check at run time, which can fail far away from the bug that caused it.
- `instanceof` turns that failure into an ordinary `if`.
- [Sealed Classes & Pattern Matching](/synapse/programming-languages/java/robust-oop/sealed-classes-and-pattern-matching) combines the test and the cast into one step: `a instanceof Dog d`.

</div>

---

## 5. `final` and the `Object` methods

If you put `final` on a method, no subclass can override it, so no subclass can change that behavior.

Every class other than `Object` has a superclass. If you don't write `extends`, that superclass is `Object` itself <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.1.4">[1]</abbr></a>. So every object already has methods like `toString`, `equals` and `hashCode`, and you override them to give them meaning.

```java run
import static java.lang.IO.println;

class Animal {
    String name;
    Animal(String name) { this.name = name; }
    @Override
    public String toString() { return "Animal(" + name + ")"; }
    final String species() { return "unknown"; }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Animal("Rex");
        println(a);
        println(a.species());
    }
}
```

**Output:**
```
Animal(Rex)
unknown
```

**Analysis.**

- `println(a)` called the overridden `toString()`, which gave `Animal(Rex)`.
- The default from `Object` would have printed the class name, an `@`, and the hash code in hexadecimal <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" target="_blank" rel="noopener noreferrer"><abbr title="java.lang.Object, Java SE 25 API">[13]</abbr></a>, something like `Animal@1b6d3586`.
- `species()` is `final`. You can call it, but you can't override it.

You override `toString`/`equals`/`hashCode` to give your types readable printing and correct [value equality](/synapse/programming-languages/java/core-libraries/equals-and-hashcode). You inherit these methods from `Object` whether you ask for them or not.

`Object` is at the top of every class hierarchy, so you can always override its methods. A `final` method is different. You can't override it or hide it, and the compiler rejects any attempt <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.3.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.4.3.3">[16]</abbr></a>. So its behavior is fixed for the whole hierarchy.

**See it in action.** If you try to override a `final` method, the code won't compile:

```java run
class Animal { final String species() { return "unknown"; } }
class Dog extends Animal { @Override String species() { return "dog"; } }

public class Main {
    public static void main(String[] args) { }
}
```

**Compiler error:**
```
Main.java:2: error: species() in Dog cannot override species() in Animal
class Dog extends Animal { @Override String species() { return "dog"; } }
                                            ^
```

`Animal.species()` is `final`, so `Dog` can't override it. The next line of javac's message gives the reason: `overridden method is final`.

**Watch out: extending a `final` class.** If you put `final` on a *class*, it can't have any subclasses at all <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.1.4">[1]</abbr></a>. `String` is one such `final` class:

```java run
class Shout extends String { }

public class Main {
    public static void main(String[] args) { }
}
```

**Compiler error:**
```
Main.java:1: error: cannot inherit from final String
class Shout extends String { }
                    ^
1 error
```

To add behavior to text, write a class that *has* a `String` field (composition), or write a `static` helper method.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Override `toString` to give your objects meaning when you print them, and override `equals`/`hashCode` for value types. Mark a method `final` when subclasses must not change its behavior, for example to guarantee security or an invariant.

- The cost of `final` is lost flexibility, because no subclass can specialize that method.
- The payoff is behavior that you can rely on across the whole hierarchy.

</div>

---

## 6. Mental-model summary

| Principle | Consequence |
|---|---|
| A subclass `extends` a superclass and `super(...)`-initializes it | It inherits fields/methods; use inheritance only for a true "is-a" |
| With no `super(...)`, javac inserts `super();` | The superclass constructor runs first; with no no-argument constructor, it does not compile |
| Statements before `super(...)` may set fields but not use the object (JDK 25) | Assign the fields an overridden method needs before `super(...)`, or the superclass sees their defaults |
| `private` members and constructors are not inherited | A subclass can't use a `private` field by name; add a method to the superclass, or make the field `protected` |
| Overriding redeclares an inherited method; `super.m()` reaches the parent | Annotate with `@Override` so a typo'd "override" is a compile error; never narrow the access |
| The declared type decides which methods compile; the object's class decides which override runs | `a.fetch()` does not compile on an `Animal` variable, even when the object is a `Dog` |
| Fields and `static` methods bind to the *declared* type | `a.kind` and `a.kind()` use `Animal`'s — they hide, they don't override |
| A downcast is checked at run time | A wrong one throws `ClassCastException`; test with `instanceof` first |
| `final` forbids overriding (on a method) and subclassing (on a class); every class extends `Object` | Override `toString`/`equals` for meaning |

## 7. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `constructor Animal in class Animal cannot be applied to given types`, at a subclass constructor | no `super(...)`, so javac inserted `super();`, and the superclass has no no-argument constructor | call `super(...)` with the arguments, as the first statement |
| `secret has private access in Animal`, in subclass code | `private` members are not inherited | add a method to the superclass, or make the field `protected` |
| An "override" is ignored; the parent method still runs | a typo or different parameter types made it a new method | add `@Override`, and the compiler catches it |
| `method does not override or implement a method from a supertype` | `@Override` on a method that overrides nothing | fix the name and the parameter types |
| `attempting to assign weaker access privileges; was public` | the override has narrower access, such as `toString()` without `public` | give it the same access or wider |
| `cannot find symbol … location: variable a of type Animal` | the method exists only in the subclass; the declared type decides what compiles | test `instanceof`, then downcast; or declare the method in the superclass |
| `ClassCastException: class Cat cannot be cast to class Dog` | a downcast to a class the object is not | test with `instanceof` before the cast |
| `incompatible types: Dog cannot be converted to String`, on a cast | the types are unrelated, so no object could be both | call a method that converts, such as `toString()` |
| A field read through a superclass variable gives the parent's value | fields are not polymorphic; the subclass field hides the parent's | override methods; don't redeclare fields |
| A `static` method call runs the superclass version | `static` methods hide; they do not override | call it through the class name |
| `cannot override …` then `overridden method is final` | the superclass method is `final` | leave it; the design forbids the change |
| `cannot inherit from final String` | the class is `final` | use composition: a field of that type |
| `println(obj)` prints `ClassName@1b6d3586` | the default `Object.toString` | override `public String toString()` |
| The class exposes methods that break its rules (`Stack.add(0, …)`) | "is-a" was not true; it inherited a whole list API | prefer composition: a `private` field |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "What happens?", "input": "class Animal {\n    Animal(String n) { }\n}\n\nclass Dog extends Animal {\n    Dog() { }\n}", "lang": "java", "options": ["It compiles, and new Dog() skips Animal's constructor", "It does not compile: the implicit super() finds no Animal()", "It compiles, then fails at run time"], "answer": "It does not compile: the implicit super() finds no Animal()"}
```

```quiz
{"prompt": "What do a.speak() and a.kind give?", "input": "class Animal {\n    String kind = \"animal\";\n    String speak() { return \"...\"; }\n}\n\nclass Dog extends Animal {\n    String kind = \"dog\";\n    @Override String speak() { return \"Woof\"; }\n}\n\nAnimal a = new Dog();", "lang": "java", "options": ["Woof and dog", "... and animal", "Woof and animal"], "answer": "Woof and animal"}
```

```quiz
{"prompt": "Dog and Cat both extend Animal. What happens?", "input": "Animal a = new Cat();\nDog d = (Dog) a;", "lang": "java", "options": ["It does not compile", "It compiles, then throws ClassCastException at run time", "It compiles, and d is null"], "answer": "It compiles, then throws ClassCastException at run time"}
```

```quiz
{"prompt": "A class declares this method, with no access modifier. What does javac say?", "input": "@Override\nString toString() { … }", "lang": "java", "options": ["attempting to assign weaker access privileges; was public", "method does not override or implement a method from a supertype", "It compiles"], "answer": "attempting to assign weaker access privileges; was public"}
```

```quiz
{"prompt": "You need a Stack with push and pop only, backed by a list. Which design passes the is-a test?", "options": ["class Stack extends ArrayList", "class Stack with a private List field", "class Stack extends Object and makes the list public"], "answer": "class Stack with a private List field"}
```

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 8.1.4 "Superclasses and Subclasses" (the default direct superclass is `Object`; a `final` class may not be named in `extends`) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.4" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.4</a>
2. *The Java Language Specification, Java SE 25*, Section 8.2 "Class Members" ("Members of a class that are declared private are not inherited"; constructors are not members) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.2</a>
3. *The Java Language Specification, Java SE 25*, Section 8.8.7 "Constructor Body" (the implicit `super();`; the prologue and the early construction context) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.8.7" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.8.7</a>
4. *The Java Language Specification, Java SE 25*, Section 8.4.2 "Method Signature" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.2</a>
5. *The Java Language Specification, Java SE 25*, Section 9.6.4.4 "`@Override`" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.6.4.4" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.6.4.4</a>
6. *The Java Language Specification, Java SE 25*, Section 8.4.8.3 "Requirements in Overriding and Hiding" (return-type-substitutable; "at least as much access") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.8.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.8.3</a>
7. *The Java Language Specification, Java SE 25*, Section 15.12.4.4 "Locate Method to Invoke" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.12.4.4" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.12.4.4</a>
8. *The Java Language Specification, Java SE 25*, Section 15.11.1 "Field Access Using a Primary" ("only the type of the Primary expression … is used in determining which field to use") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.11.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.11.1</a>
9. *The Java Language Specification, Java SE 25*, Section 8.4.8.2 "Hiding (by Class Methods)" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.8.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.8.2</a>
10. *The Java Language Specification, Java SE 25*, Section 5.1.6 "Narrowing Reference Conversion" (may require a test at run time) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.6" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.6</a>
11. *The Java Language Specification, Java SE 25*, Section 15.16 "Cast Expressions" (`ClassCastException` "if a cast is found to be impermissible at run time") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.16" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.16</a>
12. *The Java Language Specification, Java SE 25*, Section 15.20.2 "The `instanceof` Operator" (the null reference gives `false`) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.20.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.20.2</a>
13. `java.lang.Object`, Java SE 25 API (`toString`: `getClass().getName() + '@' + Integer.toHexString(hashCode())`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html</a>
14. `java.util.Stack`, Java SE 25 API (`extends Vector`; `Deque` "should be used in preference to this class") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Stack.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Stack.html</a>
15. JEP 513: Flexible Constructor Bodies (JDK 25) — <a href="https://openjdk.org/jeps/513" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/513</a>
16. *The Java Language Specification, Java SE 25*, Section 8.4.3.3 "`final` Methods" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.3.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.3.3</a>
17. *The Java Language Specification, Java SE 25*, Section 12.5 "Creation of New Class Instances" (room for "all the instance variables that may be hidden") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.5" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.5</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Add a `Bird extends Animal` that overrides `speak()` to return `"Tweet"`. Put a `Dog`, a `Cat` and a `Bird` in an `Animal[]`. Then predict the three lines that print when you call `speak()` on each one.
2. Predict what `a.speak()` and `a.kind` print for `Animal a = new Dog();`, given the [Section 3](#3-dynamic-dispatch-polymorphism) hidden field.
3. Predict what the compiler does when a subclass overrides a `final` method. Then explain why Java picks fields and methods in different ways.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. `Bird` in an `Animal[]`**

It prints `Woof`, `Meow`, `Tweet`. Each call runs the override from the object's own class, even though the array's type is `Animal`. That's dynamic dispatch.

```java run
import static java.lang.IO.println;

class Animal {
    String speak() { return "..."; }
}
class Dog extends Animal {
    @Override String speak() { return "Woof"; }
}
class Cat extends Animal {
    @Override String speak() { return "Meow"; }
}
class Bird extends Animal {
    @Override String speak() { return "Tweet"; }
}

public class Main {
    public static void main(String[] args) {
        Animal[] animals = { new Dog(), new Cat(), new Bird() };
        for (Animal a : animals) {
            println(a.speak());
        }
    }
}
```

**Output:**
```
Woof
Meow
Tweet
```

**2. `a.speak()` and `a.kind` for `Animal a = new Dog();`**

| Access | Prints | Chosen by |
|---|---|---|
| `a.speak()` | `Woof` | the **object's** class (`Dog`), at run time |
| `a.kind` | `animal` | the **declared** type (`Animal`), at compile time |

The `kind` field in `Dog` doesn't override the one in `Animal`. It **hides** it, and both fields exist in the object.

```java run
import static java.lang.IO.println;

class Animal {
    String kind = "animal";
    String speak() { return "..."; }
}
class Dog extends Animal {
    String kind = "dog";
    @Override String speak() { return "Woof"; }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        println(a.speak());
        println(a.kind);
    }
}
```

**Output:**
```
Woof
animal
```

**3. Overriding a `final` method**

It doesn't compile, because `final` means that no subclass can override the method. To see javac reject it, delete the first `//` on the marked line:

```java run
import static java.lang.IO.println;

class Animal {
    final String species() { return "unknown"; }
}
class Dog extends Animal {
    // String species() { return "dog"; }   // ✗ javac: species() in Dog cannot override species() in Animal
}

public class Main {
    public static void main(String[] args) {
        println(new Dog().species());
    }
}
```

**Output:**
```
unknown
```

**Why fields and methods differ.** The object's class picks the method, at run time. The declared type picks the field, at compile time. So only methods are polymorphic.

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
