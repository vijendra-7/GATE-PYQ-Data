### Q1 · Lossless vs Lossy Instance Check on R(A, B, C)
```quiz
q: Given relation instance R(A, B, C) = {(a1, b1, c1), (a1, b2, c2)}, compare D1 = {R1(A, C), R2(B, C)} and D2 = {R1(A, B), R2(A, C)} under natural join.
*a | D1 recovers R exactly (2 tuples); D2 produces 4 tuples (2 spurious) | Correct! Joining D1 on C gives exact matches; joining D2 on A pairs every b with every c.
b | Both D1 and D2 recover R exactly (2 tuples) | In D2, both tuples share a1, creating a Cartesian product on B and C.
c | D1 produces 4 tuples (2 spurious); D2 recovers R exactly (2 tuples) | You have D1 and D2 swapped; C is unique per tuple in R, whereas A is always a1.
d | Both D1 and D2 produce 4 tuples (2 spurious) | D1 joins on C where c1 and c2 are distinct across the two rows.
explain: D1 projections: R1(A,C)={(a1,c1),(a1,c2)}, R2(B,C)={(b1,c1),(b2,c2)}.
- R1 ⋈ R2 on C yields {(a1,b1,c1),(a1,b2,c2)} = R (no spurious tuples on this instance).
- D2 projections: R1(A,B)={(a1,b1),(a1,b2)}, R2(A,C)={(a1,c1),(a1,c2)}.
- R1 ⋈ R2 on A yields {(a1,b1,c1),(a1,b1,c2),(a1,b2,c1),(a1,b2,c2)} — (a1,b1,c2) and (a1,b2,c1) are spurious tuples!
trap: A single instance matching R under natural join does NOT guarantee schema-level losslessness for all instances; only a single instance with spurious tuples suffices to prove lossiness.
```

### Q2 · Binary Lossless Test — R(A, B, C, D)
```quiz
q: Let R = (A, B, C, D) with F = {A → BC}. Is the decomposition into R1 = (A, B, C) and R2 = (A, D) lossless under F?
*a | Yes, lossless — R1 ∩ R2 = {A} and A → R1 ∈ F+ | Correct! A+ = {A, B, C} = R1, so A is a superkey of R1.
b | Yes, lossless — R1 ∩ R2 = {A} and A → R2 ∈ F+ | A+ = {A, B, C} does NOT contain D.
c | No, lossy — A is not a superkey of R | A doesn't need to be a superkey of R; being a superkey of R1 OR R2 suffices.
d | No, lossy — attribute D is not preserved | R1 ∪ R2 = {A, B, C} ∪ {A, D} = {A, B, C, D} = R.
explain: Check attribute preservation: R1 ∪ R2 = {A, B, C, D} = R.
- Compute R1 ∩ R2 = {A}.
- Compute A+ under F = {A → BC}: A+ = {A, B, C}.
- Since R1 ⊆ A+ (i.e., A → R1 ∈ F+), the binary decomposition is lossless.
```

### Q3 · Exercise 1(a) — R(A, B, C, D, E) Binary Decomposition
```quiz
q: Let R = {A, B, C, D, E} and F = {A → BC, CD → E, B → D, E → A}. Is R1 = {A, B, C}, R2 = {A, D, E} a lossless-join decomposition?
*a | Yes, lossless — R1 ∩ R2 = {A}, and A+ = {A, B, C, D, E} | Correct! A is a superkey of R1 (and R2), so A → R1 and A → R2 both hold.
b | Yes, lossless — only because A → R1 (not A → R2) | A+ actually contains E too via CD → E, so A is a superkey of both R1 and R2!
c | No, lossy — neither R1 nor R2 is determined by A | Applying A → BC, B → D, CD → E gives all 5 attributes.
d | Invalid — attribute preservation fails | R1 ∪ R2 = {A, B, C, D, E} = R.
explain: R1 ∪ R2 = ABCDE = R; R1 ∩ R2 = {A}.
- Start A+ = {A}.
- A → BC ⇒ {A, B, C}.
- B → D ⇒ {A, B, C, D}.
- CD → E ⇒ {A, B, C, D, E}.
- Since A+ covers R1 (and R2), (R1 ∩ R2 → R1) ∈ F+ ⇒ Lossless.
trap: Don't stop computing A+ at {A, B, C, D}; CD → E adds E too.
```

### Q4 · Exercise 1(b) — R(A, B, C, D, E) Binary Decomposition
```quiz
q: Let R = {A, B, C, D, E} and F = {A → BC, CD → E, B → D, E → A}. Is R1 = {A, B, C}, R2 = {C, D, E} a lossless-join decomposition?
a | Yes, lossless — C determines E via CD → E | CD → E requires D as well as C; C alone determines nothing.
b | Yes, lossless — C is in both relations and D is in R2 | Having a shared attribute isn't enough; that attribute set must be a superkey of R1 or R2.
*c | No, lossy — R1 ∩ R2 = {C} and C+ = {C} | Correct! C is neither a superkey of R1 nor of R2.
d | Invalid — attribute preservation fails | R1 ∪ R2 = {A, B, C, D, E} = R.
explain: R1 ∪ R2 = ABCDE = R; R1 ∩ R2 = {C}.
- Check F = {A → BC, CD → E, B → D, E → A}: no FD has LHS ⊆ {C}.
- Therefore C+ = {C}. Neither R1 = {A, B, C} nor R2 = {C, D, E} is a subset of {C}.
- Both (C → R1) and (C → R2) fail ⇒ Lossy.
```

### Q5 · Non-Additive Join Property — Part Da
```quiz
q: For R(A1, A2, A3, A4, A5) and F = {A1 → A4, A4 → A5, A3 → A4}, does Da = {R1(A1, A2), R2(A3, A4, A5)} have the non-additive join property? (Ignore omitted attributes in each sub-part.)
a | Yes — R1 ∩ R2 determines R1 | The intersection R1 ∩ R2 is empty (∅), and no FD has empty LHS.
b | Yes — R1 ∩ R2 determines R2 | The intersection R1 ∩ R2 is empty (∅).
*c | No (lossy) — R1 ∩ R2 = ∅, so neither R1 nor R2 is determined | Correct! Disjoint tables produce a Cartesian product when joined.
d | Indeterminate — Chase is required for binary joins | Binary intersection test is exact (necessary and sufficient) for k = 2.
explain: R1 ∩ R2 = {A1, A2} ∩ {A3, A4, A5} = ∅.
- ∅+ = ∅.
- Neither R1 ⊆ ∅ nor R2 ⊆ ∅ ⇒ Lossy (lacks the non-additive join property).
trap: Disjoint subrelations without a constant/trivial dependency determining an entire side always form a Cartesian product and are lossy.
```

### Q6 · Non-Additive Join Property — Part Db
```quiz
q: For R(A1, A2, A3, A4, A5) and F = {A1 → A4, A4 → A5, A3 → A4}, does Db = {R1(A3, A4), R2(A4, A5)} have the non-additive join property? (Ignore absent attributes A1, A2; just test the join between R1 and R2.)
*a | Yes (lossless) — R1 ∩ R2 = {A4} and A4+ = {A4, A5} ⊇ R2 | Correct! A4 is a superkey of R2, so A4 → R2 holds.
b | Yes (lossless) — A4 is a superkey of R1 | A3 is not in A4+ = {A4, A5}; A4 is a superkey of R2, not R1.
c | No (lossy) — A4 does not determine A3 | Only ONE side (R1 or R2) needs to be determined by R1 ∩ R2.
d | No (lossy) — because A4 → A5 is transitive | Transitivity doesn't matter; A4 directly implies A5!
explain: R1 ∩ R2 = {A4}.
- Under F = {A1 → A4, A4 → A5, A3 → A4}, compute A4+ = {A4, A5}.
- Since R2 = {A4, A5} ⊆ A4+, (R1 ∩ R2 → R2) ∈ F+ ⇒ Lossless join between R1 and R2.
```

### Q7 · Non-Additive Join Property — Part Dc
```quiz
q: For R(A1, A2, A3, A4, A5) and F = {A1 → A4, A4 → A5, A3 → A4}, does Dc = {R1(A1, A5), R2(A4, A5)} have the non-additive join property? (Ignore absent attributes A2, A3; just test the join between R1 and R2.)
a | Yes (lossless) — A5 determines A4 | F has A4 → A5, NOT A5 → A4! FDs are one-directional.
b | Yes (lossless) — A1 → A4 → A5 connects R1 and R2 | Common attribute is A5, and A5+ = {A5}.
*c | No (lossy) — R1 ∩ R2 = {A5}, and A5+ = {A5} | Correct! A5 is neither a superkey of R1 nor of R2.
d | Yes (lossless) — A4A5 is a superkey of R2 | The test uses R1 ∩ R2 = {A5}, not R2 itself.
explain: R1 ∩ R2 = {A5}.
- Check FDs with LHS ⊆ {A5}: none.
- So A5+ = {A5}, which covers neither R1 = {A1, A5} nor R2 = {A4, A5} ⇒ Lossy.
trap: Never reverse an FD arrow! A4 → A5 does not imply A5 → A4.
```

### Q8 · Non-Additive Join Property — Part Dd
```quiz
q: For R(A1, A2, A3, A4, A5) and F = {A1 → A4, A4 → A5, A3 → A4}, does Dd = {R1(A1, A2, A3), R2(A1, A2, A5)} have the non-additive join property? (Ignore absence of A4; just test the join between R1 and R2.)
*a | Yes (lossless) — R1 ∩ R2 = {A1, A2} and (A1, A2)+ = {A1, A2, A4, A5} ⊇ R2 | Correct! A1 → A4 → A5 makes {A1, A2} a superkey of R2.
b | Yes (lossless) — {A1, A2} is a superkey of R1 | A3 ∉ (A1, A2)+; it covers R2, not R1.
c | No (lossy) — A4 is missing from both R1 and R2 | Even though A4 is not stored in R1 or R2, A1 → A4 and A4 → A5 still hold in F+ (so A1 → A5 holds!).
d | No (lossy) — {A1, A2} does not determine A3 | Only R1 OR R2 needs to be determined, not both.
explain: R1 ∩ R2 = {A1, A2}.
- Compute (A1, A2)+ under F: {A1, A2} → {A1, A2, A4} (A1 → A4) → {A1, A2, A4, A5} (A4 → A5).
- R2 = {A1, A2, A5} ⊆ (A1, A2)+ ⇒ (R1 ∩ R2 → R2) ∈ F+ ⇒ Lossless join!
trap: A hidden intermediate attribute (A4) can still bridge an FD chain (A1 → A4 → A5) in F+!
```

### Q9 · Non-Binary Lossless Join — Cyclic FDs on R(A, B, C, D)
```quiz
q: Consider schema R = ABCD, D = {R1 = AB, R2 = BC, R3 = CD} subjected to F = {A → B, B → C, C → D, D → A}. Is D lossless or lossy?
*a | Lossless — confirmed by both Successive Combining and Chase | Correct! Every attribute closure is ABCD, so R1+R2 → ABC and ABC+R3 → ABCD.
b | Lossy — pairwise intersections are single attributes | Single attributes B and C are candidate keys here!
c | Lossy — Successive Combining stalls on R2 | R1∩R2 = B → R1,R2 and R12∩R3 = C → R12,R3.
d | Indeterminate — D → A breaks the chain | D → A completes the cycle, making every attribute a candidate key.
explain: Successive Combining:
- R1(AB) ∩ R2(BC) = {B}. B+ = {A, B, C, D} ⊇ R1, R2 ⇒ merge into R12(ABC).
- R12(ABC) ∩ R3(CD) = {C}. C+ = {A, B, C, D} ⊇ R3 ⇒ merge into R123(ABCD) = R ⇒ Lossless.
- Chase confirmation: init R1=(a1,a2,b13,b14), R2=(b21,a2,a3,b24), R3=(b31,b32,a3,a4).
- B→C (R1,R2 agree on a2): R1 gets a3.
- C→D (R1,R2,R3 agree on a3): R1,R2 get a4. R1=(a1,a2,a3,a4) ⇒ Lossless.
```

### Q10 · 4-Way Non-Binary Decomposition — R(A, B, C, D, E, H)
```quiz
q: Consider R(ABCDEH) with FDs {A → B, A → C, E → C, D → EH, AH → D}. The decomposition into R1(ABC), R2(EC), R3(AHD), and R4(DEH) is:
*a | Lossless (confirmed by Successive Combining and Chase) | Correct! Combine R1+R3 → R13(ABCDH), R2+R4 → R24(CDEH), then R13+R24 → ABCDEH.
b | Lossy — R1 and R2 share only C, which is not a key | Pair R1 with R3 and R2 with R4 instead!
c | Lossy — R13 and R24 share CDH, which fails to determine R13 | Check R24: (CDH)+ = CDEH ⊇ R24!
d | Invalid — attribute B is missing | B is present in R1(ABC); union covers all 6 attributes ABCDEH.
explain: Check attribute preservation: R1 ∪ R2 ∪ R3 ∪ R4 = ABCDEH = R.
- Step 1: R1(ABC) ∩ R3(AHD) = {A}. A+ = {A, B, C} ⊇ R1 ⇒ merge to R13(ABCDH).
- Step 2: R2(EC) ∩ R4(DEH) = {E}. E+ = {E, C} ⊇ R2 ⇒ merge to R24(CDEH).
- Step 3: R13(ABCDH) ∩ R24(CDEH) = {C, D, H}. (CDH)+ = {C, D, E, H} (via D → EH) ⊇ R24 ⇒ merge to R1324(ABCDEH) = R ⇒ Lossless.
- Chase cross-check: R1, R3 agree on A=a1 ⇒ R3 gets B,C (via A→BC); R3, R4 agree on D=a4 ⇒ R3 gets E (via D→EH) ⇒ R3 has all 6 a-entries!
```

### Q11 · GATE IT 2008 | Q61 — Lossless & Dependency Preservation
```quiz
q: Let R(A, B, C, D) be a relational schema with the following functional dependencies: A → B, B → C, C → D and D → B. The decomposition of R into (A, B), (B, C), (B, D)
*a | gives a lossless join, and is dependency preserving | Correct! Both R1∩R2=B and R12∩R3=B cover the joined sides, and C→B (F2) + B→D (F3) imply C→D.
b | gives a lossless join, but is not dependency preserving | Although C→D isn't inside one table, C→B holds in (B,C) and B→D holds in (B,D)!
c | does not give a lossless join, but is dependency preserving | Successive Combining and Chase both verify a lossless join.
d | does not give a lossless join and is not dependency preserving | Both properties hold.
explain: Dependency Preservation:
- R1(AB): F1 = {A → B}.
- R2(BC): F2 = {B → C, C → B} (since C → D and D → B imply C → B ∈ F+).
- R3(BD): F3 = {B → D, D → B} (since B → C and C → D imply B → D ∈ F+).
- Check F = {A→B, B→C, C→D, D→B} against F1 ∪ F2 ∪ F3: A→B ∈ F1, B→C ∈ F2, D→B ∈ F3, and C+ under F1∪F2∪F3 = {C, B, D} ⇒ C→D implied! Dependency preserving = YES.
- Lossless (Successive Combining): R1(AB)∩R2(BC)={B}, B+={B,C,D}⊇R2 → R12(ABC); R12∩R3(BD)={B}, B+⊇R3 → R123(ABCD).
- Lossless (Chase): init R1=(a1,a2,b13,b14), R2=(b21,a2,a3,b24), R3=(b31,a2,b33,a4). B→C sets C=a3 in R1,R3; C→D sets D=a4 in R1,R2 ⇒ R1=(a1,a2,a3,a4) ⇒ Lossless.
trap: Always project F+, not just the raw FDs in F! Checking raw F alone falsely makes C → D look lost.
```

### Q12 · Open Practice — R(A, B, C, D) Non-Binary Partition D1
```quiz
q: Consider the schema R = ABCD, subjected to FDs F = {A → B, B → C}, and the non-binary partition D1 = {R1 = ACD, R2 = AB, R3 = BC}. Which statement is true?
*a | D1 is lossless and dependency preserving | Correct! R1+R2 → ABCD (via A→B, B→C) and F2={A→B}, F3={B→C}.
b | D1 is lossless, but not dependency preserving | Both A → B (in AB) and B → C (in BC) are directly inside subrelations!
c | D1 is lossy, but dependency preserving | R1 ∩ R2 = {A} and A+ = {A, B, C} ⊇ R2, so R1 ∪ R2 = ABCD covers R3 too.
d | D1 is lossy and not dependency preserving | Both properties hold!
explain: Lossless (Successive Combining):
- R1(ACD) ∩ R2(AB) = {A}. A+ = {A, B, C} ⊇ R2(AB) ⇒ merge to R12(ABCD).
- R12(ABCD) ∩ R3(BC) = {B, C} = R3 ⇒ merge to R123(ABCD) = R ⇒ Lossless.
- Chase cross-check: init R1=(a1,b12,a3,a4), R2=(a1,a2,b23,b24), R3=(b31,a2,a3,b34). Apply A→B (R1,R2 agree on a1): R1 gets B=a2 ⇒ R1=(a1,a2,a3,a4).
- Dependency Preservation: F1(ACD)={A→C}, F2(AB)={A→B}, F3(BC)={B→C}. Clearly F1∪F2∪F3 covers F = {A→B, B→C}.
```

### Q13 · Counterexample — Successive Combining Fails, Chase Succeeds!
```quiz
q: For R = {A, B, C, D, E}, F = {A → C, B → C, C → D, DE → C, CE → A}, and DECOMP = {R1={A,D}, R2={A,B}, R3={B,E}, R4={C,D,E}, R5={A,E}}, what do Successive Combining and the Chase Algorithm output?
a | Both output Lossless | All disjoint branches of Successive Combining get stuck before reaching R!
b | Both output Lossy | Chase transforms R3 into all a-entries via b-symbol chaining.
*c | Successive Combining gets stuck (inconclusive/"lossy"), while Chase proves Lossless | Correct! Only Chase catches the hidden link A→C, B→C, C→D, DE→C, CE→A.
d | Successive Combining outputs Lossless, while Chase outputs Lossy | Impossible — Successive Combining is sound (never gives a false lossless)!
explain: Successive Combining closures: A+=ACD, B+=BCD, C+=CD, D+=D, E+=E, (DE)+=ACDE, (CE)+=ACDE.
- Out of 10 initial pairs, only (R1,R2)→R12(ABD) and (R1,R5)→R15(ADE) are valid.
- Branch R12(ABD): fails with R4(D), R3(B), and R5(A, since A+=ACD misses B,E).
- Branch R15(ADE): fails with R2(A), R3(E); merges with R4(DE)→R145(ACDE), which then fails with R2(A) and R3(E). Stuck!
- Chase Algorithm:
  1. Init: R1=(a1,b12,b13,a4,b15), R2=(a1,a2,b23,b24,b25), R3=(b31,a2,b33,b34,a5), R4=(b41,b42,a3,a4,a5), R5=(a1,b52,b53,b54,a5).
  2. A→C (R1,R2,R5 agree on a1): b13=b23=b53 ← b13.
  3. B→C (R2,R3 agree on a2): b33 ← b13.
  4. C→D (R1,R2,R3,R5 agree on b13; R1 has a4): b24,b34,b54 ← a4.
  5. DE→C (R3,R4,R5 agree on a4,a5; R4 has a3): replace b13 ← a3 everywhere (R1,R2,R3,R5).
  6. CE→A (R3,R4,R5 agree on a3,a5; R5 has a1): b31,b41 ← a1.
  7. R3 is now (a1,a2,a3,a4,a5) ⇒ LOSSLESS!
trap: A failed Successive Combining run never proves lossiness. Always switch to Chase with distinct b_{ij} symbols.
```

### Q14 · Chase Mechanics Walkthrough — R(A, B, C, D, E)
```quiz
q: Given R(A, B, C, D, E) decomposed into R1(AB), R2(AC), R3(BCD), R4(ACDE) with F = {A → C, B → E, E → D}, what happens when you run the Chase Algorithm to termination?
a | Lossless — R1 turns into all a-entries | R1 still holds b15 in column E after all FDs finish.
b | Lossless — R4 turns into all a-entries | R4 never matches any row on B, so b42 stays.
*c | Lossy — R1 becomes (a1, a2, a3, a4, b15), and no row has all a-entries | Correct! B→E links R1,R3 via b15, E→D upgrades R1.D to a4, then no FD applies.
d | Lossy — table makes zero changes from the initial setup | A→C changes R1.C to a3, B→E links R1.E and R3.E to b15, and E→D sets R1.D to a4.
explain: Initial tableau: R1=(a1,a2,b13,b14,b15), R2=(a1,b22,a3,b24,b25), R3=(b31,a2,a3,a4,b35), R4=(a1,b42,a3,a4,a5).
- Apply A→C (R1,R2,R4 agree on a1): b13 ← a3.
- Apply B→E (R1,R3 agree on a2): b35 ← b15.
- Apply E→D (R1,R3 agree on b15; R3 has a4): b14 ← a4.
- Re-check all 3 FDs: no further change! R1 has b15, R2 has b22/b24/b25, R3 has b31/b15, R4 has b42 ⇒ Lossy.
trap: Notice R4 has E=a5, while R1,R3 have E=b15 — E→D does NOT force E symbols to match backwards!
```

### Q15 · Binary Decomposition Checked by Both Methods — R(A, B, C, D)
```quiz
q: Assume R = ABCD, and F = {A → B, B → C, C → D}. Evaluate the decomposition D = {ABC, CD} for lossless join.
*a | Lossless — C → CD holds (and R1 becomes all a-entries in Chase) | Correct! R1∩R2 = {C}, C+ = {C,D} ⊇ R2.
b | Lossless — C → ABC holds | C+ = {C,D} does not include A or B.
c | Lossy — C is not a key of R | C only needs to be a superkey of R1 or R2, not R.
d | Lossy — Chase fails to change R1 | C→D forces R1's D cell to become a4.
explain: Binary test: R1∩R2 = {C}. C+ = {C, D} ⊇ R2(CD) ⇒ Lossless.
- Chase test: init R1=(a1,a2,a3,b14), R2=(b21,b22,a3,a4).
- Apply C→D (R1,R2 agree on C=a3): b14 ← a4.
- R1 = (a1,a2,a3,a4) ⇒ Lossless.
```

### Q16 · Binary & Chase Test — SAIP Schema
```quiz
q: Consider the decomposition of SAIP into R1 = SA and R2 = SIP under dependencies S → A and SI → P. Is this decomposition lossless?
*a | Yes, lossless — R1 ∩ R2 = {S} determines R1 (SA), and Chase turns R2 into all a-entries | Correct! S → A makes S a superkey of R1.
b | Yes, lossless — S determines R2 (SIP) | S+ = {S, A}, missing I and P.
c | No, lossy — SI → P is not preserved in R1 | SI → P lies fully inside R2(SIP), and losslessness only needs S → SA.
d | No, lossy — R1 is smaller than R2 | Relative table size doesn't affect losslessness.
explain: Binary test: R1∩R2 = {S}. S+ = {S, A} ⊇ R1(SA) ⇒ Lossless.
- Chase test: init R1=(a1,a2,b13,b14), R2=(a1,b22,a3,a4).
- Apply S→A (R1,R2 agree on S=a1): b22 ← a2.
- R2 = (a1,a2,a3,a4) ⇒ Lossless.
```

### Q17 · Ullman Example 3.22 — Chase Test on 3-Way Decomposition
```quiz
q: Suppose R(A, B, C, D) is decomposed into S1 = {A, D}, S2 = {A, C}, and S3 = {B, C, D}, with FDs A → B, B → C, and CD → A. Using the Chase test, is this decomposition lossless or lossy?
*a | Lossless — S3 becomes (a1, a2, a3, a4) | Correct! A→B equates S1.B & S2.B (b12), B→C gives S1 C=a3, then CD→A gives S3 A=a1.
b | Lossless — S1 becomes (a1, a2, a3, a4) | S1 keeps b12 in column B; S3 becomes all a-entries.
c | Lossy — no FD applies to the initial tableau | A→B applies to S1 and S2 immediately, introducing shared b12!
d | Lossy — Successive Combining cannot merge any pair | That proves Successive Combining is incomplete, NOT that the decomposition is lossy!
explain: Initial tableau: S1=(a1,b12,b13,a4), S2=(a1,b22,a3,b24), S3=(b31,a2,a3,a4).
- Apply A→B (S1,S2 agree on a1): b22 ← b12.
- Apply B→C (S1,S2 agree on b12; S2 has a3): b13 ← a3.
- Apply CD→A (S1,S3 agree on a3,a4; S1 has a1): b31 ← a1.
- S3 = (a1,a2,a3,a4) ⇒ LOSSLESS.
trap: Classic exam trap — students who ignore b_{ij} symbols stop after A→B because neither S1 nor S2 has a2!
```

### Q18 · Ullman Example 3.24 — Lossy 3-Way Chase Tableau
```quiz
q: Consider R(A, B, C, D) with FD B → AD and proposed decomposition {A, B}, {B, C}, and {C, D}. What is the Chase result?
a | Lossless — R1 turns into all a-entries | R1 never receives C=a3 or D=a4.
b | Lossless — R2 turns into all a-entries | R2 gets A=a1 and D=b14, NOT D=a4.
*c | Lossy — R2 becomes (a1, a2, a3, b14) and no more changes are possible | Correct! R3 never matches B=a2, leaving no all-a row.
d | Lossy — table cannot change at all | B→A upgrades R2.A to a1 and B→D sets R1.D = R2.D = b14.
explain: Split B → AD into B → A and B → D.
- Initial: R1=(a1,a2,b13,b14), R2=(b21,a2,a3,b24), R3=(b31,b32,a3,a4).
- Apply B→A (R1,R2 agree on a2): b21 ← a1.
- Apply B→D (R1,R2 agree on a2): b24 ← b14.
- No more changes! No row is all a-entries ⇒ LOSSY.
- Counterexample instance: t1=(a1,b1,c1,d1), t2=(a2,b2,c1,d2) with b1≠b2, d1≠d2. B→AD holds; π_{AB}⋈π_{BC}⋈π_{CD} yields 4 rows (spurious: (a1,b1,c1,d2) and (a2,b2,c1,d1)).
```

### Q19 · Ullman Ex 3.4.1 & 3.4.2 (a) — R(A, B, C, D, E), F = {B → E, CE → A}
```quiz
q: Let R(A, B, C, D, E) be decomposed into R1={A, B, C}, R2={B, C, D}, R3={A, C, E}. For F = {B → E, CE → A}, classify losslessness and dependency preservation.
a | Lossless and dependency preserving | Chase stalls without an all-a row, and B→E is lost.
b | Lossless and non-dependency preserving | Check R1,R2,R3: E is b15 in R1,R2 and a5 in R3 — Chase stalls!
c | Lossy and dependency preserving | B→E cannot be derived from F1∪F2∪F3 = {CE→A}.
*d | Lossy and non-dependency preserving | Correct! Chase stalls (R1..R3 lack all-a row) and B→E is not preserved.
explain: Dependency Preservation:
- F1 on ABC: no non-trivial FD.
- F2 on BCD: no non-trivial FD.
- F3 on ACE: {CE → A}.
- B+ under F1∪F2∪F3 = {B} ⇒ B → E is NOT preserved.
- Chase Test:
  - Init: R1=(a1,a2,a3,b14,b15), R2=(b21,a2,a3,a4,b25), R3=(a1,b32,a3,b34,a5).
  - Apply B→E (R1,R2 agree on a2): b25 ← b15.
  - Apply CE→A (R1,R2 agree on a3,b15; R1 has a1): b21 ← a1.
  - No more changes! No all-a row ⇒ LOSSY.
- Counterexample instance: t1=(a1,b1,c1,d1,e1), t2=(a1,b2,c1,d2,e2) (b1≠b2, e1≠e2). Both B→E and CE→A hold; rejoining returns 4 tuples (spurious: (a1,b1,c1,d1,e2) and (a1,b2,c1,d2,e1)).
```

### Q20 · Ullman Ex 3.4.1 & 3.4.2 (b) — R(A, B, C, D, E), F = {AC → E, BC → D}
```quiz
q: Let R(A, B, C, D, E) be decomposed into R1={A, B, C}, R2={B, C, D}, R3={A, C, E}. For F = {AC → E, BC → D}, classify losslessness and dependency preservation.
*a | Lossless and dependency preserving | Correct! R1 becomes all a-entries, and BC→D is in F2 while AC→E is in F3.
b | Lossless and non-dependency preserving | Both given FDs appear directly inside R2(BCD) and R3(ACE).
c | Lossy and dependency preserving | AC→E fills R1.E=a5 and BC→D fills R1.D=a4.
d | Lossy and non-dependency preserving | Both lossless join and dependency preservation hold.
explain: Dependency Preservation:
- F1 on ABC: no non-trivial FD.
- F2 on BCD: {BC → D}.
- F3 on ACE: {AC → E}.
- F1∪F2∪F3 = F ⇒ Dependency Preserving.
- Chase Test:
  - Init: R1=(a1,a2,a3,b14,b15), R2=(b21,a2,a3,a4,b25), R3=(a1,b32,a3,b34,a5).
  - Apply AC→E (R1,R3 agree on a1,a3; R3 has a5): b15 ← a5.
  - Apply BC→D (R1,R2 agree on a2,a3; R2 has a4): b14 ← a4.
  - R1 = (a1,a2,a3,a4,a5) ⇒ LOSSLESS.
```

### Q21 · Ullman Ex 3.4.1 & 3.4.2 (c) — R(A, B, C, D, E), F = {A → D, D → E, B → D}
```quiz
q: Let R(A, B, C, D, E) be decomposed into R1={A, B, C}, R2={B, C, D}, R3={A, C, E}. For F = {A → D, D → E, B → D}, classify losslessness and dependency preservation.
a | Lossless and dependency preserving | A→D and D→E are NOT implied by F1∪F2∪F3 = {B→D, A→E}.
*b | Lossless and non-dependency preserving | Correct! R1 becomes all a-entries in Chase, while A→D and D→E are lost.
c | Lossy and dependency preserving | Chase turns R1 into (a1,a2,a3,a4,a5), and A→D, D→E are lost.
d | Lossy and non-dependency preserving | Check Chase: A→D links R1,R3 via b14, D→E upgrades R1.E=a5, then B→D upgrades R1.D=a4!
explain: Dependency Preservation:
- F1 on ABC: no non-trivial FD.
- F2 on BCD: {B → D}.
- F3 on ACE: {A → E} (derived from A→D and D→E ∈ F+!).
- Under F1∪F2∪F3 = {B→D, A→E}: A+={A,E} (misses D), D+={D} (misses E) ⇒ A→D and D→E are NOT covered ⇒ Non-Dependency Preserving.
- Chase Test:
  - Init: R1=(a1,a2,a3,b14,b15), R2=(b21,a2,a3,a4,b25), R3=(a1,b32,a3,b34,a5).
  - Apply A→D (R1,R3 agree on a1): b34 ← b14.
  - Apply D→E (R1,R3 agree on b14; R3 has a5): b15 ← a5.
  - Apply B→D (R1,R2 agree on a2; R2 has a4): replace b14 ← a4 (in R1, and strictly R3 too).
  - R1 = (a1,a2,a3,a4,a5) ⇒ LOSSLESS.
trap: Remember to include derived FDs like A → E in F3, and remember that preserving A → E alone does NOT preserve A → D or D → E.
```

### Q22 · Ullman Ex 3.4.1 & 3.4.2 (d) — R(A, B, C, D, E), F = {A → D, CD → E, E → D}
```quiz
q: Let R(A, B, C, D, E) be decomposed into R1={A, B, C}, R2={B, C, D}, R3={A, C, E}. For F = {A → D, CD → E, E → D}, classify losslessness and dependency preservation.
a | Lossless and dependency preserving | Chase gets stuck with b14 in R1 and R3, and none of the 3 given FDs is covered.
b | Lossless and non-dependency preserving | R1 gets E=a5, yet D stays b14 (never a4).
c | Lossy and dependency preserving | Even though F3 contains AC→E, none of A→D, CD→E, or E→D is implied by {AC→E}.
*d | Lossy and non-dependency preserving | Correct! Chase stalls with no all-a row, and F1∪F2∪F3 = {AC→E} covers none of F.
explain: Dependency Preservation:
- F1 on ABC: no non-trivial FD.
- F2 on BCD: no non-trivial FD.
- F3 on ACE: compute (AC)+ = {A,C,D,E} (via A→D, CD→E), intersect with ACE ⇒ {AC → E} IS in F3!
- However, under {AC → E}, A+={A}, CD+={CD}, E+={E} — NONE of A→D, CD→E, E→D is implied ⇒ Non-Dependency Preserving.
- Chase Test:
  - Init: R1=(a1,a2,a3,b14,b15), R2=(b21,a2,a3,a4,b25), R3=(a1,b32,a3,b34,a5).
  - Apply A→D (R1,R3 agree on a1): b34 ← b14.
  - Apply CD→E (R1,R3 agree on a3,b14; R3 has a5): b15 ← a5.
  - Apply E→D (R1,R3 agree on a5): both already have b14 — no change!
  - No more changes! No all-a row ⇒ LOSSY.
- Counterexample instance: t1=(a1,b1,c1,d1,e1), t2=(a2,b1,c1,d2,e2) (a1≠a2, d1≠d2, e1≠e2). All 3 FDs hold; rejoining returns 4 tuples (spurious: (a1,b1,c1,d2,e1) and (a2,b1,c1,d1,e2)).
trap: One slide note stated F1, F2, F3 had zero non-trivial FDs; strictly F3 holds AC → E (from A→D and CD→E), though the final verdict Non-Dependency Preserving stays identical.
```

### Q23 · GATE 2001 (1.23) / UGC NET June 2012-III Q18 — Lossy Yet Dependency Preserving
```quiz
q: Consider a schema R(A, B, C, D) and functional dependencies A → B and C → D. Then the decomposition of R into R1(A, B) and R2(C, D) is
a | dependency preserving and lossless join | R1 and R2 share zero attributes (R1∩R2 = ∅), so joining creates a Cartesian product!
b | lossless join but not dependency preserving | Exact opposite of the truth!
*c | dependency preserving but not lossless join | Correct! F1∪F2 = F, while R1∩R2 = ∅ gives a lossy join.
d | not dependency preserving and not lossless join | Both A→B and C→D fit completely inside R1 and R2 respectively.
explain: Lossless check: R1∩R2 = ∅. Neither ∅ → R1 nor ∅ → R2 holds ⇒ Lossy.
- Chase check: R1=(a1,a2,b13,b14), R2=(b21,b22,a3,a4). Neither FD matches two rows; zero changes; no all-a row ⇒ Lossy.
- Dependency Preservation: F1={A→B}, F2={C→D}. F1∪F2 = F ⇒ Dependency Preserving.
```

### Q24 · GATE CSE 2002 | Q16 (Part A) — Lossless Join Check
```quiz
q: For relation R = (L, M, N, O, P), with M → O, NO → P, P → L and L → MN, R is decomposed into R1 = (L, M, N, P) and R2 = (M, O). Is the above decomposition a lossless-join decomposition?
*a | Yes, lossless — R1 ∩ R2 = {M} and M → MO (R2) holds | Correct! M+ = {M, O} = R2, confirmed by Chase turning R1 into all a-entries.
b | Yes, lossless — M → R1 holds | M+ = {M, O} does not cover L, N, or P; it covers R2.
c | No, lossy — NO → P is not preserved | Dependency preservation and losslessness are completely independent!
d | No, lossy — M is not a candidate key of R | M only needs to be a superkey of R1 or R2, not of R.
explain: Binary test: R1 ∩ R2 = {M}.
- Compute M+ under F: M → O ⇒ M+ = {M, O} = R2.
- Therefore (R1 ∩ R2 → R2) ∈ F+ ⇒ Lossless.
- Chase confirmation: init R1=(a1,a2,a3,b14,a5), R2=(b21,a2,b23,a4,b25). Apply M→O (R1,R2 agree on a2): b14 ← a4 ⇒ R1=(a1,a2,a3,a4,a5).
```

### Q25 · GATE CSE 2002 | Q16 (Part B) — Dependency Preservation Check
```quiz
q: For relation R = (L, M, N, O, P) with F = {M → O, NO → P, P → L, L → MN}, decomposed into R1 = (L, M, N, P) and R2 = (M, O), is the decomposition dependency-preserving? Which given FD in F is NOT preserved?
a | Yes, dependency preserving — all FDs are implied by F1 ∪ F2 | Compute (NO)+ under F1∪F2: it stays {N, O}, never reaching P!
*b | No — NO → P is NOT preserved | Correct! M→O is in F2, P→L and L→MN are in F1, while NO→P cannot be inferred from F1∪F2.
c | No — both NO → P and M → O are lost | M → O sits completely inside R2(M, O).
d | No — both NO → P and L → MN are lost | L → MN sits completely inside R1(L, M, N, P).
explain: Compute closures under full F: L+=LMNOP, P+=LMNOP, (MN)+=LMNOP (via M→O, NO→P, P→L), M+=MO, (NO)+=LMNOP.
- Projected FDs on R1(L,M,N,P): F1 = {L→MNP, P→LMN, MN→LP}.
- Projected FDs on R2(M,O): F2 = {M→O}.
- Check every FD in F against F1∪F2: M→O ∈ F2, P→L ∈ F1, L→MN ∈ F1.
- Check (NO)+ under F1∪F2: only {N, O} (missing M, so MN→LP cannot fire) ⇒ NO → P is NOT preserved!
- (Note: derived FDs in F+ needing NO without M, like NO→L and NO→M, are also lost; MN→P IS preserved inside F1!)
trap: Don't confuse MN→P with NO→P: MN→LP holds inside R1 because M→O + NO→P imply MN→P, yet NO→P itself cannot be reconstructed without M.
```

### Q26 · GATE CSE 2002 | Q16 (Part C) — Highest Normal Form
```quiz
q: For R = (L, M, N, O, P), F = {M → O, NO → P, P → L, L → MN}, decomposed into R1 = (L, M, N, P) and R2 = (M, O), what is the highest normal form satisfied by the decomposition?
a | 1NF | Both R1 and R2 have no partial, transitive, or non-superkey FD violations.
b | 2NF | Check every non-trivial FD determinant in F1 and F2: all are superkeys!
c | 3NF (not BCNF) | Every single non-trivial FD determinant in R1 ({L, P, MN}) and R2 ({M}) is a superkey, so BCNF holds too!
*d | BCNF | Correct! R1 has candidate keys {L, P, MN} and R2 has candidate key {M}; every non-trivial FD has a superkey on its LHS.
explain: R1(L, M, N, P) with F1 = {L→MNP, P→LMN, MN→LP}:
- Subsets of R1 NOT containing L, P, or MN are ∅, {M}, {N}. Their projected closures are trivial (M+∩R1={M}, N+∩R1={N}).
- Therefore candidate keys of R1 are {L}, {P}, and {MN}, and every non-trivial FD in F1 has a superkey LHS ⇒ R1 is in BCNF.
- R2(M, O) with F2 = {M→O}: CK = {M}; LHS M is a superkey ⇒ R2 is in BCNF.
- Decomposition normal form = min(BCNF, BCNF) = BCNF.
trap: Don't forget {MN} as a 3rd candidate key of R1! One classroom slide listed only L and P — checking MN+ = LMNOP verifies MN is also a CK, and BCNF still holds.
```

### Q27 · GATE CSE 2021 Set 1 | Q33 — 4-Way Chase Comparison (D1 vs D2)
```quiz
q: Consider the relation R(P, Q, S, T, X, Y, Z, W) with FDs PQ → X; P → YX; Q → Y; Y → ZW, and two decompositions: D1: [(P, Q, S, T); (P, T, X); (Q, Y); (Y, Z, W)] and D2: [(P, Q, S); (T, X); (Q, Y); (Y, Z, W)]. Which one of the following options is correct?
*a | D1 is a lossless decomposition, but D2 is a lossy decomposition | Correct! In D1, Chase turns R1 into all 8 a-entries; in D2, R2(T,X) is isolated (no row ever gets T=a).
b | D1 is a lossy decomposition, but D2 is a lossless decomposition | Reverse of the true result.
c | Both D1 and D2 are lossless decompositions | In D2, T appears only in R2 and never on any FD's RHS, and neither T nor X appears on any LHS.
d | Both D1 and D2 are lossy decompositions | D1 passes Chase directly (and also merges cleanly with Successive Combining!).
explain: Split multi-attribute RHS: P→Y, P→X, Y→Z, Y→W (PQ→X is redundant given P→X).
- D1 Chase: init R1=(P,Q,S,T), R2=(P,T,X), R3=(Q,Y), R4=(Y,Z,W).
  1. Y→Z, Y→W (R3,R4 agree on Y=a): R3 gets Z=a, W=a.
  2. Q→Y (R1,R3 agree on Q=a): R1 gets Y=a.
  3. P→Y (R1,R2 agree on P=a): R2 gets Y=a.
  4. P→X (R1,R2 agree on P=a): R1 gets X=a.
  5. Y→Z, Y→W (R1,R2,R3,R4 agree on Y=a): R1,R2 get Z=a, W=a.
  6. R1 = (a,a,a,a,a,a,a,a) ⇒ D1 is LOSSLESS.
- D2 Chase: init R1=(P,Q,S), R2=(T,X), R3=(Q,Y), R4=(Y,Z,W).
  1. Y→Z, Y→W (R3,R4): R3 gets Z=a, W=a.
  2. Q→Y (R1,R3): R1 gets Y=a.
  3. Y→Z, Y→W (R1,R3,R4): R1 gets Z=a, W=a.
  4. Only R1 has P=a; R2 shares no attributes with any other row and T,X appear on no FD LHS.
  5. Stuck! R1=(a,a,a,b14,b15,a,a,a), R2=(b21,b22,b23,a,a,b26,b27,b28) ⇒ D2 is LOSSY.
trap: In step 5 of D1, remember to re-apply Y→Z, Y→W after P→Y and Q→Y give R1 and R2 their Y=a entries!
```
