---
title: Packages, Modules & the Build
summary: Packages give classes a namespace, and the classpath finds them. Across package boundaries, access modifiers take on a second meaning. The JPMS module system (module-info.java) makes a JAR's dependencies and exported packages explicit, enforcing strong encapsulation even on public types. opens grants reflection, provides and uses wire up services through ServiceLoader, and classpath code and plain JARs land in the unnamed and automatic modules. JARs bundle compiled classes, jlink builds a trimmed runtime image, and Maven and Gradle automate the whole build. An import module declaration (JDK 25) imports every package a module exports. Shown with real, verified terminal sessions.
prereqs: []
---

# Packages, Modules & the Build — Organizing and Shipping Code

Everything so far has fit in a single file. Real programs have hundreds of classes in many files, and they use libraries. You also build them, and ship the result as files that others can run. Java has several layers of tools for all of that:

- **Packages** group related classes into namespaces (so that two classes can share a short name), and the **classpath** tells the tools where to find them.
- **Access modifiers** get their full meaning. The difference between `public` and package-private becomes a *boundary* between packages.
- The **module system** (JPMS, `module-info.java`) goes one level higher. A module declares which packages it **exports** and which modules it **requires**. So even a `public` class stays hidden, unless its module exports its package.
- **JARs** bundle compiled classes into a single file. **Maven/Gradle** automate compiling, fetching dependencies, and packaging.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- **Packages** give classes a namespace, and the **classpath** tells the tools where to find them.
- **Access modifiers** become a real boundary *between* packages.
- The **module system** (`module-info.java`) makes `exports`/`requires` explicit. Even a `public` type stays hidden, unless its module exports its package.
- **JARs** bundle classes, and **Maven/Gradle** automate the whole build.

</div>

Most of these examples need *several files*, and use the `javac`, `jar`, `java` and `jlink` tools, so you'll see them as terminal sessions. The ▶ Run sandbox on this page compiles only a single file, so it can't build a project with several packages. We ran every command below on JDK 25 and pasted in the output, instead of typing it by hand.

**You'll be able to:** predict where `javac -d` puts a class file, and which `java -cp` command runs it; predict from a type's modifier and its module's `exports` and `requires` whether code in another package or module can use it; import a whole module and resolve the clash it can cause, and fix reflection that `exports` can't allow with `opens`; wire up a service with `provides … with`, `uses` and `ServiceLoader`; name the module that a plain JAR on the module path becomes, and build a runtime image with `jlink`.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the compiler and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [Packages and the classpath](#1-packages-and-the-classpath)
2. [Encapsulation across packages](#2-encapsulation-across-packages)
3. [Modules: `module-info.java`](#3-modules-module-infojava)
4. [Reflection and `opens`](#4-reflection-and-opens)
5. [Services: `provides`, `uses` and `ServiceLoader`](#5-services-provides-uses-and-serviceloader)
6. [The unnamed module and automatic modules](#6-the-unnamed-module-and-automatic-modules)
7. [JARs, runtime images and build tools](#7-jars-runtime-images-and-build-tools)
8. [Mental-model summary](#8-mental-model-summary)
9. [Gotcha checklist](#9-gotcha-checklist)
10. [Check yourself](#-check-yourself)
11. [Sources](#-sources)

---

## 1. Packages and the classpath

A class declares its **package** with a `package` line. By convention, its source file sits in a directory path that matches the package name. Code in other packages uses its fully-qualified name (package plus class name), or an `import`. Here, a `Main` in `com.example` imports a helper class from `com.example.util`:

```java
// requires: two source files in two packages — not runnable in the sandbox
// src/com/example/util/Text.java
package com.example.util;
public class Text {
    public static String shout(String s) { return s.toUpperCase() + "!"; }
}

// src/com/example/Main.java
package com.example;
import com.example.util.Text;
import static java.lang.IO.println;
public class Main {
    public static void main(String[] args) {
        println(Text.shout("hello"));
    }
}
```

Compile all the sources into an output directory, and then run the program by its fully-qualified class name:

```
$ javac -d out $(find src -name '*.java')
$ java -cp out com.example.Main
HELLO!
```

**Output:**
```
HELLO!
```

**Analysis.**

- `javac -d out` wrote the compiled classes into directories that match the package names: `out/com/example/Main.class` and `out/com/example/util/Text.class`.
- `java -cp out com.example.Main` set the **classpath** to `out`, and ran the class by its full name, `com.example.Main`.
- With the `import`, `Main` could write `Text` instead of `com.example.util.Text`. It's a shorter name at compile time, and nothing more <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 7.5">[2]</abbr></a>.

A package is a namespace. The classpath is the list of root locations where the JVM looks for `.class` files. So `java com.example.Main` means "find `com/example/Main.class` under one of the classpath roots." The JLS (the Java Language Specification) leaves the mapping to files up to the host system <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 7.2">[1]</abbr></a>, and the JDK tools use directories.

**See it in action.** The directory rule applies to the *class files*, not the sources. Even if `javac` compiled both files from a single `src/anywhere/` folder, `-d out` would still write `out/com/example/util/Text.class`. If you move that class file out of its package directory, the JVM can't find it when `Main` first needs it:

```
$ mv out/com/example/util/Text.class out/
$ java -cp out com.example.Main
Exception in thread "main" java.lang.NoClassDefFoundError: com/example/util/Text
	at com.example.Main.main(Main.java:6)
Caused by: java.lang.ClassNotFoundException: com.example.util.Text
```

The JVM found and started `Main`, but it didn't find `Text`, so the program failed at the first line that used it. The short name fails too. `java -cp out Main` gives `Could not find or load main class Main`, because the class's real name is `com.example.Main`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Organize classes into packages by feature or layer. Keep your source directories matching the package names, and let `javac -d` put the class files in the right place. Then run the program with the right classpath and the fully-qualified name.

- The cost is that you have to keep directories in order and get the classpath right. A wrong classpath is a frequent cause of "could not find or load main class".
- The payoff is a structure with no name clashes, which works for one file and for thousands.

</div>

---

## 2. Encapsulation across packages

In [Access modifiers](/synapse/programming-languages/java/classes-and-objects/encapsulation-and-access-modifiers), you saw that their full meaning depends on packages. Code in any package can use a `public` member. A **package-private** member (no modifier) is visible only *within its own package*. Code in another package can't use it, even if it can see the class.

```java
// requires: two packages — as one file, both classes share a package and this compiles
// com.example.util.Text  (whisper has no modifier → package-private)
public class Text {
    public static String shout(String s) { return s.toUpperCase() + "!"; }
    static String whisper(String s) { return s.toLowerCase(); }
}

// com.example.Main — a DIFFERENT package — tries to call whisper
import static java.lang.IO.println;
public class Main {
    public static void main(String[] args) {
        println(Text.whisper("HELLO"));
    }
}
```

```
$ javac -d out2 $(find src2 -name '*.java')
```

**Compiler error:**
```
src2/com/example/Main.java:6: error: whisper(String) is not public in Text; cannot be accessed from outside package
        println(Text.whisper("HELLO"));
                    ^
```

**Analysis.** `Text` is `public` (so `Main` can use it), and `shout` is `public` (so `Main` can call it).

But `whisper` is package-private. It belongs to `com.example.util`, and `Main` is in `com.example`, a *different* package. So `Main` can't call it: "not public … cannot be accessed from outside package." The boundary is the package, and a member with no modifier can't cross it.

For each access, the compiler checks the member's modifier *and* the package of the code that uses it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.6.1" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 6.6.1">[3]</abbr></a>. A package-private member is open only to code in the same package. To cross a package boundary, the member must be `public` (or `protected`, for subclasses).

**See it in action.** This is real encapsulation, not only a convention. A package can offer a `public` API and keep its helper classes and methods package-private. Code in other packages can't use them, because the compiler enforces it. That's how libraries hide their internals from the code that uses them.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Make the API of a package `public`, and keep everything else package-private (the default), so that internals stay inside the boundary.

- The cost is that you have to think carefully about what belongs in the API.
- The payoff is that a package shows exactly what you marked `public`. But the classpath leaves one gap that this can't close, as the next section shows.

</div>

---

## 3. Modules: `module-info.java`

On the classpath, any code can use any `public` type in any package. Package-private hides *members*, but a `public` class in an "internal" package is still open to everyone.

The **module system** (JPMS, JDK 9) <a href="https://openjdk.org/jeps/261" target="_blank" rel="noopener noreferrer"><abbr title="JEP 261: Module System (JDK 9)">[8]</abbr></a> closes that gap. In a `module-info.java` file at its root, a module declares which packages it `exports` and which modules it `requires` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.7" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 7.7">[4]</abbr></a>.

```java
// requires: a module source tree — a module-info.java is not a program
// src/com.example.app/module-info.java
module com.example.app {
    // requires java.base implicitly
    exports com.example;          // only this package is visible to other modules
    // com.example.util is NOT exported → strongly encapsulated
}
```

Compile and run with the **module path** instead of the classpath:

```
$ javac -d out --module-source-path src $(find src -name '*.java')
$ java --module-path out -m com.example.app/com.example.Main
HELLO!
```

**Output:**
```
HELLO!
```

```d2
direction: right

mod: "module com.example.app" {
  shape: package
  api: "com.example\n(exported)" { shape: rectangle }
  internal: "com.example.util\n(not exported)" { shape: rectangle }
}
client: "another module\nrequires com.example.app" {
  shape: rectangle
}

client -> mod.api: "can use"
client -> mod.internal: "cannot access"
```

**Analysis.** The module compiled, and ran the same program as before. But now `com.example.app` controls what others can see:

- `exports com.example` makes that package visible to other modules.
- It does **not** export `com.example.util`. `Text` is `public`, yet no other module can use it.
- `requires` makes every dependency explicit. So Java knows the module graph (which module needs which) both when you compile and when you start the program.

The diagram shows the boundary. A module that requires this one can reach the exported package, but not the internal one.

A module is a named set of packages, plus a `module-info` that declares `exports` (its API for other modules) and `requires` (its dependencies). The module system enforces both, at compile time *and* at run time.

**See it in action.** Here's how javac enforces the diagram. A second module, `com.example.client`, declares `requires com.example.app;` and imports `com.example.util.Text`:

```
$ javac -d out --module-source-path src $(find src -name '*.java')
src/com.example.client/com/client/Client.java:2: error: package com.example.util is not visible
import com.example.util.Text;
                  ^
  (package com.example.util is declared in module com.example.app, which does not export it)
1 error
```

`Text` is `public`, yet you still can't reach it, because its module doesn't export the package. Now remove the `requires` line, and import the *exported* `com.example.Main` instead. The error now shows the other half of the rule:

```
src/com.example.client/com/client/Client.java:2: error: package com.example is not visible
import com.example.Main;
          ^
  (package com.example is declared in module com.example.app, but module com.example.client does not read it)
1 error
```

A module **reads** another module only if it `requires` it. If you put `requires com.example.app;` back, the client compiles and prints `HELLO!`.

This is called "strong encapsulation". It closes the gap in the classpath, where types that are public but internal leak out. The JDK itself is split into modules for the same reason, such as `java.base` and `java.sql`.

Since JDK 17, the JDK's own internals are strongly encapsulated too. To reach their `private` members by reflection, you need an explicit `--add-opens` <a href="https://openjdk.org/jeps/403" target="_blank" rel="noopener noreferrer"><abbr title="JEP 403: Strongly Encapsulate JDK Internals (JDK 17)">[10]</abbr></a>.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use modules when you ship a library or a large app, and you want to *enforce* its API and its dependencies, not only document them.

- The cost is real extra work. You must `require` every dependency, some tricks with reflection and the classpath stop working, and many libraries still run on the classpath.
- The payoff is boundaries that you declare and can rely on. For application code, the classpath is often fine. Modules are most useful in libraries and platforms.

</div>

**Importing a whole module.** A module lists the packages that it exports, so JDK 25 lets you import all of them at once. `import module java.base;` imports, on demand, every public class and interface in every package that `java.base` exports <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.5.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 7.5.5">[18]</abbr></a> <a href="https://openjdk.org/jeps/511" target="_blank" rel="noopener noreferrer"><abbr title="JEP 511: Module Import Declarations (JDK 25)">[17]</abbr></a>. Your own code doesn't have to be a module to use it:

```java run
import module java.base;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>(List.of("cy", "al", "bo"));  // java.util
        Collections.sort(names);
        Path file = Path.of("notes", "today.txt");                         // java.nio.file
        Duration wait = Duration.ofSeconds(90);                            // java.time
        println(names);
        println(file.getFileName());
        println(wait);
    }
}
```

**Output:**
```
[al, bo, cy]
today.txt
PT1M30S
```

One line replaced three package imports. The catch is that two modules can export a class with the same simple name. Both `java.util` (in `java.base`) and `java.sql` (in `java.sql`) have a `Date`:

```java run
import module java.base;
import module java.sql;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Date today = new Date(0);
        println(today.getTime());
    }
}
```

**Compiler error:**
```
Main.java:8: error: reference to Date is ambiguous
        Date today = new Date(0);
        ^
  both class java.sql.Date in java.sql and class java.util.Date in java.util match
```

If you add `import java.util.Date;` under the module imports, it compiles and prints `0`. An import of a single type names one class, so it wins over the on-demand imports.

A compact source file, like the one in [What Java Is & Running Code](/synapse/programming-languages/java/first-steps/what-java-is-and-running-code), gets `import module java.base;` automatically.

---

## 4. Reflection and `opens`

**Reflection** is code that inspects classes while the program runs. For example, it can list the fields of a class and read them by name. JSON and database libraries use it to fill in objects of classes that they don't know in advance.

But `exports` doesn't let reflection reach `private` members. For that, you need `opens` <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.7.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 7.7.2">[5]</abbr></a>.

Here, module `com.lib` exports `com.lib.model`, and the `Secret` class in it has a `private` field. A second module tries to read that field by reflection:

```java
// requires: two modules, com.lib and com.inspect — not runnable in the sandbox
// src/com.lib/module-info.java
module com.lib {
    exports com.lib.model;
}

// src/com.lib/com/lib/model/Secret.java
package com.lib.model;
public class Secret {
    private String value = "hidden";
}

// src/com.inspect/com/inspect/Peek.java  (module com.inspect { requires com.lib; })
package com.inspect;
import java.lang.reflect.Field;
import com.lib.model.Secret;
import static java.lang.IO.println;
public class Peek {
    public static void main(String[] args) throws Exception {
        Field f = Secret.class.getDeclaredField("value");
        f.setAccessible(true);
        println("value = " + f.get(new Secret()));
    }
}
```

```
$ java --module-path out -m com.inspect/com.inspect.Peek
Exception in thread "main" java.lang.reflect.InaccessibleObjectException: Unable to make field private java.lang.String com.lib.model.Secret.value accessible: module com.lib does not "opens com.lib.model" to module com.inspect
```

**Analysis.** It compiled, because reflection names the field as a string. It failed at run time instead, at `setAccessible(true)`, and the message even names the missing line. If you add `opens com.lib.model;` to the `module-info.java` of `com.lib` and compile again, the same command prints `value = hidden`.

In practice, `exports` and `opens` allow different things <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.7.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 7.7.2">[5]</abbr></a>:

- With `exports`, other modules can use the package's `public` and `protected` types and members, at compile time and at run time.
- With `opens`, they get access only at run time, but to *all* members, `private` ones included, through reflection.

You can export a package, open it, do both, or do neither. If you write `opens com.lib.model to some.module;`, you open it to a single module only.

**See it in action.** On the classpath, the same `Peek` prints `value = hidden` without any `opens` at all. That's because classpath code lives in the unnamed module, which opens everything ([Section 6](#6-the-unnamed-module-and-automatic-modules)). So code that worked fine on the classpath can fail on the day that you move it to the module path. Frameworks run into exactly this problem.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** `exports` the packages that other modules compile against. `opens` only what a framework must reach by reflection, and prefer `opens … to` the module of that framework.

- The cost is one more line to keep up to date whenever a library starts to use reflection.
- The payoff is that `private` stays private, except where you chose to open it.

</div>

---

## 5. Services: `provides`, `uses` and `ServiceLoader`

With a **service**, a module can use an implementation that it doesn't name, or even `require`. In this example, three modules share the work <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.7.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 7.7.3–7.7.4">[6]</abbr></a>:

- `greet.api` exports an interface, `com.greet.api.Greeter`.
- `greet.english` implements it, and announces that with `provides … with`. It doesn't export its package.
- `greet.app` declares `uses com.greet.api.Greeter`, and asks `ServiceLoader` for implementations <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ServiceLoader.html" target="_blank" rel="noopener noreferrer"><abbr title="java.util.ServiceLoader, Java SE 25 API">[12]</abbr></a>.

```java
// requires: three modules — not runnable in the sandbox
// src/greet.api/module-info.java
module greet.api {
    exports com.greet.api;
}

// src/greet.english/module-info.java
module greet.english {
    requires greet.api;
    provides com.greet.api.Greeter with com.greet.english.EnglishGreeter;
}

// src/greet.app/module-info.java
module greet.app {
    requires greet.api;
    uses com.greet.api.Greeter;
}

// src/greet.app/com/greet/app/Main.java
package com.greet.app;
import java.util.ServiceLoader;
import com.greet.api.Greeter;
import static java.lang.IO.println;
public class Main {
    public static void main(String[] args) {
        int found = 0;
        for (Greeter g : ServiceLoader.load(Greeter.class)) {
            println(g.greet("Ada"));
            found++;
        }
        println(found + " greeter(s) found");
    }
}
```

`Greeter` declares `String greet(String name)`, and `EnglishGreeter` returns `"Hello, " + name`. With all three modules on the module path, you get:

```
$ javac -d out --module-source-path src $(find src -name '*.java')
$ java --module-path out -m greet.app/com.greet.app.Main
Hello, Ada
1 greeter(s) found
```

```d2
direction: right

api: "greet.api\nexports Greeter" { shape: rectangle }
english: "greet.english\nprovides Greeter\nwith EnglishGreeter" { shape: rectangle }
app: "greet.app\nuses Greeter" { shape: rectangle }

english -> api: "requires"
app -> api: "requires"
app -> english: "ServiceLoader finds\n(no requires)" { style.stroke-dash: 4 }
```

**Analysis.** `greet.app` never mentions `greet.english`. `ServiceLoader.load(Greeter.class)` found the provider because `greet.english` was on the module path and declared `provides`. If you take that module off the path, the same program still runs, but it finds nothing:

```
$ java --module-path out-noeng -m greet.app/com.greet.app.Main
0 greeter(s) found
```

`provides` registers an implementation in the module's descriptor (its compiled `module-info`). `uses` tells the module system that this module will look one up. At run time, `ServiceLoader` searches the modules in the program for providers of that interface. The module that uses the service depends only on the interface itself.

**See it in action.** If you forget the `uses` in `greet.app`, it still compiles. The lookup fails at run time instead:

```
Exception in thread "main" java.util.ServiceConfigurationError: com.greet.api.Greeter: module greet.app does not declare `uses`
```

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use a service when a module should work with whichever implementations are installed, such as plug-ins, drivers or formats. Put the interface in its own exported module, `provides` in each implementation, and `uses` in the module that needs it.

- The cost is three modules instead of one, and a lookup that might find no providers.
- The payoff is that you can add or remove an implementation by changing only the module path. You don't have to recompile the module that uses it.

</div>

---

## 6. The unnamed module and automatic modules

Not all code is in modules, but the module system has a place for all of it <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.7.5" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 7.7.5">[7]</abbr></a>:

- Code on the **classpath** belongs to the **unnamed module**. It reads every module, and it exports and opens all of its packages. No named module can `require` it, because it has no name.
- A plain JAR with no `module-info.class`, placed on the **module path**, becomes an **automatic module**. Its name comes from `Automatic-Module-Name` in the manifest (a small file of settings inside the JAR). If that's missing, it comes from the JAR's file name <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/module/ModuleFinder.html" target="_blank" rel="noopener noreferrer"><abbr title="java.lang.module.ModuleFinder, Java SE 25 API (of)">[13]</abbr></a>. An automatic module reads every other module, and all of its packages are exported and open <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/module/ModuleDescriptor.html" target="_blank" rel="noopener noreferrer"><abbr title="java.lang.module.ModuleDescriptor, Java SE 25 API">[15]</abbr></a>.

A classpath program can ask which module it's in:

```java
// requires: a package directory, run from the classpath — shown as a terminal session
package com.example;
import static java.lang.IO.println;
public class Where {
    public static void main(String[] args) {
        Module m = Where.class.getModule();
        println("named: " + m.isNamed());
        println("name: " + m.getName());
        println("String is in: " + String.class.getModule().getName());
    }
}
```

```
$ java -cp uout com.example.Where
named: false
name: null
String is in: java.base
```

`Where` is in the unnamed module, while `String` is in the JDK's named module, `java.base`.

Now put `com.example.util.Text` on its own into a plain JAR named `text-utils.jar`, and ask `jar` how the module path would see it:

```
$ jar --create --file libs/text-utils.jar -C lib-classes .
$ jar --describe-module --file libs/text-utils.jar
No module descriptor found. Derived automatic module.

text.utils automatic
requires java.base mandated
contains com.example.util
```

The file name `text-utils.jar` produced the module name `text.utils`. The `.jar` is dropped, and the `-` becomes a `.`. A named module can now declare `requires text.utils;`:

```
$ javac -d out --module-path libs --module-source-path src $(find src -name '*.java')
$ java --module-path out:libs -m com.example.auto/com.example.auto.Main
AUTOMATIC!
text.utils
com.example.auto
```

`Main` printed `Text.shout("automatic")`, then the module that `Text` is in, and then its own module.

Automatic modules help you to migrate step by step. If you put a library's JAR on the module path, a modular application can depend on that library before the library itself becomes a module.

**See it in action.** A module name that comes from a file name breaks easily. If you rename the JAR, every `requires` for it breaks. That's why libraries set `Automatic-Module-Name` in their manifest before they add a real `module-info`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Classpath code lives in the unnamed module and reads every module. That's why it runs unchanged on modern JDKs. When a modular app needs a plain JAR, put it on the module path as an automatic module, and check its name with `jar --describe-module`.

- The cost is that automatic modules export everything, so they give you no encapsulation.
- The payoff is that you can turn an application into modules before all of its libraries are modules.

</div>

---

## 7. JARs, runtime images and build tools

A **JAR** (Java ARchive) is a zip file of compiled classes, plus a manifest. If you give it a `Main-Class`, it becomes *executable*, and `java -jar` runs it directly:

```
$ jar --create --file app.jar --main-class com.example.Main -C out .
$ java -jar app.jar
HELLO!
```

**Output:**
```
HELLO!
```

**Analysis.** `jar --create` bundled the classes in the `out` directory into `app.jar`, and wrote `com.example.Main` into the manifest as the entry point. That's how `java -jar app.jar` found it and ran it <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/jar.html" target="_blank" rel="noopener noreferrer"><abbr title="The jar command, JDK 25 documentation">[14]</abbr></a>. A JAR is the standard way to distribute Java code: one file that you can ship, put on a classpath, or run.

A JAR that contains a `module-info.class` is called a **modular JAR**. `jar --describe-module` prints its descriptor (we shortened the path here):

```
$ jar --create --file mlib/app.jar --main-class com.example.Main -C out/com.example.app .
$ jar --describe-module --file mlib/app.jar
com.example.app jar:file:///…/mlib/app.jar!/module-info.class
exports com.example
requires java.base mandated
contains com.example.util
main-class com.example.Main

$ java --module-path mlib -m com.example.app
HELLO!
```

The same modular JAR works on the classpath too (`java -cp mlib/app.jar com.example.Main` prints `HELLO!`). In that case, its classes belong to the unnamed module <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Module.html" target="_blank" rel="noopener noreferrer"><abbr title="java.lang.Module, Java SE 25 API">[16]</abbr></a>.

**A runtime image with `jlink`.** `jlink` takes your modules, together with only the JDK modules that they need, and puts them into one directory. That directory is a **runtime image**, and it has its own `java` <a href="https://openjdk.org/jeps/282" target="_blank" rel="noopener noreferrer"><abbr title="JEP 282: jlink: The Java Linker (JDK 9)">[9]</abbr></a> <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/jlink.html" target="_blank" rel="noopener noreferrer"><abbr title="The jlink command, JDK 25 documentation">[11]</abbr></a>. The machine that runs it doesn't need a JDK.

```
$ jlink --module-path out --add-modules com.example.app --launcher hello=com.example.app/com.example.Main --output image
$ image/bin/hello
HELLO!
$ image/bin/java --list-modules
com.example.app
java.base@25.0.5
```

**Analysis.**

- The image holds only two modules: the app, and `java.base`, the one JDK module that it `requires`.
- `--launcher` wrote the launcher script `image/bin/hello`.
- On this machine, the image took 49 MB, compared with 294 MB for the full JDK that it came from (`du -sh`). Your `java.base` version and the sizes will differ.

Note that `jlink` needs modules. An application that uses only the classpath has no module graph to link.

**Maven** and **Gradle** are build tools. You describe the project in one file, and they do the rest. They download the dependencies that you declare (from repositories such as Maven Central), and then they compile, test, and package everything into a JAR.

All the manual `javac` and `jar` steps become a single command (`mvn package`, `gradle build`). The tools also define the project's coordinates (the names that identify it), its dependencies, and its lifecycle (the order of the build steps).

**See it in action.** The project file is the one place that says what the project needs. In a Maven `pom.xml`, a dependency looks like this:
```
<dependency>
  <groupId>com.google.guava</groupId>
  <artifactId>guava</artifactId>
  <version>33.0.0-jre</version>
</dependency>
```
In Gradle, the same dependency is `implementation("com.google.guava:guava:33.0.0-jre")`. Both declare a library by its coordinates. The tool finds the library, along with *its* dependencies, and the dependencies of those. So you never have to manage JARs by hand.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Use `javac`, `jar` and `jlink` to understand what happens under the hood, but use a build tool (Maven or Gradle) for any real project. Declare dependencies by coordinates. The tool then finds them, compiles your code, and packages it.

- The cost is learning the tool and its conventions.
- The payoff is builds that you can repeat, with every dependency managed for you. Once you have more than a couple of files, you need that. [Testing, Tooling & Packaging](/synapse/programming-languages/java/advanced/testing-tooling-and-packaging) returns to build tools, together with testing and shipping a runnable JAR.

</div>

---

## 8. Mental-model summary

| Principle | Consequence |
|---|---|
| A package is a namespace; its class files sit in matching directories under a classpath root | `javac -d` lays them out; a moved class file gives `NoClassDefFoundError` |
| `import` only abbreviates names; it includes no code | The class is resolved at run time via the classpath |
| Package-private is invisible across a package boundary | A library exposes `public` API and hides internals by default |
| A module `exports`/`requires` packages explicitly (JPMS) | Even a `public` type in a non-exported package is inaccessible; an unread module is invisible |
| `import module M;` imports every package `M` exports (JDK 25) | Works in any source file; a clashing simple name needs a single-type import |
| `opens` grants run-time reflective access, `private` members included | `exports` alone makes `setAccessible(true)` throw `InaccessibleObjectException` |
| `provides … with` and `uses` connect modules through `ServiceLoader` | The consumer names only the interface; providers come from the module path |
| Classpath code is in the unnamed module; a plain JAR on the module path is automatic | The unnamed module reads, exports and opens everything; an automatic module's name comes from its JAR |
| JARs bundle classes; `jlink` builds a runtime image; Maven/Gradle automate the build | Ship a JAR or a trimmed image; declare dependencies by coordinates |

## 9. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| `Could not find or load main class Main` | the class was named without its package, or the classpath root is wrong | `java -cp <root> com.example.Main` |
| `NoClassDefFoundError: com/example/util/Text` | the class file is not in the directory its package names | compile with `javac -d`, and keep the output layout |
| `package X does not exist` / `cannot find symbol` | the dependency isn't on the classpath or module path | add it, or declare it in the build tool |
| `whisper(String) is not public in Text; cannot be accessed from outside package` | a package-private member used from another package | make it `public`, or move the caller into the package |
| `package com.example.util is not visible` … `which does not export it` | the package is not exported by its module | add `exports com.example.util;`, or use only the exported API |
| `package com.example is not visible` … `does not read it` | the using module lacks `requires` | add `requires com.example.app;` |
| `reference to Date is ambiguous` after two `import module` lines | both modules export a class with that simple name | add a single-type import, such as `import java.util.Date;` |
| `InaccessibleObjectException` … `does not "opens com.lib.model"` | reflection into a package that is exported but not opened | add `opens com.lib.model;` (or `opens … to` the one module) |
| `ServiceConfigurationError` … `module greet.app does not declare` … `uses` | `ServiceLoader` called from a module with no `uses` | add `uses <interface>;` |
| `0 greeter(s) found` | no provider module on the module path | add the provider's module, and check its `provides … with` |
| A `requires` on a library breaks after renaming its JAR | the automatic module name came from the file name | depend on a JAR with `Automatic-Module-Name`, or keep the name |
| Managing library JARs by hand | — | use Maven or Gradle; declare dependencies by coordinates |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "src/anywhere/Text.java begins like this. After javac -d out src/anywhere/Text.java, where is Text.class?", "input": "// src/anywhere/Text.java\npackage com.example.util;", "lang": "java", "options": ["out/anywhere/Text.class", "out/com/example/util/Text.class", "out/Text.class"], "answer": "out/com/example/util/Text.class"}
```

```quiz
{"prompt": "Module com.example.app exports only com.example. Module com.example.client requires com.example.app and imports the public class com.example.util.Text. What does javac say?", "options": ["package com.example.util is not visible (… which does not export it)", "It compiles, because Text is public", "package com.example.util does not exist"], "answer": "package com.example.util is not visible (… which does not export it)"}
```

```quiz
{"prompt": "Module com.lib exports com.lib.model but does not open it. Another module calls setAccessible(true) on a private field of a class in it. What happens?", "options": ["It does not compile", "It throws InaccessibleObjectException at run time", "It works, because the package is exported"], "answer": "It throws InaccessibleObjectException at run time"}
```

```quiz
{"prompt": "greet.app declares uses com.greet.api.Greeter and requires only greet.api. greet.english, which provides Greeter, is on the module path. What does ServiceLoader.load(Greeter.class) find?", "options": ["Nothing: greet.app does not require greet.english", "EnglishGreeter", "It does not compile"], "answer": "EnglishGreeter"}
```

```quiz
{"prompt": "A JAR named text-utils.jar has no module-info.class and no Automatic-Module-Name. On the module path, what is its module name?", "options": ["text-utils", "text.utils", "It has no name: it is the unnamed module"], "answer": "text.utils"}
```

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 7.2 "Host Support for Modules and Packages" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.2</a>
2. *The Java Language Specification, Java SE 25*, Section 7.5 "Import Declarations" (makes classes "available by their simple names") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.5" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.5</a>
3. *The Java Language Specification, Java SE 25*, Section 6.6.1 "Determining Accessibility" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.6.1" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.6.1</a>
4. *The Java Language Specification, Java SE 25*, Section 7.7 "Module Declarations" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.7" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.7</a>
5. *The Java Language Specification, Java SE 25*, Section 7.7.2 "Exported and Opened Packages" (`opens`: "access at run time, but not compile time", and reflective access) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.7.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.7.2</a>
6. *The Java Language Specification, Java SE 25*, Section 7.7.3 "Service Consumption" and Section 7.7.4 "Service Provision" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.7.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.7.3</a>
7. *The Java Language Specification, Java SE 25*, Section 7.7.5 "Unnamed Modules" (reads every observable module; exports and opens every package) — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.7.5" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.7.5</a>
8. JEP 261: Module System (JDK 9) — <a href="https://openjdk.org/jeps/261" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/261</a>
9. JEP 282: jlink: The Java Linker (JDK 9) — <a href="https://openjdk.org/jeps/282" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/282</a>
10. JEP 403: Strongly Encapsulate JDK Internals (JDK 17) — <a href="https://openjdk.org/jeps/403" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/403</a>
11. The `jlink` command, JDK 25 documentation ("assemble and optimize a set of modules and their dependencies into a custom runtime image") — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/jlink.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/man/jlink.html</a>
12. `java.util.ServiceLoader`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ServiceLoader.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ServiceLoader.html</a>
13. `java.lang.module.ModuleFinder`, Java SE 25 API (`of`: automatic module names from `Automatic-Module-Name` or the JAR file name) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/module/ModuleFinder.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/module/ModuleFinder.html</a>
14. The `jar` command, JDK 25 documentation — <a href="https://docs.oracle.com/en/java/javase/25/docs/specs/man/jar.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/specs/man/jar.html</a>
15. `java.lang.module.ModuleDescriptor`, Java SE 25 API (an automatic module "is treated as if all packages are exported and open") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/module/ModuleDescriptor.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/module/ModuleDescriptor.html</a>
16. `java.lang.Module`, Java SE 25 API ("All types that are not in a named module are members of their defining class loader's unnamed module") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Module.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Module.html</a>
17. JEP 511: Module Import Declarations (JDK 25) — <a href="https://openjdk.org/jeps/511" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/511</a>
18. *The Java Language Specification, Java SE 25*, Section 7.5.5 "Single-Module-Import Declarations" ("A single-module-import declaration can be used in any source file") — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.5.5" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html#jls-7.5.5</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.**

1. A file starts with `package com.shop.model;`. Predict the directory for the source file, and the directory for its class file.
2. `com.shop.model.Order` has a `public` field and a package-private `validate()` method. Predict which one a class in `com.shop.web` can access.
3. A module declares only `exports com.shop.api;`. Predict whether another module can use a `public` class in `com.shop.internal`. Which single line in `module-info.java` would change the answer?

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. The directory for `package com.shop.model;`**

Each dot becomes a directory level:

```
src/com/shop/model/Order.java        source: by convention
out/com/shop/model/Order.class       class file: required, and javac -d puts it there
```

For the source file, the path is a convention. For the class file, it's required. The class loader finds `com.shop.model.Order` only at `com/shop/model/Order.class` ([Section 1](#1-packages-and-the-classpath)).

**2. What `com.shop.web` can reach in `Order`**

| Member of `com.shop.model.Order` | From `com.shop.web` |
|---|---|
| the `public` field | accessible |
| the package-private `validate()` | **not** accessible |

The call to `validate()` fails with:

```
validate() is not public in Order; cannot be accessed from outside package
```

**3. A module that exports only `com.shop.api`**

No. Another module can't use any class in `com.shop.internal`, not even a `public` one. The module boundary applies on top of `public`, and other modules can't see a package that isn't exported:

```
package com.shop.internal is not visible
```

The one line in `module-info.java` that changes the answer is `exports com.shop.internal;` ([Section 3](#3-modules-module-infojava)).

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
