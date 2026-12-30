## 1. Logical Implication & Closure Drills (Q1–Q4)

Complete 1-to-1 practice deck covering **every drill, `|F⁺|` count, covering check, equivalence test, and GATE PYQ** from Lecture `5D` (**10 standalone questions** with full step-by-step explanations).

```quiz
q: Q1 (P18) — On R(A..F) with F = {AB→C, BC→AD, D→E, CF→B}, test (1) AB → D and (2) D → A:
*a | (1) Implied ✓ · (2) NOT implied ✗ | Correct! (AB)⁺ = {A,B,C,D,E}; D⁺ = {D,E} misses A!
b | Both implied | D⁺ = {D, E} cannot reach A!
c | Neither implied | (AB)⁺ reaches C (AB→C), then A,D (BC→AD), then E (D→E)!
d | (1) NOT implied · (2) Implied | Reversed!
explain:
- Compute (AB)⁺: {A,B} → {A,B,C} (AB→C) → {A,B,C,D} (BC→AD) → {A,B,C,D,E} (D→E). D ∈ (AB)⁺ ⇒ AB → D implied ✓.
- Compute D⁺: {D} → {D, E} (D→E). Stop. A ∉ D⁺ ⇒ D → A NOT implied ✗.
```

```quiz
q: Q2 (P25) — R(A..E), S₁ = {AB→C, AE→D, D→B}. Which FD set S₂ does NOT follow from S₁?
a | {AD → C} | (AD)⁺ = {A,B,C,D} contains C ✓.
b | {AD → C, AE → B} | (AD)⁺ = {A,B,C,D} and (AE)⁺ = R ⇒ both hold ✓.
*c | {ABC → D, D → B} | Correct! (ABC)⁺ = {A,B,C} misses D!
d | {ADE → BC} | (ADE)⁺ = R contains BC ✓.
explain:
- Under S₁: (ABC)⁺ = {A, B, C} — neither AE→D (no E) nor D→B (no D) fires! So D ∉ (ABC)⁺ ⇒ ABC → D fails ✗.
- Verify A, B, D: (AD)⁺ = {A,B,C,D} (D→B, AB→C) ✓ · (AE)⁺ = {A,B,C,D,E} (AE→D, D→B, AB→C) ✓ · (ADE)⁺ = R ✓.
```

```quiz
q: Q3 (P37 — Worksheet) — R(A..H): A→B, CH→A, B→E, BD→C, EG→H, DE→F. Which FD IS implied?
a | CDE → AF | (CDE)⁺ = {C, D, E, F} — misses A!
b | ACG → DH | (ACG)⁺ = {A, B, C, E, G, H} — misses D!
c | ADE → CH | (ADE)⁺ = {A, B, C, D, E, F} — misses H!
*d | BED → CF | Correct! (BED)⁺ = {B, C, D, E, F} contains CF!
explain:
- (CDE)⁺: DE→F ⇒ {C,D,E,F} (misses A ✗).
- (ACG)⁺: A→B, B→E, EG→H ⇒ {A,B,C,E,G,H} (misses D ✗).
- (ADE)⁺: A→B, BD→C, DE→F ⇒ {A,B,C,D,E,F} (misses H ✗).
- (BED)⁺: BD→C, DE→F ⇒ {B, C, D, E, F} ⇒ contains BOTH C and F ✓!
```

```quiz
q: Q4 (GATE IT 2005 Q70) — R(A..E): A→B, A→C, CD→E, B→D, E→A. Which FD is NOT implied?
a | CD → AC | (CD)⁺ = {A,B,C,D,E} ⇒ implied ✓.
*b | BD → CD | Correct! (BD)⁺ = {B,D} misses C!
c | BC → CD | (BC)⁺ = {A,B,C,D,E} ⇒ implied ✓.
d | AC → BC | (AC)⁺ = {A,B,C,D,E} ⇒ implied ✓.
explain:
- Strip overlapping D from BD → CD and test C ∈ (BD)⁺.
- (BD)⁺ = {B, D} (only B→D fires, adding nothing new). C ∉ {B, D} ⇒ BD → CD is NOT implied!
- All other three LHS closures equal the entire set {A, B, C, D, E} = R.
```

## 2. `F⁺` Definition & Counting `|F⁺|` (Q5–Q6)

```quiz
q: Q5 — Are A → B and A → AB the exact same functional dependency?
a | Yes — identical FD objects | Their RHS sets differ ({B} vs {A, B}).
*b | No — distinct FD expressions, though mutually equivalent | Correct! Each implies the other identically!
c | No — A → AB is strictly stronger | Both hold on the exact same instances.
d | No — A → B is strictly stronger | Each derives the other.
explain:
- Syntactically, A → B has RHS {B} and A → AB has RHS {A, B} — so they are distinct elements inside F⁺.
- Semantically, {A → B} ⊨ {A → AB} (augmentation) and {A → AB} ⊨ {A → B} (RHS split) — so {A → B} ≡ {A → AB}!
```

```quiz
q: Q6 (P55–65) — For R(A,B,C,D) with F = {A→B, B→C}, what is |F⁺| for (1) non-empty RHS and (2) single-attribute RHS?
*a | (1) 113   ·   (2) 42 | Correct! Sum (2^|X⁺| − 1) = 12+42+44+15 = 113; sum |X⁺| = 42!
b | (1) 113   ·   (2) 38 | 38 omits ACD → A, B, C, D (4 FDs)!
c | (1) 98   ·   (2) 42 | Don't forget |LHS| = 4 (ABCD⁺ = ABCD gives 2⁴ − 1 = 15 FDs)!
d | (1) 64   ·   (2) 28 | Closures expand via A→B→C (e.g., AD⁺ = ABCD, NOT AD!).
explain:
- Group non-empty LHS subsets X by size and compute X⁺ (note AD⁺ = ACD⁺ = {A,B,C,D}!):
- |LHS|=1: A:ABC(7), B:BC(3), C:C(1), D:D(1) → 12 (single-RHS: 3+2+1+1 = 7).
- |LHS|=2: AB(7), AC(7), AD(15), BC(3), BD(7), CD(3) → 42 (single-RHS: 3+3+4+2+3+2 = 17).
- |LHS|=3: ABC(7), ABD(15), ACD(15), BCD(7) → 44 (single-RHS: 3+4+4+3 = 14).
- |LHS|=4: ABCD(15) → 15 (single-RHS: 4).
- Totals: Multi-RHS = 12+42+44+15 = 113 · Single-RHS = 7+17+14+4 = 42!
trap: Printed slides miss ACD → A,B,C,D (giving 38) and erroneously print AD⁺={AD}, ACD⁺={ACD}!
```

## 3. FD Covering & Equivalence (Q7–Q10)

```quiz
q: Q7 (P70) — Let F = {A→B, B→C} and G = {A→C, B→BC}. Which statement holds?
*a | F covers G, but G does NOT cover F | Correct! In G, A⁺ = {A, C} misses B!
b | G covers F, but F does NOT cover G | Reversed!
c | F ≡ G (equivalent) | Must hold in BOTH directions!
d | Neither covers the other | In F, A⁺={ABC} (covers A→C) and B⁺={BC} (covers B→BC)!
explain:
- Test F ⇒ G: under F, A⁺ = {A,B,C} ⊇ {C} ✓ and B⁺ = {B,C} ⊇ {B,C} ✓ ⇒ F covers G!
- Test G ⇒ F: under G, A⁺ = {A, C} — B ∉ A⁺, so A → B fails ✗ ⇒ G does NOT cover F!
```

```quiz
q: Q8 (P81 & P90) — (1) F={A→C, AC→D, E→AD, E→H} vs G={A→CD, E→AH}.  (2) FD₁={A→B, D→A, AB→C, D→BE} vs FD₂={D→C, A→BC, D→AE}. Which pairs are equivalent?
a | (1) only | Both pairs are equivalent!
b | (2) only | Check (1): A⁺={ACD}, E⁺={ABCDEH} in both!
*c | BOTH (1) and (2) are equivalent | Correct! Mutual covering passes in both directions for both pairs!
d | Neither pair is equivalent | Both pairs yield identical closures!
explain:
- Pair (1): In F, A⁺={ACD} (covers A→CD) and E⁺={ACDEH} (covers E→AH). In G, A⁺={ACD} (covers A→C, AC→D) and E⁺={ACDEH} (covers E→AD, E→H) ⇒ F ≡ G ✓!
- Pair (2): In both FD₁ and FD₂, A⁺ = {A, B, C} and D⁺ = {A, B, C, D, E} ⇒ every FD of one falls in the other's closure ⇒ FD₁ ≡ FD₂ ✓!
```

```quiz
q: Q9 (P85) — Compare F₁={A→B, B→C}, F₂={A→B, A→C}, and F₃={A→B, AB→C}:
a | All three are equivalent | F₁ implies B → C; neither F₂ nor F₃ implies B → C!
*b | F₂ ≡ F₃, and F₁ strictly covers both | Correct! In both F₂ and F₃, A⁺={ABC}, B⁺={B}; in F₁, B⁺={BC}!
c | F₁ ≡ F₂, and F₃ is weaker | In F₃, A⁺={ABC} covers A→C in F₂!
d | None are equivalent | F₂ and F₃ mutually cover each other!
explain:
- Under F₁: A⁺={ABC}, B⁺={BC} ⇒ F₁ covers F₂ (A→B, A→C ✓) AND covers F₃ (A→B, AB→C ✓).
- Under F₂: A⁺={ABC}, B⁺={B} (fails B→C in F₁; covers AB→C in F₃ ✓).
- Under F₃: A⁺={ABC}, B⁺={B} (fails B→C in F₁; covers A→C in F₂ ✓).
- Therefore F₂ ≡ F₃, and F₁ strictly covers both!
```

```quiz
q: Q10 (P94–95 MSQ) — R(A,B,C,D), F = {A→B, B→ACD, CD→B}. Sets: (A) {A→B, B→CD, CD→A} · (B) {A→CD, B→A, CD→B} · (C) {A→BCD, B→A, CD→A} · (D) {A→CD, B→CD, CD→AB}. Which are equivalent to F?
a | A and B only | C and D also make A⁺ = B⁺ = (CD)⁺ = {A,B,C,D}!
b | A, B, and C only | D also closes A⁺, B⁺, and (CD)⁺ to R!
c | None of them | Every single one is equivalent to F!
*d | All four (A, B, C, and D) | Correct! In F and all four options, A⁺ = B⁺ = (CD)⁺ = R!
explain:
- In F: A⁺=R, B⁺=R, (CD)⁺=R (all three LHS are Candidate Keys!).
- In A: A→B→CD→R; B→CD→A→R; CD→A→B→R ⇒ identical!
- In B: A→CD→B→R; B→A→CD→R; CD→B→A→R ⇒ identical!
- In C: A→BCD→R; B→A→BCD→R; CD→A→BCD→R ⇒ identical!
- In D: A→CD→AB→R; B→CD→AB→R; CD→AB→R ⇒ identical!
- Therefore F ≡ A ≡ B ≡ C ≡ D!
trap: Always check composite LHS closures like (CD)⁺ — not just single-attribute closures!
```

```summary
Completed all 10 drills & GATE PYQs for DBMS 5D with full explanations! Tap Short Note → to lock in the 1-page cheat sheet.
```
