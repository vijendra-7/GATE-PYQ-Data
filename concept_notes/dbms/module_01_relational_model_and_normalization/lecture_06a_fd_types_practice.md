## 1. Prime, Non-Prime & Essential Attributes (Q1–Q2)

Complete 1-to-1 practice deck covering **all 14 questions + 1 bonus subtlety** from `6A` (**15 standalone questions** with full step-by-step explanations).

```quiz
q: Q1 (P15) — R(A,B,C) with F = {A → B, B → C}. What are the Prime and Non-Prime attributes?
a | P = {A, B}, NP = {C} | B appears on the RHS of A → B and isn't needed with A; unique CK is {A}.
*b | P = {A}, NP = {B, C} | Correct! A is never on any RHS and A⁺ = {A, B, C} = R ⇒ unique CK is {A}.
c | P = {A, B, C}, NP = ∅ | B⁺ = {B, C} and C⁺ = {C} are not superkeys.
d | P = {C}, NP = {A, B} | C determines only {C}.
explain:
- Essential-attribute check: RHS attributes are {B, C}. Attribute A never appears on the RHS of any FD ⇒ A must belong to EVERY Candidate Key.
- Compute closure of {A}: A⁺ = {A} → {A, B} (via A → B) → {A, B, C} = R (via B → C).
- Since A⁺ = R and A has no smaller non-empty subset, {A} is the UNIQUE Candidate Key (every larger set containing A is a non-minimal superkey).
- Partition: Prime = {A} (in some CK); Non-Prime = {B, C} (in NO CK).
```

```quiz
q: Q2 (P18) — R(A,B,C) with F = {A → B, B → C, C → A}. How many Non-Prime attributes exist?
*a | 0 (all 3 are Prime) | Correct! A⁺ = B⁺ = C⁺ = R ⇒ CKs = {A}, {B}, {C} ⇒ every attribute is prime!
b | 1 | All three attributes form singleton CKs.
c | 2 | Check C⁺ = {C, A, B} and B⁺ = {B, C, A}.
d | 3 | Impossible — every non-empty relation has at least one CK!
explain:
- Test each singleton closure in the cycle A → B → C → A:
- A⁺ = {A, B, C} = R ⇒ {A} is a CK.
- B⁺ = {B, C, A} = R ⇒ {B} is a CK.
- C⁺ = {C, A, B} = R ⇒ {C} is a CK.
- Total Candidate Keys = 3 ({A}, {B}, {C}). Prime = {A} ∪ {B} ∪ {C} = {A, B, C}. Non-Prime = ∅ (count = 0).
trap: Because every attribute lies in at least ONE CK, none of them is non-prime — even though each individual CK has size 1!
```

## 2. Full, Partial & Validity Drills (Q3–Q6)

Schema for Q3–Q6: `R(A, B, C, D, E)` with `F = {CD → E, D → A, A → E}`.

```quiz
q: Q3 (P47) — On R(ABCDE), is CD → E a Full or Partial FD?
a | Full FD | D⁺ = {D, A, E} already contains E, so C can be dropped!
*b | Partial FD | Correct! Valid FD and proper subset D ⊂ CD determines E (D → E).
c | Invalid FD | (CD)⁺ = {A, C, D, E} contains E, so CD → E is valid.
d | Trivial FD | E ∉ {C, D}, so it is non-trivial.
explain:
- Step 1 — Validity check: (CD)⁺ = {C, D} → {C, D, E} (CD → E) → {A, C, D, E} (D → A). Since E ∈ (CD)⁺ and E ∉ CD, it is a valid non-trivial FD.
- Step 2 — Check proper subsets of LHS = {C, D}:
- C⁺ = {C} (misses E) · D⁺ = {D} → {D, A} (D → A) → {D, A, E} (A → E) ⇒ D → E holds!
- Because attribute C can be removed while keeping E functionally determined, CD → E is a Partial FD.
trap: CD is NOT a Candidate Key of R (its CK is BCD) — the general definition of Partial FD does NOT require LHS to be a CK!
```

```quiz
q: Q4 (P49) — Same schema (CD → E, D → A, A → E). Classify D → E:
*a | Full FD | Correct! Single-attribute LHS (|LHS| = 1) cannot drop any attribute.
b | Partial FD | No non-empty proper subset exists for a singleton LHS {D}.
c | Invalid FD | D → A → E derives D → E by transitivity.
d | Trivial FD | E ∉ {D}.
explain:
- Step 1 — Validity: From D → A and A → E, transitivity yields D → E (equivalently E ∈ D⁺ = {A, D, E}). Non-trivial since E ∉ {D}.
- Step 2 — Proper subset test: LHS = {D} has only 1 attribute, so no attribute can be removed from LHS while preserving D → E.
- Therefore D → E is a Full FD (every valid non-trivial FD with a single-attribute LHS is automatically Full!).
```

```quiz
q: Q5 (P50) — Same schema (CD → E, D → A, A → E). Classify BD → C:
a | Full FD | Validity first! Check (BD)⁺ before calling it Full.
b | Partial FD | Validity first! Check whether C ∈ (BD)⁺.
*c | Not a valid FD on R | Correct! (BD)⁺ = {A, B, D, E} lacks C — you cannot classify an invalid FD!
d | Trivial FD | C ∉ {B, D}.
explain:
- Always verify whether the FD actually HOLDS in F⁺ before asking "Full or Partial?"
- Compute closure of LHS = {B, D}: {B, D} → {A, B, D} (via D → A) → {A, B, D, E} (via A → E).
- No further FD fires, so (BD)⁺ = {A, B, D, E}. Notice C ∉ (BD)⁺!
- Therefore BD → C does NOT hold on R — it is invalid and cannot be labeled Full or Partial.
trap: Classic exam trap: jumping straight to "B⁺ lacks C and D⁺ lacks C, so it must be Full!" fails when the FD itself isn't even implied by F!
```

```quiz
q: Q6 (P52) — Same schema (CD → E, D → A, A → E). What is the unique Candidate Key?
a | CD | (CD)⁺ = {A, C, D, E} misses B!
b | BD | (BD)⁺ = {A, B, D, E} misses C!
*c | BCD | Correct! B, C, D never appear on any RHS, and (BCD)⁺ = {A, B, C, D, E} = R.
d | ABCD | Not minimal — A is redundant since D → A.
explain:
- Essential attributes: RHS attributes appearing in F are {A, E}. Attributes B, C, and D never appear on any RHS ⇒ every Candidate Key must contain {B, C, D}.
- Compute closure of {B, C, D}: {B, C, D} → {B, C, D, E} (CD → E) → {A, B, C, D, E} = R (D → A).
- Since {B, C, D} is already a superkey and all three attributes are essential (none can be dropped), {B, C, D} is the UNIQUE Candidate Key.
```

## 3. Codd's Schema & Non-CK LHS Drills (Q7–Q11)

Schema for Q7–Q9 (Codd Sec 2.4): `R(A, B, C, D, E, F)` with `ABC ↔ DE → F`, `AB → D`, `E → C`.

```quiz
q: Q7 (P57) — On Codd's schema, classify DE → C:
a | Full FD | Proper subset E ⊂ DE already determines C (E → C).
*b | Partial FD (RHS C is prime) | Correct! (DE)⁺ = R (valid) and E → C holds; prime RHS is allowed in a Partial FD!
c | Invalid FD | DE → ABC includes C.
d | Trivial FD | C ∉ {D, E}.
explain:
- Validity: (DE)⁺ = {D, E} → {D, E, F} (DE → F) → {A, B, C, D, E, F} = R (DE → ABC). Valid and non-trivial (C ∉ DE).
- Subset check on LHS = {D, E}: D⁺ = {D}; E⁺ = {C, E} contains C (via given E → C)!
- Since proper subset E ⊂ DE already determines C, DE → C is a Partial FD — even though C is a PRIME attribute (member of CK ABC).
trap: Partial FDs onto prime attributes are totally valid Partial FDs — they just do NOT violate 2NF!
```

```quiz
q: Q8 (P60) — On Codd's schema, classify E → C:
*a | Full FD | Correct! Singleton LHS {E} cannot drop any attribute.
b | Partial FD | Only one attribute on LHS — cannot be partial.
c | Invalid FD | E → C is explicitly given.
d | Trivial FD | C ∉ {E}.
explain:
- Validity: E → C is explicitly given in F, and C ∉ {E} (non-trivial).
- Subset check: LHS = {E} has size 1, so there is no non-empty proper subset to remove.
- Therefore E → C is a Full FD (it is the FD that MAKES DE → C partial, not a partial FD itself!).
```

```quiz
q: Q9 (P61) — On Codd's schema, classify ABC → D (and note ALL CKs):
a | Full FD; CKs = {ABC, DE} | AB → D holds, so C is redundant in ABC → D; also (ABE)⁺ = R!
*b | Partial FD; CKs = {ABC, DE, ABE} | Correct! AB → D makes ABC → D Partial (D prime), and ABE is a 3rd CK!
c | Invalid FD; CKs = {ABC, DE} | ABC → DE includes D.
d | Partial FD; CKs = {ABC, DE} only | Check (ABE)⁺: AB→D, E→C, DE→F ⇒ R (minimal 3rd CK)!
explain:
- Classify ABC → D: (ABC)⁺ = R (valid, D ∉ ABC). Proper subset AB has AB → D explicitly given ⇒ C is redundant ⇒ ABC → D is a Partial FD (D is prime, part of CK DE).
- Complete CK check (notice Codd's excerpt mentions ABC and DE, but there is a 3rd CK!):
- (ABE)⁺ = {A,B,E} → {A,B,D,E} (AB→D) → {A,B,C,D,E} (E→C) → {A,B,C,D,E,F} = R (DE→F).
- Check minimality of ABE: (AB)⁺ = {A,B,D}, (AE)⁺ = {A,C,E}, (BE)⁺ = {B,C,E} — none equals R!
- Therefore ALL Candidate Keys are {ABC, DE, ABE}. Prime = {A,B,C,D,E}; Non-Prime = {F}.
```

```quiz
q: Q10 (P62–63) — Given AB → C and A → C (valid), which statement is TRUE?
a | Both AB → C and A → C are Partial FDs | A → C has |LHS|=1, so A → C is Full.
b | AB → C is Full; A → C is Partial | Reversed! Proper subset A ⊂ AB gives A → C.
*c | AB → C is Partial; A → C is Full | Correct! AB → C drops B via A → C; singleton A → C is Full.
d | Neither is Partial | AB → C is definitely Partial.
explain:
- For AB → C: attribute B can be removed because proper subset {A} ⊂ {A, B} already determines C (A → C is given) ⇒ AB → C is a Partial FD.
- For A → C: LHS has only 1 attribute ({A}); nothing can be removed from LHS ⇒ A → C is a Full FD.
trap: Don't say "A → C is a partial dependency" in exams — say "A → C makes AB → C a partial dependency."
```

```quiz
q: Q11 (P65) — R(A,B,C,D,E) with CKs {AB, CD} and FD C → E. Is BC → E a Partial FD?
a | No — BC is not a Candidate Key | General Partial FD does NOT require LHS to be a CK!
*b | Yes — proper subset C ⊂ BC determines E | Correct! C → E implies BC → E (valid) and C ⊂ BC hits E.
c | No — E is a non-prime attribute | Non-prime RHS is totally allowed.
d | Invalid — BC does not determine E | By left augmentation, C → E ⇒ BC → E.
explain:
- Notice CKs are {AB} and {CD}, so BC is NOT a Candidate Key — yet C → E implies BC → E by left augmentation (so BC → E is valid and non-trivial).
- Check proper subset C ⊂ BC: C → E is explicitly given!
- Therefore all three hold: {C} → {E} is Full, {C, D} → {E} is Partial (via C → E), AND {B, C} → {E} is Partial (via C → E).
```

## 4. Transitive FD & Bonus Subtlety (Q12–Q15)

```quiz
q: Q12 (P78–79) — R(A,B,C) with F = {A → C}. Is AB → C a Transitive FD (under Korth's 5 rules)?
a | No — it is only a Partial FD | Partial and Transitive are NOT mutually exclusive!
*b | Yes — take β = {A} | Correct! All 5 Korth conditions hold — so AB → C is BOTH Partial and Transitive!
c | No — C is in AB | C is not in {A, B}.
d | No — A determines AB | A⁺ = {A, C} misses B, so A ↛ AB!
explain:
- Recall Korth's 5 conditions for α → A to be transitive: ∃ β such that (1) α → β, (2) β ↛ α, (3) β → A, (4) A ∉ α, (5) A ∉ β.
- Here α = {A, B} and target A = C. Validity: (AB)⁺ = {A, B, C} contains C ✓.
- Choose witness β = {A} and check all 5: (1) AB → A (trivial ✓); (2) A ↛ AB since A⁺ = {A, C} misses B ✓; (3) A → C (given ✓); (4) C ∉ {A, B} ✓; (5) C ∉ {A} ✓.
- Since all 5 hold, AB → C IS a Transitive FD — AND also a Partial FD (since A ⊂ AB gives A → C).
trap: Partial FDs on a CK are always transitive, whereas partial FDs on a non-CK superkey need not be (see Q15)!
```

```quiz
q: Q13 (P80) — R(A,B,C) with F = {A → C}. Is A → C a Transitive FD?
a | Yes — take β = {A} | Fails condition (2): A → A holds (violates β ↛ α)!
b | Yes — take β = {C} | Fails condition (5): target C ∉ β is violated!
*c | No — no subset β satisfies all 5 conditions | Correct! Every β ⊆ A⁺ = {A, C} fails at least one Korth condition.
d | Yes — take β = ∅ | ∅ does not determine C.
explain:
- Since condition (1) requires α → β, any candidate witness β must be a subset of A⁺ = {A, C}. Test all 4 subsets of {A, C}:
- β = ∅: fails (3) because ∅ ↛ C.
- β = {A}: fails (2) because A → A holds (violates β ↛ α).
- β = {C}: fails (5) because target C ∈ β (violates C ∉ β).
- β = {A, C}: fails both (2) (AC → A) and (5) (C ∈ AC).
- No valid β exists ⇒ A → C is NOT a Transitive FD (it is a direct Full FD).
```

```quiz
q: Q14 (P81) — R(A,B,C,D) with F = {A→B, B→C, C→D}. Classify A → D:
a | Partial FD only | |LHS|=1 cannot be Partial.
b | Transitive FD only (not Full) | Single-attribute LHS ⇒ Full FD automatically!
*c | BOTH Full FD and Transitive FD | Correct! Full (|LHS|=1) AND Transitive (β = {B} or {C}).
d | Neither Full nor Transitive | It satisfies both definitions.
explain:
- Validity: A⁺ = {A, B, C, D} contains D ⇒ A → D is valid and non-trivial.
- Full vs Partial: LHS = {A} is a singleton — no attribute can be dropped ⇒ Full FD.
- Transitive check (witness β = {B}): (1) A → B (given ✓); (2) B⁺ = {B, C, D} misses A ⇒ B ↛ A ✓; (3) B → D (B→C→D ✓); (4) D ∉ {A} ✓; (5) D ∉ {B} ✓. (Witness β = {C} also works identically!)
- Also by Codd's lemma, D ↛ A holds automatically (otherwise B → D and D → A would yield B → A, contradiction!).
```

```quiz
q: Q15 (Bonus) — On R(A,B,C) with F = {A → B, A → C}, why is AB → C Partial yet NOT Transitive?
a | Because C ∈ AB | C ∉ AB holds.
*b | Because A → AB breaks β ↛ α | Correct! AB is a non-CK superkey; only partial FDs on a CK are guaranteed transitive!
c | Because AB is a Candidate Key | A alone is the CK.
d | Because AB → C is trivial | C ∉ AB, so it is non-trivial.
explain:
- First, AB → C IS Partial because (AB)⁺ = {A, B, C} (valid) and proper subset A ⊂ AB gives A → C.
- Now check all subsets β ⊆ (AB)⁺ = {A, B, C} that exclude target C: {∅, {A}, {B}, {A, B}}.
- β = ∅ and β = {B}: B⁺ = {B} fails condition (3) (β ↛ C).
- β = {A}: A⁺ = {A, B, C} contains AB ⇒ A → AB, violating condition (2) (β ↛ α)!
- β = {A, B}: fails condition (2) (AB → AB).
- Therefore NO valid β exists — AB → C is Partial yet NOT Transitive!
trap: Do not overgeneralize Q12! Partial FD ⇒ Transitive FD holds ONLY when LHS is a Candidate Key (so proper subset β ⊂ CK forces β ↛ CK by minimality).
```

```summary
Completed all 15 questions for 6A with full step-by-step explanations! Tap Short Note → to lock in the 1-page cheat sheet.
```
