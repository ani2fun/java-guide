---
title: Localization
summary: A Locale names a language and a region, and every locale-sensitive API reads one: NumberFormat for numbers, currency and percentages, DateTimeFormatter for localized dates, ResourceBundle for translated text, and MessageFormat for sentences with values in them. Covers the lookup chain and its fallback to the default locale, the invisible no-break spaces in French and English output, the apostrophe trap, and why text meant for programs uses Locale.ROOT. Every example is compiled and run.
prereqs: []
---

# Localization — `Locale`, formats and resource bundles

In the United States, you write the number twelve hundred and thirty-four and a half as `1,234.5`. In Germany it's `1.234,5`, and in France it's `1 234,5`. The date 5 March 2024 is `3/5/24` in the United States, but `05/03/2024` in France. If a program prints a number or a date the same way everywhere, it's wrong somewhere.

**Localization** means that you make a program's output fit the language and region of the reader. Java has several tools for it, and they all depend on one argument, a **`Locale`**:

- `NumberFormat` writes numbers, amounts of money and percentages.
- `DateTimeFormatter` writes dates and times. You met it in [Dates & Times](/synapse/programming-languages/java/core-libraries/dates-and-times).
- `ResourceBundle` looks up translated text by key.
- `MessageFormat` puts values into a translated sentence.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- Format text for **people** with *their* locale, and pass it in explicitly.
- For text that **programs** read (files, logs, network messages), use `Locale.ROOT`, so that it's the same on every machine.
- Any method that takes no locale uses the **default** locale of the machine, which you didn't choose.

</div>

This lesson uses [nested classes](/synapse/programming-languages/java/robust-oop/nested-and-anonymous-classes-and-lambdas), [abstract methods](/synapse/programming-languages/java/robust-oop/abstract-classes-and-interfaces) and [checked exceptions](/synapse/programming-languages/java/robust-oop/exceptions).

**You'll be able to:** build a `Locale` from a language tag, and predict how a number, an amount of money and a date print in it; choose between a reader's locale and `Locale.ROOT` for a piece of output; trace which bundle `ResourceBundle.getBundle` returns, including its fallback to the default locale; write a `MessageFormat` pattern with arguments, and name the apostrophe trap; explain why parsing `"1,234"` in a French locale gives `1.234`.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How each section is built.** After a program's output and its **Analysis**, a section makes three moves:

1. It explains what the library and the JVM *do*.
2. **See it in action** shows a specific failure that you can run, often a real compiler error. That way, you see the trap for yourself.
3. 💡 **Key Point** gives you a rule of thumb for your own decisions, now backed by reasons, plus what the rule costs.

</div>

---

## Table of contents

1. [Locales](#1-locales)
2. [Numbers, money and percentages](#2-numbers-money-and-percentages)
3. [Dates and times in a locale](#3-dates-and-times-in-a-locale)
4. [Resource bundles: translated text](#4-resource-bundles-translated-text)
5. [Sentences with values: `MessageFormat`](#5-sentences-with-values-messageformat)
6. [The default locale in ordinary code](#6-the-default-locale-in-ordinary-code)
7. [Mental-model summary](#7-mental-model-summary)
8. [Gotcha checklist](#8-gotcha-checklist)
9. [Check yourself](#-check-yourself)
10. [Sources](#-sources)

---

## 1. Locales

A **`Locale`** names a language, and usually a region too <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Locale.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Locale">[1]</abbr></a>. It contains no rules itself. It's a key that locale-sensitive methods use to look up their rules. Two parts matter most:

- the **language**, a lowercase code such as `fr` (French) or `de` (German)
- the **country**, an uppercase code such as `FR` (France) or `CA` (Canada)

French in France and French in Canada share a language, but differ in the details. So they're different locales. You write a locale as a **language tag**, with hyphens between the parts: `fr-FR`, `fr-CA`, `en-US`.

You can get one in three ways:

- `Locale.of("fr", "FR")` builds one from its parts. It needs Java 19 or later, and the `new Locale(…)` constructors are deprecated <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Locale.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Locale, Obtaining a Locale">[1]</abbr></a>.
- `Locale.forLanguageTag("fr-CA")` builds one from a tag, such as one that a web browser sends.
- You can also use a constant: `Locale.US`, `Locale.FRANCE`, `Locale.GERMANY`, `Locale.JAPAN`.

```java run
import java.util.Locale;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Locale france = Locale.of("fr", "FR");
        Locale canadianFrench = Locale.forLanguageTag("fr-CA");

        println(france + "  " + france.toLanguageTag());
        println(canadianFrench.getLanguage() + " " + canadianFrench.getCountry());
        println(france.getDisplayName(Locale.US));
        println(france.getDisplayName(france));
        println(Locale.JAPAN.getDisplayName(france));
        println("[" + Locale.ROOT + "] " + Locale.ROOT.toLanguageTag());
    }
}
```

**Output:**
```
fr_FR  fr-FR
fr CA
French (France)
français (France)
japonais (Japon)
[] und
```

**Analysis.**

- `toString()` joins the parts with an underscore (`fr_FR`), while `toLanguageTag()` gives you the form with a hyphen.
- `getDisplayName` names a locale *in* another locale. France's own name for itself is `français (France)`.
- The last line is **`Locale.ROOT`**, the locale with no language and no country. Its tag is `und`, for "undetermined". It's the neutral locale, for output that isn't meant for any particular audience <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Locale.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Locale.ROOT">[1]</abbr></a>.

Every JVM also has a **default locale**. The JVM takes it from the operating system at startup <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Locale.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Locale, Default Locale">[1]</abbr></a>, so it differs from machine to machine:

```java run
import java.util.Locale;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println("default locale: " + Locale.getDefault());
    }
}
```

**Output** *(illustrative — it depends on the machine that runs it):*
```
default locale: en_US
```

`forLanguageTag` reads a **BCP 47** language tag, which is the web standard and separates its parts with hyphens. It skips the first part that it can't read, along with every part after it <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Locale.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Locale.forLanguageTag">[1]</abbr></a>. It never throws because of a bad tag.

**Watch out: an underscore in a tag.** `fr_FR` is how a locale *prints*, but it isn't how you write a tag. As a tag, the whole string is one part that Java can't read:

```java run
import java.util.Locale;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Locale wrong = Locale.forLanguageTag("fr_FR");     // underscore: not a language tag
        Locale right = Locale.forLanguageTag("fr-FR");

        println("wrong: [" + wrong + "] " + wrong.toLanguageTag());
        println("right: [" + right + "] " + right.toLanguageTag());
    }
}
```

**Output:**
```
wrong: [] und
right: [fr_FR] fr-FR
```

The wrong tag silently gave you the empty locale. Every format that you build from it would use neutral rules. The French text would never appear, and nothing would tell you why.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Build a locale with `Locale.of(language, country)`, a constant, or `forLanguageTag` and a tag with hyphens. If the tag came from outside the program, check after `forLanguageTag` that `getLanguage()` isn't empty.

The cost is one extra check. The payoff is that you notice a malformed tag immediately. Otherwise, it shows up three calls later, when a French reader gets English text.

</div>

---

## 2. Numbers, money and percentages

**`NumberFormat`** (in `java.text`) formats numbers by the rules of a locale. You never write the rules yourself. You ask for a formatter <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/NumberFormat.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.text.NumberFormat">[2]</abbr></a>:

- `getInstance(locale)` formats a plain number.
- `getCurrencyInstance(locale)` formats an amount of money, with the currency symbol.
- `getPercentInstance(locale)` writes a fraction as a percentage, so `0.75` prints as 75%.

```java run
import java.text.NumberFormat;
import java.util.List;
import java.util.Locale;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        double amount = 1234567.891;
        for (Locale place : List.of(Locale.US, Locale.GERMANY, Locale.of("de", "CH"), Locale.FRANCE)) {
            println(place + ": "
                    + NumberFormat.getInstance(place).format(amount) + " | "
                    + NumberFormat.getCurrencyInstance(place).format(1234.5) + " | "
                    + NumberFormat.getPercentInstance(place).format(0.75));
        }
    }
}
```

**Output:**
```
en_US: 1,234,567.891 | $1,234.50 | 75%
de_DE: 1.234.567,891 | 1.234,50 € | 75 %
de_CH: 1’234’567.891 | CHF 1’234.50 | 75%
fr_FR: 1 234 567,891 | 1 234,50 € | 75 %
```

**Analysis.** The same number is written in four ways:

- Germany swaps the roles of `.` and `,`.
- Swiss German groups digits with `’`, which looks like an apostrophe.
- France groups digits with a space, and puts `€` after the amount.

These rules come from the **CLDR**, the shared locale data of the Unicode Consortium. The JDK has used it by default since Java 9 <a href="https://openjdk.org/jeps/252" target="_blank" rel="noopener noreferrer"><abbr title="JEP 252: Use CLDR Locale Data by Default">[9]</abbr></a>.

The "spaces" in the French line aren't the ordinary space character. CLDR uses a **no-break space** there, so that a line break can't split `1 234` in two. France groups digits with U+202F, the *narrow* no-break space.

**See it in action: a string that looks equal, but isn't.** This program compares the French output with the same text, typed on a keyboard:

```java run
import java.text.NumberFormat;
import java.util.Locale;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        String printed = NumberFormat.getCurrencyInstance(Locale.FRANCE).format(1234.5);
        println(printed);
        println(printed.equals("1 234,50 €"));

        for (char c : printed.toCharArray()) {
            if (c > 127) {
                System.out.printf("U+%04X ", (int) c);
            }
        }
        println();
    }
}
```

**Output:**
```
1 234,50 €
false
U+202F U+00A0 U+20AC 
```

The two strings look identical on screen, yet `equals` returns `false`. The printed one contains U+202F between the groups of digits, and U+00A0 (the ordinary no-break space) before `€`. That alone is enough to fail a test that compares formatted output with a typed string.

**Parsing is locale-sensitive too.** `parse` turns text back into a number, by the rules of the same locale. It reads from the start of the text, and by default it stops at the first character that it can't use <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/NumberFormat.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.text.NumberFormat.parse">[2]</abbr></a>. If the text doesn't start with a number, it throws the checked `ParseException`:

```java run
import java.text.NumberFormat;
import java.text.ParseException;
import java.util.Locale;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws ParseException {
        NumberFormat us = NumberFormat.getInstance(Locale.US);
        NumberFormat fr = NumberFormat.getInstance(Locale.FRANCE);

        println(us.parse("1,234.5"));
        println(fr.parse("1,234"));
        println(us.parse("12abc"));
        println(us.parse("abc"));
    }
}
```

**Output** *(prints the lines above the exception, then a thrown exception):*
```
1234.5
1.234
12
Exception in thread "main" java.text.ParseException: Unparseable number: "abc"
```

In France, the comma is the decimal separator, so `"1,234"` means one point two three four, not more than a thousand. `"12abc"` gave `12` without any complaint, because parsing stopped at `a`. It throws only when there's no number at the start of the text.

This is called **lenient** parsing, and it's the default. Since JDK 23, you can ask for **strict** parsing instead. After `setStrict(true)`, `parse` rejects text that has anything left over after the number <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/NumberFormat.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.text.NumberFormat (Leniency; setStrict, since 23)">[2]</abbr></a>:

```java run
import java.text.NumberFormat;
import java.text.ParseException;
import java.util.Locale;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) throws ParseException {
        NumberFormat strict = NumberFormat.getInstance(Locale.US);
        strict.setStrict(true);

        println(strict.parse("1,234.5"));
        println(strict.parse("12abc"));
    }
}
```

**Output** *(prints `1234.5`, then a thrown exception):*
```
1234.5
Exception in thread "main" java.text.ParseException: Unparseable number: "12abc"
```

Use strict parsing when you check user input, because `"12abc"` is a typo, not the number 12.

**Money is two things: an amount and a currency.** A currency formatter takes its currency from the *country* of the locale, not from your data. `Currency` (in `java.util`) names a currency by its ISO 4217 code, such as `EUR`. `Currency.getInstance(locale)` gives you the currency of a locale's country <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Currency.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Currency">[3]</abbr></a>:

```java run
import java.text.NumberFormat;
import java.util.Currency;
import java.util.Locale;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        double priceInEuros = 1234.5;

        NumberFormat usStyle = NumberFormat.getCurrencyInstance(Locale.US);
        println("wrong: " + usStyle.format(priceInEuros));   // the locale picked dollars

        usStyle.setCurrency(Currency.getInstance("EUR"));
        println("right: " + usStyle.format(priceInEuros));

        Currency yen = Currency.getInstance(Locale.JAPAN);
        println(yen + " has " + yen.getDefaultFractionDigits() + " decimal places");

        NumberFormat whole = NumberFormat.getIntegerInstance(Locale.US);
        println(whole.format(2.5) + " " + whole.format(3.5));

        NumberFormat compact = NumberFormat.getCompactNumberInstance(Locale.US, NumberFormat.Style.SHORT);
        println(compact.format(1_234_567) + " " + compact.format(2_500));
    }
}
```

**Output:**
```
wrong: $1,234.50
right: €1,234.50
JPY has 0 decimal places
2 4
1M 2K
```

- A price in euros was printed as `$1,234.50`. The amount was right, but the currency was wrong. `setCurrency` keeps the US layout, but uses the euro sign.
- The yen has no smaller unit, so an amount in yen has no decimal places.
- The formatters use **half-even** rounding <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/NumberFormat.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.text.NumberFormat, Implementation Requirements">[2]</abbr></a>. So a value exactly halfway between two numbers goes to the even one: `2.5` to `2`, and `3.5` to `4`.
- `getCompactNumberInstance` (Java 12) writes short forms such as `1M`, for display.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Format numbers for people with `NumberFormat` and the reader's locale. Store money as an amount *and* a currency code, and set the currency on the formatter. When people type numbers, parse them with the locale that they typed in. Never compare formatted text with a string typed on a keyboard.

The cost is that you pass a locale and a currency through the program. The payoff is that you never mislead a reader, who might see `1,234` and read more than a thousand, when you meant about one and a quarter.

</div>

---

## 3. Dates and times in a locale

In [Dates & Times](/synapse/programming-languages/java/core-libraries/dates-and-times), you wrote patterns such as `dd/MM/yyyy`. A pattern fixes the order of the fields. But that order depends on the region too: the United States writes the month first.

A **localized formatter** takes the order from the locale. All you choose is a **`FormatStyle`**: `FULL`, `LONG`, `MEDIUM` or `SHORT` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/DateTimeFormatter.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.format.DateTimeFormatter.ofLocalizedDate">[4]</abbr></a>.

```java run
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.FormatStyle;
import java.util.Locale;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        LocalDate day = LocalDate.of(2024, 3, 5);
        for (FormatStyle style : FormatStyle.values()) {
            DateTimeFormatter f = DateTimeFormatter.ofLocalizedDate(style);
            println(style + ": "
                    + day.format(f.withLocale(Locale.US)) + " | "
                    + day.format(f.withLocale(Locale.GERMANY)) + " | "
                    + day.format(f.withLocale(Locale.FRANCE)));
        }
    }
}
```

**Output:**
```
FULL: Tuesday, March 5, 2024 | Dienstag, 5. März 2024 | mardi 5 mars 2024
LONG: March 5, 2024 | 5. März 2024 | 5 mars 2024
MEDIUM: Mar 5, 2024 | 05.03.2024 | 5 mars 2024
SHORT: 3/5/24 | 05.03.24 | 05/03/2024
```

**Analysis.** In `SHORT` style, the same date is `3/5/24` in the United States, and `05/03/2024` in France. If you read either one by the other country's rules, you get 3 May or May 3, not 5 March. The formatter also translates the names of days and months: `Dienstag, 5. März` in German, `mardi 5 mars` in French.

A localized style is a pattern that the locale's data chooses for you. The `FULL` and `LONG` date-time styles "typically require a time-zone" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/DateTimeFormatter.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.format.DateTimeFormatter.ofLocalizedDateTime">[4]</abbr></a>, and a `LocalDateTime` has no zone to print.

**See it in action.** `MEDIUM` works fine with a `LocalDateTime`, but `FULL` throws (and `LONG` fails in the same way):

```java run
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.time.format.FormatStyle;
import java.util.Locale;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        LocalDateTime meeting = LocalDateTime.of(2024, 3, 5, 15, 30);
        DateTimeFormatter medium = DateTimeFormatter.ofLocalizedDateTime(FormatStyle.MEDIUM).withLocale(Locale.US);
        println(meeting.format(medium));

        DateTimeFormatter full = DateTimeFormatter.ofLocalizedDateTime(FormatStyle.FULL).withLocale(Locale.US);
        println(meeting.format(full));
    }
}
```

**Output** *(prints the lines above the exception, then a thrown exception):*
```
Mar 5, 2024, 3:30:00 PM
Exception in thread "main" java.time.DateTimeException: Unable to extract ZoneId from temporal 2024-03-05T15:30
```

For `FULL` or `LONG` date-times, use a `ZonedDateTime`. Otherwise, use `MEDIUM` or `SHORT`.

**Watch out: typing the output back in.** Since JDK 20, US English times have a **narrow no-break space** (U+202F) before `AM` and `PM`. That change came with CLDR version 42 <a href="https://bugs.openjdk.org/browse/JDK-8284840" target="_blank" rel="noopener noreferrer"><abbr title="JDK-8284840: Update CLDR to Version 42.0 (JDK 20)">[10]</abbr></a>. A formatter can parse its own output, but it rejects the same time when you type it with an ordinary space:

```java run
import java.time.LocalTime;
import java.time.format.DateTimeFormatter;
import java.time.format.FormatStyle;
import java.util.Locale;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        DateTimeFormatter shortTime = DateTimeFormatter.ofLocalizedTime(FormatStyle.SHORT).withLocale(Locale.US);

        String printed = LocalTime.of(15, 30).format(shortTime);
        println(printed);
        System.out.printf("the character before PM is U+%04X%n", (int) printed.charAt(4));

        println(LocalTime.parse(printed, shortTime));
        println(LocalTime.parse("3:30 PM", shortTime));     // typed with an ordinary space
    }
}
```

**Output** *(prints the lines above the exception, then a thrown exception):*
```
3:30 PM
the character before PM is U+202F
15:30
Exception in thread "main" java.time.format.DateTimeParseException: Text '3:30 PM' could not be parsed at index 4
```

Index 4 is the space. On JDK 17, the same program prints an ordinary space (U+0020), and parses `"3:30 PM"` without trouble. On JDK 21, the same code fails, because the locale data in the JDK changed.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Show dates to people with `ofLocalizedDate`/`ofLocalizedDateTime` and their locale. Never parse localized output. It's meant for reading, and its exact characters change between JDK versions. When programs exchange dates, use ISO-8601.

The cost is two formats for each date: one for people, and one for programs. The payoff is that a JDK upgrade can't break the data that your program reads.

</div>

---

## 4. Resource bundles: translated text

Numbers and dates follow rules. Words don't: someone has to translate "Hello". A **`ResourceBundle`** holds the text of one language as key–value pairs. The program asks for a key, and the bundle for the reader's locale gives it the text <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ResourceBundle.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.ResourceBundle">[5]</abbr></a>.

Bundles form a family. They share a **base name**, and each one adds its locale to that name:

- `Messages` is the **base bundle**. Java uses its text when no other bundle has the key.
- `Messages_fr` is for French.
- `Messages_fr_CA` is for Canadian French. It holds only what differs from `Messages_fr`.

A bundle is usually a `.properties` file, as shown below. But each Run button compiles a single file, so the runnable examples use a **`ListResourceBundle`** instead. That's a bundle written as a class, which returns its pairs from the abstract method `getContents()` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ListResourceBundle.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.ListResourceBundle">[6]</abbr></a>. Here, the bundles are nested classes of `Main`, so their names start with `Main$`:

```java run
import java.util.List;
import java.util.ListResourceBundle;
import java.util.Locale;
import java.util.ResourceBundle;

import static java.lang.IO.println;

public class Main {
    public static class Messages extends ListResourceBundle {          // the base bundle
        protected Object[][] getContents() {
            return new Object[][] { {"greeting", "Hello"}, {"farewell", "Goodbye"} };
        }
    }

    public static class Messages_fr extends ListResourceBundle {       // French
        protected Object[][] getContents() {
            return new Object[][] { {"greeting", "Bonjour"}, {"farewell", "Au revoir"} };
        }
    }

    public static class Messages_fr_CA extends ListResourceBundle {    // Canadian French
        protected Object[][] getContents() {
            return new Object[][] { {"greeting", "Allo"} };
        }
    }

    public static void main(String[] args) {
        Locale.setDefault(Locale.US);
        for (String tag : List.of("fr-CA", "fr-FR", "de-DE")) {
            ResourceBundle words = ResourceBundle.getBundle("Main$Messages", Locale.forLanguageTag(tag));
            println(tag + ": " + words.getString("greeting") + ", "
                    + words.getString("farewell") + "   (bundle " + words.getLocale() + ")");
        }
    }
}
```

**Output:**
```
fr-CA: Allo, Au revoir   (bundle fr_CA)
fr-FR: Bonjour, Au revoir   (bundle fr)
de-DE: Hello, Goodbye   (bundle )
```

**Analysis.** Each lookup goes from the most specific bundle to the most general one:

- `fr-CA` found `Messages_fr_CA`, which has `greeting`. It has no `farewell`, so the lookup went on to its **parent**, `Messages_fr`, and found `Au revoir` there.
- `fr-FR` found no `Messages_fr_FR`, so it started at `Messages_fr`.
- `de-DE` found no German bundle at all, so it fell back to the base bundle.

`getBundle` builds a list of names to try from the locale that you asked for: `Messages_de_DE`, then `Messages_de`. If none of them exists, it doesn't go to the base bundle yet. Instead, it builds a second list from the **default locale**, and searches again. Only after that does it use the base bundle <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ResourceBundle.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, ResourceBundle.getBundle, the lookup algorithm">[5]</abbr></a>.

**See it in action: the server's locale affects the reply.** Here, a German user asks a server whose default locale is French:

```java run
import java.util.ListResourceBundle;
import java.util.Locale;
import java.util.ResourceBundle;

import static java.lang.IO.println;

public class Main {
    public static class Messages extends ListResourceBundle {
        protected Object[][] getContents() {
            return new Object[][] { {"greeting", "Hello"} };
        }
    }

    public static class Messages_fr extends ListResourceBundle {
        protected Object[][] getContents() {
            return new Object[][] { {"greeting", "Bonjour"} };
        }
    }

    public static void main(String[] args) {
        Locale.setDefault(Locale.FRANCE);                     // a server set up in Paris

        ResourceBundle german = ResourceBundle.getBundle("Main$Messages", Locale.GERMANY);
        println("asked for de_DE, got: " + german.getString("greeting"));

        ResourceBundle.Control noFallback =
                ResourceBundle.Control.getNoFallbackControl(ResourceBundle.Control.FORMAT_DEFAULT);
        ResourceBundle base = ResourceBundle.getBundle("Main$Messages", Locale.GERMANY, noFallback);
        println("without the fallback: " + base.getString("greeting"));
    }
}
```

**Output:**
```
asked for de_DE, got: Bonjour
without the fallback: Hello
```

The German user got French, because the *server* was French. The same code on a server in New York would answer in English. `getNoFallbackControl` turns off the step with the default locale, so a missing language always gets the base bundle.

If you ask for a key that no bundle in the chain has, you get the unchecked `MissingResourceException` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ResourceBundle.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, ResourceBundle.getString">[5]</abbr></a>:

```java run
import java.util.ListResourceBundle;
import java.util.Locale;
import java.util.ResourceBundle;

import static java.lang.IO.println;

public class Main {
    public static class Messages extends ListResourceBundle {
        protected Object[][] getContents() {
            return new Object[][] { {"greeting", "Hello"} };
        }
    }

    public static void main(String[] args) {
        ResourceBundle words = ResourceBundle.getBundle("Main$Messages", Locale.US);
        println(words.getString("greeting"));
        println(words.getString("greting"));
    }
}
```

**Output** *(prints the lines above the exception, then a thrown exception):*
```
Hello
Exception in thread "main" java.util.MissingResourceException: Can't find resource for bundle Main$Messages, key greting
```

A misspelled key compiles fine, and fails only when that line runs. That's why every key must exist in the base bundle.

**Bundles as `.properties` files.** In a real project, each bundle is a text file of `key=value` lines, which Java finds on the classpath by the same names. Since Java 9 <a href="https://openjdk.org/jeps/226" target="_blank" rel="noopener noreferrer"><abbr title="JEP 226: UTF-8 Property Resource Bundles (JDK 9)">[13]</abbr></a>, Java reads these files as UTF-8, and falls back to ISO-8859-1 <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/PropertyResourceBundle.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.PropertyResourceBundle">[7]</abbr></a>. So you can type `ç` as it is. Here's a terminal session with two files:

```
$ cat Messages.properties
greeting=Hello
farewell=Goodbye
$ cat Messages_fr.properties
greeting=Bonjour, ça va ?
$ cat Main.java
import java.util.Locale;
import java.util.ResourceBundle;

public class Main {
    public static void main(String[] args) {
        ResourceBundle fr = ResourceBundle.getBundle("Messages", Locale.FRANCE);
        println(fr.getString("greeting"));
        println(fr.getString("farewell"));
    }
}
$ javac Main.java
$ java -cp . Main
Bonjour, ça va ?
Goodbye
```

`Messages_fr.properties` has no `farewell`, so its parent, `Messages.properties`, supplied it.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Put every key in the base bundle, and only the differences in the bundle for each language. Always pass the reader's locale to `getBundle`. On a server, the default locale belongs to the machine, so use a no-fallback `Control`.

The cost is a longer `getBundle` call. The payoff is that the text depends on the user who reads it, not on the place where the program runs.

</div>

---

## 5. Sentences with values: `MessageFormat`

A translated sentence often has values inside it, and word order can differ between languages. For example, the French message below puts the number first, while the English one puts the name first. If you join strings with `+`, you fix the English word order in the code. With **`MessageFormat`** (in `java.text`), the translated text decides the order <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/MessageFormat.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.text.MessageFormat">[8]</abbr></a>:

- `{0}`, `{1}`, … are **placeholders** for argument 0, argument 1, and so on. They can come in any order in the pattern.
- `{1,number,percent}` formats an argument with a type and a style. The types are `number`, `date`, `time` and `choice`.

```java run
import java.text.MessageFormat;
import java.util.Locale;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        MessageFormat en = new MessageFormat("{0} has {1} new messages", Locale.US);
        println(en.format(new Object[] {"Ada", 1234}));

        MessageFormat de = new MessageFormat("{0} hat {1} neue Nachrichten", Locale.GERMANY);
        println(de.format(new Object[] {"Ada", 1234}));

        MessageFormat fr = new MessageFormat("{1} nouveaux messages pour {0}", Locale.FRANCE);
        println(fr.format(new Object[] {"Ada", 12}));

        MessageFormat typed = new MessageFormat(
                "{0,number,percent} done, {1,number,currency} paid, year {2,number,#}", Locale.US);
        println(typed.format(new Object[] {0.5, 9.99, 2024}));
    }
}
```

**Output:**
```
Ada has 1,234 new messages
Ada hat 1.234 neue Nachrichten
12 nouveaux messages pour Ada
50% done, $9.99 paid, year 2024
```

**Analysis.** The arguments mean the same in every language, and each pattern puts them where the translation needs them. If a number has no type in the pattern, the pattern's locale formats it. So `1234` became `1,234` in English, and `1.234` in German. The style `#` means "digits only", with no grouping.

In a pattern, the single quote `'` starts and ends a **quoted** section, and Java copies that text as it is. To print a single apostrophe, write two: `''` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/MessageFormat.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.text.MessageFormat, Patterns and Their Interpretation">[8]</abbr></a>.

**See it in action: the apostrophe trap.** English uses a lot of apostrophes, and in a pattern, each one opens or closes a quote:

```java run
import java.text.MessageFormat;
import java.util.Locale;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        MessageFormat wrong = new MessageFormat("It's {0}'s turn", Locale.US);
        println(wrong.format(new Object[] {"Ada"}));

        MessageFormat right = new MessageFormat("It''s {0}''s turn", Locale.US);
        println(right.format(new Object[] {"Ada"}));

        MessageFormat year = new MessageFormat("Copyright {0}", Locale.US);
        println(year.format(new Object[] {2024}));
    }
}
```

**Output:**
```
Its {0}s turn
It's Ada's turn
Copyright 2,024
```

- In `It's {0}'s turn`, the first `'` quoted all the text up to the second `'`. So Java copied `{0}` as plain text, and both apostrophes disappeared.
- If you pass a year as a number, Java groups it like any other number: `Copyright 2,024`. Use `{0,number,#}`, or pass the year as a String.

**Plurals.** "1 files" is wrong. The `choice` type solves this, because it picks the text based on the number. Each option is `limit#text`, where `#` means "from this value". With `<` instead of `#`, it means "above this value" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/MessageFormat.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.text.MessageFormat, choice">[8]</abbr></a>:

```java run
import java.text.MessageFormat;
import java.util.Locale;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        MessageFormat files = new MessageFormat(
                "{0,choice,0#no files|1#one file|1<{0,number,integer} files}", Locale.US);
        for (int n : new int[] {0, 1, 2, 1500}) {
            println(n + " -> " + files.format(new Object[] {n}));
        }
    }
}
```

**Output:**
```
0 -> no files
1 -> one file
2 -> 2 files
1500 -> 1,500 files
```

English has two plural forms. Other languages have more, so each translation contains its own `choice` pattern.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** Store a whole sentence, with numbered placeholders, as a single value in the bundle. Never build it from pieces with `+`. Write every apostrophe as `''`, use the `#` style for years, and build the `MessageFormat` with the reader's locale.

The cost is that you have to double every apostrophe by hand. The payoff is that a translator can change the order of the sentence without touching the code.

</div>

---

## 6. The default locale in ordinary code

Many everyday methods are locale-sensitive, but can be called without a locale: `String.format`, `toUpperCase`, `toLowerCase`, and the static `MessageFormat.format`. Each of them then uses the **default** locale <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#format(java.lang.String,java.lang.Object...)" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, String.format and Locale.Category.FORMAT">[11]</abbr></a>. That's right for text that a person reads on this machine. But it's wrong for text that a program reads, because the output changes from machine to machine.

```java run
import java.util.Locale;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Locale.setDefault(Locale.GERMANY);           // the machine this runs on is set to German

        double price = 1234.5;
        println("csv, default locale: " + String.format("%.2f,EUR", price));
        println("csv, Locale.ROOT:    " + String.format(Locale.ROOT, "%.2f,EUR", price));

        Locale turkish = Locale.forLanguageTag("tr");
        println("title".toUpperCase(turkish) + " " + "title".toUpperCase(Locale.ROOT));
        println("TITLE".toLowerCase(turkish).equals("title"));
    }
}
```

**Output:**
```
csv, default locale: 1234,50,EUR
csv, Locale.ROOT:    1234.50,EUR
TİTLE TITLE
false
```

**Analysis.**

- On a German machine, `%.2f` wrote a decimal comma. The comma-separated line `1234,50,EUR` now has three fields, so the program that reads it gets `1234`, `50` and `EUR`. `Locale.ROOT`, on the other hand, writes `1234.50` on every machine.
- Turkish has both a dotted and a dotless `i`. In Turkish, `toUpperCase` turns `i` into `İ`, and `toLowerCase` turns `I` into `ı` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#toLowerCase()" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, String.toLowerCase(): the Turkish &quot;TITLE&quot; example">[12]</abbr></a>. So if you compare keys after `toLowerCase()`, a key with an `I` stops matching on a Turkish machine.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Key Point.** For each piece of output, decide who reads it. If it's a person, pass their locale. If it's a program (a file format, a log line, a key, a protocol), pass `Locale.ROOT` to `String.format`, `toUpperCase` and `toLowerCase`. Use the default locale only for output that nobody else reads.

The cost is an extra argument on everyday calls. The payoff is a program that behaves the same in Ankara, Berlin and New York.

</div>

---

## 7. Mental-model summary

| Principle | Consequence |
|---|---|
| A `Locale` is a key (language, country), not a set of rules | Locale-sensitive methods look their rules up by it |
| Tags use hyphens (`fr-FR`); `toString()` uses underscores (`fr_FR`) | `forLanguageTag("fr_FR")` silently returns the empty locale |
| Every JVM has a default locale from the operating system | A method with no locale argument behaves differently per machine |
| `NumberFormat` and `DateTimeFormatter` follow CLDR data | Output holds no-break spaces (U+00A0, U+202F) that a typed string lacks |
| Parsing reads by the locale's rules and may stop early | `"1,234"` is `1.234` in France; `"12abc"` parses as `12` |
| A currency formatter takes the currency from the locale's country | Set the currency from your data with `setCurrency` |
| `getBundle` searches the requested locale, then the **default** locale, then the base | A missing language can come back in the server's language |
| A missing key throws `MissingResourceException` at run time | Every key belongs in the base bundle |
| In `MessageFormat`, `'` quotes and `''` is one apostrophe | `It's {0}` prints `Its {0}` |
| A number with no style is grouped | `{0}` with `2024` prints `2,024`; use `{0,number,#}` |
| Text for programs uses `Locale.ROOT` | CSV, logs and keys read the same on every machine |

## 8. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| French or German output never appears; the locale prints as empty | an underscore in `forLanguageTag("fr_FR")` | use `fr-FR`, or `Locale.of("fr", "FR")` |
| A formatted number or amount is not `equals` to the same text typed in | CLDR no-break spaces, U+202F or U+00A0 | compare numbers, not text; or build the expected string with the same formatter |
| `"1,234"` parsed as `1.234` | parsed with a locale whose decimal separator is a comma | parse with the locale the user typed in |
| `"12abc"` parsed as `12` without an error | `parse` stops at the first character it cannot read | call `setStrict(true)` (JDK 23+), or use `parse(text, position)` and check that the position reached the end |
| A euro price printed with `$` | the currency came from the locale's country | `setCurrency(Currency.getInstance("EUR"))` |
| `2.5` formatted as `2` | half-even rounding | set a `RoundingMode` if you need half-up |
| `DateTimeException: Unable to extract ZoneId from temporal` | `FULL` or `LONG` date-time style on a `LocalDateTime` | format a `ZonedDateTime`, or use `MEDIUM` |
| `DateTimeParseException … at index 4` on `3:30 PM` (JDK 20+) | the formatter expects U+202F before `PM` | do not parse localized text; exchange ISO-8601 |
| A user got the wrong language | `getBundle` fell back to the default locale | pass the user's locale; use `getNoFallbackControl` on servers |
| `MissingResourceException: Can't find resource for bundle …, key …` | a misspelled key, or a key missing from the base bundle | add it to the base bundle |
| Apostrophes vanish and `{0}` prints literally | `'` in a `MessageFormat` pattern opens a quote | write `''` |
| A year prints as `2,024` | a number placeholder with no style | `{0,number,#}` |
| A CSV or log line has a decimal comma on some machines | `String.format` with the default locale | `String.format(Locale.ROOT, …)` |
| Case-insensitive keys stop matching on one machine | `toLowerCase()` under a Turkish default locale | `toLowerCase(Locale.ROOT)` |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "What does NumberFormat.getInstance(Locale.GERMANY).format(1234.5) return?", "options": ["1,234.5", "1234,5", "1.234,5"], "answer": "1.234,5"}
```

```quiz
{"prompt": "A program writes prices into a CSV file that another program reads. Which locale should String.format use?", "options": ["The user's locale", "Locale.ROOT", "The default locale"], "answer": "Locale.ROOT"}
```

```quiz
{"prompt": "Bundles Messages and Messages_fr exist. The default locale is fr_FR. What does ResourceBundle.getBundle(\"Messages\", Locale.GERMANY) return?", "options": ["The base bundle, Messages", "Messages_fr", "It throws MissingResourceException"], "answer": "Messages_fr"}
```

```quiz
{"prompt": "What does new MessageFormat(\"It's {0}\", Locale.US).format(new Object[] {\"late\"}) return?", "options": ["It's late", "Its {0}", "It's {0}"], "answer": "Its {0}"}
```

Why does `NumberFormat.getInstance(Locale.FRANCE).parse("1,234")` return `1.234`, and how do you get one thousand two hundred and thirty-four?

<details>
<summary>Show the answer</summary>

In French, the comma is the **decimal** separator, so `1,234` reads as one point two three four <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/NumberFormat.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.text.NumberFormat">[2]</abbr></a>. A French parser doesn't treat it as the comma that groups digits in the US.

The text itself is ambiguous, and only its locale tells you what it means. So parse it with the locale that it was written in: `NumberFormat.getInstance(Locale.US).parse("1,234")` returns `1234`.

</details>

---

## 📚 Sources

1. `java.util.Locale`, Java SE 25 API (`Locale.of` since 19; deprecated constructors; `forLanguageTag` ignores the first ill-formed subtag and all after it; `ROOT`; the default locale) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Locale.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Locale.html</a>
2. `java.text.NumberFormat`, Java SE 25 API (`parse` reads "from the beginning of the given string"; "by default, parses leniently"; `setStrict` since 23; `ParseException`; half-even rounding; `getCompactNumberInstance` since 12) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/NumberFormat.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/NumberFormat.html</a>
3. `java.util.Currency`, Java SE 25 API (ISO 4217 codes; `getDefaultFractionDigits`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Currency.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Currency.html</a>
4. `java.time.format.DateTimeFormatter`, Java SE 25 API (`ofLocalizedDate`, `ofLocalizedDateTime`; "The `FULL` and `LONG` styles typically require a time-zone") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/DateTimeFormatter.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/DateTimeFormatter.html</a>
5. `java.util.ResourceBundle`, Java SE 25 API (candidate bundle names; the default-locale fallback from `getFallbackLocale`; the base name as last resort; `MissingResourceException`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ResourceBundle.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ResourceBundle.html</a>
6. `java.util.ListResourceBundle`, Java SE 25 API (`getContents` returns the key–value pairs) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ListResourceBundle.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ListResourceBundle.html</a>
7. `java.util.PropertyResourceBundle`, Java SE 25 API (input "encoded in UTF-8", re-read in ISO-8859-1 on a malformed sequence) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/PropertyResourceBundle.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/PropertyResourceBundle.html</a>
8. `java.text.MessageFormat`, Java SE 25 API (quoting: "a single quote itself must be represented by doubled single quotes"; format types and styles; `choice`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/MessageFormat.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/MessageFormat.html</a>
9. JEP 252: Use CLDR Locale Data by Default (JDK 9) — <a href="https://openjdk.org/jeps/252" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/252</a>
10. JDK-8284840: Update CLDR to Version 42.0 (fixed in JDK 20; CLDR-14032, "NBSP/NNBSP prefixed to AM/PM in time format") — <a href="https://bugs.openjdk.org/browse/JDK-8284840" target="_blank" rel="noopener noreferrer">https://bugs.openjdk.org/browse/JDK-8284840</a>
11. `java.lang.String.format` and `java.util.Locale.Category.FORMAT`, Java SE 25 API (`format(String, Object...)` uses the default `FORMAT` locale) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#format(java.lang.String,java.lang.Object...)" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#format(java.lang.String,java.lang.Object...)</a>
12. `java.lang.String.toLowerCase()`, Java SE 25 API ("TITLE".toLowerCase() in a Turkish locale returns "tıtle") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#toLowerCase()" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#toLowerCase()</a>
13. JEP 226: UTF-8 Property Resource Bundles (JDK 9) — <a href="https://openjdk.org/jeps/226" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/226</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.** Take the [Section 4](#4-resource-bundles-translated-text) program with three bundles, and change `Locale.setDefault(Locale.US)` to `Locale.setDefault(Locale.CANADA_FRENCH)`. Before you run it, predict the `de-DE` line. Which greeting, which farewell, and which bundle do you get?

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. The `de-DE` line with a Canadian French default**

It prints `de-DE: Allo, Au revoir   (bundle fr_CA)`. There's no German bundle, so `getBundle` searches again with the default locale, `fr_CA`, before it tries the base bundle. It finds `Messages_fr_CA` for `greeting`, and its parent `Messages_fr` for `farewell`. The other two lines don't change, because their own language has a bundle:

```java run
import java.util.List;
import java.util.ListResourceBundle;
import java.util.Locale;
import java.util.ResourceBundle;

import static java.lang.IO.println;

public class Main {
    public static class Messages extends ListResourceBundle {          // the base bundle
        protected Object[][] getContents() {
            return new Object[][] { {"greeting", "Hello"}, {"farewell", "Goodbye"} };
        }
    }

    public static class Messages_fr extends ListResourceBundle {       // French
        protected Object[][] getContents() {
            return new Object[][] { {"greeting", "Bonjour"}, {"farewell", "Au revoir"} };
        }
    }

    public static class Messages_fr_CA extends ListResourceBundle {    // Canadian French
        protected Object[][] getContents() {
            return new Object[][] { {"greeting", "Allo"} };
        }
    }

    public static void main(String[] args) {
        Locale.setDefault(Locale.CANADA_FRENCH);
        for (String tag : List.of("fr-CA", "fr-FR", "de-DE")) {
            ResourceBundle words = ResourceBundle.getBundle("Main$Messages", Locale.forLanguageTag(tag));
            println(tag + ": " + words.getString("greeting") + ", "
                    + words.getString("farewell") + "   (bundle " + words.getLocale() + ")");
        }
    }
}
```

**Output:**
```
fr-CA: Allo, Au revoir   (bundle fr_CA)
fr-FR: Bonjour, Au revoir   (bundle fr)
de-DE: Allo, Au revoir   (bundle fr_CA)
```

If you predicted `Allo, Au revoir (bundle fr_CA)`, you've understood the hardest idea in this lesson. **If a language is missing, Java falls back to the machine's language before the base bundle, so the reply depends on where the program runs.**

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
