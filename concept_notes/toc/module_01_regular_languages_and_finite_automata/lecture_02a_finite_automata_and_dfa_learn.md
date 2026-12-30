## 1. Intuition First: Machines as Language Recognizers

Think of a **machine `M`** like a child learning English: feed `"milk"` or `"food"` → **Accept**; feed `"zffgb"` → **Reject**. Formally, `M` recognizes language `L` iff it accepts **ALL & ONLY** the strings in `L`.

```figure
id: chomsky_hierarchy
caption: Figure 1 — Rough analogy: FA ≈ counting on fingers · PDA ≈ basic calculator · LBA ≈ scientific calculator · TM ≈ full computer.
```

Every Finite Automaton is a **5-tuple `M = (Q, Σ, δ, q₀, F)`** (3 physical parts: *Input Tape*, *Read Head*, *Finite Control*):
- **`q₀ ∈ Q`:** start state (incoming arrow with **no source**).
- **`F ⊆ Q`:** double-circle accepting states (can be `∅`, singleton, or multiple!).
- **Reading a symbol** = move the head one cell right.
- **`ε` on tape:** `ε` means **0 cells (empty tape)** — *never* write `ε` inside a cell!
- **Acceptance timing:** Passing through a final state mid-string does **NOT** accept! Only the state **after reading the entire string** counts (e.g., in odd `#1`s, `00101` visits `q₁` twice yet finishes on `q₀` → **REJECTED**).

### Warm-Up Intuition Machines

- **Electric Bulb (`Σ = {0 (off), 1 (on)}`):** 2 states (`nolight`, `light`), `F = {light}`; `0` always goes to `nolight`, `1` always goes to `light`.
- **Fan Regulator (`Σ = {C (clockwise), A (anticlockwise)}`):** 4 states `0–3` (`C`: `(s+1) mod 4`, `A`: `(s−1) mod 4`), `F = {2, 3}`. `CCAACACCCA` ends at `2` (**Accepted**); `CCCAAAC` ends at `1` (**Rejected**).
- **Automatic Door (`Σ = {L, R, N}`):** `close → open` on `L/R`, `open → close` on `N`. Accepts all strings ending in `L` or `R` *(NOT just `{LR, LLR}` — always ALL & ONLY!)*.

```summary
A DFA accepts w iff reading ALL cells of w finishes on a double-circle state.
```

## 2. Formal DFA Validity & Empty String (`ε`)

A [[DFA]] requires **`δ : Q × Σ → Q`** to be a **total function**: every state must have **exactly one** outgoing arrow for **every** symbol in `Σ`.

| Common Test Diagram | Valid DFA? | Why |
| :--- | :---: | :--- |
| `q₀, q₁, q₂` missing `(q₀, 1)`, `(q₁, 0)`, `(q₂, 1)` | **No** | Missing transitions break totality |
| `q₁` has `0→q₁` AND `0→q₂` | **No** | Two `0`-arrows = nondeterminism ([[NFA]]) |
| 4-state cycle with **`F = ∅`** | **Yes** | `L(M) = ∅` — completely valid! |
| 5 states (`q₀, q₁, q₂, q₃, q₅`), 2 finals, total `δ` | **Yes** | Multiple finals & skipped labels are fine |

**Rule for `ε`:** Empty tape → zero transitions → stay at `q₀`. Therefore **`ε ∈ L(M) ⇔ q₀ ∈ F`**!

```summary
Totality + determinism = valid DFA. Empty F (L = ∅) and full F (L = Σ*) are 100% valid!
```

## 3. Systematic DFA Design (Step-by-Step Patterns)

**3-step game:** (1) Understand `L` (list strings in vs out); (2) Put yourself inside the machine (*"what must I remember?"*); (3) Mark states with **underline notation** (`00 1̲` = already saw `00`, waiting for `1`).
- **Ignorance → self-loop.**
- **Hopeless prefix → [[Dead State]]** (non-final, loops `Σ`).

### Pattern Family A — Prefix, Substring & Suffix

```figure
id: dfa_ends_01
caption: Figure 2 — Ends with 01. Notice q₂ on 0 goes to q₁ (prefix '0' survives in '010'), while q₂ on 1 resets to q₀!
```

- **Starts with `ab` (4 states, incl. dead):** `q₀ —a→ q₁ —b→ q₂*(loop a,b)`. *Trap:* **`q₁` on `a` goes to DEAD, NOT self-loop** (`aab` does not start with `ab`!).
- **Contains `001` (4 states):** `q₁ —0→ q₂ —0→ q₃ —1→ q₄*(loop 0,1)`.
  - `q₂` (`0`) on `1` → resets to `q₁` (progress lost!).
  - **`q₃` (`00`) on `0` → self-loops on `q₃`** (suffix `000` still ends in `00`, so `0001` still accepts!).
- **3 consecutive `0`s (4 states):** `q₀→q₁→q₂→q₃*(loop 0,1)`; any `1` before `q₃` resets **all the way to `q₀`**.

### Pattern Family B — Parity, Counts & Product States

- **Even `#a` vs Odd `#b` (4 states `{ee, eo, oe, oo}`):** `a` flips 1st bit (`ee↔oe, eo↔oo`); `b` flips 2nd bit (`ee↔eo, oe↔oo`). Start = `ee`.
  - **AND:** `F = {eo}` (`ε ∉ L`).
  - **OR (inclusive):** `F = {ee, eo, oo}` (`ε ∈ L`).
- **Length `|w| > 5` (7 states):** `0→1→2→3→4→5→(>5)*` (`|w| = 5` is rejected! So `|w| > k` = `k+2`, `|w| ≥ k` = `k+1`).
- **`aⁿb` (`n ≥ 0`, 3 states):** `q₀(loop a) —b→ q₁* —a,b→ dead`. (`b` alone is accepted!)
- **At least 2 `a`s (3 states):** `0a —a→ 1a —a→ 2a*(loop a,b)` (`b` loops everywhere).
- **At most 2 `a`s (4 states):** `0a* —a→ 1a* —a→ 2a* —a→ dead(loop a,b)` (`ε` accepted!).

```summary
Never reset blindly to q₀ on mismatch — always jump to the longest suffix that matches a valid prefix!
```

## 4. Modulo & Decimal Divisibility (With Minimization!)

Appending digit `d` in base `B` shifts left (`× B`) and adds `d`: **`δ(r, d) = (B·r + d) mod k`**.

```figure
id: dfa_mod3_binary
caption: Figure 3 — Binary mod 3 (assuming ε accepted). Concrete check from Rem 1 ('1'): 10₂ = 2 → Rem 2; 11₂ = 3 → Rem 0!
```

- **Concrete binary mod-4 derivation (assuming `ε` accepted):**
  - `Rem 0*` (`0`): `0→Rem 0, 1→Rem 1`
  - `Rem 1` (`1`): `10=2→Rem 2, 11=3→Rem 3`
  - `Rem 2` (`10`): `100=4→Rem 0, 101=5→Rem 1`
  - `Rem 3` (`11`): `110=6→Rem 2, 111=7→Rem 3`
- **Surprise — Mod 4 is NOT minimal!** Notice **`Rem 1` and `Rem 3`** are both non-final and share *identical* transitions (`0→Rem 2, 1→Rem 3`)! Merging them gives **`3` minimal states** (if `ε` accepted) — or **`4` states** if `ε` is **rejected** (separate non-final start state `q_start`).

```quiz
q: For binary strings divisible by 4, why does the minimal DFA have 3 states when ε is accepted, yet 4 states when ε is rejected?
*a | When ε is accepted, Rem 1 and Rem 3 merge (3 states); when ε is rejected, an extra non-final q_start is needed (cannot merge with final Rem 0) | Correct!
b | Both have 4 states because mod 4 always needs 4 remainders | Remainder count is only an UPPER bound — gcd(2, 4) > 1 lets Rem 1 and Rem 3 collapse!
c | Both have 3 states | If ε is rejected, q₀ must be non-final, yet Rem 0 must be final — they can't be the same state!
explain: First, `Rem 1` and `Rem 3` are equivalent (both non-final, `0→Rem 2`, `1→q_odd`), shrinking 4 states to **3** (`Rem 0*`, `q_odd`, `Rem 2`). Second, `Decimal(ε)` is **undefined**: if `ε` is rejected, we need a non-final `q_start` (`0→Rem 0*, 1→q_odd`), bringing the minimal count back to **4**!
trap: Always check whether a divisibility question includes or excludes `ε` — and always check for equivalent remainders!
```

```summary
End of Lecture 2A (Learn). Test yourself on all 15 questions in the Practice deck!
```
