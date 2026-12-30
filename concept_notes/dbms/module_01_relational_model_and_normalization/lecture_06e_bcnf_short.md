# Lecture 6E · BCNF & Armstrong's Axioms (Short Note)

One-page rapid revision sheet for [[Boyce-Codd Normal Form|BCNF]], the 3NF-vs-BCNF gap, redundancy, and [[Armstrong's Axioms]].

* **BCNF rule:** Every non-trivial FD `X → A` (`A ∉ X`) must have **`X` as a [[Superkey]]** (removes 3NF's prime-RHS exception!).
* **3NF vs. BCNF gap:** In 3NF but *not* BCNF ⟺ `∃` non-trivial FD **`(Not a SK) → Prime`**.
* **Hierarchy:** **`BCNF ⊂ 3NF ⊂ 2NF ⊂ 1NF`** *(BCNF is strictly stronger than 3NF)*.
* **3NF redundancy:** `Non-SK → Prime` still repeats facts (e.g., `AB ↔ CD, A → C` repeating `(Jaipur, Rajasthan)` across 10k rows).
* **Partial / Transitive FDs:** 3NF allows both when targeting [[Prime Attribute]]s; **BCNF forbids both** to prime *and* non-prime attributes!
* **2-attribute shortcut:** Every binary relation `R(A, B)` is **always in BCNF** (all 4 FD cases have superkey LHS).
* **1-attribute key shortcut:** If every [[Candidate Key]] has size `1`, `R` is **automatically in 2NF** (not necessarily 3NF/BCNF).
* **2NF ≠ 3NF trap:** *"Every non-prime fully dep on every CK"* guarantees **2NF**, NOT 3NF (counterexample: `AB → CD, C → D`).
* **[[Armstrong's Axioms]]:** Reflexivity (`Y ⊆ X ⊢ X → Y`), Augmentation (`X → Y ⊨ XZ → YZ`), Transitivity (`X → Y, Y → Z ⊨ X → Z`).
* **Derived rules:** Decomposition, Union, Left Augmentation, [[Pseudotransitivity]], Addition.
* **Invalid traps:** `XZ → YZ ⊭ X → Y` (no cancellation!) and `(X → Y, W → Y) ⊭ X → W`.
