## 1. Where Division & Outer Join Fit in Relational Algebra

Before diving into new symbols, look at the roadmap of Relational Algebra laid out at the start of the lecture:

1. Basic Operators — Selection (`σ`), Projection (`π`), Cartesian Product (`×`), Set Difference (`-`), Union (`∪`), Rename (`ρ`)
2. Derived Operators — Intersection (`∩`), Joins (`⋈`, `⟕`, `⟖`, `⟗`), Division (`÷` or `/`)
3. Writing Queries
4. Understanding Queries
5. GATE Questions

Both **Division** and **Outer Join** are derived operators: they add convenience and expressive clarity, not extra theoretical power. Every expression using division or outer join can be rewritten purely using basic operators (plus natural join as shorthand for outer joins).

```aside
label: Lecture scope note
This lecture builds the complete mathematical machinery for **Division** (intuition, Healy's formula, generalized formula, Maier's intersection formula, cardinality bounds, and empty-table edge cases) and **Outer Join** (dangling tuples, left/right/full outer joins, join taxonomy, basic-operator rewriting, and multi-table query evaluation).
```

```summary
Division answers "for every value in S" queries, and Outer Join preserves unmatched (dangling) tuples using NULL padding — both are derived operators built from basic Relational Algebra primitives.
```

## 2. Division Intuition — "Pairs With Every Value of S"

### Intuition / Analogy
Suppose a school tracks which kids play which games in a [[Relation]] `R(Kid, Game)`, and keeps a target list of required games in `S(Game)`. You want to answer: **"Which kids play ALL the games listed in S?"**

Normal joins cannot answer "for ALL" directly because a join only checks whether a kid plays *at least one* matching game. Division (`R ÷ S` or `R / S`) captures the universal quantifier ("for every"): keep only those kids who are paired with **every** game present in `S`.

### Formal Rule
Let `r(R)` and `s(S)` be two [[Relation]]s with `S ⊂ R` (every [[Attribute]] of `S` also appears in `R`). For the two-column case `R(A, B)` and `S(B)` where `B` shares the same [[Domain]] in both [[Relation]]s:

```formula
R ÷ S = { (a) | a ∈ π_A(R)  and  ∀b ∈ S, (a, b) ∈ R }
```

Equivalently, in textbook quotient form (where `T = R - S` denotes the remaining [[Attribute]]s):

```formula
Given r(R) and s(S) with S ⊂ R:
r ÷ s is the largest relation t(R - S) such that t × s ⊆ r
```

Think of the "set-containment" check: for each `a` value in the first column of `R`, collect the set of all `b` values paired with `a`. If that set is a **superset** of `S` (`S ⊆ { b | (a, b) ∈ R }`), then `a` belongs in `R ÷ S`. Extra `b` values played by `a` that do not appear in `S` do not hurt — `a` simply must cover *at least* every value in `S`.

```aside
label: Watch out.
tone: warn
The abstract rule "largest `t(R - S)` such that `t × s ⊆ r`" has a subtle edge case when `s = ∅`: mathematically, `t × ∅ = ∅ ⊆ r` holds for *every* possible tuple over `Dom(R - S)`! Relational Algebra implementations restrict candidate tuples to the active domain `π_{R-S}(r)`, which makes `r ÷ ∅ = π_{R-S}(r)` whenever `r ≠ ∅`, and `∅` whenever `r = ∅`.
```

### Worked Walkthrough
Start with the classic binary [[Relation]]s `R(Kid, Game)` and `S(Game)`:

```schema
name: R
tag: dividend
cols: Kid | Game
a | 1
a | 2
b | 2
```

```schema
name: S
tag: divisor
cols: Game
1
2
```

- Check kid `a`: games played = `{1, 2}`. Is `{1, 2} ⊆ {1, 2}`? Yes → keep `a`.
- Check kid `b`: games played = `{2}`. Is `{1, 2} ⊆ {2}`? No (missing game `1`) → drop `b`.

```schema
name: R ÷ S
tag: quotient Q(Kid)
cols: Kid
a
```

Notice how the divisor [[Attribute]] `Game` disappears: `R(Kid, Game) ÷ S(Game) = Q(Kid)`.

```summary
Division `R(A, B) ÷ S(B)` returns every `A` value in `R` whose paired `B`-set contains all `B` values in `S`; extra values in `R` outside `S` are ignored.
```

## 3. Healy's Division — "All Minus Disqualified"

### Intuition / Analogy
Basic Relational Algebra has no "for all" (`∀`) operator. How do you express "kids who play ALL games in `S`" using only basic operators? Flip the question around using a double negative:

- **Target:** Kids who play **every** game in `S`.
- **Opposite:** Kids who fail to play **at least one** game in `S`.
- **Subtract:** `All kids in R  −  Kids who do NOT play some game in S`.

To find who skipped a game, imagine an **ideal world** where *every* kid plays *every* game in `S` (`π_Kid(R) × S`). Now erase **reality** (`R`). Whatever pairs survive in `(ideal − reality)` are the exact `(Kid, Game)` absences — kid `k` did **not** play game `g`! Projecting `Kid` gives every disqualified kid.

### Formal Rule (Definition 2 — Healy's Division)
For `r₁(A, B)` and `r₂(B)`:

```formula
r₁ ÷ r₂ = π_A(r₁) − π_A( (π_A(r₁) × r₂) − r₁ )
```

Healy's implementation uses **only 3 basic operators**: Projection (`π`), [[Cartesian Product]] (`×`), and Set Difference (`-`).

```steps
1 | π_Kid(R) | Collect every distinct candidate kid appearing in R.
2 | π_Kid(R) × S | Build the ideal world: all possible (Kid, S.Game) pairs.
3 | T = (π_Kid(R) × S) − R | Subtract reality: keep (Kid, Game) pairs where Kid does NOT play that S.Game.
4 | π_Kid(T) | Disqualified kids: every kid who fails to play at least one game in S.
5 | π_Kid(R) − π_Kid(T) | Subtract disqualified kids from all kids → kids who play ALL games in S.
```

### Worked Walkthrough
Re-run the exact slide instance `R(Kid, Game)` and `S(Game)` step by step:

**Step 1 — All kids:** `π_Kid(R) = {(a), (b)}`.

**Step 2 — Ideal world (`π_Kid(R) × S`):**

```schema
name: π_Kid(R) × S
tag: 2 × 2 = 4 tuples
cols: Kid | Game
a | 1
a | 2
b | 1
b | 2
```

**Step 3 — Missing pairs (`T = (π_Kid(R) × S) − R`):**

Subtract `R = {(a, 1), (a, 2), (b, 2)}`. Only one pair fails to appear in `R`:

```schema
name: T = (π_Kid(R) × S) − R
tag: missing pairs
cols: Kid | Game
b | 1
```

Reading `T` in English: kid `b` does **not** play game `1`.

**Step 4 — Disqualified kids:** `π_Kid(T) = {(b)}` (kids who do not play some `S.game`).

**Step 5 — Final quotient:** `π_Kid(R) − π_Kid(T) = {(a), (b)} − {(b)} = {(a)} = R ÷ S`.

### Sub-expression Checkpoint
Be ready to interpret any partial piece of Healy's formula in exam questions:

| Expression | Meaning on `R(Kid, Game); S(Game)` |
| --- | --- |
| `π_Kid(R) × S` | All possible `(Kid, S.game)` pairs |
| `(π_Kid(R) × S) − R` | Pairs `(kᵢ, gⱼ)` where kid `kᵢ` does NOT play `S.game` `gⱼ` |
| `π_Kid((π_Kid(R) × S) − R)` | All kids who do NOT play some `S.game` (disqualified) |
| `π_Kid(R) − π_Kid((π_Kid(R) × S) − R)` | All kids who play ALL `S.game`s (`R ÷ S`) |

```aside
label: Watch out.
tone: warn
When taking the set difference `M − R`, both sides must be **union-compatible** — matching [[Attribute]] count, compatible [[Domain]]s, and aligned column order! If the dividend is `R(A, B)` and the divisor is `S(A)` (first column instead of second), write `S × π_B(R)` instead of `π_B(R) × S` so the column order matches `R(A, B)`:
`R(A, B) ÷ S(A) = π_B(R) − π_B((S × π_B(R)) − R)`.
```

```summary
Healy's formula computes `R ÷ S = π_A(R) − π_A((π_A(R) × S) − R)` using only `π`, `×`, and `−`: build every required pair, subtract reality to catch absences, disqualify those `A` values, and keep the rest.
```

## 4. Generalized Division Formula

### Intuition / Analogy
Real schemas rarely have just two columns. A student may be identified by `(RollNo, Branch)` and required courses by `(Dept, CourseNo)`. The logic of "all minus disqualified" does not change at all — simply treat the remaining [[Attribute]]s `R − T` as one composite group and the divisor [[Attribute]]s `T` as the other.

### Formal Rule
For any dividend `r(R)` and divisor `t(T)` with `T ⊂ R`, the quotient has schema `Q(R − T)`:

```formula
r(R) ÷ t(T) = Q(R − T)
r ÷ t = π_{R−T}(r) − π_{R−T}( (π_{R−T}(r) × t) − r )
```

*(Ensure columns of `π_{R−T}(r) × t` are aligned with the column order of `r` before subtracting `r`, or reorder with `π`.)*

### Worked Walkthrough — Three Schema Shapes from the Slides

1. **Multi-attribute divisor on the left:** `R(A, B, C, D) ÷ S(A, B) = Q(C, D)`.
   - Kept attributes: `R − S = (C, D)`.
   - Formula (order aligned to `(A, B, C, D)`): `π_{C,D}(R) − π_{C,D}((S × π_{C,D}(R)) − R)`.
   - Note: an annotation on one slide accidentally dropped `B` and wrote `R(A, C, D) ÷ S(A, B)`, which would be invalid because `B ∉ R`. Always verify `S ⊂ R` before dividing!
2. **General `n` and `m` columns:** `R(A₁, A₂, …, Aₙ, B₁, B₂, …, Bₘ) ÷ S(B₁, B₂, …, Bₘ) = Q(A₁, A₂, …, Aₙ)`.
   - Let `A = {A₁, …, Aₙ}` and `B = {B₁, …, Bₘ}`.
   - Formula: `π_A(R) − π_A((π_A(R) × S) − R)`.
3. **Why invalid divisions fail:** If `S` contains *any* [[Attribute]] not present in `R` (for instance `r(P, B, R) ÷ s(B, A, C)` where `A, C ∉ r`), division is undefined because `S ⊄ R`.

```summary
For any `r(R) ÷ t(T)` with `T ⊂ R`, replace single attributes `A` and `B` in Healy's formula with attribute sets `R − T` and `T`, aligning column order before the set difference `−`.
```

## 5. Maier's Division — The Intersection Method

### Intuition / Analogy
Instead of subtracting disqualified kids, think positively game by game. Suppose the school requires games `g₁` and `g₂`.
- Write down `K₁`: everyone who plays `g₁`.
- Write down `K₂`: everyone who plays `g₂`.
- Who plays **both** `g₁` and `g₂`? Simply the overlap `K₁ ∩ K₂`!

For any number of required games `b₁, b₂, …, bₘ ∈ S`, a kid plays every game in `S` if and only if they belong to **every** individual list `Aᵢ`.

### Formal Rule (Definition 3 — Maier's Division)
For `r₁(A, B)` and non-empty `r₂(B)`:

```formula
For each bᵢ ∈ r₂:  Aᵢ = π_A( σ_{B = bᵢ}(r₁) )
r₁ ÷ r₂ = ⋂_{t ∈ r₂} π_A( σ_{B = t}(r₁) )
```

Maier's implementation uses Selection (`σ`), Projection (`π`), and Intersection (`∩`).

```aside
label: Healy vs. Maier — key distinction
Healy's expression `π_A(r₁) − π_A((π_A(r₁) × r₂) − r₁)` is a **fixed-length Relational Algebra query** that works for any `r₂` — even empty `r₂ = ∅`! Maier's expression `⋂_{t ∈ r₂}` depends on enumerating the rows of the specific instance `r₂`, so it cannot be written as one static query independent of `|r₂|`, and an empty intersection requires specifying a universe (`π_A(r₁)`).
```

### Worked Walkthrough 1 — Kids & Games (`K₁ ∩ K₂`)
From the lecture's `R(Kid, Game)` and `S(Game) = {g₁, g₂}` demonstration:
- `K₁ = π_Kid(σ_{Game = g₁}(R)) = {1, 2, 3}` (kids playing `g₁`)
- `K₂ = π_Kid(σ_{Game = g₂}(R)) = {1, 3}` (kids playing `g₂`)
- `R ÷ S = K₁ ∩ K₂ = {1, 2, 3} ∩ {1, 3} = {1, 3}`.

Kid `2` plays `g₁` but misses `g₂`, so `2` drops out of the intersection.

### Worked Walkthrough 2 — `R(A, B)` and `S(B) = {b₁, b₂}`
In the second slide walkthrough, `S(B)` holds `{b₁, b₂}` while `R(A, B)` pairs `A` values with `b₁`, `b₂`, and also an extra value `b₃ ∉ S`:
- `A₁ = π_A(σ_{B = b₁}(R)) = {1, 2, 3}` (all `A` values paired with `b₁`)
- `A₂ = π_A(σ_{B = b₂}(R)) = {1, 2, 4}` (all `A` values paired with `b₂`)
- `b₃` is ignored because `b₃ ∉ S`.
- `R ÷ S = A₁ ∩ A₂ = {1, 2, 3} ∩ {1, 2, 4} = {1, 2}`.

Think of a Venn diagram of sets `A₁, A₂, A₃, A₄` (one per value in `S`): `R ÷ S` is the exact central region where **all** circles overlap.

```summary
Maier's division finds `Aᵢ = π_A(σ_{B=bᵢ}(R))` for every `bᵢ ∈ S` and intersects them all (`⋂ Aᵢ`) — super fast for hand-solving GATE problems!
```

## 6. Division Cardinality & Empty-Table Edge Cases

### Intuition / Analogy
Suppose `R` is a set of `(Kid, Game)` entries with `|R| = n` rows total, and `S` requires `|S| = m` distinct games. Every kid who makes it into the winner's list `R ÷ S` must hold a "full ticket" of `m` separate rows inside `R`. With only `n` rows to spend in total, how many full tickets of size `m` can possibly fit? At most `⌊n / m⌋`!

### Formal Rules — All Three Cases

| Case | Condition | Value of `R ÷ S` | Min `\|R ÷ S\|` | Max `\|R ÷ S\|` |
| --- | --- | --- | --- | --- |
| Both non-empty | `\|R\| = n ≥ 1`, `\|S\| = m ≥ 1` | Qualifying `A` values | `0` | `⌊n / m⌋` |
| Empty divisor | `\|R\| = n ≥ 1`, `\|S\| = 0` (`S = ∅`) | `π_A(R)` (all unique `A` in `R`) | `1` | `n` |
| Empty dividend | `\|R\| = 0` (`R = ∅`), any `\|S\| ≥ 0` | `∅` | `0` | `0` |

### Worked Walkthroughs

**Case 1 — Both non-empty (`|R| = 7`, `|S| = 3`):**
- **Minimum `0`:** Happens whenever no kid plays all games in `S` (e.g., every kid skips at least one game).
- **Maximum `⌊|R| / |S|⌋`:** Consider `S = {a, b, c}` (`|S| = 3`) and `R`:

```schema
name: R
tag: 7 tuples
cols: Kid | Game
1 | a
1 | b
1 | c
2 | a
2 | b
2 | c
3 | a
```

- Kid `1` consumes 3 tuples (`a, b, c`) → in `R ÷ S`.
- Kid `2` consumes 3 tuples (`a, b, c`) → in `R ÷ S`.
- Kid `3` gets the leftover 1 tuple (`a`) → not in `R ÷ S`.
- Result: `|R ÷ S| = 2 = ⌊7 / 3⌋`.
- Proof: Because `R` is a set (no duplicate rows), each `a ∈ R ÷ S` requires `|S|` distinct tuples in `R`, so `|R ÷ S| × |S| ≤ |R|`, giving `|R ÷ S| ≤ ⌊|R| / |S|⌋`. (Note: if `R` also has extra attributes beyond `A ∪ S`, duplicates on `(A, S)` could collapse only on projection, so for exact schema `R(A, B) ÷ S(B)` with set semantics, `⌊|R| / |S|⌋` is tight!)

**Case 2 — Empty divisor (`S = ∅`, `|R| = n ≠ 0`):**
Evaluate via Healy's formula step by step:
1. `π_A(R) × ∅ = ∅` (since `|X × ∅| = |X| × 0 = 0`).
2. `∅ − R = ∅`.
3. `π_A(∅) = ∅`.
4. `R ÷ ∅ = π_A(R) − ∅ = π_A(R)`.

So `|R ÷ ∅| = |π_A(R)|` = number of **distinct `A` values** in `R`:
- **Min = `1`:** All `n` tuples share the same `A` value (e.g., `(1, a), (1, b), (1, c)`).
- **Max = `n`:** All `n` tuples have distinct `A` values.

Intuitively, "vacuous truth": no kid can fail to play a game from an empty required list `∅`, so zero kids are disqualified!

**Case 3 — Empty dividend (`R = ∅`, `S` anything — empty or non-empty):**
1. `π_A(∅) = ∅`.
2. `(∅ × S) − ∅ = ∅`.
3. `R ÷ S = ∅ − ∅ = ∅`.

So `|R ÷ S| = 0` always when `R = ∅` — **even if `S = ∅` too!**

```aside
label: Watch out.
tone: warn
For `R = ∅` and `S = ∅`, many students think "anything divided by empty is all values" or "0/0 is undefined." Under Healy's formula, `π_A(∅) = ∅`, so `∅ ÷ ∅ = ∅` cleanly with cardinality `0`!
```

```summary
For non-empty `R, S`, `0 ≤ |R ÷ S| ≤ ⌊|R| / |S|⌋`. When `S = ∅` and `R ≠ ∅`, `R ÷ ∅ = π_A(R)` (size `1` to `|R|`). When `R = ∅`, `R ÷ S = ∅` (size `0`) for any `S`.
```

## 7. Join Taxonomy & Cartesian Product

### Intuition / Analogy
Think of joins as a family tree of ways to combine two tables side by side. At the base sits the **[[Cartesian Product]]** (pair every row of left with every row of right). Inner joins filter those pairs to matching rows only; outer joins rescue the unmatched rows so information is not lost.

### Join Family Overview

| Category | Operator | Symbol | Condition / Behavior |
| --- | --- | --- | --- |
| Cross Join | [[Cartesian Product]] | `R × S` | Pairs every tuple of `R` with every tuple of `S`; no predicate |
| Inner Join | Conditional (Theta) Join | `R ⋈_θ S` | Keeps pairs matching arbitrary comparator `θ` (`=`, `<`, `≤`, `>`, `≥`, `≠`) |
| Inner Join | Equi Join | `R ⋈_= S` | Special theta join using **only `=`**; keeps *both* joined columns |
| Inner Join | [[Natural Join]] | `R ⋈ S` | Equi join on **all common [[Attribute]]s**, keeping each common column **once** |
| Outer Join | Left Outer Join | `R ⟕ S` | Matches + dangling tuples of `R` padded with [[NULL]] |
| Outer Join | Right Outer Join | `R ⟖ S` | Matches + dangling tuples of `S` padded with [[NULL]] |
| Outer Join | Full Outer Join | `R ⟗ S` | Matches + dangling tuples of **both** `R` and `S` padded with [[NULL]] |

*(Note: on one lecture slide, Cross Join is listed beneath the "Outer Joins" heading alongside Left/Right/Full before being defined separately. In standard textbooks, Cross Join is its own category — neither an inner join nor an outer join — because it applies no matching condition and inserts no [[NULL]] padding.)*

### Formal Rules for [[Cartesian Product]] & [[Natural Join]]

```formula
Cartesian Product: R₁ × R₂
  Schema:      A(R₁) ∪ A(R₂)   (qualified as R₁.X, R₂.X on overlapping names)
  Cardinality: |R₁| × |R₂|

Natural Join Special Cases:
  1. R(A, B, C, D) ⋈ S(A, C, E)  →  Schema (A, B, C, D, E)   [R ∪ S, common A, C once]
  2. R(A, B, C)    ⋈ S(D, E)     →  R × S                    [no common attributes!]
  3. R(A, B)       ⋈ S(A, B)     →  R ∩ S                    [all attributes common, no NULLs]
```

```aside
label: Key rule — no common attributes
If `R` and `S` share **no common [[Attribute]]s**, then `R ⋈ S = R × S`! Every pair satisfies the empty conjunction (vacuously true), so `|R ⋈ S| = |R| × |S|`. Furthermore, when both `R` and `S` are non-empty, zero tuples dangle, so `R ⟕ S = R ⟖ S = R ⟗ S = R × S` too! (Only if one table is empty do outer joins differ from `R × S`.)
```

### Worked Walkthrough — 3-Way [[Natural Join]] Associativity (`P`, `<`, `Q`)
Here `<` is simply the *name* of a binary [[Relation]] storing age pairs `(Age1, Age2)`:

```schema
name: P
cols: Name1 | Age1
A | 50
B | 55
C | 60
```

```schema
name: <
cols: Age1 | Age2
50 | 55
50 | 60
55 | 60
```

```schema
name: Q
cols: Age2 | Name2
50 | E
55 | F
55 | G
```

- `P ⋈ Q`: No common [[Attribute]]s → full `3 × 3 = 9`-row [[Cartesian Product]]!
- `P ⋈ <`: Join on `Age1` → 3 rows: `(A, 50, 55), (A, 50, 60), (B, 55, 60)`.
- `< ⋈ Q`: Join on `Age2` → 2 rows: `(50, 55, F), (50, 55, G)`.
- `(P ⋈ <) ⋈ Q = P ⋈ (< ⋈ Q)`: **2 rows**: `(A, 50, 55, F)` and `(A, 50, 55, G)`.

Because [[Natural Join]] is **associative**, both parenthesizations produce the same answer — and joining through `<` first avoids blowing up into a 9-row cross product!

```summary
Every join builds on `R × S`: Theta allows any comparator, Equi allows only `=`, Natural Join collapses common columns (turning into `R × S` if disjoint or `R ∩ S` if identical schemas), and Outer Joins rescue unmatched rows with [[NULL]].
```

## 8. Dangling Tuples & The Three Outer Joins

### Intuition / Analogy
Suppose `R` lists students' phone numbers and `S` lists students' emails. If you run a [[Natural Join]] (`R ⋈ S`), any student who has a phone number but no email — or an email but no phone number — **vanishes silently**! Those orphaned rows are called **dangling tuples**.

**Outer Join** acts as a safety net: keep every matched row just like an inner join, and **also rescue dangling tuples** by filling the missing side's columns with [[NULL]].

### Formal Rules
Let `J = R ⋈ S` be the matching rows.
- **Dangling tuple of `R`:** a tuple `t ∈ R` that matches **no** tuple in `S`.
- **Dangling tuple of `S`:** a tuple `u ∈ S` that matches **no** tuple in `R`.
- **`R ⟕ S` (Left Outer Join):** `J` + dangling tuples of `R` padded with [[NULL]] for `S`'s columns.
- **`R ⟖ S` (Right Outer Join):** `J` + dangling tuples of `S` padded with [[NULL]] for `R`'s columns.
- **`R ⟗ S` (Full Outer Join):** `J` + dangling tuples of **both** `R` and `S` padded with [[NULL]].

```aside
label: Semantics of NULL
[[NULL]] signifies that a value is **unknown or does not exist**. In Relational Algebra join/selection definitions, comparisons involving [[NULL]] fail to match (roughly speaking, evaluate to false; more precisely in SQL 3-valued logic, they evaluate to `UNKNOWN` and are filtered out by `WHERE` / `JOIN ON`).
```

### Worked Walkthrough 1 — `R(name, phone)` and `S(name, email)`

```schema
name: R
cols: name | phone
A | B
C | D
```

```schema
name: S
cols: name | email
A | F
G | H
```

`(C, D)` is a dangling tuple of `R`; `(G, H)` is a dangling tuple of `S`.

| Join Type | Output Rows `(name, phone, email)` | Count |
| --- | --- | --- |
| `R ⋈ S` (Natural) | `(A, B, F)` | 1 |
| `R ⟕ S` (Left Outer) | `(A, B, F)`, `(C, D, NULL)` | 2 |
| `R ⟖ S` (Right Outer) | `(A, B, F)`, `(G, NULL, H)` | 2 |
| `R ⟗ S` (Full Outer) | `(A, B, F)`, `(C, D, NULL)`, `(G, NULL, H)` | 3 |

### Worked Walkthrough 2 — `Anonymous patient P` & `Anonymous occupation O`

```schema
name: P
tag: Anonymous patient
cols: age | zip | disease
54 | 99999 | heart
20 | 44444 | flue
33 | 66666 | lung
```

```schema
name: O
tag: Anonymous occupation
cols: age | zip | job
54 | 99999 | lawyer
20 | 44444 | cashier
```

Common [[Attribute]]s: **`(age, zip)`** (both must match!).
- `(33, 66666, lung)` is a **dangling tuple of `P`**.
- `O` has **NO dangling tuples** (both rows match `P`).

- **`P ⟕ O`:** `(54, 99999, heart, lawyer)`, `(20, 44444, flue, cashier)`, `(33, 66666, lung, NULL)`.
- **`P ⟖ O`:** `(54, 99999, heart, lawyer)`, `(20, 44444, flue, cashier)` — identical to `P ⋈ O` because `O` has no dangling tuples!

*(Note: the slide table prints `flue` verbatim rather than `flu`; we preserve the exact slide spelling.)*

### Worked Walkthrough 3 — `instructor1` & `teaches1` (Korth Classic)

```schema
name: instructor1
cols: ID | name | dept_name
10101 | Srinivasan | Comp. Sci.
12121 | Wu | Finance
15151 | Mozart | Music
```

```schema
name: teaches1
cols: ID | course_id
10101 | CS-101
12121 | FIN-201
76766 | BIO-101
```

Common [[Attribute]]: `ID`. Dangling in `instructor1`: `15151 (Mozart)`. Dangling in `teaches1`: `76766 (BIO-101)`.

- **`instructor ⋈ teaches`:** 2 rows (`10101`, `12121`).
- **`instructor ⟕ teaches`:** 3 rows — adds `(15151, Mozart, Music, null)`.
- **`instructor ⟖ teaches`:** 3 rows — adds `(76766, null, null, BIO-101)`.
- **`instructor ⟗ teaches`:** 4 rows — adds **both** `(15151, Mozart, Music, null)` and `(76766, null, null, BIO-101)`.

```summary
A dangling tuple has no match in the opposite table. Left (`⟕`) keeps left's dangling tuples, Right (`⟖`) keeps right's, and Full (`⟗`) keeps both — padding missing columns with [[NULL]].
```

## 9. Expressing Outer Joins Using Basic Operators

### Intuition / Analogy
To build `r ⟕ s` without a dedicated outer-join button:
1. Run the normal join `r ⋈ s` to get all matched tuples.
2. Find which rows of `r` actually matched (`π_R(r ⋈ s)`).
3. Subtract those winners from `r` to isolate the dangling tuples of `r`: `r − π_R(r ⋈ s)`.
4. Glue a single dummy tuple of [[NULL]]s onto each dangling tuple (via `×`), matching the column schema of `S − R`.
5. Union (`∪`) those padded rows with the matched rows from step 1!

### Formal Rules
Let `r(R)` and `s(S)` have common attributes `R ∩ S`. Let `N_{S−R} = {(null, …, null)}` be a single tuple with `|S − R|` nulls, and `N_{R−S}` have `|R − S|` nulls.

```formula
Left Outer Join:
  r ⟕ s = (r ⋈ s) ∪ ( (r − π_R(r ⋈ s)) × {(null, …, null)} )

Right Outer Join:
  r ⟖ s = (r ⋈ s) ∪ ( {(null, …, null)} × (s − π_S(r ⋈ s)) )
  (with columns aligned to the schema R ∪ S of r ⋈ s)

Full Outer Join:
  r ⟗ s = (r ⟕ s) ∪ (r ⟖ s)
```

```aside
label: Watch out — operator precedence typo on slide!
tone: warn
The original lecture slide prints `r ⟕ s` as `(r ⋈ s) ∪ (r − Π_R(r ⋈ s) × {(null, ..., null)})`, omitting the parentheses around `(r − Π_R(r ⋈ s))`. Because `×` binds tighter than `−`, the unparenthesized version would multiply *before* subtracting — giving a schema mismatch! Always wrap `(r − π_R(r ⋈ s))` in parentheses before crossing with `{(null, …, null)}`.
```

### Worked Walkthrough — Tracing `R(name, phone) ⟕ S(name, email)`
1. `r ⋈ s = {(A, B, F)}`.
2. `π_R(r ⋈ s) = {(A, B)}`.
3. `r − π_R(r ⋈ s) = {(A, B), (C, D)} − {(A, B)} = {(C, D)}`.
4. `{(C, D)} × {(NULL)} = {(C, D, NULL)}`.
5. Union: `{(A, B, F)} ∪ {(C, D, NULL)} = {(A, B, F), (C, D, NULL)}`. Exact match!

*(For conditional outer join `r ⟕_θ s`, replace `r ⋈ s` with `r ⋈_θ s` and pad with `|S|` nulls since `θ`-join keeps both tables' columns!)*

```summary
Left outer join equals `(r ⋈ s) ∪ ((r − π_R(r ⋈ s)) × {(null, …, null)})` — always parenthesize `(r − π_R(r ⋈ s))` before applying `×`.
```

## 10. Multi-Attribute Joins, SQL Mapping & Common Exam Traps

### Trap 1 — Natural Join Matches ALL Common Attributes
On `R₁(ID, A, B)` and `R₂(ID, B, D, E)`:
- `(2, A2, B3)` and `(2, B99, D2, E2)` share `ID = 2`, **yet do NOT match in `R₁ ⋈ R₂`** because `B3 ≠ B99`!
- Only `(0, A0, B0)` and `(0, B0, D0, E0)` match on **both** `ID` and `B` → `R₁ ⋈ R₂ = {(0, A0, B0, D0, E0)}`.
- By contrast, `R₁ ⟕_{R₁.ID = R₂.ID} R₂` joins on `ID` alone, so row `2` *does* match, producing `(2, A2, B3, 2, B99, D2, E2)` — and keeping **both** `ID` columns and **both** `B` columns!

### Trap 2 — Set Operations & Union Compatibility
- `R₁(ID, A, B) ∩ R₂(ID, B, D, E)` is **invalid** (degree 3 ≠ degree 4).
- `r(P, B, R) − s(B, A, C)` is **invalid** (column types `(int, char, int)` vs `(char, int, int)` conflict even positionally).
- `T₁(P, R, C) ∩ T₂(A, B, C)` and `π_{P,R}(r) ∩ π_{A,C}(s)`:
  - **Strict named Relational Algebra** (requires identical column names): **invalid**.
  - **Positional / SQL convention** (requires equal [[Degree]] and compatible positional [[Domain]]s): **valid**! E.g., SQL `SELECT * FROM T1 INTERSECT SELECT * FROM T2` returns `{(10, b, 6)}` with headers from `T₁`.

### Trap 3 — Projection `π` Duplicates: RA vs. SQL
Relational Algebra is **set-based**: `π_{A,B}(T₂)` eliminates duplicates (`{(10, b), (25, c)}`, 2 rows). SQL is **bag-based** by default: you must write `SELECT DISTINCT A, B FROM T2;` — omitting `DISTINCT` returns 4 rows and loses marks!

### Trap 4 — Equi Join vs. Natural Join in SQL
| RA Expression | SQL Translation | Column Count (if `T₁(P,R,C), T₂(A,B,C)`) |
| --- | --- | --- |
| `σ_{A=10}(T₂)` | `SELECT * FROM T2 WHERE A = 10;` | 3 |
| `π_{A,B}(T₂)` | `SELECT DISTINCT A, B FROM T2;` | 2 |
| `T₁ ⋈_{T₁.C = T₂.C} T₂` | `SELECT * FROM T1 JOIN T2 ON T1.C = T2.C;` | 6 (both `C` kept!) |
| `T₁ ⋈ T₂` | `SELECT * FROM T1 NATURAL JOIN T2;` | 5 (one `C`!) |
| `T₁ ⟕_{T₁.C = T₂.C} T₂` | `SELECT * FROM T1 LEFT OUTER JOIN T2 ON T1.C = T2.C;` | 6 (both `C` kept!) |
| `T₁ × T₂` | `SELECT * FROM T1 CROSS JOIN T2;` | 6 |

### Trap 5 — Conditional Join Predicates & String Comparisons
- Always check **every** conjunct in `σ_{c₁ ∧ c₂}`! On `R(7,1,5)` and `S(1,5,6)`, `R.B = S.B` passes (`1 = 1`), yet `A < D` fails (`7 < 6` is false).
- String comparisons like `b ≥ c` compare **lexicographically** (`'Saoirse' ≥ 'Ronan'` is true because `'S' > 'R'`, while `'Daniel' ≥ 'Day-Lewis'` is false because `'n' < 'y'`).
- A right outer join `R ⟖ S` produces **zero** [[NULL]] rows whenever every join-key value in `S` already appears in `R` (e.g., `S` has `{U101, U103, U104}`, all present in `R`).

```summary
Before computing any join or set operation, check (1) common attributes vs. explicit `θ` predicate, (2) union compatibility (named vs. positional), (3) `DISTINCT` in SQL for `π`, and (4) whether the outer-joined side actually has any dangling tuples.
```
