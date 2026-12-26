# 5A · Functional Dependencies (Short Note)

Core definition, schema trap, taxonomy, diagrams & PYQs on one page.

- **Definition:** `X → Y ⇔ ∀ t₁, t₂ ∈ r: t₁[X] = t₂[X] ⇒ t₁[Y] = t₂[Y]` (reverse: `Y ← X`; order irrelevant: `AB = BA`).
- **Violation:** Same `X`, different `Y` (`b ≠ c`).
- **Schema vs Instance:** Violated on 1 instance ⇒ **NO** on schema · Satisfied ⇒ **Cannot say**.
- **Trivial FD:** `Y ⊆ X` *(always holds)*.
- **Non-Trivial FD:** `Y ⊈ X` *(allows overlap, e.g., `AB → AC`)*.
- **Completely Non-Trivial FD:** `X ∩ Y = ∅` *("semi-trivial FD" is a myth!)*.
- **Diagrammatic Notation:** Plain vertical stem = LHS · Arrowed stem = RHS.
- **Cardinality Bound:** `AB → C, CD → E ⇒ |E| ≤ |A|·|B|·|D|` (`3³ = 27`).
- **GATE 2000 Q2.24:** Unique `Y` column ⇒ **B (`YZ → X` and `Y → Z`)**.
