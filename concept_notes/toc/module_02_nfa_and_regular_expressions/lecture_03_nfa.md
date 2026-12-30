## 1. NFA 5-Tuple & Differences vs DFA

An [[NFA]] is a 5-tuple `M = (Q, Σ, δ, q₀, F)` *(some lectures write `(Q, Σ, F, q₀, δ)` — same components)* — identical to a [[DFA]] except for its [[Transition Function]] `δ`.

**Intuition:** `NFA = DFA + 3 extra powers`: **(1) Non-determinism** (multiple moves on one symbol), **(2) [[Null Move|Null moves]]** (`ε`/`λ` without reading input), and **(3) No moves** (dead/missing transitions).

| Feature | DFA | NFA / ε-NFA |
| :--- | :--- | :--- |
| `δ` | `Q × Σ → Q` | `Q × Σ_ε → P(Q)` (`Σ_ε = Σ ∪ {ε}`, `P(Q) = 2^Q`) |
| Next state | Always **unique** | 0, 1, or multiple states |
| `ε ∈ L`? | **iff** `q₀ ∈ F` | `q₀ ∈ F ⇒ ε ∈ L` (converse **FALSE!**) |
| Power | [[Regular Language]]s | **Same!** (`NFA ≡ DFA` — Theorem 1) |

```aside
label: Empty-string counterexample (q₀ ∉ F).
tone: warn
`q₀` (start, non-final) `—ε→ q₁` (final, loop `a, b`) accepts `Σ*` — including `ε` — even though `q₀ ∉ F`!
```

```summary
Every NFA can be converted to an equivalent DFA — NFAs add design convenience, not expressive power.
```

## 2. Branching Tree, Dead Moves & ε-Moves

Input `w` is **accepted** iff after consuming **ALL symbols of `w`**, **at least one path** ends in a final state `q ∈ F`.

- **"Perfect guessing" view:** ignore all dying/rejecting branches — one winning path suffices.
- **No move (`δ(q, a) = ∅`):** ≡ *dead transition / no transition*. That branch dies immediately and cannot finish reading `w`.
- **[[Null Move]] (`ε` / `λ`):** ≡ *ε-transition / null transition*. Jump to another state **without advancing the input head** (e.g., `color/colour` via `q₄ —u, ε→ q₅`). An NFA may take **any number** of `ε`-moves at any time.

```aside
label: Terminology trap.
tone: warn
A null move (`ε`/`λ`) is **NOT** the null string — same symbol, different meaning (transitioning without consuming input).
```

## 3. Standard NFA Designs (vs Minimal DFA)

Design rule: *"Just mind your own business — care only about the winning pattern."*

| Language | mNFA | mDFA | Key Note |
| :--- | :---: | :---: | :--- |
| Starting with `a` | `2` | `3` | DFA adds dead state |
| Starting with `abb` | `4` | `5` | DFA adds dead state |
| Containing `a` | **`2`** | **`2`** | NFA is NOT always smaller! |
| Contains `0101` | `5` | `5` | — |
| Ends with `a` / `01` | `2 / 3` | `2 / 3` | `q₀` loops `Σ` |
| Ends in `010` or `101` | `7` (`9` w/ `ε`) | — | Shared start saves 2 states |
| `aⁿb` (`n ≥ 0`) / `b*ab*` | `2 / 2` | `3 / 3` | DFA adds dead state |
| `{(10)ⁿ : n ≥ 0}` | `2` | `3` | `q₀* —1→ q₁ —0→ q₀` |
| 2nd from left is `a` | `3` | `4` | `[a/b][a][Σ*]` |
| **`k`-th from right is `a`** | **`k + 1`** | **`2^k`** | `k=10`: `11` vs `1024`! |
| `Σ*` / `∅` / `{ε}` | `1 / 1 / 1` | `1 / 1 / 2` | `{ε}` NFA: 1 final, 0 edges |

```aside
label: Slide error catch.
tone: warn
For the 3-state `λ`-NFA `q₀* —1→ q₁`, `q₁ —0→ q₀`, `q₁ —0,1→ q₂`, `q₂ —λ→ q₀`: the drawn edges accept **`(1(0+1))* = {10, 11}*`**, NOT `(10)*` — always trace every outgoing branch!
```

## 4. Tracing a λ-NFA Without Missing Paths

```figure
id: nfa_q13_lambda
caption: Practice Q13 — Track the full reachable set (with λ-closure) at every symbol before deciding accept/reject.
```

```quiz
q: Which of these strings are accepted by the λ-NFA above (Q13)?
a | 00 and 000 | Watch 00: {q₀}—0→{q₁,q₂}—0→{q₀,q₂}. Neither q₀ nor q₂ is final — so 00 is REJECTED!
*b | 01001 and 000 | Correct! 01001 wins via q₀→q₁→q₁→q₀→q₁→q₁; 000 wins via q₀→q₁→q₀→q₁. (00 and 0000 end at {q₀,q₂}; 10010 dies immediately at ∅!)
c | 000 and 0000 | 0000 ends at {q₀,q₂} (non-final). Remember to check every branch!
explain: Track the exact reachable set for each string (using `q₁ —λ→ q₂`):
- `00`: `{q₀} —0→ {q₁, q₂} —0→ {q₀, q₂}` → Rejected (no final).
- `000`: `... —0→ {q₁, q₂}` (`q₁ ∈ F`) → **Accepted**.
- `0000`: `... —0→ {q₀, q₂}` → Rejected.
- `01001`: winning path `q₀ —0→ q₁ —1→ q₁ —0→ q₀ —0→ q₁ —1→ q₁` (`q₁ ∈ F`) → **Accepted**.
- `10010`: `δ(q₀, 1) = ∅` — **dies immediately on the first symbol** (`∅`)!
trap: Notice `10010` does **NOT** end at `{q₀, q₂}` — it hits a dead transition (`∅`) on symbol `1` (unless `q₀` also had a `1`-edge, which Q13's `0`-only start state does NOT in the diagram above!).
```

## 5. Guess-and-Check ε-NFA (6 States)

`L = {w ∈ {0,1}* | at least two 0s, OR exactly two 1s}`

```figure
id: nfa_union_6state
caption: Sipser 6-state union ε-NFA — only the upper branch uses ε (1 —ε→ 2); the lower branch shares state 1 (loop 0) to save a state!
```

```aside
label: Missing-symbol trick (3 symbols).
For "at least one of {a, b, c} is missing" = `(a+b)* ∪ (b+c)* ∪ (a+c)*`: start state branches via 3 `ε`-moves to 3 accepting self-loop states (`{a,b}`, `{b,c}`, `{a,c}`) — just **4 states** total (vs 7 for a DFA)!
```

## 6. Never Flip Final States on an NFA!

Swapping `F ↔ Q − F` gives `L̄` for complete DFAs, **but FAILS for NFAs**.

```quiz
q: What happens if you swap final and non-final states of an NFA M recognizing L?
a | Always accepts L̄ | Counterexample: for 'ends with 00' (or 'ends with a'), flipping q₀/1 to final makes L(M') = Σ*!
*b | May or may not accept L̄ — convert to DFA first! | Correct! Flipping finals on 'ends with 00' makes states 1 and 2 final, accepting 100 ∉ L̄ (in fact L(M') = Σ*). Always convert NFA → DFA first!
c | Always accepts Σ* | If the NFA happens to be a complete DFA, flipping works — so it is NOT 'always Σ*'.
explain: Counterexample 1 (2 states, *"ends with `a`"*): flipping `q₀` to final accepts every string by looping at `q₀` → `L(N') = Σ* ≠ L̄`. Counterexample 2 (3 states, *"ends with `00`"*): flipping makes **both state 1 AND state 2 final**, so `100` is accepted even though `100 ∈ L`! Always convert to a complete DFA first before complementing.
trap: Remember the result is *"may or may not"*, NOT *"never"* — a complete DFA is technically also an NFA, where flipping *does* work!
```

```summary
End of Lecture 3. Practice all traces & designs in the Practice deck, then open the Short Note.
```
