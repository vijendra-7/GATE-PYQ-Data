# 4 · DFA ↔ NFA Equivalence (Short Note)

Subset construction & state bounds on one page.

- **Equivalence:** `N ≡ D ⇔ L(N) = L(D)`. Power of DFA = Power of NFA = Regular languages.
- **Subset construction:** start = `ε-closure(q₀)`; move on `a` then `ε-closure`; dead = `∅`; accept iff `S ∩ F ≠ ∅`.
- **State bounds (`n`-state NFA):** unique minimal DFA has **`k ≤ 2^n`**; non-minimal DFA has **no upper bound**.
- **`n = 3` drill:** equiv DFA of 20 states = **TRUE**; minimal DFA of 20 states = **FALSE** (max 8).
- **State explosion:** `k`-th from right = `a`: mNFA `k + 1` vs mDFA `2^k`.
