## 1. Division Operation (`÷` or `/`)

Given [[Relation]]s `r(R)` and `s(S)` with `S ⊂ R`, **`r ÷ s`** returns schema `Q(R − S)` containing all `R − S` tuples paired with **every** tuple in `s`.

```formula
Quotient property:   r ÷ s = largest t(R − S)  such that  t × s ⊆ r   (with t ⊆ π_{R−S}(r))
Healy (basic ops):   r ÷ s = π_{R−S}(r) − π_{R−S}( (π_{R−S}(r) × s) − r )
Maier (intersection): r₁(A,B) ÷ r₂(B) = ⋂_{t ∈ r₂} π_A( σ_{B = t}(r₁) )
```

**Operators used:**
- **Healy's Division:** `π`, `×`, `−` (pure fixed-length Relational Algebra query; works even when `s = ∅`).
- **Maier's Division:** `σ`, `π`, `∩` (best for hand-solving GATE problems; instance-dependent on rows of `r₂`).

**Healy sub-expression map on `R(Kid, Game); S(Game)`:**

| Sub-expression | Meaning |
| --- | --- |
| `π_Kid(R) × S` | All possible `(Kid, S.game)` pairs (ideal world) |
| `T = (π_Kid(R) × S) − R` | Missing `(Kid, S.game)` pairs where kid does NOT play game |
| `π_Kid(T)` | Disqualified kids (fail to play at least one `S.game`) |
| `π_Kid(R) − π_Kid(T)` | `R ÷ S`: kids who play **ALL** `S.games` |

```aside
label: Column-order alignment trap
tone: warn
Before subtracting `r` in `(π_{R−S}(r) × s) − r`, columns must match `r`'s order! For `R(A, B) ÷ S(A)`, write `π_B(R) − π_B((S × π_B(R)) − R)`. For `R(A, B, C, D) ÷ S(A, B)`, output schema is `(C, D)` and `S` goes on the left of `×`.
```

```quiz
q: Given R(Kid, Game) and S(Game), what does the expression π_Kid((π_Kid(R) × S) − R) output?
a | All kids who play every game in S | That is the full Healy expression π_Kid(R) − π_Kid((π_Kid(R) × S) − R).
*b | All kids who do NOT play at least one game in S | Correct! T = (π_Kid(R) × S) − R holds missing (Kid, Game) pairs; projecting Kid yields disqualified kids.
c | All possible (Kid, S.game) pairs | That is π_Kid(R) × S before subtracting R.
d | Pairs (Kid, Game) that exist in R but not in S | That would require subtracting π_Kid(R) × S from R, the opposite order.
explain: Step 1 computes π_Kid(R) × S (all candidate pairs). Step 2 subtracts R, leaving pairs (k, g) where g ∈ S and kid k does not play g. Step 3 projects Kid, returning every kid who is missing at least one game in S.
trap: Exams often omit the outer π_Kid(R) − (...) part on purpose — check whether the expression finds winners or disqualified tuples!
```

## 2. Division Cardinality & Edge Cases

Assume `R(A, B)` (set semantics) and `S(B)` with `|R| = n`, `|S| = m`:

| Case | Result `R ÷ S` | Min `\|R ÷ S\|` | Max `\|R ÷ S\|` |
| --- | --- | --- | --- |
| `n ≥ 1, m ≥ 1` | Qualifying `A` values | `0` | `⌊n / m⌋` |
| `n ≥ 1, m = 0` (`S = ∅`) | `π_A(R)` (all unique `A` in `R`) | `1` | `n` |
| `n = 0, m ≥ 0` (`R = ∅`) | `∅` | `0` | `0` |

- **Why `⌊n / m⌋`:** Each `a ∈ R ÷ S` needs `m` distinct tuples in `R`, so `|R ÷ S| × m ≤ n`.
- **Why `R ÷ ∅ = π_A(R)` for `R ≠ ∅`:** `π_A(R) × ∅ = ∅`, so `π_A(R) − π_A(∅ − R) = π_A(R)` (vacuous truth: nobody misses a game).
- **Why `∅ ÷ ∅ = ∅`:** `π_A(∅) = ∅`, so `∅ − ∅ = ∅` (size `0`, NOT undefined!).
- **Extra `B` values in `R` not in `S`:** Ignored during division.
- **Invalid division:** If `S ⊄ R` (e.g., `r(P, B, R) ÷ s(B, A, C)`), division makes no sense.

```quiz
q: For R(A, B) with |R| = 7 and S(B) with |S| = 3 (both non-empty sets), what are the minimum and maximum possible tuple counts of R ÷ S?
a | min = 0, max = 3 | Three winners would require 3 × 3 = 9 distinct tuples in R, exceeding ∣R∣ = 7.
*b | min = 0, max = 2 | Correct! Min is 0 (no A covers all 3 B values), and max is ⌊7 / 3⌋ = 2.
c | min = 1, max = 2 | Min is 0 because tuples in R can be split so no single A covers all 3 values of S.
d | min = 0, max = 7 | Maximum cannot exceed ⌊∣R∣ / ∣S∣⌋ for non-empty S.
explain: Min = 0 whenever no A value pairs with all 3 values of S. Max = ⌊|R| / |S|⌋ = ⌊7 / 3⌋ = 2 (e.g., R = {(1,a),(1,b),(1,c),(2,a),(2,b),(2,c),(3,a)} and S = {a,b,c} yields {1, 2}).
trap: Remember the floor function — fractional winners do not count, and min is 0 (not 1) when S ≠ ∅.
```

## 3. Join Taxonomy & Special Cases

| Family | Join | Symbol | Key Rule |
| --- | --- | --- | --- |
| Cross | [[Cartesian Product]] | `R × S` | Schema `A(R) ∪ A(S)`, size `\|R\| × \|S\|` |
| Inner | Theta / Conditional Join | `R ⋈_θ S` | Comparator `θ ∈ {=, ≠, <, ≤, >, ≥}` |
| Inner | Equi Join | `R ⋈_= S` | Only `=`; **retains both** joined columns |
| Inner | [[Natural Join]] | `R ⋈ S` | Equi join on **all** common [[Attribute]]s; keeps each **once** |
| Outer | Left Outer Join | `R ⟕ S` | `R ⋈ S` + dangling tuples of `R` padded with [[NULL]] |
| Outer | Right Outer Join | `R ⟖ S` | `R ⋈ S` + dangling tuples of `S` padded with [[NULL]] |
| Outer | Full Outer Join | `R ⟗ S` | `R ⋈ S` + dangling tuples of **both** sides padded with [[NULL]] |

**Three golden [[Natural Join]] identities:**
1. `R(A, B, C, D) ⋈ S(A, C, E)` → schema `(A, B, C, D, E)` (common `A, C` kept once; **both** must match!).
2. Disjoint schemas `R(A, B, C) ⋈ S(D, E)` → **`R × S`** (if both non-empty, `R ⟕ S = R ⟖ S = R ⟗ S = R × S`).
3. Identical schemas `R(A, B) ⋈ S(A, B)` → **`R ∩ S`** (assuming no [[NULL]]s).

**Associativity:** `(P ⋈ <) ⋈ Q = P ⋈ (< ⋈ Q)`. Choose join order to avoid intermediate cross products (like `P ⋈ Q`).

## 4. Outer Join Rewriting & Dangling Tuples

A **dangling tuple** in `R` (or `S`) has no matching tuple in the opposite [[Relation]]. Inner joins drop dangling tuples; outer joins keep them padded with [[NULL]] ("unknown / does not exist"; comparisons with [[NULL]] do not match).

```formula
r ⟕ s = (r ⋈ s) ∪ ( (r − π_R(r ⋈ s)) × {(null, …, null)} )
r ⟖ s = (r ⋈ s) ∪ ( {(null, …, null)} × (s − π_S(r ⋈ s)) )   [columns aligned to R ∪ S]
r ⟗ s = (r ⟕ s) ∪ (r ⟖ s)
```

```aside
label: Parentheses & NULL trap
tone: warn
Always parenthesize `(r − π_R(r ⋈ s))` before crossing with `{(null, …, null)}` (`×` binds tighter than `−`). Also check whether the preserved side actually has dangling tuples — e.g., on `P(age, zip, disease)` and `O(age, zip, job)`, `O` has no dangling tuples, so `P ⟖ O = P ⋈ O` with zero [[NULL]] cells!
```

```quiz
q: Given R1(ID, A, B) = {(0,A0,B0), (1,A1,B1), (2,A2,B3)} and R2(ID, B, D, E) = {(0,B0,D0,E0), (2,B99,D2,E2), (3,B3,D3,E3)}, how many tuples are in R1 ⋈ R2 vs. R1 ⟕_{R1.ID = R2.ID} R2?
a | 2 tuples in R1 ⋈ R2, 3 tuples in R1 ⟕ R2 | Row ID=2 fails R1 ⋈ R2 because B3 ≠ B99.
*b | 1 tuple in R1 ⋈ R2, 3 tuples in R1 ⟕ R2 | Correct! Natural join requires ID AND B to match (only ID=0); theta LOJ checks only ID=ID (matches 0 and 2, pads 1 with NULLs).
c | 1 tuple in R1 ⋈ R2, 2 tuples in R1 ⟕ R2 | Left outer join keeps unmatched row (1, A1, B1) from R1 padded with NULLs.
d | 2 tuples in R1 ⋈ R2, 4 tuples in R1 ⟕ R2 | Neither join matches row ID=3 from R2 in a left outer join.
explain: R1 and R2 share two common attributes: ID and B. Natural join checks R1.ID=R2.ID AND R1.B=R2.B, matching only (0,A0,B0,D0,E0). Left outer join on R1.ID=R2.ID ignores B equality, matching ID=0 and ID=2 and keeping dangling ID=1 padded with NULLs (3 rows total).
trap: Never assume natural join matches only on ID — always inspect ALL overlapping attribute names!
```

## 5. Relational Algebra ↔ SQL Quick Map & Exam Traps

| RA Expression | SQL Equivalent | Crucial Trap |
| --- | --- | --- |
| `σ_P(T)` | `SELECT * FROM T WHERE P;` | Check **every** `∧` condition (`A < D`, etc.) |
| `π_{A,B}(T)` | `SELECT DISTINCT A, B FROM T;` | **Must add `DISTINCT`** — RA is set, SQL is bag |
| `T₁ ⋈_{T₁.C=T₂.C} T₂` | `SELECT * FROM T1 JOIN T2 ON T1.C = T2.C;` | Keeps both `T1.C` and `T2.C` |
| `T₁ ⋈ T₂` | `SELECT * FROM T1 NATURAL JOIN T2;` | Collapses common column `C` into one |
| `T₁ ⟕_{T₁.C=T₂.C} T₂` | `SELECT * FROM T1 LEFT OUTER JOIN T2 ON T1.C = T2.C;` | Unmatched `T₁` rows get `NULL` for `T₂` cols |
| `T₁ × T₂` | `SELECT * FROM T1 CROSS JOIN T2;` | Size = `\|T₁\| × \|T₂\|` |
| `T₁ ∩ T₂` | `SELECT * FROM T1 INTERSECT SELECT * FROM T2;` | Check union compatibility (named vs. positional) |

**Extra checklist before locking an answer:**
- String comparisons (`b ≥ c`) are **lexicographical** (`'Saoirse' ≥ 'Ronan'` is true).
- Different [[Degree]] or mismatched positional types (e.g., `int` vs `char`) → set op (`∪`, `∩`, `−`) is **invalid**.
- Different column names with same [[Degree]] & positional types (e.g., `T₁(P,R,C) ∩ T₂(A,B,C)`) → invalid in strict named RA, valid in positional RA / SQL `INTERSECT`.

```summary
Master Healy vs. Maier division, the 3 cardinality cases (`⌊n/m⌋`, `π_A(R)`, `0`), dangling-tuple outer joins (`⟕`, `⟖`, `⟗`), multi-attribute natural joins, and `DISTINCT` in SQL.
```
