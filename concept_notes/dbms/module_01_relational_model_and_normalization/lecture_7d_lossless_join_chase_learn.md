## 1. Decomposition & Attribute Preservation

Imagine tearing a giant master ledger into two or three smaller notebooks so each notebook stores one clean topic without repeating facts. You can only call that split valid if **every column from the master ledger shows up in at least one notebook**—otherwise, some columns vanish before you even start saving data.

In relational design, a **decomposition** splits a [[Relation]] schema R = {A1, A2, …, An} into a collection of subrelations ρ = {R1, R2, …, Rk} (not necessarily disjoint) to eliminate redundancy and anomalies while moving toward [[Third Normal Form|3NF]] or [[Boyce-Codd Normal Form|BCNF]].

```formula
Valid decomposition of R into ρ = {R1, R2, …, Rk}:
1. Each Ri ⊆ R   (no invented attributes)
2. R1 ∪ R2 ∪ … ∪ Rk = R   (Attribute Preservation Property)
```

- **Binary decomposition (k = 2):** Splits R into exactly two subrelations, R1 and R2, with R1 ∪ R2 = R.
- **Non-binary decomposition (k ≥ 3):** Splits R into at least three subrelations—for example, a ternary decomposition of R(a, b, c, d) into D = {R1(a, b), R2(b, c), R3(a, c, d)}, where R1 ∪ R2 ∪ R3 = {a, b, c, d} = R.
- **Overlap is allowed (and essential):** R1, R2, … do not need to be disjoint. Shared [[Attribute]]s act as the glue when you join subrelations back together.

```figure
id: dbms_design_flow
caption: Figure 1 — Where schema decomposition sits inside normalization: splitting R safely requires preserving attributes, tuples (lossless join), and functional dependencies.
```

```aside
label: Watch out.
tone: warn
If even a single [[Attribute]] of R is missing from R1 ∪ R2 ∪ … ∪ Rk, the decomposition is invalid (and immediately treated as lossy). Always verify R1 ∪ … ∪ Rk = R first—unless a problem explicitly tells you to ignore missing attributes and only test a join between specific subrelations.
```

```summary
A valid decomposition covers every [[Attribute]] of R (R1 ∪ … ∪ Rk = R) using subsets of R, and overlapping attributes serve as join bridges.
```

## 2. Lossless vs Lossy Joins & Spurious Tuples

Suppose you tear a recipe card listing `(Chef, Dish, Ingredient)` into `(Chef, Ingredient)` and `(Dish, Ingredient)`. If two different chefs both use salt, taping those halves back together on `Ingredient` creates bogus pairs like Chef A making Chef B's dish—**spurious tuples** that never existed. Even though all original rows are still inside the result, you have *lost information* because you can no longer tell which tuples were real.

A decomposition ρ = {R1, R2, …, Rk} of R under a set F of [[Functional Dependency|Functional Dependencies]] is:

- **Lossless-join (non-additive join):** For **every legal instance** r of R satisfying F, rejoining the projections with natural join (⋈) recovers r exactly—zero spurious tuples:
  - r = π_{R1}(r) ⋈ π_{R2}(r) ⋈ … ⋈ π_{Rk}(r)
- **Lossy-join:** There exists **at least one legal instance** r satisfying F where rejoining produces a strict superset containing spurious tuples:
  - r ⊂ π_{R1}(r) ⋈ π_{R2}(r) ⋈ … ⋈ π_{Rk}(r)

Why is it also called a **non-additive join**? Because joining the decomposed tables never *adds* fake rows. (Notice the subset direction r ⊆ π_{R1}(r) ⋈ … ⋈ π_{Rk}(r) holds for every valid decomposition—you never drop real rows, you only risk inventing extra ones.)

### Worked Walkthrough — Lossless Instance on R(A, B, C)

Take the original [[Relation]] R(A, B, C) with two [[Tuple]]s and decompose it into R1(A, C) and R2(B, C):

```schema
name: R (original)
cols: A | B | C
a1 | b1 | c1
a1 | b2 | c2
```

```schema
name: R1 (A, C)
tag: projection
cols: A | C
a1 | c1
a1 | c2
```

```schema
name: R2 (B, C)
tag: projection
cols: B | C
b1 | c1
b2 | c2
```

Join R1 ⋈ R2 on their common attribute C:
- `(a1, c1)` matches only `(b1, c1)` → `(a1, b1, c1)`
- `(a1, c2)` matches only `(b2, c2)` → `(a1, b2, c2)`

Result: exact match with R (2 tuples, zero spurious tuples).

### Worked Walkthrough — Lossy Instance on R(A, B, C)

Now decompose the **same** R(A, B, C) into R1(A, B) and R2(A, C) instead:

```schema
name: R1 (A, B)
tag: projection
cols: A | B
a1 | b1
a1 | b2
```

```schema
name: R2 (A, C)
tag: projection
cols: A | C
a1 | c1
a1 | c2
```

Join R1 ⋈ R2 on their common attribute A (where both rows share `a1`):

```schema
name: R1 ⋈ R2 (rejoined)
tag: lossy — 4 tuples
cols: A | B | C
a1 | b1 | c1
a1 | b1 | c2
a1 | b2 | c1
a1 | b2 | c2
```

The rows `(a1, b1, c2)` and `(a1, b2, c1)` are **spurious tuples**—we lost the true pairing between B and C because `a1` does not uniquely determine either B or C.

```aside
label: Subtle nuance.
Showing a single instance where R1 ⋈ R2 = R does NOT prove schema-level losslessness, because another legal instance under F might still generate spurious tuples. On the other hand, finding even ONE legal instance that generates spurious tuples proves the decomposition is lossy!
```

```summary
Lossless (non-additive) means π_{R1}(r) ⋈ … ⋈ π_{Rk}(r) = r for every legal instance r under F; lossy means at least one legal instance creates spurious tuples.
```

## 3. Testing Binary Decompositions

Think of the shared columns `R1 ∩ R2` as the "matchmaker" during a natural join. As long as that matchmaker uniquely determines *every* column of **at least one** of the two tables (i.e., `R1 ∩ R2` is a [[Superkey]] of R1 or of R2), each row on the other side can match **at most one** partner—so no cross-product explosion or spurious tuple can ever occur.

```formula
Binary Lossless-Join Test (for R decomposed into R1 and R2 under F):
  Lossless  ⟺  (R1 ∩ R2 → R1) ∈ F+   OR   (R1 ∩ R2 → R2) ∈ F+
  Lossy     ⟺  (R1 ∩ R2 ↛ R1)       AND  (R1 ∩ R2 ↛ R2)
(Equivalently, compute (R1 ∩ R2)+ under F and check if R1 ⊆ (R1 ∩ R2)+ or R2 ⊆ (R1 ∩ R2)+.)
```

Note on terminology: F+ is the [[FD Set Closure]] (the set of all [[Functional Dependency|Functional Dependencies]] logically implied by F), not an [[Attribute Closure]]. (One classroom wording glosses F+ as "closure for every attribute or attribute sets in F"—treat it strictly as the closure of the FD set F.)

```figure
id: dbms_5d_infer_test
caption: Figure 2 — Testing whether (R1 ∩ R2 → R1) or (R1 ∩ R2 → R2) belongs to F+ reduces to computing the [[Attribute Closure]] (R1 ∩ R2)+ using F.
```

### Worked Walkthrough — Three Classic Binary Tests

1. **R(A, B, C, D), F = {A → BC}, R1 = {A, B, C}, R2 = {A, D}:**
   - Check attribute preservation: R1 ∪ R2 = {A, B, C, D} = R.
   - Intersection: R1 ∩ R2 = {A}.
   - Closure: A+ = {A, B, C}. Since R1 ⊆ A+, `A → R1` ∈ F+ (A is a [[Superkey]] of R1). **Lossless.**

2. **R(A, B, C, D, E), F = {A → BC, CD → E, B → D, E → A}:**
   - **Decomposition 1:** R1 = {A, B, C}, R2 = {A, D, E}.
     - R1 ∩ R2 = {A}. Compute A+: start `{A}` → `{A, B, C}` (A → BC) → `{A, B, C, D}` (B → D) → `{A, B, C, D, E}` (CD → E).
     - Both R1 and R2 are subsets of A+. **Lossless.** *(Note: one handwritten board trace dropped E and wrote A+ = ABCD; CD → E adds E, giving ABCDE.)*
   - **Decomposition 2:** R1 = {A, B, C}, R2 = {C, D, E}.
     - R1 ∩ R2 = {C}. Compute C+ = {C} (no FD has LHS ⊆ {C}).
     - Neither R1 ⊆ C+ nor R2 ⊆ C+. **Lossy.**

3. **R(S, A, I, P), F = {S → A, SI → P}, R1 = {S, A}, R2 = {S, I, P}:**
   - R1 ∩ R2 = {S}. Compute S+ = {S, A} ⊇ R1. **Lossless.**

### Worked Walkthrough — Four Non-Additive Join Sub-Parts (Da – Dd)

Given R(A1, A2, A3, A4, A5) and F = {A1 → A4, A4 → A5, A3 → A4}, testing just the pairwise join between R1 and R2 (ignoring any omitted attributes as directed):

| Part | R1 | R2 | R1 ∩ R2 | (R1 ∩ R2)+ | Covers R1 or R2? | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| Da | {A1, A2} | {A3, A4, A5} | ∅ | ∅ | Neither | **Lossy** |
| Db | {A3, A4} | {A4, A5} | {A4} | {A4, A5} | Covers R2 | **Lossless** |
| Dc | {A1, A5} | {A4, A5} | {A5} | {A5} | Neither | **Lossy** |
| Dd | {A1, A2, A3} | {A1, A2, A5} | {A1, A2} | {A1, A2, A4, A5} | Covers R2 | **Lossless** |

Notice Dd: A1 → A4 and A4 → A5 give `(A1, A2)+ = {A1, A2, A4, A5}`, which covers R2 = {A1, A2, A5} even though it misses A3 in R1. One side being covered is enough! (One handwritten trace showed `A1A2A4A5`, which is easily misread as `A1A2A1A5`—the third attribute is definitely A4.)

```aside
label: Watch out.
tone: warn
The intersection rule `(R1 ∩ R2 → R1) or (R1 ∩ R2 → R2)` works **ONLY** for **binary** decompositions (k = 2). Never apply a single multi-way intersection R1 ∩ R2 ∩ R3 directly when k ≥ 3!
```

```summary
For k = 2, compute (R1 ∩ R2)+: the decomposition is lossless if and only if R1 ⊆ (R1 ∩ R2)+ or R2 ⊆ (R1 ∩ R2)+.
```

## 4. Non-Binary Decompositions & the Successive Combining Method

Once you have **3 or more** subrelations (k ≥ 3), checking pairwise intersections one by one is tempting—like snapping puzzle pieces together two at a time whenever their shared tab is a [[Superkey]] of one piece. That shortcut works whenever it succeeds, **but getting stuck does NOT mean the puzzle cannot be solved!**

```formula
Successive Combining Method (ONE-WAY TEST for k ≥ 3):
  Repeatedly pick two remaining subrelations Ri and Rj such that
  (Ri ∩ Rj → Ri) ∈ F+   OR   (Ri ∩ Rj → Rj) ∈ F+,
  and replace them with (Ri ∪ Rj).

  • All combined into R      ⇒  DEFINITELY Lossless ✓
  • Stuck (no valid pair)    ⇒  INCONCLUSIVE (may still be lossless!) ⚠
```

### Worked Walkthrough — Where Successive Combining Succeeds

1. **R(A, B, C, D), F = {A → B, B → C, C → D, D → A}, D = {R1(AB), R2(BC), R3(CD)}:**
   - Every single attribute closure is `{A, B, C, D}` (A → B → C → D → A forms a cycle).
   - Step 1: `R1 ∩ R2 = {B}`, B+ = ABCD ⊇ R1 and R2 → merge to `R12(ABC)`.
   - Step 2: `R12 ∩ R3 = {C}`, C+ = ABCD ⊇ R3 → merge to `R123(ABCD) = R`. **Lossless.**

2. **R(A, B, C, D, E, H), F = {A → B, A → C, E → C, D → EH, AH → D}, D = {R1(ABC), R2(EC), R3(AHD), R4(DEH)}:**
   - Step 1: `R1 ∩ R3 = {A}`, A+ = {A, B, C} ⊇ R1 → merge to `R13(ABCDH)`.
   - Step 2: `R2 ∩ R4 = {E}`, E+ = {E, C} ⊇ R2 → merge to `R24(CDEH)`.
   - Step 3: `R13 ∩ R24 = {C, D, H}`, (CDH)+ = {C, D, E, H} ⊇ R24 (via D → EH) → merge to `R1324(ABCDEH) = R`. **Lossless.**

3. **R(A, B, C, D), F = {A → B, B → C}, D1 = {R1(ACD), R2(AB), R3(BC)}** *(posed as an open exercise)*:
   - Step 1: `R1 ∩ R2 = {A}`, A+ = {A, B, C} ⊇ R2 → merge to `R12(ABCD)`.
   - Step 2: `R12 ∩ R3 = {B, C}` = R3 → merge to `R123(ABCD) = R`. **Lossless.**

### The Famous Counterexample Where Successive Combining Fails

Consider **R = {A, B, C, D, E}**, **F = {A → C, B → C, C → D, DE → C, CE → A}**, decomposed into:
- R1 = {A, D}, R2 = {A, B}, R3 = {B, E}, R4 = {C, D, E}, R5 = {A, E}.

First compute the needed [[Attribute Closure]]s:
- A+ = {A, C, D}, B+ = {B, C, D}, C+ = {C, D}, D+ = {D}, E+ = {E}, (DE)+ = {A, C, D, E}, (CE)+ = {A, C, D, E}.

Test every single starting pair out of C(5, 2) = 10 pairs:

| Pair | Intersection | Closure | Valid merge? |
| --- | --- | --- | --- |
| R4, R1 | D | {D} | ✗ |
| R4, R2 | ∅ | ∅ | ✗ |
| R4, R3 | E | {E} | ✗ |
| R4, R5 | E | {E} | ✗ |
| R3, R1 | ∅ | ∅ | ✗ |
| R3, R2 | B | {B, C, D} | ✗ |
| R3, R5 | E | {E} | ✗ |
| R2, R5 | A | {A, C, D} | ✗ |
| **R1, R2** | **A** | **{A, C, D} ⊇ R1** | **✓ → R12(ABD)** |
| **R1, R5** | **A** | **{A, C, D} ⊇ R1** | **✓ → R15(ADE)** |

Now chase **both** valid branches:
- **Branch 1 — after R12(ABD):** remaining `{R3(BE), R4(CDE), R5(AE)}`.
  - `R12 ∩ R4 = {D}` → `{D}` ✗
  - `R12 ∩ R3 = {B}` → `{B, C, D}` ✗
  - `R12 ∩ R5 = {A}` → `{A, C, D}` (misses B in R12 and E in R5) ✗ *(one handwritten slide omitted the cross mark beside R12 R5—verify directly: neither ABD nor AE is a subset of ACD!)*
  - **STUCK!**
- **Branch 2 — after R15(ADE):** remaining `{R2(AB), R3(BE), R4(CDE)}`.
  - `R15 ∩ R2 = {A}` → `{A, C, D}` (misses E and B) ✗
  - `R15 ∩ R3 = {E}` → `{E}` ✗
  - `R15 ∩ R4 = {D, E}` → `{A, C, D, E} ⊇ R15` and `⊇ R4` ✓ → `R145(ACDE)`.
  - Now check `R145(ACDE)` with `{R2(AB), R3(BE)}`:
    - `R145 ∩ R2 = {A}` → `{A, C, D}` (misses E in R145 and B in R2) ✗
    - `R145 ∩ R3 = {E}` → `{E}` ✗
  - **STUCK!**

No disjoint sequence of pairwise lossless merges reduces all 5 subrelations to R! Yet in Section 5, the **Chase Algorithm** proves this exact decomposition IS **lossless**. That is why Successive Combining is unreliable when it says "lossy" (and slow when branching across many pairs).

```summary
Successive Combining is a one-way shortcut: a complete merge guarantees losslessness, whereas getting stuck is inconclusive—always confirm with the Chase Algorithm.
```

## 5. The Chase Algorithm (Universal Exact Test)

Imagine assuming a single mystery tuple `(a1, a2, …, an)` survived the join of `R1, R2, …, Rk`, so each subrelation `Ri` holds a row that matches the mystery tuple on `Ri`'s columns (marked `a_j`) and holds unknown placeholder values (`b_{ij}`) elsewhere. Now enforce every [[Functional Dependency]] `X → Y` like a logic puzzle: whenever two rows agree on `X`, force their `Y` values to be identical. If the puzzle forces **any single row** to turn completely into `(a1, a2, …, an)`, then no spurious tuple could ever sneak in—the decomposition is guaranteed **lossless**!

### Algorithm 7.2 — Formal Chase Procedure

```steps
1 | Build the tableau | Create k rows (R1 … Rk) and n columns (A1 … An).
2 | Fill initial entries | Put a_j if Aj ∈ Ri; otherwise put a distinct subscripted symbol b_{ij}.
3 | Apply FDs X → Y | Find rows agreeing on all columns of X. Equate their values on every column of Y: if one is a_j, turn all occurrences of the other b symbol into a_j; if both are b symbols, equate them to the same b symbol (e.g., smaller row index).
4 | Repeat until stable | Keep cycling through FDs until either some row becomes all a-entries or a full pass makes zero changes.
5 | Decide | A row with (a1, a2, …, an) ⇒ LOSSLESS. No such row when stuck ⇒ LOSSY.
```

```aside
label: Watch out.
tone: warn
Two crucial bookkeeping traps:
1. Always subscript placeholders as **b_{ij}** (never leave blanks or reuse the same plain `b` for unrelated unknowns!). Only two symbols explicitly equated by an FD share the same `b` label. When you later replace a `b` with `a_j`, **update every cell holding that exact `b` label**.
2. Some textbook printings state the winning condition as a row becoming `a1 … a_k`; with n columns (attributes) and k rows (subrelations), the correct target is `a1 … a_n`.
```

### Worked Walkthrough A — Mechanics Demo (R(A, B, C, D, E))

With `R1(AB), R2(AC), R3(BCD), R4(ACDE)` and `F = {A → C, B → E, E → D}`:
- Initial tableau:
  - R1: `a1 | a2 | b13 | b14 | b15`
  - R2: `a1 | b22 | a3 | b24 | b25`
  - R3: `b31 | a2 | a3 | a4 | b35`
  - R4: `a1 | b42 | a3 | a4 | a5`
- Apply `A → C`: R1, R2, R4 agree on `A = a1`, and R2/R4 have `C = a3` ⇒ set `b13 → a3`.
- Apply `B → E`: R1, R3 agree on `B = a2` ⇒ equate `b35` with `b15`.
- Apply `E → D`: R1, R3 now agree on `E = b15`, and R3 has `D = a4` ⇒ set `b14 → a4`.
- No more changes! Final R1 = `(a1, a2, a3, a4, b15)`. No row is all `a`-entries ⇒ **Lossy**.

*(Notice how writing `b15` lets `B → E` link R1 and R3 even though neither has `a5`, and then `E → D` immediately uses that shared `b15` to upgrade R1's D cell to `a4`!)*

### Worked Walkthrough B — Solving the 5-Relation Counterexample!

Recall `R = {A, B, C, D, E}`, `F = {A → C, B → C, C → D, DE → C, CE → A}`, `R1={A,D}, R2={A,B}, R3={B,E}, R4={C,D,E}, R5={A,E}`.

**Initial tableau:**

| Subrelation | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- |
| R1 (AD) | a1 | b12 | b13 | a4 | b15 |
| R2 (AB) | a1 | a2 | b23 | b24 | b25 |
| R3 (BE) | b31 | a2 | b33 | b34 | a5 |
| R4 (CDE) | b41 | b42 | a3 | a4 | a5 |
| R5 (AE) | a1 | b52 | b53 | b54 | a5 |

1. **Apply `A → C`:** R1, R2, R5 agree on `A = a1`. Equate `b13, b23, b53` → **`b13`**.
2. **Apply `B → C`:** R2, R3 agree on `B = a2`. Equate `b13` and `b33` → **`b13`**. (Now R1, R2, R3, R5 all carry `b13` in column C!)
3. **Apply `C → D`:** R1, R2, R3, R5 agree on `C = b13`. R1 already has `D = a4` ⇒ turn `b24, b34, b54` into **`a4`**!
4. **Apply `DE → C`:** R3, R4, R5 agree on `(D, E) = (a4, a5)`. R4 already has `C = a3` ⇒ turn **`b13`** into **`a3`** everywhere (in R3, R5, and strictly also R1, R2—re-applying `A → C` achieves the same update on R1, R2).
5. **Apply `CE → A`:** R3, R4, R5 agree on `(C, E) = (a3, a5)`. R5 already has `A = a1` ⇒ turn `b31, b41` into **`a1`**!

**Resulting tableau (highlighting R3):**

| Subrelation | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- |
| R1 | a1 | b12 | a3 | a4 | b15 |
| R2 | a1 | a2 | a3 | a4 | b25 |
| **R3** | **a1** | **a2** | **a3** | **a4** | **a5** |
| R4 | a1 | b42 | a3 | a4 | a5 |
| R5 | a1 | b52 | a3 | a4 | a5 |

**R3 has all `a`-entries ⇒ LOSSLESS!** (Even though Successive Combining failed on every possible sequence!)

### Worked Walkthrough C — Ullman Example 3.22 (Lossless, Another Failure of Successive Combining!)

`R(A, B, C, D)`, `S1={A, D}, S2={A, C}, S3={B, C, D}`, `F = {A → B, B → C, CD → A}`.
*(Check Successive Combining first: `S1∩S2=A` with `A+ = ABC`, `S1∩S3=D` with `D+ = D`, `S2∩S3=C` with `C+ = C`—zero pairs can merge!)*

- Initial: S1=`(a1, b12, b13, a4)`, S2=`(a1, b22, a3, b24)`, S3=`(b31, a2, a3, a4)`.
- Apply `A → B`: S1, S2 agree on `a1` ⇒ equate `b22` to `b12`.
- Apply `B → C`: S1, S2 agree on `b12`; S2 has `C = a3` ⇒ S1 gets `C = a3`.
- Apply `CD → A`: S1, S3 agree on `(C, D) = (a3, a4)`; S1 has `A = a1` ⇒ S3 gets `A = a1`.
- Now **S3 = `(a1, a2, a3, a4)`** — all `a`-entries ⇒ **LOSSLESS!**

### Worked Walkthrough D — Ullman Example 3.24 (Lossy + How to Extract a Counterexample!)

`R(A, B, C, D)`, `R1={A, B}, R2={B, C}, R3={C, D}`, `F = {B → AD}` (split into `B → A` and `B → D`).
- Initial: R1=`(a1, a2, b13, b14)`, R2=`(b21, a2, a3, b24)`, R3=`(b31, b32, a3, a4)`.
- Apply `B → A`: R1, R2 agree on `a2`; R1 has `a1` ⇒ R2 gets `a1`.
- Apply `B → D`: R1, R2 agree on `a2` ⇒ equate `b24` to `b14`.
- Re-check `B → A` and `B → D`: no more changes! R3 never matches `B` (`b32 ≠ a2`). No row has all `a`-entries ⇒ **LOSSY!**

**Bonus trick — reading a counterexample directly from the stuck tableau:**
Replace each symbol with a distinct constant! Taking `(a1, b1, c1, d1)` and `(a2, b2, c1, d2)` (with `b1 ≠ b2`, `d1 ≠ d2`):
- `B → AD` holds because `b1` and `b2` are distinct.
- Natural join `π_{AB} ⋈ π_{BC} ⋈ π_{CD}` joins `(a1, b1, c1)` and `(a2, b2, c1)` with both `(c1, d1)` and `(c1, d2)`, yielding **4 tuples** (adding spurious `(a1, b1, c1, d2)` and `(a2, b2, c1, d1)`)!

```summary
The Chase Algorithm is both necessary and sufficient for any k ≥ 2: it stops when a row turns into (a1, …, an) (lossless) or when a full pass changes nothing (lossy).
```

## 6. Dependency Preservation & Projected FD Sets

Imagine you split a company policy manual into separate department handbooks. **Dependency preservation** asks: *can every department enforce its own rules locally, just by checking its own table on INSERT/UPDATE, without ever doing an expensive join across tables?*

For each subrelation `Ri`, its **projected FD set** `Fi` consists of all [[Functional Dependency|Functional Dependencies]] in **F+ (not just F!)** whose attributes lie completely inside `Ri`:

```formula
Projection of F onto Ri:
  Fi = { X → Y ∈ F+ | X ∪ Y ⊆ Ri }

Dependency Preservation Test:
  Decomposition ρ = {R1, …, Rk} preserves F  ⟺  (F1 ∪ F2 ∪ … ∪ Fk)+ = F+
  (Equivalently, every given FD X → Y ∈ F satisfies Y ⊆ X+ computed using F1 ∪ … ∪ Fk!)
```

```figure
id: dbms_5d_cover_equiv
caption: Figure 3 — Dependency preservation is an [[FD Set Equivalence]] check: does the union F1 ∪ F2 ∪ … ∪ Fk cover every FD in F?
```

```aside
label: Watch out.
tone: warn
NEVER compute `Fi` just by scanning the originally printed FDs in `F`! A dependency inside `Ri` can be hidden in **F+** (derived by transitivity or [[Pseudotransitivity]]). Example: in `R(ABCDE)` with `R3(ACE)` and `F = {A → D, D → E, B → D}`, `A → D` and `D → E` are NOT inside `R3`, yet **`A → E` IS in F3** because `A+ = {A, D, E}` and `A+ ∩ R3 = {A, E}`!
```

### The 2×2 Independence Matrix (Lossless × Dependency Preserving)

Losslessness and dependency preservation are **completely independent**—all four combinations happen in real GATE problems!

| Decomposition Example | F | Lossless? | Dep. Preserving? | Key Reason |
| --- | --- | --- | --- | --- |
| Ullman Ex 3.4.1/3.4.2 **(b)**: `R(ABCDE)`, `{ABC, BCD, ACE}` | `{AC→E, BC→D}` | **Yes** | **Yes** | R1 chases to all `a`; `F2={BC→D}`, `F3={AC→E}` |
| GATE IT 2008 Q61: `R(ABCD)`, `{AB, BC, BD}` | `{A→B, B→C, C→D, D→B}` | **Yes** | **Yes** | `C→D` implied by `C→B` (F2) + `B→D` (F3) |
| GATE 2001 (1.23): `R(ABCD)`, `{AB, CD}` | `{A→B, C→D}` | **No** | **Yes** | `R1∩R2=∅` (lossy), yet `F1∪F2 = F` |
| Ullman Ex 3.4.1/3.4.2 **(c)**: `R(ABCDE)`, `{ABC, BCD, ACE}` | `{A→D, D→E, B→D}` | **Yes** | **No** | R1 chases to all `a`; `F2={B→D}, F3={A→E}` miss `A→D, D→E` |
| Ullman Ex 3.4.1/3.4.2 **(a)**: `R(ABCDE)`, `{ABC, BCD, ACE}` | `{B→E, CE→A}` | **No** | **No** | Chase stalls; `F3={CE→A}` misses `B→E` |
| Ullman Ex 3.4.1/3.4.2 **(d)**: `R(ABCDE)`, `{ABC, BCD, ACE}` | `{A→D, CD→E, E→D}` | **No** | **No** | Chase stalls; `F3={AC→E}` misses all 3 FDs of F |

### Slide-Slip Catch on Ullman Ex 3.4.2(d)!

For `R(ABCDE)`, `{R1(ABC), R2(BCD), R3(ACE)}`, `F = {A → D, CD → E, E → D}`:
- Check `R3(ACE)`: compute `(AC)+` under F: start `{A, C}` → `{A, C, D}` (`A → D`) → `{A, C, D, E}` (`CD → E`).
- Intersect with R3: `{A, C, D, E} ∩ {A, C, E} = {A, C, E}`, so **`AC → E` IS a non-trivial FD in F3**! (One board note wrote "No non-trivial FD in F1, F2, F3"—strictly, F3 contains `AC → E`, though `{AC → E}` still fails to imply ANY of `{A → D, CD → E, E → D}`, so the verdict **Non-Dependency Preserving** remains right!)

**Counterexample instances for the two lossy cases of Ex 3.4.1:**
- **Part (a) `{B→E, CE→A}`:** Take `t1 = (a1, b1, c1, d1, e1)` and `t2 = (a1, b2, c1, d2, e2)` (`b1 ≠ b2`, `e1 ≠ e2`). Both FDs hold; `π_{ABC} ⋈ π_{BCD} ⋈ π_{ACE}` returns 4 tuples (spurious `(a1, b1, c1, d1, e2)` and `(a1, b2, c1, d2, e1)`).
- **Part (d) `{A→D, CD→E, E→D}`:** Take `t1 = (a1, b1, c1, d1, e1)` and `t2 = (a2, b1, c1, d2, e2)` (`a1 ≠ a2`, `d1 ≠ d2`, `e1 ≠ e2`). All 3 FDs hold; rejoining returns 4 tuples (spurious `(a1, b1, c1, d2, e1)` and `(a2, b1, c1, d1, e2)`).

```summary
To check dependency preservation, project F+ (not just F!) onto every Ri, union the projections into G = ∪Fi, and check whether every FD in F follows from G; losslessness and dependency preservation are completely independent.
```

## 7. GATE Case Studies & Combined Normal Form Checks

### Case Study 1 — GATE CSE 2002 Q16 (Lossless + Dep. Pres. + Highest NF)

`R(L, M, N, O, P)`, `F = {M → O, NO → P, P → L, L → MN}`, decomposed into `R1 = (L, M, N, P)` and `R2 = (M, O)`.

1. **Part A — Lossless Join?**
   - Binary test: `R1 ∩ R2 = {M}`, `M+ = {M, O} ⊇ R2`. **Yes, lossless.**
   - Chase confirmation: R1=`(a1, a2, a3, b14, a5)`, R2=`(b21, a2, b23, a4, b25)`. Apply `M → O`: R1 gets `a4` ⇒ R1 is all `a`-entries!
2. **Part B — Dependency Preserving?**
   - Check closures under F:
     - `L+ = {L, M, N, O, P}`
     - `P+ = {P, L, M, N, O}`
     - `(MN)+ = {M, N, O, P, L}` (via `M → O`, then `NO → P`, then `P → L`!)
     - `M+ = {M, O}`, `(NO)+ = {N, O, P, L, M}`.
   - Projected FDs:
     - `F1` on `R1(L, M, N, P)`: `{L → MN, L → P, P → L, MN → LP}` (equivalently `{L → MNP, P → LMN, MN → LP}`).
     - `F2` on `R2(M, O)`: `{M → O}`.
   - Check `F = {M → O, NO → P, P → L, L → MN}` against `F1 ∪ F2`:
     - `M → O` ∈ F2 ✓, `P → L` ∈ F1 ✓, `L → MN` ∈ F1 ✓.
     - Compute `(NO)+` under `F1 ∪ F2`: `{N, O}` (does NOT contain `M`, so `MN → LP` cannot fire!) ⇒ **`NO → P` is NOT preserved!**
3. **Part C — Highest Normal Form?**
   - **Candidate keys of R1(L, M, N, P):** `{L}`, `{P}`, AND **`{MN}`**! *(Board catch: the slide listed only `L, P` as [[Candidate Key]]s of R1, overlooking `MN`! Fortunately, checking `MN` confirms it is also a [[Candidate Key]] of R1!)*
   - Every non-trivial FD in F1 has LHS containing `L`, `P`, or `MN` (a [[Superkey]] of R1), because `M+ ∩ R1 = {M}` and `N+ ∩ R1 = {N}`. So R1 is in **[[Boyce-Codd Normal Form|BCNF]]**.
   - In `R2(M, O)`, `F2 = {M → O}`, CK is `{M}`, so R2 is in **[[Boyce-Codd Normal Form|BCNF]]**.
   - Highest normal form satisfied by the decomposition: **[[Boyce-Codd Normal Form|BCNF]]**.

### Case Study 2 — GATE CSE 2021 Set 1 Q33 (4-Way Chase Comparison)

`R(P, Q, S, T, X, Y, Z, W)`, `F = {PQ → X, P → YX, Q → Y, Y → ZW}` (note `PQ → X` is redundant given `P → X`; split `P → YX` into `P → Y, P → X` and `Y → ZW` into `Y → Z, Y → W`).

- **`D1 = [R1(P, Q, S, T), R2(P, T, X), R3(Q, Y), R4(Y, Z, W)]`:**
  - Init: R1=`(a,a,a,a,_,_,_,_)`, R2=`(a,_,_,a,a,_,_,_)`, R3=`(_,a,_,_,_,a,_,_)`, R4=`(_,_,_,_,_,a,a,a)`.
  - `Y → Z, Y → W` (R3, R4 agree on `Y = a`): R3 gets `Z = a, W = a`.
  - `Q → Y` (R1, R3 agree on `Q = a`): R1 gets `Y = a`.
  - `P → Y` (R1, R2 agree on `P = a`): R2 gets `Y = a`.
  - `P → X` (R1, R2 agree on `P = a`): R1 gets `X = a`.
  - Re-apply `Y → Z, Y → W` (R1, R2, R3, R4 all agree on `Y = a`): R1 and R2 get `Z = a, W = a`!
  - **R1 = `(a, a, a, a, a, a, a, a)` ⇒ `D1` is LOSSLESS!**
  *(Note: on the printed exam snippet, `(P, Q, S, T)` appears kerned tightly as `(P, QS, T)`.)*

- **`D2 = [R1(P, Q, S), R2(T, X), R3(Q, Y), R4(Y, Z, W)]`:**
  - Fast diagnostic before even filling the grid: attribute **`T`** appears **only in R2** and **never on any FD's RHS**, and neither `T` nor `X` appears on any FD's LHS. R2 is completely isolated!
  - Full Chase trace:
    - `Y → Z, Y → W` (R3, R4): R3 gets `Z = a, W = a`.
    - `Q → Y` (R1, R3): R1 gets `Y = a`.
    - `Y → Z, Y → W` (R1, R3, R4): R1 gets `Z = a, W = a`.
    - `PQ → X, P → YX`: only R1 has `P = a`—no match!
    - Final R1=`(a,a,a,b14,b15,a,a,a)`, R2=`(b21,b22,b23,a,a,b26,b27,b28)`, R3=`(b31,a,b33,b34,b35,a,a,a)`, R4=`(b41,b42,b43,b44,b45,a,a,a)`.
  - Zero changes left, no all-`a` row ⇒ **`D2` is LOSSY!**

```summary
For combined GATE problems, run binary intersection or Chase for losslessness, compute F+ projections for dependency preservation, and find ALL [[Candidate Key]]s of every subrelation before assigning [[Boyce-Codd Normal Form|BCNF]]/[[Third Normal Form|3NF]].
```
