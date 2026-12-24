## 1. Subset Construction (NFA → DFA)

Each [[DFA]] state represents a **subset `S ⊆ Q`** of [[NFA]] states. Two automata are equivalent iff **`L(N) = L(D)`**.

- **DFA → NFA:** do nothing (every DFA is already an NFA).
- **Initial state:** `ε-closure(q₀)` (or just `{q₀}` without `ε`-moves).
- **Transition on `a`:** follow all `a`-edges from `q ∈ S`, then take **`ε-closure`**.
- **[[Dead State]]:** if result is `∅`, add trap state `∅` looping on all `a ∈ Σ`.
- **[[Accepting State|Accepting states]]:** any subset `S` with **`S ∩ F ≠ ∅`**.

```summary
Exam tip: if GATE asks for a minimal DFA, skip subset construction — identify L(N) and draw the minimal DFA directly!
```

## 2. Strings Ending with aba

Out of `2⁴ = 16` subsets, only **4** are reachable — and they match the direct [[Minimal DFA]]!

```figure
id: nfa_to_dfa_aba
caption: Subset construction for 'ending with aba' — collapses to 4 reachable states out of 16.
```

```summary
Subset construction only explores subsets reachable from the start state, not all 2^n subsets.
```

## 3. Handling ε-Closure & Dead State

Watch the two places people lose marks: **initial `ε-closure`** (`{1,2}`) and **post-move `ε-closure`** (`{2,3} —a→ {1,2}`).

```figure
id: eps_nfa_to_dfa_sipser
caption: Sipser 1.16(b) — Don't forget ε-closure after every move AND double circles on every subset containing 1!
```

```aside
label: Don't forget accepting subsets!
tone: warn
Both {1,2} and {1,2,3} contain NFA accept state 1, so BOTH must be marked as accepting states.
```

## 4. Minimal vs Non-Minimal DFA Bounds

| Machine (equiv to `n`-state NFA) | State-Count Bound |
| :--- | :--- |
| Subset-construction DFA | `≤ 2^n` reachable states |
| **Unique Minimal DFA** | **`k ≤ 2^n` (always!)** |
| **Non-minimal equiv DFA** | **NO upper bound** (add unreachable states!) |

```aside
label: State explosion.
For "k-th symbol from right is a": minimal NFA = k + 1, minimal DFA = 2^k (e.g., k = 10 → 11 vs 1024!).
```

## 5. Equivalence Bounds PYQs

```quiz
q: GATE CSE 2018 Q6 / IT 2008 Q6: An NFA has n states; its minimal equivalent DFA has k states. Which is necessarily true?
a | k ≥ n | Counterexample: k can be smaller than n (e.g., unreachable or redundant states in the NFA).
b | k = 2^n | GATE 1987 Q2j trap! 'Always 2^n' is FALSE — it is 'AT MOST 2^n'.
*d | k ≤ 2^n | Correct! The unique minimal DFA equivalent to an n-state NFA always has k ≤ 2^n states.
```

```quiz
q: Given a 3-state NFA: (a) ∃ equiv DFA with 20 states? (b) ∃ equiv minimal DFA with 20 states?
*a | (a) True · (b) False | Correct! (a) TRUE — pad with unreachable states; (b) FALSE — minimal DFA is unique and has ≤ 2³ = 8 states!
b | (a) False · (b) False | Without 'minimal', you can always add unreachable states to reach 20 (or > 2^n, or exactly 2^n)!
```

```summary
End of 4. Note: UGC NET 2012 Q44 omitted "minimal" — making the true max unbounded!
```
