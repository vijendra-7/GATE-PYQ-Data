## 1. Language Recognition & Automata

In TOC, we mostly recognize languages using theoretical mathematical machines (automata) — rules and notations, not physical hardware.

A machine **M recognizes language L** iff: for every `w ∈ L`, M **accepts** `w`; and for every `x ∉ L`, M **rejects** `x`.

```figure
id: chomsky_hierarchy
caption: Figure 1 — Language classes & their recognizing automata (power increases outward). Unrecognizable languages sit outside RE.
```

| Automaton | Language Class |
| :--- | :--- |
| **Finite Automata (FA)** | Regular |
| **Pushdown Automata (PDA)** | Context-Free (CFL) |
| **Linear Bounded (LBA)** | Context-Sensitive (CSL) |
| **Turing Machine (TM)** | Recursively Enumerable (RE) |

```summary
Power grows strictly from FA → PDA → LBA → TM.
```

## 2. Anatomy & Working of an FA

Every Finite Automaton is a 5-tuple `M = (Q, Σ, δ, q₀, F)` with an extremely limited (finite) memory.

- **Q** — finite set of states
- **Σ** — finite input [[Alphabet]]
- **δ** — [[Transition Function]] (state, symbol → next state)
- **q₀ ∈ Q** — unique initial (start) state (incoming arrow)
- **F ⊆ Q** — set of accepting (final) states (double circle)

### Input Tape & Acceptance

- Input tape cells store **only symbols of Σ** — never write `ε` inside a cell!
- Read head scans left-to-right, consuming one cell per transition.
- **Language of M:** `L(M) = { w ∈ Σ* | M accepts w }`. Every FA recognizes **exactly one** language (possibly `∅`).
- **[[Regular Language]]:** A language L is regular iff some FA recognizes it.

```aside
label: Watch out.
tone: warn
An FA does NOT accept the instant it passes through a final state — it accepts iff it ENDS in a final state after reading the entire string.
```

### Warm-Up Models

| Model | Structure |
| :--- | :--- |
| **Electric Bulb** | 2 states (`nolight`, `light`) · Σ = `{0, 1}` |
| **Fan Regulator** | 4 states (`0–3`) · Σ = `{C, A}` · F = `{2, 3}` |
| **Automatic Door** | 2 states (`close`, `open`) · accepts strings ending with `L` or `R` |

```summary
An FA accepts a string iff the entire input finishes on a double-circle state.
```

## 3. Formal DFA & Validity Checks

Every rule for FAs applies to both DFAs and NFAs. The **only** difference is the transition function `δ`.

`δ : Q × Σ → Q` *(total function)* — in a [[DFA]], **every state** on **every alphabet symbol** must have **exactly one** outgoing transition.

| Case | Valid DFA? |
| :--- | :--- |
| Missing transition for some `(q, a)` | **No** |
| Two transitions for the same `(q, a)` | **No** |
| `F = ∅` (no accepting states) | **Yes** (`L = ∅`) |
| `F = Q` (all states accepting) | **Yes** (`L = Σ*`) |

```quiz
q: If a DFA has 4 states, Σ = {0, 1}, complete transitions, and F = ∅, what is L(M)?
a | Invalid DFA | F = ∅ is completely valid — a DFA does not need any final state.
*b | ∅ (empty language) | Correct! No string can end in a final state, so L(M) = ∅ (empty language).
c | {ε} | {ε} would require q₀ ∈ F, which is false since F = ∅.
```

```summary
Exactly one arrow per symbol per state; F can be empty, full, or anything in between.
```

## 4. Empty String (ε) & Design Rules

How to handle `ε` correctly and think systematically before drawing any DFA.

```aside
label: Rule for ε.
For w = ε, the tape is empty (nothing to read), so the DFA stays at q₀. Therefore, ε is accepted iff q₀ ∈ F.
```

### DFA Design Guidelines

1. **Understand L first** — test small strings in L vs not in L before drawing.
2. **Think state by state** — label each state with two facts: *what you already saw* | *what you're still waiting for*.
3. **Ignorance → Self-loop** — if a symbol doesn't change your progress, loop on the same state.
4. **Hopeless situation → Dead (trap) state** — if nothing ahead can ever save the string, transition to a non-final [[Dead State]] looping on all `Σ`.
5. **Complete every state** — check every symbol in `Σ` leaves every state exactly once.

```aside
label: Minimal DFA.
Every regular language has infinitely many equivalent DFAs, but a unique minimal DFA (fewest possible states).
```

```summary
ε ∈ L(M) ⇔ q₀ ∈ F. Self-loop for ignorance; dead state for hopeless prefixes.
```

## 5. Starts With, Substring & Ends With

The three foundational string-pattern DFAs — know the minimal state counts and transitions cold.

```figure
id: dfa_ends_01
caption: Figure 2 — Minimal DFA for strings ending with 01. For contains 01, turn q₂'s outgoing 0,1 into a self-loop.
```

| Language | Type | Min States |
| :--- | :--- | :--- |
| Starts with `a` | Prefix | `3` (incl. dead) |
| Starts with `ab` | Prefix | `4` (incl. dead) |
| Contains `a` | Substring | `2` |
| Contains `01` | Substring | `3` |
| Contains `001` | Substring | `4` |
| Contains `000` | Substring | `4` |
| Ends with `a` | Suffix | `2` |
| Ends with `01` | Suffix | `3` |

```summary
Pattern of length k → Starts with: k + 2 states (incl. dead) · Contains: k + 1 states · Ends with: k + 1 states.
```

## 6. Parity, Length & Exact Counts

Common GATE building blocks over `Σ = {a, b}`.

| Language (Σ = {a, b}) | States | Accepting (F) |
| :--- | :--- | :--- |
| Odd length | `2` | `{odd}` |
| Even length (incl. `ε`) | `2` | `{even}` (`q₀ ∈ F`) |
| Length > 5 (`|w| > 5`) | `7` | `{|w| > 5}` |
| Even `#a`'s | `2` | `{even a}` (`b` loops) |
| Even `#a`'s **OR** odd `#b`'s | `4` | `{ee, eo, oo}` |
| Even `#a`'s **AND** odd `#b`'s | `4` | `{eo}` |
| `aⁿb` (`n ≥ 0`) | `3` | after `b` (dead on `a/b`) |
| Exactly one `a` | `3` | seen 1 `a` (dead on 2nd) |

```aside
label: Note on ε.
Since |ε| = 0 is even, ε is accepted by Even length, Even #a's, and Even #a's OR odd #b's (since 0 a's is even).
```

```summary
Combine two independent parity conditions by tracking pairs — 2 × 2 = 4 states; only F changes between AND vs OR.
```

## 7. Modulo & Decimal Divisibility

Remainder states let a finite machine track arbitrary-length divisibility.

- **Length mod 3 = 0:** 3 states (`R₀, R₁, R₂`); cycle on `a, b`; `F = {R₀}`.
- **`#a(w)` mod 3 = 0:** 3 states; `a` cycles `0 → 1 → 2 → 0`; `b` self-loops everywhere.
- **Binary divisible by `k`:** From remainder `r` reading bit `b`, transition to **`(2r + b) mod k`** (assume `ε` accepted unless stated otherwise).

```figure
id: dfa_mod3_binary
caption: Figure 3 — Binary strings divisible by 3 (assuming ε accepted). Rule: δ(r, b) = (2r + b) mod k.
```

```aside
label: Watch out.
tone: warn
For decimal divisibility, the k-state remainder DFA is NOT guaranteed to be minimal (e.g., binary divisible by 4 has redundant states!). Always construct the DFA first, then minimize.
```

```quiz
q: In the binary mod-3 DFA above, what is δ(R₂, 0)?
a | R₀ | (2×2 + 0) mod 3 = 4 mod 3 = 1, not 0.
*b | R₁ | Correct! (2×2 + 0) mod 3 = 4 mod 3 = 1 → state R₁.
c | R₂ | δ(R₂, 1) = (2×2 + 1) mod 3 = 2 (R₂). On bit 0 it goes to R₁.
```

```summary
End of Lecture 2A. Switch to the Short Note for rapid recall.
```
