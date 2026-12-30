## 1. Intuition First: From Deterministic Steps to Branching Trees

In a [[DFA]], given `(state, remaining_input)`, there is always **exactly one next configuration**. For example, tracing `w = abaabb` on a DFA waiting for `bb` moves cleanly in one straight line:
`(0, abaabb) → (0, baabb) → (1, aabb) → (0, abb) → (0, bb) → (1, b) → (2) ✓`.

An **[[NFA]]** (`M = (Q, Σ, δ, q₀, F)` — sometimes written `(Q, Σ, F, q₀, δ)`) keeps the exact same 5 components, **except `δ: Q × Σ_ε → P(Q)`** (`Σ_ε = Σ ∪ {ε}`, `P(Q) = 2^Q`). Think of it as:

**`NFA = DFA + 3 Extra Powers`**
1. **Non-determinism:** Multiple next states on the same `(q, a)`.
2. **[[Null Move|Null moves]] (`ε` / `λ`):** Jump to another state *without moving the tape head*.
3. **No moves (dead transitions):** Missing arrows simply kill that branch.

**Formal Acceptance Rule (Theorem 1):**
`L(M) = {w ∈ Σ* | M accepts w}` — `w` is accepted iff after reading **ALL symbols of `w`**, **at least one branch** ends in a final state `q ∈ F`. *(Think "perfect guessing": ignore every dying or non-final branch!)* Yet remarkably: **`NFA ≡ DFA`** — NFAs recognize the exact same [[Regular Language|regular languages]], only with far less design effort.

```summary
Think of an NFA as a branching tree of configurations. One winning leaf after reading all of w = ACCEPT!
```

## 2. How Dead Moves & `ε`-Moves Actually Work

### Dead Moves (`No move ≡ Dead transition ≡ No transition`)

Suppose `q₀ —0→ q₁* —1→ q₂ —0→ q₀` (accepts `0(100)*`). What happens on `w = 0110`?
`(q₀, 0110) → (q₁, 110) → (q₂, 10) →` **dead end!** (no `1`-edge from `q₂`). Because the branch cannot finish reading `w`, it **rejects**.

### `ε`-Moves (`Null move ≡ ε-transition ≡ Null transition`)

Imagine the tape head pointing at `r` inside `c|o|l|o|r`. In the 7-state `color/colour` NFA:
`q₀ —c→ q₁ —o→ q₂ —l→ q₃ —o→ q₄`, with `q₄ —u→ q₅` AND **`q₄ —ε→ q₅`**, then `q₅ —r→ q₆*`.
At `q₄`, taking `ε` jumps to `q₅` **while the head stays parked on `r`**! Then `r` moves to `q₆*` → `L(N) = {color, colour}` (finite!).

### Two Ways to Trace a `λ`-NFA (Worked `a⁺` Example)

Machine: `q₀ —a→ q₁*`, `q₁ —λ→ q₂`, `q₂ —λ→ q₀` (`λ ≡ ε`).
- **View 1 (State-set view):** After reading `a` from `q₀`, expand all `λ`-moves immediately → `{q₁, q₂, q₀}`. On the 2nd `a`, `q₀ —a→ q₁*` (accepted!).
- **View 2 (Insert `ε` into the string):** `aa ≡ aεεa`, `aaa ≡ aεεaεεa` → `q₀ —a→ q₁ —ε→ q₂ —ε→ q₀ —a→ q₁*`.

```aside
label: Empty-string rule & counterexample!
tone: warn
For a **DFA**, `ε ∈ L ⇔ q₀ ∈ F`. For an **NFA**, `q₀ ∈ F ⇒ ε ∈ L`, **but the converse is FALSE**: `q₀` (non-final) `—ε→ q₁*` (loop `a, b`) accepts `Σ*` (including `ε`) even though `q₀ ∉ F`!
```

```summary
A null move (ε/λ) is NOT the null string — it changes state while leaving the input head frozen.
```

## 3. The "Mind Your Own Business" NFA Design Template

Golden rule: **focus only on the winning pattern** (`"man of focus"`) — let missing transitions kill wrong guesses, and add `Σ`-loops to represent `"whatever"`.

| Pattern Intuition | Worked NFA Construction | mNFA | mDFA |
| :--- | :--- | :---: | :---: |
| `\|a\|whatever\|` (starts with `a`) | `q₀ —a→ q₁*` (loop `a, b`) | `2` | `3` |
| `\|abb\|whatever\|` (starts with `abb`) | `q₀ —a→ q₁ —b→ q₂ —b→ q₃*` (loop `a, b`) | `4` | `5` |
| `\|whatever\|a\|whatever\|` (contains `a`) | `q₀` (loop `a,b`) `—a→ q₁*` (loop `a,b`) | **`2`** | **`2`** |
| `\|whatever\|000\|whatever\|` | `q₀` (loop `0,1`) `—0→q₁—0→q₂—0→q₃*` (loop `0,1`) | `4` | `4` |
| `\|whatever\|01\|` (ends with `01`) | `q₀` (loop `0,1`) `—0→q₁—1→q₂*` | `3` | `3` |
| `b*ab*` (exactly one `a`) | `q₀` (loop `b`) `—a→ q₁*` (loop `b`) | `2` | `3` |
| `{(10)ⁿ : n ≥ 0}` | `q₀* —1→ q₁ —0→ q₀` | `2` | `3` |
| Special: `Σ*` / `∅` / `{ε}` | `1* (loop Σ)` / `1 (no edge)` / `1* (no edge)` | `1/1/1` | `1/1/2` |

### Why NFAs Crush DFAs on `k`-th Symbol From Right

Pattern: **`[Whatever] [a] [a/b] [a/b] … [a/b]`** (`k − 1` wildcard steps).
- **2nd from right is `a`:** mNFA = `3` states vs mDFA = `4` (`2` final).
- **3rd from right is `a`:** mNFA = `4` states vs mDFA = `8` (`4` final).
- **`k`-th from right is `a`:** mNFA = **`k + 1`** (linear!) vs mDFA = **`2^k`** (exponential!). For `k = 10`, that's **`11` vs `1024` states**!

### Two Ways to Union NFAs

- *Ends in `010` or `101`:* **7 states** without `ε` (shared start with `0,1` loop) vs **9 states** with `ε` (`q₀ —ε→` two independent 4-state NFAs).
- *At least one of `{a, b, c}` missing:* `(a+b)* ∪ (b+c)* ∪ (a+c)*` → **`q₀ —ε→`** 3 accepting self-loop states = **4 states**!
- *Sipser 6-state union:* `L = {≥ two 0s OR exactly two 1s}` — **only the upper branch uses `ε`** (`1 —ε→ 2`); the lower branch shares state `1` (loop `0`) to save a state!

```figure
id: nfa_union_6state
caption: Figure 1 — Sipser's 6-state union ε-NFA. A 3rd '1' in the lower branch dies at state 6 (no outgoing '1' edge).
```

```summary
Use 'ε' for unions, optional symbols (0,ε for 101 or 11), and missing-symbol languages. Remember: NFA isn't ALWAYS smaller than DFA (e.g., 'contains a' is 2 vs 2).
```

## 4. Worked Traces, Slide Traps & The Complement Rule

### Tracing `λ`-NFA Q13 Step-by-Step

```figure
id: nfa_q13_lambda
caption: Figure 2 — Practice Q13. Expand λ-closure from q₁ to {q₁, q₂} immediately after landing on q₁!
```

- **`00`:** `{q₀} —0→ {q₁, q₂} —0→ {q₀, q₂}` (no final) → **Rejected**.
- **`000`:** `... —0→ {q₁, q₂}` (`q₁ ∈ F`) → **Accepted**.
- **`0000`:** `... —0→ {q₀, q₂}` (no final) → **Rejected**.
- **`01001`:** Winning path `q₀ —0→ q₁ —1→ q₁ —0→ q₀ —0→ q₁ —1→ q₁*` → **Accepted**.
- **`10010`:** From `q₀`, no `1`-edge exists (`δ(q₀, 1) = ∅`) → **dies immediately on symbol 1 (Rejected)**!

### Watch Out: Never Flip Finals on an NFA!

For a complete DFA, swapping `F ↔ Q − F` produces `L̄`. For an **NFA**, it fails!
- **2-state *"ends with `a`"*:** flipping `q₀` to final gives **`L(N') = Σ*`**.
- **3-state *"ends with `00`"*:** flipping makes **both `1` and `2` final**, accepting `100` even though `100 ∈ L`!
- **Correct rule:** Always convert **NFA → complete DFA**, *then* flip final states.

```quiz
q: For the 3-state λ-NFA q₀* —1→ q₁, q₁ —0→ q₀, q₁ —0,1→ q₂, q₂ —λ→ q₀, what is the TRUE language L(N)?
a | (10)* | Missing the q₁ —1→ q₂ —λ→ q₀ path! That path accepts 11 too!
*b | (1(0+1))* = {10, 11}* | Correct! Each cycle starts with 1, then takes either 0 directly back to q₀ or 0/1 through q₂ —λ→ q₀.
c | 1(0+1)* | ε is accepted because q₀ is final, and length must be even (pairs of 10 or 11).
explain: Trace all cycles from `q₀*` back to `q₀*`: (1) `q₀ —1→ q₁ —0→ q₀` yields `10`; (2) `q₀ —1→ q₁ —0→ q₂ —λ→ q₀` yields `10`; (3) `q₀ —1→ q₁ —1→ q₂ —λ→ q₀` yields `11`. Repeating any sequence of `10` and `11` gives `(1(0+1))* = {10, 11}*`.
trap: Never stop after finding one path back to `q₀` — always check *every* outgoing arrow (`q₁ —1→ q₂` is easy to overlook!).
```

```summary
End of Lecture 3 (Learn). Test yourself on all 14 traces & designs in the Practice deck!
```
