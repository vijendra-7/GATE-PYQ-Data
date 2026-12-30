## 1. Intuition First: Counting & Left-Side Checks

- **At least `k` `a`'s (`k + 1` states):** Count `0, 1, …, k` on `a` (loop `b` everywhere); at `k`, accept forever (`a, b` loop).
- **At most `k` `a`'s (`k + 2` states):** Accept counts `0, 1, …, k` (**`ε` is ACCEPTED** because `0 ≤ k`!); the `(k+1)`-th `a` is **hopeless** → [[Dead State]] looping `a, b`. *(Also equals the complement of "at least `k + 1` `a`'s"!)*
- **`k`-th symbol from LEFT is `a`:** Strings shorter than `k` are **rejected**. Walk `k − 1` steps unconditionally (`Σ`), branch on position `k` (`a` → accepting sink looping `Σ`; all other symbols `Σ − {a}` → dead sink looping `Σ`). Once decided, it never changes!
  - **`|Σ| ≥ 2`:** **`k + 2` states** (even for `Σ = {a, b, c, d}`, all non-`a` symbols share one dead edge!).
  - **Unary `Σ = {a}`:** **`k + 1` states** (no non-`a` symbol exists — collapses to `|w| ≥ k`!).

```summary
Stay attentive on unary Σ = {a}: we get so used to binary strings that we accidentally add dead states or write 2ᵏ!
```

## 2. `k`-th Symbol from RIGHT — Full Derivation & Shift-Register Rule

Unlike left-side checks, you **never know when the string will end** — so you must remember the **exact last `n` symbols** seen!

### Why Merging Fails (3-State Attempt for 2nd-from-Right `a`)

Suppose you try to merge `aa` and `ab` into one accepting state `q₂`:
- If last 2 symbols were `aa`, reading `a` gives `aaa` (still in `q₂`!).
- If last 2 symbols were `ab`, reading `a` gives `aba` (last 2 = `ba`, must go to `q₁`!).
Two different next states for `(q₂, a)` → **NOT a DFA!** You *must* keep all `2ⁿ` states separate.

### The 3-Step Shift-Register Construction (`|Σ| ≥ 2`)

```figure
id: dfa_2nd_from_right_a
caption: Figure 1 — 2nd from right is 'a'. Non-target symbols stay at 'bb' until trigger 'a' arrives!
```

1. **Collapse alphabet:** Replace every non-target symbol with `#` (`Σ = {a, b, c}` → `{a, #}`).
2. **Name states & pick `q₀`:** Label all `2ⁿ` states by the last `n` symbols. Set **`q₀` = all `#`s** (e.g., `bb` for `a`, `aa` for `b`, `bbb` for 3rd-from-right `a`, `000` for 3rd-from-right `1`) so leading non-targets loop harmlessly until the trigger symbol arrives!
3. **Shift-register rule:** From state `s₁s₂…sₙ` on symbol `x`, move to **`s₂…sₙx`**.
- **Final-state count = `2ⁿ⁻¹`:** Fix slot 1 (the `n`-th from right) to the target symbol; the remaining `n − 1` slots each have 2 choices → **`2ⁿ⁻¹`**. *(Watch slide P44 typo saying "States" instead of "Final States"!)*
- **Complete 8-state list for 3rd-from-right `a`:** `{bbb, bba, bab, baa, abb, aba, aab, aaa}` *(watch slide P39 typo duplicating `bbb` and omitting `baa`!)*.

### GATE CSE 1991 Q17b (Complete Answer + Proof!)

*"Binary strings whose 3rd symbol from right is `1`: give an NFA, state mDFA count, and justify briefly."*
- **4-state [[NFA]]:** `q₀` (loop `0,1`) `—1→ q₁ —0,1→ q₂ —0,1→ q₃*`.
- **mDFA:** **`2³ = 8` states** (`start = 000`, **`F = {100, 101, 110, 111}`**).
- **Justification ([[Distinguishability]]):** Any two distinct 3-bit suffixes `x = x₁x₂x₃` and `y = y₁y₂y₃` differ at some position `i ∈ {1, 2, 3}` (say `xᵢ = 1, yᵢ = 0`). Appending `0^{i−1}` puts bit `i` in the 3rd-from-right slot, so one string is accepted and the other rejected — proving all 8 states are pairwise distinguishable!

```summary
n-th from right: mNFA = n + 1 · mDFA = 2ⁿ (2ⁿ⁻¹ final) for |Σ| ≥ 2 · Unary Σ = {a} collapses to n + 1!
```

## 3. Finite Languages & Sharing Terminal Final States

- **`Σ*` (1 state)** vs **`Σ⁺` (2 states)**: differ on `ε`.
- **`Σ* − {a, b}` (3 states)**: accepts `|w| ≠ 1` (includes `ε`!).
- **`∅` (1 state, non-final)** vs **`{ε}` (2 states, `q₀* → dead`)**: `{ε}` is NOT empty!
- **Worked sharing example — `L = {a, bb, ba, abbab}` (`8` minimal states, NOT 10!):**
  Build the longest spine first (`q_ε —a→ q_a* —b→ q_ab —b→ q_abb —a→ q_abba —b→ q_end*`), branch `q_ε —b→ q_b —a,b→ q_end*`, and route unused edges to `dead`. Notice `bb`, `ba`, and `abbab` have **zero valid continuations**, so they share **one** terminal final state `q_end*` — while `q_a*` *cannot* merge with `q_end*` because `a` extends to `abbab`!

## 4. Complement of a DFA (`M̄`) & 2-Line Minimality Proof

**Precondition:** `M` MUST be a **complete** DFA (every dead state drawn!). Then **`M̄ = (Q, Σ, δ, q₀, Q − F)`** recognizes `L̄`.
- **Why `M` minimal ⇒ `M̄` minimal:** If some smaller DFA `N` recognized `L̄`, complementing `N` would produce `N̄` recognizing `L` with fewer states than `M` — contradiction!
- **Easy complement trap:** For `L = {0x | x ∈ {0,1}*}` (*starts with `0`*), **`L̄ = {1x | x ∈ {0,1}*} ∪ {ε}`** — don't drop `∪ {ε}`!

### Three Classic 4-State Complement DFAs (Memorize the Back-Edges!)

| Language | `q₀` | `q₁` | `q₂` | `q₃` (Dead) | Key Trap |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **No `abb`** (`F̄={q₀,q₁,q₂}`) | `b→q₀, a→q₁` | `a→q₁, b→q₂` | **`a→q₁`**, `b→q₃` | `a,b→q₃` | `q₂ —a→ q₁` (NOT `q₀`!) |
| **No `bbb`** (GATE 1993) | `a→q₀, b→q₁` | `a→q₀, b→q₂` | `a→q₀, b→q₃` | `a,b→q₃` | `q₃` never resets on `a`! |
| **No `001`** (`F̄={q₀,q₁,q₂}`) | `1→q₀, 0→q₁` | `1→q₀, 0→q₂` | **`0→q₂`**, `1→q₃` | `0,1→q₃` | `q₂ —0→ q₂` (stays `00`!) |

```quiz
q: In the complement of "starts with 0" over {0, 1}, which language is L̄?
a | {1x | x ∈ {0,1}*} | Forgot ε! Start state q₀ becomes final when flipping F!
*b | {1x | x ∈ {0,1}*} ∪ {ε} | Correct! Flipping F turns q₀ into an accepting state, so ε ∈ L̄!
c | {0x | x ∈ {0,1}*} ∪ {ε} | That still accepts strings starting with 0.
explain: `M` has `q₀` (non-final), `q₁*` (saw `0`, loops `0,1`), `q₂` (saw `1`, dead). Flipping `F` marks `{q₀, q₂}` final → accepts `ε` (`q₀`) AND every string starting with `1` (`q₂`)!
trap: Always check whether `ε` switches from rejected to accepted (or vice versa) when taking a complement!
```

```summary
End of Lecture 2B (Learn). Now solve all 14 problems in the Practice deck!
```
