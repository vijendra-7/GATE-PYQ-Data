# 5C · Finding Candidate Keys (Short Note)

Key criteria, Inclusion–Exclusion counting, essential attributes & all 8 PYQs on one page.

- **Tests:** `SK ⇔ X⁺ = R` · `CK ⇔ X⁺ = R ∧ (∀ Y ⊂ X, Y⁺ ≠ R)` · bare **"key"** in GATE always means **CK**.
- **Reverse Trick:** `X` is SK and `Y → X` ⇒ `Y` is SK *(CK if minimal)*.
- **Essential Attributes:** Never on any FD's RHS ⇒ must appear in **every** SK and CK.
- **Pruning Theorem:** If `X` is NOT a SK, no subset drawn strictly from `X⁺` can ever be a SK.
- **Single CK Count:** `|SKs| = 2^(n−k)` for CK size `k` in an `n`-attribute relation.
- **Inclusion–Exclusion:** `R(ABCGHI)` with CKs `{A, B, G}` → `3·2⁵ − 3·2⁴ + 2³ = 96 − 48 + 8 =` **`56` SKs**.
- **GATE 1999 Q1.24:** Ess `{C,E}` → **B (`EC`)**.
- **GATE 2005 Q78:** Ess `{E,H}` → **D (`AEH, BEH, DEH`)**.
- **GATE 2014 S1 Q21:** Ess `{E,F,H}` → **B (`{E,F,H}`)** *(C is a SK, not minimal!)*.
- **GATE 2014 S2:** Q22 NAT = **`19`** · Q21 NAT = **`8`** (`2³`).
- **2002 / 2000 / 1994:** 2002 Q2.25 = **C (`B ↛ C`)** · 2000 Q2.24 = **B (`YZ→X, Y→Z`)** · 1994 Q3.7 = **`NO`**.
