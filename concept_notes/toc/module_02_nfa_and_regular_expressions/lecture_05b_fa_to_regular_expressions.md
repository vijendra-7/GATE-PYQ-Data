## 1. Ways to Write Σ* & Identities

Every single expression below equals **`(r + s)*`** (or `Σ*` when `r = a, s = b`):

- `(r + s)* ≡ (r* + s)* ≡ (r* + s*)* ≡ (r*s*)*`
- `≡ r*(r + s)* ≡ (r + sr*)* ≡ r*(sr*)* ≡ (r*s)*r*`
- **Shifting rule:** `(xy)*x = x(yx)*`.
- **Commutativity:** ONLY union (`+`) is commutative; concat is NOT (`ba* ≠ a*b`).
- **Star absorption:** `(r*)* = r*`, `r·r* = r*·r = r⁺`, `r + r = r`.

```summary
Use the shifting and (r+s)* identities to spot equivalent RE options in seconds.
```

## 2. L(q) Convention & Graph Reduction

Define **`L(q)`** = all strings from start state ending at `q`. Then **`L = ⋃_{q∈F} L(q)`**.

- **Parallel edges** `E₁, E₂` merge to **`E₁ + E₂`**.
- **Bypass state `t`:** `s —E→ t(loop F) —G→ u` becomes **`s —EF*G→ u`**.
- **Prune:** delete states with *no path back* to target state `q` (verify first!).
- **Loop completeness:** `q—a→r—b→f, f—c→r` deleting `r` yields `ab(cb)*` (don't drop `f→r→f`!).

```aside
label: Major trap!
tone: warn
Multiple self-loops r, s, t on a state give (r + s + t)* — NEVER r* + s* + t*!
```

## 3. Template 1: Two-State Bidirectional FA

```figure
id: fa2re_template_1
caption: Template 1 — Two-state bidirectional automaton with self-loops r₁ and r₄.
```

| Strategy | Exact Equivalent Regex |
| :--- | :--- |
| **Idea 1 (`L(q₁)` first)** | `(r₁ + r₂r₄*r₃)* r₂r₄*` |
| **Idea 2 (Go to `q_f`)** | `r₁*r₂ (r₄ + r₃r₁*r₂)*` |

```summary
Example: A—0→B(F), B—1→A (r₁ = r₄ = ∅) gives (01)*0 = 0(10)*!
```

## 4. Template 2: Eliminating Middle State q₂

Eliminate `q₂` by creating all 4 bypass paths through `e*`, then plug into Template 1!

```figure
id: fa2re_template_2
caption: Template 2 — Deleting q₂ produces all 4 direct edges with e* inside.
```

```aside
label: Verify the 4 edges!
q₁→q₁: ae*d · q₁→q₃: ae*b · q₃→q₃: ce*b (note: printed slide P128 had typo ce*d) · q₃→q₁: ce*d.
```

## 5. GATE CSE 2022 · Q2

Start state `P` (non-final), finals `Q` and `R`. Which RE matches the automaton?

```figure
id: fa2re_gate_2022_q2
caption: GATE CSE 2022 Q2 — Loops back to P form L(P) = (ab*b + ba*a)*.
```

```quiz
q: Which regular expression represents the language accepted by the automaton?
a | ab*bab* + ba*aba* | Eliminated! Rejects single-letter strings 'a' and 'b' (which are accepted at Q and R).
b | (ab*b)*ab* + (ba*a)*ba* | Eliminated! Cannot switch sides — rejects 'abbaa' (P→Q→P→R→R).
c | (ab*b + ba*a)*(a* + b*) | Eliminated! Accepts ε (since a* and b* contain ε), but start state P is NOT final!
*d | (ba*a + ab*b)*(ab* + ba*) | Correct! Loops returning to P give L(P) = (ab*b + ba*a)*; final exit to Q or R gives (ab* + ba*)!
```

```summary
End of 5B. Open the Short Note to keep every template & trap on one sheet.
```
