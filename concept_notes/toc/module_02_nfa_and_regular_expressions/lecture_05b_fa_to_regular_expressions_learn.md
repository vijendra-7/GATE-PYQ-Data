## 1. Intuition First: Rewriting `Σ*` & Spotting Equivalent Options

In GATE exams, your RE rarely matches Option D letter-for-letter — you need **equivalence (`R₁ ≡ R₂ ⇔ L(R₁) = L(R₂)`)**!

### The Redundancy Principle for `(x + y)*`

Whenever a starred expression can already generate **both `x` and `y` individually**, every extra combination inside `(...)*` is **100% redundant**! That proves all **7 classic forms** (for *any* REs `x, y`!) equal **`(x + y)*`**:
1. `(x + y)*`
2. `(x* + y)*` *(contains `x` and `y`)*
3. `x*(x + y)*` *(pick `ε` from `x*` → `(x+y)*`)*
4. `(x + yx*)*` *(contains `x` and `y = y·ε`)*
5. `(x*y*)*` *(contains `x = x·ε`, `y = ε·y`)*
6. `x*(yx*)*` *(unfolds by `#y`: `x* + x*yx* + x*yx*yx* + …`)*
7. `(x*y)*x*` *(symmetric partition by `#y` — also follows from shifting!)*

Also: `(r⁺ + s*)* ≡ (r⁺ + s⁺)* ≡ (s*r*)* ≡ (r* + s*)* ≡ (r + s)*`.

### Block Intuition (`(a+bb)*` vs `(aa+bb)*`) & Laws

Treat terms inside `(...)*` as **indivisible tiles**:
- `(a + bb)*`: tiles are `a` and `bb` → accepts `abb, bba, ε, a`; **rejects `bbb, bab, b`** (odd `b`-runs!).
- `(aa + bb)*`: tiles are `aa` and `bb` → accepts `ε, aa, bb, aaaa, aaaaaabb`; **rejects `abab, bba`**.
- **Shifting rule:** `(xy)*x = x(yx)*` (`{x, xyx, xyxyx, …}`).
- **Only `+` is commutative:** `aa* + ba* = (a + b)a*`, **but `ba* ≠ a*b`** (cannot slide `a*` left past `b`!).
- **Non-identities:** `r + ε ≠ r` (`ab ≠ ab + ε`); `rr ≠ r` (`{aa} ≠ {a}`).
- **Watch `ε` when factoring prefixes!** `0 + 01 + 011 = 0(ε + 1 + 11)` — *forgetting `ε` wrongly drops `"0"`!*

```summary
Use direct inspection for simple FAs; save full state elimination for tangled bidirectional graphs!
```

## 2. The `L(q)` Method & State-Elimination Rules

Define **`L(q)`** = all strings starting at `q₀` and ending at `q`. Then **`L = ⋃_{q∈F} L(q)`**. *(Even non-final/dead states have a well-defined `L(q)` — e.g., if `1 —a→ 2*` and `1 —a→ 3`, `L(3) = {a}`, it just isn't added to `L`!)*

### Building Blocks & Elimination Checklist

1. **3 Atomic FAs:** 1 non-final (no edges) → `∅`; 1 final (no edges) → `ε`; 1 final (loop `a, b`) → `(a+b)*`.
2. **Parallel edges** `E₁, E₂, …, Eₙ` merge into **`E₁ + E₂ + … + Eₙ`**.
3. **Multiple self-loops** `r, s, t` on one state merge into **`(r + s + t)*`** — **NEVER** `r* + s* + t*` (misses `rs`!).
4. **Target-dependent pruning:** When finding `L(t)`, temporarily ignore states with *no path back to `t`* (like dead trap states or downstream states — just remember to keep them when computing *other* final states' `L(q)`!).
   - *Worked 6-state FA:* `0 —a→ 1* —b→ 2* —b→ 3*(loop b)`, `2 —c→ 4 —b→ 5*` → `L(1)=a`, `L(2)=ab`, `L(3)=abbb*`, `L(5)=abcb` → **`a + ab + abbb* + abcb`**.
5. **Path-completeness rule when deleting state `r`:** Account for **ALL** paths going through `r`!
   - *Example:* `q —a→ r —b→ f*`, `f —c→ r`. Deleting `r`: `q→r→f` gives `ab`, **AND `f→r→f` gives self-loop `cb`** → **`ab(cb)*`**!
6. **Start = Final state:** After deleting every other state, combine all self-loops into `(...)*` (includes `ε`!).
   - *Worked 3-state FA:* `A*(start) —a→ B —b→ A*`, `A* —b→ C —a→ A*`, `C —b→ B`:
     - Delete `C`: self-loop **`ba`** on `A`, edge **`bb`** from `A → B` (parallel to `a` → `a + bb`).
     - Delete `B`: self-loop **`(a + bb)b = ab + bbb`** on `A`.
     - Final: **`(ba + ab + bbb)*`**!

```summary
Deleting a state r creates an edge u → v labeled (in)(loop)*(out) for EVERY pair (u → r, r → v)!
```

## 3. Derivations of Template 1, Template 2 & GATE 2022 Q2

### Template 1 — Two-State Bidirectional FA

```figure
id: fa2re_template_1
caption: Figure 1 — Derive both formulas using Idea 1 (delete q_f) or Idea 2 (delete q₁).
```

- **Idea 1 (`L(q₁)` first):** `L(q_f) = L(q₁) · r₂r₄*`. Delete `q_f` → `q₁` gets self-loops `r₁` and round-trip `r₂r₄*r₃`, so `L(q₁) = (r₁ + r₂r₄*r₃)*` → **`(r₁ + r₂r₄*r₃)* r₂r₄*`**.
- **Idea 2 (Go to `q_f` first):** Reach `q_f` via `r₁*r₂`, then delete `q₁` → `q_f` gets self-loops `r₄` and `r₃r₁*r₂` → **`r₁*r₂ (r₄ + r₃r₁*r₂)*`**.
- *Warm-up:* `1(loop a) —b→ 2*(loop a), 2 —b→ 1` gives **`(a + ba*b)*ba* ≡ a*b(a + ba*b)*`**.
- *Alternating:* `A —0→ B*, B —1→ A` (`r₁ = r₄ = ∅`) gives **`(01)*0 ≡ 0(10)*`**.

### Template 2 — Eliminating Middle State `q₂`

```figure
id: fa2re_template_2
caption: Figure 2 — Four (in, out) pairs through q₂'s self-loop e* reduce Template 2 directly into Template 1!
```

1. `q₁ → q₂ → q₁`: **`ae*d`** (`r₁`)
2. `q₁ → q₂ → q₃`: **`ae*b`** (`r₂`)
3. `q₃ → q₂ → q₃`: **`ce*b`** (`r₄` — *note printed P128 typo had `ce*d`!*)
4. `q₃ → q₂ → q₁`: **`ce*d`** (`r₃`)

Plug into Template 1 (Idea 1): **`(ae*d + ae*b(ce*b)*ce*d)* ae*b(ce*b)*`**.

### GATE CSE 2022 Q2 — Both Methods Side-by-Side

```figure
id: fa2re_gate_2022_q2
caption: Figure 3 — Start P (non-final), finals Q (loop b) and R (loop a).
```

- **Method 1 (State Elimination):**
  1. `L = L(Q) ∪ L(R) = L(P)·ab* + L(P)·ba* = L(P)(ab* + ba*)`.
  2. Delete `Q` (`P→Q→Q*→P` = **`ab*b`**) and `R` (`P→R→R*→P` = **`ba*a`**).
  3. Combine self-loops on `P`: `L(P) = (ab*b + ba*a)*`.
  4. Result: `(ab*b + ba*a)*(ab* + ba*)` ≡ **`(ba*a + ab*b)*(ab* + ba*)` (Option D)**!
- **Method 2 (Elimination):**
  - `A`: rejects `'a'` and `'b'` (min length 3).
  - `B`: rejects `'abbaa'` (`P→Q→P→R→R→R`) & `'abbbbaa'` (cannot switch sides!).
  - `C`: wrongly accepts `ε` (`P` is non-final!).

```aside
label: Slide diagram quirks caught.
tone: warn
• On P52 (bottom), `s —a→ m* —b→ f*` with an unclear `ε` arc writes `a + ε + ab` (which holds only if `s` accepts `ε` directly — `s —ε→ m` would also accept `b`!).
• On P66 (unary `q₀→q₁→q₂→q₃*→q₁` on `1`), `q₃` lacks a double circle in print but is the intended final state → `111(111)* = (111)⁺`.
```

```summary
End of Lecture 5B (Learn). Now solve all 14 conversions & PYQs in the Practice deck!
```
