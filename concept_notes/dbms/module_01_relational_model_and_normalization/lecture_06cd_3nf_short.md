# Lecture 6CD · Third Normal Form (3NF) (Short Note)

One-page rapid revision sheet for 3NF definitions, proof, violations, exceptions, and GATE traps.

* **Classic definition (all CKs):** In [[Second Normal Form]] and no [[Non-Prime Attribute]] is transitively dependent on **any** [[Candidate Key]] (Codd originally said PK only; GATE checks **every** CK).
* **Master test (general 3NF):** For every non-trivial FD `X → A` (`A ∉ X`), either **`X` is a [[Superkey]]** OR **`A` is a [[Prime Attribute]]** (split composite RHS attribute by attribute).
* **Violation rule:** Fails 3NF iff `∃` non-trivial `(Not a Superkey) → (Non-Prime Attribute)` — covers `Non-Prime → Non-Prime`, `Proper subset of CK → Non-Prime`, `(Prime + Non-Prime) \ SK → Non-Prime`, and cross-CK prime mixes not forming a SK.
* **Hierarchy:** Every 2NF violation is a 3NF violation (`2NF violations ⊂ 3NF violations`), so **`3NF ⊂ 2NF ⊂ 1NF`**.
* **Allowed in 3NF:** `Non-Prime → Prime` **never violates 3NF** (it can exist; e.g., `D → B` in `A→BCD, BC→AD, D→B`). Transitive FDs targeting **prime** attributes are allowed (e.g., `A → D → B`).
* **Forbidden in 3NF:** `Non-Prime → Distinct Non-Prime` is **always false** in 3NF; non-prime transitively dependent on a CK is **always false**.
* **Instant shortcut:** If **every attribute is prime** (`Non-Prime = ∅`), `R` is **automatically in 3NF**.
* **3-step exam trap check:** Find **all** CKs (check every arrow, including outer bars!) → label Prime vs. Non-Prime → compute **attribute closures** for 2NF so derived partial FDs (like `A→B, AB→C ⇒ A→C`) aren't missed.
