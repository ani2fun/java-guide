---
title: equals & hashCode
summary: The default equals and hashCode compare by identity, so two objects with equal values aren't "equal", and they misbehave in hash-based collections. Override equals to define value equality, but you MUST override hashCode to agree. Otherwise a HashSet or HashMap silently fails to find your object and stores duplicates. Covers the contract, how it breaks, the equals(Point) overload trap, the mutated-key trap and the Objects.hash fix, all with verified output.
prereqs: []
---

# equals & hashCode — the Contract Behind Hash Collections

In [References, Equality & the Object Model](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model), you saw that `==` compares identity, while `.equals` compares meaning, *if* the class defines what "meaning" is. By default, a class doesn't. It inherits an `equals` that checks identity (is this the same object?), and a `hashCode` that is based on identity too.

So two `Point(1, 2)` objects are *not* equal, and they misbehave in the [hash-based collections](/synapse/programming-languages/java/core-libraries/sets-and-maps) from the last lesson.

To fix that, you override `equals` so that it compares values. When you **override** a method, you replace the inherited version with your own.

But the fix comes with a trap, and that trap is the reason for this lesson:

- If you override `equals`, you must also override `hashCode` to match.
- If you don't, `HashSet` and `HashMap` silently fail to find your objects, and they let duplicates in.

Think of the two methods as one contract. If you keep only half of it, that's worse than keeping neither half.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- By default, `equals`/`hashCode` compare by **identity**, so two objects with equal values aren't equal.
- Override `equals` to get value equality, but you **must override `hashCode` to match**.
- If you break that contract, `HashSet`/`HashMap` silently miss your objects and let duplicates in.

</div>

Every output below came from compiling and running the code on Java 25.

**You'll be able to:** predict what `==` and `equals` return for two objects, both with and without an `equals` override; write an `equals(Object)` with `@Override`, and explain why collections ignore an `equals(Point)`; state the `hashCode` contract, and predict what `contains` and `size` return on a `HashSet` when that contract is broken; write `hashCode` with `Objects.hash` from the same fields, and explain why changing a field of an object inside a `HashSet` loses it.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [Default `equals` is identity](#1-default-equals-is-identity)
2. [Overriding `equals` for value equality](#2-overriding-equals-for-value-equality)
3. [The `hashCode` contract](#3-the-hashcode-contract)
4. [Generating both correctly](#4-generating-both-correctly)
5. [Mental-model summary](#5-mental-model-summary)
6. [Gotcha checklist](#6-gotcha-checklist)
7. [Check yourself](#-check-yourself)
8. [Sources](#-sources)

---

## 1. Default `equals` is identity

If a class doesn't define its own `equals`, it inherits the one from `Object`. That version returns `true` only when both references point at *the same object* <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, Object.equals(Object)">[1]</abbr></a>. So two objects that you create separately aren't equal, even when their fields are identical:

```java run
import static java.lang.IO.println;

class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
}

public class Main {
    public static void main(String[] args) {
        Point a = new Point(1, 2);
        Point b = new Point(1, 2);
        println(a == b);
        println(a.equals(b));
    }
}
```

**Output:**
```
false
false
```

**Analysis.** `a == b` is `false`, which is no surprise, because these are two distinct objects. But `a.equals(b)` is `false` *too*. The inherited `equals` checks identity, so by default `.equals` and `==` give the same answer.

The class never said what it means for two points to be "equal". So Java uses the safest default: an object equals only itself.

For `x` and `y` that aren't `null`, `Object.equals` returns `true` "if and only if `x` and `y` refer to the same object" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, Object.equals(Object)">[1]</abbr></a>. So unless a class overrides it, "equal" means "the same object".

**See it in action.** That second `false` is the surprise, because most people expect `.equals` to compare contents. It matters beyond your own calls, because the collections use `.equals` too. `List.contains` looks for an element `e` "such that `Objects.equals(o, e)`" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html#contains(java.lang.Object)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, List.contains(Object)">[2]</abbr></a>.

A `Set` looks for its elements in the same way, and a `Map` looks for its keys in the same way. So all of them treat your two equal points as different.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Override `equals` when a class represents a *value*, such as a point, an amount of money or a name. For those, two objects with the same fields should count as equal. The default is right only for objects whose identity *is* their meaning.

The cost is that you have to write the method and maintain it. The payoff is that equality means what your program needs it to mean, not "the same object in memory".

</div>

---

## 2. Overriding `equals` for value equality

To define value equality, override `equals(Object o)`. There are two steps: check that the argument is a `Point`, and then compare the fields.

- `o instanceof Point` tests the type, and it returns `false` for `null`.
- `(Point) o` casts the argument (tells the compiler to treat it as a `Point`), so that you can reach its fields.

Later, [Sealed Classes & Pattern Matching](/synapse/programming-languages/java/robust-oop/sealed-classes-and-pattern-matching) shows pattern matching for `instanceof`, which combines these two steps into one.

```java run
import static java.lang.IO.println;

class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }

    @Override
    public boolean equals(Object o) {
        if (!(o instanceof Point)) return false;
        Point p = (Point) o;
        return x == p.x && y == p.y;
    }
}

public class Main {
    public static void main(String[] args) {
        Point a = new Point(1, 2);
        Point b = new Point(1, 2);
        println(a == b);
        println(a.equals(b));
    }
}
```

**Output:**
```
false
true
```

**Analysis.** Now `a.equals(b)` is `true`, because your method compared `x` and `y`, and they match. `a == b` is still `false`, because `==` checks identity, and these are still two separate objects. So the two now ask different questions: `==` asks "same object?", and `.equals` asks "same value?".

The `@Override` **annotation** (a note to the compiler) asks the compiler to confirm that this method does override one from a supertype <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.6.4.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 9.6.4.4">[3]</abbr></a>. For `equals`, that means the parameter type must be `Object`.

Once you override `equals`, your comparison replaces the identity check wherever something calls `.equals(Object)`, and that includes code deep inside the collections. The `instanceof` check returns `false` for `null` and for the wrong type.

That satisfies the rule in the contract that `x.equals(null)` returns `false` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, Object.equals(Object)">[1]</abbr></a>. The contract also asks for four properties, and you get all of them when you compare the same fields on both sides:

- *reflexive*: an object equals itself
- *symmetric*: if `a` equals `b`, then `b` equals `a`
- *transitive*: if `a` equals `b`, and `b` equals `c`, then `a` equals `c`
- *consistent*: the answer stays the same while the fields stay the same

**See it in action.** Here's a mistake that's easy to miss: `public boolean equals(Point p)`, with a `Point` parameter instead of `Object`. This does *not* override `Object.equals`. It **overloads** it: it adds a second method with the same name.

The JLS uses this exact mistake to explain why `@Override` exists <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.6.4.4" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 9.6.4.4">[3]</abbr></a>. If you add `@Override`, javac rejects the method:

```java run
import static java.lang.IO.println;

class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }

    @Override
    public boolean equals(Point p) {
        return x == p.x && y == p.y;
    }
}

public class Main {
    public static void main(String[] args) {
        println(new Point(1, 2).equals(new Point(1, 2)));
    }
}
```

**Compiler error:**
```
Main.java:7: error: method does not override or implement a method from a supertype
    @Override
    ^
```

If you leave out `@Override`, though, the same class compiles, and you get no warning about the bug. This version even has a correct `hashCode`:

```java run
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

import static java.lang.IO.println;

class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }

    public boolean equals(Point p) {          // overloads; does not override
        return x == p.x && y == p.y;
    }

    @Override
    public int hashCode() {
        return Objects.hash(x, y);
    }
}

public class Main {
    public static void main(String[] args) {
        Point a = new Point(1, 2);
        Point b = new Point(1, 2);
        println(a.equals(b));
        Object o = b;
        println(a.equals(o));
        Set<Point> set = new HashSet<>();
        set.add(a);
        println(set.contains(b));
    }
}
```

**Output:**
```
true
false
false
```

**Analysis.** The compiler chooses an overload from the argument's *declared* type:

- `a.equals(b)`: we declared `b` as `Point`, so this calls the new `equals(Point)`, which returns `true`.
- `a.equals(o)`: we declared `o` as `Object`, so this calls the inherited `equals(Object)`. That checks identity, so it returns `false`.
- `HashSet` calls `equals(Object)`, so `contains(b)` is `false`, even though both hash codes match.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Override `equals(Object o)` with that exact signature, and add `@Override`. Compare the fields that define value equality, and check the type with `instanceof`.

The cost is that you have to take care with the signature, and with the fields you include. The payoff is that `.equals` compares values everywhere it's used, but only if you also fix `hashCode`. That's what the next section covers.

</div>

---

## 3. The `hashCode` contract

Hash collections work only if you follow these rules <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#hashCode()" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, Object.hashCode()">[4]</abbr></a>:

- **If `a.equals(b)` is `true`, then `a.hashCode()` must equal `b.hashCode()`.**
- Unequal objects *may* share a hash code. Different codes only make hash tables faster.
- The hash code of an object must stay the same for as long as the fields that `equals` uses stay the same.

The documentation of `Object.equals` adds: "It is generally necessary to override the `hashCode` method whenever this method is overridden" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, Object.equals(Object)">[1]</abbr></a>.

Here's what happens if you ignore that advice. You override `equals` but keep the inherited `hashCode`, which is based on identity. Then equal objects end up with *different* hash codes. A `HashSet` or `HashMap` looks in the wrong bucket, and your object seems to have vanished.

```java run viz=hashmap:set
import java.util.HashSet;
import java.util.Set;

import static java.lang.IO.println;

class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }

    @Override
    public boolean equals(Object o) {
        if (!(o instanceof Point)) return false;
        Point p = (Point) o;
        return x == p.x && y == p.y;
    }
    // hashCode NOT overridden — still identity-based
}

public class Main {
    public static void main(String[] args) {
        Set<Point> set = new HashSet<>();
        set.add(new Point(1, 2));
        println(set.contains(new Point(1, 2)));
        set.add(new Point(1, 2));
        println(set.size());
    }
}
```

**Output:**
```
false
2
```

```d2
direction: right

p1: "Point(1,2) — object A\nidentity hashCode → 7 (example)" {
  shape: oval
}
p2: "Point(1,2) — object B\nidentity hashCode → 42 (example)" {
  shape: oval
}
buckets: "HashSet buckets" {
  grid-rows: 4
  b0: "0:  (empty)"
  b1: "1:  (empty)"
  b2: "2:  B"
  b3: "3:  A"
}

p1 -> buckets.b3: "7 % 4 = 3"
p2 -> buckets.b2: "42 % 4 = 2"
```

**Analysis.** You can see two things go wrong:

- `contains(new Point(1, 2))` is `false`. The set computed the identity hash code of the new point, and went to *that* bucket. It didn't find the stored point, because the stored point is in a different bucket.
- Adding a second equal point grew the size to `2`. The set put the new point in its own bucket, and never noticed the duplicate.

The diagram shows why, with example numbers. Identity hash codes ignore the fields entirely, so points with equal values scatter into different buckets. Your `equals` never runs, because the set never looks in the right bucket.

A hash collection finds an object in two steps. First it uses the hash code to pick a bucket, and then it calls `.equals` within that bucket. If equal objects have different hash codes, step one sends them to different buckets, and step two never runs. Your `equals` is correct, but nothing ever reaches it.

**See it in action.** That `false` and that `2` are the damage: the set says that an element isn't there when it is, and it lets a duplicate in. Worse, the class *looks* right, because `equals` works fine on its own. It fails only inside hash collections, which makes this one of the hardest Java bugs to spot.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Whenever you override `equals`, override `hashCode` in the same change, so that equal objects always have equal hash codes. Never write one without the other.

The cost is that you write a second method. If you skip it, the class passes its `a.equals(b)` tests, yet it silently breaks every `HashSet` or `HashMap` that you use it in.

</div>

---

## 4. Generating both correctly

The good news is that you rarely need to write `hashCode` by hand. Two helpers do most of the work:

- `Objects.hash(...)` builds a hash code from the fields you pass, "as if all the input values were placed into an array" and hashed <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Objects.html#hash(java.lang.Object...)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, Objects.hash(Object...)">[5]</abbr></a>.
- `Objects.equals(a, b)` compares two fields safely, even when either one may be `null`.

If you pass exactly the fields that `equals` compares, you keep the contract.

```java run viz=hashmap:set
import java.util.HashSet;
import java.util.Set;
import java.util.Objects;

import static java.lang.IO.println;

class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }

    @Override
    public boolean equals(Object o) {
        if (!(o instanceof Point)) return false;
        Point p = (Point) o;
        return x == p.x && y == p.y;
    }

    @Override
    public int hashCode() {
        return Objects.hash(x, y);
    }
}

public class Main {
    public static void main(String[] args) {
        Set<Point> set = new HashSet<>();
        set.add(new Point(1, 2));
        println(set.contains(new Point(1, 2)));
        set.add(new Point(1, 2));
        println(set.size());
    }
}
```

**Output:**
```
true
1
```

**Analysis.** `hashCode` now comes from `x` and `y`, so two equal points go to the *same* bucket. That's why `contains` finds the stored point (`true`), and why the set recognizes the duplicate and drops it (`size` stays `1`).

Every step now works. Equal points have equal hash codes, equal hash codes lead to the same bucket, and `equals` confirms the match.

`Objects.hash(x, y)` turns the same field values into the same `int` every time. `equals` then confirms the match within the bucket. What matters is that both methods use the *same fields*.

What if they don't?

- **A field is in `hashCode` but not in `equals`.** That breaks the contract again, because two objects can be equal, yet go to different buckets.
- **A field is in `equals` but not in `hashCode`.** That's safe, because it keeps the contract. But it's slower, because more unequal objects share a bucket.

**See it in action.** The contract also asks that a hash code doesn't change while the object is in use. Suppose an object is already in a `HashSet`, and you change a field that `hashCode` depends on. The set then loses track of the object <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Set.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Set">[6]</abbr></a>:

```java run
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

import static java.lang.IO.println;

class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }

    @Override
    public boolean equals(Object o) {
        if (!(o instanceof Point)) return false;
        Point p = (Point) o;
        return x == p.x && y == p.y;
    }

    @Override
    public int hashCode() {
        return Objects.hash(x, y);
    }
}

public class Main {
    public static void main(String[] args) {
        Set<Point> set = new HashSet<>();
        Point p = new Point(1, 2);
        set.add(p);
        p.x = 5;                                   // change a field used by hashCode
        println(set.contains(p));
        println(set.contains(new Point(1, 2)));
        println(set.size());
    }
}
```

**Output:**
```
false
false
1
```

**Analysis.** The point still sits in the bucket for `(1, 2)`, but its hash code is now the one for `(5, 2)`:

- `contains(p)` looked in the bucket for `(5, 2)`, and found nothing there.
- `contains(new Point(1, 2))` found the right bucket. But `equals` said no, because the stored point is now `(5, 2)`.
- `size()` is still `1`. The object is in the set, but you can't find it by looking it up.

This isn't a bug in `HashSet`. The `Set` API warns that its behavior "is not specified if the value of an object is changed in a manner that affects equals comparisons" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Set.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Set">[6]</abbr></a>. The `Map` API says the same about keys <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Map">[7]</abbr></a>.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Write `equals` and `hashCode` together, from the same fields. Use `Objects.equals` and `Objects.hash`, or let your IDE generate both. Keep them in sync when the fields change.

Never change those fields while the object is in a hash collection. Better still, make them `final`.

The cost is repetitive code that has to stay consistent. The payoff is correct behavior in every hash collection. A [`record`](/synapse/programming-languages/java/core-libraries/enums-and-records) removes the cost entirely. It generates `equals`, `hashCode` and `toString` from its components, which are `final`.

</div>

---

## 5. Mental-model summary

| Principle | Consequence |
|---|---|
| The default `equals`/`hashCode` are identity-based | Value-equal objects compare `false` and don't dedup in collections |
| Override `equals(Object)` (with `@Override`) for value equality | `equals(Point)` only overloads — collections ignore it; `==` stays identity |
| Contract: equal objects must have equal hash codes | `equals` without `hashCode` breaks `HashSet`/`HashMap` |
| A hash collection hashes to a bucket, then `.equals` within it | Wrong hash → wrong bucket → present object reported absent, duplicates added |
| Generate both from the same fields (`Objects.hash`/`equals`) | Consistent hash + equality; a `record` generates them for free |
| A hash code must not change while the object is in a hash collection | Changing a hashed field loses the object; keep those fields `final` |

## 6. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `a.equals(b)` is `false` for two objects with the same fields | the class does not override `equals` | override `equals(Object)` |
| A `HashSet` or `HashMap` can't find an object it contains | `equals` overridden, `hashCode` not | add a `hashCode` over the same fields |
| Duplicates appear in a `Set` of "equal" objects | the same inconsistent `hashCode` | override it to match `equals` |
| `method does not override or implement a method from a supertype` on `equals` | the parameter type is not `Object` | declare `equals(Object o)` |
| Your `equals` works directly but collections ignore it | `equals(YourType)` overloads instead of overriding | `equals(Object o)` with `@Override` |
| Equal objects hash differently | `equals` and `hashCode` use different fields | use the *same* fields in both |
| An object in a `HashSet` is no longer found after an update | a field used by `hashCode` changed while it was in the set | never change those fields; remove, change, re-add; or make them `final` |
| Lots of boilerplate to keep in sync | hand-written methods | `Objects.equals`/`Objects.hash`, an IDE generator, or a `record` |
| `servers[Math.abs(key.hashCode()) % n]` throws `ArrayIndexOutOfBoundsException` for one rare key | that key's hash is `Integer.MIN_VALUE`, and `Math.abs` returns it unchanged, still negative | use `Math.floorMod(key.hashCode(), n)` or `(key.hashCode() & 0x7FFFFFFF) % n`, and never switch formulas once data is placed |

</div>

**Go deeper:** [Chapter 6 of *Why Does 120 + 10 = -126 in Java?!*](/synapse/programming-languages/java/deep-dives/byte-overflow-and-twos-complement#chapter-6-the-same-cliff-at-32-bits) builds that crash from a real `String` key, and fixes it two ways. Its lab lets you type keys and watch which server each formula picks.

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "Point has no equals override. What do the two lines print?", "input": "class Point {\n    final int x, y;\n    Point(int x, int y) { this.x = x; this.y = y; }\n}\n\nSystem.out.println(new Point(1, 2) == new Point(1, 2));\nSystem.out.println(new Point(1, 2).equals(new Point(1, 2)));", "lang": "java", "options": ["false true", "false false", "true true"], "answer": "false false"}
```

```quiz
{"prompt": "Point has a correct hashCode, and this equals with no @Override. What does it print?", "input": "class Point {\n    // fields, constructor, a correct hashCode()\n    public boolean equals(Point p) { … }\n}\n\nSet<Point> set = new HashSet<>();\nset.add(new Point(1, 2));\nSystem.out.println(set.contains(new Point(1, 2)));", "lang": "java", "options": ["false", "true", "It does not compile"], "answer": "false"}
```

```quiz
{"prompt": "Point overrides equals(Object) but not hashCode. What is set.size()?", "input": "Set<Point> set = new HashSet<>();\nset.add(new Point(1, 2));\nset.add(new Point(1, 2));", "lang": "java", "options": ["1", "It throws", "2"], "answer": "2"}
```

```quiz
{"prompt": "Point has matching equals and hashCode over x and y. p is added to a HashSet, then p.x changes. What does set.contains(p) print?", "options": ["false", "true", "It throws ConcurrentModificationException"], "answer": "false"}
```

---

## 📚 Sources

1. `java.lang.Object.equals(Object)`, Java SE 25 API (identity; the equivalence-relation contract; "It is generally necessary to override the hashCode method") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)</a>
2. `java.util.List.contains(Object)`, Java SE 25 API ("such that `Objects.equals(o, e)`") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html#contains(java.lang.Object)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html#contains(java.lang.Object)</a>
3. *The Java Language Specification, Java SE 25*, Section 9.6.4.4 "@Override" (the `equals(Foo)` example) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.6.4.4" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.6.4.4</a>
4. `java.lang.Object.hashCode()`, Java SE 25 API (the general contract of `hashCode`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#hashCode()" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#hashCode()</a>
5. `java.util.Objects.hash(Object...)` and `Objects.equals(Object, Object)`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Objects.html#hash(java.lang.Object...)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Objects.html#hash(java.lang.Object...)</a>
6. `java.util.Set`, Java SE 25 API ("Great care must be exercised if mutable objects are used as set elements") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Set.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Set.html</a>
7. `java.util.Map`, Java SE 25 API ("great care must be exercised if mutable objects are used as map keys") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. For the [Section 1](#1-default-equals-is-identity) `Point` (no overrides), predict `new Point(1,2).equals(new Point(1,2))`.
2. Add a correct `equals` but **no** `hashCode`. Put one `Point(1,2)` in a `HashSet`. Then predict `contains(new Point(1,2))`, and predict `size()` after you add a second equal point.
3. Add `hashCode` with `Objects.hash(x, y)`, and predict the same two values again.
4. Suppose you override `equals` with a `Point` parameter (instead of `Object`). Explain why the set would still be broken, even *with* a `hashCode`.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**The four predictions at a glance**

| `Point` has | `equals` on two `Point(1,2)` | `contains` | `size()` after a second equal point | Proof |
|---|---|---|---|---|
| no overrides | `false` | — | — | [Section 1](#1-default-equals-is-identity) |
| `equals(Object)`, no `hashCode` | `true` | `false` | `2` | [Section 3](#3-the-hashcode-contract) |
| `equals(Object)` and `hashCode` | `true` | `true` | `1` | [Section 4](#4-generating-both-correctly) |
| `equals(Point)` and `hashCode` | `true` (the overload runs) | `false` | `2` | [Section 2](#2-overriding-equals-for-value-equality) |

**1. No overrides.** `false`. The inherited `equals` checks identity, and these are two objects.

**2. `equals` but no `hashCode`.** The two equal points have different identity hash codes, so the set looks in the wrong bucket. `contains` is `false`. The set also stores the "duplicate", so `size()` is `2`.

**3. With `hashCode` from `Objects.hash(x, y)`.** Equal points now go to the same bucket, and `equals` confirms the match. `contains` is `true`, and `size()` stays `1`.

Here are questions 2 and 3 side by side:

```java run
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

import static java.lang.IO.println;

class EqualsOnly {
    int x, y;
    EqualsOnly(int x, int y) { this.x = x; this.y = y; }

    @Override
    public boolean equals(Object o) {
        if (!(o instanceof EqualsOnly)) return false;
        EqualsOnly p = (EqualsOnly) o;
        return x == p.x && y == p.y;
    }
}

class Both {
    int x, y;
    Both(int x, int y) { this.x = x; this.y = y; }

    @Override
    public boolean equals(Object o) {
        if (!(o instanceof Both)) return false;
        Both p = (Both) o;
        return x == p.x && y == p.y;
    }

    @Override
    public int hashCode() {
        return Objects.hash(x, y);
    }
}

public class Main {
    public static void main(String[] args) {
        Set<EqualsOnly> a = new HashSet<>();
        a.add(new EqualsOnly(1, 2));
        println("equals only:   contains " + a.contains(new EqualsOnly(1, 2)));
        a.add(new EqualsOnly(1, 2));
        println("equals only:   size " + a.size());

        Set<Both> b = new HashSet<>();
        b.add(new Both(1, 2));
        println("with hashCode: contains " + b.contains(new Both(1, 2)));
        b.add(new Both(1, 2));
        println("with hashCode: size " + b.size());
    }
}
```

**Output:**
```
equals only:   contains false
equals only:   size 2
with hashCode: contains true
with hashCode: size 1
```

**4. `equals(Point)` instead of `equals(Object)`.** That method **overloads** `equals`. It doesn't override it.

A `HashSet` calls `equals(Object)`, which is still the inherited identity check. The matching hash codes lead the set to the right bucket, but the identity check then says "different". So `contains` is `false`. The [Section 2](#2-overriding-equals-for-value-equality) example runs exactly this case.

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
