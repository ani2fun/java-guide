---
title: "Why Does Splitting $115 Three Ways Lose a Cent? Integer Division, Remainders and Rounding for Money"
summary: "A story-driven deep dive into money arithmetic with whole cents in a long. Why dividing too early cost a worker $19.97; why integer division gives you two numbers, and why the remainder can never reach the divisor; how to hand out leftover cents to the first or the last people without an off-by-one; a check line that makes a program prove its own split; and what changes for negative amounts and banker's rounding, including Math.floorDiv and a HALF_EVEN division in plain longs."
essential: false
prereqs: []
---

# Why Does Splitting $115 Three Ways Lose a Cent? Integer Division, Remainders and Rounding for Money

Three friends finish dinner. The bill is $100.00, and they add a 15% tip. The app splits the $115.00 three ways: $38.33 each. Everyone taps Pay, and the restaurant receives $114.99.

Nobody notices one cent. But the app runs this code a million times a day, and every one of those cents is real money that belongs to somebody. Worse, nothing on the screen says that anything went wrong: each share looks right on its own. The missing cent appears only when you multiply it back out.

This deep dive is about the arithmetic underneath:

- what `/` and `%` hand you
- how to deal out what's left over, like cards at a table
- how to make a program **prove** that its parts add back up to the whole

This deep dive builds on [Numbers and arithmetic](/synapse/programming-languages/java/first-steps/numbers-and-arithmetic) and [Loops](/synapse/programming-languages/java/control-flow/loops). It also builds on Strategy A of [the floating-point and money deep dive](/synapse/programming-languages/java/deep-dives/floating-point-and-money), where money became whole cents in a `long` and you first saw a bill split.

**You'll be able to:** order a calculation so no fraction is lost before the end; round a division half up with integers alone; split any total into parts that sum exactly, and explain why nobody ever needs two extra cents; pick the first *k* or the last *k* of *n* positions, counting from 1 or from 0, without an off-by-one; write a check line that proves a split; and handle negative amounts and banker's rounding in `long` arithmetic, or know when to hand the job to `BigDecimal`.

## Contents

1. [Divide last: the payroll that lost $19.97](#chapter-1-divide-last-the-payroll-that-lost-1997)
2. [Integer division gives you two numbers](#chapter-2-integer-division-gives-you-two-numbers)
3. [Who pays the extra cent?](#chapter-3-who-pays-the-extra-cent)
4. [The last *k*: a payment plan](#chapter-4-the-last-k-a-payment-plan)
5. [Negative amounts and banker's rounding](#chapter-5-negative-amounts-and-bankers-rounding)
6. [In production, and the traps](#chapter-6-in-production-and-the-traps)
7. [Check yourself](#-check-yourself)

---

## Chapter 1: Divide Last: the Payroll That Lost $19.97

### Integer division rounds toward zero

When both sides of `/` are integers, Java keeps the whole part and throws the fraction away: "integer division rounds toward 0" <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.17.2" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.17.2 Division Operator /">[1]</abbr></a>. So `7 / 2` is `3`, and `-7 / 2` is `-3`. That's fine as long as you choose *when* the fraction disappears. If you divide too early, every step after it works on a number that's already wrong.

A worker did three shifts and is paid $25.50 an hour. The minutes are `int`s, and the rate is a `long` in cents:

```java run
import static java.lang.IO.println;

class Main {
    public static void main(String[] args) {
        int[] shiftMinutes = {480, 495, 512};                              // three shifts, in minutes
        long rateCents = 2_550;                                             // $25.50 an hour, as whole cents

        int totalMinutes = 0;
        for (int i = 0; i < shiftMinutes.length; i++) {
            totalMinutes += shiftMinutes[i];
        }
        println("total minutes:      " + totalMinutes);

        long payDivideFirst = totalMinutes / 60 * rateCents;               // 1487 / 60 = 24 whole hours: 47 minutes lost
        println("pay, divide first:  " + payDivideFirst + " cents");

        long payDivideLast = totalMinutes * rateCents / 60;                // int * long runs in long; divide last
        println("pay, divide last:   " + payDivideLast + " cents");

        long payRounded = (totalMinutes * rateCents + 60 / 2) / 60;        // add half the divisor, then divide
        println("pay, rounded:       " + payRounded + " cents");
    }
}
```

**Output:**
```
total minutes:      1487
pay, divide first:  61200 cents
pay, divide last:   63197 cents
pay, rounded:       63198 cents
```

**Dividing first cost the worker $19.97.** `1487 / 60` is 24 whole hours, so the leftover 47 minutes vanish before the multiply ever sees them. Those 47 minutes are worth 47 × 2,550 / 60 = 1,997.5 cents.

The two results, 61,200 and 63,197, are 1,997 cents apart. The missing half cent is there too: the true pay is 63,197.5, and the last division cut its half off. Multiplying first keeps the fraction alive until the very last step.

Think of a baker cutting a cake for a party. Suppose they cut it into slices before the guests arrive, then find out how many came. The crumbs from the first cut are gone for good. Cut once, at the end, when you know everything.

### Rounding half up with integers alone

The last line is the **half-up trick**: multiply first, add half the divisor, then divide. Here the divisor is 60, so you add 30. That pushes anything of .5 or more over the next whole number, and leaves anything less than .5 below it.

The true pay is 63,197.5 cents, so it rounds up to 63,198. In general, for a non-negative `a` and a positive `b`:

```text
a / b rounded half up  =  (a + b / 2) / b
```

### The type of the multiply matters

`totalMinutes * rateCents` is an `int` times a `long`, so Java promotes the multiply to `long` before it runs. If `rateCents` had been an `int`, the multiply would have run in 32 bits.

With these numbers, the result, 3,791,850, would still fit. With a year of minutes and a higher rate, it wouldn't. The multiply would wrap to a wrong number, often a negative one, before you divided anything.

So multiplying first buys precision, and the price is bigger intermediate values. That's why money code multiplies with `Math.multiplyExact`: it throws on overflow instead of wrapping <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html" target="_blank" rel="noopener noreferrer"><abbr title="java.lang.Math, Java SE 25 API: multiplyExact, addExact, divideExact, floorDiv, absExact, round">[3]</abbr></a>. [The byte overflow deep dive](/synapse/programming-languages/java/deep-dives/byte-overflow-and-twos-complement) shows what that wrap looks like in the bits.

---

## Chapter 2: Integer Division Gives You Two Numbers

### A natural first attempt

Here's the restaurant's split, written the obvious way. Every multiply and add is checked for overflow, and the tip rounds half up with the trick from Chapter 1:

```java run
// ⚠️ ANTI-PATTERN — every share is total / people, so the remainder is silently dropped.  Do not copy it.
import static java.lang.IO.println;

class BillSplit {
    static long shareOf(long billCents, long tipPercent, long people) {
        long tip = Math.addExact(Math.multiplyExact(billCents, tipPercent), 100 / 2) / 100;  // tip, rounded half up
        long total = Math.addExact(billCents, tip);
        long share = Math.divideExact(total, people);                     // "exact" means no overflow: it still truncates
        println("tip " + tip + ", total " + total + ", each of " + people + " pays " + share);
        return share;
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        long share = BillSplit.shareOf(10_000, 15, 3);                    // $100.00 bill, 15% tip, 3 people
        BillSplit.shareOf(10_000, 10, 4);
        BillSplit.shareOf(999, 15, 1);                                    // the true tip is 149.85 cents
        println("3 shares of " + share + " pay " + 3 * share + ": one cent short of the 11500 total");
    }
}
```

**Output:**
```
tip 1500, total 11500, each of 3 pays 3833
tip 1000, total 11000, each of 4 pays 2750
tip 150, total 1149, each of 1 pays 1149
3 shares of 3833 pay 11499: one cent short of the 11500 total
```

A lot of this is right. The tip rounds half up: for the $9.99 bill, the true tip is 149.85 cents, and it becomes 150. But `shareOf` never notices the lost cent. Only the driver's last line shows it, because that line does the multiplication the method never does.

`Math.divideExact` doesn't help either. In `Math`, "exact" means *no overflow*. It truncates exactly like `/`, and like `/` it throws when you divide by zero. The only other time it throws is for `Long.MIN_VALUE / -1`, whose true answer doesn't fit in a `long` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html" target="_blank" rel="noopener noreferrer"><abbr title="java.lang.Math, Java SE 25 API: multiplyExact, addExact, divideExact, floorDiv, absExact, round">[3]</abbr></a>.

### Quotient and remainder

For any non-negative total and any positive number of people:

```text
total = base × people + extra,    where 0 ≤ extra < people

base  = total / people     (the quotient)
extra = total % people     (the remainder)
```

`/` on its own gives only `base`, and `base × people` comes up short by exactly `extra` cents. That's the missing cent. Java defines the remainder operator `%` so that this equation always holds <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.17.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.17.3 Remainder Operator %">[2]</abbr></a>. So `/` and `%` are the two halves of one division, and money code needs both.

**Think of dealing cards.** Deal 11,500 cards to 3 players, one round at a time, so that each round gives every player one card. After 3,833 rounds, one card is left: not enough for another full round. So the first player takes it.

<svg width="100%" style="max-width:100%;height:auto" viewBox="0 0 680 250" xmlns="http://www.w3.org/2000/svg" role="img" font-family="-apple-system, 'Segoe UI', Helvetica, Arial, sans-serif">
<title>Splitting 11,500 cents among 3 people</title>
<desc>Each of the three people gets a base share of 3,833 cents. One cent is left over, and it goes to person 1, who pays 3,834. The shares add up to 3,834 plus 3,833 plus 3,833, which is 11,500.</desc>
<rect x="0" y="0" width="680" height="250" rx="10" fill="#ffffff"/>
<text x="40" y="34" font-size="14" font-weight="500" fill="#2C2C2A">11,500 cents among 3 people: base = 11,500 / 3 = 3,833, extra = 11,500 % 3 = 1</text>
<text x="40" y="78" font-size="13" fill="#2C2C2A">person 1</text>
<rect x="120" y="58" width="380" height="32" rx="4" fill="#F1EFE8" stroke="#5F5E5A" stroke-width="1"/>
<text x="310" y="79" font-size="13" fill="#2C2C2A" text-anchor="middle" font-family="ui-monospace, Menlo, Consolas, monospace">base 3,833</text>
<rect x="506" y="58" width="56" height="32" rx="4" fill="#E1F5EE" stroke="#0F6E56" stroke-width="1"/>
<text x="534" y="79" font-size="13" font-weight="500" fill="#085041" text-anchor="middle" font-family="ui-monospace, Menlo, Consolas, monospace">+1</text>
<text x="640" y="79" font-size="13" fill="#2C2C2A" text-anchor="end" font-family="ui-monospace, Menlo, Consolas, monospace">3,834</text>
<text x="40" y="122" font-size="13" fill="#2C2C2A">person 2</text>
<rect x="120" y="102" width="380" height="32" rx="4" fill="#F1EFE8" stroke="#5F5E5A" stroke-width="1"/>
<text x="310" y="123" font-size="13" fill="#2C2C2A" text-anchor="middle" font-family="ui-monospace, Menlo, Consolas, monospace">base 3,833</text>
<text x="640" y="123" font-size="13" fill="#2C2C2A" text-anchor="end" font-family="ui-monospace, Menlo, Consolas, monospace">3,833</text>
<text x="40" y="166" font-size="13" fill="#2C2C2A">person 3</text>
<rect x="120" y="146" width="380" height="32" rx="4" fill="#F1EFE8" stroke="#5F5E5A" stroke-width="1"/>
<text x="310" y="167" font-size="13" fill="#2C2C2A" text-anchor="middle" font-family="ui-monospace, Menlo, Consolas, monospace">base 3,833</text>
<text x="640" y="167" font-size="13" fill="#2C2C2A" text-anchor="end" font-family="ui-monospace, Menlo, Consolas, monospace">3,833</text>
<line x1="120" y1="196" x2="640" y2="196" stroke="#B4B2A9" stroke-width="1"/>
<text x="40" y="222" font-size="13" fill="#2C2C2A">sum</text>
<text x="640" y="222" font-size="13" font-weight="500" fill="#2C2C2A" text-anchor="end" font-family="ui-monospace, Menlo, Consolas, monospace">3,833 × 3 + 1 = 11,500</text>
</svg>

Nothing is rounded anywhere. Everyone pays `base`, and the `extra` leftover cents are handed out one each. The sum is `base × people + extra`, which is the total by definition.

### Why the remainder is always less than the divisor

Could `extra` ever equal `people`, so that someone would need *two* extra cents? It can't. The remainder is what's left after everyone has received as much as possible. Dealing continues while at least `people` cards remain, because that's enough for one more full round. It stops only when fewer than `people` are left.

Watch the remainder as the total grows, split among 4 people:

| `total` | `total / 4` (`base`) | `total % 4` (`extra`) | check: `base × 4 + extra` |
| --- | --- | --- | --- |
| 8 | 2 | 0 | 8 |
| 9 | 2 | 1 | 9 |
| 10 | 2 | 2 | 10 |
| 11 | 2 | 3 | 11 |
| **12** | **3** | **0** | 12 |
| 13 | 3 | 1 | 13 |

The remainder never reaches 4. At the moment it would, `base` steps up from 2 to 3 and the remainder starts again at 0. It cycles through 0, 1, 2, 3, which is 0 to `people - 1`. So there are always enough people to take one leftover cent each.

That holds for a non-negative total. For a negative one, `%` takes the sign of the left operand <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.17.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.17.3 Remainder Operator %">[2]</abbr></a>. So the remainder runs from `-(people - 1)` to 0: `-11 % 4` is `-3`.

A bill is never negative, but a refund split would be. Chapter 5 deals with it.

---

## Chapter 3: Who Pays the Extra Cent?

### The first *k* people

The first `extra` people pay `base + 1`, and everyone else pays `base`. If the loop numbers people from 1, then "the first `extra` people" are persons 1, 2, …, `extra`. That's every person with `person <= extra`. Those are exactly `extra` numbers, so exactly `extra` people pay one more cent.

Two traces make it concrete. First, the restaurant: 11,500 cents among 3, so `base = 3833` and `extra = 1`.

| `person` | `person <= extra`? | `share` | running `sum` |
| --- | --- | --- | --- |
| 1 | 1 <= 1: yes | 3834 | 3834 |
| 2 | 2 <= 1: no | 3833 | 7667 |
| 3 | 3 <= 1: no | 3833 | 11500 |

Then a case with more leftovers: 11 cents among 4, so `base = 2` and `extra = 3`.

| `person` | `person <= extra`? | `share` | running `sum` |
| --- | --- | --- | --- |
| 1 | 1 <= 3: yes | 3 | 3 |
| 2 | 2 <= 3: yes | 3 | 6 |
| 3 | 3 <= 3: yes | 3 | 9 |
| 4 | 4 <= 3: no | 2 | 11 |

When `extra` is 0, as with 11,000 cents among 4, `person <= 0` is never true for a person numbered from 1, so everyone pays `base`.

The `<=` depends on counting from 1. A loop that counts from 0 numbers the first `extra` people `0` to `extra - 1`, so the condition becomes `person < extra`. That's the form [the floating-point and money deep dive](/synapse/programming-languages/java/deep-dives/floating-point-and-money) used. If you mix the two, and use `<=` in a loop that starts at 0, one person too many pays an extra cent.

Who pays the extra cent is a **business rule**, not arithmetic. "The first people" is one choice. Payment systems also give it to the last person, or to whoever owns the bill. The arithmetic guarantees only that the sum is right.

### The working version, with a check line

```java run
import static java.lang.IO.println;

class BillSplit {
    static String dollars(long cents) {
        return String.format("$%d.%02d", cents / 100, cents % 100);      // 3834 -> "$38.34", for cents >= 0
    }

    static void split(long billCents, long tipPercent, long people) {
        long tip = Math.addExact(Math.multiplyExact(billCents, tipPercent), 100 / 2) / 100;  // half up
        long total = Math.addExact(billCents, tip);

        long base = total / people;                                       // what everyone pays at least
        long extra = total % people;                                      // cents left over: always 0 .. people - 1

        println("tip " + dollars(tip) + ", total " + dollars(total) + ", " + people + " people");
        long sum = 0;                                                     // re-add the shares, so the output proves the split
        for (long person = 1; person <= people; person++) {               // the loop visits everyone
            long share = base;
            if (person <= extra) {                                        // persons 1 .. extra pay one more cent each
                share = share + 1;
            }
            sum = Math.addExact(sum, share);
            println("  person " + person + ": " + dollars(share));
        }
        println("  check: " + dollars(sum) + (sum == total ? " = total" : " != total"));
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        BillSplit.split(10_000, 15, 3);
        BillSplit.split(10_000, 10, 4);
        BillSplit.split(11, 0, 4);                                        // 11 cents among 4: three people pay extra
        try {
            BillSplit.split(Long.MAX_VALUE / 10, 15, 2);                 // the tip's multiply cannot fit in a long
        } catch (ArithmeticException e) {
            println("refused: " + e.getMessage());
        }
    }
}
```

**Output:**
```
tip $15.00, total $115.00, 3 people
  person 1: $38.34
  person 2: $38.33
  person 3: $38.33
  check: $115.00 = total
tip $10.00, total $110.00, 4 people
  person 1: $27.50
  person 2: $27.50
  person 3: $27.50
  person 4: $27.50
  check: $110.00 = total
tip $0.00, total $0.11, 4 people
  person 1: $0.03
  person 2: $0.03
  person 3: $0.03
  person 4: $0.02
  check: $0.11 = total
refused: long overflow
```

**Why re-add `sum` at all,** when you could print `total`? Because the point of the check line is **proof**. The program re-adds the shares and compares them with the total. So the output shows that the split is exact, instead of asking the reader to trust it. If someone later breaks the `if`, the check line prints `!= total` straight away.

(`sum` can't overflow here, since it never exceeds `total`. The `addExact` is a defensive habit.)

The last call shows the other rule of money code: overflow is an error, never a wrap. A bill near `Long.MAX_VALUE / 10` makes the tip's multiply too big for a `long`. `multiplyExact` refuses, instead of producing a negative tip.

---

## Chapter 4: The Last *k*: a Payment Plan

A shop sells items on a payment plan. The rules are the same as for the bill split, with two changes:

- A `months` value below 1 must print `months must be at least 1` instead of dividing.
- When the total doesn't divide evenly, the **last** months each pay one extra cent.

### A first attempt

```java run
// ⚠️ ANTI-PATTERN — one variable, extra, is both the loop bound and the "who pays more" test.  Do not copy it.
import static java.lang.IO.println;

class Installments {
    static String dollars(long cents) {
        return String.format("$%d.%02d", cents / 100, cents % 100);
    }

    static void plan(long priceCents, long feePercent, long months) {
        if (months < 1) {
            println("months must be at least 1");
            return;
        }
        long fee = Math.addExact(Math.multiplyExact(priceCents, feePercent), 100 / 2) / 100;
        long total = Math.addExact(priceCents, fee);
        long base = total / months;
        long extra = total % months;
        long sum = 0;
        for (long month = 1; month <= extra; month++) {                   // runs extra times, not once per month
            long share = base;
            if (month <= extra) {                                         // picks the FIRST months, not the last
                share = share + 1;
            }
            sum = Math.addExact(sum, share);
            println("month " + month + ": " + dollars(share));
        }
        println("check: " + dollars(sum) + (sum == total ? " = total" : " != total"));
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        Installments.plan(20_000, 3, 6);                                  // $200.00 + 3% fee over 6 months
        Installments.plan(999, 0, 4);                                     // $9.99, no fee, over 4 months
        Installments.plan(500, 10, 0);
        println("violation: the loop bound is extra, so most months are never printed");
    }
}
```

**Output:**
```
month 1: $34.34
month 2: $34.34
check: $68.68 != total
month 1: $2.50
month 2: $2.50
month 3: $2.50
check: $7.50 != total
months must be at least 1
violation: the loop bound is extra, so most months are never printed
```

The guard works, and the fee is right: `$34.34` is `base + 1`, so the total was 20,600 cents, exactly 20,000 + 600. And the check line earns its place immediately. Both plans print `!= total`, so the program reports its own bug. The first plan had `base = 3433` and `extra = 2`:

| `month` | loop test `month <= extra` | `if` test `month <= extra` | `share` |
| --- | --- | --- | --- |
| 1 | runs | yes | 3434 |
| 2 | runs | yes | 3434 |
| 3 | stops | | |

Two separate things went wrong:

1. **The loop runs only `extra` times, not once per month.** Its test compares `month` with `extra` instead of `months`. That's why there are 2 lines instead of 6, and 3 instead of 4.
2. **Even with every month printed, the wrong months would pay extra.** `month <= extra` picks months 1 and 2, the *first* ones, but the task asks for the *last* ones.

The two bugs share a root: one variable was doing two jobs. Keep them apart. **The loop counts the months, and the `if` picks the months that pay extra.**

What would have caught this sooner? A full prediction, written down *before* running: "six lines, the last two at $34.34". It makes a two-line output look wrong at a glance. Without a written prediction, almost any output looks plausible.

### Seats in a cinema row

Picking "the last *k*" out of a numbered row is a counting question, not a money question. Picture a cinema row with seats 1 to 6, where the last 2 are reserved. They're seats 5 and 6, not 1 and 2. To find the first reserved seat, count the free ones. 6 − 2 = 4 seats are free, so the reserved block starts right after them, at seat 4 + 1 = 5.

In general, the last *k* of positions 1 to *n* are *n* − *k* + 1, …, *n*. That's exactly *k* numbers. So the test is `position >= n - k + 1`, or equivalently `position > n - k`.

If you count from 0 instead, every position moves down by one, and so does the start of the block. The last *k* of positions 0 to *n* − 1 start at *n* − *k*:

<svg width="100%" style="max-width:100%;height:auto" viewBox="0 0 680 220" xmlns="http://www.w3.org/2000/svg" role="img" font-family="-apple-system, 'Segoe UI', Helvetica, Arial, sans-serif">
<title>The last k of n positions, counting from 1 and from 0</title>
<desc>Six positions with k equal to 2. Counting from 1, positions 5 and 6 are highlighted and the first highlighted one is n minus k plus 1, which is 5. Counting from 0, positions 4 and 5 are highlighted and the first highlighted one is n minus k, which is 4.</desc>
<rect x="0" y="0" width="680" height="220" rx="10" fill="#ffffff"/>
<text x="40" y="32" font-size="14" font-weight="500" fill="#2C2C2A">Counting from 1 (n = 6, k = 2)</text>
<rect x="40" y="46" width="56" height="40" rx="4" fill="#F1EFE8" stroke="#5F5E5A" stroke-width="1"/>
<text x="68" y="71" font-size="14" fill="#2C2C2A" text-anchor="middle" font-family="ui-monospace, Menlo, Consolas, monospace">1</text>
<rect x="104" y="46" width="56" height="40" rx="4" fill="#F1EFE8" stroke="#5F5E5A" stroke-width="1"/>
<text x="132" y="71" font-size="14" fill="#2C2C2A" text-anchor="middle" font-family="ui-monospace, Menlo, Consolas, monospace">2</text>
<rect x="168" y="46" width="56" height="40" rx="4" fill="#F1EFE8" stroke="#5F5E5A" stroke-width="1"/>
<text x="196" y="71" font-size="14" fill="#2C2C2A" text-anchor="middle" font-family="ui-monospace, Menlo, Consolas, monospace">3</text>
<rect x="232" y="46" width="56" height="40" rx="4" fill="#F1EFE8" stroke="#5F5E5A" stroke-width="1"/>
<text x="260" y="71" font-size="14" fill="#2C2C2A" text-anchor="middle" font-family="ui-monospace, Menlo, Consolas, monospace">4</text>
<rect x="296" y="46" width="56" height="40" rx="4" fill="#E1F5EE" stroke="#0F6E56" stroke-width="1"/>
<text x="324" y="71" font-size="14" font-weight="500" fill="#085041" text-anchor="middle" font-family="ui-monospace, Menlo, Consolas, monospace">5</text>
<rect x="360" y="46" width="56" height="40" rx="4" fill="#E1F5EE" stroke="#0F6E56" stroke-width="1"/>
<text x="388" y="71" font-size="14" font-weight="500" fill="#085041" text-anchor="middle" font-family="ui-monospace, Menlo, Consolas, monospace">6</text>
<text x="436" y="64" font-size="12" fill="#5F5E5A">first extra = n − k + 1 = 5</text>
<text x="436" y="82" font-size="12" fill="#5F5E5A" font-family="ui-monospace, Menlo, Consolas, monospace">month &gt;= months - extra + 1</text>
<text x="40" y="128" font-size="14" font-weight="500" fill="#2C2C2A">Counting from 0 (n = 6, k = 2)</text>
<rect x="40" y="142" width="56" height="40" rx="4" fill="#F1EFE8" stroke="#5F5E5A" stroke-width="1"/>
<text x="68" y="167" font-size="14" fill="#2C2C2A" text-anchor="middle" font-family="ui-monospace, Menlo, Consolas, monospace">0</text>
<rect x="104" y="142" width="56" height="40" rx="4" fill="#F1EFE8" stroke="#5F5E5A" stroke-width="1"/>
<text x="132" y="167" font-size="14" fill="#2C2C2A" text-anchor="middle" font-family="ui-monospace, Menlo, Consolas, monospace">1</text>
<rect x="168" y="142" width="56" height="40" rx="4" fill="#F1EFE8" stroke="#5F5E5A" stroke-width="1"/>
<text x="196" y="167" font-size="14" fill="#2C2C2A" text-anchor="middle" font-family="ui-monospace, Menlo, Consolas, monospace">2</text>
<rect x="232" y="142" width="56" height="40" rx="4" fill="#F1EFE8" stroke="#5F5E5A" stroke-width="1"/>
<text x="260" y="167" font-size="14" fill="#2C2C2A" text-anchor="middle" font-family="ui-monospace, Menlo, Consolas, monospace">3</text>
<rect x="296" y="142" width="56" height="40" rx="4" fill="#E1F5EE" stroke="#0F6E56" stroke-width="1"/>
<text x="324" y="167" font-size="14" font-weight="500" fill="#085041" text-anchor="middle" font-family="ui-monospace, Menlo, Consolas, monospace">4</text>
<rect x="360" y="142" width="56" height="40" rx="4" fill="#E1F5EE" stroke="#0F6E56" stroke-width="1"/>
<text x="388" y="167" font-size="14" font-weight="500" fill="#085041" text-anchor="middle" font-family="ui-monospace, Menlo, Consolas, monospace">5</text>
<text x="436" y="160" font-size="12" fill="#5F5E5A">first extra = n − k = 4</text>
<text x="436" y="178" font-size="12" fill="#5F5E5A" font-family="ui-monospace, Menlo, Consolas, monospace">month &gt;= months - extra</text>
</svg>

The highlighted block is the same two seats in both rows. Only the labels moved. Counting from 0 drops the `+ 1`, in the same way that the loop test changes from `<=` to `<`. You know that pair already: `for (i = 1; i <= n; i++)` and `for (i = 0; i < n; i++)`.

Applied to the payment plan, *n* is `months` and *k* is `extra`:

| Plan | `months` | `extra` | first extra month = `months - extra + 1` | months that pay extra |
| --- | --- | --- | --- | --- |
| $200.00 + 3%, 6 months | 6 | 2 | 5 | 5, 6 |
| $9.99, 4 months | 4 | 3 | 2 | 2, 3, 4 |
| any even split | n | 0 | n + 1 | none, since no month reaches n + 1 |

### The working version

```mermaid
flowchart TD
    G{"months < 1?"} -- yes --> M["print 'months must be at least 1'<br/>and return"]
    G -- no --> F["fee = (price × feePercent + 100 / 2) / 100"]
    F --> T["total = price + fee"]
    T --> Q["base = total / months<br/>extra = total % months"]
    Q --> L{"next month?<br/>month = 1 .. months"}
    L -- yes --> P{"month ≥ months − extra + 1?"}
    P -- yes --> S1["share = base + 1"]
    P -- no --> S2["share = base"]
    S1 --> C["sum += share, print it"]
    S2 --> C
    C --> L
    L -- "no, all done" --> K["print the check: sum == total?"]
```

The guard comes first, so nothing below it can ever divide by zero. The loop's question ("next month?") is separate from the `if`'s question ("does this one pay extra?").

```java run
import static java.lang.IO.println;

class Installments {
    static String dollars(long cents) {
        return String.format("$%d.%02d", cents / 100, cents % 100);      // for cents >= 0
    }

    static void plan(long priceCents, long feePercent, long months) {
        if (months < 1) {                                                 // guard first: nothing below may run with 0 months
            println("months must be at least 1");
            return;
        }
        long fee = Math.addExact(Math.multiplyExact(priceCents, feePercent), 100 / 2) / 100;  // half up
        long total = Math.addExact(priceCents, fee);

        long base = total / months;                                       // what every month pays at least
        long extra = total % months;                                      // leftover cents: 0 .. months - 1

        long firstExtraMonth = months - extra + 1;                        // the last `extra` months: firstExtraMonth .. months
        long sum = 0;
        for (long month = 1; month <= months; month++) {                  // the loop visits EVERY month
            long share = base;
            if (month >= firstExtraMonth) {                               // the if picks the months that pay extra
                share = share + 1;
            }
            sum = Math.addExact(sum, share);
            println("month " + month + ": " + dollars(share));
        }
        println("check: " + dollars(sum) + (sum == total ? " = total" : " != total"));
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        Installments.plan(20_000, 3, 6);
        Installments.plan(999, 0, 4);
        Installments.plan(500, 10, 0);
    }
}
```

**Output:**
```
month 1: $34.33
month 2: $34.33
month 3: $34.33
month 4: $34.33
month 5: $34.34
month 6: $34.34
check: $206.00 = total
month 1: $2.49
month 2: $2.50
month 3: $2.50
month 4: $2.50
check: $9.99 = total
months must be at least 1
```

And the 0-based form of the same test, for 5 positions with 2 extra cents:

```java run
import static java.lang.IO.println;

class Main {
    public static void main(String[] args) {
        long months = 5;
        long extra = 2;
        for (long position = 0; position < months; position++) {         // visits 0 .. months - 1
            if (position >= months - extra) {                             // the last `extra` positions start at months - extra
                println("position " + position + " pays extra");
            }
        }
    }
}
```

**Output:**
```
position 3 pays extra
position 4 pays extra
```

Exactly two positions, the last two of 0 to 4.

---

## Chapter 5: Negative Amounts and Banker's Rounding

Everything so far assumed amounts that aren't negative, and half-up rounding. Refunds break the first assumption, and accounting rules often break the second.

### Formatting and rounding break on negatives

`/` truncates toward zero, and the remainder takes the sign of the left operand <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.17.3" target="_blank" rel="noopener noreferrer"><abbr title="The Java Language Specification, Java SE 25, Section 15.17.3 Remainder Operator %">[2]</abbr></a>. But the `dollars` helper and the half-up trick were both written for amounts of zero or more:

```java run
import static java.lang.IO.println;

class Cents {
    static String naive(long cents) {
        return String.format("$%d.%02d", cents / 100, cents % 100);      // assumes cents >= 0
    }

    static String signed(long cents) {
        String sign = cents < 0 ? "-" : "";                               // print the sign yourself...
        long abs = Math.absExact(cents);                                  // ...then format a value that is never negative
        return sign + String.format("$%d.%02d", abs / 100, abs % 100);
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        println("naive(-105):  " + Cents.naive(-105));                    // -105 % 100 is -5
        println("naive(-5):    " + Cents.naive(-5));                      // -5 / 100 is 0: the minus sign is lost
        println("signed(-105): " + Cents.signed(-105));
        println("signed(-5):   " + Cents.signed(-5));

        long refund = -10_505;                                            // a $105.05 refund, in cents
        long raw = refund * 15;                                           // 15% of it, in hundredths of a cent
        println("true value in cents:          " + raw / 100.0);
        println("(raw + 50) / 100:             " + (raw + 50) / 100);     // / truncates toward zero
        println("Math.floorDiv(raw + 50, 100): " + Math.floorDiv(raw + 50, 100));  // floorDiv rounds toward minus infinity
    }
}
```

**Output:**
```
naive(-105):  $-1.-5
naive(-5):    $0.-5
signed(-105): -$1.05
signed(-5):   -$0.05
true value in cents:          -1575.75
(raw + 50) / 100:             -1575
Math.floorDiv(raw + 50, 100): -1576
```

- **Formatting:** `-105 / 100` is `-1` and `-105 % 100` is `-5`, and `%02d` prints `-5` as `-5`. For an amount of `-5`, the dollar part is `0`, which has no sign to print. The fix is to print the sign yourself and format the absolute value. `Math.absExact` throws for `Long.MIN_VALUE`, because that value has no positive partner in a `long` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html" target="_blank" rel="noopener noreferrer"><abbr title="java.lang.Math, Java SE 25 API: multiplyExact, addExact, divideExact, floorDiv, absExact, round">[3]</abbr></a>. `Math.abs` would return it unchanged.
- **Rounding:** the true value is −1,575.75 cents, which rounds to −1,576. The half-up trick adds 50 and divides, and `/` truncates −1,575.25 toward zero, to −1,575. `Math.floorDiv` rounds down, toward minus infinity, so it lands on the correct −1,576.

### What "half up" means for a negative number

For −2.5, there are two reasonable answers, and which one is right is a business decision:

- **Away from zero, giving −3.** That's `RoundingMode.HALF_UP` in `BigDecimal`, and usually what people mean by "half up" <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/RoundingMode.html" target="_blank" rel="noopener noreferrer"><abbr title="java.math.RoundingMode, Java SE 25 API">[4]</abbr></a>.
- **Toward positive infinity, giving −2.** That's `Math.round`, which rounds ties toward positive infinity <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html" target="_blank" rel="noopener noreferrer"><abbr title="java.lang.Math, Java SE 25 API: multiplyExact, addExact, divideExact, floorDiv, absExact, round">[3]</abbr></a>. `RoundingMode` has no mode with exactly this behaviour.

```java run
import java.math.BigDecimal;
import java.math.RoundingMode;

import static java.lang.IO.println;

class Main {
    public static void main(String[] args) {
        String[] values = {"2.4", "2.5", "2.6", "3.5", "-2.5"};
        println("value  HALF_UP  HALF_DOWN  HALF_EVEN  Math.round");
        for (String v : values) {
            BigDecimal d = new BigDecimal(v);                             // built from a String: exact
            println(String.format("%5s  %7s  %9s  %9s  %10d",
                    v,
                    d.setScale(0, RoundingMode.HALF_UP),
                    d.setScale(0, RoundingMode.HALF_DOWN),
                    d.setScale(0, RoundingMode.HALF_EVEN),
                    Math.round(Double.parseDouble(v))));                  // Math.round sends halves toward +infinity
        }
    }
}
```

**Output:**
```
value  HALF_UP  HALF_DOWN  HALF_EVEN  Math.round
  2.4        2          2          2           2
  2.5        3          2          2           3
  2.6        3          3          3           3
  3.5        4          3          4           4
 -2.5       -3         -2         -2          -2
```

Only exact halves differ. `HALF_EVEN`, banker's rounding, sends 2.5 down and 3.5 up, always to the even neighbour. Over many payments, the ties cancel out. [The floating-point and money deep dive](/synapse/programming-languages/java/deep-dives/floating-point-and-money) shows why banks want that.

For negative amounts in `long` arithmetic, pick the rule first, then the tool:

- **Away from zero:** split off the sign, round the absolute value with `(a + b / 2) / b`, then put the sign back.
- **Toward positive infinity:** `Math.floorDiv(a + b / 2, b)` does it in one step, because `floorDiv` rounds down instead of toward zero.

### Banker's rounding with `long`s

`HALF_EVEN` needs both halves of the division again. For a non-negative `a` and a positive `b`, take `q = a / b` and `r = a % b`. The value `a / b` sits `r / b` of the way from `q` to `q + 1`. So compare the distance below, `r`, with the distance above, `b - r`:

```java run
import java.math.BigDecimal;
import java.math.RoundingMode;

import static java.lang.IO.println;

class Rounding {
    // a / b with banker's rounding, for a >= 0 and b > 0, using only long arithmetic
    static long divideHalfEven(long a, long b) {
        long q = a / b;                                                   // the quotient
        long r = a % b;                                                   // the remainder: 0 .. b - 1
        long rest = b - r;                                                // how far it is up to the next multiple of b
        if (r < rest) {
            return q;                                                     // below half: keep q
        }
        if (r > rest) {
            return q + 1;                                                 // above half: round up
        }
        return (q % 2 == 0) ? q : q + 1;                                  // exactly half: whichever of q, q + 1 is even
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        long[][] cases = {{24, 10}, {25, 10}, {26, 10}, {35, 10}, {45, 10}, {7, 2}, {9, 2}};
        for (long[] c : cases) {
            long mine = Rounding.divideHalfEven(c[0], c[1]);
            BigDecimal ref = BigDecimal.valueOf(c[0]).divide(BigDecimal.valueOf(c[1]), 0, RoundingMode.HALF_EVEN);
            println(c[0] + " / " + c[1] + " -> " + mine + "   BigDecimal HALF_EVEN: " + ref);
        }
    }
}
```

**Output:**
```
24 / 10 -> 2   BigDecimal HALF_EVEN: 2
25 / 10 -> 2   BigDecimal HALF_EVEN: 2
26 / 10 -> 3   BigDecimal HALF_EVEN: 3
35 / 10 -> 4   BigDecimal HALF_EVEN: 4
45 / 10 -> 4   BigDecimal HALF_EVEN: 4
7 / 2 -> 4   BigDecimal HALF_EVEN: 4
9 / 2 -> 4   BigDecimal HALF_EVEN: 4
```

Comparing `r` with `b - r` is the same test as comparing `2 × r` with `b`, but it can't overflow. `2 × r` would wrap once `r` passed half of `Long.MAX_VALUE`, while `b - r` never leaves the range.

The driver checks every answer against `BigDecimal`. Test a hand-written rounding rule in real code the same way: against a reference you already trust.

---

## Chapter 6: In Production, and the Traps

### What production code does

Hand-written `long` tricks are exactly right for one rounding step on non-negative amounts. Once negatives, banker's rounding or several rounding steps pile up, they become a source of bugs of their own. So production money code usually does the calculation in `BigDecimal` with an explicit `RoundingMode`, and **stores** the result as whole minor units in a `long` <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/BigDecimal.html" target="_blank" rel="noopener noreferrer"><abbr title="java.math.BigDecimal, Java SE 25 API">[5]</abbr></a>.

The split itself, base plus leftover cents dealt one at a time, stays integer arithmetic either way. No rounding mode can make three equal shares of an amount that isn't divisible by three.

Before you ship a split like the ones above, ask what happens at the edges:

- **Nobody at the table.** With `people == 0`, `total / people` throws `ArithmeticException: / by zero`. Guard the input before any division, as the payment plan does.
- **A negative number of people.** The loop never runs, `sum` stays 0, and the check line prints `!= total`. That's wrong, but it's caught, which is the check line's whole job.
- **Negative totals.** A refund split needs Chapter 5: the remainder can be negative, and the formatting must handle the sign.

### Common traps

| Trap | What happens | The habit that avoids it |
| --- | --- | --- |
| Dividing before multiplying | the fraction is lost early (1,997 cents in the payroll) | Multiply first, divide last |
| Multiplying first with no overflow check | a big enough intermediate wraps to a wrong number, often a negative one | Use `Math.multiplyExact` and `Math.addExact` for money |
| Giving everyone `total / n` | the remainder disappears and the shares come up short | Pair `/` with `%`, and deal the remainder out one cent at a time |
| Expecting `Math.divideExact` to keep the remainder | it truncates exactly like `/` | Read "exact" as "no overflow"; take the remainder with `%` |
| Using the "how many get extra" number as the loop bound | the loop runs `extra` times instead of once per position | The loop counts all *n*; the `if` picks the *k* |
| Picking the first *k* when the task says the last *k*, or being off by one | the wrong people pay, or one too many do | Write the positions out for a small case: the last *k* of 1..*n* start at *n* − *k* + 1, of 0..*n* − 1 at *n* − *k* |
| Running code without a written prediction | an obviously wrong output, such as 2 lines instead of 6, looks plausible | Write the full predicted output first, then compare line by line |
| No check line | a lost cent is invisible on screen | Re-add the parts and print whether they equal the whole |
| `Math.round(x * 100) / 100` | `Math.round` returns a `long`, so this is integer division again: 3.14159 becomes `3` | Divide by `100.0`, or keep money in `long` cents |
| Integer rounding and formatting on negative amounts | `$-1.-5`, `$0.-5`, and −1,575 where −1,576 is right | Handle the sign separately, use `Math.floorDiv`, or use `BigDecimal` |
| Dividing by a count nobody checked | `ArithmeticException: / by zero` | Guard the input first, before any division |

---

## ✅ Check yourself

```quiz
{"prompt": "How do you round a non-negative a / b half up using only integer arithmetic?", "options": ["a / b + 1", "(a + b / 2) / b", "(a / b) + (b / 2)", "Math.round(a / b)"], "answer": "(a + b / 2) / b"}
```

```quiz
{"prompt": "11 cents are split among 4 people, and the first people pay the extra cents. What do the four people pay?", "options": ["3, 3, 3, 2", "2, 2, 2, 5", "3, 3, 2, 2", "2, 3, 3, 3"], "answer": "3, 3, 3, 2"}
```

```quiz
{"prompt": "In a loop over months 1 to n, which condition picks the last k months?", "options": ["month <= k", "month >= n - k", "month >= n - k + 1", "month > k"], "answer": "month >= n - k + 1"}
```

```quiz
{"prompt": "What does Math.divideExact(11_500L, 3L) return?", "options": ["3833", "3834", "It throws because 11500 is not divisible by 3", "3833.33"], "answer": "3833"}
```

```quiz
{"prompt": "Which rounding gives -3 for -2.5?", "options": ["Math.round", "RoundingMode.HALF_UP", "RoundingMode.HALF_EVEN", "RoundingMode.HALF_DOWN"], "answer": "RoundingMode.HALF_UP"}
```

Why can the remainder `total % n` never equal `n`, for a non-negative total?

<details>
<summary>Show the answer</summary>

The remainder is what's left after as many full rounds as possible. If `n` cents were left, there would be enough for one more round: `base` would go up by 1 and the remainder would drop to 0. So the remainder is always between 0 and `n - 1`, and nobody ever needs more than one extra cent.

</details>

The payroll divided total minutes by 60 before multiplying by the rate. Why did that lose money, and what's the fix?

<details>
<summary>Show the answer</summary>

`1487 / 60` truncates to 24 whole hours, so the leftover 47 minutes were thrown away before the multiply. Multiply first, `totalMinutes * rateCents / 60`, so the fraction survives until the last step. To round instead of truncate, add half the divisor before you divide.

</details>

Why does the bill split re-add the shares into `sum` instead of just printing `total`?

<details>
<summary>Show the answer</summary>

So that the output proves the split. If the shares were wrong, `sum` would differ from `total`, and the check line would say `!= total`. That's exactly how the first payment-plan attempt reported its own bug.

</details>

Why does `divideHalfEven` compare `r` with `b - r` instead of `2 * r` with `b`?

<details>
<summary>Show the answer</summary>

The two tests mean the same thing, but `2 * r` can overflow when `r` is more than half of `Long.MAX_VALUE`. `b - r` is always between 1 and `b`, so it never leaves the range of a `long`.

</details>

---

## 📚 Sources

1. *The Java Language Specification, Java SE 25*, Section 15.17.2 "Division Operator /" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.17.2" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.17.2</a>
2. *The Java Language Specification, Java SE 25*, Section 15.17.3 "Remainder Operator %" — <a href="https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.17.3" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.17.3</a>
3. `java.lang.Math`, Java SE 25 API (`multiplyExact`, `addExact`, `divideExact`, `floorDiv`, `absExact`, `round`) — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html</a>
4. `java.math.RoundingMode`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/RoundingMode.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/RoundingMode.html</a>
5. `java.math.BigDecimal`, Java SE 25 API — <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/BigDecimal.html" target="_blank" rel="noopener noreferrer">https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/BigDecimal.html</a>

---

<div style="border-left:4px solid #6d28d9;background:rgba(109,40,217,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

🧪 **Predict, then check.** Write down the full output before you run each one:

1. Add `BillSplit.split(10_001, 0, 4);` to the bill-split driver. Who pays what, and what does the check line say?
2. Add `Installments.plan(1_000, 0, 3);` to the payment plan. Which month pays the extra cent?

Then change the bill split so the **last** people pay the extra cents, using the cinema-row rule. Predict the restaurant's three shares again.

</div>

<details>
<summary>Answers to the 🧪 box above (predict first, then open)</summary>

**1. `BillSplit.split(10_001, 0, 4)`**

Person 1 pays $25.01, and persons 2 to 4 pay $25.00. The check line says `$100.01 = total`. A 0% tip is `(0 + 50) / 100 = 0` cents, so the total stays 10,001 cents.

That gives `base = 10_001 / 4 = 2500` and `extra = 10_001 % 4 = 1`, so only person 1 pays the extra cent. The driver below runs only the new call:

```java run
import static java.lang.IO.println;

class BillSplit {
    static String dollars(long cents) {
        return String.format("$%d.%02d", cents / 100, cents % 100);
    }

    static void split(long billCents, long tipPercent, long people) {
        long tip = Math.addExact(Math.multiplyExact(billCents, tipPercent), 100 / 2) / 100;
        long total = Math.addExact(billCents, tip);

        long base = total / people;
        long extra = total % people;

        println("tip " + dollars(tip) + ", total " + dollars(total) + ", " + people + " people");
        long sum = 0;
        for (long person = 1; person <= people; person++) {
            long share = base;
            if (person <= extra) {
                share = share + 1;
            }
            sum = Math.addExact(sum, share);
            println("  person " + person + ": " + dollars(share));
        }
        println("  check: " + dollars(sum) + (sum == total ? " = total" : " != total"));
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        BillSplit.split(10_001, 0, 4);
    }
}
```

**Output:**
```
tip $0.00, total $100.01, 4 people
  person 1: $25.01
  person 2: $25.00
  person 3: $25.00
  person 4: $25.00
  check: $100.01 = total
```

**2. `Installments.plan(1_000, 0, 3)`**

Month 3 pays the extra cent. The total is 1,000 cents, so `base = 333` and `extra = 1`. The first extra month is `months - extra + 1 = 3 - 1 + 1 = 3`, the last seat in the row:

```java run
import static java.lang.IO.println;

class Installments {
    static String dollars(long cents) {
        return String.format("$%d.%02d", cents / 100, cents % 100);
    }

    static void plan(long priceCents, long feePercent, long months) {
        if (months < 1) {
            println("months must be at least 1");
            return;
        }
        long fee = Math.addExact(Math.multiplyExact(priceCents, feePercent), 100 / 2) / 100;
        long total = Math.addExact(priceCents, fee);

        long base = total / months;
        long extra = total % months;

        long firstExtraMonth = months - extra + 1;
        long sum = 0;
        for (long month = 1; month <= months; month++) {
            long share = base;
            if (month >= firstExtraMonth) {
                share = share + 1;
            }
            sum = Math.addExact(sum, share);
            println("month " + month + ": " + dollars(share));
        }
        println("check: " + dollars(sum) + (sum == total ? " = total" : " != total"));
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        Installments.plan(1_000, 0, 3);
    }
}
```

**Output:**
```
month 1: $3.33
month 2: $3.33
month 3: $3.34
check: $10.00 = total
```

**3. The last people pay the extra cents**

The restaurant's shares become $38.33, $38.33 and $38.34. The `if` changes from `person <= extra` to the cinema-row test, `person >= people - extra + 1`. With `people = 3` and `extra = 1`, only person 3 passes it. The total is still exact, because only *who* pays the cent moved:

```java run
import static java.lang.IO.println;

class BillSplit {
    static String dollars(long cents) {
        return String.format("$%d.%02d", cents / 100, cents % 100);
    }

    static void split(long billCents, long tipPercent, long people) {
        long tip = Math.addExact(Math.multiplyExact(billCents, tipPercent), 100 / 2) / 100;
        long total = Math.addExact(billCents, tip);

        long base = total / people;
        long extra = total % people;

        long firstExtraPerson = people - extra + 1;                       // the last `extra` people
        println("tip " + dollars(tip) + ", total " + dollars(total) + ", " + people + " people");
        long sum = 0;
        for (long person = 1; person <= people; person++) {
            long share = base;
            if (person >= firstExtraPerson) {
                share = share + 1;
            }
            sum = Math.addExact(sum, share);
            println("  person " + person + ": " + dollars(share));
        }
        println("  check: " + dollars(sum) + (sum == total ? " = total" : " != total"));
    }
}

// ── Driver ──────────────────────────────────────────────
class Main {
    public static void main(String[] args) {
        BillSplit.split(10_000, 15, 3);
    }
}
```

**Output:**
```
tip $15.00, total $115.00, 3 people
  person 1: $38.33
  person 2: $38.33
  person 3: $38.34
  check: $115.00 = total
```

</details>

## Your Turn

Before you move on, check your understanding with the coach — explain the idea, apply it, weigh the trade-offs, then defend your reasoning.

<div class="concept-coach"></div>
