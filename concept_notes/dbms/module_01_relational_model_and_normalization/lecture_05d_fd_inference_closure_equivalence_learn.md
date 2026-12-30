## 1. Logical Implication — "Does `F` Guarantee `X → Y`?"

Suppose your database follows a set of rules **`F`** (say, `RollNo → Name` and `Name → Hostel`). Now someone asks: *"Does `F` automatically force `RollNo → Hostel` to be true?"*

That yes/no question is **[[Logical Implication]]** (`F ⊨ X → Y`). You never need to draw a table or guess axioms — just run **[[Attribute Closure]]** on **`X`** using `F`!

```figure
id: dbms_5d_infer_test
caption: Membership test — compute X_F⁺ and check whether every attribute of Y lands inside it!
```

```formula
F ⊨ (X → Y)   ⇔   Y ⊆ X_F⁺
```

**Worked walkthrough · Does `F = {A → B, B → C}` imply `A → C`? What about `C → A`?**
1. Test **`A → C`:** Compute `A⁺` under `F` → `{A, B, C}`. Is `C ∈ {A, B, C}`? **Yes → IMPLIED ✓!**
2. Test **`C → A`:** Compute `C⁺` under `F` → `{C}`. Is `A ∈ {C}`? **No → NOT implied ✗!**

```quiz
q: R(A..E), S₁ = {AB → C, AE → D, D → B}. Which FD set S₂ does NOT follow from S₁?
a | S₂ = {AD → C} | (AD)⁺ = {A,D,B,C} ⇒ AD → C follows from S₁.
b | S₂ = {AD → C, AE → B} | (AD)⁺ = {A,B,C,D} and (AE)⁺ = {A,B,C,D,E} ⇒ both follow.
*c | S₂ = {ABC → D, D → B} | Correct! (ABC)⁺ = {A,B,C} misses D, so ABC → D does NOT follow from S₁.
d | S₂ = {ADE → BC} | (ADE)⁺ = {A,B,C,D,E} ⇒ ADE → BC follows from S₁.
explain:
- Check every FD in S₂ by testing Y ⊆ X⁺ under S₁:
- A: (AD)⁺ = {A,D}→{A,B,D} (D→B) → {A,B,C,D} (AB→C) ⇒ contains C ✓.
- B: (AE)⁺ = {A,E}→{A,D,E} (AE→D) → {A,B,D,E} (D→B) → {A,B,C,D,E} ⇒ contains B ✓.
- C: (ABC)⁺ = {A,B,C} — neither AE→D nor D→B fires ⇒ D ∉ (ABC)⁺ ⇒ FAILS ✗!
- D: (ADE)⁺ = {A,B,C,D,E} ⇒ contains BC ✓.
```

```summary
GATE synonyms: "inferred" ≡ "implied" ≡ "derived" ≡ "follows from" — all mean test Y ⊆ X_F⁺!
```

## 2. Attribute Closure Traps & GATE IT 2005 Q70

When an FD option has **overlapping attributes** on both sides (like **`BD → CD`**), remember you can strip the shared attribute (`D`) and simply ask: *"Is `C ∈ (BD)⁺`?"*

```quiz
q: GATE IT 2005 Q70 — R(A..E): A→B, A→C, CD→E, B→D, E→A. Which FD is NOT implied?
a | CD → AC | (CD)⁺ = {A,B,C,D,E} ⇒ implied.
*b | BD → CD | Correct! (BD)⁺ = {B,D} misses C, so BD → CD is NOT implied.
c | BC → CD | (BC)⁺ = {A,B,C,D,E} ⇒ implied.
d | AC → BC | (AC)⁺ = {A,B,C,D,E} ⇒ implied.
explain:
- Test B directly: (BD)⁺ = {B, D} — B→D already gave D; A→B, A→C, CD→E, E→A none fire! So C ∉ (BD)⁺ ⇒ BD → CD fails ✗.
- Verify others: (CD)⁺ → {C,D,E} (CD→E) → {A,C,D,E} (E→A) → R ✓ · (BC)⁺ → {B,C,D} (B→D) → {B,C,D,E} → R ✓ · (AC)⁺ → {A,B,C} → {A,B,C,D} → R ✓.
```

```summary
Never eyeball FD chains — write out X⁺ letter by letter for every single option!
```

## 3. Two Different Closures: `X⁺` vs `F⁺`

Students mix these two symbols up constantly — keep them crystal clear:
- **`X⁺` (Attribute Closure):** Takes a set of **attributes** `X` → returns all **attributes** determined by `X`.
- **`F⁺` ([[FD Set Closure]]):** Takes a set of **FDs** `F` → returns **ALL functional dependencies** implied by `F` (including trivial ones like `A → A`!).

```formula
F⁺ = { X → Y  |  F ⊨ (X → Y) }
```

**Mini-example (syntax ≠ meaning):** `A → B` and `A → AB` are **two different FD expressions** (different RHS sets `{B}` vs `{A, B}`), yet `{A → B} ≡ {A → AB}` because each implies the other (`augmentation` ↔ `RHS split`).

```summary
X⁺ is a set of attributes; F⁺ is a set of FDs!
```

## 4. How to Count `|F⁺|` Without Missing Any FD

Group every valid `X → Y` *(non-empty `X`, non-empty `Y ⊆ X⁺`)* by the **size of its LHS (`|LHS|`)**. For each LHS `X`, there are **`2^|X⁺| − 1`** non-empty subsets `Y ⊆ X⁺`!

```figure
id: dbms_5d_fplus_tree
caption: Count valid FDs systematically by LHS size 1, 2, …, n — summing (2^|X⁺| − 1) for each X!
```

**Worked walkthrough · `R(A, B, C, D)`, `F = {A → B, B → C}`:**
- **`|LHS| = 1`:** `A⁺={ABC}` (`7`), `B⁺={BC}` (`3`), `C⁺={C}` (`1`), `D⁺={D}` (`1`) → **`12`**
- **`|LHS| = 2`:** `AB(7), AC(7), AD(15), BC(3), BD(7), CD(3)` → **`42`**
- **`|LHS| = 3`:** `ABC(7), ABD(15), ACD(15), BCD(7)` → **`44`**
- **`|LHS| = 4`:** `ABCD(15)` → **`15`**
- **Grand total (multi-RHS):** `12 + 42 + 44 + 15 =` **`113`** *(single-attr RHS total = `Σ |X⁺| =` **`42`**)*.

```aside
label: Catch in older textbooks!
tone: warn
Watch out for printed textbook slips: AD⁺ and ACD⁺ both equal {A, B, C, D} (since A → B → C), NOT {A, D} or {A, C, D}! Missing ACD → A, B, C, D drops single-RHS count from 42 down to 38.
```

```summary
Check whether a question asks for single-attribute RHS (Σ |X⁺|) or general non-empty RHS (Σ (2^|X⁺| − 1))!
```

## 5. FD Covering (`F ⇒ G`) — The One-Way "D-Mart" Rule

Think of **D-Mart** vs a small neighborhood grocery store:
- D-Mart stocks *everything* the grocery store sells (plus way more) → **D-Mart covers the grocery store!**
- The grocery store does *not* stock everything D-Mart sells → **it does NOT cover D-Mart!**

Similarly, **[[FD Cover]]** (`F ⇒ G`) means *every* rule in `G` can be derived from `F` (`G ⊆ F⁺`):
- Check every `X → Y ∈ G`: compute **`X⁺` under `F`**. If `Y ⊆ X_F⁺` for **all** rules in `G`, then **`F` covers `G`**!

```figure
id: dbms_5d_cover_equiv
caption: Covering is one-way (strict F⁺ ⊃ G⁺); Equivalence requires BOTH directions (F⁺ = G⁺)!
```

**Mini-example · `F = {A→B, B→C}` vs `G = {A→C, B→BC}`:**
- Does `F` cover `G`? In `F`, `A⁺={ABC}` (hits `C` ✓) and `B⁺={BC}` (hits `BC` ✓) → **YES ✓**!
- Does `G` cover `F`? In `G`, `A⁺={AC}` (misses **`B`**!) → **NO ✗**!

```summary
One single FD in G whose RHS escapes X_F⁺ is enough to disprove "F covers G"!
```

## 6. FD Set Equivalence (`F ≡ G`) — Check Both Directions!

Two rulebooks `F` and `G` are **equivalent** (**[[FD Set Equivalence]]**, `F ≡ G`) iff they yield the **exact same closure** `F⁺ = G⁺` — i.e., **`F` covers `G` AND `G` covers `F`**.

**Fast 3-step check:**
1. Test every FD of `G` using `F` (all must pass!).
2. Test every FD of `F` using `G` (all must pass!).
3. **Never skip composite LHS sets!** (e.g., if `CD → B` exists, you *must* compute `(CD)⁺`, not just single-letter closures `C⁺` and `D⁺`!)

```quiz
q: R(A,B,C,D), F = {A→B, B→ACD, CD→B}. Which choice accurately identifies the set(s) equivalent to F?
a | Only A: {A → B, B → CD, CD → A} | A is equivalent to F — AND so are B, C, and D!
b | Only B: {A → CD, B → A, CD → B} | B is equivalent to F — AND so are A, C, and D!
c | Only C: {A → BCD, B → A, CD → A} | C is equivalent to F — AND so are A, B, and D!
*d | All four sets (A, B, C, and D: {A→CD, B→CD, CD→AB}) | Correct! In F and all four sets, A⁺ = B⁺ = (CD)⁺ = {A, B, C, D}!
explain:
- In F: A⁺ = {A,B,C,D}, B⁺ = {A,B,C,D}, (CD)⁺ = {A,B,C,D} (every LHS is a Candidate Key!).
- Check A, B, C, D: in every single option, A⁺ = B⁺ = (CD)⁺ = {A, B, C, D}!
- Therefore F ≡ A ≡ B ≡ C ≡ D — all 4 sets generate the exact same closure F⁺!
trap: Always check composite LHS closures like (CD)⁺ — checking single attributes alone is NOT enough!
```

```summary
Finished Learn mode for DBMS 5D! Tap Practice → for ALL 10 drills & GATE PYQs with full step-by-step explanations!
```
