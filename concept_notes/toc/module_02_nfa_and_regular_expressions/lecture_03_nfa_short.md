# 3 · NFA (Short Note)

Rules, bounds & traps on one page.

- **`δ`:** `Q × (Σ ∪ {ε}) → 2^Q`. Extra features: non-determinism, `ε/λ`-moves, missing moves (`∅`).
- **Acceptance:** at least **one path** ends in `F` after consuming all symbols.
- **`ε ∈ L`:** `q₀ ∈ F ⇒ ε ∈ L` (converse FALSE due to `ε`-moves!).
- **Null move ≠ null string** — jump without consuming input.
- **`k`-th from right is `a`:** mNFA = **`k + 1`** vs mDFA = **`2^k`**.
- **Complement trap:** swapping `F ↔ Q−F` on an NFA fails (e.g. "ends with `00`" becomes `Σ*`). Convert to DFA first!
