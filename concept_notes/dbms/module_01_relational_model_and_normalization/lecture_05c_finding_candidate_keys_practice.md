## 1. Superkey vs Candidate Key Basics (Q1–Q4)

Complete 1-to-1 practice deck covering **every drill and GATE PYQ** from Lecture `5C` (**14 standalone questions** with full step-by-step explanations).

```quiz
q: Q1 — In relation R, if X⁺ equals the entire attribute set R (nothing else stated), what is X?
a | Candidate Key | Too strong — minimality is not guaranteed (X could carry redundant attributes).
*b | Superkey | Correct! X⁺ = R is the exact definition of a Superkey.
c | Primary Key | A PK must be a designer-chosen minimal CK, not an arbitrary Superkey.
d | Foreign Key | An FK references another table's key and need not determine R.
explain:
- By definition, X⁺ = R means X functionally determines every attribute in R ⇒ no two distinct tuples can share the same X value ⇒ Superkey.
- Without knowing that every proper subset Y ⊂ X has Y⁺ ≠ R, we cannot claim X is a Candidate Key.
```

```quiz
q: Q2 — If X⁺ = R AND for every proper subset Y ⊂ X, Y⁺ ≠ R, which statement holds?
a | Candidate Key only | Every CK is automatically a Superkey too!
b | Superkey only | Incomplete — minimality upgrades X to a Candidate Key.
*c | Both Candidate Key and Superkey | Correct! Full closure + minimality makes X a CK (and therefore also a SK).
d | Primary Key | Being a CK does not automatically designate X as the table's PK.
explain:
- Recall the containment chain: Primary Key ⊆ Candidate Keys ⊆ Superkeys.
- Full closure (X⁺ = R) gives Superkey; minimality (no proper subset closes to R) gives Candidate Key.
- Which CK becomes the PK is always a designer decision, never deduced from FDs alone.
```

```quiz
q: Q3 (P22 — Ullman) — On R(A,B,C,D) with F = {A→B, B→C}, classify A, ABD, and AD:
*a | A = not SK · ABD = SK (not CK) · AD = unique CK | Correct!
b | A = CK · ABD = SK · AD = SK | A⁺ = {A,B,C} misses D!
c | A = not SK · ABD = CK · AD = CK | ABD is non-minimal because proper subset AD already closes to R!
d | A = not SK · ABD = not SK · AD = CK | (ABD)⁺ = {A,B,C,D} = R, so ABD IS a superkey!
explain:
- Essential attribute: D never appears on any RHS ⇒ every CK contains D (eliminates A immediately).
- Test AD: (AD)⁺ = {A, D} → {A, B, D} (A→B) → {A, B, C, D} = R (B→C). Proper subsets A⁺={ABC}, D⁺={D} ≠ R ⇒ AD is a CK!
- ABD strictly contains CK AD ⇒ ABD is a non-minimal Superkey.
```

```quiz
q: Q4 (P25 — Superkey Count) — R(A,B,C,G,H,I) with A→BCG, BC→GH, B→G, G→A, C→I. How many Superkeys exist?
a | 32 | That counts only superkeys containing {A} (2⁵ = 32), missing {B} and {G}!
b | 48 | Check inclusion-exclusion: 96 − 48 + 8 = 56!
*c | 56 | Correct! CKs are {A}, {B}, {G} ⇒ 2⁶ − 2³ = 64 − 8 = 56!
d | 64 | 2⁶ counts all subsets including the 8 subsets of {C, H, I} (not superkeys).
explain:
- Find CKs: A⁺ = R, B→G→A ⇒ B⁺ = R, G→A ⇒ G⁺ = R. Remaining {C,H,I} has (CHI)⁺ = {C,H,I} ≠ R. So CKs = {A}, {B}, {G}.
- Inclusion-Exclusion (n = 6):
- Singles: 2⁵ + 2⁵ + 2⁵ = 96.
- Pairs (AB, AG, BG): 2⁴ + 2⁴ + 2⁴ = 48.
- Triple (ABG): 2³ = 8.
- Total = 96 − 48 + 8 = 56. (Complement sanity check: 2⁶ − 2³ = 64 − 8 = 56!)
```

## 2. Candidate Key Drills (Q5–Q9)

```quiz
q: Q5 (P42 Q1) — R(ABCDE) with A→B, BC→E, ED→A. All Candidate Keys?
*a | ACD, BCD, CDE | Correct! Essential = {C, D}; adding A, B, or E gives all 3 CKs.
b | ACD, BCD only | (CDE)⁺: ED→A, A→B ⇒ R — CDE is a 3rd CK!
c | CD only | (CD)⁺ = {C, D} ≠ R.
d | ADE, BCE, CDE | ADE and BCE lack essential attributes C & D!
explain:
- RHS = {A, B, E} ⇒ Essential = {C, D}. (CD)⁺ = {C, D} ≠ R.
- Add 1 from {A, B, E}: (ACD)⁺ = R (A→B, BC→E) · (BCD)⁺ = R (BC→E, ED→A) · (CDE)⁺ = R (ED→A, A→B).
- All 3 are minimal (size 3).
```

```quiz
q: Q6 (P42 Q2 / P50) — R(ABCDEF) with A→BC, E→ABC, F→CD, CD→BEF. All Candidate Keys?
a | AD, AF only | E→ABC puts A on RHS (not essential!), and F⁺ = R directly!
*b | F, AD, CD, ED | Correct! 4 CKs total — prune all subsets of E⁺ = {ABCE}!
c | F, AD, CD only | (DE)⁺: E→ABC, CD→BEF ⇒ R (minimal CK)!
d | AD, CD, ED only | F⁺ = {CDF} → {BCDEF} → R (size-1 CK)!
explain:
- RHS covers all 6 attrs ⇒ zero essential attrs.
- Size 1: F⁺ = R (CK!). E⁺ = {ABCE} ⇒ prune every subset of {A, B, C, E}!
- Size 2 (must include D, skip F): (AD)⁺ = R (A→BC, CD→BEF) · (CD)⁺ = R (CD→BEF, E→ABC) · (ED)⁺ = R (E→ABC, CD→BEF). (BD)⁺ = {BD}.
- Total CKs = {F, AD, CD, ED}.
```

```quiz
q: Q7 (P58) — R(A,B,C,D,E) with AB→C, AE→D, D→B. Which pair is a CK?
a | AB | Missing essential attribute E.
b | AC | Missing essential attribute E.
c | AD | Missing essential attribute E.
*d | AE | Correct! Essential = {A, E}; (AE)⁺ = R!
explain:
- RHS = {B, C, D} ⇒ Essential = {A, E} (eliminates AB, AC, AD in 1 second!).
- (AE)⁺: AE→D ⇒ {A,D,E}; D→B ⇒ {A,B,D,E}; AB→C ⇒ R ✓. Minimal since A⁺={A}, E⁺={E}.
```

```quiz
q: Q8 (P61) — R(ABCDEFG): AB→C, CD→E, EF→G, FG→E, DE→C, BC→A. Which option is a CK?
*a | BDEF | Correct! Essential = {B, D, F}; (BDEF)⁺ = R (all 4 CKs: ABDF, BCDF, BDEF, BDFG).
b | ADFG | Missing essential attribute B!
c | ACDF | Missing essential attribute B!
d | BCDE | Missing essential attribute F!
explain:
- RHS = {A, C, E, G} ⇒ Essential = {B, D, F} (eliminates b, c, d!).
- (BDF)⁺ = {BDF} ≠ R. (BDEF)⁺: EF→G, DE→C, BC→A ⇒ R ✓ (minimal!).
```

```quiz
q: Q9 (P80 — Problem 3) — All 3 schemas: (a) R(ABCD): AB→C, C→D, D→A  ·  (b) R(ABCD): AB→C, BC→D, CD→A, AD→B  ·  (c) R(ABCDE): AB→C, C→D, D→B, D→E. CKs?
*a | (a) AB,BC,BD · (b) AB,AD,BC,CD · (c) AB,AC,AD | Correct!
b | (a) AB,BC · (b) AB,AD,BC,CD · (c) AB,AC,AD | Missing BD in (a): (BD)⁺ = {BD}→A→C = R!
c | (a) AB,BC,BD · (b) AB,AC,BC,CD · (c) AB,AC,AD | (AC)⁺ = {AC} ≠ R in (b)!
d | (a) AB,BC,BD · (b) AB,AD,BC,CD · (c) AB,AC,AD,AE | (AE)⁺ = {AE} ≠ R in (c)!
explain:
- (a) Essential={B}, B⁺={B}. Pairs: (AB)⁺=R, (BC)⁺=R, (BD)⁺=R.
- (b) Essential=∅, no singleton fires. Pairs: AB, BC, CD, AD all close to R; (AC)⁺={AC}, (BD)⁺={BD}.
- (c) Essential={A}, A⁺={A}. Pairs: AB, AC, AD close to R; (AE)⁺={AE} ≠ R.
```

## 3. All GATE PYQs (Q10–Q14)

```quiz
q: Q10 (GATE CSE 1999 Q1.24) — R(A,B,C,D,E,F): C→F, E→A, EC→D, A→B. Key for R?
a | CD | Missing essential attribute E.
*b | EC | Correct! Essential = {C, E}; (EC)⁺ = R.
c | AE | Missing essential attribute C.
d | AC | Missing essential attribute E.
explain:
- RHS = {A, B, D, F} ⇒ Essential = {C, E} (eliminates A, C, D immediately).
- (EC)⁺: C→F, E→A, EC→D, A→B ⇒ {A,B,C,D,E,F} = R ✓. Minimal since C⁺={CF}, E⁺={ABE}.
```

```quiz
q: Q11 (GATE CSE 2005 Q78) — R(A,B,C,D,E,H): A→B, BC→D, E→C, D→A. Candidate keys?
a | AE, BE | Both miss essential attribute H!
b | AE, BE, DE | All miss essential attribute H!
c | AEH, BEH, BCH | BCH misses essential attribute E!
*d | AEH, BEH, DEH | Correct! Essential = {E, H}; adding A, B, or D closes to R!
explain:
- RHS = {A, B, C, D} ⇒ Essential = {E, H} (eliminates A, B, C instantly).
- (EH)⁺ = {C, E, H} ≠ R. Adding A, B, or D yields full closure R for all 3 (minimal size 3).
```

```quiz
q: Q12 (GATE CSE 2014 S1 Q21) — R(E..N): EF→G, F→IJ, EH→KL, K→M, L→N. Key for R?
a | {E, F} | Misses essential attribute H!
*b | {E, F, H} | Correct! Essential = {E, F, H}; (EFH)⁺ = R.
c | {E, F, H, K, L} | Superkey only — NOT minimal (K, L determined by EH)!
d | {E} | Misses F and H!
explain:
- RHS = {G, I, J, K, L, M, N} ⇒ Essential = {E, F, H} (eliminates A & D).
- (EFH)⁺ = {E,F,H,G,I,J,K,L,M,N} = R ✓. Option C adds redundant K, L (classic SK vs CK distractor!).
```

```quiz
q: Q13 (GATE CSE 2014 S2 Q22 & Q21) — (1) STUDENTS has (Shankar, X) & (Shankar, 19); for (Name, Age) to be a key, X ≠ __?  (2) Max superkeys of R(E,F,G,H) with E as key?
*a | (1) 19   ·   (2) 8 | Correct!
b | (1) 19   ·   (2) 16 | With 1-attr key E in a 4-attr table, SKs = 2^(4−1) = 8 (not 2⁴ = 16)!
c | (1) 20   ·   (2) 8 | Duplicate pair (Shankar, 19) violates uniqueness, so X ≠ 19!
d | (1) 18   ·   (2) 7 | Empty/non-key subsets are excluded; 2³ = 8 subsets contain E!
explain:
- (1) If X = 19, both rows share identical key (Shankar, 19) — violating key uniqueness! So X ≠ 19 (NAT = 19).
- (2) For a single CK of size k in an n-attribute table, #superkeys = 2^(n−k) = 2^(4−1) = 8.
```

```quiz
q: Q14 (GATE 2002 Q2.25 & 2000 Q2.24) — (1) Instance R(ABC): (1,1,1), (1,1,0), (2,3,2), (2,3,2) proves?  (2) Instance R(XYZ): (1,4,2), (1,5,3), (1,6,3), (3,2,2) satisfies?
*a | (1) B ↛ C only   ·   (2) YZ → X and Y → Z | Correct!
b | (1) A → B and B ↛ C   ·   (2) YZ → X and Y → Z | Cannot prove A → B on the schema from one snapshot!
c | (1) B ↛ C only   ·   (2) XY → Z and Z → Y | Z → Y fails on Z=2 (Y=4,2) and Z=3 (Y=5,6)!
d | (1) A ↛ B and B ↛ C   ·   (2) XZ → Y and Y → X | A → B has zero violations in (1)!
explain:
- (1) Rows (1,1,1) and (1,1,0) share B=1 with C=1≠0 ⇒ proves B ↛ C on schema; A → B has no violation so nothing can be concluded about A → B.
- (2) All Y values {4,5,6,2} are distinct on the instance ⇒ both Y → Z and YZ → X are satisfied!
```

```summary
Completed all 14 drills & GATE PYQs for DBMS 5C with full explanations! Tap Short Note → to lock in the 1-page cheat sheet.
```
