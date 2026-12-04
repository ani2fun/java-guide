---
title: Testing, Tooling & Packaging
summary: Tests turn "I think it works" into "the machine proves it works on every build." Java's assert is disabled by default, and a disabled assert does nothing at all, side effects included. That's why you use JUnit, whose @Test methods with assertEquals and assertThrows always run, via mvn test. Build tools (Maven, Gradle) resolve dependencies transitively, then test and package your code. An executable JAR ships it, and a missing library shows up as NoClassDefFoundError. Reading a stack trace and choosing a log level round it off. Markdown doc comments (///) document the API for javadoc. Shown with real terminal sessions.
prereqs: []
---

# Testing, Tooling & Packaging — Shipping Reliable Java

This lesson is about everything *around* the code — the things that make it trustworthy and shippable:

- **Tests** turn "I think it works" into "the machine verifies it works, on every build." Java's built-in `assert` is disabled by default, which is why projects test with a framework such as **JUnit**, whose `@Test` methods always run.
- **Build tools** (Maven and Gradle) take over the manual `javac`/`jar` steps from [Packages, Modules & the Build](/synapse/programming-languages/java/robust-oop/packages-modules-and-the-build). They resolve dependencies from coordinates, compile, run the tests, and package the result.
- An **executable JAR** is how you hand someone a program they can run with a single command.
- And when something still goes wrong, a good **debugging** strategy ties it all together.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- **Tests** turn "I think it works" into "the machine verifies it, on every build."
- Java's `assert` is disabled by default — which is why projects test with a framework such as **JUnit**.
- **Build tools** (Maven/Gradle) resolve dependencies, compile, test, and package.
- An **executable JAR** is how you ship a program someone runs with one command.

</div>

Most examples here use multi-file projects and the `javac`/`mvn`/`gradle`/`jar` tools, so they're shown as real terminal sessions. Every command and its output was run on JDK 25 and captured, and the ▶ Run blocks were compiled and run the same way.

**You'll be able to:** predict what a false `assert` does with and without `-ea`, and explain why an assertion must have no side effects; write a JUnit test with `assertEquals` and `assertThrows`, and read a failing test's report; explain what a build tool does with a single declared dependency, and write it for both Maven and Gradle; build an executable JAR, fix `no main manifest attribute` and a `NoClassDefFoundError` for a missing library, and document its API with Markdown doc comments; read a stack trace starting from the first frame in your own code, and predict which log messages a level lets through.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How to read the "The idea" boxes.** Each one is built in three moves:

1. **The mechanics** — what the compiler and the JVM *do*.
2. **A concrete bite** — a specific, runnable failure (often a real compiler error), shown so the trap is visible.
3. **The earned rule** — the decision heuristic, now justified rather than asserted, plus its cost.

</div>

---

## Table of contents

1. [Testing with assertions](#1-testing-with-assertions)
2. [JUnit](#2-junit)
3. [Build tools and dependencies](#3-build-tools-and-dependencies)
4. [Shipping an executable JAR](#4-shipping-an-executable-jar)
5. [Debugging strategy](#5-debugging-strategy)
6. [Mental-model summary](#6-mental-model-summary)
7. [Gotcha checklist](#7-gotcha-checklist)
8. [Check yourself](#-check-yourself)
9. [Sources](#-sources)

---

## 1. Testing with assertions

At the heart of any test is an **assertion**: a claim that must hold, checked automatically. Java has a built-in `assert` statement, but it's **disabled unless you pass `-ea`** (enable assertions) <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html" target="_blank" rel="noopener noreferrer"><abbr title="The java command, JDK 25 documentation (-enableassertions)">[2]</abbr></a>, which makes it unsuitable as your testing tool.

```java run
import static java.lang.IO.println;

public class Main {
    static int add(int a, int b) { return a + b; }
    public static void main(String[] args) {
        assert add(2, 2) == 5 : "add(2,2) should be 5";
        println("passed");
    }
}
```

**Output** *(a plain `java Main`, which is how the Run button starts it — assertions are off):*
```
passed
```

The same program, started with assertions enabled:

```
$ java -ea Main
Exception in thread "main" java.lang.AssertionError: add(2,2) should be 5
	at Main.main(Main.java:6)
```

**Analysis.**

- With `-ea`, a true assertion passes silently, and a false one throws `AssertionError` with its message. That's a real check.
- **Without** `-ea` (the default), the assertion is *skipped entirely*. The program printed `passed`, even though `add(2, 2) == 5` is false.

An assertion that the JVM ignores by default is worthless as a test. That's the motivation for a testing framework whose checks *always* run.

**The idea.**
*The mechanics.* `assert cond : msg` throws `AssertionError` if `cond` is false — but only when assertions are enabled. When they're disabled, the JLS says the statement "has no effect whatsoever" <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.10" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 14.10">[1]</abbr></a>. Assertions were designed for internal sanity checks during development, not as a testing mechanism.

*Concrete bite.* The first run is the trap: `java Main` printed `passed` for code that's wrong.

*Watch out: an assertion with a side effect.* "No effect whatsoever" includes the condition itself: it isn't even evaluated. So if you put work inside an `assert`, that work vanishes along with the assertion:

```java run
import static java.lang.IO.println;

public class Main {
    static int checks = 0;

    static boolean counted(boolean ok) {
        checks++;
        return ok;
    }

    public static void main(String[] args) {
        assert counted(true) : "never fails";
        println("checks = " + checks);
    }
}
```

**Output** *(a plain `java Main`):*
```
checks = 0
```

```
$ java -ea Main
checks = 1
```

The same program behaves differently depending on a launch flag. So keep every `assert` condition free of side effects.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Use `assert` only for optional internal invariant checks with side-effect-free conditions, and remember that it's off by default. For actual tests, use a real test framework.

- The cost of `assert` is exactly that default-off behavior.
- The payoff of a framework, coming up next, is checks that always run, with rich assertions and reporting.

</div>

---

## 2. JUnit

**JUnit** is a testing framework for Java:

- You write test methods marked `@Test`. An **annotation** such as `@Test` is a marker that a tool reads. You've already met `@Override`, which the compiler reads, in [Inheritance & Polymorphism](/synapse/programming-languages/java/robust-oop/inheritance-and-polymorphism).
- Each test asserts the expected behavior with `assertEquals`, `assertThrows`, and friends.
- The framework discovers and runs all of them, every time.

Here's a class and its test, written against JUnit 5's Jupiter API. JUnit 6 (6.1.3 at the time of writing) keeps that API and requires Java 17 <a href="https://docs.junit.org/current/user-guide/" target="_blank" rel="noopener noreferrer"><abbr title="JUnit User Guide, current (6.1.3)">[5]</abbr></a>, and this same test class passes unchanged against 6.1.3.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Not runnable here.** This block is two files in a Maven layout, and it needs the JUnit library. The sandbox's Run button can't build it, so the terminal sessions below show real runs instead.

</div>

```java
// requires: JUnit 5 and a two-file Maven layout — not runnable in the sandbox
// src/main/java/Calculator.java
public class Calculator {
    public int add(int a, int b) { return a + b; }
    public int divide(int a, int b) { return a / b; }
}

// src/test/java/CalculatorTest.java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {
    @Test
    void addsTwoNumbers() {
        assertEquals(5, new Calculator().add(2, 3));
    }

    @Test
    void divideByZeroThrows() {
        assertThrows(ArithmeticException.class, () -> new Calculator().divide(1, 0));
    }
}
```

Run the tests with the build tool (this is the end of the output):

```
$ mvn test
[INFO] Running CalculatorTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.027 s -- in CalculatorTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
```

**Analysis.** JUnit found both `@Test` methods and ran them:

- `addsTwoNumbers` checked that `add(2, 3)` equals `5`, using `assertEquals(expected, actual)`.
- `divideByZeroThrows` checked that dividing by zero throws. `assertThrows(ExceptionType, lambda)` runs the [lambda](/synapse/programming-languages/java/robust-oop/nested-and-anonymous-classes-and-lambdas), and passes only if it throws the named [exception](/synapse/programming-languages/java/robust-oop/exceptions).

Both passed: `Tests run: 2, Failures: 0`. Unlike `assert`, these checks *always* run.

**The idea.**
*The mechanics.* JUnit finds every method marked `@Test`. Test classes and methods don't need to be `public`, but they must not be `private` <a href="https://docs.junit.org/5.10.2/user-guide/index.html" target="_blank" rel="noopener noreferrer"><abbr title="JUnit 5.10.2 User Guide, Section 2.3 Test Classes and Methods">[4]</abbr></a>. JUnit creates a fresh instance of the test class before each test method, so one test's fields can't leak into the next <a href="https://docs.junit.org/5.10.2/user-guide/index.html" target="_blank" rel="noopener noreferrer"><abbr title="JUnit 5.10.2 User Guide, Section 2.11 Test Instance Lifecycle">[4]</abbr></a>. A failed assertion throws, and JUnit records that test as failed.

*Concrete bite: a failing test.* Change the expected value to `4` — a wrong expectation — and run again. The report names the test, the line, and both values, and Maven then fails the build (output trimmed at `…`):

```
$ mvn test
[ERROR] Tests run: 2, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.032 s <<< FAILURE! -- in CalculatorTest
[ERROR] CalculatorTest.addsTwoNumbers -- Time elapsed: 0.004 s <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: <4> but was: <5>
…
[ERROR] Failures: 
[ERROR]   CalculatorTest.addsTwoNumbers:7 expected: <4> but was: <5>
[INFO] 
[ERROR] Tests run: 2, Failures: 1, Errors: 0, Skipped: 0
[INFO] 
[INFO] ------------------------------------------------------------------------
[ERROR] BUILD FAILURE
```

`expected: <4> but was: <5>` shows why argument order matters: the expected value comes first. The real power here is regression protection. Once `divideByZeroThrows` exists, anyone who later breaks that behavior gets a red build. The test becomes a permanent, executable specification.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Write JUnit tests for the behavior you care about: the happy path, the edge cases, and the exceptions. Run them as part of your build, so that failures block shipping.

- The cost: writing and maintaining tests, which are code too, and can rot.
- The payoff: a machine-checked safety net that catches regressions immediately, and lets you refactor without fear.

</div>

---

## 3. Build tools and dependencies

Once you're past a couple of files, manual `javac` doesn't scale. You need dependencies (libraries), a test phase, and packaging. **Maven** and **Gradle** automate all of it, working from a project descriptor.

Maven's `pom.xml` declares the project and its dependencies by **coordinates** (`groupId:artifactId:version`). The tool fetches those dependencies — and *their* dependencies — from a repository:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.example</groupId>
  <artifactId>calc</artifactId>
  <version>1.0</version>
  <properties>
    <maven.compiler.release>25</maven.compiler.release>
  </properties>
  <dependencies>
    <dependency>
      <groupId>org.junit.jupiter</groupId>
      <artifactId>junit-jupiter</artifactId>
      <version>5.10.2</version>
      <scope>test</scope>
    </dependency>
  </dependencies>
</project>
```

`mvn package` runs the lifecycle's phases in order, one after another: compile, test, then package <a href="https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html" target="_blank" rel="noopener noreferrer"><abbr title="Apache Maven, Introduction to the Build Lifecycle">[6]</abbr></a>. A real run, filtered down to its plugin lines and results, shows that order:

```
$ mvn package
[INFO] --- compiler:3.16.0:compile (default-compile) @ calc ---
[INFO] --- compiler:3.16.0:testCompile (default-testCompile) @ calc ---
[INFO] --- surefire:3.6.0:test (default-test) @ calc ---
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
[INFO] --- jar:3.5.1:jar (default-jar) @ calc ---
[INFO] BUILD SUCCESS
```

**Analysis.** The `<dependency>` block is all it takes to use JUnit. Ask Maven for the dependency tree, though, and that one declaration turns out to be eight libraries: the one you declared, plus seven more:

```
$ mvn dependency:tree
[INFO] com.example:calc:jar:1.0
[INFO] \- org.junit.jupiter:junit-jupiter:jar:5.10.2:test
[INFO]    +- org.junit.jupiter:junit-jupiter-api:jar:5.10.2:test
[INFO]    |  +- org.opentest4j:opentest4j:jar:1.3.0:test
[INFO]    |  +- org.junit.platform:junit-platform-commons:jar:1.10.2:test
[INFO]    |  \- org.apiguardian:apiguardian-api:jar:1.1.2:test
[INFO]    +- org.junit.jupiter:junit-jupiter-params:jar:5.10.2:test
[INFO]    \- org.junit.jupiter:junit-jupiter-engine:jar:5.10.2:test
[INFO]       \- org.junit.platform:junit-platform-engine:jar:1.10.2:test
```

`<scope>test</scope>` makes a dependency "only available for the test compilation and execution phases" <a href="https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html" target="_blank" rel="noopener noreferrer"><abbr title="Apache Maven, Introduction to the Dependency Mechanism">[7]</abbr></a>. So the JAR that `mvn package` built holds `Calculator.class`, and not a single JUnit class:

```
$ jar --list --file target/calc-1.0.jar
META-INF/
META-INF/MANIFEST.MF
META-INF/maven/
META-INF/maven/com.example/
META-INF/maven/com.example/calc/
Calculator.class
META-INF/maven/com.example/calc/pom.xml
META-INF/maven/com.example/calc/pom.properties
```

**Gradle.** The same project in Gradle's Kotlin DSL (`build.gradle.kts`) needs three pieces, not one <a href="https://docs.gradle.org/current/userguide/java_testing.html" target="_blank" rel="noopener noreferrer"><abbr title="Gradle User Guide, Testing in Java & JVM projects">[8]</abbr></a>:

```kotlin
plugins {
    java
}

repositories {
    mavenCentral()
}

dependencies {
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.2")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.test {
    useJUnitPlatform()
}
```

With this file, `gradle test` ran both tests, and they passed. Leave out `useJUnitPlatform()`, and Gradle 9.8.2 fails with "the test task did not discover any tests to execute". Leave out the launcher line, and it says `Failed to load JUnit Platform`.

**The idea.**
*The mechanics.* A build tool models the project as a descriptor (`pom.xml` or `build.gradle.kts`) plus a fixed sequence of steps. It resolves the dependency graph from repositories such as Maven Central, caches the artifacts locally, compiles, runs the tests, and packages — the same way on every machine.

*Concrete bite.* Transitive resolution is the real value here: declaring one dependency pulled in seven more. When two paths bring in different versions of the same library, Maven picks the "nearest definition", meaning the version closest to your project in the tree <a href="https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html" target="_blank" rel="noopener noreferrer"><abbr title="Apache Maven, Introduction to the Dependency Mechanism">[7]</abbr></a>. Doing all this by hand — tracking which JAR needs which other JAR — is the "JAR hell" that build tools were invented to end.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Use a build tool (Maven or Gradle) for any real project. Declare dependencies by coordinates, give test libraries the test scope, and let the tool resolve, compile, test, and package.

- The cost: learning the tool's model and conventions, plus the occasional round of dependency-conflict debugging.
- The payoff: reproducible builds with managed transitive dependencies — the baseline for collaborating and shipping.

</div>

---

## 4. Shipping an executable JAR

A **JAR** (Java ARchive) is a ZIP file of classes, plus a manifest at `META-INF/MANIFEST.MF` <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/jar/jar.html" target="_blank" rel="noopener noreferrer"><abbr title="JAR File Specification, JDK 25">[9]</abbr></a>. To hand someone a runnable program, package it as an **executable JAR**: its manifest names the `Main-Class`, so `java -jar` can launch it directly.

```
$ javac Greeting.java
$ jar --create --file app.jar --main-class Greeting Greeting.class
$ java -jar app.jar
Hello from an executable JAR!
```

**Output** *(real captured session):*
```
Hello from an executable JAR!
```

**Analysis.** `jar --create` bundled the compiled class into `app.jar`, and `--main-class` recorded `Greeting` as the entry point. You can see it in the manifest:

```
$ unzip -p app.jar META-INF/MANIFEST.MF
Manifest-Version: 1.0
Created-By: 25.0.5 (Eclipse Adoptium)
Main-Class: Greeting
```

`java -jar app.jar` read that `Main-Class` line and ran `main`: one file, one command.

This is a plain, **non-modular** JAR, because it has no `module-info.class`. A JAR that does have one is a **modular JAR**. [Packages, Modules & the Build](/synapse/programming-languages/java/robust-oop/packages-modules-and-the-build) builds both kinds, and also shows how a plain JAR on the module path becomes an automatic module, and how `jlink` makes a runtime image.

*Watch out: a JAR with no `Main-Class`.* Build the JAR without `--main-class`, and `java -jar` has no class to start. The same goes for the JAR that `mvn package` built in [Section 3](#3-build-tools-and-dependencies):

```
$ jar --create --file plain.jar Greeting.class
$ java -jar plain.jar
no main manifest attribute, in plain.jar
$ java -cp plain.jar Greeting
Hello from an executable JAR!
```

Naming the class on the command line, with the JAR on the classpath, still works.

**The idea.**
*The mechanics.* With `-jar`, "the specified JAR file is the source of all user classes, and other class path settings are ignored" <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html" target="_blank" rel="noopener noreferrer"><abbr title="The java command, JDK 25 documentation (-jar)">[2]</abbr></a>. A JAR contains only *your* classes, so any library your code uses has to come from somewhere else.

*Concrete bite.* Here, `com.example.App` calls `Shout.loud` from a library, `acme.jar`. The app was compiled against the library, but the executable JAR holds only `App` (output trimmed at `…`):

```
$ java -jar app.jar
starting
Exception in thread "main" java.lang.NoClassDefFoundError: com/acme/Shout
	at com.example.App.main(App.java:8)
Caused by: java.lang.ClassNotFoundException: com.acme.Shout
…
$ java -cp acme.jar -jar app.jar
starting
Exception in thread "main" java.lang.NoClassDefFoundError: com/acme/Shout
	at com.example.App.main(App.java:8)
Caused by: java.lang.ClassNotFoundException: com.acme.Shout
…
```

- The program *did* start — `starting` printed. It failed at the first line that used `Shout`.
- `-cp acme.jar` changed nothing, because `-jar` ignores it.

Here are three fixes, each one tested.

**Fix 1: name the classpath yourself.** `java -cp app.jar:acme.jar com.example.App` printed `starting`, then `HELLO!`. (On Windows, separate the entries with `;` instead <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html" target="_blank" rel="noopener noreferrer"><abbr title="The java command, JDK 25 documentation (-cp)">[2]</abbr></a>.)

**Fix 2: a `Class-Path` manifest line.** This line lists the library by a URL relative to the JAR's own location <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/jar/jar.html" target="_blank" rel="noopener noreferrer"><abbr title="JAR File Specification, JDK 25 (Class-Path Attribute)">[9]</abbr></a>. Here, `cp.txt` held the line `Class-Path: acme.jar`, and `--manifest` merged it in <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/jar.html" target="_blank" rel="noopener noreferrer"><abbr title="The jar command, JDK 25 documentation">[3]</abbr></a>:

```
$ jar --create --file app2.jar --main-class com.example.App --manifest cp.txt -C app-classes .
$ java -jar app2.jar
starting
HELLO!
```

But copy `app2.jar` to another directory without `acme.jar`, and the `NoClassDefFoundError` comes right back.

**Fix 3: a fat JAR**, also called an uber JAR, which carries the library's classes inside it:

```
$ jar --create --file fat.jar --main-class com.example.App -C app-classes . -C lib-classes .
$ jar --list --file fat.jar
META-INF/
META-INF/MANIFEST.MF
com/
com/example/
com/example/App.class
com/acme/
com/acme/Shout.class
```

Copied on its own to another directory, `java -jar fat.jar` printed `starting`, then `HELLO!`.

In practice, a build tool produces the fat JAR for you, through a plugin such as Maven's Shade plugin, which packages "the artifact in an uber-jar, including its dependencies" <a href="https://maven.apache.org/plugins/maven-shade-plugin/" target="_blank" rel="noopener noreferrer"><abbr title="Apache Maven Shade Plugin">[13]</abbr></a>.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Ship an executable JAR built by your build tool — a fat JAR, for an app with dependencies — and run it with `java -jar`.

- The cost: configuring the packaging plugin, and a larger artifact.
- The payoff: one self-contained file that anyone with a JVM can run. That's the compile-once, run-anywhere promise of [What Java Is & Running Code](/synapse/programming-languages/java/first-steps/what-java-is-and-running-code), delivered as a single command.

</div>

**Documentation ships too.** A library's users read its API documentation, which the `javadoc` tool generates from **documentation comments** in the source <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/javadoc.html" target="_blank" rel="noopener noreferrer"><abbr title="The javadoc command, JDK 25 documentation">[16]</abbr></a>. A traditional doc comment is written in HTML between `/**` and `*/`. Since JDK 23, you can write it in Markdown instead, on lines that each begin with `///` <a href="https://openjdk.org/jeps/467" target="_blank" rel="noopener noreferrer"><abbr title="JEP 467: Markdown Documentation Comments (JDK 23)">[14]</abbr></a> <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/javadoc/doc-comment-spec.html#markdown-documentation-comments" target="_blank" rel="noopener noreferrer"><abbr title="Documentation Comment Specification for the Standard Doclet (JDK 25), &quot;Markdown Documentation Comments&quot;">[15]</abbr></a>. To the compiler, they're ordinary comments, so the program runs as usual:

```java run
import static java.lang.IO.println;

/// Converts temperatures between scales.
///
/// Every method here is **pure**: it never changes any state.
public class Main {
    /// Converts degrees Celsius to degrees Fahrenheit.
    ///
    /// For example, `toFahrenheit(100)` returns `212.0`.
    ///
    /// @param celsius the temperature in degrees Celsius
    /// @return the same temperature in degrees Fahrenheit
    public static double toFahrenheit(double celsius) {
        return celsius * 9 / 5 + 32;
    }

    public static void main(String[] args) {
        println(toFahrenheit(100));
        println(toFahrenheit(-40));
    }
}
```

**Output:**
```
212.0
-40.0
```

Run `javadoc` on the same file, and it turns the Markdown into HTML. `-quiet` hides the progress messages, so only the warnings are left:

```
$ javadoc -quiet -d docs Main.java
Main.java:6: warning: use of default constructor, which does not provide a comment
public class Main {
       ^
Main.java:17: warning: no comment
    public static void main(String[] args) {
                       ^
2 warnings
$ grep -o '<p>For example.*</p>' docs/Main.html
<p>For example, <code>toFahrenheit(100)</code> returns <code>212.0</code>.</p>
```

**Output** *(real captured session on JDK 25):*
```
<p>For example, <code>toFahrenheit(100)</code> returns <code>212.0</code>.</p>
```

The backticks became `<code>`, and `**pure**` became `<strong>pure</strong>` in the class description. Block tags such as `@param` and `@return` work as before. The two warnings are the tool checking coverage: every public element should have a comment, including the constructor that the compiler adds for you. On JDK 22 or earlier, `javadoc` treats `///` lines as plain comments, and also warns `no comment` on the class and on `toFahrenheit`.

---

## 5. Debugging strategy

When a test goes red or production misbehaves, debug methodically, not by guesswork. Here's the toolkit:

- **Read the stack trace.** It names the exception and the exact line.
- **Reproduce** the failure reliably. A failing test is the ideal reproduction.
- **Inspect state** with a debugger (the JDK ships `jdb` <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/jdb.html" target="_blank" rel="noopener noreferrer"><abbr title="The jdb command, JDK 25 documentation">[10]</abbr></a>, and every IDE has one), or with targeted logging.
- **Bisect**: narrow the problem down by halving it (which commit, which input, which method) until you've isolated the cause.

A stack trace is a map, and you read it from the top:

```java run
import java.util.Map;

import static java.lang.IO.println;

public class Main {
    static int parsePort(String text) {
        return Integer.parseInt(text);
    }

    static int loadPort(Map<String, String> config) {
        return parsePort(config.get("port"));
    }

    public static void main(String[] args) {
        println("loading config");
        int port = loadPort(Map.of("host", "localhost"));
        println("port " + port);
    }
}
```

**Output** *(prints `loading config`, then a thrown exception):*
```
loading config
Exception in thread "main" java.lang.NumberFormatException: Cannot parse null string
	at java.base/java.lang.Integer.parseInt(Integer.java:527)
	at java.base/java.lang.Integer.parseInt(Integer.java:662)
	at Main.parsePort(Main.java:7)
	at Main.loadPort(Main.java:11)
	at Main.main(Main.java:16)
```

**Analysis.**

- The first line says *what* happened (`NumberFormatException`) and *why* (`Cannot parse null string`).
- The frames say *where*, innermost call first. Skip the `java.base` frames, since the bug is rarely in the JDK. (Their line numbers also differ between JDK builds.)
- The first frame in your own code is `Main.parsePort(Main.java:7)`. But the `null` came from further down: `loadPort` asked for a `"port"` key that the map doesn't have.

The single most effective debugging move is to turn the bug into a **failing test**. It reproduces the problem on demand, tells you the moment you've fixed it, and then stays behind as a regression guard.

**Logging.** A log message records state as the program runs, along with a **level** that says how much it matters. The JDK's own logging API is `java.util.logging` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.logging/java/util/logging/package-summary.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.logging">[11]</abbr></a>. Its default configuration lets through `INFO` and above, and drops `FINE` and lower <abbr title="JDK 25, conf/logging.properties (.level= INFO)">[12]</abbr>. This program sends each record to standard output, so you can see which ones get through:

```java run
import java.util.logging.Handler;
import java.util.logging.Level;
import java.util.logging.LogRecord;
import java.util.logging.Logger;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Logger log = Logger.getLogger("orders");
        log.setUseParentHandlers(false);          // no copy on System.err
        log.addHandler(new Handler() {            // print each record to System.out
            @Override public void publish(LogRecord r) {
                println(r.getLevel() + " " + r.getLoggerName() + ": " + r.getMessage());
            }
            @Override public void flush() {}
            @Override public void close() {}
        });

        println("level: " + log.getLevel() + ", parent: " + log.getParent().getLevel());
        log.info("order 42 received");
        log.fine("order 42 has 3 lines");         // below INFO: dropped
        log.warning("order 42 is missing a postcode");

        log.setLevel(Level.FINE);
        log.fine("order 43 has 1 line");          // now published
    }
}
```

**Output:**
```
level: null, parent: INFO
INFO orders: order 42 received
WARNING orders: order 42 is missing a postcode
FINE orders: order 43 has 1 line
```

The `orders` logger had no level of its own (`null`), so it used its parent's level, `INFO`. That's why the first `fine` message was dropped. After `setLevel(Level.FINE)`, the second one got through.

**The idea.**
*The mechanics.* A debugger pauses the JVM at a breakpoint, and lets you inspect variables and step through execution. Logging records state over time. A failing test pins down the exact behavior. Each one turns "it's broken somewhere" into concrete, observable facts.

*Concrete bite.* The anti-pattern is changing code at random, hoping the symptom disappears. That often hides the bug instead of fixing it, or breaks something else. Reproduce first, understand the cause, *then* fix — a fix you can't explain isn't a fix.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Debug by reproducing the problem (ideally as a failing test), following the stack trace to the cause, and inspecting state with a debugger or logging — not by guessing.

- The cost: the discipline to understand before you edit.
- The payoff: fixes that address the real cause, plus a regression test that keeps the bug dead.

</div>

---

## 6. Mental-model summary

| Principle | Consequence |
|---|---|
| `assert` is disabled by default (`-ea` to enable) | It silently skips in normal runs — useless as a test mechanism |
| A disabled `assert` does not evaluate its condition | Side effects inside an `assert` happen only with `-ea` |
| JUnit `@Test` methods with assertions always run | `assertEquals(expected, actual)`/`assertThrows` check behavior; a failure fails the build |
| Build tools resolve dependencies by coordinates and run the lifecycle | One `<dependency>` pulls in its transitive dependencies; `mvn package` compiles, tests, then packages |
| Test-scoped dependencies stay out of the shipped JAR | The artifact holds your classes only |
| An executable JAR's manifest names the `Main-Class` | `java -jar app.jar` runs it; with `-jar`, `-cp` is ignored |
| `javadoc` builds API docs from doc comments | Write them in Markdown with `///` (JDK 23+), or in HTML with `/** */` |
| A library missing at run time fails where it is first used | `NoClassDefFoundError`; fix with a classpath, `Class-Path`, or a fat JAR |
| Debug by reproduce → read the trace → inspect → fix | A failing test is the best reproduction and a permanent regression guard |
| A log level filters messages | The default passes `INFO` and above; `FINE` needs a lower level |

## 7. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `assert` "tests" pass for broken code | assertions are off by default | use JUnit, whose checks always run (or `-ea` for internal invariants) |
| A program behaves differently with `-ea` | an `assert` condition has a side effect | move the work out of the `assert` |
| `expected: <4> but was: <5>` for a correct method | the expected and actual arguments of `assertEquals` are swapped, or the expectation is wrong | expected first, actual second |
| `mvn`/`gradle` can't find a class you use | the dependency isn't declared | add it by coordinates in `pom.xml` or `build.gradle.kts` |
| Gradle: "did not discover any tests to execute" | `useJUnitPlatform()` is missing | add `tasks.test { useJUnitPlatform() }` |
| Gradle: `Failed to load JUnit Platform` | the platform launcher is not on the test runtime classpath | add `testRuntimeOnly("org.junit.platform:junit-platform-launcher")` |
| `no main manifest attribute, in app.jar` | the JAR has no `Main-Class` | build it with `--main-class` (or the build tool's config), or run `java -cp app.jar <class>` |
| `NoClassDefFoundError` from `java -jar app.jar` | the JAR lacks a library it needs | a fat JAR, a `Class-Path` line, or `java -cp app.jar:lib.jar <class>` |
| `java -cp lib.jar -jar app.jar` still can't find the library | `-jar` ignores every other classpath setting | use one of the three fixes above |
| A `fine` log message never appears | the default level is `INFO` | set the logger's level to `FINE`, and its handler's too |
| Debugging by random edits | no reproduction | reproduce the failure as a test, read the stack trace to the cause, then fix — and keep the test |
| A breakpoint inside a loop stops on every pass, but only one pass goes wrong | a plain line breakpoint stops every time the line runs | make it a conditional breakpoint whose condition describes the bad value, or set an exception breakpoint on the exception's class |
| The failure happens on some runs and not others | the bad value depends on chance: random numbers, the clock, thread timing | make it repeatable first (a fixed seed, a fixed input, a failing test), then debug |

</div>

**Go deeper:** [Why Does the Stack Trace Blame the Wrong Method?](/synapse/programming-languages/java/deep-dives/stack-traces-and-the-debugger) shows what an IDE does when you press Run or Debug. It covers when to choose a conditional or an exception breakpoint, and shows why a crash that depends on chance has to be made repeatable before a debugger can help.

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "This is the program's only statement; log prints its argument and returns true. What does java Main print, and what does java -ea Main print?", "input": "assert log(\"checked\");", "lang": "java", "options": ["checked, both times", "nothing with java Main; checked with java -ea Main", "checked with java Main; nothing with java -ea Main"], "answer": "nothing with java Main; checked with java -ea Main"}
```

```quiz
{"prompt": "A JUnit test runs assertEquals(4, calc.add(2, 3)), and add is correct. What does the failure report say?", "options": ["expected: <5> but was: <4>", "expected: <4> but was: <5>", "Nothing: the test passes"], "answer": "expected: <4> but was: <5>"}
```

```quiz
{"prompt": "A pom.xml declares one dependency, org.junit.jupiter:junit-jupiter, with <scope>test</scope>. Which statement is true?", "options": ["Maven downloads only junit-jupiter; you add its dependencies by hand", "Maven also resolves junit-jupiter's own dependencies, and none of them go into the packaged JAR", "The JUnit classes are packaged into target/calc-1.0.jar"], "answer": "Maven also resolves junit-jupiter's own dependencies, and none of them go into the packaged JAR"}
```

```quiz
{"prompt": "app.jar has Main-Class: com.example.App and no Class-Path. App uses a class from lib.jar. Which command runs it?", "options": ["java -cp lib.jar -jar app.jar", "java -jar app.jar lib.jar", "java -cp app.jar:lib.jar com.example.App"], "answer": "java -cp app.jar:lib.jar com.example.App"}
```

```quiz
{"prompt": "With the JDK's default logging configuration, a logger with no level of its own gets log.info(\"a\"), log.fine(\"b\") and log.warning(\"c\"). Which messages are published?", "options": ["a and c", "a, b and c", "only c"], "answer": "a and c"}
```

Write a `pom.xml` `<dependency>` for a library `com.acme:widgets:2.1.0` that your main code uses. What does `mvn package` do with it, and why does `java -jar` on the result fail?

<details>
<summary>Show the answer</summary>

```xml
<dependency>
  <groupId>com.acme</groupId>
  <artifactId>widgets</artifactId>
  <version>2.1.0</version>
</dependency>
```

With no `<scope>`, the scope is `compile`, which is the default <a href="https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html" target="_blank" rel="noopener noreferrer"><abbr title="Apache Maven, Introduction to the Dependency Mechanism">[7]</abbr></a>. `mvn package` downloads `widgets` and its own dependencies, compiles your code against them, runs the tests, and builds a JAR containing only *your* classes.

That JAR has no `Main-Class` unless you configure one, so `java -jar` says `no main manifest attribute`. Configure it, and `java -jar` then fails with `NoClassDefFoundError` at the first use of a `widgets` class, because the library isn't inside the JAR, and `-jar` ignores `-cp`. A fat JAR bundles the library in.

</details>

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 14.10 "The `assert` Statement" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.10" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.10</a>
2. The `java` command, JDK 25 documentation (`-enableassertions`; `-jar`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html</a>
3. The `jar` command, JDK 25 documentation — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/jar.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/man/jar.html</a>
4. JUnit 5.10.2 User Guide (Section 2.1 annotations, Section 2.3 test classes and methods, Section 2.11 test instance lifecycle) — <a href="https://docs.junit.org/5.10.2/user-guide/index.html" target="_blank" rel="noopener noreferrer">https://docs.junit.org/5.10.2/user-guide/index.html</a>
5. JUnit User Guide, current (6.1.3; "JUnit requires Java 17 (or higher) at runtime") — <a href="https://docs.junit.org/current/user-guide/" target="_blank" rel="noopener noreferrer">https://docs.junit.org/current/user-guide/</a>
6. Apache Maven, *Introduction to the Build Lifecycle* — <a href="https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html" target="_blank" rel="noopener noreferrer">https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html</a>
7. Apache Maven, *Introduction to the Dependency Mechanism* (transitive dependencies, "nearest definition", scopes) — <a href="https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html" target="_blank" rel="noopener noreferrer">https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html</a>
8. Gradle User Guide, *Testing in Java & JVM projects* (`useJUnitPlatform`) — <a href="https://docs.gradle.org/current/userguide/java_testing.html" target="_blank" rel="noopener noreferrer">https://docs.gradle.org/current/userguide/java_testing.html</a>
9. JAR File Specification, JDK 25 (`Main-Class`; the `Class-Path` attribute) — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/jar/jar.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/jar/jar.html</a>
10. The `jdb` command, JDK 25 documentation — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/jdb.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/man/jdb.html</a>
11. `java.util.logging`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.logging/java/util/logging/package-summary.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.logging/java/util/logging/package-summary.html</a>
12. JDK 25, `conf/logging.properties` (`.level= INFO`; `ConsoleHandler.level = INFO`), in every JDK 25 installation
13. Apache Maven Shade Plugin — <a href="https://maven.apache.org/plugins/maven-shade-plugin/" target="_blank" rel="noopener noreferrer">https://maven.apache.org/plugins/maven-shade-plugin/</a>
14. JEP 467: Markdown Documentation Comments (JDK 23) — <a href="https://openjdk.org/jeps/467" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/467</a>
15. *Documentation Comment Specification for the Standard Doclet (JDK 25)*, "Markdown Documentation Comments" ("consecutive lines, each beginning with optional whitespace followed by `///`") — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/javadoc/doc-comment-spec.html#markdown-documentation-comments" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/javadoc/doc-comment-spec.html#markdown-documentation-comments</a>
16. The `javadoc` command, JDK 25 documentation — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/javadoc.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/man/javadoc.html</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. Predict what `java Main` (no `-ea`) prints for a program whose only statement is a *false* `assert`, compared with `java -ea Main`.
2. Predict whether a JUnit test `assertEquals(4, calc.add(2, 3))` passes, and what the failure message would show.
3. Write a `pom.xml` `<dependency>` for a library `com.acme:widgets:2.1.0`. Explain what `mvn package` does with it, and why you need a fat JAR to run the result with `java -jar`.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. A false `assert` with and without `-ea`**

A plain `java Main` prints nothing for the assertion: assertions are off, so the JVM skips the statement entirely, condition included. `java -ea Main` throws an `AssertionError` with the message. Here the assertion is followed by one `println`, so you can see that the program carries on:

```java run
import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        assert 1 + 1 == 3 : "1 + 1 is not 3";
        println("no assertion fired");
    }
}
```

**Output** *(a plain `java Main`, which is how the Run button starts it):*
```
no assertion fired
```

The same program, started with assertions enabled:

```
$ java -ea Main
Exception in thread "main" java.lang.AssertionError: 1 + 1 is not 3
	at Main.main(Main.java:5)
```

**2. `assertEquals(4, calc.add(2, 3))`**

The test fails, because `add(2, 3)` is `5`. The report reads `expected: <4> but was: <5>`: the first argument is the expected value, and the second is what the code returned. JUnit can't run in the sandbox, so the real `mvn test` run in [Section 2](#2-junit) is the proof. It shows this exact line, and then `BUILD FAILURE`.

**3. A dependency on `com.acme:widgets:2.1.0`**

```xml
<dependency>
  <groupId>com.acme</groupId>
  <artifactId>widgets</artifactId>
  <version>2.1.0</version>
</dependency>
```

With no `<scope>`, the scope is `compile`. `mvn package` downloads `widgets` and its own dependencies, compiles your code against them, runs the tests, and builds a JAR that holds only *your* classes. `java -jar` ignores `-cp`, so at the first use of a `widgets` class the run fails with `NoClassDefFoundError`. A fat JAR copies the library's classes into your JAR, so `java -jar` finds them.

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
