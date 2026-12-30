# Mod 2 · Lecture 3,4 · Relational Algebra: Join, Division & Queries (Short Note)

Core operators, self-join counting patterns, inner join hierarchy, and relational division at a glance.

- **6 Basic vs Derived Operators:** Core = `σ, π, ∪, −, ρ, ×`. Derived add no expressive power: `R ∩ S ≡ R − (R − S)`, `R ⋈_c S ≡ σ_c(R × S)`, `R ⋈ S ≡ π_L(σ_p(R × S))`, plus Equi-Join, Outer Join, and Division (`÷`). All expressions follow set semantics (duplicates dropped).
- **Table-Count Heuristic:** Count how many rows must be inspected *simultaneously* to verify one answer row (1 row → 1 table; 2 rows → 2 tables/copies; k rows → k copies via `ρ`).
- **Twitter Self-Join Templates (`T(u1, u2)`):** Mutual pair: `T1.u1=T2.u2 ∧ T1.u2=T2.u1` (add `T1.u1 ≠ T1.u2` to ban self-follows). At least `k` distinct: `k` copies + **all `k(k−1)/2` pairwise `≠` checks** (`≠` is NOT transitive!). Exactly `k` = `(At least k) − (At least k+1)`.
- **Conditional (Theta) Join (`R ⋈_c S`):** Any comparison (`= ≠ < ≤ > ≥`). Output schema = `Schema(R × S)` (degree `|R| + |S|`, common names prefixed). Unmatched **dangling rows** from *both* sides are silently dropped.
- **Equi-Join:** Special case of Theta Join using only `=` (works on differently named columns like `T1.P = T3.A`). Still keeps **both** equated columns (`|R| + |S|` degree).
- **[[Natural Join]] (`R ⋈ S`):** Special case of Equi-Join equating **ALL** common-named [[Attribute|attributes]] and projecting out duplicates (`degree = |R| + |S| − |R ∩ S|`). Never confuse with `σ_{R.A=S.A}(R × S)`!
- **Cardinality Trap:** If a join value occurs `m` times in `R` and `n` times in `S`, equi/natural join yields `m × n` matching rows (`T1 ⋈_{T1.C=T3.C} T3` gives `2 × 2 = 4` rows). Always verify MCQ option tuples appear in `R` and `S` first.
- **Division — Two Equivalent Views:** Perspective 1 (core): `R ÷ S` is the **largest** `Q` such that `Q × S ⊆ R` (non-maximal `Q` is wrong!). Perspective 2 (fast): keep every `x` whose paired `Y`-values in `R` contain **every complete tuple** of `S` (extras allowed; `Q × S ≡ S × Q` up to names, so column order doesn't matter).
- **Division Validity Trap:** Valid iff `∅ ⊂ attrs(S) ⊂ attrs(R)` (**proper** subset!). `r1(a,b) ÷ r2(b,c)` and `R(A,B) ÷ S(A,B)` are *undefined* (not `∅`). For composite divisors like `s(D,E)`, match whole tuples `(D,E)` together — `(b,3)` does NOT satisfy `(b,1)`.

- **Inverse of `×` (disjoint, non-empty):** **`(R × S) ÷ S = R`** and **`(R × S) ÷ R = S`**.
- **Validity Trap:** `r₁(a, b)` & `r₂(b, c)` → **BOTH** `r₁ ÷ r₂` and `r₂ ÷ r₁` are **INVALID** (neither schema is a subset of the other!).
- **Maximality Rule:** `Q = R ÷ S ⇒ Q × S ⊆ R` (**TRUE**); `Y × S ⊆ R ⇒ Y = R ÷ S` (**FALSE** — needs `Y` to be the **largest** such relation!).
- **GATE CSE 2017 S1 Q46:** `T₁ = π_{CourseName}(σ_{StudentName='SA'}(CR))`, `T₂ = CR ÷ T₁` → students taking *all* courses of `SA` (`{SA, SC, SD, SF}` = **`4` rows**).
