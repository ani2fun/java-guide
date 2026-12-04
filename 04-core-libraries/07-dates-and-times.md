---
title: Dates & Times
summary: The java.time API gives you one type per question. LocalDate, LocalTime and LocalDateTime describe what a calendar or clock shows, Instant and ZonedDateTime a moment on Earth, and Period and Duration an amount of time. Covers month-end arithmetic, counting days, time zones, daylight-saving gaps and overlaps, and DateTimeFormatter patterns and their traps. Every example is compiled and run.
prereqs: []
---

# Dates & Times — the `java.time` API

A date looks like a simple value. It isn't. Months have anywhere from 28 to 31 days, and some years have a 29th of February. The time on the clock depends on where you're standing. And twice a year, in many places, an hour of the clock is either skipped or repeated.

Java's answer to all this is the **`java.time`** package, added in Java 8 <a href="https://openjdk.org/jeps/150" target="_blank" rel="noopener noreferrer"><abbr title="JEP 150: Date & Time API">[1]</abbr></a>. It gives you one type for each question you might ask about time:

- **What does the calendar or the clock say?** `LocalDate`, `LocalTime` and `LocalDateTime`. These hold no time zone.
- **Which moment on Earth?** `Instant`, and `ZonedDateTime` for a moment seen from one place.
- **How much time?** `Period` for years, months and days; `Duration` for hours, minutes and seconds.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The core idea.**

- Pick the type by the question you're asking: a calendar date, a moment, or an amount of time.
- Every `java.time` object is **immutable**: `plusDays` returns a *new* object and leaves the old one alone.
- A calendar day isn't always 24 hours long. `java.time` keeps "one day later" and "24 hours later" apart — and so must you.

</div>

This lesson builds on [sorting a `List`](/synapse/programming-languages/java/core-libraries/the-collections-framework), [`equals`](/synapse/programming-languages/java/core-libraries/equals-and-hashcode) and [enums](/synapse/programming-languages/java/core-libraries/enums-and-records). A few examples deliberately stop with a thrown exception, because the failure is the whole point. You'll learn to catch exceptions in [the next chapter](/synapse/programming-languages/java/robust-oop/exceptions).

**You'll be able to:** predict which date month arithmetic lands on, including at the end of a month; choose `Period` or `Duration` for an amount of time, and `LocalDateTime` or `ZonedDateTime` for a moment; predict what a daylight saving gap or overlap does to a `ZonedDateTime`; write a `DateTimeFormatter` pattern, and name the letter traps in `mm`, `hh` and `YYYY`; explain why a `plusDays` call changes nothing when its result isn't assigned.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **How to read the "The idea" boxes.** Each one is built in three moves:

1. **The mechanics** — what the library and the JVM *do*.
2. **A concrete bite** — a specific, runnable failure, shown so the trap is visible.
3. **The earned rule** — the decision heuristic, now justified rather than asserted, plus its cost.

</div>

---

## Table of contents

1. [Local dates and times](#1-local-dates-and-times)
2. [Date arithmetic: month ends, comparing, counting](#2-date-arithmetic-month-ends-comparing-counting)
3. [Amounts of time: `Period` and `Duration`](#3-amounts-of-time-period-and-duration)
4. [Moments: `Instant`, `ZoneId` and `ZonedDateTime`](#4-moments-instant-zoneid-and-zoneddatetime)
5. [Daylight saving time: gaps and overlaps](#5-daylight-saving-time-gaps-and-overlaps)
6. [Formatting and parsing](#6-formatting-and-parsing)
7. [Mental-model summary](#7-mental-model-summary)
8. [Gotcha checklist](#8-gotcha-checklist)
9. [Check yourself](#-check-yourself)
10. [Sources](#-sources)

---

## 1. Local dates and times

"Local" means *as read off a calendar or a clock, with no place attached*. A birthday is a good example of a local date: 15 March is 15 March wherever you happen to be. Three types cover this local view:

- **`LocalDate`** — a date: year, month, day. No time and no zone <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/LocalDate.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.LocalDate">[2]</abbr></a>.
- **`LocalTime`** — a time of day: hour, minute, second, nanosecond. No date.
- **`LocalDateTime`** — both together. Still no zone.

None of these types has a public constructor. Instead, you create one with a **static factory method** named `of`, in the same style as `List.of`.

```java run
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.LocalTime;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        LocalDate day = LocalDate.of(2024, 3, 15);
        LocalTime time = LocalTime.of(9, 30);
        LocalDateTime meeting = LocalDateTime.of(day, time);

        println(day);
        println(time);
        println(meeting);
        println(day.getYear() + " " + day.getMonthValue() + " " + day.getDayOfMonth());
        println(day.getMonth() + " " + day.getDayOfWeek());
    }
}
```

**Output:**
```
2024-03-15
09:30
2024-03-15T09:30
2024 3 15
MARCH FRIDAY
```

**Analysis.** Each type prints in the **ISO-8601** format: year-month-day, then a `T`, then the time. Months count from 1, so March is `3`. `getMonth()` and `getDayOfWeek()` return the enum constants `Month.MARCH` and `DayOfWeek.FRIDAY`. These are ordinary [enums](/synapse/programming-languages/java/core-libraries/enums-and-records), so `==` and `switch` work on them just as you'd expect.

`LocalDate.now()` reads today's date from the machine's clock, in the machine's default time zone. Because its output changes every day, no other example in this lesson uses it:

```java run
import java.time.LocalDate;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println("Today is " + LocalDate.now());
    }
}
```

**Output** *(illustrative — the date on the machine that runs it):*
```
Today is 2026-09-30
```

**The idea.**
*The mechanics.* Before it builds anything, `LocalDate.of` checks its arguments against the calendar. The month must be 1 to 12, and the day must actually exist in that month of that year <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/LocalDate.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.LocalDate.of">[2]</abbr></a>.

*Concrete bite.* 2023 wasn't a leap year, so it had no 29 February. This program compiles fine, then stops at run time:

```java run
import java.time.LocalDate;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println("before");
        println(LocalDate.of(2023, 2, 29));
        println("after");
    }
}
```

**Output** *(prints `before`, then a thrown exception):*
```
before
Exception in thread "main" java.time.DateTimeException: Invalid date 'February 29' as '2023' is not a leap year
```

*Watch out: throwing the result away.* Every `java.time` object is **immutable**: once built, it never changes <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/LocalDate.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.LocalDate: &quot;This class is immutable and thread-safe&quot;">[2]</abbr></a>. So `plusDays` can't move a date. Instead, it returns a *new* date, and the old one stays exactly where it was. It's the same trap you met with [`greeting.toUpperCase();`](/synapse/programming-languages/java/first-steps/strings-the-basics) on a String:

```java run
import java.time.LocalDate;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        LocalDate due = LocalDate.of(2024, 3, 15);

        due.plusDays(7);                 // wrong: the new date is thrown away
        println("due " + due);

        due = due.plusDays(7);           // right: keep the new date
        println("due " + due);
    }
}
```

**Output:**
```
due 2024-03-15
due 2024-03-22
```

The first `plusDays(7)` built `2024-03-22`, but nothing kept it — and the compiler doesn't warn you. Only the second call, whose result is assigned back to `due`, changed what the variable refers to.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Use the `Local` types for what a calendar or a clock shows: a birthday, a shop's opening time, the date and time printed on a ticket. And always keep the value that a `plus` or `minus` method returns.

The cost of immutability is that assignment, every single time. The payoff is that a date you pass to a method, or store in a list, can never change underneath you.

</div>

---

## 2. Date arithmetic: month ends, comparing, counting

`plusDays`, `plusWeeks`, `plusMonths` and `plusYears` add to a date, and the matching `minus` methods subtract. Days and weeks are exact. Months and years aren't, because months come in different lengths.

```java run
import java.time.LocalDate;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        LocalDate start = LocalDate.of(2024, 1, 31);

        println(start.plusDays(1));
        println(start.plusWeeks(2));
        println(start.plusMonths(1));
        println(start.plusMonths(2));
        println(start.plusMonths(1).plusMonths(1));
        println(LocalDate.of(2024, 2, 29).plusYears(1));
    }
}
```

**Output:**
```
2024-02-01
2024-02-14
2024-02-29
2024-03-31
2024-03-29
2025-02-28
```

**Analysis.** 31 January plus one month would be 31 February, which doesn't exist. So `plusMonths` picks the **last valid day** of February instead: the 29th, since 2024 is a leap year. Adding two months at once gives 31 March. But adding one month, then another, gives 29 March, because the first step already lost the 31st.

**The idea.**
*The mechanics.* `plusMonths` works in three steps. It adds to the month, checks whether the day exists in the new month, and if it doesn't, moves the day back to that month's last day <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/LocalDate.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.LocalDate.plusMonths">[2]</abbr></a>. A missing day never makes it throw, and never spills over into the following month. `plusYears` does the same thing for 29 February.

*Concrete bite: a billing date that drifts.* Say a customer signs up on 31 January and is billed monthly. If you step the date forward one month at a time, you lose the 31st for good. If you count each bill from the sign-up date, you keep it:

```java run
import java.time.LocalDate;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        LocalDate signUp = LocalDate.of(2024, 1, 31);

        LocalDate bill = signUp;
        for (int i = 0; i < 4; i++) {
            println("stepped:    " + bill);
            bill = bill.plusMonths(1);
        }
        for (int i = 0; i < 4; i++) {
            println("from start: " + signUp.plusMonths(i));
        }
    }
}
```

**Output:**
```
stepped:    2024-01-31
stepped:    2024-02-29
stepped:    2024-03-29
stepped:    2024-04-29
from start: 2024-01-31
from start: 2024-02-29
from start: 2024-03-31
from start: 2024-04-30
```

After February, the stepped dates got stuck on the 29th. The dates counted from the start, on the other hand, return to the 31st whenever the month has one.

**Comparing and counting.** You compare dates with `isBefore`, `isAfter` and `equals`. To count whole units between two dates, use a **`ChronoUnit`**: an enum of units such as `DAYS`, `WEEKS` and `MONTHS`, each with its own `between` method. `LocalDate` also has a **natural ordering**, earliest first, so you can sort a list of dates without a `Comparator`:

```java run
import java.time.LocalDate;
import java.time.temporal.ChronoUnit;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        LocalDate a = LocalDate.of(2024, 1, 1);
        LocalDate b = LocalDate.of(2024, 3, 15);

        println(a.isBefore(b) + " " + a.isAfter(b));
        println(a.equals(LocalDate.of(2024, 1, 1)));
        println(ChronoUnit.DAYS.between(a, b));
        println(ChronoUnit.WEEKS.between(a, b));
        println(ChronoUnit.DAYS.between(b, a));
        println(a.isLeapYear() + " " + a.lengthOfMonth());

        List<LocalDate> dates = new ArrayList<>(List.of(
                LocalDate.of(2024, 12, 1), LocalDate.of(2023, 5, 9), LocalDate.of(2024, 1, 20)));
        Collections.sort(dates);
        println(dates);
    }
}
```

**Output:**
```
true false
true
74
10
-74
true 31
[2023-05-09, 2024-01-20, 2024-12-01]
```

`between` counts only **complete** units <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/LocalDate.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.LocalDate.until">[2]</abbr></a>, so 74 days is 10 whole weeks, not 10.6. Swap the arguments, and the count turns negative. Note that the start date is counted but the end date isn't: 1 January to 2 January is 1 day.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** For a repeating date (a bill, a subscription, a monthly report), count each occurrence from a fixed start with `start.plusMonths(n)`. Never step the previous result forward.

The cost is keeping the start date around. The payoff is that a 31st stays a 31st in every month that has one.

</div>

---

## 3. Amounts of time: `Period` and `Duration`

A date tells you *when*. An **amount of time** tells you *how long*. `java.time` has two kinds of amount, and they don't mix:

- **`Period`** is date-based: years, months and days, such as "2 months and 14 days" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Period.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.Period">[3]</abbr></a>. It prints as `P2M14D`.
- **`Duration`** is time-based: an exact number of seconds and nanoseconds, such as "8 hours 45 minutes" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Duration.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.Duration">[4]</abbr></a>. It prints as `PT8H45M`.

Both print in ISO-8601 form: `P` starts the amount, and `T` separates the date part from the time part.

```java run
import java.time.LocalDate;
import java.time.Period;
import java.time.temporal.ChronoUnit;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        LocalDate start = LocalDate.of(2024, 1, 1);
        LocalDate end = LocalDate.of(2024, 3, 15);

        Period gap = Period.between(start, end);
        println(gap);
        println(gap.getMonths() + " months and " + gap.getDays() + " days");
        println("getDays():   " + gap.getDays());
        println("total days:  " + ChronoUnit.DAYS.between(start, end));

        LocalDate born = LocalDate.of(1990, 8, 20);
        println("age: " + Period.between(born, end).getYears());
        println(Period.of(1, 2, 3) + " " + Period.ofWeeks(2));
    }
}
```

**Output:**
```
P2M14D
2 months and 14 days
getDays():   14
total days:  74
age: 33
P1Y2M3D P14D
```

**Analysis.** `Period.between` takes out whole months first, then counts the days left over <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Period.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.Period.between">[3]</abbr></a>. That's why `getDays()` returns `14` — the leftover days — and not the `74` days between the two dates. When you want a total, use `ChronoUnit.DAYS.between`. When you want someone's age in years, `Period.between(born, today).getYears()` is exactly the right tool.

A `Duration`, by contrast, counts clock time:

```java run
import java.time.Duration;
import java.time.LocalTime;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        Duration shift = Duration.between(LocalTime.of(9, 0), LocalTime.of(17, 45));
        println(shift);
        println(shift.toMinutes() + " minutes");
        println(shift.toHoursPart() + "h " + shift.toMinutesPart() + "m");

        println(Duration.ofMinutes(90));
        println(Duration.ofHours(25));
        println(Duration.ofDays(2));
        println(Duration.between(LocalTime.of(17, 0), LocalTime.of(9, 0)));
    }
}
```

**Output:**
```
PT8H45M
525 minutes
8h 45m
PT1H30M
PT25H
PT48H
PT-8H
```

**Analysis.** A `Duration` never rolls over into days: 25 hours prints as `PT25H`, and `ofDays(2)` becomes `PT48H`, exactly 48 hours. `toMinutes()` gives you the total, while `toHoursPart()` and `toMinutesPart()` give you the pieces for display. And since a `LocalTime` has no date, 17:00 to 9:00 is 8 hours *backwards*, not an overnight shift.

**The idea.**
*The mechanics.* `Duration.between` measures in seconds, so both ends need a time of day <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Duration.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.Duration.between">[4]</abbr></a>. A `LocalDate` simply has no seconds to measure.

*Concrete bite.* Ask for the `Duration` between two dates, and the program compiles fine, then fails at run time:

```java run
import java.time.Duration;
import java.time.LocalDate;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        LocalDate start = LocalDate.of(2024, 1, 1);
        LocalDate end = LocalDate.of(2024, 3, 15);
        println(Duration.between(start, end));
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.time.temporal.UnsupportedTemporalTypeException: Unsupported unit: Seconds
```

The message names the missing unit: a date has no seconds. Adding a `Duration` to a `LocalDate` fails the same way, and adding a `Period` to a `LocalTime` fails with `Unsupported unit: Days`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Use `Period` for amounts a calendar measures (a notice period, an age, "3 months free"). Use `Duration` for amounts a stopwatch measures (a timeout, a shift, a video's length). For a total count of a single unit, use `ChronoUnit.X.between`, not a `Period` getter.

The cost is having to choose before you compute. The payoff is that a mismatch fails loudly with `Unsupported unit`, instead of quietly returning a plausible but wrong number.

</div>

---

## 4. Moments: `Instant`, `ZoneId` and `ZonedDateTime`

A `LocalDateTime` of 09:00 on 3 June 2024 isn't a moment. It happens once in Tokyo, and then again 13 hours later in New York. To name a single moment, you need a place — or a universal clock:

- **`Instant`** — a point on the universal time-line, counted in seconds from the **epoch**, `1970-01-01T00:00:00Z` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Instant.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.Instant">[5]</abbr></a>. The `Z` stands for UTC, the world's reference time.
- **`ZoneId`** — a place's time-zone rules, with names like `Europe/Paris` or `America/New_York`. These names come from the IANA Time Zone Database <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/ZoneId.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.ZoneId">[6]</abbr></a>.
- **`ZonedDateTime`** — a local date-time, plus the zone that pins it to one instant. It also stores the **offset**: how far that place's clock is from UTC at that moment, such as `-04:00`.

```java run
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        ZoneId newYork = ZoneId.of("America/New_York");
        ZoneId tokyo = ZoneId.of("Asia/Tokyo");

        ZonedDateTime call = ZonedDateTime.of(LocalDateTime.of(2024, 6, 3, 9, 0), newYork);
        println(call);
        println(call.withZoneSameInstant(tokyo));
        println(call.withZoneSameLocal(tokyo));
        println(call.toInstant());
    }
}
```

**Output:**
```
2024-06-03T09:00-04:00[America/New_York]
2024-06-03T22:00+09:00[Asia/Tokyo]
2024-06-03T09:00+09:00[Asia/Tokyo]
2024-06-03T13:00:00Z
```

**Analysis.** A 09:00 call in New York happens at 22:00 in Tokyo: `withZoneSameInstant` keeps the moment and changes the clock reading. `withZoneSameLocal` does the opposite. It keeps the 09:00 and moves the moment — which makes it a different call altogether. Finally, `toInstant()` drops the place and gives you the moment in UTC, 13:00.

An `Instant` is the form you should store and send between systems. Convert it to a zone only when you show it to a person:

```java run
import java.time.Instant;
import java.time.ZoneId;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println(Instant.ofEpochSecond(0));
        println(Instant.ofEpochSecond(1_700_000_000L));

        Instant launch = Instant.parse("2024-06-03T13:00:00Z");
        println(launch.getEpochSecond());
        println(launch.plusSeconds(90));
        println(launch.atZone(ZoneId.of("Europe/Paris")));
        println(launch.atZone(ZoneId.of("Asia/Kolkata")));
    }
}
```

**Output:**
```
1970-01-01T00:00:00Z
2023-11-14T22:13:20Z
1717419600
2024-06-03T13:01:30Z
2024-06-03T15:00+02:00[Europe/Paris]
2024-06-03T18:30+05:30[Asia/Kolkata]
```

One instant, three clock readings. Notice that offsets aren't always whole hours: India is 5 hours 30 minutes ahead of UTC.

**The idea.**
*The mechanics.* A `ZonedDateTime` holds three things: the local date-time, the offset and the zone. Its `equals` compares all three <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/chrono/ChronoZonedDateTime.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.chrono.ChronoZonedDateTime.equals and isEqual">[8]</abbr></a>, while its `isEqual` compares only the instant.

*Watch out: `equals` to ask "same moment?"* Take two objects for the same call, one per city. They describe the same moment, yet they aren't `equals`:

```java run
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        ZonedDateTime inNewYork = ZonedDateTime.of(
                LocalDateTime.of(2024, 6, 3, 9, 0), ZoneId.of("America/New_York"));
        ZonedDateTime inTokyo = inNewYork.withZoneSameInstant(ZoneId.of("Asia/Tokyo"));

        println("equals:  " + inNewYork.equals(inTokyo));
        println("isEqual: " + inNewYork.isEqual(inTokyo));
    }
}
```

**Output:**
```
equals:  false
isEqual: true
```

That's the [equals contract](/synapse/programming-languages/java/core-libraries/equals-and-hashcode) at work. `equals` answers "same value?", and a New York reading and a Tokyo reading are different values. To ask "same moment?", use `isEqual`, or compare the two `toInstant()` results.

*Concrete bite: a zone name must be exact.* `ZoneId.of` looks the name up, and even a near miss fails at run time <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/ZoneId.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.ZoneId.of">[6]</abbr></a>:

```java run
import java.time.ZoneId;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println(ZoneId.of("America/NewYork"));
    }
}
```

**Output** *(a thrown exception):*
```
Exception in thread "main" java.time.zone.ZoneRulesException: Unknown time-zone ID: America/NewYork
```

The correct ID has an underscore: `America/New_York`. Steer clear of three-letter abbreviations such as `PST`, too. They're ambiguous, and `ZoneId.of` accepts them only through a separate compatibility map <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/ZoneId.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.ZoneId.SHORT_IDS">[6]</abbr></a>.

**The older classes.** Code written before Java 8 uses `java.util.Date` and `java.util.Calendar`. JEP 150 doesn't mince words, calling them "poor, mutable" <a href="https://openjdk.org/jeps/150" target="_blank" rel="noopener noreferrer"><abbr title="JEP 150: Date & Time API, Motivation">[1]</abbr></a>:

- despite its name, a `Date` holds a moment (counted in milliseconds from the epoch), not a date, and its `setTime` changes it in place;
- `Calendar` counts months from 0 <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Calendar.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.util.Calendar.MONTH">[11]</abbr></a>.

When you run into them, convert at the boundary:

```java run
import java.time.Instant;
import java.util.Calendar;
import java.util.Date;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println("Calendar.JANUARY  = " + Calendar.JANUARY);
        println("Calendar.DECEMBER = " + Calendar.DECEMBER);

        Date legacy = new Date(0);                 // milliseconds since 1970-01-01T00:00:00Z
        legacy.setTime(86_400_000L);               // a Date can be changed in place
        Instant modern = legacy.toInstant();       // old to new
        println(modern);
        println(Date.from(modern).getTime());   // new to old
    }
}
```

**Output:**
```
Calendar.JANUARY  = 0
Calendar.DECEMBER = 11
1970-01-02T00:00:00Z
86400000
```

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Store and compare moments as `Instant`. Attach a `ZoneId` only to show a moment to a person, or to do calendar arithmetic in their place. A `LocalDateTime` becomes a moment only once you say *where*.

The cost is a conversion at each edge of the program. The payoff is that two servers in different countries agree on what happened when.

</div>

---

## 5. Daylight saving time: gaps and overlaps

In many zones, the offset changes twice a year. In New York in 2024, the clocks jumped from 02:00 to 03:00 on 10 March, and fell back from 02:00 to 01:00 on 3 November. That creates two kinds of local time that don't map to exactly one instant:

- a **gap**: a local time that never happened, such as 02:30 on 10 March;
- an **overlap**: a local time that happened twice, such as 01:30 on 3 November.

`ZonedDateTime` resolves both cases without throwing <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/ZonedDateTime.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.ZonedDateTime, class description">[7]</abbr></a>:

```java run
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        ZoneId newYork = ZoneId.of("America/New_York");

        // 10 March 2024: at 02:00 the clocks jump to 03:00
        ZonedDateTime gap = ZonedDateTime.of(LocalDateTime.of(2024, 3, 10, 2, 30), newYork);
        println("gap:     " + gap);

        // 3 November 2024: at 02:00 the clocks go back to 01:00
        ZonedDateTime overlap = ZonedDateTime.of(LocalDateTime.of(2024, 11, 3, 1, 30), newYork);
        println("overlap: " + overlap);
        println("later:   " + overlap.withLaterOffsetAtOverlap());
    }
}
```

**Output:**
```
gap:     2024-03-10T03:30-04:00[America/New_York]
overlap: 2024-11-03T01:30-04:00[America/New_York]
later:   2024-11-03T01:30-05:00[America/New_York]
```

**Analysis.** In the gap, 02:30 moved **forward by the length of the gap**, landing on 03:30. In the overlap, 01:30 took the **earlier** offset, `-04:00` (summer time). If you want the second 01:30, `withLaterOffsetAtOverlap()` picks it: `-05:00`, one hour later in real time.

**The idea.**
*The mechanics.* `ZonedDateTime` has two kinds of addition <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/ZonedDateTime.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.ZonedDateTime.plusDays and plusHours">[7]</abbr></a>:

- `plusDays`, `plusMonths` and `plusYears` work on the **local** time-line. They change the calendar, keep the clock reading, and then look up the offset again.
- `plusHours`, `plusMinutes` and `plusSeconds` work on the **instant** time-line. They add exact elapsed time.

*Concrete bite.* Picture an alarm set for 09:00 on 9 March. "Tomorrow" and "24 hours later" give different answers, because 10 March is only 23 hours long:

```java run
import java.time.Duration;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        ZonedDateTime alarm = ZonedDateTime.of(
                LocalDateTime.of(2024, 3, 9, 9, 0), ZoneId.of("America/New_York"));

        ZonedDateTime nextDay = alarm.plusDays(1);
        ZonedDateTime plus24h = alarm.plusHours(24);
        println("plusDays(1):   " + nextDay);
        println("plusHours(24): " + plus24h);
        println("elapsed:       " + Duration.between(alarm, nextDay));
    }
}
```

**Output:**
```
plusDays(1):   2024-03-10T09:00-04:00[America/New_York]
plusHours(24): 2024-03-10T10:00-04:00[America/New_York]
elapsed:       PT23H
```

The amount types split the same way. Adding `Period.ofDays(1)` gives 09:00, just like `plusDays`. Adding `Duration.ofDays(1)` gives 10:00, because a `Duration` day is always exactly 24 hours <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Period.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.Period, class description">[3]</abbr></a>.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** "Same time tomorrow" means `plusDays(1)` or a `Period`. "Exactly 24 hours from now" means `plusHours(24)` or a `Duration`. Be explicit about which one you mean, because they differ on two days a year.

The cost is making that choice on every addition. The payoff is a reminder that fires at 09:00, and a timeout that lasts 24 hours — even on the days the clocks change.

</div>

---

## 6. Formatting and parsing

`toString()` always gives you ISO-8601, and `LocalDate.parse` reads ISO-8601 back. For any other layout, you need a **`DateTimeFormatter`**, which turns a date into text (formatting) and text into a date (parsing). You build one from a **pattern**: a string of letters that each stand for a field <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/DateTimeFormatter.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.format.DateTimeFormatter, Patterns for Formatting and Parsing">[9]</abbr></a>.

| Letter | Field | Example |
|---|---|---|
| `yyyy` or `uuuu` | year | `2024` |
| `MM` / `MMM` / `MMMM` | month: number, short name, full name | `03` / `Mar` / `March` |
| `dd` / `d` | day of month, with or without a leading zero | `05` / `5` |
| `EEEE` | day of week | `Tuesday` |
| `HH` | hour, 0–23 | `14` |
| `hh` / `h` | hour on a 12-hour clock, 1–12 | `02` / `2` |
| `mm` | **minute** | `07` |
| `a` | AM or PM | `PM` |

Watch the case: `MM` is the month, but `mm` is the minute.

```java run
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.Locale;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        LocalDateTime t = LocalDateTime.of(2024, 3, 5, 14, 7);

        DateTimeFormatter numeric = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm");
        println(t.format(numeric));

        DateTimeFormatter words = DateTimeFormatter.ofPattern("EEEE, d MMMM yyyy, h:mm a", Locale.US);
        println(t.format(words));

        DateTimeFormatter dayFirst = DateTimeFormatter.ofPattern("dd/MM/yyyy");
        LocalDate parsed = LocalDate.parse("05/03/2024", dayFirst);
        println(parsed + " is a " + parsed.getDayOfWeek());
    }
}
```

**Output:**
```
05/03/2024 14:07
Tuesday, 5 March 2024, 2:07 PM
2024-03-05 is a TUESDAY
```

**Analysis.** One formatter handles both formatting and parsing. The second formatter also takes a **`Locale`**, `Locale.US`, which fixes the language of `Tuesday`, `March` and `PM`. Without one, a formatter falls back on the machine's default locale <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/DateTimeFormatter.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, DateTimeFormatter.ofPattern(String)">[9]</abbr></a>, and month names change from machine to machine. Since a formatter is immutable, you can safely share one instance.

**The idea.**
*The mechanics.* The formatter reads each letter as a field, without checking whether the combination makes sense. It has no way of knowing you meant the month when you wrote the minute.

*Concrete bite: three wrong letters, no error.* Every line below compiles and runs, yet two of them print a wrong date without any warning:

```java run
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.Locale;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        LocalDateTime t = LocalDateTime.of(2024, 3, 5, 14, 7);
        println("meant dd/MM/yyyy HH:mm, wrote dd/mm/yyyy hh:MM -> "
                + t.format(DateTimeFormatter.ofPattern("dd/mm/yyyy hh:MM")));

        LocalDate newYearsWeek = LocalDate.of(2024, 12, 30);
        println("yyyy -> " + newYearsWeek.format(DateTimeFormatter.ofPattern("yyyy-MM-dd", Locale.US)));
        println("YYYY -> " + newYearsWeek.format(DateTimeFormatter.ofPattern("YYYY-MM-dd", Locale.US)));
    }
}
```

**Output:**
```
meant dd/MM/yyyy HH:mm, wrote dd/mm/yyyy hh:MM -> 05/07/2024 02:03
yyyy -> 2024-12-30
YYYY -> 2025-12-30
```

- `mm` printed the minute, `07`, where the month belonged, while `MM` printed the month, `03`, where the minute belonged.
- `hh` printed `02`: that's 14:07 on a 12-hour clock, with no `a` to say PM.
- `YYYY` is the **week-based year** <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/DateTimeFormatter.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, DateTimeFormatter pattern letter Y">[9]</abbr></a>. The week containing 30 December 2024 counts as week 1 of 2025, so the date printed a year late. The bug shows up only in the few days around New Year, which is exactly why it tends to survive testing.

*Watch out: parsing text that isn't ISO.* Without a formatter, `LocalDate.parse` accepts only ISO-8601:

```java run
import java.time.LocalDate;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        println(LocalDate.parse("2024-03-15"));
        println(LocalDate.parse("15/03/2024"));
    }
}
```

**Output** *(prints `2024-03-15`, then a thrown exception):*
```
2024-03-15
Exception in thread "main" java.time.format.DateTimeParseException: Text '15/03/2024' could not be parsed at index 0
```

"At index 0" is the position where the text stopped matching — here, the very first character. The fix is to pass a formatter with a matching pattern, as in the first example of this section.

**Invalid dates in text.** A formatter's default **resolver style** is `SMART`. When a day-of-month is too large for its month, `SMART` moves the day back to the month's last valid day <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/ResolverStyle.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.format.ResolverStyle.SMART">[10]</abbr></a>. `STRICT`, by contrast, rejects it:

```java run
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.ResolverStyle;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        DateTimeFormatter smart = DateTimeFormatter.ofPattern("dd/MM/uuuu");
        println("smart:  " + LocalDate.parse("31/02/2024", smart));

        DateTimeFormatter strict = smart.withResolverStyle(ResolverStyle.STRICT);
        println("strict: " + LocalDate.parse("31/02/2024", strict));
    }
}
```

**Output** *(prints the `smart` line, then a thrown exception):*
```
smart:  2024-02-29
Exception in thread "main" java.time.format.DateTimeParseException: Text '31/02/2024' could not be parsed: Invalid date 'FEBRUARY 31'
```

A user typed 31 February, and `SMART` quietly turned it into 29 February. For input that comes from people, use `STRICT` — and pair it with `uuuu` rather than `yyyy`. Under `STRICT`, `yyyy` means the year *of an era*, so without an era field in the pattern, every parse fails with `Unable to obtain LocalDate`.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Earned rule.** Use ISO-8601 (`toString` and `parse`) for anything a program reads. Use a pattern only for text that a person reads or types, and when you do, use:

- `MM` for months and `HH` for 24-hour time;
- `uuuu` or `yyyy`, never `YYYY`;
- an explicit `Locale`;
- `STRICT` for input.

The cost is five small decisions per pattern. The payoff is dates that are still right on 30 December, and a typo that fails loudly instead of storing a wrong date.

</div>

---

## 7. Mental-model summary

| Principle | Consequence |
|---|---|
| `LocalDate`, `LocalTime` and `LocalDateTime` hold no zone | They describe a calendar or a clock, not a moment |
| `java.time` objects are immutable | `d.plusDays(1);` alone does nothing; assign the result |
| `plusMonths` clamps to the month's last valid day | Jan 31 + 1 month = Feb 29 (2024); stepping month by month drifts |
| `ChronoUnit.X.between` counts complete units; the end date is excluded | 74 days is 10 weeks; swap the arguments for a negative count |
| `Period` = years, months, days; `Duration` = exact seconds | `Period.getDays()` is the leftover days, not the total; `Duration` between dates throws |
| `Instant` is a moment in UTC; `ZonedDateTime` is a moment seen from a zone | Store `Instant`; attach a `ZoneId` to show it to a person |
| `ZonedDateTime.equals` compares the local time, offset and zone | Same moment in two zones: `equals` is false, `isEqual` is true |
| A gap moves forward by the gap's length; an overlap takes the earlier offset | 02:30 on a spring-forward day becomes 03:30 |
| `plusDays` keeps the clock reading; `plusHours` adds elapsed time | Across a DST change, one day ≠ 24 hours |
| Pattern letters are case-sensitive and never cross-checked | `mm` is minutes, `hh` is 12-hour, `YYYY` is the week-based year |
| The default resolver is `SMART` | `31/02/2024` parses as 29 February unless you use `STRICT` |

## 8. Gotcha checklist

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

| Symptom | Likely cause | Fix |
|---|---|---|
| A date "didn't change" after `plusDays` | the returned date was thrown away | `d = d.plusDays(1);` |
| `DateTimeException: Invalid date 'February 29' as '2023' is not a leap year` | `LocalDate.of` got a day that does not exist | check the input; `plusMonths`/`plusYears` clamp instead |
| A monthly date stuck on the 28th or 29th | each date was stepped from the previous one | compute `start.plusMonths(n)` from a fixed start |
| `Period.getDays()` is far too small | it returns the days left after whole months | `ChronoUnit.DAYS.between(a, b)` for a total |
| `UnsupportedTemporalTypeException: Unsupported unit: Seconds` | a `Duration` used with a `LocalDate` | use `Period` or `ChronoUnit.DAYS` for dates |
| `ZoneRulesException: Unknown time-zone ID` | a misspelled zone name, or an abbreviation such as `PST` | use the IANA name, such as `America/New_York` |
| Two times for the same moment are not `equals` | `ZonedDateTime.equals` compares zones too | `isEqual`, or compare `toInstant()` |
| An event is an hour off twice a year | `plusHours(24)` where "same time tomorrow" was meant, or the reverse | `plusDays`/`Period` for clock time; `plusHours`/`Duration` for elapsed time |
| A time that does not exist on the clock came out one hour later | a daylight saving gap | expected; check the rule of your zone if it matters |
| Minutes appear where the month should be | `mm` in the pattern | `MM` for the month, `mm` for the minute |
| The year is wrong only in the days around New Year | `YYYY`, the week-based year | `yyyy` or `uuuu` |
| `DateTimeParseException: … could not be parsed at index 0` | non-ISO text with no formatter, or the wrong pattern | pass a `DateTimeFormatter` whose pattern matches the text |
| `31/02/2024` parsed without error as 29 February | the default `SMART` resolver | `.withResolverStyle(ResolverStyle.STRICT)` with `uuuu` |
| Month or day names differ between machines | the formatter uses the default locale | pass a `Locale` to `ofPattern` |

</div>

---

## ✅ Check yourself

One check per objective. Answer before you open anything.

```quiz
{"prompt": "What does LocalDate.of(2023, 1, 31).plusMonths(1) return?", "options": ["2023-03-03", "It throws a DateTimeException", "2023-02-28"], "answer": "2023-02-28"}
```

```quiz
{"prompt": "A reminder must fire at 09:00 local time every day, including on the days the clocks change. What do you add to the ZonedDateTime each time?", "options": ["Duration.ofHours(24)", "Period.ofDays(1)", "Either: a day is 24 hours"], "answer": "Period.ofDays(1)"}
```

```quiz
{"prompt": "In America/New_York, the clocks jumped from 02:00 to 03:00 on 10 March 2024. What does ZonedDateTime.of(LocalDateTime.of(2024, 3, 10, 2, 15), ZoneId.of(\"America/New_York\")) give?", "options": ["2024-03-10T02:15-05:00", "It throws a DateTimeException", "2024-03-10T03:15-04:00"], "answer": "2024-03-10T03:15-04:00"}
```

```quiz
{"prompt": "What does LocalDateTime.of(2024, 3, 5, 14, 7) print with the pattern \"dd/mm/yyyy\"?", "options": ["05/03/2024", "05/07/2024", "05/14/2024"], "answer": "05/07/2024"}
```

After `LocalDate d = LocalDate.of(2024, 3, 15); d.plusDays(1);`, what does `System.out.println(d)` print, and why?

<details>
<summary>Show the answer</summary>

It prints `2024-03-15`. A `LocalDate` is immutable <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/LocalDate.html" target="_blank" rel="noopener noreferrer"><abbr title="Java SE 25 API, java.time.LocalDate">[2]</abbr></a>:

- `plusDays(1)` built a new date, `2024-03-16`, and returned it;
- nothing stored the result, so it was discarded, and `d` still refers to the original date.

To keep the new date, write `d = d.plusDays(1);`.

</details>

---

## 📚 Sources

1. JEP 150: Date & Time API (JDK 8; "The existing Java date and time classes are poor, mutable, and have unpredictable performance") — <a href="https://openjdk.org/jeps/150" target="_blank" rel="noopener noreferrer">https://openjdk.org/jeps/150</a>
2. `java.time.LocalDate`, Java SE 25 API (immutable and thread-safe; `of` throws `DateTimeException`; `plusMonths` adjusts "the day-of-month to the last valid day") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/LocalDate.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/LocalDate.html</a>
3. `java.time.Period`, Java SE 25 API (date-based amount; `between` removes complete months, then counts days; a `Period` day keeps the local time across daylight saving) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Period.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Period.html</a>
4. `java.time.Duration`, Java SE 25 API (time-based amount in seconds and nanoseconds; `between` requires the `SECONDS` unit) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Duration.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Duration.html</a>
5. `java.time.Instant`, Java SE 25 API (a point on the time-line, epoch `1970-01-01T00:00:00Z`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Instant.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Instant.html</a>
6. `java.time.ZoneId`, Java SE 25 API (region IDs from the IANA TZDB; `ZoneRulesException` for an unknown ID; `SHORT_IDS`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/ZoneId.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/ZoneId.html</a>
7. `java.time.ZonedDateTime`, Java SE 25 API (gaps shift forward by the gap's length; overlaps keep the previous or earlier offset; `plusDays` on the local time-line, `plusHours` on the instant time-line) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/ZonedDateTime.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/ZonedDateTime.html</a>
8. `java.time.chrono.ChronoZonedDateTime`, Java SE 25 API (`isEqual` compares the instant; `equals` compares "the offset date-time and the zone") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/chrono/ChronoZonedDateTime.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/chrono/ChronoZonedDateTime.html</a>
9. `java.time.format.DateTimeFormatter`, Java SE 25 API (pattern letters; `ofPattern(String)` uses the default locale; `SMART` is the default resolver style) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/DateTimeFormatter.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/DateTimeFormatter.html</a>
10. `java.time.format.ResolverStyle`, Java SE 25 API (`SMART` converts a day-of-month past the month's end to its last valid day; `STRICT` rejects it) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/ResolverStyle.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/ResolverStyle.html</a>
11. `java.util.Calendar`, Java SE 25 API ("The first month of the year in the Gregorian and Julian calendars is `JANUARY` which is 0") — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Calendar.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Calendar.html</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.** Take the [Section 5](#5-daylight-saving-time-gaps-and-overlaps) alarm program, and change the start to 09:00 on **2 November** 2024 — the day before the clocks fall back. Before you run it, predict all three lines: `plusDays(1)`, `plusHours(24)`, and the elapsed `Duration`.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. The alarm on the day before the clocks fall back**

`plusDays(1)` gives 09:00, `plusHours(24)` gives 08:00, and the elapsed time is `PT25H`. 3 November is 25 hours long, because 01:00 to 02:00 happens twice. `plusDays` keeps the clock reading at 09:00, so 25 real hours pass. `plusHours(24)` adds exactly 24 real hours, which ends one hour before 09:00:

```java run
import java.time.Duration;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;

import static java.lang.IO.println;

public class Main {
    public static void main(String[] args) {
        ZonedDateTime alarm = ZonedDateTime.of(
                LocalDateTime.of(2024, 11, 2, 9, 0), ZoneId.of("America/New_York"));
        ZonedDateTime nextDay = alarm.plusDays(1);
        ZonedDateTime plus24h = alarm.plusHours(24);
        println("plusDays(1):   " + nextDay);
        println("plusHours(24): " + plus24h);
        println("elapsed:       " + Duration.between(alarm, nextDay));
    }
}
```

**Output:**
```
plusDays(1):   2024-11-03T09:00-05:00[America/New_York]
plusHours(24): 2024-11-03T08:00-05:00[America/New_York]
elapsed:       PT25H
```

If you predicted 09:00, 08:00 and `PT25H`, you've got the lesson's hardest idea. **A day on the calendar and 24 hours on a stopwatch are different amounts, and `java.time` makes you say which one you mean.**

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
