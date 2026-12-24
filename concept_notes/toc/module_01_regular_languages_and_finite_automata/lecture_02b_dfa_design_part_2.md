## 1. At Least & At Most k Symbols

Basic counting DFAs over `Σ = {a, b}` — notice how *at most* adds a [[Dead State]].

| Language | States | Accepting (F) |
| :--- | :--- | :--- |
| At least 2 `a`'s (`≥ 2`) | `3` | `{≥ 2a}` (loops `a, b`) |
| No more than 2 `a`'s (`≤ 2`) | `4` | `{0a, 1a, 2a}` · 3rd `a` → dead |
| At least `k` `a`'s | `k + 1` | last state (loops `Σ`) |
| At most `k` `a`'s (incl. `ε`) | `k + 2` | first `k+1` states · `(k+1)`th → dead |

```aside
label: Shortcut.
At most 2 a's is the exact complement of at least 3 a's — both have 4 minimal states.
```

```summary
Ignore b with self-loops; only a advances the counter.
```

## 2. k-th Symbol from Left is "a"

Count up to position `k`, check if it's `a`, and either accept forever or fall into a dead state.

| Alphabet & Condition | Min States |
| :--- | :--- |
| 2nd from left is `a`, `Σ = {a, b}` or `{a, b, c, d}` | `4` (incl. dead) |
| 3rd from left is `a`, `Σ = {a, b}` | `5` (incl. dead) |
| `k`-th from left is `a`, `|Σ| ≥ 2` | `k + 2` (incl. dead) |
| 2nd from left is `a`, **unary `Σ = {a}`** | **`3`** (no dead state!) |

```aside
label: Unary trap.
tone: warn
Over Σ = {a}, no non-a symbol exists, so k-th from left is a simply becomes length ≥ k — only k + 1 states!
```

```summary
Alphabet size ≥ 2 doesn't change state count (all non-a symbols share one dead transition).
```

## 3. k-th Symbol from Right is "a"

You never know when the string will end — so the [[DFA]] must remember the **exact last `k` symbols** seen so far.

```figure
id: dfa_2nd_from_right_a
caption: Figure 1 — Minimal 4-state DFA for 2nd symbol from right is a over {a, b}. Each state remembers the exact last 2 symbols.
```

```aside
label: General formula.
For any non-unary alphabet (|Σ| ≥ 2), group all non-a symbols together as #. The minimal DFA for n-th symbol from right is a has 2ⁿ states and 2ⁿ⁻¹ final states.
```

- **2nd from right is `a`:** `2² = 4` states, `2` final (`aa, ab`).
- **GATE CSE 1991 (3rd from right is `1` over `{0, 1}`):** `2³ = 8` states, `4` final!
- **Why merging fails:** Combining `aa` and `ab` breaks determinism — reading `a` needs two different next states!

```quiz
q: Over Σ = {a, b, c}, how many states are in the minimal DFA where the 3rd symbol from the right is a?
a | 27 (3³) | All non-a symbols (b, c) are indistinguishable — treat Σ as {a, #}!
*b | 8 (2³) | Correct! Only 'a' vs non-'a' matters, so 2³ = 8 states (4 final).
c | 5 | 5 is for 3rd symbol from the LEFT, not from the right.
```

```summary
n-th from right over |Σ| ≥ 2 → 2ⁿ states (2ⁿ⁻¹ final). Over unary Σ = {a} → n + 1 states!
```

## 4. Special & Finite Languages

Tiny edge-case DFAs that frequently appear as MCQ distractors.

| Language (`Σ = {a, b}`) | Min States | Notes |
| :--- | :--- | :--- |
| `Σ*` (all strings) | `1` | `q₀ ∈ F`, loops `a, b` |
| `Σ⁺` (non-empty strings) | `2` | `q₀` non-final → `q₁ ∈ F` loops |
| `Σ* − {a, b}` (len `≠ 1`) | `3` | `0` (F) → `1` (non-F) → `≥2` (F loop) |
| `∅` (empty language) | `1` | `q₀` non-final, loops `a, b` |
| `{ε}` (only empty string) | `2` | `q₀ ∈ F` → dead state on `a, b` |
| `{a, b}` | `3` | `0` → `1` (F) → dead on `a, b` |

```aside
label: Guideline.
For any finite language, first build the path accepting the longest string, mark shorter valid prefixes/strings final, and route every invalid edge to the dead state.
```

```summary
Don't confuse ∅ (0 strings, 1 state) with {ε} (1 string, 2 states).
```

## 5. Unary Alphabet Trap (`Σ = {a}`)

Because we get so used to binary strings, unary [[Alphabet]] questions easily cause careless mistakes.

| Language | `|Σ| ≥ 2` | Unary `|Σ| = 1` |
| :--- | :--- | :--- |
| `k`-th from left is `a` | `k + 2` | **`k + 1`** |
| `k`-th from right is `a` | `2ᵏ` | **`k + 1`** |
| Dead state needed? | Often yes | Only for finite / at-most |

```summary
Always check |Σ| first before applying any k-th symbol formula!
```

## 6. Complement of a DFA (`L̄`)

For "does NOT contain" languages, design the positive DFA first, then flip accepting and non-[[Accepting State|accepting states]].

`M̄ = (Q, Σ, δ, q₀, Q − F)`

If **M** is the **[[Minimal DFA]]** for `L`, then **M̄** is guaranteed to be the **minimal DFA for `L̄`** (same state count!).

- **Does NOT contain `abb`:** flip mDFA for *contains `abb`* → **`4` states**.
- **GATE CSE 1993 (no 3 consecutive `b`'s):** flip mDFA for *contains `bbb`* → **`4` states**.
- **`≤ 2 a`'s:** flip mDFA for *`≥ 3 a`'s`* → **`4` states**.

```quiz
q: How many states are in the minimal DFA accepting all binary strings that do NOT contain 001?
a | 3 | Complementing a minimal DFA preserves its exact state count.
*b | 4 | Correct! Contains 001 has 4 minimal states, so its complement also has 4.
c | 5 | Only 1 state per matched prefix of 001 plus initial = 4 states total.
```

```summary
End of Lecture 2B. Switch to the Short Note for rapid recall.
```
