---
title: Abstract Classes & Interfaces
summary: An abstract class is a partial type. It can hold fields, constructors and concrete methods next to abstract methods with no body, and you can't instantiate it, so subclasses must fill in the blanks. An interface is a contract that a class implements. Default methods give it concrete behavior, private methods share code between them, and static methods belong to the interface alone. A class extends one class but implements many interfaces, so interfaces give multiple inheritance of type. A clash between two defaults is a compile error you resolve with X.super.m(). Every rule is shown with verified output.
prereqs: []
---

# Abstract Classes & Interfaces — Contracts and Partial Types

With [inheritance](/synapse/programming-languages/java/robust-oop/inheritance-and-polymorphism), a subclass specializes a concrete superclass (an ordinary class that you can create objects of). Java has two more tools. Both let you say what behavior a type *must* provide, without saying how:

- An **abstract class** is a partial implementation. It can declare **abstract methods** (signatures with no body), and you can't create an object of it. So every concrete subclass has to supply the missing pieces.
- An **interface** is a **contract**: a set of methods that any class can `implement`, with no instance fields.

There's one difference that matters most: a class `extends` exactly **one** class, but it `implements` as **many** interfaces as it likes. So interfaces give Java multiple inheritance of *type* (a class can be many things), without multiple inheritance of *state* (fields). That's what makes "[program to the interface](/synapse/programming-languages/java/core-libraries/the-collections-framework)" work.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- An **abstract class** is a partial type. Some of its methods have no body, so you can't create an object of it.
- An **interface** is a contract that a class `implements`, with no instance fields.
- A class `extends` **one** class but `implements` **many** interfaces.
- So interfaces give multiple inheritance of *type*, never of *state*.

</div>

Every output below came from compiling and running the code on Java 25.

**You'll be able to:** write an abstract class with a field, a constructor and a concrete method, and predict the error you get when it's instantiated or when a subclass skips an abstract method; write an interface whose `default` methods share a `private` helper, and call its `static` method through the interface's name; predict from its access level whether an implementing method compiles; resolve a clash between two inherited `default` methods with `X.super.m()`; choose between an abstract class and an interface for a design.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [Abstract classes](#1-abstract-classes)
2. [Interfaces](#2-interfaces)
3. [`default` methods](#3-default-methods)
4. [`static` and `private` interface methods](#4-static-and-private-interface-methods)
5. [One class, many interfaces](#5-one-class-many-interfaces)
6. [Mental-model summary](#6-mental-model-summary)
7. [Gotcha checklist](#7-gotcha-checklist)
8. [Check yourself](#-check-yourself)
9. [Sources](#-sources)

---

## 1. Abstract classes

An `abstract` class can declare `abstract` methods, which are signatures with no body <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.3.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.4.3.1">[2]</abbr></a>. Each one says, "every subclass must provide this." The class has unfinished methods, so you can't create an object of it. You can create objects only of its concrete subclasses.

```java run viz=array:shapes
abstract class Shape {
    abstract double area();
}

class Circle extends Shape {
    double radius;
    Circle(double radius) { this.radius = radius; }
    @Override double area() { return Math.PI * radius * radius; }
}

class Square extends Shape {
    double side;
    Square(double side) { this.side = side; }
    @Override double area() { return side * side; }
}

public class Main {
    public static void main(String[] args) {
        Shape[] shapes = { new Circle(2.0), new Square(3.0) };
        for (Shape s : shapes) {
            System.out.printf("%.2f%n", s.area());
        }
    }
}
```

**Output:**
```
12.57
9.00
```

**Analysis.** `Shape` declares `area()` with no body. It knows that every shape *has* an area, but not how to compute it. `Circle` and `Square` each supply their own version, and the loop calls the right one through dynamic dispatch (`12.57`, `9.00`). `Shape` provides the common type and the contract, and the subclasses provide the details.

Remember that an abstract class is still a class. It can hold fields, constructors and ordinary methods next to its abstract ones. Its constructor runs whenever you create an object of a subclass <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.1.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.1.1.1">[1]</abbr></a>. Below, the concrete `describe()` calls the abstract `area()`, which dispatches to the subclass:

```java run
import static java.lang.IO.println;

abstract class Shape {
    private final String name;
    Shape(String name) { this.name = name; }
    abstract double area();
    String describe() { return String.format("%s with area %.2f", name, area()); }
}

class Circle extends Shape {
    double radius;
    Circle(double radius) { super("circle"); this.radius = radius; }
    @Override double area() { return Math.PI * radius * radius; }
}

class Square extends Shape {
    double side;
    Square(double side) { super("square"); this.side = side; }
    @Override double area() { return side * side; }
}

public class Main {
    public static void main(String[] args) {
        println(new Circle(2.0).describe());
        println(new Square(3.0).describe());
    }
}
```

**Output:**
```
circle with area 12.57
square with area 9.00
```

`Shape` holds the shared state (`name`) and the shared sentence (`describe()`). Each subclass writes only the part that differs: `area()`.

An abstract method has no implementation. So an object of the abstract class would have a "hole" in it: a method with nothing to run. That's why the compiler doesn't let you create one <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.1.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.1.1.1">[1]</abbr></a>. It also requires every concrete subclass to override all the abstract methods that it inherits.

**See it in action.** If you try to create an object of the abstract class directly, the code won't compile:

```java run
abstract class Shape { abstract double area(); }

public class Main {
    public static void main(String[] args) {
        Shape s = new Shape();
    }
}
```

**Compiler error:**
```
Main.java:5: error: Shape is abstract; cannot be instantiated
        Shape s = new Shape();
                  ^
```

The compiler rejects `new Shape()`. `Shape.area()` has no body, so there's no complete object to make. You can hold a `Shape` reference (which points to a `Circle` or a `Square`), but you can't create a bare `Shape`.

**Watch out: a subclass that forgets the abstract method.** A class that isn't `abstract` can't have an abstract method, whether it declares the method or inherits it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.1.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.1.1.1">[1]</abbr></a>. Here, `Triangle` inherits `area()` without a body:

```java run
abstract class Shape { abstract double area(); }

class Triangle extends Shape {
    double base, height;
}

public class Main {
    public static void main(String[] args) { }
}
```

**Compiler error:**
```
Main.java:3: error: Triangle is not abstract and does not override abstract method area() in Shape
class Triangle extends Shape {
^
1 error
```

The message points at both fixes: override `area()`, or declare `Triangle` `abstract` too. You'll see a similar message if you write `abstract double area();` inside a class that you forgot to mark `abstract`. In that case, oddly, javac says that the class doesn't override its own method.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use an abstract class when subtypes share a common type *and* some implementation or state, but a key operation (like `area()`) must differ for each subtype.

- The cost is that a class can extend only one abstract class (single inheritance).
- The payoff is shared code plus an enforced contract. The compiler guarantees that no subclass forgets to implement the abstract methods.

</div>

---

## 2. Interfaces

An **interface** is a contract: a set of method signatures, with no instance fields to inherit. A class `implements` an interface when it provides all of its methods. You can then write code against the interface, and it works with any class that implements it.

```java run
import static java.lang.IO.println;

interface Drawable {
    void draw();
}

class Circle implements Drawable {
    @Override public void draw() { println("drawing a circle"); }
}

public class Main {
    public static void main(String[] args) {
        Drawable d = new Circle();
        d.draw();
    }
}
```

**Output:**
```
drawing a circle
```

**Analysis.** `Drawable` declares `draw()` with no body, and `Circle implements Drawable` supplies it. A `Drawable` reference can point at an object of any class that implements it, and call `draw()`. You used the same "program to the interface" idea with `List`.

- An interface method with no body is `abstract`, even if you don't write that <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 9.4">[3]</abbr></a>.
- An interface method with no access modifier is `public`, even if you don't write that <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 9.4">[3]</abbr></a>. So the method that implements it must be `public` too.

An interface defines a type and a contract of methods. It has no instance fields and no constructor, so you can't create an object of it. You can only implement it. If you declare a field in an interface, that field is always `public static final`, which makes it a constant <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 9.3">[4]</abbr></a>.

A class that declares `implements` promises to provide every abstract method, and the compiler checks that promise.

**See it in action.** If the class leaves out a method from the contract, it won't compile:

```java run
interface Drawable { void draw(); }

class Circle implements Drawable { }

public class Main {
    public static void main(String[] args) { }
}
```

**Compiler error:**
```
Main.java:3: error: Circle is not abstract and does not override abstract method draw() in Drawable
class Circle implements Drawable { }
^
```

`Circle` claims to be `Drawable` but never provides `draw()`, so it's incomplete. You can implement the method, or declare `Circle` itself `abstract`. Either way, the compiler enforces the contract.

**Watch out: an implementation without `public`.** `draw()` in the interface is `public`. If you write the implementation with no modifier, you narrow the access, and an override may not do that <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.8.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.4.8.3">[8]</abbr></a>:

```java run
import static java.lang.IO.println;

interface Drawable { void draw(); }

class Circle implements Drawable {
    @Override void draw() { println("drawing a circle"); }
}

public class Main {
    public static void main(String[] args) {
        new Circle().draw();
    }
}
```

**Compiler error:**
```
Main.java:6: error: draw() in Circle cannot implement draw() in Drawable
    @Override void draw() { println("drawing a circle"); }
                   ^
  attempting to assign weaker access privileges; was public
1 error
```

The interface never wrote `public`, yet `draw()` is `public` anyway. To fix it, add `public` to the implementation.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Define an interface to say *what* a type can do, without saying *how*, and without sharing state. Then write your code against it, so that any class that implements it fits.

- The cost is that a plain interface carries no implementation (until `default` methods, coming up next).
- The payoff is a contract that isn't tied to any class. That's what lets you swap implementations, and it's the basis for [lambdas](/synapse/programming-languages/java/robust-oop/nested-and-anonymous-classes-and-lambdas).

</div>

---

## 3. `default` methods

Since JDK 8, an interface method can have a body, as long as you mark it `default` <a href="https://openjdk.org/jeps/126" target="_blank" rel="noopener noreferrer"><abbr title="JEP 126: Lambda Expressions & Virtual Extension Methods (JDK 8)">[10]</abbr></a>. Classes that implement the interface inherit it for free, and can override it if they like. So an interface can carry real behavior, not only signatures. It's also how you add a method to an interface without breaking every class that already implements it.

```java run
import static java.lang.IO.println;

interface Greeter {
    String name();
    default String greet() { return "Hello, " + name(); }
}

class Person implements Greeter {
    String n;
    Person(String n) { this.n = n; }
    @Override public String name() { return n; }
}

public class Main {
    public static void main(String[] args) {
        Greeter g = new Person("Ada");
        println(g.greet());
    }
}
```

**Output:**
```
Hello, Ada
```

**Analysis.** `Person` implemented only `name()`. It inherited `greet()` from the `default` body in the interface, which called the `Person` version of `name()` (`"Hello, Ada"`). So a `default` method is concrete behavior built on top of the interface's abstract methods. The interface provides the *how*, and the class that implements it provides the *what*.

A `default` method's body lives in the interface, and a class that implements the interface inherits it, unless it overrides it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 9.4">[3]</abbr></a>. The body can call the interface's abstract methods (like `name()`), which dispatch to the implementing class. So the default behavior adapts to each class.

**See it in action.** Defaults are what let interfaces grow. Before JDK 8, if you added a method to a widely used interface, you broke every class that implemented it. Each one suddenly lacked the new method, and no longer compiled.

A `default` method adds the new behavior together with a fallback, so old classes keep compiling. The cost shows up only when a class inherits *two* defaults with the same signature. [Section 5](#5-one-class-many-interfaces) shows that clash, and how to fix it.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use a `default` method for behavior that's optional, or that you can build from the interface's other methods. It's especially useful for extending an existing interface without breaking anything. Keep the core of the interface as abstract signatures.

- The cost is that an interface with many defaults starts to look like an abstract class without state.
- The payoff is an interface that carries useful behavior, and that can grow without breaking the classes that implement it.

</div>

---

## 4. `static` and `private` interface methods

An interface can hold two more types of method with a body <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 9.4">[3]</abbr></a>:

- A **`static` method** (JDK 8) belongs to the interface itself <a href="https://docs.oracle.com/javase/specs/jls/se8/html/jls-9.html#jls-9.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 8 Edition, Section 9.4">[13]</abbr></a>. You call it as `Interface.method()`, without any object. It's a good place for helpers that go with the type.
- A **`private` method** (JDK 9) is a helper for the interface's own method bodies <a href="https://openjdk.org/jeps/213" target="_blank" rel="noopener noreferrer"><abbr title="JEP 213: Milling Project Coin (JDK 9)">[11]</abbr></a>. Two `default` methods can share its code without making it part of the contract.

```java run
import static java.lang.IO.println;

interface Temperature {
    double celsius();

    static double toFahrenheit(double c) { return c * 9 / 5 + 32; }

    default String report() { return label(celsius(), "C"); }
    default String reportF() { return label(toFahrenheit(celsius()), "F"); }

    private String label(double value, String unit) {
        return String.format("%.1f %s", value, unit);
    }
}

class Kettle implements Temperature {
    @Override public double celsius() { return 100; }
}

public class Main {
    public static void main(String[] args) {
        Temperature k = new Kettle();
        println(k.report());
        println(k.reportF());
        println(Temperature.toFahrenheit(37));
    }
}
```

**Output:**
```
100.0 C
212.0 F
98.6
```

**Analysis.**

- `Kettle` wrote only `celsius()`, and inherited `report()` and `reportF()`.
- Both defaults format their text with one `private` helper, `label(...)`.
- `reportF()` calls the `static` `toFahrenheit` by its name alone, because it's inside the interface.
- `main` calls it as `Temperature.toFahrenheit(37)`, with the interface's name and no object.

A class doesn't inherit `private` or `static` methods from its interfaces <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.8" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.4.8">[5]</abbr></a>. Nothing outside the interface can see the `private` helper. The `static` method stays attached to the interface, and you can reach it only through the interface's name.

**See it in action.** If you call the `static` method through an implementing class, javac can't find it:

```java run
import static java.lang.IO.println;

interface Temperature {
    double celsius();
    static double toFahrenheit(double c) { return c * 9 / 5 + 32; }
}

class Kettle implements Temperature {
    @Override public double celsius() { return 100; }
}

public class Main {
    public static void main(String[] args) {
        println(Kettle.toFahrenheit(37));
    }
}
```

**Compiler error:**
```
Main.java:14: error: cannot find symbol
        println(Kettle.toFahrenheit(37));
                      ^
  symbol:   method toFahrenheit(int)
  location: class Kettle
1 error
```

`Kettle` implements `Temperature`, but `toFahrenheit` isn't a member of `Kettle`. If you call it through a `Kettle` variable, as `k.toFahrenheit(37)`, it fails in the same way (`location: variable k of type Kettle`). Note that a `static` method of a *class* is different: a subclass *does* inherit it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.8" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.4.8">[5]</abbr></a>.

**Watch out: calling the `private` helper from outside.**

```java run
import static java.lang.IO.println;

interface Temperature {
    double celsius();
    private String label(double value, String unit) {
        return String.format("%.1f %s", value, unit);
    }
}

class Kettle implements Temperature {
    @Override public double celsius() { return 100; }
}

public class Main {
    public static void main(String[] args) {
        Temperature k = new Kettle();
        println(k.label(100, "C"));
    }
}
```

**Compiler error:**
```
Main.java:17: error: label(double,String) has private access in Temperature
        println(k.label(100, "C"));
                 ^
1 error
```

`label` is a detail of how `Temperature` works inside. Callers get `report()` and `reportF()`, and never see the helper.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Put a helper that belongs with the type in a `static` interface method, and call it by the interface's name. Put code that several `default` methods share in a `private` method.

- The cost is that you can never reach a `static` interface method through a class that implements it, so callers must name the interface.
- The payoff is that the contract stays small. Everyone else sees only the abstract and `default` methods.

</div>

---

## 5. One class, many interfaces

Here's the main difference: a class `extends` **one** class, but `implements` **many** interfaces <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.1.4">[9]</abbr></a>. So a type can *be* several things at once. Interfaces give you multiple inheritance of type, which a single superclass can't.

```java run
import static java.lang.IO.println;

interface Swimmer { default String move() { return "swimming"; } }
interface Flyer { default String fly() { return "flying"; } }

class Duck implements Swimmer, Flyer {
    String describe() { return move() + " and " + fly(); }
}

public class Main {
    public static void main(String[] args) {
        Duck d = new Duck();
        println(d.describe());
    }
}
```

**Output:**
```
swimming and flying
```

```mermaid
classDiagram
  class Swimmer { <<interface>> move() }
  class Flyer { <<interface>> fly() }
  class Duck
  Swimmer <|.. Duck
  Flyer <|.. Duck
```

**Analysis.** `Duck` implements *both* `Swimmer` and `Flyer`, so it inherits `move()` and `fly()`. It's a `Swimmer` and a `Flyer` at the same time, so you can pass a `Duck` to a method that takes either type. The diagram shows the two `implements` arrows (`<|..`). No single superclass could give `Duck` both identities, but interfaces can.

Interfaces carry no instance fields. So when you combine several of them, no question comes up about *state*, such as which constructor sets which field. That's one reason why Java allows many interfaces but only one superclass <a href="https://docs.oracle.com/javase/tutorial/java/IandI/multipleinheritance.html" target="_blank" rel="noopener noreferrer"><abbr title="The Java Tutorials, Multiple Inheritance of State, Implementation, and Type">[12]</abbr></a>.

`default` methods do bring in one form of multiple inheritance of *implementation* <a href="https://docs.oracle.com/javase/tutorial/java/IandI/multipleinheritance.html" target="_blank" rel="noopener noreferrer"><abbr title="The Java Tutorials, Multiple Inheritance of State, Implementation, and Type">[12]</abbr></a>. When two of them collide, the compiler makes you choose.

**See it in action.** If you try to extend two classes, you get a syntax error. A class has one superclass, and there's no way around that:

```java run
class A {}
class B {}
class C extends A, B {}

public class Main {
    public static void main(String[] args) { }
}
```

**Compiler error:**
```
Main.java:3: error: '{' expected
class C extends A, B {}
                 ^
```

`extends A, B` isn't even valid syntax, because a class has at most one superclass. For `C` to be "both," `A` and `B` would need to be interfaces, and `C` would `implement` them.

**Watch out: two defaults with the same signature.** Suppose `Swimmer` and a new `Walker` interface each have a `default` `move()`. A class that implements both now inherits two bodies for one method, and that's a compile-time error <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.8.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.4.8.4">[6]</abbr></a>:

```java run
import static java.lang.IO.println;

interface Swimmer { default String move() { return "swimming"; } }
interface Walker { default String move() { return "walking"; } }

class Duck implements Swimmer, Walker { }

public class Main {
    public static void main(String[] args) {
        println(new Duck().move());
    }
}
```

**Compiler error:**
```
Main.java:6: error: types Swimmer and Walker are incompatible;
class Duck implements Swimmer, Walker { }
^
  class Duck inherits unrelated defaults for move() from types Swimmer and Walker
1 error
```

The fix is to override `move()` in `Duck`. Inside the override, `Swimmer.super.move()` calls the default of one specific interface by name <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.12.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.12.1">[7]</abbr></a>:

```java run
import static java.lang.IO.println;

interface Swimmer { default String move() { return "swimming"; } }
interface Walker { default String move() { return "walking"; } }

class Duck implements Swimmer, Walker {
    @Override
    public String move() { return Swimmer.super.move() + " and " + Walker.super.move(); }
}

public class Main {
    public static void main(String[] args) {
        println(new Duck().move());
    }
}
```

**Output:**
```
swimming and walking
```

`Duck` chose both, in its own order. It could also pick one, or write something entirely new. javac reports the clash when it compiles `Duck`, so you can't miss it.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use an interface (or several) when a type needs to play more than one role, or when you want to tie your code to as little as possible. Use an abstract class when subtypes share state and implementation.

- The cost of interfaces is that they can't hold instance state.
- The payoff is that a class can implement as many as it needs, one for each thing it can do. That's why most Java APIs are built on interfaces, with abstract classes to make them easier to implement.

</div>

---

## 6. Mental-model summary

| Principle | Consequence |
|---|---|
| An abstract class has abstract methods and can't be instantiated | Subclasses must implement them; `new AbstractType()` won't compile |
| An abstract class can hold fields, constructors and concrete methods | Shared state and code live there; its constructor runs for every subclass object |
| An interface is a contract a class `implements`; its methods are implicitly `public` | An unimplemented method makes the class not compile (or be `abstract`); an implementation without `public` is rejected |
| Interface fields are implicitly `public static final` | An interface holds constants, never instance state |
| A `default` method gives an interface a method body | Implementers inherit it; interfaces can evolve without breaking them |
| A `static` interface method belongs to the interface; a `private` one is its helper | Call `Interface.m()`; neither is inherited by implementers |
| A class `extends` one class but `implements` many interfaces | Multiple inheritance of *type*, not state |
| Two inherited defaults with one signature | A compile error; override, and pick with `X.super.m()` |

## 7. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `Shape is abstract; cannot be instantiated` | `new` on an abstract class (or on an interface) | instantiate a concrete subclass or implementer |
| `Triangle is not abstract and does not override abstract method area() in Shape` | a concrete subclass or implementer is missing an abstract method | implement it, or declare the class `abstract` |
| `Shape is not abstract and does not override abstract method area() in Shape` | an `abstract` method inside a class not marked `abstract` | add `abstract` to the class, or give the method a body |
| `draw() in Circle cannot implement draw() in Drawable` … `weaker access privileges; was public` | the implementation left off `public` | declare it `public` |
| `cannot find symbol … location: class Kettle` for an interface's `static` method | `static` interface methods are not inherited | call it as `Temperature.toFahrenheit(…)` |
| `label(double,String) has private access in Temperature` | a `private` interface method called from outside | call a `default` method that uses it |
| `cannot assign a value to static final variable MAX` | interface fields are constants | keep state in a class, not an interface |
| `'{' expected` at `extends A, B` | a class has one superclass | make `A`/`B` interfaces and `implement` them |
| `types Swimmer and Walker are incompatible` … `inherits unrelated defaults for move()` | two inherited `default` methods with one signature | override `move()`; call `Swimmer.super.move()` to reuse one |
| You can't decide interface vs abstract class | — | shared state or implementation: abstract class; a contract or several roles: interface(s) |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "Triangle has no area(). What happens?", "input": "abstract class Shape {\n    Shape(String name) { … }\n    abstract double area();\n}\n\nclass Triangle extends Shape {\n    Triangle() { super(\"triangle\"); }\n}", "lang": "java", "options": ["It compiles; area() returns 0", "It does not compile: Triangle is not abstract and does not override area()", "It compiles, then throws when area() is called"], "answer": "It does not compile: Triangle is not abstract and does not override area()"}
```

```quiz
{"prompt": "Which call compiles?", "input": "interface Temperature {\n    static double toFahrenheit(double c) { … }\n}\n\nclass Kettle implements Temperature { }", "lang": "java", "options": ["Kettle.toFahrenheit(37)", "new Kettle().toFahrenheit(37)", "Temperature.toFahrenheit(37)"], "answer": "Temperature.toFahrenheit(37)"}
```

```quiz
{"prompt": "Does it compile?", "input": "interface Drawable {\n    void draw();\n}\n\nclass Circle implements Drawable {\n    void draw() { … }\n}", "lang": "java", "options": ["Yes", "No: the implementation narrows public access", "No: draw() must be marked default"], "answer": "No: the implementation narrows public access"}
```

```quiz
{"prompt": "Duck declares no move(). What does javac say?", "input": "interface Swimmer { default String move() { … } }\ninterface Walker  { default String move() { … } }\n\nclass Duck implements Swimmer, Walker { }", "lang": "java", "options": ["Duck inherits unrelated defaults for move()", "Nothing: Swimmer's move() wins, being listed first", "Nothing: Walker's move() wins, being listed last"], "answer": "Duck inherits unrelated defaults for move()"}
```

```quiz
{"prompt": "Several shapes share a name field, a constructor that sets it, and a describe() method; only area() differs. Which fits?", "options": ["An interface with a default describe() and a name constant", "An abstract class with the field, the constructor, describe() and an abstract area()", "One concrete class with a switch on the shape"], "answer": "An abstract class with the field, the constructor, describe() and an abstract area()"}
```

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 8.1.1.1 "`abstract` Classes" (no instance by `new`; a subclass object runs its constructor; no abstract method in a non-abstract class) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.1.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.1.1</a>
2. *The Java Language Specification, Java SE 25*, Section 8.4.3.1 "`abstract` Methods" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.3.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.3.1</a>
3. *The Java Language Specification, Java SE 25*, Section 9.4 "Method Declarations" (implicitly `public`; implicitly `abstract` without `private`, `default` or `static`; default, static and private methods) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.4" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.4</a>
4. *The Java Language Specification, Java SE 25*, Section 9.3 "Field (Constant) Declarations" ("implicitly public, static, and final") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.3</a>
5. *The Java Language Specification, Java SE 25*, Section 8.4.8 "Inheritance, Overriding, and Hiding" ("A class does not inherit private or static methods from its superinterface types") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.8" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.8</a>
6. *The Java Language Specification, Java SE 25*, Section 8.4.8.4 "Inheriting Methods with Override-Equivalent Signatures" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.8.4" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.8.4</a>
7. *The Java Language Specification, Java SE 25*, Section 15.12.1 "Compile-Time Step 1: Determine Type to Search" (`TypeName.super.m()`) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.12.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.12.1</a>
8. *The Java Language Specification, Java SE 25*, Section 8.4.8.3 "Requirements in Overriding and Hiding" ("at least as much access") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.8.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.8.3</a>
9. *The Java Language Specification, Java SE 25*, Section 8.1.4 "Superclasses and Subclasses" and Section 8.1.5 "Superinterfaces" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.4" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.4</a>
10. JEP 126: Lambda Expressions & Virtual Extension Methods (JDK 8) — <a href="https://openjdk.org/jeps/126" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/126</a>
11. JEP 213: Milling Project Coin (JDK 9; "support for private interface methods") — <a href="https://openjdk.org/jeps/213" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/213</a>
12. The Java Tutorials, "Multiple Inheritance of State, Implementation, and Type" (Oracle) — <a href="https://docs.oracle.com/javase/tutorial/java/IandI/multipleinheritance.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/tutorial/java/IandI/multipleinheritance.html</a>
13. *The Java Language Specification, Java SE 8 Edition*, Section 9.4 "Method Declarations" ("An interface can declare static methods"; the SE 7 edition made a `static` interface method a compile-time error) — <a href="https://docs.oracle.com/javase/specs/jls/se8/html/jls-9.html#jls-9.4" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se8/html/jls-9.html#jls-9.4</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Add a `Triangle extends Shape` whose `area()` returns `0.5 * base * height`. Predict the three areas that print for a `Circle(1)`, a `Square(2)` and a `Triangle(3, 4)`.
2. Give `Greeter` a second `default` method, `loudGreet()`, that returns `greet().toUpperCase()`. Predict `new Person("Ada").loudGreet()`.
3. Predict whether `class Robot implements Swimmer, Flyer {}` compiles, and what `move()` and `fly()` return on a `Robot`. Explain why two interfaces are fine but two classes are not.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. `Triangle` and the three areas**

| Shape | Area |
|---|---|
| `Circle(1)` | π × 1 × 1 = `3.14` |
| `Square(2)` | 2 × 2 = `4.00` |
| `Triangle(3, 4)` | 0.5 × 3 × 4 = `6.00` |

```java run
abstract class Shape { abstract double area(); }

class Circle extends Shape {
    double r;
    Circle(double r) { this.r = r; }
    @Override double area() { return Math.PI * r * r; }
}

class Square extends Shape {
    double side;
    Square(double side) { this.side = side; }
    @Override double area() { return side * side; }
}

class Triangle extends Shape {
    double base, height;
    Triangle(double base, double height) { this.base = base; this.height = height; }
    @Override double area() { return 0.5 * base * height; }
}

public class Main {
    public static void main(String[] args) {
        Shape[] shapes = { new Circle(1), new Square(2), new Triangle(3, 4) };
        for (Shape s : shapes) {
            System.out.printf("%.2f%n", s.area());
        }
    }
}
```

**Output:**
```
3.14
4.00
6.00
```

**2. A second `default` method, `loudGreet()`**

It returns `HELLO, ADA`. A `default` method can call the interface's other methods. So `loudGreet()` builds on `greet()`, which builds on `name()`.

```java run
import static java.lang.IO.println;

interface Greeter {
    String name();
    default String greet() { return "Hello, " + name(); }
    default String loudGreet() { return greet().toUpperCase(); }
}

class Person implements Greeter {
    String n;
    Person(String n) { this.n = n; }
    @Override public String name() { return n; }
}

public class Main {
    public static void main(String[] args) {
        println(new Person("Ada").loudGreet());
    }
}
```

**Output:**
```
HELLO, ADA
```

**3. `Robot implements Swimmer, Flyer`**

It compiles, even with an empty body, because both interfaces supply their methods as defaults, and the names differ. `move()` returns `swimming`, and `fly()` returns `flying`.

```java run
import static java.lang.IO.println;

interface Swimmer { default String move() { return "swimming"; } }
interface Flyer { default String fly() { return "flying"; } }

class Robot implements Swimmer, Flyer { }

public class Main {
    public static void main(String[] args) {
        Robot r = new Robot();
        println(r.move());
        println(r.fly());
    }
}
```

**Output:**
```
swimming
flying
```

**Why two interfaces are fine but two classes aren't.** An interface brings no fields (no state) with it. A class does, and Java allows only one superclass, so `extends A, B` doesn't compile.

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
