## 1. Recap: Dangling Tuples & Natural Outer Joins

When you run an ordinary [[Natural Join]] between two [[Relation]]s, rows that fail to find a matching partner on the common [[Attribute]]s silently vanish. Imagine two guest lists—one for a main dinner and one for dessert. A guest who signed up only for dinner never appears in a matched seating chart unless you explicitly keep them and leave their dessert choice blank. Those unmatched rows are called dangling [[Tuple]]s, and outer joins exist to preserve them by padding missing columns with [[NULL]] (written `⊥` in textbook algebra).

In relational algebra, the three natural outer join operators extend `R ⋈ S` by keeping unmatched rows from the left, the right, or both inputs:

```formula
Full Outer Join:   R ⟗ S  =  (R ⋈ S)  ∪  padded dangling tuples of R  ∪  padded dangling tuples of S
Left Outer Join:   R ⟕ S  =  (R ⋈ S)  ∪  padded dangling tuples of R
Right Outer Join:  R ⟖ S  =  (R ⋈ S)  ∪  padded dangling tuples of S
```

By default, saying "outer join" without specifying left or right means the **full natural outer join** (`R ⟗ S`). Every dangling [[Tuple]] is padded with [[NULL]] (`⊥`) in every [[Attribute]] it does not possess from the other [[Relation]]. Notice that `R ⋈ S` keeps the common [[Attribute]]s only once, so all three natural outer joins have schema `schema(R) ∪ schema(S)`.

### Worked Walkthrough — Ullman Figure 5.6 & Example 5.14 (`U` and `V`)

```schema
name: U
tag: Source relation
cols: A | B | C
1 | 2 | 3
4 | 5 | 6
7 | 8 | 9
```

```schema
name: V
tag: Source relation
cols: B | C | D
2 | 3 | 10
2 | 3 | 11
6 | 7 | 12
```

The common [[Attribute]]s are `(B, C)`. Check each row for a partner:
- `(1, 2, 3)` in `U` matches both `(2, 3, 10)` and `(2, 3, 11)` in `V` → inner join rows `(1, 2, 3, 10)` and `(1, 2, 3, 11)`.
- `(4, 5, 6)` and `(7, 8, 9)` in `U` have no matching `(B, C)` in `V` → **dangling [[Tuple]]s of `U`**.
- `(6, 7, 12)` in `V` has no matching `(B, C)` in `U` → **dangling [[Tuple]] of `V`**.

```schema
name: U ⟗ V
tag: Full natural outer join (5 rows)
cols: A | B | C | D
1 | 2 | 3 | 10
1 | 2 | 3 | 11
4 | 5 | 6 | NULL
7 | 8 | 9 | NULL
NULL | 6 | 7 | 12
```

Removing `(NULL, 6, 7, 12)` gives the **left natural outer join** `U ⟕ V` (4 rows). Keeping the two matched rows plus only `(NULL, 6, 7, 12)` gives the **right natural outer join** `U ⟖ V` (3 rows).

```aside
label: Watch out.
tone: warn
There is NO such thing as a "Left Inner Join" or "Right Inner Join." Inner joins are strictly normal joins (natural join, theta/conditional join, and equijoin). Only outer joins come in left, right, and full variants.
```

```summary
Natural outer joins preserve unmatched (dangling) rows from one or both sides of a natural join by padding missing attributes with NULL.
```

## 2. Theta Outer Joins & Bag Semantics (Exercise 5.2.1)

Sometimes you want to match rows using a custom condition `C`—such as `A > V.C` or `R.B < S.B`—instead of automatically equating every common [[Attribute]]. Think of matching buyers whose budget exceeds a seller's asking price: you still want to see buyers who could afford nothing and sellers whom nobody could afford. A **theta outer join** starts from the theta join `R ⋈_C S` (built from `σ_C(R × S)`) and adds any rows from `R` and/or `S` that never satisfied `C` with any row from the other [[Relation]].

```formula
R ⟗_C S  =  (R ⋈_C S)  +  dangling tuples of R  +  dangling tuples of S
R ⟕_C S  =  (R ⋈_C S)  +  dangling tuples of R
R ⟖_C S  =  (R ⋈_C S)  +  dangling tuples of S
```

Because theta joins never merge columns, the output schema keeps **both** sides' versions of common [[Attribute]]s (qualified as `U.B, U.C, V.B, V.C`). A dangling row from `U` therefore gets [[NULL]] across *all* columns of `V`, including `V.B` and `V.C`.

### Worked Walkthrough — Ullman Example 5.15 (`U ⟗_{A > V.C} V`)

Using the same `U(A, B, C)` and `V(B, C, D)` from Section 1, test `U.A > V.C`:
- `(1, 2, 3)` has `A = 1`, which is not greater than any `V.C ∈ {3, 3, 7}` → **dangling in `U`**.
- `(4, 5, 6)` has `A = 4 > 3`, matching `(2, 3, 10)` and `(2, 3, 11)`.
- `(7, 8, 9)` has `A = 7 > 3`, matching `(2, 3, 10)` and `(2, 3, 11)` (not `7 > 7`).
- `(6, 7, 12)` has `V.C = 7`, and no `A ∈ {1, 4, 7}` satisfies `A > 7` → **dangling in `V`**.

```schema
name: U ⟗_{A > V.C} V
tag: Full theta outer join (6 rows)
cols: A | U.B | U.C | V.B | V.C | D
4 | 5 | 6 | 2 | 3 | 10
4 | 5 | 6 | 2 | 3 | 11
7 | 8 | 9 | 2 | 3 | 10
7 | 8 | 9 | 2 | 3 | 11
1 | 2 | 3 | NULL | NULL | NULL
NULL | NULL | NULL | 6 | 7 | 12
```

For `U ⟕_{A > V.C} V` drop the last row (5 rows); for `U ⟖_{A > V.C} V` drop the `(1, 2, 3, NULL, NULL, NULL)` row (5 rows).

### Worked Walkthrough — Bag Semantics (`Exercise 5.2.1`)

Watch for duplicate rows! In Ullman's Exercise 5.2.1, both inputs are **bags** (multisets):
- `R(A, B)`: `(0, 1), (2, 3), (0, 1), (2, 4), (3, 4)` — **5 rows** (`(0, 1)` appears twice).
- `S(B, C)`: `(0, 1), (2, 4), (2, 5), (3, 4), (0, 2), (3, 4)` — **6 rows** (`(3, 4)` appears twice).

```steps
1 | Natural join R ⋈ S on B | Only B = 3 matches: (2, 3) pairs with both (3, 4) rows → two copies of (2, 3, 4) in bag mode (1 copy in set mode).
2 | Dangling rows of R | B = 1 and B = 4 have no match in S → (0, 1, NULL), (0, 1, NULL), (2, 4, NULL), (3, 4, NULL) (4 rows in bag; 3 in set).
3 | Dangling rows of S | B = 0 and B = 2 have no match in R → (NULL, 0, 1), (NULL, 0, 2), (NULL, 2, 4), (NULL, 2, 5) (4 rows in both).
4 | Natural LOJ, ROJ, FOJ counts | Bag: LOJ = 6, ROJ = 6, FOJ = 10. Set: LOJ = 4, ROJ = 5, FOJ = 8.
5 | Theta FOJ on R.B < S.B | Both copies of (0, 1) match S.B ∈ {2, 2, 3, 3} → 8 joined rows in bag (3 in set). Dangling R: (2, 3), (2, 4), (3, 4) (3 rows). Dangling S: (0, 1), (0, 2) (2 rows). Total = 13 rows in bag (8 in set).
```

```aside
label: Watch out.
tone: warn
In the lecture board for `R ⟗_{R.B < S.B} S`, remember that `R.B = 3` does NOT satisfy `3 < 3`, so `(2, 3)` IS dangling in `R`. Also check whether a question specifies bag semantics (keep duplicates) or strict set semantics (deduplicate).
```

```summary
Theta outer joins keep both copies of common attributes, test an arbitrary condition C, and pad unmatched rows with NULL across every column of the missing side.
```

## 3. Expressing Outer Joins, Disjoint Schemas & Key Operator Rules

Just as subtraction and multiplication reduce to addition, outer joins are **derived operators** — you can write them purely with basic relational algebra (`σ, π, ×, ∪, −`) plus a single-row constant table of [[NULL]]s. First find all joined rows `r ⋈ s`. Project back onto `r`'s own schema `R` to discover which rows of `r` succeeded, subtract that from `r` to isolate the dangling rows of `r`, and take a [[Cartesian Product]] with exactly the right number of [[NULL]] columns.

```formula
r ⟕ s  =  (r ⋈ s)  ∪  ( (r − π_R(r ⋈ s)) × {(NULL, NULL, ..., NULL)} )
#NULLs added per dangling row of r  =  |S| − |R ∩ S|  =  #attributes(s) − #common attributes
```

Right outer join flips the roles symmetrically (prepending `|R| − |R ∩ S|` [[NULL]]s to `s − π_S(r ⋈ s)`), and full outer join takes the union of both dangling sets with `r ⋈ s`.

### When Two Relations Share No Common Attributes

Suppose `r(A, B, C)` and `s(D, E)` satisfy `R ∩ S = ∅`. What happens in `r ⋈ s` and `r ⟗ s`?
- There are zero equality predicates on common [[Attribute]]s. An empty conjunction evaluates to `TRUE`, so **every row of `r` pairs with every row of `s`**: `r ⋈ s ≡ r × s`.
- Provided **both `r` and `s` are non-empty**, every row in `r` matches at least one row in `s` and vice versa, so **zero dangling [[Tuple]]s exist**: `r ⟕ s = r ⟖ s = r ⟗ s = r ⋈ s = r × s`.

```aside
label: Watch out.
tone: warn
Edge case when a relation is empty: if `r ≠ ∅` and `s = ∅` with no common attributes, `r × s = ∅`, so `r ⟕ s` and `r ⟗ s` DO produce dangling tuples — every row of `r` padded with NULLs! The "no dangling tuples" identity assumes both relations are non-empty.
```

### Operator Compatibility & Schema Rules Seen in Lecture 6

| Operator | Schema / Compatibility Requirement | Output Schema | Special Case |
| --- | --- | --- | --- |
| `R ∪ S`, `R ∩ S`, `R − S` | Same [[Degree]] and compatible [[Domain]]s (union-compatible) | Same as `R` (or LHS in positional style) | Fails on `R(A,B,C)` and `S(A,D)` |
| `R × S` | None (rename collisions if needed) | `R.attrs, S.attrs` | `|R| × |S|` rows |
| `R ⋈ S` (natural join) | None | `schema(R) ∪ schema(S)` (common once) | Disjoint → `R × S`; Identical → `R ∩ S` (ignoring NULLs) |
| `R ⋈_θ S` (theta/equijoin) | Valid predicate `θ` | `R.attrs, S.attrs` (keeps duplicates!) | Equijoin keeps BOTH `R.B` and `S.B` |
| `T ÷ S` (division) | `schema(S) ⊆ schema(T)` | `schema(T) − schema(S)` | `(r × s) ÷ r = s` when `r ≠ ∅` and disjoint |

### Worked Walkthrough — Division Perspectives (Exercise B, part `o`)

Using `r(P, B, R) = {(10, a, 5), (15, b, 8), (25, a, 6)}`, compute `T(B, R) ÷ S(R)` where `T = π_{B,R}(r) = {(a, 5), (b, 8), (a, 6)}` and `S = π_R(σ_{R<8}(r)) = {5, 6}`:
1. **Perspective 1 (Intuitive):** Find the largest `Q(B)` such that `Q(B) × S(R) ⊆ T(B, R)`. Test `a`: both `(a, 5)` and `(a, 6)` are in `T` ✓. Test `b`: `(b, 5)` is missing ✗. Output: `{(a)}`.
2. **Perspective 2 (Efficient / Set-difference):** `π_B(T) − π_B((π_B(T) × S) − T)`. Compute `π_B(T) × S = {(a,5), (a,6), (b,5), (b,6)}`. Subtract `T` → `{(b,5), (b,6)}`. Project `B` → `{b}` (the disqualifiers). Subtract `{b}` from `{a, b}` → **`{(a)}`**.

```aside
label: Subtle Trap — Set Difference Identity with NULLs
tone: warn
For `r(A, B, C)` and `s(A, B, C)`, the expression `(r ∪ s) − (r − s) − (s − r)` simplifies to `r ∩ s` because `r − s` and `s − r` are always disjoint. Under clean, NULL-free data with identical schemas, `r ⋈ s` also equals `r ∩ s`. However, if a tuple contains NULL, `r ∩ s` treats `NULL` as equal to `NULL` (retaining the matching tuple), whereas `r ⋈ s` fails equality on NULL and drops it! So `σ_{A>C}(r ∩ s)` is unconditionally exact.
```

```summary
Outer joins reduce to basic operators plus NULL-padded Cartesian products, and identical-schema joins mimic intersections only when no NULL values occur.
```

## 4. Schema Design & The Query-Writing Blueprint (Sailors–Reserves–Boats)

Before writing a single `σ` or `π`, visualize relational algebra as a **data pipeline**: two base [[Relation]]s enter an operation, produce an intermediate [[Relation]], and that intermediate [[Relation]] combines with the next table. Inputs can even be the **same** base [[Relation]] (a self-join) when comparing two rows of one table.

For the entire second half of the deck, every query runs on the classic Ramakrishnan schema:

```schema
name: Sailors (S3 — 10 rows)
tag: PK: sid
pk: sid
cols: sid | sname | rating | age
22 | Dustin | 7 | 45.0
29 | Brutus | 1 | 33.0
31 | Lubber | 8 | 55.5
32 | Andy | 8 | 25.5
58 | Rusty | 10 | 35.0
64 | Horatio | 7 | 35.0
71 | Zorba | 10 | 16.0
74 | Horatio | 9 | 35.0
85 | Art | 3 | 25.5
95 | Bob | 3 | 63.5
```

```schema
name: Reserves (R2 — 10 rows)
tag: PK: (sid, bid, day)
pk: sid, bid, day
cols: sid | bid | day
22 | 101 | 10/10/98
22 | 102 | 10/10/98
22 | 103 | 10/8/98
22 | 104 | 10/7/98
31 | 102 | 11/10/98
31 | 103 | 11/6/98
31 | 104 | 11/12/98
64 | 101 | 9/5/98
64 | 102 | 9/8/98
74 | 103 | 9/8/98
```

```schema
name: Boats (B1 — 4 rows)
tag: PK: bid
pk: bid
cols: bid | bname | color
101 | Interlake | blue
102 | Interlake | red
103 | Clipper | green
104 | Marine | red
```

Notice two crucial schema facts:
1. **`Horatio` appears twice in `S3`** (`sid = 64` age 35.0 rating 7, and `sid = 74` age 35.0 rating 9). Because `sname` is **not** a [[Candidate Key]], only `sid` uniquely identifies a sailor!
2. **`Reserves`' [[Primary Key]] is all three columns `(sid, bid, day)`**, because the same sailor can reserve the same boat on multiple days.

```figure
id: dbms_composite_fk
caption: Figure 1 — Conceptual reference showing how a junction table uses composite key fields referencing parent entity primary keys (analogous to Reserves referencing Sailors.sid and Boats.bid).
```

### The 3-Step Query-Writing Method

```steps
1 | Identify required relations | List only the tables needed for the output and filter conditions (for boat 103 sids, Reserves alone suffices — skip Sailors and Boats).
2 | Draw side-by-side & write the IDEA | Sketch the columns you need from each table, link matching keys with "=", mark constants, and draw an arrow from the output column to "project."
3 | Implement & check edge cases | Translate the sketch to RA, push σ and duplicate-reducing π down where valid, and sanity-check with duplicate names and key/FK assumptions.
```

### Validating `σ` and `π` Commutativity

```formula
σ_c(π_A(R))  ≡  π_A(σ_c(R))   iff   every attribute referenced in condition c belongs to A
```

For Q1a (*"Find the `sid`s of sailors who have reserved boat 103"*):
- `π_{sid}(σ_{bid=103}(Reserves))` → **Valid** → `{22, 31, 74}`.
- `σ_{bid=103}(π_{sid}(Reserves))` → **Invalid**, because `π_{sid}` discards `bid` before `σ` can inspect it!

```summary
Always identify only the needed tables, sketch the row-level IDEA first, and commute selection past projection only when every filtered attribute stays in the projection list.
```

## 5. Join vs Cross Product & Pushing Selection Early (Q1 & Q2)

Think of answering Q1 (*"Find the names of sailors who have reserved boat 103"*) three progressively smarter ways:

| Version | Query | Comparisons on S3 (10), R2 (10) | Intermediate Size (Scale Example: `|S|=1000, |R|=2000`) |
| --- | --- | --- | --- |
| `Q1` (Cross product) | `π_{sname}(σ_{S.sid=R.sid ∧ bid=103}(S × R))` | `10 × 10 = 100` (naive) | **2,000,000 rows** (huge space!) |
| `Q2` (Natural join first) | `π_{sname}(σ_{bid=103}(S ⋈ R))` | `10 × 10 = 100` + `10` checks | **≤ 2,000 rows** (`sid` is PK in `S`) |
| `Q3` (Early selection) | `π_{sname}(S ⋈ (σ_{bid=103}(R)))` | `10` + `10 × 3 = 30` + `3` proj | **3 rows** before join on `R2`! |

The teacher's core insight compares **time (comparisons)** and **space (intermediate tuples)**:
- Under naive nested-loop evaluation, `×` and `⋈` perform the **exact same number of comparisons** (`|S| × |R|`).
- However, `⋈` is **drastically better in storage**, because only matching rows survive into the intermediate table!
- From a *data* standpoint, `σ_{equality of all common attrs}(S × R) ≡ S ⋈ R` (differing only in schema because `⋈` drops duplicate common columns). Always confirm `sid` is the **only** common [[Attribute]] before replacing `σ_{S.sid=R.sid}` with `⋈`.

```aside
label: Take Care Note 2 — Early Selection
Always apply selection `σ` as early as possible (before joins or products). Shrinking `R2` from 10 rows to 3 rows cuts the join from 100 comparisons to 30 comparisons and shrinks intermediate memory.
```

You can also express `Q3` step by step using the rename operator `ρ` for readability:
```formula
ρ(Temp1, σ_{bid=103}(Reserves))
ρ(Temp2, Temp1 ⋈ Sailors)
π_{sname}(Temp2)
```

### Worked Walkthrough — Q2a (`sid`s for a Red Boat) & Q2b (Names for a Red Boat)

For **Q2a**, only `Reserves` and `Boats` are needed:
- `Q2`: `π_{sid}(σ_{color='red'}(R ⋈ B))` → `10 × 4 = 40` join comparisons.
- `Q3`: `π_{sid}(R ⋈ (σ_{color='red'}(B)))` → `4` filter checks + `10 × 2 = 20` join comparisons!
- Red boats in `B1`: `102, 104`. Matching `R2` rows: `(22, 102), (22, 104), (31, 102), (31, 104), (64, 102)` → distinct `sid`s = **`{22, 31, 64}`**.

```aside
label: Watch out — Slide Typos Caught in Q2a & Q2b
tone: warn
1. In the handwritten Q2a query `Q3`, the slide wrote `σ_{Bid = Red}(Boat)` — it should be `σ_{color = 'red'}(Boat)`.
2. In the handwritten Q2b trace on S3/R2/B1, the slide missed row 9 of `R2` (`64, 102, 9/8/98`), writing only `[22, 31]` (and `40` comparisons with `Sailors`). The true result is `sid ∈ {22, 31, 64}`, giving `{Dustin, Lubber, Horatio}` (specifically `sid = 64`), with 5 joined rows (`50` comparisons before `π_{sid}`, reduced to `30` after `π_{sid}`)!
```

```summary
Natural join beats Cartesian product on space (not naive comparisons), while pushing selection before join slashes both comparisons and intermediate storage.
```

## 6. Early Projection, Duplicate Elimination & Foreign-Key Assumptions (Q2b, Q3, Q4)

When does inserting an **early projection `π`** actually shrink the number of rows entering the next join? Think of a wedding caterer counting meals: if the same guest RSVPed on 4 separate days for the same meal, keeping only the guest ID deduplicates 4 rows down to 1!

**Rule for Early Projection:** Focus on the attribute joining into the next table (the *focused attribute*) and ask: *can it contain duplicates from the intermediate join?*

### Worked Walkthrough — Q3 (*"Colors of boats reserved by Lubber"*)

Suppose 4 sailors named `Lubber` (`sid = 20, 21, 22, 23`) all reserve boat `B1`, and `sid = 20` reserves `B1` on 3 dates (`10, 11, 12`) — allowed because the [[Primary Key]] of `Reserves` is `(sid, bid, day)`. Without projection, `bid = B1` enters the join with `Boats` 6 times (4 highlighted distinct-sailor rows in the board sketch), even though only **1 tuple** (`B1`) is needed to look up its color!

```formula
Q3 (optimized):  π_{color}( B ⋈ π_{bid}( R ⋈ σ_{sname='Lubber'}(S) ) )
```

On `S3, R2, B1`: Lubber (`sid = 31`) reserved boats `102 (red), 103 (green), 104 (red)` → colors = **`{green, red}`** (note the textbook slide typo spelling it `"gren"`).

Similarly, in **Q2b** (*"Names of sailors who reserved a red boat"*):
```formula
Teacher optimized:    π_{sname}( S ⋈ π_{sid}( R ⋈ σ_{color='red'}(Boats) ) )
Textbook optimized:   π_{sname}( π_{sid}( (π_{bid} σ_{color='red'} Boats) ⋈ Reserves ) ⋈ Sailors )
```
In `R2`, `sid = 22` and `sid = 31` each reserved *two* red boats (`102` and `104`). Projecting `π_{sid}` trims 5 rows `(22, 22, 31, 31, 64)` down to 3 unique rows `(22, 31, 64)` before joining with `Sailors`!

### Worked Walkthrough — Q4 & Q4' (*"At least one boat"*)

- **Q4 (`sid`s):** `π_{sid}(Reserves)` → `{22, 31, 64, 74}`. This skips both `Sailors` and `Boats`, **provided** `Reserves.sid` is a valid [[Foreign Key]] referencing `Sailors.sid` and `Reserves.bid` references `Boats.bid` ([[Referential Integrity]]!).
- **Q4' (`sname`s):**
  - `Q1 = π_{sname}(Sailors ⋈ Reserves)` → `10 × 10 = 100` comparisons.
  - `Q2 = π_{sname}(Sailors ⋈ π_{sid}(Reserves))` → `π_{sid}(Reserves)` has **4 tuples**, so join takes **`10 × 4 = 40` comparisons** (correcting the handwritten `"4 comparison"` slip on the board, which meant 4 tuples). Output: `{Dustin, Lubber, Horatio}`.

```aside
label: Take Care Note 3 — Read Every Constraint
Before simplifying a query by dropping a table (like dropping `Sailors` in Q4), check exactly what is asked (`sid` vs `sname`), what is given, which attributes are [[Primary Key]]s, and which are [[Foreign Key]]s enforcing [[Referential Integrity]].
```

```summary
Projecting down to the join key right before the next join deduplicates repeating tuples and shrinks comparison counts dramatically.
```

## 7. The Classic "OR" vs "AND" Trap & Key vs Non-Key Attributes (Q5 & Q6)

This is the single highest-yield conceptual trap in relational algebra exam questions. Compare Q5 and Q6 side by side on `S3, R2, B1`:

### Q5: Names of Sailors Who Reserved a Red **OR** a Green Boat

Three valid formulations all return **`{Dustin, Horatio, Lubber}`**:
1. **Union of `sname`s:** `π_{sname}(red-sailors) ∪ π_{sname}(green-sailors)` — **works!**
2. **Union of `sid`s, then join `Sailors`:** `π_{sname}((Tempred ∪ Tempgreen) ⋈ Sailors)` — also works and preferred.
3. **Disjunction `∨` inside a single `σ`:** `π_{sname}(S ⋈ π_{sid}(R ⋈ σ_{color='red' ∨ color='green'}(Boats)))` — cleanest and cheapest! (Boats `{102, 103, 104}` → `sid`s `{22, 31, 64, 74}`.)

Why did unioning on non-key `sname` still give the exact right answer? Because projection **distributes over union**:
```formula
π_A(X ∪ Y)  ≡  π_A(X) ∪ π_A(Y)          (ALWAYS TRUE, even if A is NOT a key!)
π_A(X ∩ Y)  ⊆  π_A(X) ∩ π_A(Y)          (EQUALITY can FAIL if A is NOT a key!)
```

### Q6: Names of Sailors Who Reserved a Red **AND** a Green Boat

Two tempting shortcuts **FAIL catastrophically**!

1. **Trap 1 — Single-row `∧` inside `σ`:**
   `π_{sname}(S ⋈ R ⋈ σ_{color='red' ∧ color='green'}(Boats))` → **ALWAYS EMPTY (`∅`)!**
   Same error for `(σ_{color='red'} Boats) ∩ (σ_{color='green'} Boats)`. Why? Because `σ` inspects **one single row** at a time, and `bid` is the [[Primary Key]] of `Boats` — one boat has only one color! No single row can be simultaneously red and green.

2. **Trap 2 — Intersecting on non-key `sname`:**
   `π_{sname}(red-sailors) ∩ π_{sname}(green-sailors)` → **WRONG!**
   - **Teacher's counterexample (`Baburao`):** Suppose `sid = 20` (`Baburao`) reserved a red boat and `sid = 21` (`Baburao`) reserved a green boat. Neither person reserved both, yet `Baburao` wrongly appears in the intersection!
   - **Textbook counterexample (`Horatio` in `S3, R2, B1`):** `Horatio` (`sid = 64`) reserved red boat `102`; `Horatio` (`sid = 74`) reserved green boat `103`. Intersecting on `sname` returns `{Dustin, Lubber, Horatio}` instead of the true answer **`{Dustin, Lubber}`**!

**Correct Q6 Solution — Intersect on Key `sid`, THEN fetch `sname`:**
```formula
ρ(Tempred,   π_{sid}( (σ_{color='red'} Boats) ⋈ Reserves ))     = {22, 31, 64}
ρ(Tempgreen, π_{sid}( (σ_{color='green'} Boats) ⋈ Reserves ))   = {22, 31, 74}
π_{sname}( (Tempred ∩ Tempgreen) ⋈ Sailors )                     = {22, 31} → {Dustin, Lubber}
```

```figure
id: keys_hierarchy
caption: Figure 2 — Only Candidate Keys (and Superkeys) uniquely identify a tuple; intersecting, subtracting, or joining on a non-key attribute like sname merges distinct real-world entities.
```

```aside
label: Take Care Notes 4, 5 & 6 — The Golden Rules
1. Apply the informal row-level IDEA and test your query with a counterexample — especially one where two distinct IDs share the same name!
2. "AND" is often trickier than "OR": single-row `∨` works, single-row `∧` on a key-determined single attribute returns `∅`.
3. Union, intersection, and any join performed on a **non-key [[Attribute]]** *might* produce a wrong answer — though not always (as Q5's union on `sname` proves). Always check!
```

```summary
Never intersect (or subtract) on a non-key attribute like sname; compute set intersection on the primary key sid first, then join to recover names.
```

## 5. Advanced Sailors Queries (`Q7–Q10`) & Classic GATE PYQs (`P.174–276`)

### `Q7` — Sailors Who Reserved at Least Two Boats (`P.174–176`)
Self-join `Reserves` with two aliases `R₁` and `R₂` so each sailor pairs with two **distinct** boat IDs:
```formula
π_{sname}((Sailors ⋈ R₁) ⋈_{R₁.sid = R₂.sid ∧ R₁.bid ≠ R₂.bid} R₂)
```
Enforcing **`R₁.bid ≠ R₂.bid`** (not just `R₁ ≠ R₂`) avoids counting a sailor who booked the same boat on two different dates.

### `Q8` — Sailors Who Reserved Exact One Boat (`P.177–182`)
Think in sets: `Exact one = (At least one) − (At least two)`.
```aside
label: Take Care Note 6 again — non-key difference trap!
tone: warn
If you subtract on **`sname`** instead of **`sid`**, suppose `sid 20 (baburao)` reserved 1 boat and `sid 21 (baburao)` reserved 2 boats: subtracting names wrongly erases `baburao` even though `sid 20` qualifies! Always compute **`(at-least-one sids) − (at-least-two sids)`** on primary key `sid`, then join `Sailors` for `sname`.
```

### `Q9` & `Q10` — Division Queries on `Sailors / Reserves / Boats` (`P.183–194`)
- **`Q9` (all boats):**
  ```formula
  ρ(Tempsids, π_{sid, bid}(Reserves) ÷ π_{bid}(Boats))
  π_{sname}(Tempsids ⋈ Sailors)
  ```
  On `B1, R2, S3`: `Tempsids = {22}` → **`{Dustin}`**.
- **`Q10` (all boats called `Interlake`):**
  ```formula
  ρ(Tempsids, π_{sid, bid}(Reserves) ÷ π_{bid}(σ_{bname='Interlake'}(Boats)))
  π_{sname}(Tempsids ⋈ Sailors)
  ```
  Interlake boats = `{101, 102}`. Both `22` (`Dustin`) and `64` (`Horatio`) reserved `101` and `102` → **`{Dustin, Horatio}`**.

### Key GATE PYQ Patterns (`Lecture 8`, `P.195–276`)
1. **GATE CSE 2019 Q55 (`P.197–202`):** Rewrite `σ_c(P × R)` as theta join `P ⋈_c R`. `A = π_X(P ⋈_{P.Y=R.Y ∧ R.V=V2} R) = {X2}`; `B = π_X(Q ⋈_{Q.Y=R.Y ∧ Q.T>2} R) = {X1}` → `A − B = {X2}` (**1 tuple**).
2. **GATE CSE 2021 S1 Q27 (`P.203–220`):** On `empAge(empNo, age)` (`empNo` key), place two copies side by side!
   - `π_{empNo}(E₁ ⋈_{E₁.age > E₂.age} E₂)` → every employee **strictly older than someone** = **all employees whose age is NOT the minimum** (`C`).
   - Projecting `empNo1` instead gives **all employees NOT maximum** (`P.208`).
   - Replacing `>` with `≠` gives all employees (assuming ≥ 2 distinct ages, `P.206`); replacing with `≥` gives all employees (`P.207`).
   - **Max / Min:** `Max = π_{empNo}(E) − π_{E1.empNo}(E1 ⋈_{E1.age < E2.age} E2)`; `Min = π_{empNo}(E) − π_{E1.empNo}(E1 ⋈_{E1.age > E2.age} E2)`.
   - **Exact one younger (Option B, `P.214–220`):** `(not min) − T`, where `T = π_{E1.empNo}(σ_{E1.age>E2.age ∧ E1.age>E3.age ∧ E2.empNo≠E3.empNo}(E1 × E2 × E3))` *(change `E2.empNo ≠ E3.empNo` to `E2.age ≠ E3.age` if counting distinct younger **ages**).*
3. **GATE CSE 1998 Q1.33 (`P.221–230`):** Union-compatible `R₁(A,B)` and `R₂(C,D)`: `R₁ ⋈_{A=C ∧ B=D} R₂` matches `R₁ ∩ R₂` (**D**) *(textbook note: Navathe/Ullman equijoin keeps duplicate columns `(A,B,C,D)`, whereas Ramakrishnan omits duplicates).*
4. **GATE CSE 1999 Q1.18 / ISRO 2016 Q53 (`P.231–239`):** For `|R|=m`, `|S|=n`: natural join **max = `mn`** (no common attributes OR full matching on common attributes), **min = `0`** (iff ≥ 1 common attribute and zero matching values) → **B**.
5. **GATE CSE 1992 Q13b (`P.240–246`):** Hotels serving snacks Rama likes: `π_{HOTEL}(σ_{CUSTOMER='Rama'}(LIKES) ⋈ SERVES)` — early `σ` cuts `5,000` checks down to `100 + 50`!
6. **GATE CSE 1994 Q3.8 (`P.247–250`):** Minimum `(∪, −)` expression for `R ∩ S`: **`R − (R − S)`** (or `S − (S − R)`) — just **2** operators! Also verify `R − (S − R) = R` and `S − (R − S) = S`.
7. **GATE CSE 1995 Q27 (`P.251–258`):** Push selections before joins for `BOOK`/`AUTHOR`/`PUBLISHER`: (A) `π_{PNAME}(PUBLISHER)`, (B) `π_{all AUTHOR}((σ_{PNAME='TECHNICAL PUBLISHERS'}(BOOK)) ⋈ AUTHOR)`, (C) `π_{ANAME}((σ_{PCITY='Madras'}(PUBLISHER)) ⋈ BOOK)`.
8. **GATE CSE 2001 Q1.24 (`P.259–272`):** On graph `Adj(X, Y)`, **reachability** (**D**) cannot be written as a **constant-length** RA query because its join count scales with the graph diameter (`O(n)`, up to `n − 1` joins). Fixed-length queries **are** constant: neighbors (`π_Y(σ_{X=a₁}(Adj))`), self-loops (`π_X(σ_{X=Y}(Adj))`), and cycles of length < 3 (self-loops `∪` length-2 cycles via `A₁ × A₂`). Note: **diameter ≠ longest simple path**!
9. **Cardinality Bounds HW (`P.273`):** For integer `R1(X,Y)` (`t₁ > 0`), `R2(X,Y)` (`t₂ > 0`):
   - `R1 ∪ R2`: min `max(t₁, t₂)`, max `t₁ + t₂`
   - `R1 ∩ R2` (and `R1 ⋈ R2`, no NULLs): min `0`, max `min(t₁, t₂)`
   - `R1 − R2`: min `max(0, t₁ − t₂)`, max `t₁`
10. **GATE CSE 2005 Q30 (`P.274`):** Always `r ⊆ π_{ABC}(r) ⋈ π_{AD}(r) = s`. If decomposition is **lossy**, spurious tuples appear, so **`r ⊂ s`** (**C**).
11. **GATE CSE 2010 Q43 (`P.275`):** `R(A,B,C)` (200 rows), `S(B,D,E)` (100 rows), FDs `B → A` and `A → C`. By transitivity `B → C`, so **`B` is a candidate key of `R`**. Every tuple of `S` matches **at most 1** tuple of `R`, capping `|R ⋈ S|` at `|S|` = **`100`** (**A**)!
12. **GATE CSE 2015 S2 Q32 (`P.276`):** `R1(A,B) = {(1,5), (3,7)}`, `R2(A,C) = {(1,7), (4,9)}`. Full natural outer join `R1 ⟗ R2` = `{(1,5,7), (3,7,null), (4,null,9)}` = `{e, f, g}` — does NOT contain `a, b, c, d` (**C**).

```summary
Use self-joins for "at least two", subtract on PKs for "exact one", use ÷ for "all", push σ early, check FDs for join-size bounds (B→A, A→C ⇒ key!), and remember reachability is not constant-length in pure RA.
```
