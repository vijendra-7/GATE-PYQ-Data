## 1. At Least & At Most `k` Symbols

Basic counting DFAs over `Σ = {a, b}` — *at most* adds a [[Dead State]] (`ε` has `0 a's ≤ k`, so `q₀ ∈ F`!).

| Language | Min States | Accepting (`F`) |
| :--- | :---: | :--- |
| Exactly one `a` | `3` | `{1a}` · 2nd `a` → dead |
| At least 2 `a`'s (`≥ 2`) | `3` | `{≥ 2a}` (loops `a, b`) |
| No more than 2 `a`'s (`≤ 2`) | `4` | `{0a, 1a, 2a}` · 3rd `a` → dead (`ε ∈ L`) |
| At least `k` `a`'s | `k + 1` | last state (loops `Σ`) |
| At most `k` `a`'s (incl. `ε`) | `k + 2` | first `k+1` states · `(k+1)`th → dead |

*Shortcut:* At most `k` `a`'s is the exact [[Complement]] of at least `k + 1` `a`'s (both have `k + 2` minimal states).

## 2. `k`-th Symbol from Left is `"a"`

Once position `k` is checked, every remaining symbol loops forever in either the accepting sink or the dead sink. (Strings of length `< k` are **rejected**!)

| Alphabet & Condition | Min States |
| :--- | :---: |
| 2nd from left is `a`, `Σ = {a, b}` or `{a, b, c, d}` | `4` (incl. dead) |
| 3rd from left is `a`, `Σ = {a, b}` | `5` (incl. dead) |
| `k`-th from left is `a`, `\|Σ\| ≥ 2` | **`k + 2`** (incl. dead) |
| `k`-th from left is `a`, **unary `Σ = {a}`** | **`k + 1`** *(no dead state!)* |

## 3. `k`-th Symbol from Right is `"a"`

```figure
id: dfa_2nd_from_right_a
caption: Figure 1 — Minimal 4-state DFA for 2nd from right is a. Start at all non-trigger symbols ('bb'); shift left on each symbol!
```

- **Systematic rule (`|Σ| ≥ 2`):** Group all non-target symbols as `#`. Name **`2ⁿ`** states by the **exact last `n` symbols**; **start = all `#`s** (`bb` for `a`, `aa` for `b`, `000` for `1`); shift rule **`s₁s₂…sₙ —x→ s₂…sₙx`**.
- **Final states = `2ⁿ⁻¹`** *(target symbol fixed at position 1; `n − 1` remaining slots have 2 choices each!)*.
- **Why merging fails:** Combining `aa` and `ab` breaks determinism on `a` (`aa+a→aa` vs `ab+a→ba`).
- **GATE CSE 1991 Q17b (3rd from right is `1` over `{0, 1}`):** mDFA = **`2³ = 8` states** (`4` final: `{100,101,110,111}`); mNFA = **`4` states**. *(Pairwise distinguishable by appending `0^{i−1}`!)*

```quiz
q: Over Σ = {a, b, c}, how many states are in the minimal DFA where the 3rd symbol from the right is a?
a | 27 (3³) | All non-a symbols (b, c) are indistinguishable — treat Σ as {a, #}!
*b | 8 (2³) | Correct! Only 'a' vs '#' matters, so 2³ = 8 states (4 final).
c | 5 | 5 is for 3rd symbol from the LEFT, not from the right.
explain: Map `b, c → #`. States store the last 3 symbols from `{a, #}` → `2³ = 8` states. Fixing the 3rd-from-right slot to `a` leaves `2² = 4` accepting states (`aaa, aa#, a#a, a##`).
trap: Never compute `|Σ|^k` — always collapse non-target symbols into one `#` (`2^k` for any `|Σ| ≥ 2`)!
```

## 4. Special, Finite & Unary Languages

| Language (`Σ = {a, b}`) | Min States | Key Detail |
| :--- | :---: | :--- |
| `Σ*` / `Σ⁺` | `1` / `2` | `Σ*` accepts `ε`; `Σ⁺` rejects `ε` |
| `Σ* − {a, b}` (`\|w\| ≠ 1`) | `3` | `0 (F) → 1 (non-F) → ≥2 (F loop)` |
| `∅` / `{ε}` / `{a, b}` | `1` / `2` / `3` | `{ε}` is NOT empty! |
| `{a, bb, ba, abbab}` | **`8`** | Share 1 terminal final state for `bb, ba, abbab`! |
| Unary `k`-th from left OR right | **`k + 1`** | Both collapse to `\|w\| ≥ k` (no dead state!) |

## 5. Complement of a DFA (`L̄`)

**Precondition:** `M` MUST be a **complete DFA** (include dead state!). Then **`M̄ = (Q, Σ, δ, q₀, Q − F)`**.
- **Proof (`M` minimal ⇒ `M̄` minimal):** If a smaller DFA `N` recognized `L̄`, then `N̄` would recognize `L` with fewer states than `M` — contradiction!
- **Start with `0` complement:** `{0x}̄ = {1x} ∪ {ε}` *(don't forget `∪ {ε}`!)*.
- **Classic 4-state complements:** *No `abb`* (`q₂ —a→ q₁`!) · **GATE CSE 1993** (*no `bbb`*, `q₃` dead) · *No `001`* (`q₂ —0→ q₂`!) · *`≤ 2 a`'s* (flip `≥ 3 a`'s).

```quiz
q: How many states are in the minimal DFA accepting all binary strings that do NOT contain 001?
a | 3 | Complementing a minimal DFA preserves its exact state count.
*b | 4 | Correct! Contains 001 has 4 minimal states, so its complement also has 4.
c | 5 | Only 1 state per matched prefix of 001 plus initial = 4 states total.
explain: Build the complete 4-state minimal DFA for *contains `001`* (`q₀, q₁, q₂, q₃*`, with `q₂ —0→ q₂` and `q₃` looping `0,1`), then flip `F` to `{q₀, q₁, q₂}`. Since `M` is minimal, `M̄` is guaranteed minimal (`4` states).
trap: Forgetting `q₂ —0→ q₂` or forgetting `q₃` is absorbing ruins the complement!
```

```summary
End of Lecture 2B. Complete all 14 problems in the Practice deck, then open the Short Note.
```
