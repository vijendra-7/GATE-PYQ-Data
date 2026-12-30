# Lecture 9A · 2NF Decomposition (Short Note)

Quick-reference rules, formulas, examples, and exam traps for converting relations into [[Second Normal Form|2NF]].

* **Full vs. Partial FD:** `X → Y` is a [[Full Functional Dependency]] if dropping *any* `A ∈ X` breaks it; it is a [[Partial Functional Dependency]] if *some* `A ∈ X` can be dropped while keeping `X → Y`.
* **[[Second Normal Form|2NF]] Condition:** `R` must be in [[First Normal Form|1NF]], and every [[Non-Prime Attribute]] must be fully functionally dependent on *every* [[Candidate Key|CK]] (no `X → A` with `∅ ≠ X ⊂ CK` and `A` non-prime).
* **Auto-2NF Shortcut:** If all CKs are single-attribute, or no [[Non-Prime Attribute]] exists, `R` is automatically in 2NF (assuming 1NF).
* **Why Redundancy Happens:** In `R(a, b, c)` with `CK = ab` and `b → c`, `t1.b = t2.b` forces `t1.c = t2.c`, duplicating `(b, c)` facts across rows.
* **Decomposition Formula:** Fix violation `X → A` using `R1 = (R − X⁺) ∪ X` and `R2 = X⁺`. **Always keep `X` in `R1`** — omitting `X` makes `R1 ∩ R2 = ∅` (lossy Cartesian product).
* **Why Lossless:** `R1 ∩ R2 = X`, and `X → X⁺ = R2` holds (`X` is a [[Superkey]] of `R2`), so `R1 ⋈ R2 = R`.
* **Step-by-Step Beats One-Shot:** Eliminate one 2NF violation at a time, then **re-check every subrelation** (e.g., `R(a, b, c, d, e, f)` → `R1(a, d, f), R2(a, b, c), R3(d, e)`; `Employee1` → `(S, P, H), (S, F, L), (P, N)`).
* **Theorem vs. Trap:** A lossless **and** dependency-preserving 2NF decomposition *always exists* (since `3NF ⊆ 2NF`); however, check dependency preservation explicitly if a removed non-prime attribute sits on another FD's LHS (e.g., `BC → D`, `CD → B`).
* **Multi-CK Trap:** Union *all* candidate keys to list [[Prime Attribute]]s before checking violations (e.g., with `CKs = {ad, bd}`, prime = `{a, b, d}`, non-prime = `{c}`).
