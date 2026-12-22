# Product Automata & `δ*`

Every definition, final-state rule, and exam shortcut on one page.

### Extended Transition & Table
- **Table markers:** `→` = start state, `*` = final state.
- **`δ*(q, ε) = q`** · **`δ*(q, aw) = δ*(δ(q, a), w)`**
- **`L(M) = { w ∈ Σ* : δ*(q₀, w) ∈ F }`**

### Product DFA · `M₁ × M₂`

`Q = Q₁ × Q₂ · start = (q₀, p₀) · δ((q, p), a) = (δ₁(q, a), δ₂(p, a))`

| Op | Final Condition for `(q, p)` |
| :--- | :--- |
| `L₁ ∩ L₂` | `q ∈ F₁` **AND** `p ∈ F₂` |
| `L₁ ∪ L₂` | `q ∈ F₁` **OR** `p ∈ F₂` |
| `L₁ − L₂` | `q ∈ F₁` **AND** `p ∉ F₂` |
| `L₂ − L₁` | `q ∉ F₁` **AND** `p ∈ F₂` |
| `L₁ Δ L₂` | **XOR** (in exactly one) |

### Exam Shortcuts
- Product DFA does **NOT** guarantee minimality — minimize afterwards!
- Max states = `|Q₁| × |Q₂|`; expand only **reachable** pairs.
- Disjoint sets (`A ∩ B = ∅`): `A Δ B = A ∪ B`.
- **GATE 2015:** ending in `a` ∩ ending in `b` = `∅` → **`1` state** (not `4`).
