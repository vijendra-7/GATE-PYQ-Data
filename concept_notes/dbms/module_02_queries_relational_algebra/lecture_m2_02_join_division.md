## 1. Core Operators & Table-Counting Rule

The **6 basic operators** of Relational Algebra (`σ, π, ∪, −, ρ, ×`) are complete; **derived operators** (`∩, ⋈_c`, Equi-Join, `⋈`, Outer Join, `÷`) are shorthand (`R ∩ S ≡ R − (R − S)`). Every expression returns a **set** of [[Tuple|tuples]] (duplicates eliminated).

| Pattern | Copies Needed | Key Formula (`Twitter(u1, u2)`) |
| --- | --- | --- |
| Single-row filter (Q1/Q2) | 1 | `π_{u2}(σ_{u1 = 'A'}(Twitter))` |
| Mutual pair (Q3) | 2 (`T1, T2`) | `π_{T1.u1, T1.u2}(σ_{T1.u1 = T2.u2 ∧ T1.u2 = T2.u1}(T1 × T2))` |
| At least 2 distinct (Q4) | 2 (`T1, T2`) | `π_{T1.u1}(σ_{T1.u1 = T2.u1 ∧ T1.u2 ≠ T2.u2}(T1 × T2))` |
| At least 3 distinct (Q5) | 3 (`T1, T2, T3`) | Add `T1.u1=T2.u1=T3.u1` AND **all 3** `≠`: `1≠2 ∧ 2≠3 ∧ 1≠3` |
| Exactly 1 (Q6) | Difference | `π_{u1}(Twitter) − (At least 2)` |
| Followed by ≥ 2 (Q7) | 2 (`T1, T2`) | `π_{T1.u2}(σ_{T1.u1 ≠ T2.u1 ∧ T1.u2 = T2.u2}(T1 × T2))` |

```aside
label: Watch out.
tone: warn
`≠` is **NOT transitive**! For "at least k different", use k renamed copies and ALL `k(k − 1)/2` pairwise inequalities. For mutual friends, note `R.uid1 ≠ R.uid2` is needed if self-follows `(A, A)` are possible.
```

```quiz
q: In Twitter(u1, u2), which expression finds users who follow at least 3 distinct people without false positives?
a | π_{T1.u1}(σ_{T1.u1=T2.u1 ∧ T2.u1=T3.u1 ∧ T1.u2≠T2.u2 ∧ T2.u2≠T3.u2}(T1 × T2 × T3)) | Missing T1.u2 ≠ T3.u2 — fails when T1.u2 = T3.u2!
*b | π_{T1.u1}(σ_{T1.u1=T2.u1 ∧ T2.u1=T3.u1 ∧ T1.u2≠T2.u2 ∧ T2.u2≠T3.u2 ∧ T1.u2≠T3.u2}(T1 × T2 × T3)) | Correct! All 3 pairwise inequalities guarantee 3 distinct followees.
c | π_{T1.u1}(σ_{T1.u1=T2.u1 ∧ T1.u2≠T2.u2}(T1 × T2)) | Only guarantees at least 2 distinct followees.
d | π_{u1}(Twitter) − π_{T1.u1}(σ_{T1.u1=T2.u1 ∧ T1.u2≠T2.u2}(T1 × T2)) | Finds users who follow exactly 1 person.
explain: Checking 3 rows simultaneously requires 3 renamed copies (T1, T2, T3) and all C(3, 2) = 3 pairwise inequalities on u2.
- If user x follows only {a, b}, the triple (x,a), (x,b), (x,a) passes a ≠ b and b ≠ a, slipping past option a.
- Adding T1.u2 ≠ T3.u2 (option b) eliminates that duplicate and enforces 3 distinct users.
trap: Never chain `T1.u2 ≠ T2.u2 ≠ T3.u2` assuming transitivity.
```

```summary
Count simultaneous rows to choose table copies; use k(k−1)/2 inequalities for "at least k", and subtract for "exactly k".
```

## 2. Join Hierarchy: Theta vs Equi vs Natural Join

Raw [[Cartesian Product|×]] blows up size (`Parents 100 × Kids 200 = 20,000`; Dr. Monk `4 × 10 × 4 = 160` rows for just `{Canada, Britain}`). Inner joins combine `×` and `σ` logically and **drop dangling rows** (rows pairing with zero rows on the other side).

| Join Type | Notation | Condition | Common Columns in Output | [[Degree]] |
| --- | --- | --- | --- | --- |
| Conditional (Theta) | `R ⋈_c S` | Any (`= ≠ < ≤ > ≥`) | Both kept (`R.B`, `S.B`) | `|R| + |S|` |
| Equi-Join | `R ⋈_{=} S` | Only `=` (any chosen pairs) | Both kept (`R.B`, `S.B`) | `|R| + |S|` |
| [[Natural Join]] | `R ⋈ S` | `=` on **ALL** common attrs | **One copy** kept | `|R| + |S| − |R ∩ S|` |

**Key equivalences & facts:**
```formula
R ⋈_c S  ≡  σ_c(R × S)
R ⋈ S    ≡  π_L(σ_p(R × S))   [p: all R.Ai = S.Ai; L: attrs(R) ∪ attrs(S)]
```
- `Natural Join ⊂ Equi-Join ⊂ Theta Join`.
- Equi-join works on *differently named* [[Attribute|attributes]] too (e.g., `T1.P = T3.A`).
- `T2 ∪ T3 = 5`, `T2 ∩ T3 = 2`, `T2 − T3 = 2`, `T3 − T2 = 1` on the union-compatible exercise tables.
- Watch dangling rows: `r ⋈_{B<D} s` loses `(7,8,9)`; `S1 ⋈_{S1.sid<R1.sid} R1` loses `(58, Rusty, 10, 35.0)` and `(22, 101, 10/10/96)`; `U ⋈_{A<D ∧ U.B≠V.B} V` keeps only `(1,2,3,7,8,10)` and leaves 4 dangling rows.

```aside
label: Watch out.
tone: warn
One textbook slide loosely writes `R ⋈ S = σ_{R.A = S.A}(R × S)` — remember two fixes: equate **all** common [[Attribute|attributes]] AND apply `π_L` to drop duplicate copies! Also, [[Natural Join]] produces `U ⋈ V` with 4 columns, whereas `U ⋈_{A < D} V` produces 6 columns.
```

```quiz
q: Relations R(A, B, C) and S(A, B, D) are combined using Natural Join (R ⋈ S) versus Equi-Join (R ⋈_{R.A=S.A ∧ R.B=S.B} S). What are their output degrees?
a | Natural Join: 6, Equi-Join: 6 | Natural Join removes duplicate common attributes A and B.
b | Natural Join: 4, Equi-Join: 4 | Equi-Join keeps both copies of R.A, S.A, R.B, S.B.
*c | Natural Join: 4, Equi-Join: 6 | Correct! Natural Join gives (A, B, C, D); Equi-Join gives (R.A, R.B, C, S.A, S.B, D).
d | Natural Join: 5, Equi-Join: 6 | Both common attributes A and B are deduplicated in Natural Join, not just one.
explain: R and S share 2 common attributes: {A, B}.
- Natural Join degree = |R| + |S| − |R ∩ S| = 3 + 3 − 2 = 4 → schema (A, B, C, D).
- Equi-Join degree = |R| + |S| = 3 + 3 = 6 → schema (R.A, R.B, C, S.A, S.B, D).
trap: Equi-Join keeps the exact same schema as Cartesian Product; only Natural Join projects out duplicate columns.
```

```summary
Schema of Theta/Equi-Join = Schema(R × S); Natural Join equates ALL common columns and drops duplicate copies.
```

## 3. Division Operation (`R ÷ S` or `R / S`)

Two equivalent perspectives:
```formula
Perspective 1 (Core):        Q = R / S  is the LARGEST relation Q s.t.  Q × S ⊆ R
Perspective 2 (Exam Fast):   Q(X) = { x | ∀ y ∈ S,  (x, y) ∈ R }   [X = attrs(R) − attrs(S)]
Validity Requirement:        ∅ ⊂ attrs(S) ⊂ attrs(R)   [proper subset!]
```

**Fast checks from the lecture:**
- **Invalid examples:** `r1(a,b) ÷ r2(b,c)` (extra attr `c` in divisor) and `R(A,B) ÷ S(A,B)` (empty quotient schema).
- **No schema matches:** In valid `R(A,B,C,D) ÷ S(B,D) = Q(A,C)`, all three schemas are distinct.
- **Why "largest" matters:** In `r1(a,b) ÷ r2(b)` (`r2 = {1, 3}`), `{1,2,3}` fails `Q × r2 ⊆ r1` (misses `(1,3)`); `{2}` satisfies `Q × r2 ⊆ r1` but is **not largest**; answer is `{2, 3}`.
- **Order-independent:** `R(A,B) ÷ S(A) = Q(B) = {b1, b4}` and `R(A,B) ÷ T(B) = Q(A) = {a1, a2, a3}` because `Q × S ≡ S × Q` up to attribute names.
- **Composite divisor:** `r(A,B,C,D,E) ÷ s(D,E)` (`s = {(a,1), (b,1)}`) yields `{(α,a,γ), (γ,a,γ)}`. Row `(β,a,γ,b,3)` fails because `(b,3) ≠ (b,1)`.
- **Extras allowed:** In `A ÷ B2` (`B2 = {p2, p4}`), `s1` has `{p1, p2, p3, p4}` ⊇ `{p2, p4}`, so `s1` IS included → `{s1, s4}`.

```quiz
q: Given r(A, B, C, D, E) and s(D, E) = {(a, 1), (b, 1)}, if (β, a, γ) appears in r only as (β, a, γ, a, 1) and (β, a, γ, b, 3), is (β, a, γ) in r ÷ s?
a | Yes, because D takes both values a and b | Division requires matching full divisor tuples (D, E), not individual columns separately.
*b | No, because (β, a, γ, b, 1) is missing from r | Correct! (b, 3) does not equal the divisor tuple (b, 1).
c | Yes, because E contains 1 at least once | Every tuple in s must appear paired with (β, a, γ).
d | Invalid expression because s has 2 columns | Multi-attribute divisors are valid as long as attrs(s) ⊂ attrs(r).
explain: Using Perspective 2, (β, a, γ) belongs in r ÷ s iff {(a, 1), (b, 1)} is a subset of the (D, E) pairs appearing with (β, a, γ) in r.
- Paired set for (β, a, γ) is {(a, 1), (b, 3)}.
- Since (b, 1) ∉ {(a, 1), (b, 3)}, (β, a, γ) is excluded.
- Only (α, a, γ) and (γ, a, γ) satisfy both (a, 1) and (b, 1).
trap: For composite divisors, check whole-tuple membership — never check columns D and E independently!
```

```summary
For R ÷ S, verify attrs(S) is a proper subset of attrs(R), then keep every X-value paired with ALL complete tuples of S (extras allowed).
```


## 5. General [[Division Operator]] Laws, Maximality & GATE 2017 Q46

- **General Schema:** `R₁(A ∪ B) ÷ R₂(B) = Q(A)` (`A, B` nonempty disjoint sets; e.g., `R(A, B, C, D) ÷ S(A, C) = Q(B, D)`).
- **Invalid check:** `r₁(a, b)` and `r₂(b, c)` → **neither `r₁ ÷ r₂` nor `r₂ ÷ r₁` is valid** (`{b, c} ⊄ {a, b}` and `{a, b} ⊄ {b, c}`).
- **Inverse of [[Cartesian Product]] (`×`):** For disjoint non-empty `R, S`: **`(R × S) ÷ S = R`** and **`(R × S) ÷ R = S`**.
- **Maximality Rule (T/F Classics):**
  - `R ÷ S = Q ⇒ Q × S ⊆ R` — **TRUE**
  - `Y × S ⊆ R ⇒ Y = R ÷ S` — **FALSE** (`Y` could be a proper subset of `R ÷ S`!)
  - `Y` is the **largest** relation with `Y × S ⊆ R ⇒ Y = R ÷ S` — **TRUE**
- **HW 1 (`R(A,B,C)`, `S1={2}, S2={2,3}, S3={2,3,4}`):** `R÷S1 = {(0,0),(0,1),(1,1)}`, `R÷S2 = {(0,0),(0,1)}`, `R÷S3 = {(0,1)}` → `(0, 1) ∈ R ÷ S3` is **TRUE**.

```quiz
q: GATE CSE 2017 Set 1 Q46: On CR(StudentName, CourseName), T₁ ← π_{CourseName}(σ_{StudentName='SA'}(CR)) and T₂ ← CR ÷ T₁. Which students land in T₂ (and how many rows)?
a | 3 rows ({SC, SD, SF}) | SA trivially took every course taken by SA — don't exclude SA!
*b | 4 rows ({SA, SC, SD, SF}) | Correct! T₁ = {CA, CB, CC}; SA, SC, SD, and SF each take all three (SB misses CA; SE misses CC).
c | 5 rows ({SA, SB, SC, SD, SF}) | SB misses CA!
d | 1 row ({SA}) | Division matches supersets too — SD takes {CA, CB, CC, CD}, so SD qualifies!
explain: `T₁ = {CA, CB, CC}`. Check each student's course set for `⊇ {CA, CB, CC}`:
- `SA: {CA, CB, CC}` ✓ · `SB: {CB, CC}` ✗ · `SC: {CA, CB, CC}` ✓
- `SD: {CA, CB, CC, CD}` ✓ · `SE: {CD, CA, CB}` ✗ · `SF: {CA, CB, CC}` ✓
Result: **`{SA, SC, SD, SF}` = `4` rows**.
trap: Division means *"at least all courses in `T₁`"*, NOT *"exactly the courses in `T₁`"* — `SD` still qualifies even with extra course `CD`!
```

```summary
End of Module 2 · Lectures 3–4. Practice all 44 problems (including HW 1, division laws & GATE 2017 Q46) in the Practice deck!
```
