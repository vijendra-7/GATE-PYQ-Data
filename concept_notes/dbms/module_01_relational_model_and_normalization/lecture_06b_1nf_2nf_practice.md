## 1. 1NF & Ex 15.2 (Q1–Q2)

Complete 1-to-1 practice deck covering **all 22 unique questions & sub-questions** from `6B` (`0` skipped, `0` grouped) with full step-by-step explanations.

```quiz
q: Q1 (P9 — Korth) — Roll numbers like CS0012 / EE1127 where queries slice the first 2 characters for dept. Is it in 1NF?
a | Yes — strings are always atomic | Atomicity depends on how the domain is used by queries!
*b | No — NOT atomic as used | Correct! Extracting substrings (dept code) treats the value as composite, violating 1NF.
c | Only if it is a Primary Key | PK status doesn't change atomicity.
d | Yes — every SQL column is always 1NF | Multi-valued or parsed composite values violate 1NF.
explain:
- Definition of 1NF: every attribute domain must be atomic — elements are indivisible units.
- Strings are normally atomic if compared and stored as a single whole token (e.g., looking up 'CS0012').
- Here, queries split 'CS0012' into 'CS' (department) + '0012' (number), treating the value as composite rather than indivisible.
- Therefore, under that usage, the roll-number domain is NOT atomic ⇒ schema violates 1NF.
trap: In the formal relational model, all domains are assumed atomic by definition, making every pure relation trivially 1NF.
```

```quiz
q: Q2 (P25–27 — Ex 15.2) — R(A,B,C,D,E): A → B, BC → E, ED → A. CKs and 2NF status?
*a | CKs = {ACD, BCD, CDE} · In 2NF (NP = ∅) | Correct! C, D absent from RHS; all 5 attrs prime ⇒ 2NF by C1.
b | CK = {CD} · NOT in 2NF | (CD)⁺ = {C, D} ≠ R.
c | CKs = {ACD, BCD, CDE} · NOT in 2NF | Zero non-prime attributes ⇒ trivially in 2NF!
d | CKs = {ADE, BCE} · In 2NF | Missing essential attributes C & D in each pair.
explain:
- Essential attributes: RHS attributes are {A, B, E}. Neither C nor D appears on any RHS ⇒ CD must belong to EVERY CK.
- Test CD: (CD)⁺ = {C, D} ≠ R (no FD fires). Add one attribute from {A, B, E}:
- (ACD)⁺: A→B ⇒ {A,B,C,D}; BC→E ⇒ {A,B,C,D,E} = R ✓ (CK)
- (BCD)⁺: BC→E ⇒ {B,C,D,E}; ED→A ⇒ {A,B,C,D,E} = R ✓ (CK)
- (ECD)⁺: ED→A ⇒ {A,C,D,E}; A→B ⇒ {A,B,C,D,E} = R ✓ (CK)
- Any 4- or 5-attr set containing CD is a proper superset of one of these ⇒ not minimal.
- Check 2NF: Prime = {A,B,C,D,E}, Non-Prime = ∅ ⇒ IN 2NF by Sufficient Condition C1!
trap: Slide P27 has a handwritten slip writing "BCB" instead of BCD — the correct CK set is {ACD, BCD, CDE}.
```

## 2. Practice Q1(a)–(d) & Unique Q5(a) (Q3–Q7)

Note: In `6B`, `Q5(b) = Q1(d)`, `Q5(c) = Q1(c)`, and `Q5(d) = Q1(a)` — every unique schema is solved below!

```quiz
q: Q3 (P32 — Q1a/Q5d) — R(ABCD): A→C, B→A, A→D, AD→C. CKs & 2NF?
*a | CK = {B} · In 2NF (by C2) | Correct! B absent from RHS, B⁺ = R; singleton CK ⇒ no proper subset can violate 2NF!
b | CK = {B} · NOT in 2NF | A → C has non-prime LHS A, NOT a proper subset of CK {B}!
c | CKs = {A, B} · In 2NF | A⁺ = {A, C, D} misses B.
d | CKs = {AB} · NOT in 2NF | AB is not minimal since B⁺ = R.
explain:
- Essential attributes: RHS attributes are {A, C, D}. Attribute B never appears on any RHS ⇒ B must be in every CK.
- Compute closure of {B}: {B} → {A, B} (B → A) → {A, B, C, D} = R (A → C, A → D).
- Therefore {B} is the UNIQUE Candidate Key (size 1). Prime = {B}, Non-Prime = {A, C, D}.
- Check 2NF: Every CK is a single attribute (only proper subset is ∅) ⇒ IN 2NF instantaneously by Sufficient Condition C2!
```

```quiz
q: Q4 (P29 — Q1b) — R(ABCD): C→D, CD→A, AB→C, BD→A. CKs & 2NF?
a | CKs = {AB, BC} · NOT in 2NF | (BD)⁺ = {B, D, A, C} = R too! All 4 attrs are prime.
*b | CKs = {AB, BC, BD} · In 2NF (by C1) | Correct! B absent from RHS; NP = ∅ ⇒ 2NF trivially!
c | CK = {B} · In 2NF | B⁺ = {B} ≠ R.
d | CKs = {AB, BC, BD} · NOT in 2NF | With NP = ∅, 2NF can never be violated.
explain:
- Essential attribute: RHS attributes are {A, C, D}. B never appears on any RHS ⇒ every CK contains B.
- B⁺ = {B} ≠ R. Test all pairs containing B:
- (AB)⁺: AB→C ⇒ {A,B,C}; C→D ⇒ {A,B,C,D} = R ✓ (CK)
- (BC)⁺: C→D ⇒ {B,C,D}; CD→A ⇒ {A,B,C,D} = R ✓ (CK)
- (BD)⁺: BD→A ⇒ {A,B,D}; AB→C ⇒ {A,B,C,D} = R ✓ (CK)
- Prime = {A, B, C, D}, Non-Prime = ∅ ⇒ IN 2NF by Sufficient Condition C1!
```

```quiz
q: Q5 (P30 — Q1c/Q5c) — R(ABCD): A→D, C→A, D→B, AC→B. CKs & 2NF?
*a | CK = {C} · In 2NF (by C2) | Correct! C absent from RHS, C⁺ = {C, A, D, B} = R; singleton CK ⇒ 2NF!
b | CK = {C} · NOT in 2NF | A → D and D → B have non-prime LHS; singleton CK guarantees 2NF.
c | CKs = {A, C} · In 2NF | A⁺ = {A, D, B} misses C.
d | CK = {AC} · NOT in 2NF | Not minimal since C⁺ = R.
explain:
- Essential attribute: RHS attributes are {A, B, D}. C never appears on any RHS ⇒ every CK contains C.
- Compute C⁺: {C} → {A, C} (C → A) → {A, C, D} (A → D) → {A, B, C, D} = R (D → B).
- Therefore {C} is the UNIQUE Candidate Key (size 1). Prime = {C}, Non-Prime = {A, B, D}.
- Check 2NF: No composite CK ⇒ IN 2NF instantaneously by Sufficient Condition C2! (A → D and D → B are NP → NP, allowed in 2NF.)
```

```quiz
q: Q6 (P31 — Q1d/Q5b) — R(ABCD): BD→C, AB→D, AC→B, BD→A. CKs & 2NF?
a | CKs = {AB, AC} · NOT in 2NF | (BD)⁺ = {A, B, C, D} = R too — D is prime!
*b | CKs = {AB, AC, BD} · In 2NF (by C1) | Correct! All 4 attrs appear in at least one CK (NP = ∅) ⇒ 2NF!
c | CKs = {AB, AC, BD} · NOT in 2NF | NP = ∅ ⇒ guaranteed 2NF!
d | CKs = {AD, BC, CD} · In 2NF | (AD)⁺={AD}, (BC)⁺={BC}, (CD)⁺={CD}.
explain:
- Essential attributes: RHS set is {A, B, C, D} — none missing. No singleton fires any FD (all LHS have size 2).
- Test all 6 pairs:
- (AB)⁺: AB→D ⇒ {A,B,D}; BD→C ⇒ R ✓ (CK)
- (AC)⁺: AC→B ⇒ {A,B,C}; AB→D ⇒ R ✓ (CK)
- (BD)⁺: BD→C, BD→A ⇒ R ✓ (CK)
- (AD)⁺ = {A,D}, (BC)⁺ = {B,C}, (CD)⁺ = {C,D} (none is SK; every triple contains one of AB, AC, BD).
- Prime = {A, B, C, D}, Non-Prime = ∅ ⇒ IN 2NF by Sufficient Condition C1!
```

```quiz
q: Q7 (P65 — Q5a) — R(ABCD): C→B, BC→A, A→C, BD→A. CKs & 2NF?
a | CKs = {AD, BD} · NOT in 2NF | (CD)⁺ = {C, D, B, A} = R too — C is prime!
*b | CKs = {AD, BD, CD} · In 2NF (by C1) | Correct! D absent from RHS; NP = ∅ ⇒ 2NF!
c | CK = {D} · In 2NF | D⁺ = {D} ≠ R.
d | CKs = {AD, BD, CD} · NOT in 2NF | Zero non-prime attributes ⇒ guaranteed 2NF!
explain:
- Essential attribute: RHS set is {A, B, C}. D never appears on any RHS ⇒ every CK contains D.
- D⁺ = {D} ≠ R. Test all pairs containing D:
- (AD)⁺: A→C ⇒ {A,C,D}; C→B ⇒ {A,B,C,D} = R ✓ (CK)
- (BD)⁺: BD→A ⇒ {A,B,D}; A→C ⇒ {A,B,C,D} = R ✓ (CK)
- (CD)⁺: C→B ⇒ {B,C,D}; BC→A ⇒ {A,B,C,D} = R ✓ (CK)
- Prime = {A, B, C, D}, Non-Prime = ∅ ⇒ IN 2NF by Sufficient Condition C1!
trap: Slide P65 accidentally drops the word "no" and writes "non prime attribute" — it means "NO non-prime attribute ⇒ in 2NF."
```

## 3. Schema & Diagram Drills (Q8–Q13)

```quiz
q: Q8 (P33–36 — Invoice) — R(inv_no, line_no, prod_no, prod_desc, qty): AB→CDE, C→D. Is R in 2NF?
a | No — C → D violates 2NF | C is non-prime, NOT a proper subset of CK AB!
*b | Yes — C → D is NP → NP (allowed in 2NF) | Correct! CK = {AB}, A⁺ = {A}, B⁺ = {B} ⇒ no partial dep on AB.
c | No — composite CK cannot be 2NF | Converse of C2 is FALSE!
d | Yes — because NP = ∅ | NP = {C, D, E} is non-empty.
explain:
- Map columns: A=inv_no, B=line_no, C=prod_no, D=prod_desc, E=qty.
- Essential attributes: RHS set is {C, D, E} ⇒ A, B never appear on RHS. (AB)⁺ = {A,B,C,D,E} = R ⇒ unique CK = {AB}.
- Prime = {A, B}; Non-Prime = {C, D, E}.
- Proper subsets of CK {AB}: A⁺ = {A} (no NP attr), B⁺ = {B} (no NP attr). So AB → C, AB → D, AB → E are ALL Full FDs!
- Dependency C → D (prod_no → prod_desc) has non-prime LHS C, so it is NOT a partial dependency on CK AB ⇒ R IS in 2NF! (It is a 3NF violation, covered next.)
```

```quiz
q: Q9 (P37–40, P58–60) — R(ABCD): AB → CD, B → C (CK = AB). Which statement is TRUE?
a | B → C is a Partial FD | Singleton LHS B → C is a Full FD!
*b | B → C is Full; AB → C is Partial (NOT 2NF) | Correct! B ⊂ AB hits non-prime C, violating 2NF.
c | R is in 2NF | Proper subset B → C hits non-prime C ⇒ NOT 2NF.
d | C is a prime attribute | Only CK is AB; C and D are non-prime.
explain:
- Essential attributes: RHS set is {C, D}, so neither A nor B appears on any RHS ⇒ A, B are essential. (AB)⁺ = {A,B,C,D} = R ⇒ unique CK = {AB}.
- Prime = {A, B}; Non-Prime = {C, D}.
- Check proper subset {B} ⊂ {A, B}: B⁺ = {B, C} contains non-prime C ⇒ R is NOT in 2NF!
- Crucial terminology: B → C itself is a FULL FD (|LHS| = 1). It violates 2NF because it makes CK → C (i.e., AB → C) a PARTIAL FD.
```

```quiz
q: Q10 (P50–52) — R(A..H) with key = (A,B,C) and B → F (F non-prime). 2NF status?
a | In 2NF — B → F is Full | B is a proper subset of CK ABC and F is non-prime!
*b | NOT in 2NF — ABC → F is a Partial FD | Correct! B ⊂ ABC determines non-prime F (though B → F itself is Full).
c | In 2NF — F is prime | Prompt specifies F is non-prime.
d | Cannot determine without other FDs | One violation suffices to prove NOT 2NF!
explain:
- Given CK = (A, B, C), non-prime attribute F, and valid non-trivial FD B → F.
- Since {B} is a proper subset of CK {A, B, C} and F is non-prime, we have a direct 2NF violation: (proper subset of CK) → (non-prime).
- Equivalently, ABC → F is a partial dependency on CK ABC (while B → F itself is a Full FD because |LHS| = 1).
- One violating dependency immediately proves R is NOT in 2NF — no other FDs can undo it!
```

```quiz
q: Q11 (P53–56) — R(ABCDE): E → A, C → B, AB → D. CKs & 2NF?
a | CK = {AB} · NOT in 2NF | (AB)⁺ = {A, B, D} misses C and E!
*b | CK = {CE} · NOT in 2NF (C→B & E→A violate) | Correct! C, E absent from RHS; NP={A,B,D}; both C→B and E→A break 2NF!
c | CK = {CE} · In 2NF | Proper subsets C→B and E→A determine non-prime attrs.
d | CKs = {CE, AB} · NOT in 2NF | AB misses C and E.
explain:
- Step 1 — Essential attributes: RHS set is {A, B, D}. Neither C nor E appears on any RHS ⇒ every CK contains CE.
- (CE)⁺: C→B ⇒ {B,C,E}; E→A ⇒ {A,B,C,E}; AB→D ⇒ {A,B,C,D,E} = R ⇒ unique CK = {CE}.
- Prime = {C, E}; Non-Prime = {A, B, D}.
- Step 2 — Proper subsets of CK {CE}:
- C⁺ = {B, C} hits non-prime B (makes CE → B partial — VIOLATES 2NF!).
- E⁺ = {A, E} hits non-prime A (makes CE → A partial — VIOLATES 2NF!).
- Therefore R is NOT in 2NF.
```

```quiz
q: Q12 (P61–63) — R(C1..C5): C1→C2, C4→C5, C1C3→C2C4C5. What violates 2NF?
a | Both C1→C2 and C4→C5 | C4 is non-prime — C4→C5 is NP→NP (allowed in 2NF).
*b | C1 → C2 only (CK = C1C3) | Correct! Proper subset C1 ⊂ C1C3 hits non-prime C2.
c | C4 → C5 only | C4 is not a subset of CK C1C3.
d | Nothing — R is in 2NF | C1 → C2 violates 2NF!
explain:
- Step 1 — Essential attributes: C1 and C3 never appear on any RHS. (C1C3)⁺ = {C1,C2,C3,C4,C5} = R ⇒ unique CK = {C1, C3}.
- Prime = {C1, C3}; Non-Prime = {C2, C4, C5}.
- Step 2 — Check proper subsets of CK {C1, C3}:
- Method 1 (Partial FD): C1C3 → C2 is partial because C1 → C2 holds (VIOLATES 2NF!).
- Method 2 (Subset → NP): C1 ⊂ C1C3 determines non-prime C2 (VIOLATES 2NF!).
- C4 → C5 is NP → NP (C4 is NOT part of any CK), so it is NOT a 2NF violation.
```

```quiz
q: Q13 (P69–70) — R(ABCD): AB ↔ CD, B → D. CKs & 2NF?
a | CKs = {AB, CD} · NOT in 2NF | B→D makes AB→D partial, yet D is PRIME (and BC is a 3rd CK)!
*b | CKs = {AB, BC, CD} · In 2NF (NP = ∅) | Correct! All attrs prime ⇒ 2NF despite partial FD!
c | CKs = {B, CD} · In 2NF | B⁺ = {B, D} ≠ R.
d | CKs = {AB, BC} · NOT in 2NF | (CD)⁺ = R too, and NP = ∅!
explain:
- Check singletons: A⁺={A}, B⁺={B,D}, C⁺={C}, D⁺={D} — none equals R.
- Check pairs:
- (AB)⁺ = {A,B,C,D} = R (via AB → CD) ✓ (CK)
- (CD)⁺ = {A,B,C,D} = R (via CD → AB) ✓ (CK)
- (BC)⁺: B → D gives {B, C, D}, then CD → AB gives {A, B, C, D} = R ✓ (CK — easy to miss!)
- All 4 attributes {A, B, C, D} are Prime ⇒ Non-Prime = ∅!
- Even though B → D makes AB → D a Partial FD, D is a PRIME attribute ⇒ 2NF IS satisfied!
trap: Notice how easy it is to miss the 3rd CK BC when B → D lets BC reconstruct CD!
```

## 4. All 5 True/False Quantifier Traps (Q14–Q18)

```quiz
q: Q14 (P74–75) — T/F: "R is in 2NF iff SOME non-prime attribute is fully dep on all CKs."
a | TRUE | Needs ALL non-prime attributes, not just "some"!
*b | FALSE | Correct! One non-prime attr violating 2NF makes the entire relation NOT 2NF.
explain:
- Counterexample: R(ABCD) with CK = AB, AB → CD, B → C.
- Here non-prime D IS fully dependent on all CKs (AB), yet non-prime C is NOT (since B → C)!
- Because "some" allows one bad non-prime attribute to slip through, the statement is FALSE — it must say "EVERY / ALL non-prime attributes."
```

```quiz
q: Q15 (P76–77) — T/F: "R is in 2NF iff ALL non-prime attributes are fully dep on ALL CKs."
*a | TRUE | Correct! Exact formal definition of 2NF (assuming 1NF).
b | FALSE | Both universal quantifiers ("ALL NP" and "ALL CKs") match 2NF exactly.
explain:
- Both quantifiers must be universal ("ALL"):
- For every non-prime attribute y ∈ NP, and for every Candidate Key K of R, K → y must be a Full Functional Dependency.
- Equivalently, no proper subset of any CK determines any non-prime attribute (assuming 1NF).
```

```quiz
q: Q16 (P78–79) — T/F: "R is in 2NF iff ALL non-prime attributes are fully dep on SOME CK."
a | TRUE | Counterexample: AB→CD, BC→AD, A→D (CKs={AB,BC}, D is full on BC yet partial on AB!).
*b | FALSE | Correct! D must be fully dependent on EVERY CK, not just one of them!
explain:
- Counterexample: R(ABCD) with F = {AB → CD, BC → AD, A → D}.
- Candidate Keys: {AB} and {BC}. Prime = {A, B, C}; Non-Prime = {D}.
- On CK {BC}: B⁺ = {B}, C⁺ = {C} ⇒ D IS fully dependent on BC!
- On CK {AB}: A⁺ = {A, D} ⇒ A → D holds ⇒ D is PARTIALLY dependent on AB!
- Therefore R is NOT in 2NF, disproving the "some CK" statement!
```

```quiz
q: Q17 (P83–84) — T/F: "R is in 2NF iff ALL PRIME attributes are fully dep on all CKs."
a | TRUE | 2NF constrains NON-PRIME attributes, not prime attributes!
*b | FALSE | Correct! Codd P90 has prime C partial on DE and prime D partial on ABC, yet IS in 2NF.
explain:
- 2NF places its full-dependency requirement strictly on NON-PRIME attributes — NOT prime attributes!
- Counterexample (Codd, see Q19): R(ABCDEF) with ABC ↔ DE → F, AB → D, E → C.
- Prime attribute C is NOT fully dependent on CK DE (since E → C), and prime D is NOT fully dependent on CK ABC (since AB → D).
- Yet non-prime F IS fully dependent on every CK ({ABC, DE, ABE}), so R IS in 2NF!
```

```quiz
q: Q18 (P85–88) — T/F: "R is in 2NF iff ALL non-prime attributes are fully dep on ALL SUPERKEYS."
a | TRUE | Counterexample: R(ABCD), AB→CD, C→D (CK=AB, in 2NF, yet superkey ABC→D is partial!).
*b | FALSE | Correct! In 2NF definitions, "key" strictly means Candidate Key, never Superkey!
explain:
- Counterexample: R(ABCD) with F = {AB → CD, C → D}.
- Unique CK = {AB} (A⁺ = {A}, B⁺ = {B}). Non-Prime = {C, D}. No proper subset of AB hits C or D ⇒ R IS in 2NF!
- Now take proper SUPERKEY ABC: C ⊂ ABC already determines D (C → D) ⇒ ABC → D is a Partial FD!
- Requiring full dependence on ALL superkeys falsely rejects almost every valid 2NF relation — always check Candidate Keys only!
```

## 5. Codd, CLASS, Elmasri 14.3.5 & NP→P Proof (Q19–Q22)

```quiz
q: Q19 (P90 — Codd) — R(A..F): ABC↔DE→F, AB→D, E→C. Is R in 2NF?
*a | Yes — NP = {F} is fully dep on all 3 CKs {ABC, DE, ABE} | Correct! Prime partial FDs (C on DE, D on ABC) do NOT violate 2NF!
b | No — E → C makes DE → C partial | C is prime — allowed in 2NF!
c | No — AB → D makes ABC → D partial | D is prime — allowed in 2NF!
d | No — F is partially dep on ABC | No proper subset of ABC, DE, or ABE determines F.
explain:
- All Candidate Keys: {ABC, DE, ABE} (note: ABE⁺ = {A,B,E,D,C,F} = R with AB⁺={ABD}, AE⁺={ACE}, BE⁺={BCE}).
- Prime = {A, B, C, D, E}; Non-Prime = {F}.
- Test every proper subset of all 3 CKs for F:
- From ABC: AB⁺={ABD}, AC⁺={AC}, BC⁺={BC} — none contains F!
- From DE: D⁺={D}, E⁺={CE} — none contains F!
- From ABE: AB⁺={ABD}, AE⁺={ACE}, BE⁺={BCE} — none contains F!
- Therefore F is fully dependent on EVERY CK ⇒ R IS in 2NF! (Partial FDs to prime C and D are legal in 2NF.)
```

```quiz
q: Q20 (P96–97 — CLASS) — CLASS(STUID, COURSE#, STUNAME, FACID, SCHED, ROOM, GRADE). 2NF?
a | Yes — all non-prime attrs depend on full CK | STUID→STUNAME and COURSE#→FACID,SCHED,ROOM violate 2NF!
*b | No — both STUID and COURSE# determine NP attrs | Correct! Proper subsets of CK (STUID, COURSE#) hit STUNAME, FACID, SCHED, ROOM.
c | Yes — NP→NP only | STUID and COURSE# are prime (parts of the CK).
d | No — GRADE depends only on COURSE# | GRADE requires both (STUID, COURSE#); the other 4 attrs cause the violation.
explain:
- Given FDs: {STUID, COURSE#} → {STUNAME, FACID, SCHED, ROOM, GRADE}, COURSE# → {FACID, SCHED, ROOM}, STUID → STUNAME.
- Unique CK = (STUID, COURSE#). Prime = {STUID, COURSE#}; Non-Prime = {STUNAME, FACID, SCHED, ROOM, GRADE}.
- Proper subset {STUID} determines non-prime STUNAME ⇒ violation!
- Proper subset {COURSE#} determines non-prime FACID, SCHED, ROOM ⇒ violation!
- Only GRADE is fully dependent on (STUID, COURSE#). Therefore CLASS is NOT in 2NF.
```

```quiz
q: Q21 (P98 — Elmasri 14.3.5) — On EMP_PROJ, classify {Ssn, Pnumber} → Hours and → Ename:
a | Both Full FDs | Ssn → Ename holds alone!
b | Both Partial FDs | Neither Ssn nor Pnumber alone determines Hours.
*c | Hours is Full; Ename is Partial | Correct! Neither Ssn nor Pnumber gives Hours, while Ssn → Ename gives Ename.
d | Hours is Partial; Ename is Full | Reversed!
explain:
- Schema EMP_PROJ(Ssn, Pnumber, Hours, Ename, Pname, Plocation) with CK = {Ssn, Pnumber}.
- Test {Ssn, Pnumber} → Hours: neither Ssn alone (employee works on multiple projects) nor Pnumber alone (project has multiple employees) determines Hours ⇒ Full FD.
- Test {Ssn, Pnumber} → Ename: removing Pnumber leaves Ssn → Ename, which still holds ⇒ Partial FD (and violates 2NF since Ename is non-prime!).
```

```quiz
q: Q22 (P100–107) — Can purely non-prime A determine prime B (A → B) in ANY relation schema?
a | Yes in 1NF | Even in 1NF, augmenting with X (where XB is a CK) makes XA a superkey!
b | Yes in 2NF | NP→NP and P→P are allowed; NP→P is mathematically impossible.
*c | No — IMPOSSIBLE in ANY schema | Correct! Proof by contradiction: A would have to belong to some CK, contradicting non-prime!
d | Only if A is unique | If A were unique, A itself would be a CK (prime)!
explain:
- Proof by contradiction: Suppose purely non-prime set A determines prime attribute B (A → B).
- Since B is prime, some CK has the form XB (with B ∉ X). Since A is purely non-prime, A ∩ XB = ∅.
- Augment A → B with X ⇒ XA → XB. Since XB → R, transitivity gives XA → R ⇒ XA is a superkey!
- Every superkey contains a CK K ⊆ XA. K cannot be a subset of X (else K ⊂ XB, contradicting minimality of XB).
- Therefore K must contain at least one attribute from A — making it PRIME! Contradiction ∎
trap: Compare all 3 edge types: NP → NP is allowed (2NF), P → P is allowed (2NF), but NP → P is impossible in EVERY schema!
```

```summary
Completed all 22 unique questions for 6B with full step-by-step explanations! Tap Short Note → to lock in the 1-page 1NF/2NF cheat sheet.
```
