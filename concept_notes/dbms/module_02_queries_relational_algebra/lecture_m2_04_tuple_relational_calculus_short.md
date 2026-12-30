# M2L9 · Tuple Relational Calculus (Short Note)
Declarative FOL query language: says *what* tuples to return, never *how* or in what order.

- **Syntax:** `{ t | P(t) }`; `t ∈ r` is a [[Tuple]] variable over [[Relation]] `r`, `t.A` / `t[A]` reads [[Attribute]] `A`. Set semantics drop duplicates; attribute order in `{ t.A, t.C | t ∈ r }` is unordered (`π_{A,C} = π_{C,A}`).
- **Two Styles (both in GATE):** **Way-1 (TRC-1, Navathe):** *Logic → Result* (allows `t.A` or `t₁, t₂` on LHS). **Way-2 (TRC-2, Korth/Ramakrishnan):** *Result → Logic* with **1 free variable `t`** on LHS (all RHS variables bound).
- **Select / Project (TRC-2):** `σ_{B=17}(r)` copies all columns (`t.A = x.A ∧ t.B = x.B ∧ x.B = 17`). `π_A(r)`: `{ t | ∃ x ∈ r (t.A = x.A) }`. Combined `π_A(σ_{B=10}(r))`: test `x.B = 10` (never `t.B = 10`, or `B` leaks into output schema!).
- **Equality ≠ Assignment:** `x.A = t.A` is symmetric comparison (*"`x.A` supplies `t.A`"*), not assignment.
- **Set Ops (union-compatible):** `∪ → ∨`, `∩ → ∧`, `− → ∧ ¬∃`. De Morgan turns `¬(∃ y ∈ s (y.A = t.A ∧ y.B = t.B))` into `∀ y ∈ s (y.A ≠ t.A ∨ y.B ≠ t.B)` — inner connective is **∨, never ∧**! Disjoint quantified scopes may reuse `x` (prefer `x, y`).
- **Cross Product & Join:** TRC-1 `A × B = { t₁, t₂ | t₁ ∈ A ∧ t₂ ∈ B }`. Same-named `r(A,B) × s(A,B)` disambiguates `t` as `(A₁, B₁, A₂, B₂)`. In `R(A,B) ⋈ S(A,D)` (TRC-2), `x.A = t.A ∧ y.A = t.A` enforces `x.A = y.A` by transitivity.
- **Division (`R(A,B) ÷ S(B)`):** `{ t.A | t ∈ R ∧ ∀ x ∈ S ∃ y ∈ R (t.A = y.A ∧ y.B = x.B) }`. Checks `⊇` (extra `B`-values ok). Pure TRC forbids `π, σ, ⋈, ×`; read `t ∈ π_A(R)` as shorthand for `∃ z ∈ R (z.A = t.A)`.
- **Safety & Max Trap:** Unguarded `{ t | ∀ x ∈ S (t.sal ≥ x.sal) }` is **unsafe** (admits all values `≥ max`) — add `∃ y ∈ S (t.sal = y.sal)` (or `t ∈ S`). Use `≥`, never strict `>` (`30 > 30` is false → `∅`). Same guard keeps division safe if `S = ∅`.
- **FOL Quantifiers:** `P → Q ≡ ¬P ∨ Q`; `∀ x ∈ r (P(x)) ≡ ∀ x (x ∈ r → P(x)) ≡ ∀ x (¬(x ∈ r) ∨ P(x))` (**∀ →**); `∃ x ∈ r (P(x)) ≡ ∃ x (x ∈ r ∧ P(x))` (**∃ ∧**).
- **Sailors "≥ 2 boats" & "all red boats":** Use two variables `R1, R2 ∈ Reserves` with **`R1.bid ≠ R2.bid`** (not `R1.day ≠ R2.day`). For *all red boats*: `{ S | S ∈ Sailors ∧ ∀ B ∈ Boats (B.color = 'red' → ∃ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid)) }` ≡ `B.color ≠ 'red' ∨ ∃ R ...` (**never `∧`**!).
