## 1. NFA 5-Tuple & Differences vs DFA

An [[NFA]] is a 5-tuple `M = (Q, Σ, δ, q₀, F)` — identical to a [[DFA]] except for its [[Transition Function]] `δ`.

| Feature | DFA | NFA / ε-NFA |
| :--- | :--- | :--- |
| `δ` | `Q × Σ → Q` | `Q × (Σ ∪ {ε}) → 2^Q` |
| Next state | Always **unique** | 0, 1, or multiple states |
| Extra features | — | Multi-branch · `ε`-moves · missing moves |
| `ε ∈ L`? | **iff** `q₀ ∈ F` | `q₀ ∈ F ⇒ ε ∈ L` (converse FALSE!) |
| Power | Regular languages | **Same!** (`NFA ≡ DFA`) |

```summary
Every NFA can be converted to an equivalent DFA — NFAs add design convenience, not expressive power.
```

## 2. Branching Tree, Dead Moves & ε-Moves

Input `w` is **accepted** iff after consuming ALL symbols of `w`, **at least one path** ends in a final state `q ∈ F`.

- **"Perfect guessing" view:** ignore all dying/rejecting branches — one winning path suffices.
- **No move (`δ(q, a) = ∅`):** that branch dies immediately (design rule: *"just mind your own business"*).
- **[[Null Move]] (`ε` / `λ`):** jump to another state **without reading input** (e.g., `color/colour` via `q₄ —u,ε→ q₅`).

```aside
label: Terminology trap.
tone: warn
A null move (ε/λ) is NOT the null string — it uses the same symbol, but means transitioning without consuming an input character.
```

## 3. Standard NFA Designs (vs Minimal DFA)

| Language | mNFA | mDFA |
| :--- | :---: | :---: |
| Starts with `abb` | `4` | `5` (+ dead) |
| Contains `0101` | `5` | `5` |
| Ends with `01` | `3` | `3` |
| 2nd from left is `a` | `3` | `4` |
| **`k`-th from right is `a`** | **`k + 1`** | **`2^k`** |
| Exactly one `a` (`b*ab*`) | `2` | `3` (+ dead) |
| `Σ*` / `∅` / `{ε}` | `1 / 1 / 1` | `1 / 1 / 2` |

```summary
Classic GATE fact: for k = 10 ("10th symbol from right is a"), mNFA needs 11 states while mDFA explodes to 1024!
```

## 4. Tracing a λ-NFA Without Missing Paths

```figure
id: nfa_q13_lambda
caption: Practice Q13 — Track the full reachable set at each symbol before accepting or rejecting.
```

```quiz
q: Which of these strings are accepted by the λ-NFA above?
a | 00 and 000 | Watch 00: q₀→q₁→(q₀ or q₂). Neither q₀ nor q₂ is final — so 00 is REJECTED!
*b | 01001 and 000 | Correct! 01001 wins via q₀→q₁→q₁→q₀→q₁→q₁; 000 wins via q₀→q₁→q₀→q₁. (00, 10010, 0000 all end at {q₀, q₂} — rejected!)
c | 000 and 0000 | 0000 ends at {q₀, q₂} (non-final). Remember to check every branch!
```

## 5. Guess-and-Check ε-NFA (6 States)

`L = {w ∈ {0,1}* | at least two 0s, OR exactly two 1s}`

```figure
id: nfa_union_6state
caption: Sipser 6-state union ε-NFA — showcases ε-branching and a missing '1' transition dying on a 3rd '1'.
```

```aside
label: Missing-symbol trick (3 symbols).
For "at least one of {a, b, c} is missing" = (a+b)* ∪ (a+c)* ∪ (b+c)*: start state branches via 3 ε-moves to 3 accepting self-loop states — just 4 states total!
```

## 6. Never Flip Final States on an NFA!

Swapping `F ↔ Q − F` gives `L̄` for complete DFAs, **but FAILS for NFAs**.

```quiz
q: What happens if you swap final and non-final states of an NFA M recognizing L?
a | Always accepts L̄ | Counterexample: for 'ends with 00', flipping start state 1 to final makes EVERY string accepted by staying in state 1!
*b | May or may not accept L̄ — convert to DFA first! | Correct! Flipping finals on 'ends with 00' gives L(M') = Σ* (accepts '100' by looping in state 1). Always convert NFA → DFA first!
c | Always accepts Σ* | It can occasionally work (e.g., if the NFA is already a complete DFA), so it's NOT 'never'.
```

```summary
End of 3. Open the Short Note or move to 4 - Equivalence of DFAs & NFAs.
```
