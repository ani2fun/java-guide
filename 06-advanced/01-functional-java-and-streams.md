---
title: Functional Java & the Streams API
summary: A stream is a lazy pipeline over a sequence. filter, map and reduce are composable steps that don't run until a terminal operation pulls them, which separates what to compute from how to iterate. Sorting, flatMap and concat reshape a stream, and reduce, collectors (groupingBy, partitioningBy, toMap) and primitive streams (sum, average) finish it. Optional makes "maybe absent" a type instead of null, and parallel streams trade safety for cores. Gatherers (JDK 24) add intermediate operations of your own, such as windows and running totals. Every behavior is shown with verified output, including a real data race.
prereqs: []
---

# Functional Java & the Streams API — Pipelines Over Data

[Lambdas](/synapse/programming-languages/java/robust-oop/nested-and-anonymous-classes-and-lambdas) turned behavior into a value. The **Streams API** builds on that. With it, you transform a sequence declaratively: you say what you want, not how to loop.

- A **stream** is a *pipeline* of operations over a source, such as `filter`, `map` and `reduce` in a chain. It describes **what** to compute, and the library decides **how** to iterate.
- Pipelines are **lazy**. Nothing runs until a *terminal* operation pulls the data through. So all the steps happen in a single pass, and that pass can stop early.
- **`Optional`** turns "maybe absent" from a [`null` waiting to crash](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model) into a type that you have to handle.
- **Parallel** streams split the work across processor cores. They can be fast when the operations are stateless, and they give wrong results when they share mutable state.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- A **stream** is a pipeline (`filter`/`map`/`reduce`) that describes **what** to compute, not how to iterate.
- Pipelines are **lazy**: nothing runs until a terminal operation pulls the data. You can also combine their steps freely.
- **`Optional`** turns "maybe absent" into a type that you must handle.
- **Parallel** streams split work across cores. They can be fast when stateless, and are dangerous when they share mutable state.

</div>

This lesson builds on [generics](/synapse/programming-languages/java/core-libraries/generics) and [lambdas](/synapse/programming-languages/java/robust-oop/nested-and-anonymous-classes-and-lambdas). Every output below came from compiling and running the code.

**You'll be able to:** write a pipeline that filters, maps, sorts, flattens and collects, predict its result, and window or scan it with a gatherer; choose `reduce`, a collector or a primitive stream for an aggregate, and name the error you get when a key repeats in `toMap`; trace which elements a lazy pipeline touches, and predict when `peek` prints nothing; consume an `Optional` without `get()`, and predict when `orElse` evaluates its argument; explain why a parallel stream that writes shared state gives a wrong count, and rewrite it as a reduction.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [A stream pipeline](#1-a-stream-pipeline)
2. [Sorting, flattening and joining streams](#2-sorting-flattening-and-joining-streams)
3. [`reduce`, collectors and primitive streams](#3-reduce-collectors-and-primitive-streams)
4. [Lazy evaluation](#4-lazy-evaluation)
5. [`Optional`](#5-optional)
6. [Parallel streams and their hazards](#6-parallel-streams-and-their-hazards)
7. [Mental-model summary](#7-mental-model-summary)
8. [Gotcha checklist](#8-gotcha-checklist)
9. [Check yourself](#-check-yourself)
10. [Sources](#-sources)

---

## 1. A stream pipeline

When you call `collection.stream()`, you start a pipeline, which has three parts <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/package-summary.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.stream package summary, &quot;Stream operations and pipelines&quot;">[1]</abbr></a>:

- A **source** supplies the elements: a collection, an array, or a generator.
- **Intermediate** operations (`filter`, `map`) each return a new stream, so you can chain them.
- A **terminal** operation (`collect`) ends the pipeline and produces a result.

```java run viz=array:result
import java.util.List;
import java.util.stream.Collectors;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<String> names = List.of("Ada", "Linus", "Grace", "Bjarne");
        List<String> result = names.stream()
            .filter(n -> n.length() > 3)
            .map(String::toUpperCase)
            .collect(Collectors.toList());
        println(result);
    }
}
```

**Output:**
```
[LINUS, GRACE, BJARNE]
```

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#dbeafe"
    primaryBorderColor: "#3b82f6"
    primaryTextColor: "#1e3a5f"
    lineColor: "#64748b"
---
flowchart LR
  SRC["names.stream()<br/>[Ada, Linus, Grace, Bjarne]"]
  F["filter(length &gt; 3)<br/>[Linus, Grace, Bjarne]"]
  M["map(toUpperCase)<br/>[LINUS, GRACE, BJARNE]"]
  C["collect(toList)<br/>List&lt;String&gt;"]
  SRC -->|"lazy"| F -->|"lazy"| M -->|"terminal: pulls"| C
```

**Analysis.** The pipeline has three steps:

- `filter` kept the names longer than 3 characters, so it dropped `"Ada"`.
- `map` turned each name that was left into upper case.
- `collect(toList())` gathered them into a `List`.

The chain reads like a description: *keep the long names, upper-case them, collect them*. There's no loop, no index and no extra variable. Each lambda or method reference supplies the behavior for one step.

Since Java 16, a stream also has `toList()` as a shorter terminal operation <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.stream.Stream.toList() (since 16)">[2]</abbr></a>. The two differ in one way that can catch you out:

- `Stream.toList()` returns an **unmodifiable** list.
- `Collectors.toList()` makes "no guarantees on the type, mutability, serializability, or thread-safety" of its list <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collectors.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.stream.Collectors.toList()">[3]</abbr></a>.

When you need to add to the result, ask for a specific type of list by name, with `Collectors.toCollection(ArrayList::new)`:

```java run
import java.util.ArrayList;
import java.util.List;
import java.util.stream.Collectors;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<Integer> editable = List.of(3, 1, 2).stream()
            .collect(Collectors.toCollection(ArrayList::new));
        editable.add(4);
        println("toCollection(ArrayList::new): " + editable);
        List<Integer> fixed = List.of(3, 1, 2).stream().toList();
        fixed.add(4);
    }
}
```

**Output** *(prints the first line, then a thrown exception):*
```
toCollection(ArrayList::new): [3, 1, 2, 4]
Exception in thread "main" java.lang.UnsupportedOperationException
```

`stream()` produces a stream object. Each intermediate operation wraps it in another stream that records the operation, but doesn't do anything yet. Only the terminal `collect` sends elements through the whole chain. You write the *what*, and the library takes care of the *how* (the iteration).

**See it in action.** You can use a stream only once, and it isn't a collection. The API says a stream "should be operated on (invoking an intermediate or terminal stream operation) only once" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.stream.Stream">[2]</abbr></a>. If you use it a second time, it throws:

```java run
import java.util.List;
import java.util.stream.Stream;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Stream<String> s = List.of("a", "b").stream();
        println(s.count());
        println(s.count());
    }
}
```

**Output** *(prints `2`, then a thrown exception):*
```
2
Exception in thread "main" java.lang.IllegalStateException: stream has already been operated upon or closed
```

The first `count()` used up the stream. A stream is a *view of a computation*, not data that you can come back to. For a new pipeline, call `stream()` on the list again.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use a stream pipeline when you transform or query a sequence (`filter`/`map`/`collect`). Use an explicit loop when each step has a side effect, or whenever a plain `for` is clearer.

The cost is that you learn a new way of thinking, and that you can use each stream only once.

The payoff is that your code says what it intends, and that you can combine its steps. The library is also free to optimize how it runs them.

</div>

---

## 2. Sorting, flattening and joining streams

Three more operations change the shape of a stream, instead of filtering or transforming single elements <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.stream.Stream">[2]</abbr></a>:

- `sorted()` puts the elements in natural order, while `sorted(comparator)` uses the [`Comparator`](/synapse/programming-languages/java/core-libraries/the-collections-framework) that you pass in.
- `flatMap(f)` replaces each element with the elements of the stream that `f` returns, so nested lists become one flat stream.
- `Stream.concat(a, b)` is a static method that joins two streams: all of `a`, then all of `b`.

`Comparator.comparing(key)` builds a `Comparator` from a function that extracts a sort key. For example, `Comparator.comparing(String::length)` orders strings by their length <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Comparator.html#comparing(java.util.function.Function)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Comparator.comparing(Function)">[4]</abbr></a>.

```java run
import java.util.Comparator;
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<String> names = List.of("Grace", "Ada", "Linus", "Bo");
        println(names.stream().sorted().toList());
        println(names.stream().sorted(Comparator.comparing(String::length)).toList());
        println(names.stream().sorted(Comparator.reverseOrder()).limit(2).toList());
        println(names);
    }
}
```

**Output:**
```
[Ada, Bo, Grace, Linus]
[Bo, Ada, Grace, Linus]
[Linus, Grace]
[Grace, Ada, Linus, Bo]
```

**Analysis.** There are three sorts here, and the source doesn't change:

- `sorted()` used the natural order of `String`.
- `sorted(Comparator.comparing(String::length))` ordered by length. `Grace` and `Linus` both have 5 letters. They kept their original order, because this sort is *stable* for an ordered stream <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.stream.Stream.sorted(Comparator)">[2]</abbr></a>.
- `limit(2)` kept the first two elements of the stream in reverse order.
- The last line printed `names` itself, unchanged. A stream reads its source, but never changes the order in it.

With `flatMap`, a stream takes nested data apart. `map` produces exactly one output element for each input element, so a stream of lists stays a stream of lists. `flatMap` produces *zero or more* for each input:

```java run
import java.util.List;
import java.util.stream.Stream;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<List<Integer>> nested = List.of(List.of(1, 2), List.of(3), List.of());
        List<List<Integer>> mapped = nested.stream().map(l -> l).toList();
        List<Integer> flat = nested.stream().flatMap(List::stream).toList();
        println("map:     " + mapped);
        println("flatMap: " + flat);

        List<String> joined = Stream.concat(Stream.of("a", "b"), Stream.of("c")).toList();
        println("concat:  " + joined);
    }
}
```

**Output:**
```
map:     [[1, 2], [3], []]
flatMap: [1, 2, 3]
concat:  [a, b, c]
```

`flatMap(List::stream)` turned each inner list into a stream, and joined all those streams into one. The empty list added no elements, so it disappeared. `Stream.of(…)` makes a stream from the values that you list, and `concat` ran one stream after the other.

**See it in action.** The `map` line is the trap. It printed `[[1, 2], [3], []]`, which is still three lists. `map` can't flatten anything, because it never changes the number of elements.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Sort inside a pipeline with `sorted(Comparator.comparing(key))`. Flatten nested data with `flatMap`, not `map`. Join two streams with `Stream.concat`.

The cost is that `sorted` must see every element before it passes on the first one, as [Section 4](#4-lazy-evaluation) shows. The payoff is that sorting and flattening become steps in the pipeline, instead of loops around it.

</div>

---

## 3. `reduce`, collectors and primitive streams

Terminal operations turn a stream into a result. `reduce` combines the elements into a single value, with a function that you give it. **Collectors** gather them into structures: a `List`, a joined `String`, or a `Map` of groups.

```java run viz=hashmap:byParity
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<Integer> nums = List.of(1, 2, 3, 4, 5);
        int sum = nums.stream().reduce(0, Integer::sum);
        String joined = nums.stream().map(String::valueOf).collect(Collectors.joining(", "));
        Map<String, List<Integer>> byParity =
            nums.stream().collect(Collectors.groupingBy(n -> n % 2 == 0 ? "even" : "odd"));
        println(sum);
        println(joined);
        println("odd=" + byParity.get("odd"));
        println("even=" + byParity.get("even"));
    }
}
```

**Output:**
```
15
1, 2, 3, 4, 5
odd=[1, 3, 5]
even=[2, 4]
```

**Analysis.** Here are three terminal operations over the same five numbers:

- `reduce(0, Integer::sum)` combined `1..5` into `15`. It started at `0`, and added each element with `sum`.
- `Collectors.joining(", ")` produced `"1, 2, 3, 4, 5"`.
- `Collectors.groupingBy(...)` built a `Map`. Each key is a group (`"odd"`/`"even"`), and its value is the list of elements in that group. It does the same job as [the counting and grouping idioms](/synapse/programming-languages/java/core-libraries/sets-and-maps), in one expression.

`reduce(identity, accumulator)` applies the accumulator again and again, starting from the identity. The API requires that "the `identity` value must be an identity for the accumulator function" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.stream.Stream.reduce(Object, BinaryOperator)">[2]</abbr></a>. In other words, it must change nothing: `0` for a sum, `""` for joining strings.

A `Collector` is a recipe for gathering elements into a container. `groupingBy`, `toList`, `joining`, `counting` and `partitioningBy` cover most needs <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collectors.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.stream.Collectors">[3]</abbr></a>.

**See it in action.** If you start a sum with `1`, which is the identity for *multiplication*, every result is off by one:

```java run
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<Integer> nums = List.of(1, 2, 3, 4, 5);
        println(nums.stream().reduce(0, Integer::sum));
        println(nums.stream().reduce(1, Integer::sum));
    }
}
```

**Output:**
```
15
16
```

The starting value is part of the computation. It's the same lesson as the [accumulator-seed trap](/synapse/programming-languages/java/control-flow/loop-control-and-patterns).

**Partitioning** is grouping by a yes/no test. `partitioningBy(test)` always returns a map with exactly two keys, `false` and `true`. You can pass a second collector, such as `counting()`, to apply inside each group:

```java run
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<Integer> nums = List.of(1, 2, 3, 4, 5);
        Map<Boolean, List<Integer>> parts =
            nums.stream().collect(Collectors.partitioningBy(n -> n > 2));
        Map<Boolean, Long> counts =
            nums.stream().collect(Collectors.partitioningBy(n -> n > 2, Collectors.counting()));
        println(parts);
        println(counts);
    }
}
```

**Output:**
```
{false=[1, 2], true=[3, 4, 5]}
{false=2, true=3}
```

**Watch out: `toMap` with a repeated key.** `Collectors.toMap(keyFn, valueFn)` builds one entry for each element. When two elements produce the same key, it throws <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collectors.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.stream.Collectors.toMap(Function, Function)">[3]</abbr></a>:

```java run
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<String> names = List.of("Ada", "Bo", "Al");
        Map<Character, String> byInitial =
            names.stream().collect(Collectors.toMap(n -> n.charAt(0), n -> n));
        println(byInitial);
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.lang.IllegalStateException: Duplicate key A (attempted merging values Ada and Al)
```

`"Ada"` and `"Al"` both give the key `'A'`. When a key can repeat, use `groupingBy` instead, or pass `toMap` a third argument that merges the two values.

**Primitive streams.** A `Stream<Integer>` holds boxed `Integer` objects. `IntStream`, `LongStream` and `DoubleStream` hold primitive values instead, and they add terminal operations for arithmetic, such as `sum()` and `average()` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/IntStream.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.stream.IntStream">[5]</abbr></a>. `mapToInt` turns a stream of objects into an `IntStream`:

```java run
import java.util.List;
import java.util.OptionalDouble;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<String> words = List.of("stream", "of", "words");
        int total = words.stream().mapToInt(String::length).sum();
        OptionalDouble avg = words.stream().mapToInt(String::length).average();
        OptionalDouble none = List.<String>of().stream().mapToInt(String::length).average();
        println(total);
        println(avg);
        println(none);
        println(none.orElse(0.0));
    }
}
```

**Output:**
```
13
OptionalDouble[4.333333333333333]
OptionalDouble.empty
0.0
```

The `sum()` of no elements is `0`, but an average of no elements has no value at all. That's why `average()` returns an `OptionalDouble`, the primitive version of the `Optional` that you'll meet in [Section 5](#5-optional).

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Pick the terminal operation by the result that you want:

- Use `reduce` for a single combined value, with an identity that changes nothing.
- Use `Collectors` for structured results: `toList`, `joining`, `groupingBy`, `partitioningBy`.
- Use `toMap` only when the keys are unique.
- Use `mapToInt` and similar methods for arithmetic.

The cost is learning the names of the collectors. The payoff is that totals, groups and joins each become one declarative line, instead of a loop that you write by hand.

</div>

**Gatherers: intermediate operations of your own.** With a collector, you can write your own *terminal* step. Since JDK 24, a **gatherer** does the same for an *intermediate* step <a href="https://openjdk.org/jeps/485" target="_blank" rel="noopener noreferrer"><abbr title="JEP 485: Stream Gatherers (JDK 24)">[8]</abbr></a>. You pass one to `Stream.gather`. The class `Gatherers` already has the common ones, "such as windowing functions, folding functions" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Gatherers.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.stream.Gatherers">[10]</abbr></a>:

```java run
import java.util.stream.Gatherers;
import java.util.stream.Stream;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println(Stream.of(1, 2, 3, 4, 5, 6, 7)
                .gather(Gatherers.windowFixed(3)).toList());
        println(Stream.of(1, 2, 3, 4)
                .gather(Gatherers.windowSliding(2)).toList());
        println(Stream.of(1, 2, 3, 4)
                .gather(Gatherers.scan(() -> 0, Integer::sum)).toList());
    }
}
```

**Output:**
```
[[1, 2, 3], [4, 5, 6], [7]]
[[1, 2], [2, 3], [3, 4]]
[1, 3, 6, 10]
```

**Analysis.** `windowFixed(3)` grouped the elements into lists of three, and the last window held what was left. `windowSliding(2)` made overlapping pairs. `scan` produced a running total. None of these fit `map` or `filter`, because each output depends on *earlier* elements, so each step needs state.

That state is what you write when you build your own gatherer. This one drops an element that repeats the one right before it:

```java run
import java.util.stream.Gatherer;
import java.util.stream.Stream;

import static java.lang.IO.println;

public class Main {
    // drops an element that equals the one just before it
    static Gatherer<String, ?, String> dropRepeats() {
        class Last { String value; }                        // the gatherer's state
        return Gatherer.ofSequential(
                Last::new,
                (last, s, downstream) -> {
                    if (s.equals(last.value)) return true;  // skip it, keep going
                    last.value = s;
                    return downstream.push(s);               // pass it on
                });
    }

    public static void main(String[] args) {
        println(Stream.of("a", "a", "b", "b", "b", "a", "c", "c")
                .gather(dropRepeats())
                .toList());
        println(Stream.of("x", "x", "y", "z", "z")
                .gather(dropRepeats())
                .limit(2)
                .toList());
    }
}
```

**Output:**
```
[a, b, a, c]
[x, y]
```

**Analysis.** `ofSequential` took two parts <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Gatherer.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.stream.Gatherer">[9]</abbr></a>. The first, `Last::new`, creates new state for each pipeline.

The second is the lambda, called the *integrator*. It runs once for each element, and gets the state, the element, and the `downstream` (the next step). Its `boolean` result says whether it wants more elements.

`push` returns `false` once the downstream wants no more. So when `limit(2)` was full, the integrator returned `false`, and the stream stopped pulling elements.

---

## 4. Lazy evaluation

Intermediate operations are **lazy**: they process nothing until a terminal operation runs <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/package-summary.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.stream package summary, &quot;Stream operations and pipelines&quot;">[1]</abbr></a>. Then the elements flow through one at a time. That's why the pipeline can **short-circuit**, which means that it stops as soon as it knows the answer.

```java run
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<Integer> nums = List.of(1, 2, 3, 4, 5);
        var first = nums.stream()
            .peek(n -> println("peek " + n))
            .filter(n -> n % 2 == 0)
            .findFirst();
        println("found: " + first.get());
    }
}
```

**Output:**
```
peek 1
peek 2
found: 2
```

**Analysis.** `peek` prints each element as it goes by, and the output stops at `peek 2`. The pipeline never even looked at `3`, `4` or `5`. `findFirst` needed only the first even number, so once `filter` let `2` through, the whole pipeline stopped. A loop that first built a filtered list would have visited all five.

Here's how it works. The terminal operation pulls elements through the pipeline one at a time, from top to bottom:

1. `peek(1)` runs, and then `filter` rejects `1`.
2. `peek(2)` runs, and then `filter` accepts `2`. Now `findFirst` has its answer, and it stops.

Stateless steps such as `filter` and `map` remember nothing between elements. A short-circuiting operation stops early. It can be terminal (`findFirst`, `anyMatch`) or intermediate (`limit`).

**See it in action.** The `peek` output is the proof: the pipeline processed only `1` and `2`. This is also why a stream can have an infinite source. `Stream.iterate(1, n -> n * 2)` generates 1, 2, 4, 8, … without end, yet it still finishes if a step short-circuits:

```java run
import java.util.stream.Stream;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int first = Stream.iterate(1, n -> n * 2)
            .filter(n -> n > 1000)
            .findFirst()
            .get();
        println(first);
        println(Stream.iterate(1, n -> n * 2).limit(5).toList());
    }
}
```

**Output:**
```
1024
[1, 2, 4, 8, 16]
```

**Watch out: a stateful step breaks the one-at-a-time flow.** `sorted` is **stateful**: it can't pass on the smallest element until it has seen them all <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/package-summary.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.stream package summary, stateless and stateful operations">[1]</abbr></a>. If you put it before `findFirst`, the pipeline pulls every element:

```java run
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<Integer> nums = List.of(5, 3, 4, 1, 2);
        var first = nums.stream()
            .peek(n -> println("peek " + n))
            .sorted()
            .filter(n -> n % 2 == 0)
            .findFirst();
        println("found: " + first.get());
    }
}
```

**Output:**
```
peek 5
peek 3
peek 4
peek 1
peek 2
found: 2
```

`peek` saw all five elements, because `sorted` needed every one of them before `filter` could see any.

**Watch out: `peek` as logic.** Because pipelines are lazy, a side effect inside one might never run:

```java run
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<Integer> nums = List.of(1, 2, 3);
        nums.stream().peek(n -> println("peek " + n));
        println("no terminal operation, so no peek lines");
        long n = nums.stream().peek(x -> println("peek " + x)).count();
        println("count = " + n);
    }
}
```

**Output:**
```
no terminal operation, so no peek lines
count = 3
```

- The first pipeline had no terminal operation, so nothing ran at all.
- The second one did have a terminal operation, `count()`, and *still* printed no `peek` line. The list knows its own size, and the API lets `count()` skip the pipeline "if it is capable of computing the count directly from the stream source" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.stream.Stream.count()">[2]</abbr></a>.

The API says `peek` "exists mainly to support debugging" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.stream.Stream.peek(Consumer)">[2]</abbr></a>. Never put work there that has to happen.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use laziness to save work. Put cheap `filter`s that remove a lot of elements early. End with a short-circuiting operation (`findFirst`, `anyMatch`) or a `limit`, so that the pipeline stops as soon as possible.

The cost is that side effects inside a pipeline are hard to predict. They run in an order that isn't obvious, only as far as needed, and sometimes not at all. So use `peek` for debugging, not for logic. Also, a stateful step such as `sorted` reads the whole source.

The payoff is that only the necessary work runs.

</div>

---

## 5. `Optional`

A stream query that might find nothing returns an **`Optional<T>`**. That's a container that either holds a value or is empty. It turns "absent" into a *type*, so you have to handle the missing case, instead of risking a [`NullPointerException`](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model).

```java run
import java.util.Optional;
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<String> names = List.of("Ada", "Linus");
        Optional<String> found = names.stream().filter(n -> n.startsWith("L")).findFirst();
        println(found.isPresent());
        println(found.orElse("none"));
        Optional<String> missing = names.stream().filter(n -> n.startsWith("Z")).findFirst();
        println(missing.orElse("none"));
    }
}
```

**Output:**
```
true
Linus
none
```

**Analysis.** The first query found `"Linus"`, so `found` had a value, and `orElse` returned it. The second query matched nothing, so `missing` was empty, and `orElse("none")` supplied the fallback.

The *type* `Optional<String>` shows in the code that the value might be absent. With `null`, you can use a missing value by accident. Here, you have to open the `Optional` first.

`Optional` stands for the idea of "a value, or nothing" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Optional.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Optional">[6]</abbr></a>:

- `orElse` and `orElseGet` supply a default.
- `map` transforms the value only if there is one, and `filter` keeps it only if it passes a test.
- `ifPresent` runs an action only if there is a value.

None of them gives you a `null`, unless you supply it yourself, as in `orElse(null)`.

**See it in action.** If you call `get()` on an empty `Optional`, you defeat the whole purpose, and it throws:

```java run
import java.util.Optional;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Optional<String> empty = Optional.empty();
        println(empty.get());
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.util.NoSuchElementException: No value present
```

`empty.get()` is the `Optional` version of using a `null` reference: it claims that there's a value when there isn't. Instead of a bare `get()`, use `orElse`, `orElseThrow(...)` with a meaningful exception, or `ifPresent`.

**Edge: `orElse` always evaluates its argument.** `orElse(x)` is an ordinary method call. So Java computes `x` before it makes the call, even when the `Optional` already has a value. `orElseGet(supplier)` calls the supplier only when the `Optional` is empty <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Optional.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Optional.orElseGet(Supplier)">[6]</abbr></a>:

```java run
import java.util.Optional;

import static java.lang.IO.println;

public class Main {
    static String fallback() {
        println("  fallback() ran");
        return "none";
    }

    public static void main(String[] args) {
        Optional<String> found = Optional.of("Linus");
        println("orElse:");
        println(found.orElse(fallback()));
        println("orElseGet:");
        println(found.orElseGet(() -> fallback()));
        println(found.map(String::length).orElse(0));
        println(Optional.<String>empty().map(String::length).orElse(0));
    }
}
```

**Output:**
```
orElse:
  fallback() ran
Linus
orElseGet:
Linus
5
0
```

`fallback()` ran for `orElse`, even though nothing used its result. So use `orElseGet` when the default is expensive to compute. The last two lines show `map` on an `Optional` with a value (`5`) and on an empty one (the fallback `0`).

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Return `Optional<T>` from methods that may find nothing. Read it with `orElse`/`orElseGet`/`map`/`ifPresent`, and never with a bare `get()`.

The cost is that you wrap and unwrap values. Also, `Optional` is meant "primarily … for use as a method return type" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Optional.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Optional, API note">[6]</abbr></a>, not for fields or parameters.

The payoff is that callers see "this might be absent" in the method's return type. So a whole group of `NullPointerException`s at run time becomes cases that you handle.

</div>

---

## 6. Parallel streams and their hazards

A **thread** is one independent path of execution through a program. A program can run several threads at once, and on a machine with several processor cores, they do run side by side. The [concurrency lessons](/synapse/programming-languages/java/advanced/concurrency-the-basics) cover threads in depth.

`parallelStream()` (or `.parallel()`) splits the work of a stream across several threads <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/package-summary.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.stream package summary, &quot;Parallelism&quot;">[1]</abbr></a>. It can speed up **stateless** operations on large data. But it's a trap when the pipeline touches **shared mutable state**, because the threads then race each other.

```java run
import java.util.stream.LongStream;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        long sum = LongStream.rangeClosed(1, 1_000_000).parallel().sum();
        println(sum);
    }
}
```

**Output:**
```
500000500000
```

**Analysis.** The parallel `sum` over one million numbers gave the correct `500000500000`, on every run. Each thread adds up its own part, and then the parts are combined, with no shared state. This is the safe way to use parallel streams: a stateless pipeline that ends in a reduction or a collector.

A parallel stream splits the source into parts, processes them on a pool of threads, and then combines the partial results. That's correct as long as the operations are stateless and the combination is associative (the grouping doesn't change the result) <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/package-summary.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.stream package summary, &quot;Associativity&quot;">[1]</abbr></a>. `sum`, `map`, `filter` and `collect` all qualify.

**See it in action.** If the threads touch shared mutable state, they corrupt it. This is called a **data race**. It produces no error, only wrong answers.

First, here's why the example below counts in an `int[]`. A lambda may use a local variable only if it's effectively final <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.27.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.27.2">[7]</abbr></a>, so the obvious `total += n` doesn't compile:

```java run
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int total = 0;
        List.of(1, 2, 3).stream().forEach(n -> total += n);
        println(total);
    }
}
```

**Compiler error:**
```
Main.java:8: error: local variables referenced from a lambda expression must be final or effectively final
        List.of(1, 2, 3).stream().forEach(n -> total += n);
                                               ^
1 error
```

Here, the compiler protects you. But an array slot isn't a local variable, so `counter[0]++` gets past the rule, and you get this race:

```java run
import java.util.stream.IntStream;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        int[] counter = {0};
        IntStream.range(0, 1_000_000).parallel().forEach(n -> counter[0]++);
        println(counter[0]);
    }
}
```

**Output** *(illustrative — the value changes every run and is almost never `1000000`; three runs on JDK 25 printed `124149`, `123649`, `102111`):*
```
124149
```

Many threads ran `counter[0]++` at the same time, and each `++` is three steps: read, add one, write.

- Two threads read the same value, both write that value + 1, and one update is lost.
- The count is wrong, and *different on every run*.
- There's no exception. The data is silently wrong.

The fix is to let the stream do the counting itself, as a reduction. Here's the same scenario, with the same million elements:

```java run
import java.util.stream.IntStream;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        long count = IntStream.range(0, 1_000_000).parallel().count();
        long evens = IntStream.range(0, 1_000_000).parallel().filter(n -> n % 2 == 0).count();
        println(count);
        println(evens);
    }
}
```

**Output:**
```
1000000
500000
```

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use a parallel stream only for a stateless pipeline that ends in a reduction or a collector, and only on data large enough to be worth splitting. Never let a parallel stream write to shared mutable state.

The cost is that parallel streams are correct only under those conditions, and that they can be *slower* on small data. When the conditions hold, the payoff is that you can use several cores after changing one word: `stream()` becomes `parallelStream()`.

</div>

---

## 7. Mental-model summary

| Principle | Consequence |
|---|---|
| A stream is a lazy pipeline: intermediate ops chain, a terminal op runs it | Describe *what* to compute; the library owns the iteration; streams are one-shot |
| `Stream.toList()` is unmodifiable; `Collectors.toList()` guarantees nothing | Collect with `toCollection(ArrayList::new)` when you must add to the result |
| `sorted`, `flatMap` and `Stream.concat` reshape a stream | `map` never flattens; a stream never changes its source |
| `reduce` folds to a value; `Collectors` build structures | The `reduce` identity must be neutral; `toMap` throws on a repeated key |
| `IntStream` and friends hold primitives | `sum()`, and `average()` as an `OptionalDouble` |
| A gatherer is a custom intermediate operation (JDK 24) | `gather(Gatherers.windowFixed(n))`; build one with `Gatherer.ofSequential` when a step needs state |
| Laziness + short-circuiting process only what's needed | `findFirst`/`limit`/`anyMatch` stop early; infinite sources work; `sorted` reads everything |
| A side effect in a pipeline may not run | No terminal, no work; `count()` may skip the pipeline; `peek` is for debugging |
| `Optional<T>` makes "absent" a type | Consume with `orElse`/`orElseGet`/`map`/`ifPresent`; a bare `get()` on empty throws |
| Parallel streams need stateless ops and a reduction | Shared mutable state races silently — wrong, nondeterministic results |

## 8. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `IllegalStateException: stream has already been operated upon or closed` | a stream was used twice | call `stream()` again for a fresh pipeline |
| `UnsupportedOperationException` when adding to a stream's result | `Stream.toList()` returns an unmodifiable list | collect with `Collectors.toCollection(ArrayList::new)` |
| A stream of lists where you wanted one flat stream | `map` where you meant `flatMap` | `flatMap(List::stream)` |
| `reduce` gives a total that is off | the identity isn't neutral (`1` for a sum) | seed a sum with `0`, a product with `1` |
| `IllegalStateException: Duplicate key` | two elements gave `toMap` the same key | `groupingBy`, or pass `toMap` a merge function |
| A `peek` printed nothing, or in a surprising order | no terminal operation; `count()` skipped the pipeline; laziness | use `peek` only for debugging, never for work |
| Every element processed despite `findFirst` | a stateful step such as `sorted` sits before it | filter first, or drop the sort |
| A default is computed even when a value is present | `orElse(expensive())` evaluates its argument first | `orElseGet(() -> expensive())` |
| `NoSuchElementException: No value present` | `get()` on an empty `Optional` | `orElse`/`orElseThrow`/`ifPresent` |
| `local variables referenced from a lambda expression must be final or effectively final` | a lambda assigns to a local variable | compute the value with a reduction (`sum`, `count`, `reduce`) |
| A parallel stream gives wrong, varying results | it writes shared mutable state (a data race) | a reduction or collector, or don't parallelize |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "List.of(List.of(1, 2), List.of(3)).stream().map(l -> l).toList() — what does it print?", "options": ["[1, 2, 3]", "[[1, 2], [3]]", "It does not compile"], "answer": "[[1, 2], [3]]"}
```

```quiz
{"prompt": "names is List.of(\"Ada\", \"Bo\", \"Al\"). What does names.stream().collect(Collectors.toMap(n -> n.charAt(0), n -> n)) do?", "options": ["Returns {A=Al, B=Bo}", "Returns {A=Ada, B=Bo}", "Throws IllegalStateException: Duplicate key A"], "answer": "Throws IllegalStateException: Duplicate key A"}
```

```quiz
{"prompt": "How many lines does peek print on JDK 25?", "input": "List.of(1, 2, 3).stream()\n    .peek(n -> System.out.println(n))\n    .count();", "lang": "java", "options": ["3", "0, because count() can compute the size from the list without running the pipeline", "1"], "answer": "0, because count() can compute the size from the list without running the pipeline"}
```

```quiz
{"prompt": "Optional.of(\"x\").orElse(fallback()) — does fallback() run?", "options": ["No, the Optional has a value", "Yes: orElse's argument is evaluated before the call", "Only if fallback() returns null"], "answer": "Yes: orElse's argument is evaluated before the call"}
```

```quiz
{"prompt": "What is c[0] afterwards?", "input": "int[] c = {0};\nIntStream.range(0, 1_000_000).parallel().forEach(n -> c[0]++);", "lang": "java", "options": ["Usually less than 1000000, and different each run", "Always 1000000", "It does not compile"], "answer": "Usually less than 1000000, and different each run"}
```

---

## 📚 Sources

1. `java.util.stream` package summary, Java SE 25 API ("Stream operations and pipelines", "Parallelism", "Associativity") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/package-summary.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/package-summary.html</a>
2. `java.util.stream.Stream`, Java SE 25 API (`toList()` since 16; `sorted`; `reduce`; `peek` "exists mainly to support debugging"; `count()` may skip the pipeline) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html</a>
3. `java.util.stream.Collectors`, Java SE 25 API (`toList()` "no guarantees on the type, mutability …"; `toMap` and `IllegalStateException` on duplicate keys) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collectors.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collectors.html</a>
4. `java.util.Comparator.comparing(Function)`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Comparator.html#comparing(java.util.function.Function)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Comparator.html#comparing(java.util.function.Function)</a>
5. `java.util.stream.IntStream`, Java SE 25 API (`sum()`, `average()` returning `OptionalDouble`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/IntStream.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/IntStream.html</a>
6. `java.util.Optional`, Java SE 25 API (the API note on return types; `orElseGet`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Optional.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Optional.html</a>
7. *The Java Language Specification, Java SE 25*, Section 15.27.2 "Lambda Body" (a local variable used but not declared in a lambda body must be final or effectively final) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.27.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.27.2</a>
8. JEP 485: Stream Gatherers (JDK 24) — <a href="https://openjdk.org/jeps/485" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/485</a>
9. `java.util.stream.Gatherer`, Java SE 25 API ("An intermediate operation that transforms a stream of input elements into a stream of output elements"; `ofSequential`; `Downstream.push`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Gatherer.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Gatherer.html</a>
10. `java.util.stream.Gatherers`, Java SE 25 API ("such as windowing functions, folding functions"; since 24) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Gatherers.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Gatherers.html</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Predict the output of `Stream.of(1,2,3,4).filter(n -> n % 2 == 0).map(n -> n * n).collect(Collectors.toList())`.
2. Predict the `peek` lines that `Stream.of(10,20,30).peek(System.out::println).map(n -> n + 1).findFirst()` prints.
3. Predict whether `List.of("a","bb","ccc").stream().filter(s -> s.length() > 5).findFirst()` has a value, and what `.orElse("none")` returns. Then explain why `Optional` is safer here than returning `null`.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. Filter the evens, then square them**

It prints `[4, 16]`. `filter` keeps `2` and `4`, and `map` squares each one.

```java run
import java.util.stream.Collectors;
import java.util.stream.Stream;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println(Stream.of(1, 2, 3, 4)
                .filter(n -> n % 2 == 0)
                .map(n -> n * n)
                .collect(Collectors.toList()));
    }
}
```

**Output:**
```
[4, 16]
```

**2. The `peek` lines before `findFirst`**

`peek` prints only `10`. Streams are lazy, and take one element at a time all the way through the pipeline. `findFirst` stops after the first element, so `20` and `30` never enter it. `map` turns `10` into `11`.

```java run
import java.util.stream.Stream;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        var first = Stream.of(10, 20, 30)
                .peek(System.out::println)
                .map(n -> n + 1)
                .findFirst();
        println("result: " + first.get());
    }
}
```

**Output:**
```
10
result: 11
```

**3. An empty `Optional`**

No string is longer than 5, so the `Optional` is empty: `isPresent()` is `false`, and `orElse("none")` gives `none`.

```java run
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        var longWord = List.of("a", "bb", "ccc").stream()
                .filter(s -> s.length() > 5)
                .findFirst();
        println(longWord.isPresent());
        println(longWord.orElse("none"));
    }
}
```

**Output:**
```
false
none
```

**Why `Optional` is safer than `null`.** A method that returns `null` compiles without a complaint, and fails only when some caller forgets the check. `Optional<String>` puts "might be missing" into the type, so the caller has to decide what happens.

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
