## 1. Intuition First: Equivalence & The "Mimicry" Idea

Two machines are **equivalent (`M₁ ≡ M₂`)** iff they recognize the **exact same language: `L(M₁) = L(M₂)`**. They do **not** need identical shapes or state counts! For example, for *"containing `1`"*:
- NFA `N`: `q₀` (loop `0,1`) `—1→ q₁*` (loop `0,1`)
- DFA `D`: `q₀` (loop `0`) `—1→ q₁*` (loop `0,1`)
Here **`N ≠ D`** structurally, yet **`N ≡ D`**.

Even though an [[NFA]] adds **3 extra features** (non-determinism, [[Null Move|null moves]], dead transitions), **`Regular ↔ DFA ↔ NFA`** (Main Theorem). To convert any NFA → DFA, we use **simulation / "mimicry"** (≡ **[[Subset Construction]]** ≡ **Powerset Construction**): each DFA state is a **subset `S ⊆ Q`** tracking *all* active NFA states at once!

### The 5 Mimicry Rules

1. **Non-determinism:** `q —a→ q₁, q₂, q₃` becomes DFA `q —a→ {q₁, q₂, q₃}`.
2. **Null moves:** `q —a→ q₁ —ε→ q₂ —ε→ q₃` follows the full multi-hop `ε`-chain → `{q₁, q₂, q₃}`.
3. **Dead moves:** `δ(q, a) = ∅` goes to an explicit **`∅` [[Dead State]]** looping on all `a ∈ Σ`.
4. **Initial state:** Always start at **[[ε-closure]]`(q₀)`** (reflexive: `q₀` is always in it!).
5. **Final states:** Any subset `S` containing **at least one** NFA final state (`S ∩ F ≠ ∅`). E.g., if `F = {1, 2}`, then `{1, 2}`, `{1, 3, 4}`, `{2}` accept, while `{3}`, `{3, 4}` reject.

### Subtle `ε`-Then-`a` Edge Case (Self-Loop vs No Loop)

Suppose `q —ε→ q₁`, `q —a→ q₂`, `q₁ —a→ q₃`. What happens on `a` from `q`?
- **With `q₁ —a→ q₁` self-loop:** `q —a→ {q₂, q₁, q₃}` (`q₁` stays reachable via its own `a`-loop!).
- **Without `q₁ —a→ q₁` self-loop:** `q —a→ {q₂, q₃}` (**`q₁` is NOT included**!).
*(Remember: in full subset construction, the 3-column table `S → Edge a → ε-closure` works because `S` is **already `ε`-closed** at every step!)*

```summary
Never blindly copy ε-reachable source states into the destination — only keep states reached via an 'a'-move (or a post-move ε-chain).
```

## 2. Step-by-Step Worked Conversions

### Example A — *"Ending with `aba`"* (Subset Construction vs Direct Minimal DFA)

```figure
id: nfa_to_dfa_aba
caption: Figure 1 — Only 4 out of 2⁴ = 16 subsets are reachable, matching the direct minimal DFA exactly!
```

| State | `a` | `b` |
| :--- | :--- | :--- |
| `→ {q₀}` | `{q₀, q₁}` | `{q₀}` |
| `{q₀, q₁}` | `{q₀, q₁}` | `{q₀, q₂}` |
| `{q₀, q₂}` | `{q₀, q₁, q₃}` | `{q₀}` |
| **`* {q₀, q₁, q₃}`** | `{q₀, q₁}` | `{q₀, q₂}` |

**Exam Shortcut (Direct Prefix Tracking):** Don't run subset construction when asked for a minimal DFA! Track the longest matched prefix of `aba`:
- `s₀` (nothing matched), `s₁` (saw `a`), `s₂` (saw `ab`), `s₃*` (saw `aba`).
- On `ab` + `b` → whole progress lost → `s₀`!
- On `aba` + `a` → trailing `a` starts fresh → `s₁`!
- On `aba` + `b` → trailing `ab` matches prefix → `s₂`!

### Example B — Sipser 1.16(a) (Dead State Without `ε`-Moves)

NFA: `1* —a→ {1,2}`, `1* —b→ {2}`, `2 —a→ ∅`, `2 —b→ {1}`.
Table: `→*{1}` (`a→{1,2}`, `b→{2}`), `{2}` (`a→∅`, `b→{1}`), `*{1,2}` (`a,b→{1,2}`), **`∅`** (dead loop `a,b`).

### Example C — Sipser 1.16(b) (With `ε`-Moves)

```figure
id: eps_nfa_to_dfa_sipser
caption: Figure 2 — Start at ε-closure({1}) = {1,2}. Mark BOTH {1,2} and {1,2,3} accepting (since 1 ∈ F). Leave {2,3} NON-accepting!
```

| State | `a` (Edge → `ε-closure`) | `b` (Edge → `ε-closure`) |
| :--- | :--- | :--- |
| `→* {1, 2}` | `{1, 3}` → `{1, 2, 3}` | `∅` → `∅` |
| `* {1, 2, 3}` | `{1, 2, 3}` → `{1, 2, 3}` | `{2, 3}` → `{2, 3}` |
| `{2, 3}` *(non-final!)* | `{1, 2}` → `{1, 2}` | `{2, 3}` → `{2, 3}` |
| `∅` *(dead)* | `∅` | `∅` |

*(Watch the `1 —ε→ 2` arrow on `{2, 3} —a→ {1}` → `{1, 2}` — easy to forget!)*

### Example D — `Q13` (`λ`-NFA → 3-State DFA, `λ ≡ ε`)

Start `ε-closure({q₀}) = {q₀}`.
- `{q₀}`: `0 → {q₁} → {q₁, q₂}` · `1 → {q₁} → {q₁, q₂}`.
- **`* {q₁, q₂}`** (`q₁ ∈ F`): `0 → {q₀, q₂}` · `1 → {q₁, q₂}`.
- `{q₀, q₂}`: `0 → {q₁, q₂}` · `1 → {q₁, q₂}`.
*(And note the unnumbered `λ`-NFA `q₀ —a→ q₁ —λ→ q₂ —λ→ q₀`: intended `L(N) = a⁺` requires `q₁` or `q₂` accepting, yielding `{q₀} —a→ {q₀, q₁, q₂}*`.)*

```summary
For ε-NFA → DFA, ALWAYS take ε-closure(q₀) at the start AND ε-closure after every symbol move.
```

## 3. State-Count Bounds, Padding & The `2^n` Proof

Because `|P(Q)| = 2^n`, subset construction produces *some* equivalent DFA with `≤ 2^n` states. Minimizing can only shrink (or keep) it — so the **unique [[Minimal DFA]]** satisfies **`k ≤ 2^n`**.

- **Why "almost `2^n`" can happen:** For *"`k`-th symbol from right is `a`"*, the minimal NFA has `n = k + 1` states, while the minimal DFA must memorize the last `k` symbols → **`2^k = 2^{n−1} = ½ · 2^n`** states!
- **Why non-minimal DFAs have NO upper bound:** Add [[Unreachable State|unreachable states]]!
  - `Σ*`: 1-state minimal DFA, or 2-state, or 5-state (all equivalent!).
  - *Starting with `a`:* 3-state minimal DFA, or `4, 5, 10000, …` states!
  - **Exact `2^n` padding example:** `n = 3` NFA with 5-state minimal DFA + **3 unreachable states** = equivalent DFA with **exact `8 = 2³` states**!

```quiz
q: For EVERY NFA with n states, is there an equivalent DFA (not necessarily minimal) with EXACTLY 2^n states?
*a | Yes — True! | Correct! Minimal DFA has m ≤ 2^n states, so pad with (2^n − m) unreachable states to reach exact 2^n!
b | No — False! | That's only FALSE if the prompt says 'minimal DFA' (m may be < 2^n)!
explain: Step 1: The unique minimal DFA has `m ≤ 2^n` states. Step 2: Because `2^n − m ≥ 0`, we can attach exactly `2^n − m` unreachable states with self-loops without changing `L(D)`. Result: an equivalent DFA with **exact `2^n`** states! (Adding *"minimal"* flips the answer to **FALSE**.)
trap: Read every word! **`minimal DFA`** = unique, `≤ 2^n`. **`DFA`** (without *"minimal"*) = not unique, can hit ANY count ≥ `m`!
```

```summary
End of Lecture 4 (Learn). Now solve all 14 PYQs & traces in the Practice deck!
```
