---
title: The Collections Framework
summary: Program to an interface (List), not an implementation you marry (ArrayList or LinkedList). A List grows where an array can't, and it holds Integer, not int, which brings autoboxing and the remove(int) trap. The Iterator behind for-each forbids changing the list mid-loop. Also covers sorting (natural order, Comparable, reverse and case-insensitive), the Deque as a stack and a queue, and choosing an implementation. Every behavior is shown with verified output.
prereqs: []
---

# The Collections Framework — Program to the Interface

[Arrays](/synapse/programming-languages/java/control-flow/arrays) were our first containers, but their fixed size limits what you can do with them. The **Collections Framework** is Java's library of containers that can grow and that offer many more operations. Its central design idea is worth more than any single class in it:

- You program to an **interface** (`List`), which is a named set of operations.
- You *choose* an implementation (`ArrayList`, `LinkedList`) only when you create the object.

If you write code against `List`, it works with any list. So you can swap implementations for performance without changing a single line that uses them.

This lesson covers `List`, and why it holds `Integer` instead of `int`. After that come the `Iterator` behind every for-each, sorting, the `Deque` as a stack and a queue, and how to choose an implementation.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- Program to the **interface** (`List`), not the implementation (`ArrayList`/`LinkedList`).
- When you declare the interface, you can **swap implementations** freely.
- Collections hold objects, so an `int` travels as an `Integer`.
- The `Iterator` drives for-each, and it doesn't let you modify the collection in the middle of the loop.
- Your choice of implementation is a **performance** trade-off, not a correctness one.

</div>

This lesson takes a deeper look at the ideas behind [arrays](/synapse/programming-languages/java/control-flow/arrays). The `<Integer>` notation is a *generic* type: "a `List` of `Integer`".

[Generics](/synapse/programming-languages/java/core-libraries/generics) covers it in full. For now, read it as "this list holds `Integer`s". Every output below came from compiling and running the code on Java 25.

**You'll be able to:** add, read, replace and remove elements of a `List`, and predict what a `List.of` list allows; explain why a list holds `Integer`, not `int`, and predict what `remove(1)` removes from a `List<Integer>`; predict when changing a list inside a for-each throws, and remove safely with an `Iterator`; sort a list in natural, reverse and case-insensitive order, and make a class of your own sortable; use a `Deque` as a stack and as a queue, and pick between `ArrayList`, `LinkedList` and `ArrayDeque`.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [A `List` grows where an array can't](#1-a-list-grows-where-an-array-cant)
2. [`Integer`, not `int`: wrappers in collections](#2-integer-not-int-wrappers-in-collections)
3. [Program to the interface](#3-program-to-the-interface)
4. [Iteration, the `Iterator`, and the modification trap](#4-iteration-the-iterator-and-the-modification-trap)
5. [Sorting a list](#5-sorting-a-list)
6. [`Deque`: a stack and a queue](#6-deque-a-stack-and-a-queue)
7. [Choosing an implementation](#7-choosing-an-implementation)
8. [Mental-model summary](#8-mental-model-summary)
9. [Gotcha checklist](#9-gotcha-checklist)
10. [Check yourself](#-check-yourself)
11. [Sources](#-sources)

---

## 1. A `List` grows where an array can't

A `List` is an ordered, *resizable* sequence <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.List">[1]</abbr></a>:

- `add` appends an element.
- `get(i)` reads the element at an index.
- `set(i, v)` replaces the element at an index.
- `size()` tells you how many elements there are.

Unlike an array, a `List` grows as you add to it.

```java run viz=array:scores
import java.util.List;
import java.util.ArrayList;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<Integer> scores = new ArrayList<>();
        scores.add(90);
        scores.add(85);
        scores.add(95);
        println(scores.size());
        println(scores.get(1));
        scores.set(1, 100);
        println(scores);
    }
}
```

**Output:**
```
3
85
[90, 100, 95]
```

**Analysis.** We never declared a size. `add` grew the list to three elements.

- `get(1)` returned the element at index 1 (`85`). Indices start at `0`, as they do with arrays.
- `set(1, 100)` replaced it.
- When you print the list, you see `[90, 100, 95]`. A `List` has a readable `toString`, unlike a bare array.

The empty `<>` after `ArrayList` is called the **diamond** <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.9" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.9">[19]</abbr></a>. The compiler fills in `Integer` from the variable's type.

Under the hood, `ArrayList` keeps its elements in an array. When the array fills up, `ArrayList` creates a bigger one and copies the elements over. The API doesn't say how much bigger, only "that adding an element has constant amortized time cost" (constant on average, over many adds) <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayList.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.ArrayList">[2]</abbr></a>. `get` and `set` index straight into the array.

**See it in action.** Not every `List` grows. `List.of(...)` builds an **unmodifiable** list, and any `add`, `remove` or `set` on it throws an exception <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.List, Unmodifiable Lists">[1]</abbr></a>:

```java run
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<String> fixed = List.of("a", "b");
        println(fixed);
        fixed.add("c");
    }
}
```

**Output** *(prints one line, then a thrown exception):*
```
[a, b]
Exception in thread "main" java.lang.UnsupportedOperationException
```

`List.of` is handy for a fixed list of values. To get a list that you can change, copy it into an `ArrayList`. `new ArrayList<>(List.of("a", "b"))` accepts `add("c")` and prints `[a, b, c]`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use a `List` whenever you don't know the number of elements up front, which is most of the time. Keep a bare array only when the size never changes, and you need raw speed or primitives without boxing. Use `List.of` for values that never change, and `new ArrayList<>(…)` for a list that you'll edit.

The cost of a `List` is that it boxes primitives (next section), and uses a little more memory per element. The payoff is that it grows, offers many operations, and prints properly.

</div>

---

## 2. `Integer`, not `int`: wrappers in collections

A collection holds **objects**, never primitives. The type inside `<…>` must be a reference type <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.5.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 4.5.1">[3]</abbr></a>, so `List<int>` doesn't compile:

```java run
import java.util.List;
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        List<int> nums = new ArrayList<>();
    }
}
```

**Compiler error:**
```
Main.java:6: error: unexpected type
        List<int> nums = new ArrayList<>();
             ^
  required: reference
  found:    int
```

The fix is to use the **wrapper class** from [References, Equality & the Object Model](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model): `List<Integer>`. Java converts in both directions for you:

- **Boxing** wraps an `int` in an `Integer` when you `add` it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 5.1.7">[4]</abbr></a>.
- **Unboxing** takes the `int` back out of the `Integer` when you assign it to an `int` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.8" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 5.1.8">[5]</abbr></a>.

A list of `Integer` can also hold `null`, which no `int` can. If you unbox that `null`, it throws:

```java run
import java.util.List;
import java.util.ArrayList;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<Integer> nums = new ArrayList<>();
        nums.add(7);                 // boxing: int 7 becomes an Integer
        int first = nums.get(0);     // unboxing: the Integer becomes an int
        println(first + 1);
        nums.add(null);              // a List<Integer> may hold null
        println(nums);
        int total = 0;
        for (int n : nums) {
            total += n;
        }
        println(total);
    }
}
```

**Output** *(prints two lines, then a thrown exception):*
```
8
[7, null]
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.lang.Integer.intValue()" because the return value of "java.util.Iterator.next()" is null
```

**Analysis.** `add(7)` boxed and `get(0)` unboxed, so `first + 1` is `8`. The list printed `null` without complaint.

The crash came in the loop. `for (int n : nums)` unboxes each element into `int n`, and the second element was `null`. The message names `Iterator.next()`, which you'll meet in [Section 4](#4-iteration-the-iterator-and-the-modification-trap).

Boxing happens automatically, and so does the trouble it causes. `List` declares two versions of `remove`: `remove(int index)` takes an index, and `remove(Object o)` takes an element <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.List">[1]</abbr></a>. The compiler first looks for a method that fits *without* boxing <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.12.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.12.2">[6]</abbr></a>. With an `int` argument, `remove(int)` fits, so it wins.

**See it in action.** `remove(1)` on a `List<Integer>` removes the element at **index** 1, not the value `1`:

```java run viz=array:nums
import java.util.List;
import java.util.ArrayList;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<Integer> nums = new ArrayList<>();
        nums.add(10); nums.add(20); nums.add(30);
        nums.remove(1);
        println(nums);
        nums.remove(Integer.valueOf(10));
        println(nums);
    }
}
```

**Output:**
```
[10, 30]
[30]
```

**Analysis.** `remove(1)` did **not** remove a value `1`. It removed the element at index `1` (the `20`), which left `[10, 30]`. To remove by *value*, pass an `Integer` object. That's how `remove(Integer.valueOf(10))` removed the value `10`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Write `List<Integer>`, and let boxing do the conversions. To remove by value from a `List<Integer>`, write `remove(Integer.valueOf(x))` or `remove((Integer) x)`. Never write a bare `remove(x)`, which means *index*. Keep `null` out of a list that you'll unbox.

The cost is one object per number, and two versions of `remove` to keep apart. The payoff is that you can use every collection in the library for numbers too.

</div>

---

## 3. Program to the interface

`List` is an *interface*, a contract that lists operations. `ArrayList` and `LinkedList` are two *implementations* of it. If you declare your variables and parameters as `List`, your code works with **any** implementation. The concrete class appears only at `new`.

```java run
import java.util.List;
import java.util.ArrayList;
import java.util.LinkedList;

import static java.lang.IO.println;

public class Main {
    static int sum(List<Integer> nums) {   // accepts ANY List
        int total = 0;
        for (int n : nums) total += n;
        return total;
    }

    public static void main(String[] args) {
        List<Integer> a = new ArrayList<>();
        a.add(1); a.add(2); a.add(3);
        List<Integer> b = new LinkedList<>();
        b.add(10); b.add(20);
        println(sum(a));
        println(sum(b));
    }
}
```

**Output:**
```
6
30
```

```mermaid
classDiagram
  class Collection { <<interface>> }
  class List { <<interface>> }
  class ArrayList
  class LinkedList
  Collection <|-- List
  List <|.. ArrayList
  List <|.. LinkedList
```

**Analysis.** `sum` is written against `List`. So it added up both an `ArrayList` and a `LinkedList` with no change, because they share the `List` contract. The diagram shows how they relate:

- `List` extends `Collection`, the root interface of the framework <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collection.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Collection">[7]</abbr></a>. Since Java 21, it does so through `SequencedCollection`, which the diagram leaves out.
- Both concrete classes *implement* `List` (the dotted lines).

The type of the variable (`List`) is the contract. The type after `new` is the implementation.

When you call a method on a `List` variable, the compiler checks the call only against the methods that `List` declares. So any object will do, as long as its class implements `List`.

At run time, the methods of the actual implementation run. [Inheritance & Polymorphism](/synapse/programming-languages/java/robust-oop/inheritance-and-polymorphism) calls this dynamic dispatch. Your code depends on the interface, not on the class.

**See it in action.** The payoff is that you can swap. If you change `new ArrayList<>()` to `new LinkedList<>()`, nothing else breaks, because every caller used only `List`.

If you declare the variable as `ArrayList` instead, you're tied to that choice. Callers can now use methods that only `ArrayList` has, so to swap it, you'd have to rewrite them.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Declare variables, parameters and return types with the **interface** (`List`, `Collection`). Name the implementation only when you create the object.

The cost is that you give up the methods that only one implementation has, and you rarely need those. The payoff is that you can change the implementation later, for performance, without touching the code that uses it.

</div>

---

## 4. Iteration, the `Iterator`, and the modification trap

An **`Iterator`** walks through a collection. It's an object with `hasNext()` and `next()` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Iterator.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Iterator">[8]</abbr></a>. The enhanced `for` over a collection is shorthand for a loop over its iterator <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.14.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.14.2">[9]</abbr></a>. That iterator enforces a rule: while a for-each is walking a collection, you must not add or remove elements (a *structural* change).

```java run viz=array:nums
import java.util.List;
import java.util.ArrayList;

import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<Integer> nums = new ArrayList<>();
        nums.add(1); nums.add(2); nums.add(3); nums.add(4);
        for (int n : nums) print(n + " ");
        println();
    }
}
```

**Output:**
```
1 2 3 4 
```

**Analysis.** The for-each got an `Iterator` from `nums`, and then called `hasNext()` and `next()` behind the scenes to visit each element. There's no index. The iterator keeps track of the position.

The list counts its structural changes. The iterator remembers the count it started with, and checks it on each `next()`.

Suppose something *other* than the iterator adds or removes an element. The counts then differ, and `next()` throws `ConcurrentModificationException`. This is called **fail-fast**, because it catches the bug instead of silently skipping or repeating elements <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayList.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.ArrayList">[2]</abbr></a>.

**See it in action.** If you remove from the list inside a for-each, it throws:

```java run viz=array:nums
import java.util.List;
import java.util.ArrayList;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<Integer> nums = new ArrayList<>();
        nums.add(1); nums.add(2); nums.add(3); nums.add(4);
        for (int n : nums) {
            if (n % 2 == 0) nums.remove(Integer.valueOf(n));
        }
        println(nums);
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.util.ConcurrentModificationException
```

`nums.remove(...)` changed the list behind the iterator's back, so the following `next()` spotted the mismatch and threw. But the check is only "best-effort" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayList.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.ArrayList">[2]</abbr></a>. If you remove the second-to-last element, the loop ends before the next `next()`. You get no exception, and the loop never visits one element:

```java run
import java.util.List;
import java.util.ArrayList;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<Integer> nums = new ArrayList<>();
        nums.add(1); nums.add(2); nums.add(3);
        for (int n : nums) {
            if (n == 2) nums.remove(Integer.valueOf(n));
        }
        println(nums);
    }
}
```

**Output:**
```
[1, 3]
```

The result looks right, but the loop never visited `3`. After the removal, `hasNext()` saw no more elements. The API warns that "it would be wrong to write a program that depended on this exception for its correctness" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayList.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.ArrayList">[2]</abbr></a>. The fix is to remove **through the iterator**, because its own `remove()` keeps the counts in sync:

```java run viz=array:nums
import java.util.List;
import java.util.ArrayList;
import java.util.Iterator;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<Integer> nums = new ArrayList<>();
        nums.add(1); nums.add(2); nums.add(3); nums.add(4);
        Iterator<Integer> it = nums.iterator();
        while (it.hasNext()) {
            int n = it.next();
            if (n % 2 == 0) it.remove();
        }
        println(nums);
    }
}
```

**Output:**
```
[1, 3]
```

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Never `add` to or `remove` from a collection while a for-each is walking it, even when you see no exception. To delete during a pass, use an explicit `Iterator` and its `remove()`. Once you have [lambdas](/synapse/programming-languages/java/robust-oop/nested-and-anonymous-classes-and-lambdas), `removeIf` does the same in one call.

The cost of the fail-fast check is that you can't change a collection inside a for-each. The payoff is that most of these bugs throw an exception that you can see, instead of quietly spoiling the loop.

</div>

---

## 5. Sorting a list

You sort a list in place with `Collections.sort(list)` or `list.sort(order)`:

- If you give no order, elements sort by their **natural ordering**: numbers from low to high, and strings by character code <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Comparable.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.Comparable">[10]</abbr></a>.
- A **`Comparator`** is an object that supplies another order. The library has ready-made ones, such as `Comparator.reverseOrder()` and `String.CASE_INSENSITIVE_ORDER` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Comparator.html#reverseOrder()" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Comparator and String.CASE_INSENSITIVE_ORDER">[11]</abbr></a>.

Arrays have their own `Arrays.sort` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html#sort(int%5B%5D)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Arrays.sort">[12]</abbr></a>.

```java run
import java.util.Arrays;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<Integer> nums = new ArrayList<>(List.of(30, 10, 20));
        Collections.sort(nums);
        println(nums);
        nums.sort(Comparator.reverseOrder());
        println(nums);

        List<String> words = new ArrayList<>(List.of("banana", "Cherry", "apple"));
        Collections.sort(words);
        println(words);
        words.sort(String.CASE_INSENSITIVE_ORDER);
        println(words);

        int[] arr = {5, 2, 9, 1};
        Arrays.sort(arr);
        println(Arrays.toString(arr));
    }
}
```

**Output:**
```
[10, 20, 30]
[30, 20, 10]
[Cherry, apple, banana]
[apple, banana, Cherry]
[1, 2, 5, 9]
```

**Analysis.**

- The numbers sorted from low to high, and then from high to low with `reverseOrder()`.
- The natural order put `Cherry` first. `String` compares "the Unicode value of each character" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#compareTo(java.lang.String)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, String.compareTo">[13]</abbr></a>, and the capitals `A`–`Z` come before the lowercase `a`–`z`.
- `CASE_INSENSITIVE_ORDER` ignored case, and gave dictionary order.
- `Arrays.sort` sorted the `int[]` in place.

Natural ordering comes from the **`Comparable`** interface. A class that implements it has a `compareTo` method. The method returns a negative number, zero, or a positive number. That tells you whether `this` is less than, equal to, or greater than the other object <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Comparable.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.Comparable">[10]</abbr></a>.

`Integer` and `String` implement it. A class that you write doesn't, until you say so.

**See it in action.** If you sort a list of your own objects, there's no order to use:

```java run
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

class Player {
    String name;
    int score;

    Player(String name, int score) {
        this.name = name;
        this.score = score;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Player> players = new ArrayList<>();
        players.add(new Player("Ada", 90));
        players.add(new Player("Bo", 70));
        Collections.sort(players);
    }
}
```

**Compiler error:**
```
Main.java:20: error: no suitable method found for sort(List<Player>)
        Collections.sort(players);
                   ^
```

`Collections.sort(list)` accepts only a list of `Comparable` elements, so javac rejects it. (The rest of the message is about [generics](/synapse/programming-languages/java/core-libraries/generics).)

`players.sort(null)` compiles, but it fails at run time with `ClassCastException: class Player cannot be cast to class java.lang.Comparable`. The fix is to give `Player` a natural ordering:

```java run
import java.util.ArrayList;
import java.util.List;

import static java.lang.IO.println;

class Player implements Comparable<Player> {
    String name;
    int score;

    Player(String name, int score) {
        this.name = name;
        this.score = score;
    }

    public int compareTo(Player other) {
        return Integer.compare(score, other.score);   // negative, zero or positive
    }

    public String toString() {
        return name + "=" + score;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Player> players = new ArrayList<>();
        players.add(new Player("Ada", 90));
        players.add(new Player("Bo", 70));
        players.add(new Player("Cy", 80));
        players.sort(null);
        println(players);
    }
}
```

**Output:**
```
[Bo=70, Cy=80, Ada=90]
```

**Analysis.**

- `implements Comparable<Player>` promises that `Player` has a `compareTo(Player)` method. Interfaces get their own lesson in [Abstract Classes & Interfaces](/synapse/programming-languages/java/robust-oop/abstract-classes-and-interfaces).
- `Integer.compare` returns the negative, zero or positive result that `compareTo` needs.
- `players.sort(null)` means "natural order" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html#sort(java.util.Comparator)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, List.sort">[14]</abbr></a>, so the players sorted by score.
- The class's own `toString` replaced the default `Player@…` text in the output.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Sort with `list.sort(…)` or `Collections.sort(…)`. Use natural order for numbers and strings, and a `Comparator` for any other order. When a class has one obvious order, make that its natural ordering with `Comparable`.

The cost is one surprise: the natural order of `String` isn't dictionary order, because capitals sort first. For an order such as "by name, then by score", [lambdas](/synapse/programming-languages/java/robust-oop/nested-and-anonymous-classes-and-lambdas) let you write a `Comparator` in one line.

</div>

---

## 6. `Deque`: a stack and a queue

A **`Deque`** (say "deck", short for double-ended queue) is a sequence that you can add to and remove from at both ends <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Deque.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Deque">[15]</abbr></a>. You can use it in two classic ways:

- A **stack** is last-in, first-out (LIFO). `push` adds to the front, and `pop` removes from the front.
- A **queue** is first-in, first-out (FIFO). `offer` adds at the back, and `poll` removes from the front.

`peek` looks at the front without removing it. `ArrayDeque` is the usual implementation.

```java run
import java.util.ArrayDeque;
import java.util.Deque;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Deque<String> stack = new ArrayDeque<>();
        stack.push("a");
        stack.push("b");
        stack.push("c");
        println(stack.peek());
        println(stack.pop());
        println(stack);

        Deque<String> queue = new ArrayDeque<>();
        queue.offer("a");
        queue.offer("b");
        queue.offer("c");
        println(queue.peek());
        println(queue.poll());
        println(queue);
    }
}
```

**Output:**
```
c
c
[b, a]
a
a
[b, c]
```

**Analysis.** The stack gave back `c`, the last element that we pushed. The queue gave back `a`, the first element that we offered. When you print a deque, it lists the elements from the front.

Each end has two families of methods <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Deque.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Deque">[15]</abbr></a>. One family throws an exception when the deque is empty: `pop`, `removeFirst`, `getFirst`. The other returns `null`: `poll`, `peek`. `ArrayDeque` also rejects `null` elements, so a `null` from `poll` always means "empty" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.ArrayDeque">[16]</abbr></a>.

**See it in action.** On an empty deque, `poll` and `peek` do no harm, but `pop` throws:

```java run
import java.util.ArrayDeque;
import java.util.Deque;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Deque<String> queue = new ArrayDeque<>();
        println(queue.poll());
        println(queue.peek());
        queue.pop();
    }
}
```

**Output** *(prints two lines, then a thrown exception):*
```
null
null
Exception in thread "main" java.util.NoSuchElementException
```

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** For a stack or a queue, declare a `Deque` and create an `ArrayDeque`. If it's normal for the deque to be empty, use `poll` and `peek`, and check for `null`. If an empty deque is a bug, use `pop`, which throws.

You may run into the old `Stack` class. Its API says that a `Deque` "should be used in preference to this class" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Stack.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Stack">[17]</abbr></a>.

</div>

---

## 7. Choosing an implementation

`ArrayList`, `LinkedList` and `ArrayDeque` differ in performance, because each one stores its elements differently:

- `ArrayList` uses an array.
- `LinkedList` uses a chain of nodes, each linked to the next and the previous one <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedList.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.LinkedList">[18]</abbr></a>.
- `ArrayDeque` uses a resizable array <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.ArrayDeque">[16]</abbr></a>.

When you choose, you're choosing a *cost*, not a behavior.

| Operation | `ArrayList` | `LinkedList` | `ArrayDeque` |
|---|---|---|---|
| `get(i)` / `set(i)` by index | O(1) | O(n): walk the chain | not offered |
| add or remove at the end | O(1) amortized | O(1) | O(1) amortized |
| add or remove at the front | O(n): shift elements | O(1) | O(1) amortized |
| add or remove in the middle | O(n): shift elements | O(1) *at a node you hold* | not offered |
| memory per element | low (one array slot) | higher (a node and two links) | low (one array slot) |

To reach an index, `LinkedList` "will traverse the list from the beginning or the end, whichever is closer" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedList.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.LinkedList">[18]</abbr></a>. That's why `get(i)` is O(n). `ArrayDeque` "is likely to be … faster than `LinkedList` when used as a queue" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.ArrayDeque">[16]</abbr></a>.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `ArrayList` for a list by default, and `ArrayDeque` for a stack or a queue. Choose `LinkedList` only when you insert and remove in the middle through an iterator, or when you need a queue that holds `null`.

The cost of a wrong choice is speed, not correctness, because classes that share an interface give the same results through it. The one exception here is `null`: `LinkedList` accepts it, and `ArrayDeque` rejects it.

</div>

---

## 8. Mental-model summary

| Principle | Consequence |
|---|---|
| A `List` is a growable, ordered sequence | No fixed size; `add` expands it; it has a real `toString` |
| `List.of` builds an unmodifiable list | `add`, `remove` and `set` throw `UnsupportedOperationException`; copy into an `ArrayList` to edit |
| Collections hold objects, not primitives | `List<Integer>`, not `List<int>`; boxing and unboxing convert; unboxing `null` throws |
| `remove(int)` and `remove(Object)` are overloads | A bare `int` picks the index version |
| Program to the interface (`List`), choose the implementation at `new` | Code works with any `List`; you can swap implementations freely |
| A for-each runs on an `Iterator` and is fail-fast, best-effort | Modifying the collection mid-loop throws, or silently skips; delete through the iterator |
| Natural order comes from `Comparable`; other orders from a `Comparator` | `String` sorts capitals first; a class of your own needs `Comparable` to sort by itself |
| A `Deque` is a stack (`push`/`pop`) or a queue (`offer`/`poll`) | `pop` on empty throws; `poll` and `peek` return `null` |
| Implementation is a performance choice, same interface | `ArrayList` for lists, `ArrayDeque` for stacks and queues |

## 9. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `UnsupportedOperationException` on `add` or `remove` | the list came from `List.of` | `new ArrayList<>(List.of(…))` |
| `unexpected type`, `required: reference`, `found: int` | a primitive inside `<…>` | `List<Integer>` |
| `Cannot invoke "java.lang.Integer.intValue()"` in a for-each | a `null` element unboxed into `int` | keep `null` out, or loop with `Integer` and check |
| `list.remove(x)` removed the wrong element | `remove(int)` is by index | `remove(Integer.valueOf(x))` |
| `ConcurrentModificationException` | `add` or `remove` during a for-each | an explicit `Iterator` and its `remove()`, or `removeIf` |
| An element was never visited after a removal in a for-each | fail-fast is best-effort; removing the second-to-last ends the loop | the same fix; never rely on the exception |
| `no suitable method found for sort(List<…>)` | the element class is not `Comparable` | implement `Comparable`, or pass a `Comparator` |
| `ClassCastException: … cannot be cast to class java.lang.Comparable` | `list.sort(null)` on a class with no natural order | the same fix |
| Sorted strings put `Zebra` before `apple` | natural order compares character codes | `String.CASE_INSENSITIVE_ORDER` |
| `NoSuchElementException` from `pop` | the deque was empty | check `isEmpty()`, or use `poll` and test for `null` |
| You declared `ArrayList` and now can't swap it | the variable names the implementation | declare it as `List` |
| Index access on a `LinkedList` is slow | `get(i)` walks the chain | `ArrayList` for index-heavy work |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "What happens?", "input": "List<String> xs = List.of(\"a\", \"b\");\nxs.add(\"c\");", "lang": "java", "options": ["xs becomes [a, b, c]", "UnsupportedOperationException", "It does not compile"], "answer": "UnsupportedOperationException"}
```

```quiz
{"prompt": "What does it print?", "input": "List<Integer> xs = new ArrayList<>(List.of(5, 7, 9));\nxs.remove(1);\nSystem.out.println(xs);", "lang": "java", "options": ["[7, 9]", "[5, 7, 9]", "[5, 9]"], "answer": "[5, 9]"}
```

```quiz
{"prompt": "What happens?", "input": "List<Integer> nums = new ArrayList<>(List.of(1, 2, 3, 4));\nfor (Integer n : nums) {\n    if (n % 2 == 0) nums.remove(n);\n}\nSystem.out.println(nums);", "lang": "java", "options": ["It prints [1, 3]", "ConcurrentModificationException", "It does not compile"], "answer": "ConcurrentModificationException"}
```

```quiz
{"prompt": "What is words?", "input": "List<String> words = new ArrayList<>(List.of(\"pear\", \"Apple\", \"fig\"));\nCollections.sort(words);", "lang": "java", "options": ["[Apple, fig, pear]", "[fig, pear, Apple]", "[pear, fig, Apple]"], "answer": "[Apple, fig, pear]"}
```

```quiz
{"prompt": "What does d.poll() return?", "input": "Deque<Integer> d = new ArrayDeque<>();\nd.push(1);\nd.push(2);\nd.offer(3);", "lang": "java", "options": ["1", "2", "3"], "answer": "2"}
```

---

## 📚 Sources

1. `java.util.List`, Java SE 25 API ("Unmodifiable Lists"; `remove(int)` and `remove(Object)`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html</a>
2. `java.util.ArrayList`, Java SE 25 API (growth policy; "fail-fast … on a best-effort basis") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayList.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayList.html</a>
3. *The Java Language Specification, Java SE 25*, Section 4.5.1 "Type Arguments of Parameterized Types" ("Type arguments may be either reference types or wildcards") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.5.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.5.1</a>
4. *The Java Language Specification, Java SE 25*, Section 5.1.7 "Boxing Conversion" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.7" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.7</a>
5. *The Java Language Specification, Java SE 25*, Section 5.1.8 "Unboxing Conversion" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.8" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.8</a>
6. *The Java Language Specification, Java SE 25*, Section 15.12.2 "Compile-Time Step 2: Determine Method Signature" (the first phase permits no boxing) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.12.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.12.2</a>
7. `java.util.Collection`, Java SE 25 API ("The root interface in the collection hierarchy") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collection.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collection.html</a>
8. `java.util.Iterator`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Iterator.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Iterator.html</a>
9. *The Java Language Specification, Java SE 25*, Section 14.14.2 "The enhanced `for` statement" (translation to an `Iterator` loop) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.14.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.14.2</a>
10. `java.lang.Comparable`, Java SE 25 API (natural ordering; `compareTo` returns "a negative integer, zero, or a positive integer") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Comparable.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Comparable.html</a>
11. `java.util.Comparator.reverseOrder()` and `java.lang.String.CASE_INSENSITIVE_ORDER`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Comparator.html#reverseOrder()" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Comparator.html#reverseOrder()</a>
12. `java.util.Arrays.sort(int[])`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html#sort(int%5B%5D)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html#sort(int%5B%5D)</a>
13. `java.lang.String.compareTo(String)`, Java SE 25 API ("based on the Unicode value of each character") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#compareTo(java.lang.String)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#compareTo(java.lang.String)</a>
14. `java.util.List.sort(Comparator)`, Java SE 25 API ("If the specified comparator is null then … the elements' natural ordering should be used") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html#sort(java.util.Comparator)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html#sort(java.util.Comparator)</a>
15. `java.util.Deque`, Java SE 25 API (the two method families; stack and queue tables) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Deque.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Deque.html</a>
16. `java.util.ArrayDeque`, Java SE 25 API ("Null elements are prohibited"; faster than `Stack` and `LinkedList`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html</a>
17. `java.util.Stack`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Stack.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Stack.html</a>
18. `java.util.LinkedList`, Java SE 25 API ("Doubly-linked list"; index operations traverse) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedList.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedList.html</a>
19. *The Java Language Specification, Java SE 25*, Section 15.9 "Class Instance Creation Expressions" (the diamond form `<>`) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.9" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.9</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Create a `List<String>`, call `add("a")`, `add("b")`, `add("c")`, and then `set(0, "z")`. Predict what it prints.
2. Predict whether removing every `"b"` from `["a", "b", "b", "c"]` inside a for-each throws. Then rewrite it with an `Iterator`.
3. For `List<Integer> xs = new ArrayList<>(); xs.add(5); xs.add(7);`, predict what `xs.remove(1)` leaves. Then predict what `xs.remove(Integer.valueOf(1))` would do instead.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. `set(0, "z")`**

It prints `[z, b, c]`. `set` replaces the element at an index. It doesn't insert, so the size stays 3.

```java run
import java.util.ArrayList;
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<String> xs = new ArrayList<>();
        xs.add("a");
        xs.add("b");
        xs.add("c");
        xs.set(0, "z");
        println(xs);
    }
}
```

**Output:**
```
[z, b, c]
```

**2. Removing every `"b"` inside a for-each**

It throws `ConcurrentModificationException`. The first `"b"` sits at index 1, which isn't the second-to-last position. So after the removal, the loop calls `next()` again, and the iterator notices that the list changed behind its back:

```java run
// expects-exception: list.remove inside a for-each over the same list
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> xs = new ArrayList<>(List.of("a", "b", "b", "c"));
        for (String s : xs) {
            if (s.equals("b")) xs.remove(s);
        }
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.util.ConcurrentModificationException
```

The fix is to remove through the iterator itself, with `it.remove()`:

```java run
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<String> xs = new ArrayList<>(List.of("a", "b", "b", "c"));
        Iterator<String> it = xs.iterator();
        while (it.hasNext()) {
            if (it.next().equals("b")) it.remove();
        }
        println(xs);
    }
}
```

**Output:**
```
[a, c]
```

**3. `remove(1)` against `remove(Integer.valueOf(1))`**

| Call on `[5, 7]` | Which overload | Result |
|---|---|---|
| `xs.remove(1)` | `remove(int index)` | removes index 1, leaving `[5]` |
| `xs.remove(Integer.valueOf(1))` | `remove(Object o)` | looks for the *value* `1`, finds none, returns `false`, leaves `[5, 7]` |

```java run
import java.util.ArrayList;
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<Integer> xs = new ArrayList<>(List.of(5, 7));
        xs.remove(1);
        println(xs);

        List<Integer> ys = new ArrayList<>(List.of(5, 7));
        println(ys.remove(Integer.valueOf(1)));
        println(ys);
    }
}
```

**Output:**
```
[5]
false
[5, 7]
```

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
