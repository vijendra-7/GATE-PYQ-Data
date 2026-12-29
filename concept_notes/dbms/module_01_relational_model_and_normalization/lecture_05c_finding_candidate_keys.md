## 1. Superkey vs. Candidate Key

Using **[[Attribute Closure]]** (`X⁺`), deciding whether an attribute set `X` is a **[[Superkey]]** or a **[[Candidate Key]]** takes two exact tests.

```figure
id: dbms_5c_ck_vs_sk
caption: Containment hierarchy from all non-empty attribute subsets down to Superkeys, Candidate Keys, and the chosen Primary Key.
```

```formula
\text{Superkey: } X^+ = R
\text{Candidate Key: } X^+ = R \;\land\; \forall\, Y \subset X,\; Y^+ \neq R
```

| Property | Meaning / Shortcut |
| :--- | :--- |
| **"key" in GATE / Ullman** | Always means **[[Candidate Key]]** *(minimal superkey)* |
| **Minimality check** | Sufficient to test removing **one attribute** at a time from `X` |
| **No super-CK rule** | If `X` is a CK, then `XY` (`Y ≠ ∅`) is **never** a CK |

```quiz
q: In relation R, if X⁺ is the entire attribute set R (nothing else stated), what is X?
a | Candidate Key | Too strong — minimality is not guaranteed (X could contain extra attributes).
*b | Superkey | Correct! X → R iff X⁺ = R, which is the exact definition of a Superkey.
c | Primary Key | A Primary Key must be a chosen minimal CK, not an arbitrary Superkey.
d | Foreign Key | A Foreign Key references another relation's key and need not determine R.
```

```quiz
q: If X⁺ = R AND for every proper subset Y ⊂ X, Y⁺ ≠ R, which statement holds?
a | Candidate Key only | Every CK is automatically a Superkey too — don't forget containment!
b | Superkey only | Incomplete — minimality upgrades X to a Candidate Key.
*c | Both Candidate Key and Superkey | Correct! Full closure + minimality makes X a CK (and therefore also a SK).
d | Primary Key | Being a CK does not automatically designate X as the table's Primary Key.
```

- **Worked Example (Ullman §3.1.2):** In `R(A,B,C,D)` with `F = {A → B, B → C}`:
  - `A⁺ = {A,B,C}` *(misses `D`)* → NOT a CK.
  - `ABD⁺ = {A,B,C,D}` → Superkey, **not** CK *(proper subset `AD⁺ = R`)*.
  - **`AD`** → sole Candidate Key.

```summary
A [[Primary Key]] is simply one [[Candidate Key]] chosen by the designer; FDs alone cannot tell you which CK is the PK.
```

## 2. Deriving New CKs via Reverse Implication

Whenever a known superkey `X` is functionally determined by `Y`, transitivity instantly promotes `Y` to a superkey.

```formula
X \text{ is SK} \;\land\; Y \to X \implies Y \text{ is SK} \quad (\text{CK if } Y \text{ is also minimal})
```

### Worked Example · `R(A, B, C, G, H, I)`

FDs: `A → BCG`, `BC → GH`, `B → G`, `G → A`, `C → I`.

| Candidate | Closure / Proof | Verdict |
| :--- | :--- | :--- |
| **`B`** | `B → G → A → BCG → GH → I` ⇒ `{A,B,C,G,H,I}` | **CK ✓** *(size 1)* |
| **`G`** | `G → A → B → R` *(also `G⁺ = {A,B,C,G,H,I}`)* | **CK ✓** *(size 1)* |
| **`A`** | `A → BCG ⇒ A → B → R` | **CK ✓** *(size 1)* |
| `C, H, I` | `C⁺ = {C,I}`, `H⁺ = {H}`, `I⁺ = {I}`, `(CHI)⁺ = {C,H,I}` | **NOT SK ✗** |

```aside
label: Why no other CKs exist.
Any subset properly containing A, B, or G is non-minimal. Remaining attributes {C, H, I} satisfy (CHI)⁺ = {C, H, I} ≠ R — so no combination of C, H, I can ever be a superkey!
```

```summary
All 3 Candidate Keys of R(A, B, C, G, H, I) are {A}, {B}, and {G}.
```

## 3. Counting Superkeys via Inclusion–Exclusion

Every superkey contains **at least one** candidate key. When multiple candidate keys overlap, count their union using the **[[Inclusion-Exclusion Principle]]**.

```figure
id: dbms_5c_inc_excl
caption: Three-circle Venn diagram for counting superkeys across overlapping candidate keys K₁, K₂, and K₃.
```

### Superkey Count for `R(A, B, C, G, H, I)` · CKs = `{A, B, G}`

Here `n = 6` attributes. Any fixed subset `X` of size `k` belongs to `2^(6−k)` superkeys.

| Term | Formula | Count |
| :--- | :--- | :---: |
| **Singles** | `n(|A|) + n(|B|) + n(|G|) = 2⁵ + 2⁵ + 2⁵` | `+96` |
| **Pairs** | `n(|AB|) + n(|AG|) + n(|BG|) = 2⁴ + 2⁴ + 2⁴` | `−48` |
| **Triple** | `n(|ABG|) = 2³` | `+8` |
| **Total SKs** | **`96 − 48 + 8`** | **`56`** |

```aside
label: Complement sanity check.
tone: warn
Subsets containing NONE of {A, B, G} = 2³ = 8. Total subsets of R = 2⁶ = 64. Superkeys = 64 − 8 = 56!
```

```summary
For a single [[Candidate Key]] of size k in an n-attribute [[Relation]], there are exactly 2^(n−k) superkeys.
```

## 4. Essential Attributes & Pruning

Any **[[Essential Attribute]]** *(never appearing on the RHS of any FD)* can only be determined by itself — so it **must belong to every SK and every CK**.

```figure
id: dbms_5c_ck_workflow
caption: Systematic level-by-level algorithm for finding all candidate keys starting from essential attributes.
```

```aside
label: Pruning Theorem (Time-Saver).
If X is NOT a superkey, then NO combination of attributes drawn strictly from X⁺ can ever be a superkey!
```

### Worked Example 1 · `R(A, B, C, D, E)`

- **FDs:** `A → B`, `BC → E`, `ED → A`.
- **Essential:** **`{C, D}`** *(neither appears on any RHS)*.
- `(CD)⁺ = {C, D} ≠ R` → add 1 attribute from `{A, B, E}`:
  - `(ACD)⁺ = {A,B,C,D,E} = R` → **CK**
  - `(BCD)⁺ = {A,B,C,D,E} = R` *(via `BC → E → A`)* → **CK**
  - `(CDE)⁺ = {A,B,C,D,E} = R` *(via `ED → A → B`)* → **CK**
- **Result (3 CKs):** **`ACD, BCD, CDE`**.

### Worked Example 2 · `R(A, B, C, D, E, F)`

- **FDs:** `A → BC`, `E → ABC`, `F → CD`, `CD → BEF`.
- **Essential:** `∅` *(all 6 attributes appear on some RHS)*.

| Subset Size | Check | Result |
| :---: | :--- | :--- |
| **1** | `F⁺ = R`; `E⁺ = {A,B,C,E}`; `A⁺ = {A,B,C}` | **CK: `F`** |
| **2** | `CD → F`, `AD → CD → F`, `ED → CD → F`; `BD⁺ = {B,D}` | **CKs: `CD, AD, ED`** |
| **3+** | Skip supersets of `F, AD, CD, ED`; `(ABCE)⁺ = {A,B,C,E}` | **None** *(4 CKs total)* |

```summary
Final CKs for Example 2: {F, AD, CD, ED}. Because E⁺ = {A, B, C, E} is not a SK, every subset of {A, B, C, E} was pruned at once!
```

## 5. Worked Candidate Key Drills

```quiz
q: Drill 1 — R(A,B,C,D,E) with AB → C, AE → D, D → B. Which pair is a candidate key?
a | AB | Misses D and E (E is an essential attribute).
b | AC | Misses E (never appears on any RHS).
c | AD | Misses E (never appears on any RHS).
*d | AE | Correct! Essential = {A, E}; (AE)⁺ = {A,E,D,B,C} = R, making AE the unique CK.
```

```quiz
q: Drill 2 — R(A,B,C,D,E,F,G) with AB→C, CD→E, EF→G, FG→E, DE→C, BC→A. Which is a CK?
*a | BDEF | Correct! Essential = {B, D, F}; (BDEF)⁺ = R and minimal (all 4 CKs: ABDF, BCDF, BDEF, BDFG).
b | ADFG | Missing essential attribute B!
c | ACDF | Missing essential attribute B!
d | BCDE | Missing essential attribute F!
```

### Problem 3 · All 3 Schemas Verified

| Schema & FDs | Essential | All CKs |
| :--- | :---: | :--- |
| `R(ABCD): AB → C, C → D, D → A` | `B` | **`AB, BC, BD`** |
| `R(ABCD): AB → C, BC → D, CD → A, AD → B` | `∅` | **`AB, AD, BC, CD`** |
| `R(ABCDE): AB → C, C → D, D → B, D → E` | `A` | **`AB, AC, AD`** |

```aside
label: Worksheet Q3 note.
tone: warn
On worksheet Q3 (F₁ = {A→B, A→C, CD→E, B→D} vs F₂ = {A→BC, AD→E, DB→B, A→D}), DB → B is a printed [[Trivial FD]]. As printed, F₁ covers F₂, but F₂ cannot derive CD → E — so they are NOT equivalent.
```

```summary
Checking essential attributes first eliminates wrong options in 2 seconds before you compute a single closure.
```

## 6. GATE PYQs · Schema Given

```quiz
q: GATE CSE 1999 Q1.24 — R(A,B,C,D,E,F) with C→F, E→A, EC→D, A→B. Which one is a key for R?
a | CD | Misses essential attribute E.
*b | EC | Correct! Essential = {C, E}; (CE)⁺ = {C,E,F,A,B,D} = R, so EC is the unique CK.
c | AE | Misses essential attribute C.
d | AC | Misses essential attribute E.
```

```quiz
q: GATE CSE 2005 Q78 — R(A,B,C,D,E,H) with A→B, BC→D, E→C, D→A. What are the candidate keys?
a | AE, BE | Both miss essential attribute H (never on any RHS).
b | AE, BE, DE | All three miss essential attribute H.
c | AEH, BEH, BCH | BCH misses essential attribute E!
*d | AEH, BEH, DEH | Correct! Essential = {E, H} with (EH)⁺ = {C,E,H}. Growing by 1 yields AEH, BEH, DEH (3 CKs).
```

```quiz
q: GATE CSE 2014 Set 1 Q21 — R(E..N) with {E,F}→{G}, {F}→{I,J}, {E,H}→{K,L}, {K}→{M}, {L}→{N}. Key for R?
a | {E, F} | Misses essential attribute H.
*b | {E, F, H} | Correct! Essential = {E, F, H} and (EFH)⁺ = {E,F,H,G,I,J,K,L,M,N} = R.
c | {E, F, H, K, L} | Superkey only — NOT minimal since K and L are determined by EH!
d | {E} | Misses essential attributes F and H.
```

```summary
Option C in GATE 2014 S1 Q21 is the classic superkey-vs-key distractor — always verify minimality!
```

## 7. GATE PYQs · Instances & Superkey Counts

```quiz
q: GATE CSE 2002 Q2.25 — Instance R(A,B,C): (1,1,1), (1,1,0), (2,3,2), (2,3,2). What can we conclude?
a | A functionally determines B and B functionally determines C | Cannot prove A → B from one snapshot, and B → C is violated.
b | A functionally determines B and B does not functionally determine C | Cannot conclude A → B holds on the schema from a single instance!
*c | B does not functionally determine C | Correct! Rows (1,1,1) and (1,1,0) disprove B → C on the schema; nothing can be proven for A → B.
d | A does not functionally determine B and B does not functionally determine C | A → B is NOT violated on this instance.
```

```quiz
q: GATE CSE 2000 Q2.24 — Instance R(X,Y,Z): (1,4,2), (1,5,3), (1,6,3), (3,2,2). Which FDs are satisfied by the instance?
a | XY → Z and Z → Y | Z → Y fails: Z=2 maps to Y=4,2 and Z=3 maps to Y=5,6.
*b | YZ → X and Y → Z | Correct! All Y values {4,5,6,2} are distinct, so both Y → Z and YZ → X hold on this instance.
c | YZ → X and X → Z | X → Z fails: X=1 maps to Z=2 and Z=3.
d | XZ → Y and Y → X | XZ → Y fails: XZ=(1,3) maps to Y=5 and Y=6.
```

| PYQ | Question & Verified Answer |
| :--- | :--- |
| **GATE 2014 S2 Q22** | Instance `STUDENTS`: `(Shankar, X)` vs `(Shankar, 19)`. For `(StudentName, StudentAge)` to be a key, **`X ≠ 19`** *(NAT: **`19`**)*. |
| **GATE 2014 S2 Q21** | Max superkeys of `R(E,F,G,H)` with `E` as key: `2^(4−1) =` **`8`**. |
| **GATE 1994 Q3.7** | Instance of `R(A,B,C)` has distinct `A`. Is `A` a CK? **`NO`** *(one snapshot cannot prove a schema key)*. |

```summary
End of 5C. If AB is a key, no legal instance of [[Tuple]]s may ever repeat an (A, B) pair. Open the Short Note for the 1-page revision sheet.
```
