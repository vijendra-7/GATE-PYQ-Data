# Finite Automata & DFA

Definitions, validity traps, and minimal state formulas on one page.

### Hierarchy & Formal Tuple
- **Power:** FA (Regular) ⊂ PDA (CFL) ⊂ LBA (CSL) ⊂ TM (RE)
- **DFA 5-tuple:** `M = (Q, Σ, δ, q₀, F)` with total `δ : Q × Σ → Q`
- **Acceptance:** Ends in `F` after full input (not mid-way!) · tape holds only `Σ`
- **Valid edge cases:** `F = ∅` (`L = ∅`) & `F = Q` (`L = Σ*`) · **`ε` accepted ⇔ `q₀ ∈ F`**

### Design Rules
Track *seen | waiting* · Ignorance → **self-loop** · Hopeless → **dead state** · Unique minimal DFA per regular language.

### Quick State Counts (Pattern length `k`)

| Pattern / Condition | Min States / Rule |
| :--- | :--- |
| Starts with pattern (len `k`) | `k + 2` (incl. dead) |
| Contains / Ends with (len `k`) | `k + 1` |
| Length `> k` | `k + 2` |
| Binary mod `k` transition | `(2r + b) mod k`* |

*\*Not always minimal (e.g., mod 4) — build first, then minimize.*
