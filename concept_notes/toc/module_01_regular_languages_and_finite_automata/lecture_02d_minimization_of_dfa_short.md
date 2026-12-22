# DFA Minimization

Every theorem, bound, and algorithm step on one page.

### Core Theorems
- **Uniqueness:** Every regular language has a **unique minimal DFA** (up to renaming).
- **Minimality iff:** With **no unreachable states**, a DFA is minimal ⟺ all state pairs are distinguishable.
- **Base rule:** Final and Non-Final states are **never** equivalent (distinguished by `ε`).
- **Length bound:** In an `n`-state DFA, checking strings of length **`≤ n − 2`** is sufficient!

### Method 1 · Equivalent State Merging
- Remove unreachable states → find pairs with identical `F/NF` outcomes → merge (transitive: `p ≡ q, q ≡ r ⇒ p ≡ r`).

### Method 2 · Hopcroft's Partition (`Πₖ`)

`Π₀ = (NF)(F) → split by single-symbol transitions → stop when Πₘ₊₁ = Πₘ`

- **`Πₖ` meaning:** separates all pairs distinguishable by strings of length **`≤ k`**.
- **GATE 2024 Q40:** 5-state DFA reduces to 3 states `{1}, {2,5}, {3,4}` in just one split!
