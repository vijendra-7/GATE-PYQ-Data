## 1. Where Relational Algebra Sits & Recap of the 6 Core Operators

**Intuition / Analogy.** Think of a [[Relational Model|relational database]] as a collection of neat spreadsheets (called [[Relation|relations]] or tables). When you want to answer a question like *"Which countries do Dr. Monk's students come from?"*, you need a precise recipe describing *which* rows to keep, *which* columns to show, and *how* to glue tables together. Relational Algebra is that recipe language: every operator takes one or two tables as input and always produces a brand-new table as output.

```figure
id: dbms_arch
caption: Figure 1 — Inside a DBMS, logical queries expressed in relational algebra operate over relations stored by the database engine.
```

**Formal Rule.** Basic (core) Relational Algebra consists of **6 fundamental operators**. Every other operator in this lecture is a **derived operator** — syntactic shorthand built strictly out of these 6, adding zero extra expressive power.

| Operator | Symbol | Kind | Purpose |
| --- | --- | --- | --- |
| Selection | σ | Unary | Filters **rows** satisfying condition c |
| Projection | π | Unary | Picks **columns** and removes duplicate [[Tuple|tuples]] (set semantics) |
| Union | ∪ | Binary | Combines tuples from two union-compatible [[Relation|relations]] |
| Set Difference | − | Binary | Tuples in the first [[Relation|relation]] that are absent from the second |
| Renaming | ρ | Unary | Gives a [[Relation|relation]] and/or its [[Attribute|attributes]] a new name |
| Cross-Product | × | Binary | Pairs every row of the left [[Relation|relation]] with every row of the right |

**Worked Walkthrough — Why Derived Operators Exist.** Notice that intersection (∩) is *not* one of the 6 core operators. Why? Because `R ∩ S ≡ R − (R − S)`: subtracting the tuples unique to `R` leaves exactly the tuples common to both `R` and `S`. Renaming (`ρ`) is likewise a syntactic convenience (positional references like `R.1`, `S.2` could replace it in theory). Even so, combining `σ`, `π`, `ρ`, and `×` directly gets verbose fast — which motivates Join and Division later in this lecture.

```aside
label: Key property.
Every relational algebra expression returns a set of tuples (a [[Relation|relation]]) — duplicate rows are eliminated automatically in set-based Relational Algebra.
```

```summary
Relational Algebra has 6 core operators (σ, π, ∪, −, ρ, ×); every derived operator (∩, joins, ÷) is shorthand built purely from them.
```

## 2. How Many Tables Do You Need? The Twitter Database Queries

**Intuition / Analogy.** Before writing a single symbol, pause and ask the single most practical query-writing question: *"How many copies of which tables should I combine?"* The instructor's rule of thumb is disarmingly simple: **count how many rows you must look at simultaneously to verify one answer row.** If inspecting a single row is enough, use 1 table. If you must compare two rows against each other (even from the *same* table!), pair 2 copies using renaming `ρ` and [[Cartesian Product|×]].

**Formal Rule.** Self-joining a [[Relation|relation]] `T` with itself requires renaming at least two copies — `ρ_{T1}(T)` and `ρ_{T2}(T)` — so their [[Attribute|attributes]] remain distinct inside `T1 × T2`. For finding users connected to **"at least k different"** other users, combine **k copies** and enforce **all C(k, 2) = k(k − 1) / 2 pairwise inequalities** on the distinct column.

```formula
At least k different  →  k copies of T, with ALL k(k − 1)/2 pairwise ≠ checks
Exactly k different   →  (At least k) − (At least k + 1)
```

**Worked Walkthrough — Twitter True Friends (Renaming Example).** Consider the `Twitter` edge table where tuple `(uid1, uid2)` means `uid1` follows `uid2`. Let `T` contain 5 rows:

```schema
name: T
tag: Twitter follow edges
cols: uid1 | uid2
A | B
B | A
B | C
A | C
C | B
```

To find all **true friends** (mutual followers: `X → Y` exists AND `Y → X` exists), inspecting 1 row `(A, B)` is not enough — you must simultaneously find a second row `(B, A)`. Rename `T` into `R = ρ_R(T)` and `S = ρ_S(T)`, take `R × S`, and match crossed endpoints:

```formula
π_{R.uid1, R.uid2}(σ_{R.uid1 = S.uid2 ∧ R.uid2 = S.uid1}(ρ_R(T) × ρ_S(T)))
```

Checking all pairs from the 5-row instance yields **4 matching pairs**: `(A, B)`, `(B, A)`, `(B, C)`, and `(C, B)`. Row `(A, C)` is excluded because `(C, A)` is missing.

```aside
label: Watch out.
tone: warn
Two subtle edge cases apply to the mutual-follow formula above: (1) if a self-follow `(A, A)` existed in `T`, it would pair with itself unless you add `R.uid1 ≠ R.uid2`; (2) the output keeps both `(A, B)` and `(B, A)` — adding `R.uid1 < R.uid2` restricts it to one entry per unordered pair.
```

Now trace all **7 progressive Twitter queries** using the abbreviated schema `Twitter(u1, u2)` (where `u1` follows `u2`). Notice how the table count grows strictly with the number of rows inspected at once:

| # | Goal | Rows Needed | Copies | Relational Algebra Expression |
| --- | --- | --- | --- | --- |
| Q1 | People whom `'A'` follows | 1 | 1 | `π_{u2}(σ_{u1 = 'A'}(Twitter))` |
| Q2 | People who follow `'A'` | 1 | 1 | `π_{u1}(σ_{u2 = 'A'}(Twitter))` |
| Q3 | Pairs who follow each other | 2 | 2 (`T1, T2`) | `π_{T1.u1, T1.u2}(σ_{T1.u1 = T2.u2 ∧ T1.u2 = T2.u1}(T1 × T2))` |
| Q4 | Follow ≥ 2 different people | 2 | 2 (`T1, T2`) | `π_{T1.u1}(σ_{T1.u1 = T2.u1 ∧ T1.u2 ≠ T2.u2}(T1 × T2))` |
| Q5 | Follow ≥ 3 different people | 3 | 3 (`T1, T2, T3`) | `π_{T1.u1}(σ_{T1.u1 = T2.u1 ∧ T2.u1 = T3.u1 ∧ T1.u2 ≠ T2.u2 ∧ T2.u2 ≠ T3.u2 ∧ T1.u2 ≠ T3.u2}(T1 × T2 × T3))` |
| Q6 | Follow **exactly 1** person | 1 and 2 | Difference | `π_{u1}(Twitter) − π_{T1.u1}(σ_{T1.u1 = T2.u1 ∧ T1.u2 ≠ T2.u2}(T1 × T2))` |
| Q7 | Followed by ≥ 2 different people | 2 | 2 (`T1, T2`) | `π_{T1.u2}(σ_{T1.u1 ≠ T2.u1 ∧ T1.u2 = T2.u2}(T1 × T2))` |

*(In Q3–Q7, `T1 = ρ_{T1}(Twitter)`, `T2 = ρ_{T2}(Twitter)`, and `T3 = ρ_{T3}(Twitter)`.)*

**Deep Trace of Q5 (Non-Transitivity Trap).** Suppose user `x` follows only two people, `a` and `b`. Consider the triple of rows `(x, a)` from `T1`, `(x, b)` from `T2`, and `(x, a)` from `T3`. Here `T1.u2 ≠ T2.u2` (`a ≠ b`) holds, and `T2.u2 ≠ T3.u2` (`b ≠ a`) also holds — yet `x` only follows **2** distinct people because `T1.u2 = T3.u2 = a`!

```aside
label: Watch out.
tone: warn
Inequality (≠) is NOT transitive! Writing `T1.u2 ≠ T2.u2 ≠ T3.u2` in Q5 misses the third required condition `T1.u2 ≠ T3.u2`. Always list all 3 pairwise inequalities explicitly (and in general, all k(k − 1)/2 pairs for "at least k").
```

**Deep Trace of Q6 (Exactly-One Pattern).** Because `Twitter` has only two [[Attribute|attributes]] `(u1, u2)`, every person who appears in column `u1` follows *at least one* person: `π_{u1}(Twitter)`. Subtracting the set of people who follow *at least two* different people (Q4) leaves strictly those who follow **exactly one** person. Notice that people who follow **zero** people are absent from `π_{u1}(Twitter)` and therefore correctly excluded.

**Deep Trace of Q7 (Mirror of Q4).** To check whether user `y` is followed by at least two distinct users, align `(x, y)` from `T1` with `(z, y)` from `T2`: equate the **followee** (`T1.u2 = T2.u2`), separate the **followers** (`T1.u1 ≠ T2.u1`), and project `T1.u2`.

```summary
Count how many rows you must inspect together to decide how many table copies to combine, and never assume ≠ is transitive.
```

## 3. From Cross-Product to Derived Join Operators

**Intuition / Analogy.** Imagine matching parents with their own children using two tables: `Parents` (100 rows, including house number `HNo`) and `Kids` (200 rows, including `HNo`). Taking a raw [[Cartesian Product]] `Parents × Kids` pairs *every* parent with *every* kid — generating `100 × 200 = 20,000` rows, almost all of them meaningless cross-family pairings! Only after filtering with `σ_{P.HNo = K.HNo}(Parents × Kids)` do meaningful family records emerge.

**Worked Walkthrough — Dr. Monk's Multi-Cultural Classroom.** Consider three [[Relation|relations]] with exact row counts below:

```schema
name: Teaches
tag: 4 rows
cols: Name | Topic
Dr. Monk | Algorithms
Dr. Pooh | Python
Dr. Patel | Databases
Dr. Patel | GUI
```

```schema
name: RegisteredFor
tag: 10 rows
cols: Name | Topic
Bob | Algorithms
John | Algorithms
Tom | Algorithms
Bob | Python
Tom | Python
Bob | Databases
John | Databases
Maria | Databases
John | GUI
Maria | GUI
```

```schema
name: Student
tag: 4 rows
cols: Name | Country | GPA
Bob | Canada | 3
John | Britain | 3
Tom | Canada | 3.5
Maria | Mexico | 4
```

**Question:** Find the countries of students whom Dr. Monk teaches.
1. **How many tables?** All **3** (`Teaches` as `T`, `RegisteredFor` as `R`, `Student` as `S`), because no single table connects instructor `Name` directly to student `Country`.
2. **Trace the matches:** `T.Name = 'Dr. Monk'` selects `(Dr. Monk, Algorithms)`. Matching `T.Topic = R.Topic` selects `Bob`, `John`, and `Tom` in `RegisteredFor`. Matching `R.Name = S.Name` fetches `Canada` (`Bob`), `Britain` (`John`), and `Canada` (`Tom`).
3. **Eliminate duplicates:** `π_{Country}` returns **`{Canada, Britain}`** (2 [[Tuple|tuples]], not 3, because Relational Algebra works on sets).

```formula
π_{Country}(σ_{(T.Name = 'Dr. Monk') ∧ (T.Topic = R.Topic) ∧ (R.Name = S.Name)}(T × R × S))
```

Notice the waste of naive execution: `|T × R × S| = 4 × 10 × 4 = 160` intermediate rows just to return 2 countries! Because `σ_condition(R × S)` appears constantly in real queries, Relational Algebra packages it into **Join Operators**:

- **(Inner) Joins:** Conditional Join (Theta Join) `R ⋈_c S`, its equality-only special case **Equi-Join**, and its duplicate-removing special case **[[Natural Join]]** `R ⋈ S`.
- **Outer Joins:** Preserve unmatched (dangling) rows padded with NULLs (previewed in this lecture as the remedy for dangling rows).

```summary
Raw cross-products pair unrelated rows and explode in size (4 × 10 × 4 = 160); joins fuse cross-product and selection into one logical step.
```

## 4. Conditional Join (Theta Join) & Dangling Rows

**Intuition / Analogy.** A Conditional Join (older name: **Theta Join**, written `⋈_θ` or `⋈_c`) acts like a selective matchmaker. Instead of dumping every possible pair into a giant pile and throwing 99% away, it declares: *"Pair a row of `R` with a row of `S` only if condition `c` holds between them."* In practice, database engines avoid materializing the full [[Cartesian Product]] using join algorithms (like nested-loop join), even though the mathematical meaning is identical to `σ_c(R × S)`.

**Formal Rule.**

```formula
R ⋈_c S  ≡  σ_c(R × S)
Schema(R ⋈_c S) = Schema(R × S)   [all attributes of R followed by all of S]
Degree(R ⋈_c S) = Degree(R) + Degree(S)
```

- Condition `c` may involve **any comparison operator** (`=`, `≠`, `<`, `≤`, `>`, `≥`) and Boolean connectives (`∧`, `∨`), referencing [[Attribute|attributes]] of both `R` and `S` by name (`R.name`) or position (`R.i`).
- Whenever `R` and `S` share an [[Attribute|attribute]] name (`R ∩ S ≠ ∅`), **both copies are kept** in the result schema with relation prefixes (`R.B`, `S.B`). For self-joins (`R ⋈_c R`), rename copies first (`R1`, `R2`) or use positional indices.
- **Dangling row (Ullman):** Any row of `R` or `S` that fails to pair with *even a single* row of the other [[Relation|relation]] under condition `c`. Inner joins silently drop dangling rows.

**Worked Walkthrough 1 — `r ⋈_{B < D} s`.**

```schema
name: r
tag: 3 rows
cols: A | B | C
1 | 2 | 3
4 | 5 | 6
7 | 8 | 9
```

```schema
name: s
tag: 2 rows
cols: D | E
3 | 1
6 | 2
```

Test every pair against `B < D`:
- `(1, 2, 3)` with `(3, 1)`: `2 < 3` ✓ → `(1, 2, 3, 3, 1)`
- `(1, 2, 3)` with `(6, 2)`: `2 < 6` ✓ → `(1, 2, 3, 6, 2)`
- `(4, 5, 6)` with `(3, 1)`: `5 < 3` ✗; with `(6, 2)`: `5 < 6` ✓ → `(4, 5, 6, 6, 2)`
- `(7, 8, 9)` with `(3, 1)`: `8 < 3` ✗; with `(6, 2)`: `8 < 6` ✗ → **dangling row (lost!)**

Result schema `(A, B, C, D, E)` has **3 rows** and **[[Degree|degree]] 5**. Neither row of `s` is dangling; `r` has **1 dangling row**: `(7, 8, 9)`.

**Worked Walkthrough 2 — Sailors `S1` & Reserves `R1`.**

```schema
name: S1 (Sailors)
tag: 3 rows
cols: sid | sname | rating | age
22 | Dustin | 7 | 45.0
31 | Lubber | 8 | 55.5
58 | Rusty | 10 | 35.0
```

```schema
name: R1 (Reserves)
tag: 2 rows
cols: sid | bid | day
22 | 101 | 10/10/96
58 | 103 | 11/12/96
```

Computing `S1 ⋈_{S1.sid < R1.sid} R1` checks `S1.sid < R1.sid`. Because both [[Relation|relations]] have `sid`, the output keeps **both** columns `(S1.sid, sname, rating, age, R1.sid, bid, day)` ([[Degree|degree]] 7):
- `(22, Dustin, 7, 45.0, 58, 103, 11/12/96)` (`22 < 58` ✓)
- `(31, Lubber, 8, 55.5, 58, 103, 11/12/96)` (`31 < 58` ✓)

There are **2 dangling rows** (one from each table!): `(58, Rusty, 10, 35.0)` from `S1` and `(22, 101, 10/10/96)` from `R1`.

**Schema Disambiguation Quick-Check.**
- `R(A, B)` and `S(A, C)` → `(R.A, B, S.A, C)` ([[Degree|degree]] 4)
- `R(A, B)` and `S(C, D)` → `(A, B, C, D)` ([[Degree|degree]] 4)
- `R(A, B)` and `S(A, B)` → `(R.A, R.B, S.A, S.B)` ([[Degree|degree]] 4)
- `R(A, B)` self-joined as `R1 ⋈_c R2` → `(R1.A, R1.B, R2.A, R2.B)` ([[Degree|degree]] 4)

**Worked Walkthrough 3 — Complex Theta-Join on `U` and `V`.** Given `U(A, B, C) = {(1,2,3), (6,7,8), (9,7,8)}` and `V(B, C, D) = {(2,3,4), (2,3,5), (7,8,10)}`:
- `U ⋈_{A < D} V` has schema `(A, U.B, U.C, V.B, V.C, D)` ([[Degree|degree]] 6) and **5 rows**: `(1,2,3,2,3,4)`, `(1,2,3,2,3,5)`, `(1,2,3,7,8,10)`, `(6,7,8,7,8,10)`, `(9,7,8,7,8,10)`.
- Adding `AND U.B ≠ V.B` gives `U ⋈_{A < D ∧ U.B ≠ V.B} V` → only **1 row**: `(1, 2, 3, 7, 8, 10)`! The other 4 tuples become dangling: `(6,7,8)` and `(9,7,8)` in `U`; `(2,3,4)` and `(2,3,5)` in `V`.

```summary
Conditional (Theta) Join keeps the full R × S schema (all duplicate names prefixed), uses any comparison condition, and drops dangling rows.
```

## 5. Equi-Join: Equality-Only Special Case

**Intuition / Analogy.** Equi-Join is simply a Conditional Join that promises to use **only the equals sign (`=`)** — no `<`, `≤`, `>`, `≥`, or `≠` allowed. In the lecture's words, it is the *"least important"* subtype conceptually because its schema rule is completely identical to Theta Join: it still keeps **both** equated columns side-by-side!

**Formal Rule.** `R ⋈_c S` is an **Equi-Join** iff condition `c` is a conjunction of equality comparisons (`=`) between [[Attribute|attributes]] (their names do **not** have to match — e.g., `R.a = S.e ∧ R.b = S.a ∧ R.c = S.d` is a completely valid Equi-Join!). Its schema still equals `Schema(R × S)` with [[Degree|degree]] `Degree(R) + Degree(S)`.

**Worked Walkthrough 1 — Renaming Before Equi-Join.** Given `r(A, B, C) = {(4,5,6), (7,8,9)}` and `s(C, D) = {(6,8), (10,12)}`, rename `s`'s `C` to `SC` and compute `r ⋈_{r.C = SC} ρ_{S(SC, D)}(s)`:
- Result schema `(A, B, C, SC, D)` ([[Degree|degree]] 5).
- Only `C = SC = 6` matches → **1 row**: `(4, 5, 6, 6, 8)`. Notice the redundant column (`C` and `SC` both hold `6`).

**Worked Walkthrough 2 — Three-Table Exercise (`T1`, `T2`, `T3`).**

```schema
name: T1
tag: 5 rows
cols: P | R | C
10 | a | 5
15 | b | 8
25 | a | 6
15 | b | 5
10 | b | 6
```

```schema
name: T2
tag: 4 rows
cols: A | B | C
10 | b | 6
25 | c | 3
10 | b | 5
25 | c | 6
```

```schema
name: T3
tag: 3 rows
cols: A | B | C
10 | b | 6
30 | c | 3
25 | c | 6
```

- **Part (f): `T1 ⋈_{T1.C = T3.C} T3`** — Matches only `C = 6` (2 rows in `T1` × 2 rows in `T3` = **4 rows**), keeping **6 columns** `(P, R, T1.C, A, B, T3.C)`: `(25,a,6,10,b,6)`, `(25,a,6,25,c,6)`, `(10,b,6,10,b,6)`, `(10,b,6,25,c,6)`. Notice one of the two `C` columns is redundant!
- **Part (h): `T1 ⋈_{T1.P = T3.A} T3`** — Joins *differently named* columns `P` and `A`! Matches `10` (2 rows in `T1` × 1 in `T3` = 2) and `25` (1 row in `T1` × 1 in `T3` = 1) → **3 rows, 6 columns** `(P, R, T1.C, A, B, T3.C)`: `(10,a,5,10,b,6)`, `(25,a,6,25,c,6)`, `(10,b,6,10,b,6)`.
- **Parts (i), (j), (k) (Set operations on union-compatible `T2` and `T3`):**
  - `T2 ∪ T3`: **5 rows** — `{(10,b,5), (10,b,6), (25,c,3), (25,c,6), (30,c,3)}`.
  - `T2 ∩ T3`: **2 rows** — `{(10,b,6), (25,c,6)}`.
  - `T2 − T3`: **2 rows** — `{(10,b,5), (25,c,3)}`. (And `T3 − T2` has **1 row**: `{(30,c,3)}`.)

```aside
label: Subtle insight.
Equi-join lets you equate *any* columns you choose (even with different names like `T1.P = T3.A`), and you can leave other common-named columns (`T1.C` vs `T3.C`) completely unconstrained — that is why it retains all `|R| + |S|` columns!
```

```summary
Equi-Join is a Theta Join restricted to = conditions (on any chosen columns, same-named or not), and it still keeps duplicate columns.
```

## 6. Natural Join: Equality on ALL Common Attributes

**Intuition / Analogy.** Every time you did an Equi-Join on matching column names like `R.B = S.B`, you got two identical columns carrying the exact same number — wasteful! **[[Natural Join]]** (`R ⋈ S`) is the clean, no-clutter version: *"Automatically equate **every** column that shares the same name in `R` and `S`, and keep only **one copy** of each common column."*

**Formal Rule.** Let `A1, A2, ..., An` be **all** [[Attribute|attributes]] common to both `R` and `S` (`Schema(R) ∩ Schema(S)`). Then:

```formula
R ⋈ S  ≡  π_L(σ_p(R × S))  ≡  π_L(R ⋈_p S)
  where p is  (R.A1 = S.A1) ∧ (R.A2 = S.A2) ∧ ... ∧ (R.An = S.An)
  and   L is  Schema(R) ∪ Schema(S)   [no duplicate column names]

Degree(R ⋈ S) = Degree(R) + Degree(S) − |Schema(R) ∩ Schema(S)|
```

**Worked Walkthrough 1 — Single Common Attribute `B`.** Given `R(A, B) = {(1,2), (3,4)}` and `S(B, C, D) = {(2,5,6), (4,7,8), (9,10,11)}`:
- Raw `R × S` produces **6 rows** and **5 columns** `(A, R.B, S.B, C, D)`.
- `R ⋈ S` matches only on `R.B = S.B` and drops the duplicate `S.B`, leaving schema `(A, B, C, D)` ([[Degree|degree]] 4) and **2 rows**: `(1, 2, 5, 6)` and `(3, 4, 7, 8)`. Tuple `(9, 10, 11)` in `S` is dangling.

**Worked Walkthrough 2 — Multiple Common Attributes `{B, C}`.** Reusing `U(A, B, C)` and `V(B, C, D)` from Section 4:
- Common attributes are **both** `B` AND `C` (`Schema(U) ∩ Schema(V) = {B, C}`).
- `(1, 2, 3)` matches *both* `(2, 3, 4)` and `(2, 3, 5)` → `(1, 2, 3, 4)` and `(1, 2, 3, 5)`.
- `(6, 7, 8)` and `(9, 7, 8)` each match `(7, 8, 10)` → `(6, 7, 8, 10)` and `(9, 7, 8, 10)`.
- Output `U ⋈ V` has schema `(A, B, C, D)` ([[Degree|degree]] `3 + 3 − 2 = 4`) and **4 rows** (zero dangling rows!).

**Side-by-Side Comparison (`R(A, B, C)` and `S(A, B, D)`):**

| Operator | Join Condition | Output Schema | [[Degree]] |
| --- | --- | --- | --- |
| `R ⋈_c S` (Theta) | Arbitrary `c` (`<`, `=`, `≠`, …) | `(R.A, R.B, C, S.A, S.B, D)` | 6 |
| `R ⋈_{R.A=S.A ∧ R.B=S.B} S` (Equi) | Equality only (chosen pairs) | `(R.A, R.B, C, S.A, S.B, D)` | 6 |
| `R ⋈ S` ([[Natural Join]]) | Equality on **ALL** common attrs | `(A, B, C, D)` | 4 |

```aside
label: Watch out.
tone: warn
Two slide slips to notice: (1) one handwritten slide wrote `R ⋈ c` when illustrating `R ⋈ S` for `R(a,b,c)` and `S(a,b,d)`; (2) one textbook slide shortened [[Natural Join]] to `σ_{R.A = S.A}(R × S)` — incomplete because it must equate ALL common attributes `A1..An` AND apply `π_L` to remove duplicate columns!
```

```summary
Natural Join equates ALL common-named attributes and removes duplicate columns, reducing degree to |R| + |S| − |R ∩ S|.
```

## 7. Division Operation — Perspective 1 (The Core Idea)

**Intuition / Analogy.** Think back to **integer division** in grade school. What is `8 / 3`? The quotient `2`! Why `2` and not `1` (even though `1 × 3 = 3 ≤ 8`)? Because `Q = A / B` is defined as the **largest integer `Q` such that `Q × B ≤ A`**. For `19 / 5`: `5 × 2 = 10 ≤ 19` satisfies the inequality, but it is *not the largest* — `5 × 3 = 15 ≤ 19` is, so `19 / 5 = 3`. Now replace *"integer"* with *"[[Relation|relation]] instance"*, and replace `≤` with `⊆`!

**Formal Rule (Perspective 1 — Core Definition).**

```formula
For relation instances R and S:
  Q = R / S  (written R ÷ S)  is the LARGEST relation instance Q such that:
      Q × S  ⊆  R

Validity condition on schemas:
  ∅  ⊂  attributes(S)  ⊂  attributes(R)      [proper subset!]
  attributes(Q)  =  attributes(R) − attributes(S)
```

*(Data-level note: `Q × S ≡ S × Q` as far as data is concerned — column ordering is matched by attribute name, not left/right position!)*

**Why `attributes(S) ⊂ attributes(R)` Must Be a PROPER Subset.**
- **Counterexample 1 — `r1(a, b) ÷ r2(b, c)` (INVALID):** Attribute `c` appears in `r2` but not in `r1`. No schema `Q` can satisfy `Schema(Q) ∪ {b, c} = {a, b}`, so `Q × r2 ⊆ r1` is impossible!
- **Counterexample 2 — `R(A, B) ÷ S(A, B)` (INVALID):** If `attrs(R) = attrs(S)`, then `attrs(R) − attrs(S) = ∅` — no attributes remain for `Q`!
- When valid, e.g., `R(A, B, C, D) ÷ S(B, D) = Q(A, C)`: **none of `R`, `S`, `Q` share the same schema.**

**Worked Walkthrough 1 — `r1(a, b) ÷ r2(b)`.**

```schema
name: r1 (dividend)
tag: 9 rows
cols: a | b
1 | 1
1 | 4
2 | 1
2 | 2
2 | 3
2 | 4
3 | 1
3 | 3
3 | 4
```

```schema
name: r2 (divisor)
tag: 2 rows
cols: b
1
3
```

1. **Schema check:** Could `Q` have schema `(a, b)`? No — then `Q × r2` would have schema `(a, b, b)` ([[Degree|degree]] 3), which cannot be a subset of `r1(a, b)` ([[Degree|degree]] 2). Thus `Q` has schema **`Q(a)`**.
2. **Test why both halves of the definition matter:**
   - Candidate `Q = {1, 2, 3}`: **Wrong!** Because `(1, 3) ∈ Q × r2`, yet `(1, 3) ∉ r1` (`Q × r2 ⊈ r1`).
   - Candidate `Q = {2}`: **Wrong!** Here `Q × r2 = {(2,1), (2,3)} ⊆ r1` *holds*, **but `Q` is not the largest**!
   - Candidate `4`: `(4, 1)` and `(4, 3)` are missing from `r1`.
   - Candidate `3`: `(3, 1)` and `(3, 3)` are both in `r1` ✓.
3. **Final quotient:** **`r3 = Q(a) = {(2), (3)}`**.

**Worked Walkthrough 2 — `A(sno, pno)` Divided by `B1`, `B2`, `B3` (Figure 4.14).**

```schema
name: A
tag: 9 rows
cols: sno | pno
s1 | p1
s1 | p2
s1 | p3
s1 | p4
s2 | p1
s2 | p2
s3 | p2
s4 | p2
s4 | p4
```

| Divisor | Divisor Rows (`pno`) | Quotient `A / Bi` (`sno`) | Why Others Fail |
| --- | --- | --- | --- |
| `B1` | `{p2}` | `{s1, s2, s3, s4}` | `s5` does not exist in `A` |
| `B2` | `{p2, p4}` | `{s1, s4}` | `s2`, `s3` lack `p4` |
| `B3` | `{p1, p2, p4}` | `{s1}` | `s2` lacks `p4`; `s3` lacks `p1, p4`; `s4` lacks `p1` |

**Worked Walkthrough 3 — Column Order Independence (`R(A, B)` ÷ `S(A)` vs `T(B)`).** Because `R × S ≡ S × R` in terms of data (up to attribute names), the divisor's attributes do *not* have to sit on the right! Given:

```schema
name: R
tag: 12 rows
cols: A | B
a1 | b1
a2 | b1
a3 | b1
a4 | b1
a1 | b2
a3 | b2
a2 | b3
a3 | b3
a4 | b3
a1 | b4
a2 | b4
a3 | b4
```

- **`S(A) = {a1, a2, a3}` → `R / S = Q(B)`** satisfies `S(A) × Q(B) ⊆ R(A, B)`:
  - `b1` pairs with `{a1, a2, a3, a4}` ⊇ `S` ✓
  - `b2` pairs with `{a1, a3}` (misses `a2`) ✗
  - `b3` pairs with `{a2, a3, a4}` (misses `a1`) ✗
  - `b4` pairs with `{a1, a2, a3}` ⊇ `S` ✓
  - Result: **`Q(B) = {(b1), (b4)}`**.
- **`T(B) = {b1, b4}` → `R / T = Q(A)`** satisfies `Q(A) × T(B) ⊆ R(A, B)`:
  - `a1` pairs with `{b1, b2, b4}` ✓; `a2` with `{b1, b3, b4}` ✓; `a3` with `{b1, b2, b3, b4}` ✓; `a4` with `{b1, b3}` (misses `b4`) ✗.
  - Result: **`Q(A) = {(a1), (a2), (a3)}`**.

**Worked Walkthrough 4 — Composite Dividend & Divisor: `r(A, B, C, D, E) ÷ s(D, E)`.**

```schema
name: r
tag: 8 rows
cols: A | B | C | D | E
α | a | α | a | 1
α | a | γ | a | 1
α | a | γ | b | 1
β | a | γ | a | 1
β | a | γ | b | 3
γ | a | γ | a | 1
γ | a | γ | b | 1
γ | a | β | b | 1
```

```schema
name: s
tag: 2 rows
cols: D | E
a | 1
b | 1
```

Here `attrs(Q) = {A, B, C, D, E} − {D, E} = (A, B, C)`. Check every distinct `(A, B, C)` triple in `r` to see whether it pairs with **both** `(a, 1)` AND `(b, 1)`:
- `(α, a, α)` → paired with `{(a, 1)}` (missing `(b, 1)`) ✗
- `(α, a, γ)` → paired with `{(a, 1), (b, 1)}` ✓
- `(β, a, γ)` → paired with `{(a, 1), (b, 3)}` (has `(b, 3)`, NOT `(b, 1)`!) ✗
- `(γ, a, γ)` → paired with `{(a, 1), (b, 1)}` ✓
- `(γ, a, β)` → paired with `{(b, 1)}` (missing `(a, 1)`) ✗

Result: **`Q(A, B, C) = {(α, a, γ), (γ, a, γ)}`**. Notice that in `r`, the row `(α, a, γ, b, 1)` matches the *entire* tuple `(b, 1)` — matching `D = b` alone (as `(β, a, γ, b, 3)` does) is not enough!

```summary
Division R ÷ S finds the largest relation Q on attrs(R) − attrs(S) with Q × S ⊆ R; it is valid only when attrs(S) is a proper subset of attrs(R).
```

## 8. Division Operation — Perspective 2 (Operational Shortcut)

**Intuition / Analogy.** Perspective 1 gives deep understanding (why division behaves like `Q × S ⊆ R`), while Perspective 2 gives **speed in the exam hall**. Instead of guessing sets `Q` and multiplying back, simply scan each candidate key `x` in `R` and ask: *"Does this `x` have a row in `R` for **every single** row in `S`?"* That is why division captures **"for all"** queries!

**Formal Rule (Perspective 2 — Simpler Definition).**

```formula
For R(X, Y) ÷ S(Y) = Q(X)   [where X = attrs(R) − attrs(S), Y = attrs(S)]:
  Q(X) = { x | ∀ y ∈ S,  (x, y) ∈ R }
```

Equivalently, group `R` mentally by each `x` value: collect the set of `y` values appearing alongside `x` in `R`. If that set is a **superset** (`⊇`) of all rows in `S`, include `x` in `Q`! (Extra `y` values beyond `S` are completely fine — `s1` in `A` also had `p1` and `p3`, and still passed `A ÷ B2`!)

**Worked Walkthrough — Re-verifying `A ÷ B2` via Perspective 2.**
- Divisor `B2 = {p2, p4}`.
- `s1` maps to `{p1, p2, p3, p4}` ⊇ `{p2, p4}` → **IN** ✓
- `s2` maps to `{p1, p2}` (not ⊇ `{p2, p4}`) → **OUT** ✗
- `s3` maps to `{p2}` (not ⊇ `{p2, p4}`) → **OUT** ✗
- `s4` maps to `{p2, p4}` ⊇ `{p2, p4}` → **IN** ✓
- Result: **`Q(sno) = {s1, s4}`** — identical to Perspective 1, in half the time!

```aside
label: Watch out.
tone: warn
Two classic exam caveats for division: (1) Extra values in `R` do NOT disqualify `x` — division asks "at least every row of S", NOT "exactly the rows of S"; (2) What if divisor `S` is **empty** (`S = ∅`)? Standard textbooks either forbid `S = ∅` or apply vacuous truth (`∀ y ∈ ∅` holds for every `x ∈ π_X(R)` under Perspective 2; notice under pure Perspective 1, `Q × ∅ = ∅ ⊆ R` would make `Q` depend on the entire domain unless restricted to `π_X(R)`).
```

```summary
Perspective 2 (fast exam rule): include x in R ÷ S iff the set of Y-values paired with x in R contains EVERY row of S (extras allowed).
```


## 6. Division Deep Dive: General Form, Invalid Cases, Inverse of `×` & GATE 2017 Q46

### General Schema Form

Let **`R₁(A ∪ B)`** and **`R₂(B)`** where `A = {a₁, …, aₘ}` and `B = {b₁, …, bₙ}` are **nonempty disjoint sets of attributes**. Then:

**`R₁(A ∪ B) ÷ R₂(B) = Q(A)`** = all `A`-values in `R₁` paired with **every** `B`-value in `R₂`.
- Example: `R(A, B, C, D) ÷ S(A, C) = Q(B, D)`!
- **Quick drills verified:**
  - `A(sno, pno) ÷ B₃({p1, p2, p4}) = {s1}`
  - `r₁(a, b) ÷ r₂({1, 3}) = {2, 3}`
  - `R(A, B) ÷ S({a1, a2, a3}) = {b1, b4}` · `R(A, B) ÷ T({b1, b4}) = {a1, a2, a3}`
  - `r(A, B, C, D, E) ÷ s({(a,1), (b,1)}) = {(α, a, γ), (γ, a, γ)}`
- **Invalid division trap:** Given `r₁(a, b)` and `r₂(b, c)`, **BOTH `r₁ ÷ r₂` AND `r₂ ÷ r₁` are INVALID** because neither schema is a subset of the other!

### Division Is Literally the Inverse of [[Cartesian Product]] (`×`)

For any disjoint non-empty relations `R` and `S`:
- **`(R × S) ÷ S = R`**
- **`(R × S) ÷ R = S`**

### Three Classic True / False Maximality Checks

| Statement | Truth | Reason |
| :--- | :---: | :--- |
| If `R ÷ S = Q`, then `Q × S ⊆ R` | **True** | Core definition of division! |
| If `Y × S ⊆ R`, then `Y = R ÷ S` | **False** | `Y` could be a **non-maximal** subset (`Y ⊆ R ÷ S`)! |
| If `Y` is the **largest** relation with `Y × S ⊆ R`, then `Y = R ÷ S` | **True** | Maximality uniquely pins down `R ÷ S`! |

### Worked HW 1 — `R(A, B, C)` Divided by `S1, S2, S3`

`R = {(0,0,2), (0,0,3), (0,1,2), (0,1,3), (0,1,4), (1,0,3), (1,1,2), (1,1,4)}`
- `S1 = {2}` → `R ÷ S1 = {(0,0), (0,1), (1,1)}`
- `S2 = {2, 3}` → `R ÷ S2 = {(0,0), (0,1)}` *(`(1,1)` lacks `3`!)*
- `S3 = {2, 3, 4}` → `R ÷ S3 = {(0,1)}` *(only `(0,1)` pairs with all 3!)*

### Worked PYQ — **GATE CSE 2017 Set 1 · Q46** (`CR(StudentName, CourseName)`)

- `T₁ ← π_{CourseName}(σ_{StudentName='SA'}(CR))` = **`{CA, CB, CC}`**
- `T₂ ← CR ÷ T₁` = *"students who have taken **all** courses taken by `SA`"*
  - `SA: {CA, CB, CC}` ✓ · `SB: {CB, CC}` ✗ · `SC: {CA, CB, CC}` ✓ · `SD: {CA, CB, CC, CD}` ✓ · `SE: {CD, CA, CB}` ✗ · `SF: {CA, CB, CC}` ✓
- **`T₂ = {SA, SC, SD, SF}` → `4` rows!**

```summary
End of Module 2 · Lectures 3–4 (Learn). Solve all 44 problems in the Practice deck to lock in every join, dangling row, and division trap!
```
