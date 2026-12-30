## 1. Closure, Rules & GATE 2006 Q70 (Q1–Q4)

Complete 1-to-1 practice deck covering **every unique drill and GATE PYQ** from Lecture `5B` (**14 standalone questions** with full step-by-step explanations).

```quiz
q: Q1 (P115–119 — GATE CSE 2006 Q70) — FDs: AB→CD, AF→D, DE→F, C→G, F→E, G→A. Which closure is FALSE?
a | {CF}⁺ = {ACDEFG} | TRUE: C→G, F→E, G→A, AF→D yield {A,C,D,E,F,G}.
b | {BG}⁺ = {ABCDG} | TRUE: G→A and AB→CD yield {A,B,C,D,G}.
*c | {AF}⁺ = {ACDEFG} | Correct (FALSE)! {AF}⁺ = {A, D, E, F} — B, C, and G are unreachable!
d | {AB}⁺ = {ABCDG} | TRUE: AB→CD and C→G yield {A,B,C,D,G}.
explain:
- Notice B never appears on any RHS ⇒ only sets containing B can include B in their closure.
- Trace {AF}⁺: {A, F} → {A, D, F} (AF → D) → {A, D, E, F} (F → E). Stop — no remaining FD has LHS ⊆ {A, D, E, F}.
- Verify others: {CF} → {C,F,G} → {C,E,F,G} → {A,C,E,F,G} → {A,C,D,E,F,G} ✓ · {BG} → {A,B,G} → {A,B,C,D,G} ✓ · {AB} → {A,B,C,D} → {A,B,C,D,G} ✓.
```

```quiz
q: Q2 (P133–135) — In relation R, if X⁺ equals the entire attribute set R, what is X guaranteed to be?
a | Candidate Key | Needs minimality too — e.g., {sid, sname}⁺ = R is a SK, not a CK!
*b | Superkey | Correct! X⁺ = R is the exact definition of a Superkey.
c | Primary Key | PK is a designer-chosen CK — cannot guarantee minimality or choice.
d | Foreign Key | An FK references another table's key and need not determine R.
explain:
- X⁺ = R means X functionally determines every attribute in R — so X never repeats across two distinct tuples of any legal instance ⇒ Superkey.
- Counterexample against A: in Student(sid PK, sname, marks), {sid, sname}⁺ = R, so it is a Superkey, NOT a Candidate Key (not minimal).
```

```quiz
q: Q3 (P152 — Exam Sheet) — R(A,B,C,G,H,I) with A→BCG, BC→GH, B→G, G→A, C→I. Find Candidate Keys & total number of Superkeys:
*a | CKs = {A}, {B}, {G} · 56 Superkeys | Correct! 2⁶ − 2³ = 64 − 8 = 56 subsets contain at least one of A, B, or G!
b | CKs = {A}, {G} · 48 Superkeys | B → G → A reaches R too — {B} is a 3rd singleton CK!
c | CKs = {A}, {B}, {G} · 48 Superkeys | Count = 64 − (subsets of {C,H,I}) = 64 − 8 = 56!
d | CKs = {A}, {B}, {C}, {G} · 60 Superkeys | C⁺ = {C, I} ≠ R.
explain:
- Compute singleton closures:
- A⁺: A→BCG, C→I, BC→GH ⇒ {A,B,C,G,H,I} = R ✓ (CK)
- B⁺: B→G → A → R ✓ (CK)
- G⁺: G→A → R ✓ (CK)
- C⁺ = {C,I}, H⁺ = {H}, I⁺ = {I}, and (CHI)⁺ = {C,H,I} ≠ R.
- Total Superkeys = subsets containing ≥ 1 of {A, B, G} = 2⁶ − 2³ = 64 − 8 = 56.
```

```quiz
q: Q4 (P167 — GATE CSE 1994 Q3.7) — An instance of R(A,B,C) has distinct values for attribute A. Can you conclude A is a Candidate Key for R?
a | Yes — distinct values prove A is a key | A key must hold across ALL possible legal instances, not just one!
*b | No — one instance cannot guarantee schema-level uniqueness | Correct! Future tuples could duplicate A.
explain:
- A Candidate Key is a schema-level integrity constraint holding over EVERY legal instance.
- Seeing distinct values in one snapshot proves only that A is unique *right now* — never that future inserts won't duplicate A.
```

## 2. Practice Sheet P155 & Online Quizzes P160–P161 (Q5–Q9)

```quiz
q: Q5 (P155.1) — R(ABCDE) with A→B, BC→E, ED→A. Find ALL Candidate Keys:
*a | ACD, BCD, CDE | Correct! Essential = {C, D}; adding A, B, or E gives all 3 CKs.
b | ACD, BCD only | (CDE)⁺: ED→A, A→B ⇒ R — CDE is a 3rd CK!
c | CD only | (CD)⁺ = {C, D} ≠ R.
d | ADE, BCE, CDE | Missing essential attributes C & D in the first two!
explain:
- Essential attributes (absent from RHS {A, B, E}): C and D ⇒ every CK contains CD.
- (CD)⁺ = {C, D} ≠ R. Test 3-attribute supersets:
- (ACD)⁺: A→B ⇒ {A,B,C,D}; BC→E ⇒ R ✓
- (BCD)⁺: BC→E ⇒ {B,C,D,E}; ED→A ⇒ R ✓
- (CDE)⁺: ED→A ⇒ {A,C,D,E}; A→B ⇒ R ✓
- All 3 are minimal CKs: ACD, BCD, CDE.
```

```quiz
q: Q6 (P155.2) — R(ABCDEF) with F = {A→BC, E→ABC, F→CD, CD→BEF}. Find ALL Candidate Keys:
a | AD, AF only | E → ABC puts A on the RHS (A is NOT essential!), and F⁺ = R directly!
*b | F, AD, CD, DE | Correct! Four CKs — {F} alone is a 1-attribute CK!
c | F, AD, CD only | (DE)⁺: E→ABC ⇒ {A,B,C,D,E}; CD→BEF ⇒ R ✓ (DE is minimal!)
d | AD, CD, DE only | F⁺: F→CD ⇒ {C,D,F}; CD→BEF ⇒ {B,C,D,E,F}; E→ABC ⇒ R ✓!
explain:
- Essential attributes: RHS covers {A, B, C, D, E, F} — ALL 6 attributes appear on RHS (zero essential attrs!).
- Singletons: F⁺ = {C,D,F} → {B,C,D,E,F} → R ✓ (CK = {F}!). Others: A⁺={ABC}, B⁺={B}, C⁺={C}, D⁺={D}, E⁺={ABCE}.
- Pairs (without F): (AD)⁺: A→BC, CD→BEF ⇒ R ✓ · (CD)⁺: CD→BEF, E→ABC ⇒ R ✓ · (DE)⁺: E→ABC, CD→BEF ⇒ R ✓.
- Remaining pairs without F: (AB), (AC), (AE), (BC), (BD), (BE), (CE) — none reaches {D, F}!
- Verified all 4 CKs: F, AD, CD, DE.
```

```quiz
q: Q7 (P155.3) — Are S₁ = {A→B, A→C, CD→E, B→D} and S₂ = {A→BC, AD→E, DB→B, A→D} equivalent?
a | Yes — S₁ ≡ S₂ | Check B⁺ and (CD)⁺ under S₂!
*b | No — S₁ covers S₂, but S₂ does NOT cover S₁ | Correct! Under S₂, B⁺ = {B} lacks D and (CD)⁺ = {C,D} lacks E!
c | No — S₂ covers S₁, but S₁ does NOT cover S₂ | Exactly reversed!
d | No — neither covers the other | Under S₁, A⁺ = {A,B,C,D,E}, so S₁ implies every FD in S₂!
explain:
- Check S₁ ⇒ S₂: under S₁, A⁺ = {A,B,C,D,E} (covers A→BC, AD→E, A→D), and DB→B is trivial ⇒ S₁ ⇒ S₂ holds ✓.
- Check S₂ ⇒ S₁: under S₂, B⁺ = {B} (misses D for B→D!) and (CD)⁺ = {C, D} (misses E for CD→E!) ⇒ S₂ ⇏ S₁ ✗.
- Therefore NOT equivalent.
```

```quiz
q: Q8 (P160) — R(A,B,C,D,E) with AB→C, AE→D, D→B. Which pair is a key?
a | AB | Missing essential attribute E (never on RHS).
b | AC | Missing essential attribute E.
c | AD | Missing essential attribute E.
*d | AE | Correct! Essential = {A, E}; (AE)⁺ = R!
explain:
- Essential attributes: RHS set is {B, C, D}. Missing: A and E (immediately eliminates AB, AC, AD!).
- Trace (AE)⁺: AE→D ⇒ {A,D,E}; D→B ⇒ {A,B,D,E}; AB→C ⇒ {A,B,C,D,E} = R ✓.
- Proper subsets: A⁺ = {A}, E⁺ = {E} ⇒ AE is a Candidate Key!
```

```quiz
q: Q9 (P161) — R(ABCDEFG): AB→C, CD→E, EF→G, FG→E, DE→C, BC→A. Which option is a key?
*a | BDEF | Correct! Essential = {B,D,F}; (BDEF)⁺ = R! (All 4 CKs: ABDF, BCDF, BDEF, BDFG.)
b | ADFG | Missing essential attribute B!
c | ACDF | Missing essential attribute B!
d | BCDE | Missing essential attribute F!
explain:
- Essential attributes: RHS set is {A, C, E, G}. Missing: B, D, F ⇒ every CK must contain {B, D, F} (eliminates b, c, d immediately!).
- (BDF)⁺ = {B, D, F} ≠ R.
- Trace (BDEF)⁺: EF→G ⇒ {B,D,E,F,G}; DE→C ⇒ {B,C,D,E,F,G}; BC→A ⇒ {A,B,C,D,E,F,G} = R ✓!
- Only proper subset containing {B,D,F} is {B,D,F} itself (not SK) ⇒ BDEF is a CK!
```

## 3. Problem 3 (P164) & Remaining GATE PYQs (Q10–Q14)

```quiz
q: Q10 (P164.1) — R(A,B,C,D) with AB→C, C→D, D→A. Find ALL Candidate Keys:
*a | AB, BC, BD | Correct! Essential = {B}; adding A, C, or D closes to R!
b | AB, BC only | (BD)⁺: D→A, AB→C ⇒ R — BD is a 3rd CK!
c | AB, CD, BD | CD lacks essential attribute B!
d | B only | B⁺ = {B} ≠ R.
explain:
- Essential attribute: RHS = {A, C, D} ⇒ B must be in every CK. B⁺ = {B} ≠ R.
- (AB)⁺: AB→C, C→D ⇒ R ✓ · (BC)⁺: C→D, D→A ⇒ R ✓ · (BD)⁺: D→A, AB→C ⇒ R ✓.
- All 3 CKs: AB, BC, BD.
```

```quiz
q: Q11 (P164.2 & .3) — (a) R(ABCD): AB→C, BC→D, CD→A, AD→B.  (b) R(ABCDE): AB→C, C→D, D→B, D→E. Respectively, CKs are:
*a | (a) AB, AD, BC, CD  ·  (b) AB, AC, AD | Correct!
b | (a) AB, AC, BC, CD  ·  (b) AB, AC, AE | (AC)⁺={AC} fails (a); (AE)⁺={AE} fails (b)!
c | (a) ABCD  ·  (b) AB, AC, AD | Pairs already close to R in (a)!
d | (a) AB, AD, BC, CD  ·  (b) AB, AC, AD, AE | (AE)⁺ = {A, E} ≠ R!
explain:
- Part (a): No essential attribute; no singleton fires. Check pairs: (AB)⁺=R, (BC)⁺=R, (CD)⁺=R, (AD)⁺=R; while (AC)⁺={A,C} and (BD)⁺={B,D}. Every triple contains one of {AB, AD, BC, CD}.
- Part (b): Essential = {A} (A⁺={A}). Pairs with A: (AB)⁺=R (C→D→E), (AC)⁺=R (C→D→B,E), (AD)⁺=R (D→B,E; AB→C); while (AE)⁺={A,E} ≠ R!
```

```quiz
q: Q12 (P162 — GATE CSE 1999 Q1.24) — R(A,B,C,D,E,F) with C→F, E→A, EC→D, A→B. Which is a key?
a | CD | Missing essential attribute E (never on RHS).
*b | EC | Correct! Essential = {C, E}; (EC)⁺ = R!
c | AE | Missing essential attribute C (never on RHS).
d | AC | Missing essential attribute E (never on RHS).
explain:
- Essential attributes: RHS = {A, B, D, F} ⇒ missing C and E (immediately eliminates A, C, D!).
- Trace (EC)⁺: C→F, E→A, EC→D ⇒ {A,C,D,E,F}; A→B ⇒ {A,B,C,D,E,F} = R ✓.
- Proper subsets: C⁺={C,F}, E⁺={A,B,E} ≠ R ⇒ EC is a Candidate Key!
```

```quiz
q: Q13 (P163 — GATE CSE 2005 Q78) — R(A,B,C,D,E,H) with A→B, BC→D, E→C, D→A. Candidate keys?
a | AE, BE | Both lack essential attribute H!
b | AE, BE, DE | All lack essential attribute H!
c | AEH, BEH, BCH | BCH lacks essential attribute E — (BCH)⁺ = {A,B,C,D,H} ≠ R.
*d | AEH, BEH, DEH | Correct! Essential = {E, H}; adding A, B, or D gives all 3 CKs.
explain:
- Essential attributes: RHS = {A, B, C, D} ⇒ missing E and H (eliminates A, B, C immediately!).
- (EH)⁺ = {C, E, H} ≠ R.
- Add A, B, D: (AEH)⁺ = R (E→C, A→B, BC→D) · (BEH)⁺ = R (E→C, BC→D, D→A) · (DEH)⁺ = R (E→C, D→A, A→B).
```

```quiz
q: Q14 (P165 — GATE CSE 2002 Q2.25) — From instance R(A,B,C): (1,1,1), (1,1,0), (2,3,2), (2,3,2), what can we conclude about the SCHEMA?
a | A → B and B → C | B → C is violated by (1,1,1) & (1,1,0); A → B cannot be proven from 1 instance!
b | A → B and B ↛ C | We can NEVER conclude A → B holds on the schema from one snapshot!
*c | B does not functionally determine C (B ↛ C) | Correct! Only violations prove schema facts!
d | A ↛ B and B ↛ C | No violation exists for A → B, so we cannot say A ↛ B!
explain:
- Rows (1, 1, 1) and (1, 1, 0) share B = 1 yet differ on C (1 ≠ 0) ⇒ proves B ↛ C on schema R!
- A → B has zero violations in this instance ⇒ we can conclude NEITHER A → B NOR A ↛ B on the schema!
```

```summary
Completed all 14 questions & GATE PYQs for DBMS 5B with full explanations! Tap Short Note → to lock in the 1-page cheat sheet.
```
