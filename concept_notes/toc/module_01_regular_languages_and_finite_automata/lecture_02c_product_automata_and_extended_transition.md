## 1. DFA Transition Table

Every state-transition graph has an exact tabular twin — rows are states, columns are input symbols.

| State (`Q`) | `0` | `1` |
| :--- | :--- | :--- |
| **`→ * A`** | `A` | `B` |
| **`* B`** | `A` | `C` |
| `C` | `C` | `C` |

- **`→`** marks the **start state** (`q₀ = A`).
- **`*`** (or `F`) marks each **final / [[Accepting State]]** (`F = {A, B}`).
- Each cell gives `δ(state, symbol)` — exactly one state in a [[DFA]].

```aside
label: Quick read.
This DFA accepts all binary strings without consecutive 1's (11 traps in dead state C).
```

```summary
Transition tables make checking completeness easy — no cell may be empty or hold two states.
```

## 2. Extended Transition Function `δ*`

While `δ` consumes a single symbol, `δ*` (also written `δ̂`) consumes an entire string `w ∈ Σ*`.

- **Signature:** `δ* : Q × Σ* → Q`
- **Base case:** `δ*(q, ε) = q` (reading nothing stays put)
- **Recursive step:** `δ*(q, aw) = δ*(δ(q, a), w)`
- **Language of M:** `L(M) = { w ∈ Σ* : δ*(q₀, w) ∈ F }`

### Traces on the Part 1 Table (`A, B, C`)

| Call | Path | Result |
| :--- | :--- | :--- |
| `δ*(B, ε)` | `B` | **`B`** |
| `δ*(A, 011)` | `A → A → B → C` | **`C`** |
| `δ*(A, 0001)` | `A → A → A → A → B` | **`B`** |
| `δ*(B, 0110)` | `B → A → B → C → C` | **`C`** |

```summary
Peeling the first symbol off aw lets δ* step one symbol at a time until ε remains.
```

## 3. Product Construction (`M₁ × M₂`)

Given DFAs `M₁` and `M₂` over the **same [[Alphabet]] `Σ`**, build one DFA that tracks both machines in parallel.

```figure
id: product_automata_flow
caption: Figure 1 — Product DFA M₁ × M₂ feeds the same input w to both machines simultaneously and decides acceptance from the pair (q, p).
```

`M₁ × M₂ = (Q₁ × Q₂, Σ, δ, (q₀, p₀), F)`

- **States:** ordered pairs `(q, p)` — at most `|Q₁| × |Q₂|` states.
- **Start state:** `(q₀, p₀)`.
- **Transition:** `δ((q, p), a) = (δ₁(q, a), δ₂(p, a))`.

```aside
label: Build tip.
Start at (q₀, p₀) and expand only reachable pairs — unreachable pairs never affect the language.
```

```summary
The transition graph of M₁ × M₂ is built once; only the choice of F changes the operation!
```

## 4. Acceptance Conditions for Every Set Op

Pick the final-state set `F ⊆ Q₁ × Q₂` according to the language operation you want.

| Language | Final State Rule for `(q, p)` |
| :--- | :--- |
| `L₁ ∩ L₂` | `q ∈ F₁` **AND** `p ∈ F₂` (`F₁ × F₂`) |
| `L₁ ∪ L₂` | `q ∈ F₁` **OR** `p ∈ F₂` |
| `L₁ − L₂` | `q ∈ F₁` **AND** `p ∉ F₂` |
| `L₂ − L₁` | `q ∉ F₁` **AND** `p ∈ F₂` |
| `L₁ Δ L₂` | **XOR:** exactly one of `q ∈ F₁`, `p ∈ F₂` |

### Worked Example · `L₁ = a*b*` & `L₂ = (ΣΣ)*`

`M₁` has `{q₀, q₁, q₂}` (`q₂` dead, `F₁ = {q₀, q₁}`); `M₂` has `{r₀, r₁}` (`F₂ = {r₀}`). All 6 pairs are reachable:

| Op | Accepting Pairs `F` |
| :--- | :--- |
| `L₁ ∩ L₂` | `{(q₀, r₀), (q₁, r₀)}` |
| `L₁ ∪ L₂` | `{(q₀, r₀), (q₀, r₁), (q₁, r₀), (q₁, r₁), (q₂, r₀)}` |
| `L₁ − L₂` | `{(q₀, r₁), (q₁, r₁)}` |
| `L₂ − L₁` | `{(q₂, r₀)}` |
| `L₁ Δ L₂` | `{(q₀, r₁), (q₁, r₁), (q₂, r₀)}` |

```summary
Symmetric difference L₁ Δ L₂ = (L₁ − L₂) ∪ (L₂ − L₁) — strings in exactly one language.
```

## 5. Minimality & When to Skip Product

Product construction proves closure — it does **not** guarantee the smallest DFA.

```aside
label: Watch out.
tone: warn
Avoid product construction whenever you can understand the combined language directly. Always minimize afterwards if a question asks for the minimal state count!
```

- **Identity shortcut:** If `L₂ = Σ*`, then `L₁ ∩ L₂ = L₁` and `L₁ ∪ L₂ = Σ*` (`1` state).
- **Disjoint shortcut:** If `L₁ ∩ L₂ = ∅`, then `L₁ Δ L₂ = L₁ ∪ L₂`.
- **At least 1 `b` AND exactly 2 `a`'s:** `D₁` (`2` states) × `D₂` (`4` states) → at most `8` states.

```quiz
q: GATE CSE 2015 Set 1 · Q52: M accepts strings over {a, b} ending with a; N accepts strings ending with b. How many states are in the minimal DFA for L(M) ∩ L(N)?
*a | 1 state | Correct! No string can end with both a and b, so L(M) ∩ L(N) = ∅. The minimal DFA for ∅ has just 1 non-final state!
b | 2 states | 2 states is for L(M) ∪ L(N) = Σ⁺ (non-empty strings), not the intersection.
c | 4 states | 2 × 2 = 4 is the unminimized product size — L(M) ∩ L(N) is empty!
```

```summary
Check if the combined language collapses to ∅, Σ*, Σ⁺, or one of the inputs before multiplying states.
```

## 6. Changing Start & Final States

Consider DFA `M` over `{0, 1}` with [[Dead State]] `q₂` — see how changing `q₀` or `F` alters `L(M)`.

| State | `0` | `1` |
| :--- | :--- | :--- |
| **`→ * q₀`** | `q₃` | `q₁` |
| `q₁` | `q₀` | `q₂` |
| `q₃` | `q₂` | `q₀` |
| `q₂` (dead) | `q₂` | `q₂` |

- **Original** (`start = q₀, F = {q₀}`): `(01 + 10)*`
- **Change start to `q₁`** (`F = {q₀}`): must read `0` first → `0(01 + 10)*`
- **Change `F` to `{q₂, q₃}`** (`start = q₀`): `(01 + 10)*(0 + (00 + 11)(0 + 1)*)`

```quiz
q: In the table above, if start = q₃ and F = {q₀}, which string is accepted?
a | 010 | From q₃, reading 0 goes to dead state q₂ forever.
*b | 101 | Correct! q₃ —1→ q₀ —0→ q₃ —1→ q₀ ∈ F.
c | ε | ε stays at q₃, which is not in F = {q₀}.
```

```summary
End of Lecture 2C. Switch to the Short Note for rapid recall.
```
