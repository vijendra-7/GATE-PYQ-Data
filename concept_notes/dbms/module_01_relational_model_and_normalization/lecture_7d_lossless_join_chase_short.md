# Lecture 7D · Lossless Join, Chase & Dep. Preservation (Short Note)

One-page cheat sheet for testing schema decompositions under functional dependencies.

- **Valid decomposition:** `R1 ∪ … ∪ Rk = R` and `Ri ⊆ R` (Attribute Preservation); any missing column ⇒ invalid / lossy.
- **Lossless vs Lossy:** `π_{R1}(r) ⋈ … ⋈ π_{Rk}(r) = r` for **all** legal `r` under `F` (no spurious tuples) vs `⊃ r` for **at least one** legal `r`.
- **Binary test (`k = 2` only):** `(R1 ∩ R2 → R1) ∈ F+` OR `(R1 ∩ R2 → R2) ∈ F+`; `R1 ∩ R2 = ∅` ⇒ lossy.
- **Successive Combining (`k ≥ 3`):** One-way shortcut only! Full merge ⇒ **lossless**; stuck ⇒ **inconclusive** (fails on 5-relation counterexample & Ullman Ex 3.22).
- **Chase (exact, all `k ≥ 2`):** `k × n` table; `a_j` if `Aj ∈ Ri`, else distinct `b_{ij}`. Apply `X → Y` (`a_j` beats `b` across every copy of that `b`). All-`a` row `(a1…an)` ⇒ **lossless**; no change ⇒ **lossy**.
- **Counterexample trick:** Map `a_j` to one constant and each distinct `b_{ij}` to a distinct constant in the stuck Chase table.
- **Dep. Preservation:** `(F1 ∪ … ∪ Fk)+ = F+`, `Fi = { X → Y ∈ F+ | X ∪ Y ⊆ Ri }`. Project **`F+`**, never raw `F` alone (`A→E`, `AC→E`, `C→B` hide in `F+`).
- **Independence & traps:** All 4 `(Lossless × Dep. Pres.)` quadrants exist. Check isolated attributes first (GATE 2021 `D2` `T` ⇒ lossy) and full-`F` closures for [[Candidate Key]]s (GATE 2002 `R1` CKs: `L, P, MN`).
