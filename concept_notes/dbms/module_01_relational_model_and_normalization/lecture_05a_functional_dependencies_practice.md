## 1. Schema vs Instance & Co-Existence (Q1–Q4)

Complete 1-to-1 practice deck covering **every question and exercise** from Lecture `5A` (**10 standalone questions** with full step-by-step explanations).

```quiz
q: Q1 (P39–48 — Ex 1 Part 1) — Instance R(A,B,C) has rows (0,2,4), (0,3,4), (1,3,5), (0,2,4). Which single-attribute FDs hold on the INSTANCE (and what about the SCHEMA)?
a | All 6 hold on both instance and schema | A→B, B→A, B→C, C→B are violated by this instance!
*b | Only A → C and C → A hold on the instance; neither can be guaranteed on the schema | Correct! The other 4 are definitely FALSE on the schema; A→C and C→A are "cannot say".
c | A → C and C → A definitely hold on the schema too | One satisfying snapshot NEVER proves a schema-level FD!
d | None of the 6 hold on the instance | Check A→C (0→4, 1→5) and C→A (4→0, 5→1) — zero violations!
explain:
- A → B: rows 1 & 2 share A=0 with B=2 ≠ 3 ⇒ Instance ✗, Schema ✗.
- B → A and B → C: rows 2 & 3 share B=3 with A=0 ≠ 1 and C=4 ≠ 5 ⇒ Instance ✗, Schema ✗.
- C → B: rows 1 & 2 share C=4 with B=2 ≠ 3 ⇒ Instance ✗, Schema ✗.
- A → C: 0→4, 1→5 ⇒ Instance ✓, Schema "cannot say" (future rows could break it).
- C → A: 4→0, 5→1 ⇒ Instance ✓, Schema "cannot say".
trap: Remember the asymmetry rule: Violated on 1 instance ⇒ definitely FALSE on schema · Satisfied ⇒ cannot say!
```

```quiz
q: Q2 (P64–65 — Co-Existence) — Given cid→title and title→dept, can (c1, database, 2010, cs), (c1, database, 2011, cs), and (c2, database, 2012, ee) co-exist?
a | Yes — c1 and c2 are different courses | title → dept does NOT depend on cid!
*b | No — violates title → dept | Correct! Both row 1 and row 3 have title = 'database', yet dept is 'cs' vs 'ee'!
c | No — violates cid → title | c1 maps to 'database' and c2 maps to 'database' (same cid always gives same title).
d | Yes — years 2010, 2011, 2012 are all distinct | Year is not on the LHS of title → dept.
explain:
- Check cid → title: c1 → database (rows 1 & 2 agree), c2 → database (row 3). Satisfied ✓.
- Check title → dept: rows 1 & 2 have ('database', 'cs'), row 3 has ('database', 'ee'). Same title, different dept ⇒ VIOLATED ✗!
- Therefore these three tuples cannot co-exist in any legal instance of the schema.
```

```quiz
q: Q3 (P68–70 — Ex 1 Part 2) — Same instance (0,2,4), (0,3,4), (1,3,5), (0,2,4). Test composite FDs AB → C, AC → B, BC → A:
*a | AB → C (✓), AC → B (✗), BC → A (✓) on the instance | Correct! AC = (0, 4) maps to both B = 2 and B = 3.
b | All three hold on the instance | AC=(0,4) gives B=2 (row 1) and B=3 (row 2) — violated!
c | AB → C (✗), AC → B (✓), BC → A (✓) | All (A,B) pairs (0,2), (0,3), (1,3) give unique C values.
d | Only BC → A holds on the instance | AB → C holds on the instance too!
explain:
- AB → C: (0,2)→4, (0,3)→4, (1,3)→5 (rows 1 & 4 identical) ⇒ Instance ✓ (Schema: cannot say).
- AC → B: rows 1 & 2 share AC = (0, 4), yet B = 2 ≠ 3 ⇒ Instance ✗, Schema ✗!
- BC → A: (2,4)→0, (3,4)→0, (3,5)→1 ⇒ Instance ✓ (Schema: cannot say).
```

```quiz
q: Q4 (P71–72 — 15-pt Drill) — R(A,B,C) rows: (1,2,3), (4,2,5), (6,2,3), (6,2,5), (7,8,9), (7,8,5). Which FDs are SATISFIED by this instance?
a | AB → C and A → B | AB → C fails on (6,2,3)&(6,2,5) and (7,8,9)&(7,8,5)!
*b | A → B and ABC → A only | Correct! C→A, BC→A, AB→C, and AB→AC all have violating pairs!
c | A → B, BC → A, and ABC → A | BC → A fails: (2,3) gives A=1,6 and (2,5) gives A=4,6!
d | C → A and AB → AC | C → A fails (C=3→1,6; C=5→4,6,7) and AB → AC fails on (6,2,3)&(6,2,5)!
explain:
- AB → C: ✗ — violated by (6,2,3)&(6,2,5) AND (7,8,9)&(7,8,5).
- A → B: ✓ — 1→2, 4→2, 6→2 (rows 3,4 agree), 7→8 (rows 5,6 agree).
- C → A: ✗ — C=3 gives A=1,6; C=5 gives A=4,6,7.
- BC → A: ✗ — BC=(2,3) gives A=1,6; BC=(2,5) gives A=4,6.
- ABC → A: ✓ — Trivial FD (A ⊆ ABC), always holds!
- AB → AC: ✗ — violated by (6,2,3)&(6,2,5) (AC=(6,3)≠(6,5)) and (7,8,9)&(7,8,5).
```

## 2. FD Types & Diagrammatic Notation (Q5–Q7)

```quiz
q: Q5 (P89–90) — On R(A,B,C,D), consider: 1. A→A  2. A→B  3. AB→AC  4. A→BC  5. A→AB  6. AB→CD  7. AB→A  8. ABCD→AB. Which are Non-Trivial FDs?
a | 2, 4, 6 only | Those are Completely Non-Trivial; 3 (AB→AC) and 5 (A→AB) are Non-Trivial too!
*b | 2, 3, 4, 5, 6 | Correct! Non-trivial requires only Y ⊈ X (overlap like A in AB→AC is allowed!).
c | 1, 7, 8 | Those three are TRIVIAL FDs (Y ⊆ X)!
d | All 8 are Non-Trivial | 1, 7, and 8 satisfy Y ⊆ X, so they are trivial.
explain:
- Trivial (Y ⊆ X): #1 (A→A), #7 (AB→A), #8 (ABCD→AB).
- Non-trivial with overlap (Y ⊈ X, X∩Y ≠ ∅): #3 (AB→AC, C∉AB), #5 (A→AB, B∉A).
- Completely non-trivial (X∩Y = ∅): #2 (A→B), #4 (A→BC), #6 (AB→CD).
- All non-trivial FDs = {2, 3, 4, 5, 6}.
trap: "Semi-Trivial FD" does NOT exist in standard DBMS textbooks!
```

```quiz
q: Q6 (P99–101) — Which definition accurately describes a Completely Non-Trivial FD (X → Y)?
a | None of these | One of the options matches Ullman's exact definition.
b | Y is a subset of X (Y ⊆ X) | That defines a Trivial FD.
*c | X ∩ Y = ∅ (LHS and RHS share no attributes) | Correct! Exact Ullman definition (e.g., title year → length).
d | Y is not a subset of X (Y ⊈ X) | That defines a general Non-Trivial FD (allows overlap like AB → AC).
explain:
- Compare all 3 set definitions:
- Trivial FD: Y ⊆ X (every RHS attr already in LHS).
- Non-Trivial FD: Y ⊈ X (at least one new attr on RHS; overlap allowed).
- Completely Non-Trivial FD: X ∩ Y = ∅ (completely disjoint LHS and RHS).
```

```quiz
q: Q7 (P111–112 — Ex 2) — In R(A,B,C,D,E,F,G), top bar links plain A,B to arrowed C,D,E,F,G; bottom bars link plain A→D, plain C→B, plain E→G. What are the FDs?
*a | AB → CDEFG, A → D, C → B, E → G | Correct! Plain stems = LHS, arrowed stems = RHS.
b | CDEFG → AB, D → A, B → C, G → E | Every arrow direction is reversed!
c | AB → CDEFG, AD → ∅, CB → ∅, EG → ∅ | Each bottom bar has one plain LHS stem and one arrowed RHS stem.
d | A → CDEFG, B → CDEFG, C → B, E → G | Plain A & B share the top bar, giving composite LHS AB (not separate A and B)!
explain:
- Rule (Elmasri & Navathe Fig. 14.3): plain vertical stems connect LHS attributes to the horizontal FD bar; arrowed stems point into RHS attributes.
- Top bar: plain {A, B} → arrowed {C, D, E, F, G} ⇒ AB → CDEFG.
- Bottom bars: A → D, C → B, and E → G.
```

## 3. Applied MCQs & GATE PYQ (Q8–Q10)

```quiz
q: Q8 (P113–115 — Apply) — For Apply(SSN, cName, state, date, major), what constraint does SSN, cName → date enforce?
a | A student can only apply to one college | Nothing restricts distinct cName values per SSN.
b | A student can apply to each college only once | Multiple majors at the same college (CS, AI, CDS) are allowed!
c | A student must apply to all colleges on the same date | Different colleges (IITB vs IISc) may have different dates.
*d | Every application from a student to a specific college must be on the same date | Correct! Same (SSN, cName) forces identical date.
explain:
- Read LHS (SSN, cName) as "one student + one college pair."
- Example: (Mohit, IITB, CS, 4 Apr), (Mohit, IITB, AI, 4 Apr), (Mohit, IITB, CDS, 4 Apr) are ALL valid (same date 4 Apr), and (Mohit, IISc, CS, 10 Apr) is valid (different college ⇒ different date ok).
- Inserting (Mohit, IITB, ME, 9 Apr) would VIOLATE SSN, cName → date!
```

```quiz
q: Q9 (P116–120 — Bounds) — R(A,B,C,D,E) with AB → C and CD → E. At most 3 distinct values each for A, B, and D. Max distinct values for E?
a | 3 | C is NOT capped at 3 — up to 9 (A,B) pairs can produce 9 distinct C values!
b | 9 | 9 is max |C|, not max |E| — still need to pair with D (≤ 3 values)!
*c | 27 | Correct! Max (A,B)=9 ⇒ max C=9 ⇒ max (C,D)=9×3=27 ⇒ max E=27!
d | 81 | 3⁴ = 81 trap: treats C as an independent 3-valued column rather than determined by (A,B).
explain:
- Step 1: Max distinct (A, B) pairs = 3 × 3 = 9. Since AB → C, each pair gives at most 1 value of C ⇒ max |C| = 9.
- Step 2: Max distinct (C, D) pairs = 9 × 3 = 27. Since CD → E, each pair gives at most 1 value of E ⇒ max |E| = 27.
- Cross-check: AB → C and CD → E imply ABD → E, so |E| ≤ |A|·|B|·|D| = 3³ = 27.
```

```quiz
q: Q10 (P75–80 — GATE CSE 2000 Q2.24) — Instance R(X,Y,Z): (1,4,2), (1,5,3), (1,6,3), (3,2,2). Which FDs are satisfied?
a | XY → Z and Z → Y | Z → Y fails: Z=2 maps to Y=4,2 and Z=3 maps to Y=5,6.
*b | YZ → X and Y → Z | Correct! All Y values {4,5,6,2} are unique ⇒ both Y → Z and YZ → X hold!
c | YZ → X and X → Z | X → Z fails: rows 1 & 2 share X=1 with Z=2 ≠ 3.
d | XZ → Y and Y → X | XZ → Y fails: rows 2 & 3 share XZ=(1,3) with Y=5 ≠ 6.
explain:
- Shortcut: inspect column Y = {4, 5, 6, 2} — every value is distinct!
- Any attribute set containing a unique column (like Y and YZ) trivially determines every other column in the instance ⇒ Y → Z and YZ → X both hold!
- Eliminate A (Z=2 gives Y=4,2), C (X=1 gives Z=2,3), and D (XZ=(1,3) gives Y=5,6).
```

```summary
Completed all 10 questions for DBMS 5A with full explanations! Tap Short Note → to lock in the 1-page FD cheat sheet.
```
