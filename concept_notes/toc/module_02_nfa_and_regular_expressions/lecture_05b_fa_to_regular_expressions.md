## 1. Ways to Write `Σ*` & Algebraic Laws

Every expression below equals **`(r + s)*`** (works for *any* REs `r, s`, not just single letters!):

- `(r + s)* ≡ (r* + s)* ≡ (r* + s*)* ≡ (r*s*)* ≡ (s*r*)*`
- `≡ (r⁺ + s*)* ≡ (r⁺ + s⁺)* ≡ r*(r + s)* ≡ (r + sr*)* ≡ r*(sr*)* ≡ (r*s)*r*`
- **Redundancy principle:** Once a star can produce every single item `r, s`, extra combinations inside `(...)*` add nothing!
- **Shifting rule:** `(xy)*x = x(yx)*` (both equal `{x, xyx, xyxyx, …}`).
- **Commutativity:** ONLY union (`+`) is commutative — concat is NOT (`ba* ≠ a*b`).
- **Laws:** `(r*)* = r*`, `rr* = r*r = r⁺`, `r + r = r`, `r + ∅ = r`, `r·ε = r`, `r·∅ = ∅`, **`∅* = ε* = ε`**, **`∅⁺ = ∅`**.
- **Non-identities:** `r + ε ≠ r` (`ab ≠ ab + ε`), `rr ≠ r` (`{aa} ≠ {a}`).

## 2. `L(q)` Convention & Graph Reduction

Define **`L(q)`** = all strings from start state ending at `q`. Then **`L = ⋃_{q∈F} L(q)`**. *(Non-final/dead states still have a well-defined `L(q)` — they just don't enter the final union!)*

- **3 Atomic FAs:** 1 non-final (no edges) → `∅`; 1 final (no edges) → `ε`; 1 final (loop `Σ`) → `Σ*`.
- **Parallel edges** `E₁, E₂` merge to **`E₁ + E₂`**.
- **Bypass state `t`:** `s —E→ t(loop F) —G→ u` becomes **`s —EF*G→ u`**.
- **Target-dependent prune:** When computing `L(q)`, delete states with *no path back* to `q` *(never delete them permanently if another final state needs them!)*.
- **Loop completeness:** Deleting `r` in `q—a→r—b→f, f—c→r` yields **`ab(cb)*`** (don't drop `f→r→f`!).
- **Start = Final:** Deleting all other states leaves combined self-loops → **`(L₁ + L₂ + …)*`** (includes `ε`).

```aside
label: Major trap!
tone: warn
Multiple self-loops `r, s, t` on a state give **`(r + s + t)*`** — **NEVER** `r* + s* + t*` (misses interleavings like `rs`)!
```

## 3. Template 1: Two-State Bidirectional FA

```figure
id: fa2re_template_1
caption: Template 1 — Two-state bidirectional automaton with self-loops r₁ and r₄.
```

| Strategy | Exact Equivalent Regex |
| :--- | :--- |
| **Idea 1 (`L(q₁)` first)** | `(r₁ + r₂r₄*r₃)* r₂r₄*` |
| **Idea 2 (Go to `q_f` first)** | `r₁*r₂ (r₄ + r₃r₁*r₂)*` |

*Example:* `A—0→B(F), B—1→A` (`r₁ = r₄ = ∅`) gives **`(01)*0 ≡ 0(10)*`**!

## 4. Template 2: Eliminating Middle State `q₂`

Eliminate `q₂` by computing all 4 `(in, out)` bypass paths through `e*`, then plug into Template 1!

```figure
id: fa2re_template_2
caption: Template 2 — Deleting q₂ produces all 4 direct edges with e* inside.
```

- `q₁ → q₁`: **`ae*d`** · `q₁ → q₃`: **`ae*b`** · `q₃ → q₃`: **`ce*b`** *(printed slide P128 typo had `ce*d`!)* · `q₃ → q₁`: **`ce*d`**.
- Plugged into Template 1 (Idea 1): **`(ae*d + ae*b(ce*b)*ce*d)* ae*b(ce*b)*`**.

## 5. GATE CSE 2022 · Q2

Start state `P` (non-final), finals `Q` and `R`. *(Note: Arden's theorem is NOT needed — `L(P)` + option elimination solve it in seconds!)*

```figure
id: fa2re_gate_2022_q2
caption: GATE CSE 2022 Q2 — Return loops to P give L(P) = (ab*b + ba*a)*; exit to Q or R gives (ab* + ba*).
```

```quiz
q: Which regular expression represents the language accepted by the automaton?
a | ab*bab* + ba*aba* | Eliminated! Rejects single-letter strings 'a' and 'b' (accepted at Q and R).
b | (ab*b)*ab* + (ba*a)*ba* | Eliminated! Cannot switch sides — rejects 'abbaa' (P→Q→P→R→R→R).
c | (ab*b + ba*a)*(a* + b*) | Eliminated! Accepts ε (from a* + b*), but start state P is NOT final!
*d | (ba*a + ab*b)*(ab* + ba*) | Correct! L(P) = (ab*b + ba*a)*, then exit via (ab* + ba*); union is commutative!
explain: **Method 1 (State Elimination):** `L = L(Q) ∪ L(R) = L(P)·ab* + L(P)·ba* = L(P)(ab* + ba*)`. Deleting `Q` and `R` leaves two self-loops on `P` (`ab*b` and `ba*a`), so `L(P) = (ab*b + ba*a)*`. Since `+` is commutative, `(ba*a + ab*b)*(ab* + ba*)` = **Option D**!
**Method 2 (Elimination):** (A) misses `a, b`; (B) misses `abbaa` (`P→Q→P→R→R→R`) & `abbbbaa`; (C) wrongly accepts `ε`.
trap: Never write `(ab*b)* + (ba*a)*` for two self-loops on `P` — combine them inside one star!
```

```summary
End of Lecture 5B. Practice all 14 conversions & traps in the Practice deck, then open the Short Note.
```
