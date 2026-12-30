# M2-L1 · Relational Algebra: Basics, σ, π & Set Ops (Short Note)
Procedural formal query language introduced by E. F. Codd; foundation for DBMS query optimization.

- **Procedural vs. Declarative:** RA specifies *what & how* (step-by-step recipe); RC and SQL specify *what* (declarative). SQL is majorly RC, minorly RA.
- **Closure Property:** Every RA operator takes 1–2 relation instances and outputs a new relation instance. Original database never changes.
- **6 Basic Operators:** `σ` (Selection), `π` (Projection), `×` ([[Cartesian Product]]), `−` (Set-Difference), `∪` (Union), `ρ` (Rename).
- **Derived Operators:** `∩` (Intersection), `⋈` ([[Natural Join]]), `⋈_c` (Theta-Join), `÷` (Division) — simplify queries without adding expressive power.
- **Selection (`σ_p(R)`):** Horizontal row filter; degree unchanged; `0 ≤ |σ_p(R)| ≤ |R|`. Evaluates **one tuple at a time** (cannot directly find MAX).
- **Projection (`π_L(R)`):** Vertical column filter with **duplicate elimination**; degree `= |L|`; `|π_L(R)| ≤ |R|`. Preserves cardinality across all instances **iff `L` is a [[Superkey]]**.
- **Commutativity Laws:** `σ` commutes with `σ` (`σ_{C₁}(σ_{C₂}(R)) ≡ σ_{C₂}(σ_{C₁}(R))`). `π` does **not** commute with `π` (`π_Y(π_Z(R)) ≡ π_Y(R)` iff `Y ⊆ Z`).
- **σ & π Transformation Trap:** `σ_C(π_A(R)) → π_A(σ_C(R))` is **always valid** (if LHS is valid). Reverse `π_A(σ_C(R)) → σ_C(π_A(R))` is **incorrect** in general (GATE CSE 1998).
- **Set Ops & Union Compatibility:** `∪, ∩, −` require same [[Degree]] and `Domain(aᵢ) = Domain(bᵢ)` in order (column names ignored; left operand names the output). `r − s ≠ s − r`.
- **[[Cartesian Product]] (`R × S`):** No union compatibility needed; degree `= m + n`, cardinality `= |R| × |S|`.

- **Intersection (`∩`) Is Derived (NOT Basic!):** `R ∩ S = R − (R − S) = S − (S − R) = (R ∪ S) − ((R − S) ∪ (S − R)) = [(R ∪ S) − (R − S)] − (S − R)`. *(TRAP: `(R ∪ S) − ((R − S) − (S − R))` = `{2, 3}`, WRONG!)*
- **[[Cartesian Product]] (`×`):** Needs **NO** [[Union Compatibility]]! `|r × s| = |r| × |s|`, `Arity(r × s) = Arity(r) + Arity(s)`. Disambiguate shared column names via `R.b, S.b` (preferred) or position.
- **Algebra Laws:** `∪`, `∩`, `×` are **commutative & associative** (`×` up to column order); **`−` is NOT commutative**. RA **never modifies the original DB**!
- **[[Rename Operator]] (`ρ`) & Assignment (`←`):** `ρ_S(R)` (table), `ρ_(B₁…Bₙ)(R)` (cols), `ρ_{S(B₁…Bₙ)}(R)` (both); `myRel ← (r − s) ≡ ρ_{myRel}(r − s)`. Essential for **self-joins** (`T × ρ_{T₂}(T)`).
- **6 Core Operators:** `σ, π, ×, ∪, −` (basic 5) + `ρ` (rename).
