## 1. Outer Joins & Theta Outer Joins

Natural join drops unmatched (dangling) [[Tuple]]s. Outer joins keep them by padding missing [[Attribute]]s with [[NULL]] (`⊥`):

```formula
Full:   R ⟗ S  =  (R ⋈ S) ∪ padded dangling(R) ∪ padded dangling(S)
Left:   R ⟕ S  =  (R ⋈ S) ∪ padded dangling(R)
Right:  R ⟖ S  =  (R ⋈ S) ∪ padded dangling(S)
```

| Variant | Schema | Common Attrs | Missing Columns Padded With |
| --- | --- | --- | --- |
| Natural `R ⟕ / ⟖ / ⟗ S` | `schema(R) ∪ schema(S)` | Appear **once** | [[NULL]] for missing side |
| Theta `R ⟕_C / ⟖_C / ⟗_C S` | `R.attrs, S.attrs` | **Both kept** (`R.B, S.B`) | [[NULL]] across *all* columns of missing side |

- **No "Left/Right Inner Join":** Inner joins are strictly natural, theta/conditional, and equijoins. Default "outer join" = full outer join.
- **Bag vs set (`Exercise 5.2.1`):** `R(A,B)={(0,1),(2,3),(0,1),(2,4),(3,4)}`, `S(B,C)={(0,1),(2,4),(2,5),(3,4),(0,2),(3,4)}` → Bag: LOJ=6, ROJ=6, FOJ=10, `⟗_{R.B<S.B}`=13. Set: LOJ=4, ROJ=5, FOJ=8, `⟗_{R.B<S.B}`=8 (`(2,3)` is dangling for `R.B < S.B`!).
- **Expressing `r ⟕ s` using basic operators:** `(r ⋈ s) ∪ ((r − π_R(r ⋈ s)) × {(NULL, …, NULL)})`, adding `|S| − |R ∩ S|` NULLs.
- **No common attributes (`R ∩ S = ∅`):** `r ⋈ s ≡ r × s`. If **both** `r, s ≠ ∅`, zero dangling rows exist (`r ⟗ s = r × s`); if one is `∅`, the other's rows all become dangling in `⟗` / matching-side outer join!

```quiz
q: Given R(A,B,C,D) and S(A,C,E) with no NULL values, which statement is TRUE?
a | R ⋈ S has schema (A,B,C,D,E) and equals R × S | Incorrect; R and S share A and C, so equality conditions filter the product.
*b | R ⋈ S has schema (A,B,C,D,E) and drops duplicate copies of A and C | Correct! Natural join equates all common attributes and lists each once.
c | R ⋈_{R.A=S.A ∧ R.C=S.C} S drops duplicate copies of A and C | Incorrect; equijoin retains both R.A/S.A and R.C/S.C.
d | R ∩ S is valid on these schemas | Incorrect; different degrees (4 vs 3) and domains make them union-incompatible.
explain: Natural join merges common attributes (A, C), producing degree 5: (A, B, C, D, E). Equijoin keeps qualified duplicates (degree 7). Intersection requires union compatibility.
trap: Only when schemas are disjoint does R ⋈ S equal R × S; only when schemas are identical (and NULL-free) does R ⋈ S equal R ∩ S.
```

```summary
Keep track of schema width (common attributes merged vs duplicated), bag vs set counts, and the empty-relation edge case on disjoint outer joins.
```

## 2. Core Operator Identities, Division & NULL Traps

- **Union compatibility:** `∪, ∩, −` require equal [[Degree]] and compatible [[Domain]]s.
- **Equijoin vs Natural Join:** `R ⋈_{R.B=S.B} S` outputs `(A, R.B, S.B, C)`; `R ⋈ S` outputs `(A, B, C)`.
- **Division `T(B,R) ÷ S(R)`:** Requires `schema(S) ⊆ schema(T)`.
  - *Intuitive:* Largest `Q(B)` such that `Q(B) × S(R) ⊆ T(B,R)`.
  - *Formula:* `π_B(T) − π_B((π_B(T) × S) − T)`.
  - *Identity:* `(r × s) ÷ r = s` (when `r ≠ ∅` and disjoint schemas).
- **Symmetric-difference complement:** `(r ∪ s) − (r − s) − (s − r) ≡ r ∩ s` (since `r − s` and `s − r` are always disjoint).

```aside
label: NULL Trap — r ∩ s vs r ⋈ s
tone: warn
When `r(A,B,C)` and `s(A,B,C)` share identical schemas, `r ⋈ s = r ∩ s` holds only when there are NO NULL values. With NULLs, `r ∩ s` matches `NULL = NULL`, while `r ⋈ s` drops rows containing NULL in common attributes.
```

- **Selection–Projection commutativity:**
```formula
σ_c(π_A(R))  ≡  π_A(σ_c(R))   iff   all attributes in c are in A
```

```summary
Division tests universal "for all" conditions, and identical-schema natural join differs from intersection solely in NULL handling.
```

## 3. Query Writing, Optimization & Space vs Time (Sailors–Reserves–Boats)

Schema: `Sailors(sid, sname, rating, age)` [PK: `sid`; two `Horatio`s: 64 & 74], `Reserves(sid, bid, day)` [PK: `(sid, bid, day)`], `Boats(bid, bname, color)` [PK: `bid`].

```figure
id: dbms_composite_fk
caption: Figure 1 — Conceptual key/foreign-key pattern analogous to Reserves referencing Sailors(sid) and Boats(bid).
```

- **3-step method:** (1) Pick only needed tables → (2) Draw columns side by side & sketch the IDEA → (3) Translate, optimize, and verify edge cases.
- **Comparison cost vs storage (`|S|=1000, |R|=2000`):**
  - `S × R` and naive `S ⋈ R` do the **same number of comparisons** (`|S| × |R|`).
  - `S ⋈ R` wins hugely on **intermediate storage** (`≤ 2,000` vs `2,000,000` tuples when `sid` is PK).
- **Early selection (push `σ` down):** Shrinks input *before* join — slashes both comparisons and space! On boat 103: `Q2` (`100` join checks) vs `Q3` (`10` filter + `30` join checks).
- **Early projection (push `π` down):** Beneficial whenever the join key passed onward has **duplicates** (e.g., `π_{sid}` before joining `Sailors` in Q2b/Q4'/Q5, `π_{bid}` before joining `Boats` in Q3).
- **Key/FK check (Q4):** `π_{sid}(Reserves)` skips `Sailors` and `Boats` only under [[Referential Integrity]] (`Reserves.sid → Sailors.sid`, `Reserves.bid → Boats.bid`).

```quiz
q: In Q2b ("names of sailors who reserved a red boat") on S3 (10 rows), R2 (10 rows), B1 (4 rows), why does placing π_{sid} before joining with Sailors reduce work?
a | It removes rows for blue and green boats | Incorrect; σ_{color='red'}(Boats) removes non-red boats before the join.
*b | Sailors 22 and 31 each reserved two red boats, so π_{sid} drops duplicate sids (5 rows → 3 rows) | Correct! Rows (22,102), (22,104), (31,102), (31,104), (64,102) shrink to {22, 31, 64}.
c | Because sname is a candidate key in Sailors | Incorrect; Horatio appears twice (sid 64 and 74), so sname is not a key.
d | It eliminates the need to join with Sailors | Incorrect; sname exists only in Sailors, so the join is required.
explain: σ_{color='red'}(B1) selects {102, 104}. Joining with R2 gives 5 tuples: two for sid 22, two for sid 31, one for sid 64. π_{sid} deduplicates to 3 tuples, cutting the Sailors join from 50 to 30 comparisons.
trap: Remember row 9 of R2: (64, 102, 9/8/98)! Output names are {Dustin, Lubber, Horatio} — not just {Dustin, Lubber}.
```

```summary
Use early selection to shrink rows before joins, and early projection on the join key whenever upstream rows repeat that key.
```

## 4. "OR" vs "AND" & Key vs Non-Key Rules

```formula
π_A(X ∪ Y)  ≡  π_A(X) ∪ π_A(Y)     (safe even for non-key A)
π_A(X ∩ Y)  ⊆  π_A(X) ∩ π_A(Y)     (breaks for non-key A!)
```

| Query | Safe Approach | Broken Shortcut & Why |
| --- | --- | --- |
| Q5: Red **OR** green boat names | `σ_{color='red' ∨ color='green'}(Boats)` OR union on `sid` OR union on `sname` | Multi-copy self-join of `R, B` (messy / accidentally encodes AND) |
| Q6: Red **AND** green boat names | `(Tempred ∩ Tempgreen)` **on key `sid`**, then `⋈ Sailors` → `{Dustin, Lubber}` | `σ_{color='red' ∧ color='green'}(Boats)` → **always `∅`** (single-row check!); `∩` on `sname` → wrongly includes `Horatio` (`64` red, `74` green) & `Baburao` (`20` red, `21` green)! |

```figure
id: keys_hierarchy
caption: Figure 2 — Use a Candidate Key / Superkey (like sid) whenever intersecting, subtracting, or uniquely linking entities.
```

```quiz
q: Using S3, R2, and B1, what does intersecting the names of red-boat sailors with the names of green-boat sailors return, versus intersecting on sid first?
a | Both return {Dustin, Lubber} | Incorrect; Horatio causes a false positive when intersecting names.
*b | Name intersection returns {Dustin, Lubber, Horatio}; sid intersection returns {Dustin, Lubber} | Correct! Horatio 64 reserved red (102) while Horatio 74 reserved green (103).
c | Name intersection returns ∅; sid intersection returns {Dustin, Lubber} | Incorrect; Dustin and Lubber match on both.
d | Both return {Dustin, Lubber, Horatio} | Incorrect; neither Horatio reserved both colors.
explain: Red sids = {22, 31, 64} → {Dustin, Lubber, Horatio}. Green sids = {22, 31, 74} → {Dustin, Lubber, Horatio}. Intersecting names wrongly matches Horatio (64 ≠ 74). Intersecting sids gives {22, 31} → {Dustin, Lubber}.
trap: Non-key union (Q5) still succeeds because projection distributes over union; non-key intersection (Q6), difference, and joins can silently merge distinct entities!
```

```summary
Always intersect/subtract on a primary key, never on a non-key attribute, and never put contradictory equality tests (red ∧ green) on one row.
```

## 5. Advanced Sailors Queries (`Q7–Q10`) & GATE PYQ Synthesis (`P.174–276`)

| Query | Expression / Key Answer | High-Yield Trap |
| --- | --- | --- |
| `Q7` (≥ 2 boats) | `π_{sname}((S ⋈ R₁) ⋈_{R₁.sid=R₂.sid ∧ R₁.bid≠R₂.bid} R₂)` | Must check `R₁.bid ≠ R₂.bid`, not just `R₁ ≠ R₂` |
| `Q8` (exact 1 boat) | `π_{sname}((at-least-1 sids) − (at-least-2 sids))` | Subtracting names drops `baburao` (`20` vs `21`) |
| `Q9` (all boats) | `ρ(Tempsids, π_{sid,bid}(R) ÷ π_{bid}(B)); π_{sname}(Tempsids ⋈ S)` → `{Dustin}` | Division returns `sid`s (`{22}`), then join `S` |
| `Q10` (all *Interlake*) | `π_{sid,bid}(R) ÷ π_{bid}(σ_{bname='Interlake'}(B))` → `{Dustin, Horatio}` | `{101, 102}` matched by `22` & `64` |
| **GATE 2019 Q55** | `A={X2}`, `B={X1}`, `A − B = {X2}` (**1 tuple**) | Rewrite `σ_c(X × Y)` as theta join `X ⋈_c Y` |
| **GATE 2021 S1 Q27** | `π_{empNo}(empAge ⋈_{age>age1} ρ(empAge))` → **not minimum** (`C`) | `π_{empNo1}` → **not maximum**; `Max = E − (E1 < E2)`; `Min = E − (E1 > E2)` |
| **GATE 1998 Q1.33** | `R₁(A,B) ⋈_{A=C ∧ B=D} R₂(C,D)` → **`R₁ ∩ R₂`** (`D`) | Equijoin keeps dups (Navathe/Ullman) vs drops dups (Ramakrishnan) |
| **GATE 1999 Q1.18** | Natural join sizes: max **`mn`**, min **`0`** (`B`) | `min = 0` iff ≥ 1 common attr & no match; `max = mn` if disjoint or full match |
| **GATE 1992 Q13b** | `π_{HOTEL}(σ_{CUSTOMER='Rama'}(LIKES) ⋈ SERVES)` | Early `σ`: `100 + 50` vs `5,000` checks |
| **GATE 1994 Q3.8** | Min `(∪, −)` for `R ∩ S` → **`R − (R − S)`** (2 ops, 0 `∪`) | Also `R − (S − R) = R` |
| **GATE 1995 Q27** | (B) `π_{AUTHOR}((σ_{PNAME='TECHNICAL PUBLISHERS'}(BOOK)) ⋈ AUTHOR)`; (C) `π_{ANAME}((σ_{PCITY='Madras'}(PUBLISHER)) ⋈ BOOK)` | Push `σ` before `⋈` |
| **GATE 2001 Q1.24** | Not constant-length RA → **reachability** (`D`) | Diameter bounds joins (`O(n)`); length < 3 cycles = self-loops `∪` length-2 cycles (constant!) |
| **HW `R1(X,Y), R2(X,Y)`** | `∪`: `[max(t₁,t₂), t₁+t₂]`; `∩`/`⋈`: `[0, min(t₁,t₂)]`; `−`: `[max(0,t₁−t₂), t₁]` | Identical schema `R1 ⋈ R2 = R1 ∩ R2` (no NULLs) |
| **GATE 2005 Q30** | Lossy `s = π_{ABC}(r) ⋈ π_{AD}(r)` → **`r ⊂ s`** (`C`) | Always `r ⊆ s`; lossy ⇒ strict `⊂` |
| **GATE 2010 Q43** | `R(A,B,C)` (200), `S(B,D,E)` (100), `B→A, A→C` → max `|R ⋈ S|` = **`100`** (`A`) | `B⁺ = ABC` ⇒ `B` is key of `R` ⇒ each `S` row matches ≤ 1 `R` row! |
| **GATE 2015 S2 Q32** | `R1 ⟗ R2` = `{(1,5,7), (3,7,null), (4,null,9)}` → **`e, f, g` not `a, b`** (`C`) | Never invent `(1,5,null)` or `(1,null,7)` for matched `A=1` |
