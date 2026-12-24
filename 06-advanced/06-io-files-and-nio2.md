---
title: I/O, Files & NIO.2
summary: I/O moves bytes (binary) or characters (text, through an encoding). NIO.2, with Path and Files, is the modern, concise file API, and Files.list and Files.walk handle directories. Files.lines() returns a java.util.stream.Stream, which clears up the name clash between I/O "streams" and the Stream API. Text is bytes through a charset (UTF-8), so one character can take several bytes, and the wrong charset mangles it. Readers, writers and buffering batch the costly system calls, and serialization turns objects into bytes, with a security warning attached. Every behavior is shown with verified output.
prereqs: []
---

# I/O, Files & NIO.2 — Reading and Writing the World

A program that can't read or write anything outside itself is cut off from the world. **I/O** (input/output) connects it to files, the network and the console. There are two types:

- **Byte** I/O moves raw binary data.
- **Character** I/O moves text, which is bytes interpreted through a **charset** (an encoding), such as UTF-8.

The modern file API is **NIO.2** (`java.nio.file`, since JDK 7). It's built on `Path` (a location) and `Files` (static operations), and it turns common tasks into one line of code.

It also connects to the [Streams API](/synapse/programming-languages/java/advanced/functional-java-and-streams), because `Files.lines()` returns a `java.util.stream.Stream<String>`. That's a good moment to clear up something that confuses people. The word "stream" means two different things in Java: an I/O byte stream, and the functional `Stream` pipeline.

You also need to know three more things:

- Text is bytes in an encoding, so one character can take several bytes.
- I/O is made of expensive system calls (requests to the operating system), and **buffering** groups many of them into a few.
- **Serialization** turns whole objects into bytes, and it comes with a security warning.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- **I/O** moves **bytes** (binary) or **characters** (text through a charset like UTF-8).
- **NIO.2** (`Path` and `Files`) is the modern file API, with one line per task.
- `Files.lines()` returns a `java.util.stream.Stream`, which isn't the same as an I/O "stream".
- Text is bytes in an encoding, and **buffering** groups the expensive system calls.

</div>

This lesson uses [streams](/synapse/programming-languages/java/advanced/functional-java-and-streams) and [try-with-resources](/synapse/programming-languages/java/robust-oop/exceptions). Every output below came from compiling and running the code, and each program writes and reads files in its own working directory.

**You'll be able to:** read and write files and list directories with `Path` and `Files`, and predict where a missing file fails; choose between `readAllLines` and `Files.lines`, and close a file-backed stream; predict a file's byte and character counts, and what the wrong charset does to text; read the console and files line by line with a `BufferedReader`, and explain why buffering matters; serialize and deserialize an object, and predict what `transient` and a non-`Serializable` class do.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [NIO.2: `Path` and `Files`](#1-nio2-path-and-files)
2. [Reading lines as text](#2-reading-lines-as-text)
3. [The `Stream` name clash](#3-the-stream-name-clash)
4. [Bytes vs characters](#4-bytes-vs-characters)
5. [Readers, writers, the console and buffering](#5-readers-writers-the-console-and-buffering)
6. [Directories: `Files.list` and `Files.walk`](#6-directories-fileslist-and-fileswalk)
7. [Serialization](#7-serialization)
8. [Mental-model summary](#8-mental-model-summary)
9. [Gotcha checklist](#9-gotcha-checklist)
10. [Check yourself](#-check-yourself)
11. [Sources](#-sources)

---

## 1. NIO.2: `Path` and `Files`

A `Path` names the location of a file or directory. The `Files` class holds static methods that work on paths: `writeString`, `readString`, `size`, and dozens more <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.nio.file.Files">[1]</abbr></a>. In the past, you needed many lines of code to open a stream, use it and close it. Now you need a single call.

```java run
import java.nio.file.*;
import java.io.IOException;

import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws IOException {
        Path file = Path.of("greeting.txt");
        Files.writeString(file, "Hello, file!\nSecond line.\n");
        String content = Files.readString(file);
        print(content);
        println("size: " + Files.size(file) + " bytes");
    }
}
```

**Output:**
```
Hello, file!
Second line.
size: 26 bytes
```

**Analysis.** Each of the four calls does one job:

- `Path.of("greeting.txt")` named a file.
- `Files.writeString` created it and wrote the text. It opened, wrote and closed the file, all in one call.
- `Files.readString` read it all back.
- `Files.size` reported `26` bytes: the 24 visible characters, plus two newlines.

You don't open or close any streams yourself, because `Files` does that for you. The methods declare `IOException`, a [checked exception](/synapse/programming-languages/java/robust-oop/exceptions), so `main` must handle or declare it.

A `Path` also has operations of its own. None of the ones below touches the disk <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Path.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.nio.file.Path">[2]</abbr></a>:

```java run
import java.nio.file.Path;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Path dir = Path.of("/home/ada/projects");
        Path file = dir.resolve("demo/../notes.txt");
        println("resolve:   " + file);
        println("normalize: " + file.normalize());
        println("fileName:  " + file.normalize().getFileName());
        println("parent:    " + file.normalize().getParent());
        println("relativize:" + " " + dir.relativize(Path.of("/home/ada/photos/cat.png")));
        println("absolute?  " + Path.of("notes.txt").isAbsolute());
    }
}
```

**Output:**
```
resolve:   /home/ada/projects/demo/../notes.txt
normalize: /home/ada/projects/notes.txt
fileName:  notes.txt
parent:    /home/ada/projects
relativize: ../photos/cat.png
absolute?  false
```

- `resolve` joins one path onto another, and `normalize` removes the `..` and `.` parts.
- `getFileName` and `getParent` split a path apart, and `relativize` gives the path from one location to another.
- None of these directories exists, yet nothing failed, because a `Path` is only a name. The output uses `/`, the separator on Linux and macOS.

A `Path` is a value that describes a location. The `Files` methods do the I/O. Methods such as `readString` open the file, do their work, and close it again. They also turn errors from the operating system into Java exceptions.

**See it in action.** A `Path` is only a name. So if the file doesn't exist, the `Files` call fails, not `Path.of`:

```java run
import java.nio.file.*;
import java.io.IOException;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws IOException {
        Path missing = Path.of("does-not-exist.txt");
        println(Files.readString(missing));
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.nio.file.NoSuchFileException: does-not-exist.txt
```

`Path.of(...)` succeeded, because it only makes a name. The failure came when `Files.readString` tried to read a file that isn't there. `Path.of` never throws because a file is missing, but the `Files` operation does.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use NIO.2 (`Path` + `Files`) for work with files. It's concise, it manages resources for you, and it gives you precise exceptions. Use raw streams only when you need detailed control.

The cost is that you have to handle `IOException`, because file I/O can fail: files are missing, permissions are wrong, or the disk is full. The payoff is that you read and write in one line. With the old `java.io` API, you had to open, read, and close in `finally`.

</div>

---

## 2. Reading lines as text

Most files are text, organized in lines. `Files.write(path, List<String>)` writes each element as a line, and `Files.readAllLines` reads them all back into a `List<String>`.

```java run viz=array:lines
import java.nio.file.*;
import java.io.IOException;
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws IOException {
        Path file = Path.of("data.txt");
        Files.write(file, List.of("apple", "banana", "cherry"));
        List<String> lines = Files.readAllLines(file);
        println("lines: " + lines.size());
        println(lines.get(1));
    }
}
```

**Output:**
```
lines: 3
banana
```

**Analysis.** `Files.write` wrote three lines, and added a line separator after each one. `Files.readAllLines` read them into a `List` of three strings, so `lines.get(1)` is the second one, `"banana"`.

This is the everyday pattern for text files: write a list of lines, and read a list of lines back. The methods take care of the encoding (UTF-8 here), and they close the file.

`readAllLines` reads the *entire* file into memory as a `List<String>`. It decodes the bytes into characters through the charset, and splits them at line terminators. It's eager, which means that everything is in memory at once. That's convenient for small and medium files.

**See it in action.** "Everything in memory" is also the limit. If you call `readAllLines` on a log of several gigabytes, it loads the whole file, and can use up the heap. The API says the same about `readString`: "It is not intended for reading very large files" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.nio.file.Files.readString(Path)">[1]</abbr></a>.

For large files, or files with no size limit, process the lines one by one *without* holding them all at once. The next section shows how.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `readAllLines`/`readString` for files that easily fit in memory (configuration, small data), and `Files.lines` for large ones.

The cost of the eager methods is memory: the larger the file, the more they need. The payoff is simplicity. You get a whole file as a `String` or a `List`, whenever you can afford to hold it.

</div>

---

## 3. The `Stream` name clash

In Java, "stream" means two unrelated things, and that confuses people:

- A **java.io stream** (`InputStream`/`OutputStream`) is a flow of *bytes*.
- A **java.util.stream.Stream** is the *functional pipeline* from [Functional Java & the Streams API](/synapse/programming-languages/java/advanced/functional-java-and-streams).

They're different types, from different packages. `Files.lines()` returns the *second* one, so you can process a file with a stream pipeline.

```java run
import java.nio.file.*;
import java.io.IOException;
import java.util.List;
import java.util.stream.Stream;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws IOException {
        Path file = Path.of("nums.txt");
        Files.write(file, List.of("3", "1", "4", "1", "5"));
        long count;
        try (Stream<String> lines = Files.lines(file)) {
            count = lines.filter(s -> Integer.parseInt(s) > 2).count();
        }
        println("lines > 2: " + count);
    }
}
```

**Output:**
```
lines > 2: 3
```

**Analysis.** `Files.lines(file)` returned a `java.util.stream.Stream<String>`, which is a lazy pipeline over the lines of the file. So we could `filter` and `count` as with any other stream (3, 4 and 5 are greater than 2).

The important part is that the stream is inside a `try`-with-resources. An *open file* is behind it, so you must close it. The in-memory streams from the streams lesson didn't need that. And because it reads lazily, it never holds the whole file in memory.

Under the hood, `Files.lines` opens the file, and gives you its lines as a lazy `Stream<String>`. It reads them only as the pipeline asks for them. It holds a file handle from the operating system, so you have to close it. The API says so explicitly: "This method must be used within a try-with-resources statement or similar control structure to ensure that the stream's open file is closed promptly" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.nio.file.Files.lines(Path)">[1]</abbr></a>.

The `java.io` byte streams (`FileInputStream` and similar classes) are something else: a lower-level API for binary data.

**See it in action.** People do mix up the two. An `InputStream` is *not* a `Stream`. It has no `map` or `filter`, and you can't use one in place of the other.

They also differ in how long they live. If you forget the `try`-with-resources around `Files.lines`, you leak the file handle, while a `list.stream()` holds no resource at all.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** When you read "stream", look at its package. `java.util.stream.Stream` is the functional pipeline (`map`/`filter`/`collect`), while `java.io` streams move bytes. Close `Files.lines`, and any other stream with a resource behind it, with `try`-with-resources.

The cost is one word with two meanings. The payoff is that `Files.lines` gives you the whole Stream API for a file. You can process even huge files lazily, without loading them.

</div>

---

## 4. Bytes vs characters

All text is made of bytes. A charset turns the **characters** of a `String` into **bytes**, and in UTF-8, a non-ASCII character takes *more than one* byte. So the number of bytes in a file and the number of characters can differ:

```java run
import java.nio.file.*;
import java.io.IOException;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws IOException {
        Path file = Path.of("bytes.txt");
        Files.writeString(file, "Café");
        byte[] bytes = Files.readAllBytes(file);
        String text = Files.readString(file);
        println("bytes: " + bytes.length);
        println("chars: " + text.length());
    }
}
```

**Output:**
```
bytes: 5
chars: 4
```

**Analysis.** `"Café"` is **4 characters**, but **5 bytes** on disk. `C`, `a` and `f` take one byte each in UTF-8, while `é` takes two. `readAllBytes` sees the raw bytes (`5`), and `readString` decodes them back into characters (`4`).

Text is an *interpretation* of bytes, and the charset decides which bytes stand for which character. The `Files` text methods use UTF-8, unless you pass a different charset <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.nio.file.Files.readString(Path)">[1]</abbr></a>.

Since JDK 18, UTF-8 is also the default charset of the other standard Java APIs, except for console output <a href="https://openjdk.org/jeps/400" target="_blank" rel="noopener noreferrer"><abbr title="JEP 400: UTF-8 by Default (JDK 18)">[3]</abbr></a>. Before that, code often relied on the default charset of the platform. That was a classic source of "works on my machine" bugs.

Encoding turns characters into bytes, and decoding turns bytes back into characters. Both directions need the *same* charset. If you decode with a different one, the bytes turn into different characters.

**See it in action.** If you write in one charset and read in another, the text is garbled, or Java rejects it:

```java run
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws IOException {
        Path file = Path.of("cafe.txt");
        Files.writeString(file, "Café", StandardCharsets.UTF_8);
        println("read as UTF-8:      " + Files.readString(file, StandardCharsets.UTF_8));
        println("read as ISO-8859-1: " + Files.readString(file, StandardCharsets.ISO_8859_1));

        Files.writeString(file, "Café", StandardCharsets.ISO_8859_1);
        println("written as ISO-8859-1, read as UTF-8:");
        println(Files.readString(file));
    }
}
```

**Output** *(prints three lines, then a thrown exception):*
```
read as UTF-8:      Café
read as ISO-8859-1: CafÃ©
written as ISO-8859-1, read as UTF-8:
Exception in thread "main" java.nio.charset.MalformedInputException: Input length = 1
```

- In UTF-8, `é` is two bytes. When you read them as ISO-8859-1, they become two characters: `Ã©`. There's no error, but the text is wrong.
- ISO-8859-1 writes `é` as a single byte, `0xE9`, which isn't valid UTF-8 on its own. So `readString` refuses it with a `MalformedInputException`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** For text, use character I/O with an explicit charset. Choose UTF-8, unless a file format says otherwise. For binary data, use byte I/O (`readAllBytes`, `InputStream`).

The cost is that you have to choose the encoding deliberately, wherever text enters or leaves your program. The payoff is text that doesn't silently change when it moves to another machine or file format.

</div>

---

## 5. Readers, writers, the console and buffering

The one-line `Files` methods are built on four families of classes in `java.io` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/package-summary.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.io package summary">[4]</abbr></a>:

| | Bytes | Characters |
|---|---|---|
| In | `InputStream` | `Reader` |
| Out | `OutputStream` | `Writer` |

There are two buffered classes for text:

- A **`BufferedReader`** reads characters in large blocks. Its `readLine()` gives you one line at a time, and returns `null` at the end of the input.
- A **`BufferedWriter`** collects what you write in memory, and sends it out in large blocks.

`Files.newBufferedReader` and `Files.newBufferedWriter` open one of these on a file, with the charset that you name:

```java run
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws IOException {
        Path file = Path.of("log.txt");
        try (BufferedWriter w = Files.newBufferedWriter(file, StandardCharsets.UTF_8)) {
            for (int i = 1; i <= 3; i++) {
                w.write("event " + i);
                w.newLine();
            }
        }
        try (BufferedReader r = Files.newBufferedReader(file, StandardCharsets.UTF_8)) {
            String line;
            while ((line = r.readLine()) != null) {
                println("read: " + line);
            }
        }
    }
}
```

**Output:**
```
read: event 1
read: event 2
read: event 3
```

**The console.** `System.in` is an `InputStream`, so it gives you bytes. An `InputStreamReader` decodes them into characters, and a `BufferedReader` around that reads whole lines. This is the classic alternative to the [`Scanner`](/synapse/programming-languages/java/first-steps/input-and-output) from the first chapter:

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;

import static java.lang.IO.print;
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws IOException {
        BufferedReader in = new BufferedReader(new InputStreamReader(System.in));
        print("Your name: ");
        String name = in.readLine();
        println("Hello, " + name + "!");
        println("next readLine: " + in.readLine());
    }
}
```

**Output** *(when you type `Ada` and press Enter):*
```
Your name: Hello, Ada!
next readLine: null
```

After `Ada`, the input ended, so the second `readLine()` returned `null`. The page doesn't show your keystrokes. In a terminal, you'd see `Ada` after the prompt.

Here's the **runnable twin**. It uses the same `BufferedReader`, but reads from a fixed `String` instead of the keyboard:

```java run
import java.io.BufferedReader;
import java.io.IOException;
import java.io.StringReader;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws IOException {
        BufferedReader in = new BufferedReader(new StringReader("Ada\n"));   // a fixed source
        String name = in.readLine();
        println("Hello, " + name + "!");
        println("next readLine: " + in.readLine());
    }
}
```

**Output:**
```
Hello, Ada!
next readLine: null
```

A `BufferedReader` works the same way over any `Reader`: a file, the console, or a `String`.

Each `read` or `write` on an unbuffered file stream can be a **system call**, which is a request to the operating system, and slow. A buffer turns many small requests into a few large ones.

**See it in action.** This program counts the bytes of a 2 MB file, one `read()` at a time. It does so first without a buffer, and then with one:

```java run
import java.io.BufferedInputStream;
import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Path;

import static java.lang.IO.println;

public class Main {
    static long countBytes(InputStream in) throws IOException {
        long n = 0;
        while (in.read() != -1) n++;                 // one byte per call
        return n;
    }

    public static void main(String[] args) throws IOException {
        Path file = Path.of("big.bin");
        Files.write(file, new byte[2_000_000]);      // 2 MB of zeros

        long t0 = System.nanoTime();
        try (InputStream raw = new FileInputStream(file.toFile())) {
            println("unbuffered: " + countBytes(raw) + " bytes in "
                + (System.nanoTime() - t0) / 1_000_000 + " ms");
        }
        t0 = System.nanoTime();
        try (InputStream buffered = new BufferedInputStream(new FileInputStream(file.toFile()))) {
            println("buffered:   " + countBytes(buffered) + " bytes in "
                + (System.nanoTime() - t0) / 1_000_000 + " ms");
        }
    }
}
```

**Output** *(illustrative — timings vary per machine; three runs on JDK 25 printed 977/20, 1018/20 and 973/20 ms):*
```
unbuffered: 2000000 bytes in 977 ms
buffered:   2000000 bytes in 20 ms
```

Both runs made the same two million `read()` calls, but the one with a buffer was about 50 times faster. (`read()` returns `-1` at the end of a stream, which is how the loop knows when to stop.)

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Wrap raw file streams, readers and writers in their buffered forms, or use `Files.newBufferedReader`/`newBufferedWriter`. Read text line by line with `readLine()`, until it returns `null`.

The cost is one more wrapper. You also have to remember that a `BufferedWriter` holds on to data until you flush or close it (`try`-with-resources closes it). The payoff is I/O that isn't slowed down by one system call after another.

</div>

---

## 6. Directories: `Files.list` and `Files.walk`

`Files.createDirectories` creates a directory, along with any missing parents. Two methods read a directory as a `Stream<Path>`. Both hold the directory open, so put both in a `try`-with-resources <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.nio.file.Files.list(Path) and walk(Path, FileVisitOption...)">[1]</abbr></a>:

- `Files.list(dir)` gives you the entries directly inside `dir`.
- `Files.walk(dir)` gives you `dir` itself, and then everything below it, at every depth.

```java run
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) throws IOException {
        Path root = Path.of("project");
        Files.createDirectories(root.resolve("src/app"));
        Files.writeString(root.resolve("README.md"), "# demo\n");
        Files.writeString(root.resolve("src/app/Main.java"), "class Main {}\n");

        try (Stream<Path> top = Files.list(root)) {
            top.map(p -> "list: " + root.relativize(p)).sorted().forEach(System.out::println);
        }
        try (Stream<Path> all = Files.walk(root)) {
            all.map(p -> "walk: " + root.relativize(p)).sorted().forEach(System.out::println);
        }
    }
}
```

**Output:**
```
list: README.md
list: src
walk: 
walk: README.md
walk: src
walk: src/app
walk: src/app/Main.java
```

**Analysis.** `list` saw the two entries at the top level: `README.md` and the directory `src`. `walk` saw five paths. The first is the root itself (relative to itself, it's the empty path), and then come all files and directories below it. The program sorts the names, because the entries of a directory come back "in no specific order" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/DirectoryStream.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.nio.file.DirectoryStream">[9]</abbr></a>.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `Files.list` for one level, and `Files.walk` for a whole tree. Always put them in a `try`-with-resources, and sort whenever the order matters.

The cost is that `walk` visits everything below the root, which could be millions of entries. To limit it, pass a maximum depth, as in `Files.walk(dir, 2)`. The payoff is that you get a directory tree as an ordinary stream, ready for `filter` and `map`.

</div>

---

## 7. Serialization

**Serialization** turns an object into a stream of bytes, and **deserialization** rebuilds an object from those bytes. "Serializability of a class is enabled by the class implementing the `java.io.Serializable` interface" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/Serializable.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.io.Serializable">[5]</abbr></a>. `Serializable` has no methods, because it's only a marker.

- `ObjectOutputStream.writeObject` writes an object, and "Objects referenced by this object are written transitively" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectOutputStream.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.io.ObjectOutputStream.writeObject(Object)">[11]</abbr></a>.
- `ObjectInputStream.readObject` reads one back, as an `Object` that you then cast.
- A field marked `transient` is "not part of the persistent state of an object" <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.3.1.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 8.3.1.3">[6]</abbr></a>. Java doesn't write it, and it comes back with its default value.
- `serialVersionUID` is a version number for the serialized form of the class. If you change the class in an incompatible way, increase it.

This program serializes into a byte array in memory, so it doesn't need a file:

```java run
import java.io.*;

import static java.lang.IO.println;

public class Main {
    static class Account implements Serializable {
        private static final long serialVersionUID = 1L;
        final String owner;
        final int balance;
        transient String sessionToken;          // not written to the stream

        Account(String owner, int balance, String sessionToken) {
            this.owner = owner;
            this.balance = balance;
            this.sessionToken = sessionToken;
        }
    }

    public static void main(String[] args) throws IOException, ClassNotFoundException {
        Account before = new Account("Ada", 120, "tok-42");

        ByteArrayOutputStream buffer = new ByteArrayOutputStream();
        try (ObjectOutputStream out = new ObjectOutputStream(buffer)) {
            out.writeObject(before);
        }
        byte[] bytes = buffer.toByteArray();
        println("serialized to " + bytes.length + " bytes");

        try (ObjectInputStream in = new ObjectInputStream(new ByteArrayInputStream(bytes))) {
            Account after = (Account) in.readObject();
            println("owner=" + after.owner + " balance=" + after.balance
                + " sessionToken=" + after.sessionToken);
            println("same object? " + (after == before));
        }
    }
}
```

**Output:**
```
serialized to 82 bytes
owner=Ada balance=120 sessionToken=null
same object? false
```

**Analysis.** The `Account` became 82 bytes, and then a *new* object with the same `owner` and `balance`. Java didn't write the `transient` token, so it came back as `null`. `readObject` declares `ClassNotFoundException`, because the JVM that reads the bytes must have the class to rebuild the object.

**Watch out: a class that isn't `Serializable`.** Every object that gets written must be serializable. Otherwise, `writeObject` throws:

```java run
import java.io.*;

public class Main {
    static class Point {                         // does not implement Serializable
        final int x, y;
        Point(int x, int y) { this.x = x; this.y = y; }
    }

    public static void main(String[] args) throws IOException {
        try (ObjectOutputStream out = new ObjectOutputStream(new ByteArrayOutputStream())) {
            out.writeObject(new Point(1, 2));
        }
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.io.NotSerializableException: Main$Point
```

`Main$Point` is the binary name of the nested class `Point`.

**Edge: records.** Java rebuilds a record through its canonical constructor: "During deserialization the record's canonical constructor is invoked to construct the record object" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectInputStream.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.io.ObjectInputStream, &quot;Records&quot;">[7]</abbr></a>. That means that the record validates its values again when you read it:

```java run
import java.io.*;

import static java.lang.IO.println;

public class Main {
    record Point(int x, int y) implements Serializable {
        Point {
            if (x < 0) throw new IllegalArgumentException("x must be >= 0");
            println("canonical constructor ran for x=" + x);
        }
    }

    public static void main(String[] args) throws IOException, ClassNotFoundException {
        ByteArrayOutputStream buffer = new ByteArrayOutputStream();
        try (ObjectOutputStream out = new ObjectOutputStream(buffer)) {
            out.writeObject(new Point(3, 4));
        }
        try (ObjectInputStream in = new ObjectInputStream(new ByteArrayInputStream(buffer.toByteArray()))) {
            println("read back: " + in.readObject());
        }
    }
}
```

**Output:**
```
canonical constructor ran for x=3
canonical constructor ran for x=3
read back: Point[x=3, y=4]
```

The constructor ran twice: once for `new Point(3, 4)`, and once during `readObject`. An ordinary class is different. Java rebuilds it *without* its own constructor: "the no-arg constructor for the first non-serializable supertype is run" <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/serialization/input.html" target="_blank" rel="noopener noreferrer"><abbr title="Java Object Serialization Specification, Java SE 25, Section 3.1">[10]</abbr></a>. The checks in its own constructor never run, so an attacker can craft bytes that get around them.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Security warning.** The `ObjectInputStream` docs open with this warning: "Deserialization of untrusted data is inherently dangerous and should be avoided" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectInputStream.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.io.ObjectInputStream">[7]</abbr></a>. `readObject` can build objects of any serializable class on the classpath, from bytes that an attacker controls.

If you must read serialized data from outside, use an `ObjectInputFilter` to restrict which classes it may contain <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectInputFilter.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.io.ObjectInputFilter">[8]</abbr></a>. For data that comes from someone you don't fully trust, prefer an explicit format such as JSON, and validate it.

</div>

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use Java serialization only between programs that you trust, and for classes that you control. Mark fields that you must not save as `transient`, and declare a `serialVersionUID`. Prefer records, because their constructor checks run again when you read them.

The cost of serialization is its traps, in security and in versioning. The payoff is that you save and restore a whole object graph (an object, and everything it refers to) in only two calls.

</div>

---

## 8. Mental-model summary

| Principle | Consequence |
|---|---|
| `Path` names a location; `Files` performs the I/O | `Path.of` never throws for a missing file; the `Files` operation does (`NoSuchFileException`) |
| `readAllLines`/`readString` load the whole file into memory | Fine for small files; a huge file can exhaust the heap |
| `Files.lines()` returns a `java.util.stream.Stream` over lines | Lazy line processing — but it's resource-backed, so close it (`try`-with-resources) |
| "stream" means two things: `java.io` bytes vs `java.util.stream` pipeline | They're unrelated types; an `InputStream` has no `map`/`filter` |
| Text is bytes through a charset; UTF-8 is variable-width | `"Café"` is 4 chars but 5 bytes; the wrong charset mangles it or throws `MalformedInputException` |
| `InputStream`/`OutputStream` move bytes; `Reader`/`Writer` move characters | `BufferedReader.readLine()` reads lines from a file or the console, `null` at the end |
| Each unbuffered `read()` can be a system call | Buffering made 2 MB of one-byte reads about 50 times faster |
| `Files.list` is one level; `Files.walk` is the whole tree | Both are resource-backed streams in unspecified order |
| Serialization writes a `Serializable` object graph as bytes | `transient` fields come back as defaults; deserializing untrusted data is dangerous |

## 9. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `NoSuchFileException` | the file does not exist, or the path is wrong | creating a `Path` does not create a file; check the path, or write the file first |
| `OutOfMemoryError` reading a file | `readAllLines`/`readString` loaded it all | `Files.lines`, or a `BufferedReader`, to read it line by line |
| A file stays open, or "too many open files" | a `Files.lines`, `list` or `walk` stream was never closed | `try`-with-resources |
| `InputStream` has no `filter` or `map` | an I/O stream is not a `java.util.stream.Stream` | `Files.lines` for a line stream |
| Non-ASCII text shows as `Ã©` | UTF-8 bytes decoded with another charset | read with the charset the file was written in |
| `MalformedInputException: Input length = 1` | the file is not valid UTF-8 | pass the file's real charset to `readString` |
| A written file is empty or cut short | a `BufferedWriter` was not flushed or closed | `try`-with-resources closes and flushes it |
| I/O is very slow | unbuffered one-byte reads or writes | a `Buffered…` wrapper |
| `Files.walk` output in a different order on another machine | directory order is not specified | `sorted()` |
| `NotSerializableException` | an object in the graph does not implement `Serializable` | implement it, or mark the field `transient` |
| A field is `null` after deserialization | it is `transient` | recompute it after reading |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "Files.readString(Path.of(\"nope.txt\")) on a missing file — where does it fail?", "options": ["At Path.of, with FileNotFoundException", "At readString, with NoSuchFileException", "It returns an empty string"], "answer": "At readString, with NoSuchFileException"}
```

```quiz
{"prompt": "You call Files.lines(file) outside try-with-resources, count the lines and move on. What is wrong?", "options": ["Nothing: the stream closes itself after count()", "count() fails, because the stream is lazy", "The file handle can stay open: the API requires try-with-resources or similar"], "answer": "The file handle can stay open: the API requires try-with-resources or similar"}
```

```quiz
{"prompt": "A UTF-8 file holds Café. What does Files.readString(file, StandardCharsets.ISO_8859_1) return?", "options": ["Café", "CafÃ©", "It throws MalformedInputException"], "answer": "CafÃ©"}
```

```quiz
{"prompt": "A BufferedReader reads a two-line file. What do the first three readLine() calls return?", "options": ["line 1, line 2, then null", "line 1, line 2, then an empty string", "line 1, line 2, then EOFException"], "answer": "line 1, line 2, then null"}
```

```quiz
{"prompt": "project/ holds README.md and src/app/Main.java. How many paths does Files.walk(Path.of(\"project\")) give?", "options": ["2", "3", "5"], "answer": "5"}
```

```quiz
{"prompt": "A Serializable class has a transient String token set to \"tok\". What is token after a write-then-read round trip?", "options": ["\"tok\"", "null", "The read throws NotSerializableException"], "answer": "null"}
```

---

## 📚 Sources

1. `java.nio.file.Files`, Java SE 25 API (`readString` and its UTF-8 default; "not intended for reading very large files"; `lines`, `list` and `walk` "must be used within a try-with-resources statement") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html</a>
2. `java.nio.file.Path`, Java SE 25 API (`resolve`, `normalize`, `relativize`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Path.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Path.html</a>
3. JEP 400: UTF-8 by Default (JDK 18) — <a href="https://openjdk.org/jeps/400" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/400</a>
4. `java.io` package summary, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/package-summary.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/package-summary.html</a>
5. `java.io.Serializable`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/Serializable.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/Serializable.html</a>
6. *The Java Language Specification, Java SE 25*, Section 8.3.1.3 "`transient` Fields" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.3.1.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.3.1.3</a>
7. `java.io.ObjectInputStream`, Java SE 25 API (the deserialization warning; records rebuilt through the canonical constructor) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectInputStream.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectInputStream.html</a>
8. `java.io.ObjectInputFilter`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectInputFilter.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectInputFilter.html</a>
9. `java.nio.file.DirectoryStream`, Java SE 25 API ("The elements returned by the iterator are in no specific order") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/DirectoryStream.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/DirectoryStream.html</a>
10. *Java Object Serialization Specification*, Java SE 25, Section 3.1 "The ObjectInputStream Class" — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/serialization/input.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/serialization/input.html</a>
11. `java.io.ObjectOutputStream`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectOutputStream.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectOutputStream.html</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. You write the string `"a€b"` with `Files.writeString`. Predict the number of bytes that `readAllBytes` reports, and the number of characters that `readString` reports. (The euro sign `€` is 3 bytes in UTF-8.)
2. Predict whether `Files.readString(Path.of("nope.txt"))` throws at `Path.of` or at `readString`, and which exception it throws.
3. Rewrite the [Section 3](#3-the-stream-name-clash) example so that it *sums* the numbers in the file with a stream. Then explain why the `Files.lines` stream needs a `try`-with-resources, while a `List.stream()` wouldn't.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. Bytes and characters in `"a€b"`**

It's 3 characters, but 5 bytes. In UTF-8, `a` and `b` take one byte each, and `€` takes three.

```java run
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws IOException {
        Path euro = Path.of("euro.txt");
        Files.writeString(euro, "a€b");
        println("bytes: " + Files.readAllBytes(euro).length);
        println("chars: " + Files.readString(euro).length());
    }
}
```

**Output:**
```
bytes: 5
chars: 3
```

**2. Reading a missing file**

It throws at `readString`, not at `Path.of`. `Path.of` only builds a name, and never touches the disk ([Section 1](#1-nio2-path-and-files)). The exception is `NoSuchFileException`:

```java run
// expects-exception: nope.txt does not exist, so readString throws
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws IOException {
        Path p = Path.of("nope.txt");
        println("built the path: " + p);
        println(Files.readString(p));
    }
}
```

**Output** *(prints a line, then a thrown exception):*
```
built the path: nope.txt
Exception in thread "main" java.nio.file.NoSuchFileException: nope.txt
```

**3. Summing the numbers in a file**

`Files.lines` holds an open file, so it needs `try`-with-resources to close it. `List.stream()` reads a list that's already in memory, so there's nothing to close.

```java run
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.stream.Stream;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws IOException {
        Path file = Path.of("nums.txt");
        Files.write(file, List.of("3", "1", "4", "1", "5"));
        int sum;
        try (Stream<String> lines = Files.lines(file)) {
            sum = lines.mapToInt(Integer::parseInt).sum();
        }
        println("sum: " + sum);
    }
}
```

**Output:**
```
sum: 14
```

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
