---
title: Sets & Maps
summary: A Set stores unique elements, and a Map stores key→value pairs. HashSet and HashMap give constant-time membership and lookup by scattering entries into buckets, trading order for speed. The Tree* versions keep keys sorted, and the LinkedHash* versions keep insertion order. Covers updating, removing and iterating a map, the getOrDefault counting idiom, and the get-returns-null unboxing trap, all with verified output.
prereqs: []
---

# Sets & Maps — Uniqueness and Lookup

A [`List`](/synapse/programming-languages/java/core-libraries/the-collections-framework) keeps things in order and allows duplicates. Two other shapes cover most of what's left:

- a **`Set`** stores *unique* elements and answers "is this in here?" in about constant time;
- a **`Map`** stores *key → value* associations and answers "what's the value for this key?" just as fast.

Both come in three forms:

- hash-based, fast but unordered: `HashSet`, `HashMap`;
- tree-based, with keys sorted: `TreeSet`, `TreeMap`;
- linked, with insertion order kept: `LinkedHashSet`, `LinkedHashMap`.

The hash versions get their speed from **hashing** entries into buckets. That mechanism is why the next lesson's `hashCode` contract matters.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- A **`Set`** stores unique elements; a **`Map`** stores key→value.
- Hash forms give about constant-time lookup by **hashing into buckets**, trading order for speed.
- `Tree*` keeps keys sorted; `LinkedHash*` keeps insertion order.

</div>

This builds on [the Collections Framework](/synapse/programming-languages/java/core-libraries/the-collections-framework) and the [`null`-unboxing](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model) hazard. Every output below was produced by compiling and running the code on Java 25.

**You'll be able to:** predict a set's size and `contains` results after duplicate adds, and say when a duplicate throws instead; pick `HashSet`, `LinkedHashSet` or `TreeSet` by the iteration order you need, and explain why `HashSet` order is never a contract; store, update, remove and iterate a map's entries, and predict what `get` returns for a missing key; write the counting idiom, and explain why `get(k) + 1` throws on a new key.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How to read the "The idea" boxes.** Each one is built in three moves:

1. **The mechanics** — what the compiler and the JVM *do*.
2. **A concrete bite** — a specific, runnable failure (often a real compiler error), shown so the trap is visible.
3. **The earned rule** — the decision heuristic, now justified rather than asserted, plus its cost.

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

A `Set` holds each element at most once <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Set.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Set">[1]</abbr></a>. Adding a duplicate changes nothing, and `contains` answers membership in constant time on average.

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

**Analysis.** Adding `"a"` twice left the size at `2`, because the second `add` found `"a"` already present and did nothing. `contains` returned `true` for a member and `false` for a non-member, each without scanning the whole set.

The diagram shows why it's fast. An element's **hash code** is a number computed from its contents: `"a"` gives `97`, and `"b"` gives `98`. The hash code picks a **bucket**, so a membership check looks in one bucket, not at every element. (The diagram is simplified to 4 buckets. A new `HashSet` starts with 16 <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashSet.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.HashSet">[2]</abbr></a>.)

**The idea.**
*The mechanics.* A `HashSet` keeps an array of buckets <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashSet.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.HashSet">[2]</abbr></a>. To add or look up an element, it computes the element's `hashCode`, maps that to a bucket index, and checks only that bucket.

- So `add` and `contains` take constant time, "assuming the hash function disperses the elements properly among the buckets" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashSet.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.HashSet">[2]</abbr></a>. A `List.contains` scans every element: O(n).
- Uniqueness comes for free: an element that lands in an occupied bucket is compared with `.equals`, and dropped if an equal one is already there.

*Concrete bite.* Uniqueness doesn't always mean "a duplicate is ignored". `Set.of(...)` builds an unmodifiable set, and it **rejects** duplicates at creation <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Set.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Set, Unmodifiable Sets">[1]</abbr></a>:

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

`Map.of` does the same for a repeated key: `duplicate key: k`. Like `List.of`, both are unmodifiable, so calling `add` or `put` on them throws `UnsupportedOperationException`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Use a `Set` when you need uniqueness or fast membership tests: "have I seen this?", "is this allowed?". Reach for a `HashSet` by default. Use `Set.of` only for fixed values you know are distinct.

The cost is losing order, plus a small overhead per element. The payoff is membership in constant time instead of the O(n) scan a `List.contains` does.

</div>

A type stored in a `HashSet` must define `hashCode` and `equals` together, or equal objects land in different buckets. That contract is the subject of [equals & hashCode](/synapse/programming-languages/java/core-libraries/equals-and-hashcode).

---

## 2. Three flavors: hashed, sorted, insertion-ordered

The same `Set` interface has three implementations that differ in **iteration order**, the order a for-each visits the elements:

- `HashSet`: no promised order;
- `TreeSet`: sorted;
- `LinkedHashSet`: insertion order.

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

**Analysis.** All three dropped the duplicate `1`, so each holds `{1, 2, 3}`. But the *order* differs:

- `TreeSet` printed sorted: `[1, 2, 3]`.
- `LinkedHashSet` printed insertion order: `[3, 1, 2]`.
- `HashSet` printed `[1, 2, 3]` **here**, by accident. An `Integer`'s hash code is its own value <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html#hashCode()" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, Integer.hashCode()">[3]</abbr></a>, so small numbers land in buckets in numeric order.

The `java.util.*` import brings in every class of the package at once.

**The idea.**
*The mechanics.* Each implementation stores its elements differently:

- `TreeSet` keeps elements in a sorted tree, with "guaranteed log(n) time cost" for `add`, `remove` and `contains` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeSet.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.TreeSet">[4]</abbr></a>.
- `LinkedHashSet` is a `HashSet` plus "a doubly-linked list running through all of its entries" in insertion order <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedHashSet.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.LinkedHashSet">[5]</abbr></a>. It stays constant time.
- `HashSet` is the plain bucket array. Its API "makes no guarantees as to the iteration order", not even that the order stays the same over time <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashSet.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.HashSet">[2]</abbr></a>.

*Concrete bite.* The `hash: [1, 2, 3]` line is a trap dressed up as order. Switch to strings, and the order is neither sorted nor the insertion order:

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

The `HashSet` order comes from the strings' hash codes. This run on JDK 25 printed `apple, pear, kiwi, fig`; another JDK, or more elements, may print another order.

A `TreeSet` has its own trap, because it must compare its elements. A class with no natural ordering fails on the first `add` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeSet.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.TreeSet">[4]</abbr></a>:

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

The fix is the one from [sorting a list](/synapse/programming-languages/java/core-libraries/the-collections-framework): implement `Comparable`, or pass a `Comparator` to the `TreeSet` constructor.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Pick the implementation by the order you need:

- `HashSet` when order doesn't matter (fastest);
- `TreeSet` when you need sorted iteration (O(log n), and the elements must be comparable);
- `LinkedHashSet` when you need insertion order (a little more memory).

`Tree` or `Linked` costs you speed or memory. Assuming `HashSet` is ordered costs you a bug that hides until the data changes.

</div>

---

## 3. `Map`: key → value

A `Map` associates each unique **key** with a **value**, and "each key can map to at most one value" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Map">[6]</abbr></a>. Its main methods:

- `put` stores a value under a key;
- `get` retrieves the value for a key;
- `containsKey` tests whether a key is present;
- `getOrDefault` retrieves, with a fallback for an absent key.

The same hashed, sorted and linked trio applies: `HashMap`, `TreeMap`, `LinkedHashMap`.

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
- The last line is the one to watch: `get("Zoe")` for a **missing key returns `null`**, not a default.

A `Map` finds a value by hashing the key into a bucket, exactly as a `Set` hashes its elements. `Map<String, Integer>` names two types: the keys' type, then the values' type.

A map can also update, remove, and let you walk its entries. A `Map` isn't itself a collection, but it offers three views that are <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Map">[6]</abbr></a>:

- `keySet()`, the set of keys;
- `values()`, the collection of values;
- `entrySet()`, the set of key-value pairs, each a `Map.Entry` with `getKey()` and `getValue()`.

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

- `put("pear", 9)` on an existing key **replaced** the value, and returned the previous one, `4` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html#put(K,V)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, Map.put">[7]</abbr></a>.
- `remove("apple")` deleted the entry and returned its value, `7`.
- The for-each over `entrySet()` visited every pair. A `TreeMap` visits keys in sorted order <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeMap.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.TreeMap">[8]</abbr></a>, so `fig` came before `pear`.

**The idea.**
*The mechanics.* `get` returns the value for the key, or `null` when the key is absent. A `HashMap` may also store `null` as a value, so "a return value of null does not necessarily indicate that the map contains no mapping for the key" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html#get(java.lang.Object)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, Map.get">[9]</abbr></a>. `getOrDefault` and `containsKey` exist to handle absence explicitly.

*Concrete bite.* Because a missing key gives `null`, assigning `get`'s result straight into a primitive unboxes `null` and throws:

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

`m.get("missing")` returned `null`, because there's no such key. Assigning it to an `int` tried to unbox `null`, which is the [null-unboxing `NullPointerException`](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model) <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.8" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 5.1.8">[10]</abbr></a>. The map didn't fail. The *hidden unboxing of a `null`* did.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Treat `Map.get` as possibly returning `null`. Use `getOrDefault(key, fallback)` or `containsKey` when a key may be absent, and never assign `get`'s result straight into a primitive. Walk a map through `entrySet()` when you need both keys and values.

The cost is a fallback value or an extra check. The payoff is no surprise `NullPointerException` from a lookup that missed.

</div>

---

## 4. The counting idiom

The most common `Map` task is counting occurrences, and it takes one line with `getOrDefault`: read the current count (`0` for a new key), add one, and put it back.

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

**Analysis.** For each word, `getOrDefault(word, 0)` returned the running count (`0` the first time a word appeared). `+ 1` incremented it, and `put` stored it back over the old value. The result is a frequency table: `a` three times, `b` twice, and `c` once.

**The idea.**
*The mechanics.* `getOrDefault(k, d)` returns the mapped value, or `d` if `k` is absent <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Map">[6]</abbr></a>. So the first occurrence reads `0`, and every later one reads the count so far. The idiom folds "start at zero on first sight" and "add one on later sights" into one expression.

*Concrete bite.* Drop the default and use `get`, and the *first* occurrence of each word reads `null`, unboxes it, and throws:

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

The `getOrDefault(..., 0)` isn't decoration. It's the seed that makes the count work.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Count with `map.put(k, map.getOrDefault(k, 0) + 1)`. Once you have the method references of [Lambdas](/synapse/programming-languages/java/robust-oop/nested-and-anonymous-classes-and-lambdas), `merge(k, 1, Integer::sum)` does the same in one call.

The `getOrDefault` form costs a little length. The payoff is that it works with only what you know so far, and it makes "the default for a new key" explicit.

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

<details>
<summary>Answers to the 🧪 box at the end of this lesson (predict first, then open)</summary>

**1. The set size**

Adding `"x"`, `"y"`, `"x"`, `"z"`, `"y"` leaves size `3`. A set ignores an element it already holds, so the second `"x"` and `"y"` change nothing.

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

- `println(m.get("a"))` prints `null`: a missing key gives `null`, not an error.
- `int n = m.get("a");` throws `NullPointerException`: Java tries to unbox that `null` into an `int`.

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

1. Predict the size of a `Set<String>` after adding `"x"`, `"y"`, `"x"`, `"z"`, `"y"`.
2. Predict the three lines printed by adding `5, 3, 5, 1` to a `TreeSet`, a `LinkedHashSet` and a `HashSet`, and printing each.
3. For `Map<String,Integer> m = new HashMap<>();`, predict what `System.out.println(m.get("a"));` prints, and what `int n = m.get("a");` does instead.
4. Fix the counting loop `m.put(w, m.get(w) + 1)` so it doesn't throw.

</div>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
