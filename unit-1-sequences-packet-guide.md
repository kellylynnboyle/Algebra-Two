# Unit 1: Sequences — Packet Study Guide

[Take the packet-style quiz →](quizzes/unit-1-sequences-packet.html)

> This guide follows the actual **Unit 1 "Sequences" class packet** (the scan uploaded to this
> repo, packet pages 1–26), in the packet's own order and notation. It teaches the method for
> each page with one worked example and then gives **new** practice problems of the same type —
> it is not an answer key to the packet. The broader notes in
> [sequences-and-series.md](sequences-and-series.md) go further than the packet does (series,
> sigma notation, infinite sums); **none of that is in this packet.**

## What the packet actually covers

| Packet pages | Topic | Skill |
|---|---|---|
| 1–4 | Sorting Sequences; Ready, Set, Go | Tell arithmetic / geometric / neither; find `d` or `r`; table + graph |
| 5–8 | Recursive Formulas from Patterns; matching activity | Write and expand recursive formulas |
| 9–10 | Recursive Formulas from Word Problems | Recursive formula from a story; linear vs. exponential |
| 11–13 | Recursive Review; Getting Precise | Missing terms, constant difference/ratio, recursive from tables and stories |
| 14–15 | Building Explicit Formulas | Go from recursive to explicit |
| 16 | Word Problems Practice | "All final solutions MUST use the formula" |
| 17–18 | Geometric means; recursive + explicit for geometric | Missing terms of a geometric sequence |
| 19–21 | Writing both rules; Kuta arithmetic sequences | Explicit and recursive for any list; evaluate `a_n` |
| 22–25 | Translate Between Multiple Representations; Extra Practice | List ↔ table ↔ story ↔ dot pattern ↔ graph; domain and range |
| 26 | Arithmetic and Geometric Sequence Practice | Mixed review |

## 1. Arithmetic, geometric, or neither (pages 1–4)

Run two tests on consecutive terms:

1. **Subtract** (`next − previous`). Same answer every time → **arithmetic**; that number is the **common difference** `d`.
2. If not, **divide** (`next ÷ previous`). Same answer every time → **geometric**; that number is the **common ratio** `r`.
3. Neither test gives a constant → **neither** (it can still be predictable).

Check at least **three** gaps, not just the first two — any two numbers have "a difference" and "a ratio."

| Sequence | Subtract | Divide | Verdict |
|---|---|---|---|
| `2, 7, 12, 17, …` | 5, 5, 5 | — | arithmetic, `d = 5` |
| `100, 50, 25, 12.5, …` | −50, −25 ✗ | ½, ½, ½ | geometric, `r = ½` |
| `4, −20, 100, −500, …` | ✗ | −5, −5, −5 | geometric, `r = −5` (negative `r` → signs alternate) |
| `3, 5, 8, 12, …` | 2, 3, 4 ✗ | ✗ | neither (the *differences* grow by 1) |
| `1, 11, 111, 1111, …` | 10, 100, 1000 ✗ | 11, 10.09… ✗ | neither |

**Things the packet is checking:**

- `d` can be negative (`10, 8, 6, …` has `d = −2`) or a fraction (`5, 6¼, 7½, …` has `d = 1¼`).
- A shrinking sequence is *not* automatically arithmetic. `4, 2, 1, ½, …` shrinks by dividing, so it is geometric with `r = ½`.
- Decimals moving one place (`0.001, 0.01, 0.1, 1`) → geometric, `r = 10`.

### Graphs (page 3)

Plot term number `n` on the x-axis and the term on the y-axis.

- **Arithmetic** → the points fall on a **straight line**; slope = `d`. (Linear function family.)
- **Geometric** → the points **curve** — up faster and faster when `r > 1`, flattening toward 0 when `0 < r < 1`. (Exponential function family.)
- Plot **dots only, don't connect them.** There is no "term 2.5."

## 2. Recursive formulas (pages 5–13)

**Recursion** = defining the next term using the term before it. Packet notation:

| Symbol | Also written | Meaning |
|---|---|---|
| `a(1)` | `a_1` | 1st term |
| `a(n)` | `a_n` | the n-th term ("this" term) |
| `a(n − 1)` | `a_(n−1)` | the term just **before** `a(n)` |

A recursive formula always has **two parts** — where to start and how to step:

| | Arithmetic | Geometric |
|---|---|---|
| Start | `a(1) = first term` | `a(1) = first term` |
| Step | `a(n) = a(n − 1) + d` | `a(n) = a(n − 1) · r` |

Leaving out `a(1)` is the most common way to lose points. The matching activity (page 8) makes
the reason explicit: `a_n = a_(n−1) + 3` describes `2, 5, 8, …` *and* `21, 24, 27, …` — the
step rule alone does not pin down the sequence.

**Worked example — dot pattern (page 5).** The cross figures have 13, 17, 21, 25 dots. Each new
figure adds one dot to each of the 4 arms, so "figure 100 = figure 99 + 4":

```
a(1) = 13
a(n) = a(n − 1) + 4
```

**Worked example — dot pattern 2 (page 6).** The figures have 3, 6, 12, 24, 48 dots; each one
doubles: `a(1) = 3`, `a(n) = a(n − 1) · 2`.

### Expanding a recursive formula (pages 7, 12, 18)

Just start at `a(1)` and apply the step over and over.

`a(1) = 10, a(n) = a(n − 1) + 2` → `10, 12, 14, 16, 18, 20, 22, 24, 26, 28`

Two that are neither arithmetic nor geometric — follow the rule exactly as written:

- `c(1) = 2, c(n) = 2 · c(n − 1) − 1` → double, then subtract 1: `2, 3, 5, 9, 17, 33, …`
- `d(1) = 10, d(n) = d(n − 1) + n` → add the **term number**, and the first step is `n = 2`:
  `d(2) = 10 + 2 = 12`, `d(3) = 12 + 3 = 15`, `d(4) = 15 + 4 = 19`, …

`a_n = 2 + a_(n−1)` is the same as `a_n = a_(n−1) + 2` — addition order doesn't matter.

### Recursive formulas from word problems (pages 9–10)

**Worked example (page 9).** Sally has $225 after her 1st paycheck and $1275 after her 8th,
paid the same amount each week.

- From paycheck 1 to paycheck 8 is `8 − 1 = 7` paychecks (not 8).
- Pay per week: `(1275 − 225) ÷ 7 = 1050 ÷ 7 = $150`.
- Recursive formula: `a(1) = 225`, `a(n) = a(n − 1) + 150` — "this week's balance is last week's plus $150."
- Before she started working: `225 − 150 = $75`.
- Adds the same amount each step → arithmetic → **linear** function family.

**Percent change means multiply.** "Depreciates 10% each year" → keeps 90% → `r = 0.9`.
"Gives away 60%" → keeps 40% → `r = 0.4`. "Rebounds to 85%" → `r = 0.85`. "Grows 5%" → `r = 1.05`.
Multiplying by the same number each step → geometric → **exponential** function family.

To go **backward** one step, undo the step: subtract `d`, or divide by `r`.

### Missing terms (pages 11, 12, 17, 24, 26)

Count the **jumps** between the two known terms, not the blanks.

- **Arithmetic:** `d = (last − first) ÷ (number of jumps)`.
  `8, __, __, 47, 60` → the last two terms give `d = 13` → `8, 21, 34, 47, 60`.
  `5, __, __, __, 25` → 4 jumps → `d = (25 − 5) ÷ 4 = 5` → `5, 10, 15, 20, 25`.
- **Geometric:** `r^(number of jumps) = last ÷ first`.
  `2, __, __, __, 162` → 4 jumps → `r⁴ = 81` → `r = 3` → `2, 6, 18, 54, 162`.
  (`r = −3` also works: `2, −6, 18, −54, 162`. An even number of jumps allows both signs.)
  If the two known terms have **opposite signs**, `r` must be negative.

## 3. Explicit formulas (pages 14–15, 19–21)

A recursive formula is fine for the 8th term and miserable for the 54th. An **explicit formula**
gives any term straight from `n`.

**How the packet builds it** (the "Expand" column on page 14), for `a(1) = 13, a(n) = a(n−1) + 4`:

| Fig # | Dots | Expand |
|---|---|---|
| 1 | 13 | `13` |
| 2 | 17 | `13 + 4` |
| 3 | 21 | `13 + 4 + 4` |
| 4 | 25 | `13 + 4 + 4 + 4` |
| 10 | 49 | `13 + 9(4)` |
| 100 | 409 | `13 + 99(4)` |
| n | | `13 + (n − 1)(4)` |

The number of 4's added is always **one less than the figure number**, because figure 1 has had
zero 4's added. That is where the `(n − 1)` comes from. The geometric version is the same idea
with repeated multiplying (`3, 3·2, 3·2·2, …` → `3 · 2^(n−1)`).

| | Arithmetic | Geometric |
|---|---|---|
| Explicit | `a(n) = a(1) + d(n − 1)` | `a(n) = a(1) · r^(n − 1)` |
| Simplified | `13 + 4(n − 1) = 4n + 9` | leave as `3 · 2^(n−1)` |

**Order of operations:** in `3 · 2^(n−1)` do the exponent **first**, then multiply by 3.
`3 · 2⁹ = 3 · 512 = 1536`, not `6⁹`.

**Recursive → explicit:** read off `a(1)` and the step, then drop them into the formula.
`f(1) = 8, f(n) = f(n − 1) − 2` → `d = −2` → `f(n) = 8 − 2(n − 1) = 10 − 2n`.

**Evaluating (page 21):** `a_n = −11 + 7n`, find `a_34` → `−11 + 7(34) = −11 + 238 = 227`.
In the form `a_n = b + dn`, the number multiplying `n` is `d`.

### When the table starts at 0 (page 18, #12)

If the first input is 0 (folds in paper: 0 → 1, 1 → 2, 2 → 4, 3 → 8), the exponent is just `n`:
`f(n) = 1 · 2^n`. The `(n − 1)` only belongs when counting starts at 1.

### Sequences that are neither (page 19)

The page says some have no explicit rule you can write. The ones that aren't arithmetic or geometric:

| Sequence | Pattern | Recursive | Explicit |
|---|---|---|---|
| `0, 1, 1, 2, 3, 5, 8, …` | add the two previous terms (Fibonacci) | `a(1) = 0, a(2) = 1, a(n) = a(n−1) + a(n−2)` | not possible at this level |
| `1, 4, 9, 16, 25, …` | perfect squares | `a(1) = 1, a(n) = a(n−1) + 2n − 1` | `f(x) = x²` |
| `1, 1, 2, 6, 24, 120, …` | multiply by 1, 2, 3, 4, 5, … | `a(1) = 1, a(n) = a(n−1) · (n − 1)` | not possible at this level |

## 4. Word problems with the explicit formula (page 16)

Each problem asks for the same four steps: (a) arithmetic or geometric and why, (b) explicit
formula and where the numbers came from, (c) the value of `n` and where it came from, (d) a sentence.

**Worked example.** Quiz scores of 57, 61, 65 keep rising at the same rate. Score on the 9th quiz?

- (a) Arithmetic — the scores go up by the same amount, 4, each time.
- (b) `a(n) = 57 + 4(n − 1)`; 57 is the first score, 4 is the common difference.
- (c) `n = 9` (9th quiz). `a(9) = 57 + 4(8) = 89`.
- (d) Joey will score 89 points on his 9th quiz.

**The trap on this page: what does `n = 1` stand for?** Decide before you plug in.

- *Ball dropped from 15 ft, rebounds to 85%.* If `a(1) = 15` is the drop height, then the height
  after the 1st bounce is `a(2)`, and after the **3rd** bounce is `a(4) = 15(0.85)³ ≈ 9.2 ft`.
  Using `n = 3` gives 10.8 ft — the height after the 2nd bounce.
- *13 baskets left over, 12 more each day, 15 work days.* If `a(1) = 13` is "before any work
  days," then after 15 days is `a(16) = 13 + 12(15) = 193`. Using `n = 15` gives 181 — one day short.

Check with common sense: 15 days × 12 baskets = 180 new ones, plus 13 = 193.

## 5. Multiple representations, domain and range (pages 22–25)

The same sequence can show up as a list, a table, a story, or a dot pattern. In every case:
find the first term, decide add-or-multiply, then write both formulas.

| Given | First term | Step | Recursive | Explicit |
|---|---|---|---|---|
| `2, 4, 6, 8, …` | 2 | `+2` | `a(1) = 2, a(n) = a(n−1) + 2` | `a(n) = 2 + 2(n−1) = 2n` |
| `2, 4, 8, 16, …` | 2 | `×2` | `a(1) = 2, a(n) = a(n−1) · 2` | `a(n) = 2 · 2^(n−1)` |
| table 3, 6, 9, 12 | 3 | `+3` | `a(1) = 3, a(n) = a(n−1) + 3` | `a(n) = 3n` |
| table 3, 6, 12, 24 | 3 | `×2` | `a(1) = 3, a(n) = a(n−1) · 2` | `a(n) = 3 · 2^(n−1)` |

The first two rows start identically (`2, 4, …`). You need the **third** term to tell them apart.

For a table with decimals such as `5, 8, 12.8, 20.48`: the differences are 3, 4.8 (not constant),
the ratios are `8 ÷ 5 = 1.6` and `12.8 ÷ 8 = 1.6` → geometric, `r = 1.6`.

**Domain and range (page 25).** For a sequence these are **lists of separate values**, not intervals.

- **Domain** = the term numbers that make sense (months, days): whole numbers only.
- **Range** = the outputs you actually get.

Example of the idea: an account with $240 loses $40 a month, with month 1 showing $200. The
balances are 200, 160, 120, 80, 40, 0, and it can't go below $0, so the domain is
`{1, 2, 3, 4, 5, 6}` and the range is `{200, 160, 120, 80, 40, 0}`. A geometric growth pattern
never stops: domain `{1, 2, 3, …}`, range the list of terms continuing forever.

**"When would it be gone?" (page 23).** Multiplying by a positive ratio never gives exactly 0.
A geometric decay only "runs out" when the amount drops below one whole item, so the honest
answer is "it never reaches exactly zero, but there is less than 1 left by step ___."

## 6. Quick reference

| | Arithmetic | Geometric |
|---|---|---|
| Test | subtract → constant `d` | divide → constant `r` |
| Recursive | `a(1) = __`, `a(n) = a(n−1) + d` | `a(1) = __`, `a(n) = a(n−1) · r` |
| Explicit | `a(n) = a(1) + d(n − 1)` | `a(n) = a(1) · r^(n − 1)` |
| Graph | dots on a line | dots on a curve |
| Function family | linear | exponential |
| Story clue | "each week adds / takes out $__" | "doubles," "half of what's left," "__% each year" |

## 7. Practice (new problems, same types as the packet)

1. Arithmetic, geometric, or neither? Give `d` or `r`.
   a) `81, 54, 36, 24, …`  b) `−12, −7, −2, 3, …`  c) `2, 6, 12, 20, …`  d) `0.5, 2, 8, 32, …`
2. Write the first five terms: `a(1) = 6, a(n) = a(n − 1) · 3`.
3. Write the first five terms: `b(1) = 4, b(n) = b(n − 1) + n`.
4. Write the recursive and explicit formulas for `40, 34, 28, 22, …`
5. Write the recursive and explicit formulas for `5, −10, 20, −40, …`
6. Fill in the arithmetic sequence: `11, __, __, __, 39`.
7. Fill in the geometric sequence: `4, __, __, 500`.
8. `a_n = 9 − 4n`. Find `a_25`.
9. `f(1) = −3, f(n) = f(n − 1) + 6`. Write the explicit equation.
10. Maya has $90 after her 1st week of saving and $330 after her 7th week, saving the same
    amount each week. How much does she save per week, and what is the recursive formula?
11. A phone bought for $800 loses 25% of its value each year. Taking `a(1) = 800` as the price
    when new, write the explicit formula and find the value after 3 years.
12. A stack of chairs is 32 inches tall with one chair, and each added chair raises it 3 inches.
    How tall is a stack of 20 chairs? Show the four steps from page 16.

<details>
<summary>Answers</summary>

1. a) geometric, `r = 2/3`  b) arithmetic, `d = 5`  c) neither (differences 4, 6, 8)  d) geometric, `r = 4`
2. `6, 18, 54, 162, 486`
3. `4, 6, 9, 13, 18` (add 2, then 3, then 4, then 5)
4. `a(1) = 40, a(n) = a(n − 1) − 6`; `a(n) = 40 − 6(n − 1) = 46 − 6n`
5. `a(1) = 5, a(n) = a(n − 1) · (−2)`; `a(n) = 5 · (−2)^(n−1)`
6. 4 jumps: `d = (39 − 11) ÷ 4 = 7` → `11, 18, 25, 32, 39`
7. 3 jumps: `r³ = 500 ÷ 4 = 125`, `r = 5` → `4, 20, 100, 500`
8. `9 − 4(25) = −91`
9. `f(n) = −3 + 6(n − 1) = 6n − 9`
10. 6 jumps: `(330 − 90) ÷ 6 = $40` per week. `a(1) = 90, a(n) = a(n − 1) + 40`
11. Keeps 75%: `a(n) = 800 · (0.75)^(n−1)`. After 3 years is `n = 4`: `800(0.75)³ = $337.50`
12. (a) Arithmetic — same 3 inches added each time. (b) `a(n) = 32 + 3(n − 1)`; 32 is the
    one-chair height, 3 is the common difference. (c) `n = 20`; `a(20) = 32 + 3(19) = 89`.
    (d) A stack of 20 chairs is 89 inches tall.

</details>
