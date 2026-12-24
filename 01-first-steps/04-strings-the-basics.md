---
title: Strings, the Basics
summary: A String is an immutable object, not a primitive. Every "change" makes a new String, a call whose result you ignore does nothing, and comparing text needs .equals (characters), not == (identity). The String pool makes that last one easy to get wrong. Covers creating strings, escape sequences, zero-based positions and substring, concatenation and its left-to-right trap, and a first look at == vs equals.
prereqs: []
---

# Strings, the Basics — Text as an Immutable Object

A **String** is a piece of text: characters in double quotes, like `"Ada"`. Unlike the [primitives of the last chapters](/synapse/programming-languages/java/first-steps/variables-and-primitive-types), a String is an **object**: a value that bundles its data together with **methods**. A method is an action that you can ask the object to perform.

Because a String is an object, two things affect everything you do with text:

- A String is **immutable**, which means that it can never change. A method that seems to edit it returns the changed text as a *new* String.
- When you compare two strings, you choose between two questions: "the same object?" (`==`) or "the same characters?" (`.equals`). Choosing the wrong one is among the most common beginner bugs in Java.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- A `String` is an **object**, not a primitive.
- It is **immutable**, so a method that seems to edit it returns the changed text as a *new* String.
- Compare text with `.equals` (same characters), not `==` (same object).

</div>

This is a first pass, and two ideas carry the chapter: a String is immutable, and you compare its contents with `.equals`. Two later lessons go deeper:

- [References, equality and the object model](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model) explains fully what an "object" is underneath.
- [Strings in depth](/synapse/programming-languages/java/core-libraries/strings-in-depth) comes back to Strings.

Every output below came from compiling and running the code on Java 25.

**You'll be able to:** predict what `charAt`, `substring` and `indexOf` return, counting positions from 0; explain why calling `s.toUpperCase()` on its own changes nothing, and fix it; write a string that holds a double quote or a line break; predict the output of a `+` chain that mixes text and numbers; choose `.equals` or `==` for a comparison, and explain why `==` passes on literals but fails on text built while the program runs.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [Strings are objects made of characters](#1-strings-are-objects-made-of-characters)
2. [Immutability: methods return new strings](#2-immutability-methods-return-new-strings)
3. [Everyday string methods](#3-everyday-string-methods)
4. [Concatenation with `+`](#4-concatenation-with-)
5. [`==` vs `.equals` and the String pool](#5--vs-equals-and-the-string-pool)
6. [Mental-model summary](#6-mental-model-summary)
7. [Gotcha checklist](#7-gotcha-checklist)
8. [Check yourself](#-check-yourself)
9. [Sources](#-sources)

---

## 1. Strings are objects made of characters

You write a String with **double** quotes. Because a String is an object, it has methods, and you call one with a dot: `name.length()`.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String name = "Ada";
        println(name);
        println(name.length());
        char first = name.charAt(0);
        println(first);
    }
}
```

**Output:**
```
Ada
3
A
```

**Analysis.** `"Ada"` is a String: a sequence of characters, and an object. Because it's an object, you can call its methods:

- `name.length()` asks how many characters it has: `3`.
- `name.charAt(0)` asks for the character at position `0`. That's the *first* one, because positions start at zero, so it's `'A'`.

Remember the two kinds of quote from [Variables and primitive types](/synapse/programming-languages/java/first-steps/variables-and-primitive-types). `charAt` returns a `char` (`'A'`, single quotes, one character). It doesn't return a one-character String (`"A"`, double quotes).

A String variable is a **reference type**. `name` holds a reference to a String object that is stored somewhere else. It doesn't hold the characters directly, the way an `int` holds its number. For now, it's enough to know that a String is an object, and that you call methods on it.

**See it in action.** Positions run from `0` to `length − 1`, so if you reach past the end, you get a run-time error <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.String">[1]</abbr></a>:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String name = "Ada";
        println(name.charAt(3));
    }
}
```

**Output** *(a thrown exception; a stack trace follows the first line):*
```
Exception in thread "main" java.lang.StringIndexOutOfBoundsException: Index 3 out of bounds for length 3
```

`"Ada"` has length `3`, so the valid positions are `0`, `1` and `2`. `charAt(3)` is one past the end, so it throws.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Count string positions from `0` to `length − 1`. `charAt(length)` is always off the end.

The compiler can't know the position in advance, so a position that's out of range fails at *run time*, with an exception, not at compile time. When the position comes from a calculation, check it against `length()` first.

</div>

### Characters that need a backslash

A double quote ends a String. So how do you put one *inside* a String? You write a **backslash** in front of it: `\"`. A backslash and the character after it form an **escape sequence**, which stands for a single character <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.10.7">[2]</abbr></a>:

- `\"` is a double quote, and `\'` a single quote (needed inside a `char` literal).
- `\n` is a line break, and `\t` a tab.
- `\\` is one backslash.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println("She said \"hi\"");
        println("line one\nline two");
        println("C:\\temp");
        println("it's");
        println('\'');
    }
}
```

**Output:**
```
She said "hi"
line one
line two
C:\temp
it's
'
```

Each `\"` printed a quote, `\n` split the line in two, and `\\` printed a single backslash. Inside double quotes, a single quote needs no escape (`"it's"`). It needs one only inside a `char` literal (`'\''`).

**Watch out: an unescaped quote.** If you leave out the backslashes, the String ends at the second `"`. javac then reads `hi` as code:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println("She said "hi"");
    }
}
```

**Compiler error:**
```
Main.java:5: error: ')' or ',' expected
        println("She said "hi"");
                           ^
Main.java:5: error: ';' expected
        println("She said "hi"");
                             ^
2 errors
```

The caret (`^`) points at `hi`, the first thing after the String ended. So when javac reports `')' or ',' expected` inside a line of text, look for a quote that needs `\"`.

---

## 2. Immutability: methods return new strings

A String never changes. Methods that look like they edit it (`toUpperCase`, `replace`, `strip`) return the changed text as a **new** String and leave the original alone. This property is called **immutability**. The String API puts it plainly: "Strings are constant; their values cannot be changed after they are created" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.String">[1]</abbr></a>.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String greeting = "hello";
        String shout = greeting.toUpperCase();
        println(shout);
        println(greeting);
    }
}
```

**Output:**
```
HELLO
hello
```

**Analysis.** `toUpperCase()` produced a *new* String, `"HELLO"`, and we stored it in `shout`. The original `greeting` is still `"hello"`. The method didn't edit the string in place. It built a new one and handed it back.

Every String operation that "transforms" text works this way: the changed text comes back as a brand-new String object. If there's nothing to change, a method may hand back the same object. Either way, the original keeps the same characters for its whole life, because no String method changes a String in place.

**See it in action.** So if you call one of these methods and ignore the result, nothing changes at all:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String greeting = "hello";
        greeting.toUpperCase();   // result thrown away!
        println(greeting);
    }
}
```

**Output:**
```
hello
```

`toUpperCase()` ran and produced `"HELLO"`, but the code didn't store the result anywhere, so it was thrown away. `greeting` was never going to change.

To keep the new value, assign it: `greeting = greeting.toUpperCase();`. That line points the *variable* at the new String. The old String itself stays exactly as it was.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Every String method hands its result back to you, and you have to store it: `s = s.strip();`, not `s.strip();`.

Immutability costs you two things: this gotcha (a call that seems to do nothing), and extra objects when you transform text over and over. The payoff is safety. When you pass a String to other code, that code can never change it behind your back.

That's why you can depend on Strings as constants, and as keys in the maps of [Sets and maps](/synapse/programming-languages/java/core-libraries/sets-and-maps).

</div>

---

## 3. Everyday string methods

Strings come with a big toolkit <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.String">[1]</abbr></a>, but a few methods cover most of your everyday work:

- `length`, `charAt`, `substring` and `indexOf` work with positions.
- `contains` and `replace` work with pieces of text.
- `toUpperCase` and `toLowerCase` change case.
- `strip` removes surrounding **whitespace**: spaces, tabs and line breaks.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String s = "  Hello, World  ";
        println(s.strip());
        println(s.strip().length());
        println("Hello, World".indexOf("World"));
        println("Hello, World".substring(7));
        println("Hello, World".replace("World", "Java"));
        println("Hello, World".contains("ello"));
    }
}
```

**Output:**
```
Hello, World
12
7
World
Hello, Java
true
```

**Analysis.**

- `strip()` removed the surrounding spaces, giving `"Hello, World"` (length `12`).
- `indexOf("World")` reported the position where `"World"` begins: `7`.
- `substring(7)` returned everything from position 7 onward: `"World"`.
- `replace` produced `"Hello, Java"`, and `contains("ello")` answered `true`.

Notice that methods **chain**. `s.strip().length()` runs `strip` first, which makes a new String, and then calls `length` on that result.

You may also see `trim()`, an older cousin of `strip()`. It removes only characters whose code is no higher than the plain space's code. So use `strip()`, added in Java 11 <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.lang.String">[1]</abbr></a>.

**`substring` with two positions.** `substring(begin, end)` takes the characters from `begin` up to `end`, but it does **not include** the one at `end`. So its length is `end - begin`:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String s = "Hello, World";
        println(s.substring(0, 5));   // positions 0 to 4: the end is excluded
        println(s.substring(7, 12));  // positions 7 to 11
        println(s.substring(7, 12).length());
    }
}
```

**Output:**
```
Hello
World
5
```

`substring(0, 5)` covers positions 0 to 4, so it gives `"Hello"` without the comma at position 5. Because `end` is excluded, `substring(7, 12)` is exactly `12 - 7 = 5` characters long.

Each method reads the String and returns a result: a String, an `int` position, or a `boolean`. The original never changes, because Strings are immutable. `indexOf` returns the position, or `-1` when it can't find the text.

**See it in action.** That `-1` is a value, not an error, so it causes trouble if you assume that the search succeeded:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println("Hello".indexOf("z"));
    }
}
```

**Output:**
```
-1
```

`"z"` isn't in `"Hello"`, so `indexOf` returns `-1`. That's a **sentinel**: a special value that means "not found", not an exception. If you hand that `-1` to `substring` or `charAt`, *that* call throws. The search itself gave you no warning, only a value that you were supposed to check.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Check `indexOf`'s result against `-1` before you use it as a position. When a method returns a sentinel instead of throwing, the cost is a *delayed* failure.

Nothing looks wrong at the `indexOf` call. You find out only later, when `-1` reaches code that can't handle it. `Optional` is an alternative to sentinel values that uses a type instead. [Modern Java idioms](/synapse/programming-languages/java/advanced/modern-java-idioms) covers it.

</div>

---

## 4. Concatenation with `+`

The `+` operator does two jobs with strings:

- Between two strings, `+` joins them. That's called **concatenation**.
- Between a string and a number, `+` turns the number into text, and then joins the two <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.18.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.18.1">[3]</abbr></a>.

It's the quickest way to build output, but it hides a surprise about which `+` runs first.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String name = "Ada";
        int age = 36;
        println("name: " + name + ", age: " + age);
        println("sum: " + 1 + 2);
        println(1 + 2 + " = sum");
    }
}
```

**Output:**
```
name: Ada, age: 36
sum: 12
3 = sum
```

**Analysis.** The first line joins text with `name` and `age`, and the `int` `36` becomes `"36"`. The next two lines look like mirror images, but they behave differently. `+` runs **left to right**, as you saw in [Numbers and arithmetic](/synapse/programming-languages/java/first-steps/numbers-and-arithmetic). And once one side is a String, `+` means "join":

- In `"sum: " + 1 + 2`, the first `+` joins `"sum: "` and `1` into `"sum: 1"`. Then `+ 2` joins again and makes `"sum: 12"`. The numbers were never added.
- In `1 + 2 + " = sum"`, the first `+` is `int + int = 3`, because there's no String yet. Only then does `3 + " = sum"` join into `"3 = sum"`.

Each `+` looks only at what's directly on its left and right:

- If either side is a String, it converts the other side to text and joins the two.
- Only when both sides are numbers does it add.

**See it in action.** The `"sum: 12"` above is the trap: a "sum" that never added anything. To fix it, put the arithmetic in parentheses:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println("sum: " + (1 + 2));
    }
}
```

**Output:**
```
sum: 3
```

The parentheses make `1 + 2 = 3` run first, and then the join.

**Watch out: two `char`s before any String.** To `+`, a `char` is a number, as [Numbers and arithmetic](/synapse/programming-languages/java/first-steps/numbers-and-arithmetic) showed with `'A' + 1`. So `'J' + 'a'` adds character codes, and only then does the result meet the String:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println('J' + 'a' + "va");
        println("" + 'J' + 'a' + "va");
        println("Ja" + 'v' + 'a');
    }
}
```

**Output:**
```
171va
Java
Java
```

`'J'` is code 74 and `'a'` is code 97, so the first `+` gave `171`. If you start with a String, even the empty String `""`, every `+` becomes a join.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** When you mix text and arithmetic with `+`, put the arithmetic in parentheses: `"sum: " + (1 + 2)`. This ordering trap is the price of giving `+` two meanings.

There's a second cost. Every `+` that runs while the program is running creates a new String <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.18.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.18.1">[3]</abbr></a>. So if you build long text with `+` inside a loop, each step copies the text again. For N pieces, that's O(N²) work: twice as many pieces means about four times the work.

`StringBuilder` is the linear-time fix, which means that twice the pieces takes about twice the work. [Strings in depth](/synapse/programming-languages/java/core-libraries/strings-in-depth) covers it.

</div>

---

## 5. `==` vs `.equals` and the String pool

`==` compares two values and gives `true` or `false`. For primitives, it compares the values themselves: with `int a = 5, b = 5;`, `a == b` is `true`. For strings, you have two tools. They look interchangeable, but they ask different questions:

- `==` asks "are these the **same object**?"
- `.equals` asks "do these have the **same characters**?"

For text, you nearly always mean the second question. (`new String("hello")` below builds a separate String object. [Classes and objects](/synapse/programming-languages/java/classes-and-objects/classes-and-objects) teaches `new`.)

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String a = "hello";
        String b = "hello";
        String c = new String("hello");
        println(a.equals(b));
        println(a.equals(c));
        println(a == b);
        println(a == c);
    }
}
```

**Output:**
```
true
true
true
false
```

**Analysis.** `.equals` is `true` for both comparisons: `a`, `b` and `c` all spell `"hello"`. But `==` disagrees: `a == b` is `true`, while `a == c` is `false`.

The cause is the **String pool**. When the same string *literal* appears more than once, like the `"hello"` for `a` and `b`, Java stores it once and shares it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.10.5">[4]</abbr></a>. So `a` and `b` are the *same* object, and `==` happens to be true. `new String("hello")` builds a *separate* object on purpose, so `a == c` is false even though the characters match.

A String variable holds a reference. `==` compares the two references (same object?), while `.equals` compares the characters. The pool reuses literal strings, so for literals `==` is true only *by coincidence*. That's the most dangerous form of "it works."

**See it in action.** The coincidence ends as soon as a string comes from anywhere but a literal, such as `new String`, typed input or a calculation:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String typed = new String("yes");
        println(typed == "yes");
        println(typed.equals("yes"));
    }
}
```

**Output:**
```
false
true
```

The text is `"yes"` both ways. `==` asked whether the two are the same object. It found two different objects, so it said `false`. `.equals` compared the characters, so it said `true`.

**Watch out: text joined while the program runs.** The same thing happens even when you never write `new`. When a program joins strings at run time, the result is a new object, never one from the pool <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.10.5">[4]</abbr></a>:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String a = "hello";
        String part = "hel";
        String b = part + "lo";   // joined while the program runs
        println(b);
        println(a == b);
        println(a.equals(b));
    }
}
```

**Output:**
```
hello
false
true
```

`b` prints as `hello`, yet `a == b` is `false`. So a program that checks typed or computed text with `==` rejects correct answers. Worse, the failures look random, because only literals and other constants go into the pool.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Compare String *contents* with `.equals`, or with `.equalsIgnoreCase` when upper and lower case shouldn't matter. Save `==` for primitives, and for when you want to know whether two references point to the same object.

The cost of the pool is that `==` *looks* right in quick tests with literals, and then fails on real strings that aren't literals. Never let a passing test with literals convince you that `==` is correct for text.

This is one example of a deeper rule about objects. [References, equality and the object model](/synapse/programming-languages/java/classes-and-objects/references-equality-and-the-object-model) covers it in full. [Equals and hashCode](/synapse/programming-languages/java/core-libraries/equals-and-hashcode) covers the contract behind hash-based collections.

</div>

---

## 6. Mental-model summary

| Principle | Consequence |
|---|---|
| A String is an object (a reference type), not a primitive | It has methods (`.length()`, `.charAt(i)`); an out-of-range position throws at run time |
| A backslash starts an escape sequence | `\"` is a quote, `\n` a line break, `\\` a backslash; an unescaped `"` ends the String |
| Strings are immutable | An "edit" returns the changed text as a new String; `s.strip();` alone changes nothing — assign it |
| Positions start at 0; `substring(begin, end)` excludes `end` | `"Hello, World".substring(0, 5)` is `"Hello"`; `indexOf` returns `-1` when not found |
| `+` runs left to right and means "join" once a String is involved | `"sum: " + 1 + 2` is `"sum: 12"`; `'J' + 'a' + "va"` is `"171va"`; parenthesise arithmetic |
| `==` compares identity; `.equals` compares characters | `==` is true for pooled literals, false for `new String` and text built at run time — use `.equals` |

## 7. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| A string "edit" didn't take | the method returned a new String you ignored | assign it back: `s = s.toUpperCase();` |
| `StringIndexOutOfBoundsException: Index N out of bounds for length N` | a position reached `length` or beyond | valid positions are `0` to `length − 1`; check against `length()` |
| `StringIndexOutOfBoundsException: Range [-1, …` | `indexOf` returned `-1` (not found), and it was used as a position | test for `-1` first |
| `substring` is one character short, or long | `substring(begin, end)` excludes `end` | pass one past the last position you want |
| `')' or ',' expected` inside a line of text | a `"` inside the String was not escaped | write it as `\"` |
| A path prints with a line break or a gap in it | `\n` or `\t` inside the path was read as an escape | double the backslash: `"C:\\new"` |
| A `+` "sum" joined instead of adding | once a String appeared, `+` meant "join" | wrap the arithmetic: `"sum: " + (a + b)` |
| Characters joined into a number (`171va`) | two `char`s were added before any String | start with a String: `"" + 'J' + 'a'` |
| String comparison with `==` works in tests, fails with real input | `==` compared identity; literals are pooled, but typed or computed text is not | use `.equals` |
| `"Yes".equals("yes")` is `false` | `.equals` is case-sensitive | use `.equalsIgnoreCase` |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "What does \"Hello, World\".substring(0, 5) return?", "options": ["\"Hello,\"", "\"Hello\"", "\"Hell\""], "answer": "\"Hello\""}
```

```quiz
{"prompt": "What does it print?", "input": "String s = \"hello\";\ns.toUpperCase();\nSystem.out.println(s);", "lang": "java", "options": ["HELLO", "Hello", "hello"], "answer": "hello"}
```

Two questions this time:

1. How do you print the text `She said "hi"`?
2. Why does `"She said "hi""` not compile?

<details>
<summary>Show the answer</summary>

1. Put a backslash in front of each inner quote: `System.out.println("She said \"hi\"");`. The backslash makes `\"` one quote character inside the String <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.10.7">[2]</abbr></a>.
2. Without the backslashes, the String ends at the second `"`. javac reads `hi` as code and reports `')' or ',' expected`.

</details>

```quiz
{"prompt": "What does this line print?", "input": "System.out.println(\"px\" + 2 + 3);", "lang": "java", "options": ["px5", "5px", "px23"], "answer": "px23"}
```

```quiz
{"prompt": "input holds text the user typed. Which line tests whether they typed yes?", "options": ["input == \"yes\"", "input.equals(\"yes\")", "input = \"yes\""], "answer": "input.equals(\"yes\")"}
```

---

## 📚 Sources

1. Java SE 25 API, `java.lang.String` (immutability; `charAt`, `substring`, `indexOf`, `strip` (since 11), `trim`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html</a>
2. *The Java Language Specification, Java SE 25*, Section 3.10.7 "Escape Sequences" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.7" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.7</a>
3. *The Java Language Specification, Java SE 25*, Section 15.18.1 "String Concatenation Operator `+`" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.18.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.18.1</a>
4. *The Java Language Specification, Java SE 25*, Section 3.10.5 "String Literals" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.5" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.5</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.** Start with these three lines:

- `String x = "java";`
- `String y = "ja" + "va";`
- `String z = new String("java");`

Then print `x == y`, `x.equals(y)`, `x == z`, and `x.equals(z)`. Predict the four lines of output before you run the code.

Hint: `"ja" + "va"` is two *literals*, and the compiler joins them before the program runs. Does that put the result in the pool with `x`, or make a separate object like `z`? Decide each `true` or `false`, and then run it. If a result surprises you, go back to the rule: `==` compares identity, while `.equals` compares characters.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**What the four lines print**

| Expression | Result | Why |
|---|---|---|
| `x == y` | `true` | `y` is the same pooled object as `x` (see below). |
| `x.equals(y)` | `true` | Same characters. |
| `x == z` | `false` | `new` always builds a separate object. |
| `x.equals(z)` | `true` | Same characters. |

**Why `"ja" + "va"` lands in the pool.** It joins two literals, so it's a **constant expression**: the compiler joins it before the program runs. Java pools constant strings in the same way as literals <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 3.10.5">[4]</abbr></a>.

**The rule.** `==` compares identity (the same object?). `.equals` compares characters.

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String x = "java";
        String y = "ja" + "va";
        String z = new String("java");
        println("x == y      " + (x == y));
        println("x.equals(y) " + x.equals(y));
        println("x == z      " + (x == z));
        println("x.equals(z) " + x.equals(z));
    }
}
```

**Output:**
```
x == y      true
x.equals(y) true
x == z      false
x.equals(z) true
```

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
