# 6A · FD Types: Full, Partial & Transitive (Short Note)

All rules, traps & overlap cases on one page.

- **NF Convention:** Non-trivial + single-RHS FDs (`α → y`) only (`Def 1 ≡ Def 2` only for `|RHS|=1` or after dropping `α ∩ β`).
- **Prime / Non-Prime:** In `≥ 1` CK / in NO CK *(find **ALL** CKs first!)*.
- **Full FD:** `∀ a ∈ X, (X − {a}) ↛ A` *(all `|LHS| = 1` are Full!)*.
- **Partial FD:** `∃ a ∈ X, (X − {a}) → A` *(check validity `A ∈ X⁺` first; LHS need not be CK; RHS can be prime!)*.
- **Transitive FD:** `∃ β: α→β, β↛α, β→A, A∉α, A∉β` *(implies `A ↛ α`; `A → β` optional)*.
- **Overlap:** Full + Transitive (`A→D`) · Partial + Transitive (`AB→C` in `{A→C}`).
- **Bonus Trap:** Partial FD on a *non-CK superkey* isn't always transitive (`F={A→B, A→C}: AB→C` fails `β ↛ α`).
- **Codd Catch:** `ABC↔DE→F, AB→D, E→C` has CKs **`ABC, DE, ABE`**.
