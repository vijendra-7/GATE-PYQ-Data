# 5B · FA to Regular Expressions (Short Note)

Equivalences, elimination templates & GATE 2022 Q2.

- **`(r+s)*` family:** `(r*+s)* = (r*s*)* = r*(sr*)* = (r*s)*r*`. Shifting: `(xy)*x = x(yx)*`.
- **Only union (`+`) is commutative** (`ba* ≠ a*b`).
- **Multiple self-loops** `r, s, t` → **`(r+s+t)*`** (NEVER `r*+s*+t*`!).
- **Template 1 (2-state):** `(r₁ + r₂r₄*r₃)*r₂r₄* ≡ r₁*r₂(r₄ + r₃r₁*r₂)*`.
- **Template 2 (delete `q₂`):** `ae*d`, `ae*b`, `ce*b`, `ce*d`.
- **GATE 2022 Q2:** **D. `(ba*a + ab*b)*(ab* + ba*)`** (A rejects `a`; B rejects `abbaa`; C accepts `ε`).
