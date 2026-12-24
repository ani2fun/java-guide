---
title: Sets & Maps
summary: A Set stores unique elements, and a Map stores key→value pairs. HashSet and HashMap give constant-time membership and lookup by scattering entries into buckets, trading order for speed. The Tree* versions keep keys sorted, and the LinkedHash* versions keep insertion order. Covers updating, removing and iterating a map, the getOrDefault counting idiom, and the get-returns-null unboxing trap, all with verified output.
prereqs: []
---

# Sets & Maps — Uniqueness and Lookup

A [`List`](/synapse/programming-languages/java/core-libraries/the-collections-framework) keeps things in order and allows duplicates. Two other kinds of container cover most of what's left:

- A **`Set`** stores *unique* elements. In its hash-based form, it answers "is this in here?" in about constant time.
- A **`Map`** stores *key → value* pairs. In its hash-based form, it answers "what's the value for this key?" equally fast.

Both come in three forms:

- hash-based, which is fast but unordered: `HashSet`, `HashMap`
- tree-based, which keeps the keys sorted: `TreeSet`, `TreeMap`
- linked, which keeps the order you inserted them: `LinkedHashSet`, `LinkedHashMap`

The hash versions get their speed by **hashing** entries into buckets (small groups). That's why the `hashCode` contract in the next lesson matters.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- A **`Set`** stores unique elements, and a **`Map`** stores key→value pairs.
- The hash forms find things in about constant time by **hashing into buckets**. They trade order for speed.
- `Tree*` keeps keys sorted, and `LinkedHash*` keeps insertion order.

</div>

This lesson builds on [the Collections Framework](/synapse/programming-languages/java/core-libraries/the-collections-framework), and on the danger of [`null`-unboxing](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model). Every output below came from compiling and running the code on Java 25.

**You'll be able to:** predict a set's size and `contains` results after duplicate adds, and say when a duplicate throws instead; pick `HashSet`, `LinkedHashSet` or `TreeSet` by the iteration order you need, and explain why `HashSet` order is never a contract; store, update, remove and iterate a map's entries, and predict what `get` returns for a missing key; write the counting idiom, and explain why `get(k) + 1` throws on a new key.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [`Set`: unique elements](#1-set-unique-elements)
2. [Three flavors: hashed, sorted, insertion-ordered](#2-three-flavors-hashed-sorted-insertion-ordered)
3. [`Map`: key → value](#3-map-key--value)
4. [The counting idiom](#4-the-counting-idiom)
5. [Mental-model summary](#5-mental-model-summary)
6. [Gotcha checklist](#6-gotcha-checklist)
7. [Check yourself](#-check-yourself)
8. [Sources](#-sources)

---

## 1. `Set`: unique elements

A `Set` holds each element at most once <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Set.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Set">[1]</abbr></a>. If you add a duplicate, nothing changes. In a `HashSet`, `contains` tells you whether an element is present in constant time, on average.

```java run viz=hashmap:seen
import java.util.Set;
import java.util.HashSet;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Set<String> seen = new HashSet<>();
        seen.add("a");
        seen.add("b");
        seen.add("a");
        println(seen.size());
        println(seen.contains("a"));
        println(seen.contains("z"));
    }
}
```

**Output:**
```
2
true
false
```

```d2
direction: right

key: "element  \"a\"" {
  shape: oval
}
hashfn: "hashCode() % 4" {
  shape: rectangle
}
buckets: "HashSet buckets" {
  grid-rows: 4
  b0: "0:  (empty)"
  b1: "1:  \"a\""
  b2: "2:  \"b\""
  b3: "3:  (empty)"
}

key -> hashfn
hashfn -> buckets.b1: "97 % 4 = 1"
```

**Analysis.** We added `"a"` twice, and the size stayed at `2`, because the second `add` found `"a"` already there and did nothing. `contains` returned `true` for a member and `false` for a non-member. Neither call had to scan the whole set.

The diagram shows why it's fast. An element's **hash code** is a number that Java computes from its contents: `"a"` gives `97`, and `"b"` gives `98`.

The hash code picks a **bucket**, so `contains` looks in one bucket, not at every element. (The diagram is simplified to 4 buckets. A new `HashSet` starts with 16 <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashSet.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.HashSet">[2]</abbr></a>.)

Concretely, a `HashSet` keeps an array of buckets <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashSet.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.HashSet">[2]</abbr></a>. To add an element or look one up, it computes the element's `hashCode`, turns that into a bucket index, and checks only that bucket.

- So `add` and `contains` take constant time, "assuming the hash function disperses the elements properly among the buckets" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashSet.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.HashSet">[2]</abbr></a>. By contrast, `List.contains` scans every element, which is O(n).
- You get uniqueness for free. If an element lands in a bucket that isn't empty, `HashSet` compares it with `.equals`, and drops it if an equal one is already there.

**See it in action.** A set doesn't always ignore a duplicate. `Set.of(...)` builds an unmodifiable set, and it **rejects** duplicates when you create it <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Set.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Set, Unmodifiable Sets">[1]</abbr></a>:

```java run
import java.util.Set;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Set<String> fixed = Set.of("a", "b");
        println(fixed.contains("a"));
        Set<String> twice = Set.of("a", "a");
    }
}
```

**Output** *(prints one line, then a thrown exception):*
```
true
Exception in thread "main" java.lang.IllegalArgumentException: duplicate element: a
```

`Map.of` does the same for a repeated key: `duplicate key: k`. Like `List.of`, both give you something unmodifiable, so if you call `add` or `put` on it, it throws `UnsupportedOperationException`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use a `Set` when you need uniqueness, or a fast answer to "have I seen this?" or "is this allowed?". Use a `HashSet` by default. Use `Set.of` only for fixed values that you know are distinct.

The cost is that you lose order, and use a little more memory per element. The payoff is that `contains` takes constant time, instead of the O(n) scan that `List.contains` does.

</div>

If you store a type in a `HashSet`, that type must define `hashCode` and `equals` together. Otherwise, equal objects can land in different buckets. [equals & hashCode](/synapse/programming-languages/java/core-libraries/equals-and-hashcode) covers that contract.

---

## 2. Three flavors: hashed, sorted, insertion-ordered

The same `Set` interface has three implementations. They differ in **iteration order**, which is the order in which a for-each visits the elements:

- `HashSet`: no promised order
- `TreeSet`: sorted
- `LinkedHashSet`: insertion order

```java run
import java.util.*;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Set<Integer> hash = new HashSet<>();
        Set<Integer> tree = new TreeSet<>();
        Set<Integer> linked = new LinkedHashSet<>();
        for (int x : new int[]{3, 1, 2, 1}) {
            hash.add(x); tree.add(x); linked.add(x);
        }
        println("tree:   " + tree);
        println("linked: " + linked);
        println("hash:   " + hash);
    }
}
```

**Output:**
```
tree:   [1, 2, 3]
linked: [3, 1, 2]
hash:   [1, 2, 3]
```

**Analysis.** All three dropped the duplicate `1`, so each one holds `{1, 2, 3}`. But the *order* differs:

- `TreeSet` printed sorted order: `[1, 2, 3]`.
- `LinkedHashSet` printed insertion order: `[3, 1, 2]`.
- `HashSet` printed `[1, 2, 3]` **here**, by accident. The hash code of an `Integer` is its own value <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html#hashCode()" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, Integer.hashCode()">[3]</abbr></a>, so small numbers land in buckets in numeric order.

The `java.util.*` import brings in every class of the package at once.

Each implementation stores its elements differently:

- `TreeSet` keeps elements in a sorted tree, with "guaranteed log(n) time cost" for `add`, `remove` and `contains` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeSet.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.TreeSet">[4]</abbr></a>.
- `LinkedHashSet` is a `HashSet` plus "a doubly-linked list running through all of its entries" in insertion order <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedHashSet.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.LinkedHashSet">[5]</abbr></a>. It still takes constant time.
- `HashSet` is the plain bucket array. Its API "makes no guarantees as to the iteration order", not even that the order stays the same over time <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashSet.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.HashSet">[2]</abbr></a>.

**See it in action.** The `hash: [1, 2, 3]` line is a trap, because it looks like order. With strings, the order is neither sorted nor the insertion order:

```java run
import java.util.*;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Set<String> hash = new HashSet<>();
        Set<String> linked = new LinkedHashSet<>();
        for (String s : new String[]{"pear", "fig", "apple", "kiwi"}) {
            hash.add(s); linked.add(s);
        }
        println("linked: " + linked);
        println("hash:   " + hash);
    }
}
```

**Output:**
```
linked: [pear, fig, apple, kiwi]
hash:   [apple, pear, kiwi, fig]
```

The `HashSet` order comes from the hash codes of the strings. This run on JDK 25 printed `apple, pear, kiwi, fig`. Another JDK, or more elements, may print another order.

A `TreeSet` has a trap of its own, because it must compare its elements. If a class has no natural ordering, the first `add` fails <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeSet.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.TreeSet">[4]</abbr></a>:

```java run
import java.util.Set;
import java.util.TreeSet;

import static java.lang.IO.println;

class Player {
    String name;

    Player(String name) {
        this.name = name;
    }
}

public class Main {
    public static void main(String[] args) {
        Set<Player> players = new TreeSet<>();
        players.add(new Player("Ada"));
        println(players.size());
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.lang.ClassCastException: class Player cannot be cast to class java.lang.Comparable (Player is in unnamed module of loader 'app'; java.lang.Comparable is in module java.base of loader 'bootstrap')
```

The fix is the one that you used for [sorting a list](/synapse/programming-languages/java/core-libraries/the-collections-framework): implement `Comparable`, or pass a `Comparator` to the `TreeSet` constructor.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Pick the implementation by the order you need:

- `HashSet` when order doesn't matter (the fastest)
- `TreeSet` when you need to visit elements in sorted order (O(log n), and you must be able to compare the elements)
- `LinkedHashSet` when you need insertion order (a little more memory)

The cost of `Tree` or `Linked` is speed or memory. The cost of assuming that `HashSet` is ordered is a bug that stays hidden until the data changes.

</div>

---

## 3. `Map`: key → value

A `Map` connects each unique **key** to a **value**, and "each key can map to at most one value" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Map">[6]</abbr></a>. These are its main methods:

- `put` stores a value under a key.
- `get` returns the value for a key.
- `containsKey` tells you whether a key is present.
- `getOrDefault` returns the value, or a fallback if the key is absent.

You get the same three forms (hashed, sorted and linked): `HashMap`, `TreeMap`, `LinkedHashMap`.

```java run viz=hashmap:ages
import java.util.Map;
import java.util.HashMap;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> ages = new HashMap<>();
        ages.put("Ada", 36);
        ages.put("Linus", 54);
        println(ages.get("Ada"));
        println(ages.getOrDefault("Zoe", 0));
        println(ages.containsKey("Linus"));
        println(ages.get("Zoe"));
    }
}
```

**Output:**
```
36
0
true
null
```

```mermaid
classDiagram
  class Map { <<interface>> }
  class HashMap
  class TreeMap
  class LinkedHashMap
  Map <|.. HashMap
  Map <|.. TreeMap
  Map <|.. LinkedHashMap
```

**Analysis.**

- `get("Ada")` returned the stored `36`.
- `getOrDefault("Zoe", 0)` returned the fallback `0`, because `"Zoe"` is absent.
- `containsKey("Linus")` is `true`.
- Watch the last line. When a **key is missing, `get` returns `null`**, not a default. That's what `get("Zoe")` did.

A `HashMap` finds a value by hashing the key into a bucket, exactly as a `HashSet` hashes its elements. `Map<String, Integer>` names two types: first the type of the keys, and then the type of the values.

You can also update a map, remove from it, and walk through its entries. A `Map` isn't itself a collection, but it gives you three views that are <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Map">[6]</abbr></a>:

- `keySet()`, the set of keys
- `values()`, the collection of values
- `entrySet()`, the set of key-value pairs, each one a `Map.Entry` with `getKey()` and `getValue()`

```java run
import java.util.Map;
import java.util.TreeMap;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> stock = new TreeMap<>();
        stock.put("pear", 4);
        stock.put("apple", 7);
        println(stock.put("pear", 9));
        println(stock.remove("apple"));
        stock.put("fig", 2);
        for (Map.Entry<String, Integer> e : stock.entrySet()) {
            println(e.getKey() + " -> " + e.getValue());
        }
        println(stock.keySet());
        println(stock.values());
    }
}
```

**Output:**
```
4
7
fig -> 2
pear -> 9
[fig, pear]
[2, 9]
```

**Analysis.**

- `put("pear", 9)` found an existing key, so it **replaced** the value and returned the previous one, `4` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html#put(K,V)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, Map.put">[7]</abbr></a>.
- `remove("apple")` deleted the entry and returned its value, `7`.
- The for-each over `entrySet()` visited every pair. A `TreeMap` visits keys in sorted order <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeMap.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.TreeMap">[8]</abbr></a>, so `fig` came before `pear`.

`get` returns the value for the key, or `null` when the key is absent. A `HashMap` may also store `null` as a value, so "a return value of null does not necessarily indicate that the map contains no mapping for the key" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html#get(java.lang.Object)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, Map.get">[9]</abbr></a>. `getOrDefault` and `containsKey` exist so that you can handle a missing key explicitly.

**See it in action.** A missing key gives you `null`. So if you assign the result of `get` straight to a primitive, Java unboxes `null` and throws:

```java run
import java.util.Map;
import java.util.HashMap;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> m = new HashMap<>();
        int age = m.get("missing");
        println(age);
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.lang.Integer.intValue()" because the return value of "java.util.Map.get(Object)" is null
```

`m.get("missing")` returned `null`, because there's no such key. When we assigned it to an `int`, Java tried to unbox `null`, which is the [null-unboxing `NullPointerException`](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model) <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.8" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 5.1.8">[10]</abbr></a>. The map didn't fail. The *hidden unboxing of a `null`* did.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Always assume that `Map.get` may return `null`. When a key may be absent, use `getOrDefault(key, fallback)` or `containsKey`. Never assign the result of `get` straight to a primitive. When you need both keys and values, walk through `entrySet()`.

The cost is a fallback value or an extra check. The payoff is that a failed lookup never surprises you with a `NullPointerException`.

</div>

---

## 4. The counting idiom

The most common `Map` task is counting how often things occur. With `getOrDefault`, it takes one line: read the current count (`0` for a new key), add one, and put it back.

```java run viz=hashmap:counts
import java.util.Map;
import java.util.HashMap;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String text = "a b a c b a";
        Map<String, Integer> counts = new HashMap<>();
        for (String word : text.split(" ")) {
            counts.put(word, counts.getOrDefault(word, 0) + 1);
        }
        println(counts.get("a"));
        println(counts.get("b"));
        println(counts.get("c"));
    }
}
```

**Output:**
```
3
2
1
```

**Analysis.** For each word, `getOrDefault(word, 0)` returned the count so far (`0` the first time a word appeared). `+ 1` increased it, and `put` stored it over the old value. The result is a frequency table: `a` three times, `b` twice, and `c` once.

`getOrDefault(k, d)` returns the value for `k`, or `d` if `k` is absent <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Map">[6]</abbr></a>. So the first occurrence reads `0`, and every later one reads the count so far. One expression covers both cases: "start at zero the first time" and "add one every time after that".

**See it in action.** If you drop the default and use `get`, the *first* occurrence of each word reads `null`, unboxes it, and throws:

```java run
import java.util.Map;
import java.util.HashMap;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> counts = new HashMap<>();
        for (String word : "a b a".split(" ")) {
            counts.put(word, counts.get(word) + 1);
        }
        println(counts);
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.lang.Integer.intValue()" because the return value of "java.util.Map.get(Object)" is null
```

The `getOrDefault(..., 0)` isn't decoration. It supplies the starting value that makes the count work.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Count with `map.put(k, map.getOrDefault(k, 0) + 1)`. Once you have the method references of [Lambdas](/synapse/programming-languages/java/robust-oop/nested-and-anonymous-classes-and-lambdas), `merge(k, 1, Integer::sum)` does the same in one call.

The cost of the `getOrDefault` form is that it's a little longer. The payoff is that it uses only what you know so far, and it states "the default for a new key" explicitly.

</div>

---

## 5. Mental-model summary

| Principle | Consequence |
|---|---|
| A `Set` holds unique elements; a `Map` holds key→value | A duplicate `add` changes nothing; `put` on an existing key replaces its value |
| `Set.of` and `Map.of` are unmodifiable, and reject duplicates | A repeated element or key throws `IllegalArgumentException` at creation |
| Hashing into buckets gives constant-time membership and lookup | `HashSet` and `HashMap` are fast but **unordered**; never rely on their order |
| `Tree*` keep keys sorted; `LinkedHash*` keep insertion order | Choose by the order you need; `Tree*` needs comparable keys |
| A map offers `keySet()`, `values()` and `entrySet()` views | Walk `entrySet()` for keys and values together |
| `Map.get` returns `null` for an absent key | Use `getOrDefault` or `containsKey`; don't assign `get` into a primitive |
| Counting: `put(k, getOrDefault(k, 0) + 1)` | The `0` default seeds a new key; plain `get` throws on first sight |

## 6. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `NullPointerException … the return value of "java.util.Map.get(Object)" is null` | the key was absent, and `get`'s `null` was unboxed | `getOrDefault`, or `containsKey` first; or keep the result an `Integer` |
| Counting throws on the first occurrence of a word | `get(k) + 1` on a new key | `getOrDefault(k, 0) + 1` |
| A `HashSet` or `HashMap` "lost" its order | it never had one | `LinkedHash*` for insertion order, `Tree*` for sorted |
| A test assumes `HashSet` iterates in sorted order | a coincidence for small `Integer`s | never depend on hash order |
| `ClassCastException: … cannot be cast to class java.lang.Comparable` on a `TreeSet` or `TreeMap` | the element or key class has no natural ordering | implement `Comparable`, or pass a `Comparator` |
| `IllegalArgumentException: duplicate element` or `duplicate key` | a repeated value in `Set.of` or `Map.of` | remove the repeat, or build a `HashSet` or `HashMap` |
| `UnsupportedOperationException` on `add` or `put` | the set or map came from `Set.of` or `Map.of` | copy it: `new HashSet<>(…)`, `new HashMap<>(…)` |
| A value changed without warning | `put` on an existing key replaces the old value | check `containsKey`, or use the value `put` returns |
| Duplicate elements "disappeared" from a `Set` | sets are unique by design | a `List`, or a `Map` of counts |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "What is set.size()?", "input": "Set<String> set = new HashSet<>();\nset.add(\"x\");\nset.add(\"y\");\nset.add(\"x\");\nset.add(\"z\");\nset.add(\"y\");", "lang": "java", "options": ["5", "3", "2"], "answer": "3"}
```

```quiz
{"prompt": "You need a set that iterates in the order elements were first added. Which implementation?", "options": ["LinkedHashSet", "HashSet", "TreeSet"], "answer": "LinkedHashSet"}
```

```quiz
{"prompt": "What does the last line return?", "input": "Map<String, Integer> m = new HashMap<>();\nm.put(\"k\", 1);\nm.put(\"k\", 2);", "lang": "java", "options": ["null", "2", "1"], "answer": "1"}
```

```quiz
{"prompt": "What does the second line do?", "input": "Map<String, Integer> m = new HashMap<>();\nint n = m.get(\"a\");", "lang": "java", "options": ["n is 0", "It throws NullPointerException", "It does not compile"], "answer": "It throws NullPointerException"}
```

---

## 📚 Sources

1. `java.util.Set`, Java SE 25 API ("Unmodifiable Sets": duplicates "result in IllegalArgumentException") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Set.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Set.html</a>
2. `java.util.HashSet`, Java SE 25 API (no iteration-order guarantee; constant time "assuming the hash function disperses the elements properly") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashSet.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashSet.html</a>
3. `java.lang.Integer.hashCode()`, Java SE 25 API ("equal to the primitive int value") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html#hashCode()" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html#hashCode()</a>
4. `java.util.TreeSet`, Java SE 25 API ("guaranteed log(n) time cost"; elements "must implement the Comparable interface") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeSet.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeSet.html</a>
5. `java.util.LinkedHashSet`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedHashSet.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedHashSet.html</a>
6. `java.util.Map`, Java SE 25 API (one value per key; the three collection views; `getOrDefault`; "Unmodifiable Maps") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html</a>
7. `java.util.Map.put(K, V)`, Java SE 25 API ("Returns: the previous value associated with key") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html#put(K,V)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html#put(K,V)</a>
8. `java.util.TreeMap`, Java SE 25 API ("sorted according to the natural ordering of its keys") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeMap.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeMap.html</a>
9. `java.util.Map.get(Object)`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html#get(java.lang.Object)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html#get(java.lang.Object)</a>
10. *The Java Language Specification, Java SE 25*, Section 5.1.8 "Unboxing Conversion" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.8" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.8</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Predict the size of a `Set<String>` after you add `"x"`, `"y"`, `"x"`, `"z"`, `"y"`.
2. Add `5, 3, 5, 1` to a `TreeSet`, a `LinkedHashSet` and a `HashSet`, and print each one. Predict the three lines first.
3. For `Map<String,Integer> m = new HashMap<>();`, predict what `System.out.println(m.get("a"));` prints. Then predict what `int n = m.get("a");` does instead.
4. Fix the counting loop `m.put(w, m.get(w) + 1)` so that it doesn't throw.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. The set size**

If you add `"x"`, `"y"`, `"x"`, `"z"`, `"y"`, the size is `3`. A set ignores an element that it already holds, so the second `"x"` and `"y"` change nothing.

**2. The three sets of `5, 3, 5, 1`**

| Set | Prints | Order rule |
|---|---|---|
| `TreeSet` | `[1, 3, 5]` | sorted |
| `LinkedHashSet` | `[5, 3, 1]` | insertion order |
| `HashSet` | `[1, 3, 5]` on JDK 25 | no promised order: this is the small-`Integer` accident of [Section 2](#2-three-flavors-hashed-sorted-insertion-ordered) |

```java run
import java.util.HashSet;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;
import java.util.TreeSet;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Set<String> letters = new HashSet<>(List.of("x", "y", "z"));
        letters.add("x");
        letters.add("y");
        println("size: " + letters.size());

        List<Integer> nums = List.of(5, 3, 5, 1);
        println("TreeSet       " + new TreeSet<>(nums));
        println("LinkedHashSet " + new LinkedHashSet<>(nums));
        println("HashSet       " + new HashSet<>(nums));
    }
}
```

**Output:**
```
size: 3
TreeSet       [1, 3, 5]
LinkedHashSet [5, 3, 1]
HashSet       [1, 3, 5]
```

**3. `m.get("a")` on an empty map**

- `println(m.get("a"))` prints `null`. A missing key gives you `null`, not an error.
- `int n = m.get("a");` throws `NullPointerException`, because Java tries to unbox that `null` into an `int`.

**4. The fixed counting loop**

`m.get(w)` is `null` the first time a word appears, and `null + 1` throws. Use a default for a missing key:

```java run
import java.util.HashMap;
import java.util.Map;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> m = new HashMap<>();
        for (String w : new String[] {"a", "b", "a"}) {
            m.put(w, m.getOrDefault(w, 0) + 1);
        }
        println(m);
    }
}
```

**Output:**
```
{a=2, b=1}
```

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
