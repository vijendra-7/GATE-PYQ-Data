## 1. Language Recognition & Automata

In TOC, we recognize languages using theoretical mathematical machines (automata) — sets of rules, notations, and conventions, not physical hardware.

A machine **`M` recognizes language `L`** iff it accepts **ALL & ONLY** the strings in `L`: every `w ∈ L` is **accepted**, and every `x ∉ L` is **rejected**.

```figure
id: chomsky_hierarchy
caption: Figure 1 — Language classes & their recognizing automata (power increases outward). Unrecognizable languages sit outside RE.
```

| Automaton | Language Class |
| :--- | :--- |
| **Finite Automata (FA)** | Regular |
| **Pushdown Automata (PDA)** | Context-Free (CFL) |
| **Linear Bounded (LBA)** | Context-Sensitive (CSL) |
| **Turing Machine (TM)** | Recursively Enumerable (RE / *Turing-recognizable*) |

```summary
Power grows strictly from FA → PDA → LBA → TM.
```

## 2. Anatomy & Working of an FA

Every FA is a 5-tuple `M = (Q, Σ, δ, q₀, F)` *(some textbooks write `s` instead of `q₀`)* with finite memory: `Q` (states), `Σ` ([[Alphabet]]), `δ` ([[Transition Function]]), `q₀ ∈ Q` (start — incoming arrow with **no source**), `F ⊆ Q` ([[Accepting State|accepting states]], double circle — may be empty, singleton, or multiple).

- **3 parts:** Input Tape + Read Head + Finite Control.
- **Input tape & `ε`:** Cells store **only symbols of `Σ`**. `w = ε` means **0 cells (empty tape)** — never write `ε` inside a cell!
- **Reading a symbol** = move the read head to the next cell on the right.
- **`L(M) = { w ∈ Σ* | M accepts w }`** (*ALL & ONLY* accepted strings — never list just 2 sample strings!). Every FA recognizes **exactly one** language.

```aside
label: Watch out.
tone: warn
An FA does NOT accept the instant it passes through a final state — it accepts iff it **ENDS** in a final state after reading the entire string (e.g., `00101` in odd `#1`s visits `q₁` twice yet finishes in `q₀` → REJECTED).
```

### Warm-Up Models

| Model | Structure |
| :--- | :--- |
| **Electric Bulb** | 2 states (`nolight`, `light`) · `Σ = {0 (off), 1 (on)}` · `F = {light}` |
| **Fan Regulator** | 4 states (`0–3`) · `Σ = {C, A}` · `F = {2, 3}` |
| **Automatic Door** | 2 states (`close`, `open`) · `Σ = {L, R, N}` · ends with `L` or `R` |

```summary
An FA accepts a string iff the entire input finishes on a double-circle state.
```

## 3. Formal DFA & Validity Checks

`δ : Q × Σ → Q` *(total function)* — in a [[DFA]], **every state** on **every symbol of `Σ`** must have **exact one** outgoing arrow.

| Case | Valid DFA? |
| :--- | :---: |
| Missing transition for some `(q, a)` | **No** |
| Two transitions for the same `(q, a)` | **No** *(that's an [[NFA]])* |
| `F = ∅` (no accepting states) | **Yes** (`L = ∅`) |
| `F = Q` (all states accepting) | **Yes** (`L = Σ*`) |

```quiz
q: If a DFA has 4 states, Σ = {0, 1}, complete transitions, and F = ∅, what is L(M)?
a | Invalid DFA | F = ∅ is completely valid — a DFA does not need any final state.
*b | ∅ (empty language) | Correct! No string can end in a final state, so L(M) = ∅.
c | {ε} | {ε} would require q₀ ∈ F, which is false since F = ∅.
explain: `F ⊆ Q` explicitly permits `F = ∅`. As long as `δ : Q × Σ → Q` is total (every state has exactly one `0`-edge and one `1`-edge), the machine is a valid DFA recognizing `∅` (zero strings accepted).
trap: Beginners often reject DFAs with `F = ∅` — missing transitions invalidate a DFA, NOT an empty accepting set!
```

```summary
Exactly one arrow per symbol per state; F can be empty, full, or anything in between.
```

## 4. Empty String (`ε`) & Design Rules

- **Rule for `ε`:** Empty tape → nothing to read → stay at `q₀`. Hence **`ε ∈ L(M) ⇔ q₀ ∈ F`**.
- **Design flow:** (1) Understand `L` (test valid vs invalid strings); (2) Label states by *what you saw* vs *what you're waiting for* (underline notation: `w x̲`); (3) **Ignorance → self-loop**; (4) **Hopeless → [[Dead State]]** looping `Σ`; (5) Complete every `(state, symbol)`.
- **Minimal DFA:** Every [[Regular Language]] has infinitely many DFAs, but a **unique [[Minimal DFA]]** (up to state renaming).

## 5. Starts With, Substring & Ends With

```figure
id: dfa_ends_01
caption: Figure 2 — Minimal DFA for strings ending with 01. For contains 01, turn q₂'s outgoing 0,1 into a self-loop.
```

| Language (`\|Σ\| ≥ 2`) | Type | Min States | Key Trap |
| :--- | :--- | :---: | :--- |
| Starts with `a` / `ab` | Prefix | `3` / `4` | `q₁` (`a`) on `a` → **Dead** (not loop!) |
| Contains `a` / `01` / `001` / `000` | Substring | `2` / `3` / `4` / `4` | `001`: `q₃` (`00`) on `0` → **stays `q₃`**! |
| Ends with `a` / `01` | Suffix | `2` / `3` | `01`: `q₂` on `0` → `q₁`; on `1` → `q₀` |

*Pattern length `k ≥ 1` (`|Σ| ≥ 2`):* **Starts with:** `k + 2` *(incl. dead; unary = `k + 1`)* · **Contains / Ends with:** `k + 1`.

## 6. Parity, Length & Exact Counts

| Language (`Σ = {a, b}`) | States | Accepting (`F`) |
| :--- | :---: | :--- |
| Odd / Even length | `2` | `{odd}` / `{even}` (`ε ∈ even`) |
| `\|w\| > k` *(e.g. `> 5`)* / `\|w\| ≥ k` | `k+2` / `k+1` | `{>5}` (`7` states) |
| Even `#a`'s | `2` | `{even a}` (`b` loops; `ε ∈ L`) |
| Even `#a` **OR** odd `#b` | `4` | `{ee, eo, oo}` (`ε ∈ L`) |
| Even `#a` **AND** odd `#b` | `4` | `{eo}` (`ε ∉ L`) |
| `aⁿb` (`n ≥ 0`) | `3` | after `b` (`a,b → dead`) |
| Exactly one `a` (`bⁿabᵐ`) | `3` | seen 1 `a` (`2nd a → dead`) |
| At least two `a`'s | `3` | `{≥ 2a}` (`a,b` loop) |
| At most two `a`'s | `4` | `{0a, 1a, 2a}` (`3rd a → dead`, `ε ∈ L`) |

## 7. Modulo & Decimal Divisibility

- **`|w| mod 3 = 0`:** 3 states (`R₀` final); both `a, b` advance `0→1→2→0`.
- **`#a(w) mod 3 = 0`:** 3 states (`R₀` final); `a` cycles `0→1→2→0`; `b` loops.
- **Base-`B` divisible by `k`:** **`δ(r, d) = (B·r + d) mod k`** (binary `B = 2`: `(2r + b) mod k`).

```figure
id: dfa_mod3_binary
caption: Figure 3 — Binary strings divisible by 3 (assuming ε accepted). Concrete check: 1|0 = 2, 1|1 = 3≡0, 10|0 = 4≡1, 10|1 = 5≡2.
```

```aside
label: Decimal(ε) & non-minimal mod-4 trap!
tone: warn
(1) **`Decimal(ε)` is UNDEFINED** — exams must specify whether `ε` is accepted (if rejected, add a separate non-final start state!).
(2) The `k`-state remainder DFA is **NOT always minimal**: binary mod `4` has **`Rem 1 ≡ Rem 3`** (`0→Rem 2, 1→Rem 3`), merging into **3 minimal states** (if `ε` accepted) or **4 states** (if `ε` rejected)!
```

```quiz
q: In the binary mod-3 DFA above, what is δ(R₂, 0)?
a | R₀ | (2×2 + 0) mod 3 = 4 mod 3 = 1, not 0.
*b | R₁ | Correct! (2×2 + 0) mod 3 = 4 mod 3 = 1 → state R₁.
c | R₂ | δ(R₂, 1) = (2×2 + 1) mod 3 = 2 (R₂). On bit 0 it goes to R₁.
explain: Appending bit `0` shifts binary value left (multiplies by 2) and adds `0`: from `Rem 2` (e.g., `10₂ = 2`), appending `0` yields `100₂ = 4`, and `4 mod 3 = 1` → **`R₁`**.
trap: Formula `δ(r, b) = (2r + b) mod k` works for *every* base-2 divisibility DFA — always minimize afterward!
```

```summary
End of Lecture 2A. Practice all 15 checks & designs in the Practice deck, then open the Short Note.
```
