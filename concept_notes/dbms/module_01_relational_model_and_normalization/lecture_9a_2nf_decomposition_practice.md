### Q1 · Full vs. Partial FD Definition
```quiz
q: According to Elmasri and Navathe's definition, a functional dependency X → Y is a partial dependency if and only if:
a | No attribute can be removed from X while keeping X → Y valid. | That describes a full functional dependency, not a partial dependency.
*b | There exists some attribute A ∈ X such that (X − {A}) → Y still holds. | Correct! If dropping even one attribute from X preserves the dependency, it is partial.
c | Every attribute A ∈ X satisfies (X − {A}) → Y. | Only "some" (at least one) attribute needs to be removable, not all of them.
d | Y contains more than one attribute on the right-hand side. | Full vs. partial depends on minimality of the LHS X, not the size of Y.
explain: By definition:
- Full functional dependency: for every A ∈ X, (X − {A}) does NOT functionally determine Y.
- Partial functional dependency: there exists some A ∈ X such that (X − {A}) → Y still holds.
- Options c and d over-constrain or misdirect the definition onto the RHS.
trap: Do not confuse a partial FD (redundant LHS attribute) with a composite RHS (e.g., S → FL can still be a full FD on S).
```

### Q2 · Identifying 2NF Violation in R(a, b, c)
```quiz
q: Consider R(a, b, c) with F = { b → c }. Which statement accurately diagnoses R for 2NF?
a | R is in 2NF because b → c cannot have any attribute removed from its LHS. | In 2NF we check whether a non-prime attribute depends on a proper subset of a candidate key.
b | R is not in 2NF because a is a prime attribute and a → c is missing. | Non-prime attributes do not need to be determined by a alone.
*c | R is not in 2NF because CK = ab, c is non-prime, and b ⊂ ab determines c. | Correct! Hence ab → c is a partial FD on CK = ab, violating 2NF.
d | R is in 2NF because b is a candidate key of R. | b⁺ = {b, c}, which misses a, so b is not a candidate key.
explain: Step-by-step analysis:
- Essential attributes: a and b never appear on the RHS of b → c, so every CK must contain ab.
- (ab)⁺ = {a, b, c} = R, so the unique CK is ab.
- Prime attributes: {a, b}. Non-prime attribute: {c}.
- Proper non-empty subsets of ab are {a} (a⁺ = {a}) and {b} (b⁺ = {b, c}).
- Since b is a proper subset of CK ab and determines non-prime c, R violates 2NF.
trap: Single-attribute FD b → c is full on {b}, yet it induces a partial dependency of c on the composite CK ab.
```

### Q3 · Redundancy & Lossless Check on R(a, b, c) Instance
```quiz
q: Relation R(a, b, c) with CK = ab and F = { b → c } has rows (1, 2, 10), (2, 2, 10), (3, 3, 12), (4, 3, 12). After decomposing into R1(a, b) and R2(b, c), how many rows are in R2 and why is the join lossless?
a | 4 rows in R2; lossless because a is unique across R1. | R2 projects onto (b, c), removing duplicate pairs, and a is not in R1 ∩ R2.
*b | 2 rows in R2 — (2, 10) and (3, 12); lossless because R1 ∩ R2 = {b} and b → R2 holds. | Correct! Each (b, c) fact is stored once, and joining on b restores all 4 exact rows.
c | 2 rows in R2; lossy because b is not a candidate key of R1. | For a binary lossless join, R1 ∩ R2 only needs to be a superkey of R1 OR R2 — not both.
d | 3 rows in R2; lossless because c → b holds. | Only two distinct (b, c) pairs exist, and b → c (not c → b) is given.
explain: Projecting R onto R1(a, b) and R2(b, c) (set semantics):
- R1(a, b) = {(1, 2), (2, 2), (3, 3), (4, 3)} (4 rows).
- R2(b, c) = {(2, 10), (3, 12)} (2 rows — redundancy t1.b = t2.b ⇒ t1.c = t2.c is eliminated).
- Common attribute: R1 ∩ R2 = {b}. Since b → c holds, b → {b, c} = R2, making {b} a superkey of R2.
- Therefore R1 ⋈ R2 returns exactly the original 4 rows (lossless).
trap: A binary decomposition needs R1 ∩ R2 to be a superkey of AT LEAST ONE table (R1 or R2), not necessarily both.
```

### Q4 · Keeping X in R1 (Decomposition Formula)
```quiz
q: Given a 2NF violation X → A in relation R, the decomposition formula sets R2 = X⁺ and R1 = (R − X⁺) ∪ X. What goes wrong if you mistakenly drop "+ X" and use R1 = R − X⁺?
a | R2 loses its candidate key X. | R2 = X⁺ still contains X regardless of what happens to R1.
b | R1 fails to remove the non-prime attribute A. | Since A ∈ X⁺, A is still removed from R − X⁺.
*c | R1 and R2 become disjoint (R1 ∩ R2 = ∅), producing a lossy Cartesian product. | Correct! Keeping X in R1 guarantees R1 ∩ R2 = X → R2 for a lossless join.
d | No functional dependency can hold inside R2. | FDs with LHS X still hold inside R2 = X⁺.
explain: Check the intersection in both formulas:
- With "+ X": ((R − X⁺) ∪ X) ∩ X⁺ = X (since X ⊆ X⁺). Because X → X⁺ = R2, the join is always lossless.
- Without "+ X": (R − X⁺) ∩ X⁺ = ∅. Joining disjoint tables yields R1 × R2, inventing spurious tuples (lossy).
- On R(a, b, c), b⁺ = {b, c}: keeping b gives R1(a, b) and R2(b, c), whereas dropping b gives R1(a) and R2(b, c), losing which a pairs with which b!
trap: Always circle/double-check X when forming R1 so you never forget the bridging attribute(s).
```

### Q5 · Closure & Violations on R(a, b, c, d, e, f)
```quiz
q: For R(a, b, c, d, e, f) with F = { a → bc, d → e, ad → f }, what are the candidate key(s), non-prime attributes, and closures of proper non-empty CK subsets?
a | CK: ad; non-prime: {b, c, e}; a⁺ = {a, b, c}, d⁺ = {d, e}. | Attribute f is also non-prime because it is not in ad.
*b | CK: ad; non-prime: {b, c, e, f}; a⁺ = {a, b, c}, d⁺ = {d, e}. | Correct! Both a⁺ and d⁺ contain non-prime attributes, giving two 2NF violations.
c | CK: ad, f; non-prime: {b, c, e}; a⁺ = {a, b, c}, d⁺ = {d, e}. | f appears on the RHS of ad → f and cannot form a CK alone.
d | CK: a, d; non-prime: {b, c, e, f}; a⁺ = {a, b, c, f}, d⁺ = {d, e, f}. | Neither a nor d alone determines f or the other key attribute.
explain: Find all CKs first:
- a and d never appear on the RHS → both are essential.
- (ad)⁺ = {a, d, b, c, e, f} = R, so CK = ad is unique.
- Prime attributes: {a, d}. Non-prime attributes: {b, c, e, f}.
- Proper non-empty subsets of ad: {a} and {d}.
- a⁺ = {a, b, c} (violates 2NF via a → bc) and d⁺ = {d, e} (violates 2NF via d → e).
trap: Remember that f is non-prime even though ad → f is a FULL dependency (it does not violate 2NF, yet f is still not prime).
```

### Q6 · Simultaneous 2NF Decomposition of R(a, b, c, d, e, f)
```quiz
q: Decompose R(a, b, c, d, e, f) with F = { a → bc, d → e, ad → f } into 2NF by removing both 2NF violations simultaneously. Which resulting schema set is exact?
a | R1(a, d), R2(a, b, c), R3(d, e) | Attribute f was dropped from R1, losing ad → f and making the decomposition non-reconstructible.
b | R1(d, f), R2(a, b, c), R3(d, e) | Missing a from R1 breaks both the join with R2(a, b, c) and the FD ad → f.
*c | R1(a, d, f), R2(a, b, c), R3(d, e) | Correct! Lossless, dependency preserving, and all three subrelations are in 2NF.
d | R1(a, b, c, f), R2(d, e) | R1 still violates 2NF because a → bc holds while CK of R1 is ad.
explain: Apply simultaneous removal using a⁺ = {a, b, c} and d⁺ = {d, e}:
- R1 = (R − d⁺ + d) − a⁺ + a = {a, d, f}, FD: ad → f (CK = ad → 2NF).
- R2 = a⁺ = {a, b, c}, FD: a → bc (CK = a → 2NF).
- R3 = d⁺ = {d, e}, FD: d → e (CK = d → 2NF).
- Lossless: R1 ⋈ R2 joins on {a} (a → R2), then ⋈ R3 joins on {d} (d → R3).
- Dependency preserving: every FD in F lives intact inside one table.
trap: Only attributes NOT in a⁺ ∪ d⁺ (plus the retained keys a, d) stay in R1 — here that leaves {a, d, f}.
```

### Q7 · Step-by-Step Decomposition of R(a, b, c, d, e, f)
```quiz
q: Using the step-by-step method on R(a, b, c, d, e, f) with F = { a → bc, d → e, ad → f }, suppose step 1 isolates a⁺ = {a, b, c} into R2(a, b, c) and leaves R1(a, d, e, f). Which step 2 split finishes the 2NF decomposition?
a | Stop immediately because R1 and R2 are already in 2NF. | R1 still has CK = ad and partial FD d → e.
b | Split R1 into R1'(a, d, f) and R3(e). | Dropping d from R3 disconnects R3 from R1' (lossy Cartesian product).
c | Split R1 into R1'(a, e, f) and R3(d, e). | d must stay in R1' (R1 − d⁺ + d = {a, d, f}), not e!
*d | Split R1 into R1'(a, d, f) and R3(d, e). | Correct! R1'(a, d, f), R2(a, b, c), and R3(d, e) are all in 2NF, lossless, and dependency preserving.
explain: Inspect R1(a, d, e, f) with FDs { ad → f, d → e }:
- CK of R1 is ad; non-prime attributes are {e, f}.
- d⁺ = {d, e} exposes the 2NF violation d → e.
- Apply the split formula: R1' = (R1 − d⁺) ∪ {d} = ({a, d, e, f} − {d, e}) ∪ {d} = {a, d, f}; R3 = d⁺ = {d, e}.
- Re-check all three: R1'(ad → f), R2(a → bc), R3(d → e) — zero 2NF violations remain.
trap: Remember to subtract d⁺ from R1 (not from the original R) during step 2, then add d back.
```

### Q8 · General Guarantee of 2NF Decomposition
```quiz
q: Evaluate this statement from the lecture: "For every relation R, a decomposition into 2NF that is BOTH lossless and dependency preserving is always possible."
a | False — some relations admit only a lossy 2NF decomposition. | Every normal form from 2NF up to BCNF always permits a lossless decomposition.
b | False — dependency preservation can fail in 2NF just as in BCNF. | Dependency preservation may fail in BCNF, NOT in 2NF or 3NF.
*c | True — such a decomposition exists for every relation. | Correct! Since 3NF ⊆ 2NF and 3NF synthesis always guarantees both properties, 2NF does too.
d | True only if the relation has at most one candidate key. | Multi-CK relations also always admit lossless, dependency-preserving 2NF decompositions.
explain: Recall the containment chain BCNF ⊂ 3NF ⊂ 2NF ⊂ 1NF:
- For any relation R and FD set F, 3NF synthesis builds a lossless, dependency-preserving 3NF decomposition.
- Every 3NF table automatically satisfies 2NF, so the statement holds universally for every relation R.
- Important nuance: the theorem says such a decomposition *exists*, not that every arbitrary split R1(R − X⁺ + X), R2(X⁺) automatically preserves all FDs (if a removed non-prime attribute sits on another FD's LHS, you may need an extra table).
trap: Be careful to distinguish "always EXISTS" from "every naive split automatically preserves FDs."
```

### Q9 · Multi-CK Example R(a, b, c, d)
```quiz
q: Consider R(a, b, c, d) with candidate keys {ad, bd} and the 2NF violation d → c (with R1 keeping ad → b and bd → a). Which attribute is non-prime, and what is the resulting 2NF decomposition?
a | Non-prime: {a, b}; decomposition: R1(c, d), R2(a, b, d). | Both a and b belong to CKs (a ∈ ad, b ∈ bd), so neither is non-prime.
*b | Non-prime: {c}; decomposition: R1(a, b, d), R2(d, c). | Correct! d⁺ = {d, c} removes non-prime c while retaining d in R1 for losslessness.
c | Non-prime: {c}; decomposition: R1(a, b), R2(d, c). | Dropping d makes R1 ∩ R2 = ∅ (lossy).
d | Non-prime: {c, d}; decomposition: R1(a, b, c), R2(d, c). | d is prime (appears in both ad and bd), and removing d⁺ eliminates c from R1.
explain: Using CKs = {ad, bd}:
- Prime attributes = ad ∪ bd = {a, b, d}. Non-prime attribute = {c}.
- Proper non-empty subsets of CKs are {a}, {b}, {d}. Here d⁺ = {d, c} violates 2NF via d → c.
- Apply formula: R1 = (R − d⁺) ∪ {d} = {a, b, d} (with ad → b, bd → a → all attributes prime, so 2NF); R2 = d⁺ = {d, c} (with d → c → single-attr CK, so 2NF).
- Lossless because R1 ∩ R2 = {d} → R2.
- Slide note: on the original slides, the top handwritten FD lines literally look like abc → d, acd → b (red-edited near cd → b), d → c — which mathematically yield CKs {ad, abc} and zero non-prime attributes. Using {ad → b, bd → a, d → c} (or {acd → b, bcd → a, d → c}) matches the teacher's stated CKs {ad, bd}, violation d → c, and output R1(a, b, d), R2(d, c).
trap: Never forget to union ALL candidate keys when listing prime attributes; in R(a, b, c, d), both a and b are prime.
```

### Q10 · Reading Partial FD Arrows on Employee1
```quiz
q: In the Employee1(SSN, Fname, LName, PNumber, PName, Hours) diagram with key (SSN, PNumber), red curved arrows run from SSN → Fname, SSN → LName, and PNumber → PName. Which attributes are NOT targeted by any partial-FD arrow from a single key attribute?
a | Fname, LName, and PName | All three have red partial-FD arrows pointing directly to them.
b | SSN and PNumber only | Hours also has no single-attribute arrow pointing to it.
*c | SSN, PNumber, and Hours | Correct! SSN and PNumber form the composite key, and Hours depends fully on (SSN, PNumber).
d | PName and Hours | PName is explicitly targeted by the red arrow from PNumber.
explain: Tracing every arrow in the Employee1 diagram:
- Arrow 1: SSN → Fname (partial FD — violates 2NF).
- Arrow 2: SSN → LName (partial FD — violates 2NF).
- Arrow 3: PNumber → PName (partial FD — violates 2NF).
- Hours has no incoming arrow from SSN alone or PNumber alone because Hours depends on the full key (SSN, PNumber).
- Therefore {SSN, PNumber, Hours} forms the final link table R1(S, P, H).
trap: Watch diagram arrows one by one — Hours sits at the far right with no red arrow above it.
```

### Q11 · Step-by-Step Decomposition of Employee1 / Emp(S, F, L, P, N, H)
```quiz
q: Decompose Emp(S, F, L, P, N, H) with CK = SP and FDs { S → FL, P → N, SP → H } into 2NF step by step (handling S → FL first). Which pair of intermediate tables after step 1 and final set after step 2 are correct?
a | Step 1: R1(S, N, H), R2(S, F, L); Final: R1(S, H), R2(S, F, L), R3(P, N). | P was accidentally dropped from R1 in step 1 — keeping P is mandatory!
*b | Step 1: R1(S, P, N, H), R2(S, F, L); Final: R1(S, P, H), R2(S, F, L), R3(P, N). | Correct! Step 1 keeps S in R1; step 2 isolates P⁺ = {P, N} while keeping P in R1.
c | Step 1: R1(P, N, H), R2(S, F, L); Final: R1(P, H), R2(S, F, L), R3(P, N). | Dropping S in step 1 destroys the link between R1 and R2 and loses SP → H.
d | Step 1: R1(S, P, N, H), R2(S, F, L); Final: already in 2NF after step 1. | R1(S, P, N, H) still has CK = SP and partial FD P → N.
explain: Follow the formula twice:
- Step 1 (S⁺ = {S, F, L}): R1 = (R − S⁺) ∪ {S} = {S, P, N, H}, R2 = {S, F, L}. Check R2: CK = S → 2NF. Check R1: CK = SP, non-prime {N, H}, violation P → N.
- Step 2 (P⁺ = {P, N}): R1' = (R1 − P⁺) ∪ {P} = {S, P, H}, R3 = {P, N}.
- Final tables: R1(S, P, H), R2(S, F, L), R3(P, N) — all 2NF, lossless, and dependency preserving.
trap: On one intermediate lecture slide, R1 briefly omitted P by slip of the pen; always verify the key SP stays intact inside R1!
```

### Q12 · Normalizing EMP_PROJ into EP1, EP2, EP3
```quiz
q: In EMP_PROJ(Ssn, Pnumber, Hours, Ename, Pname, Plocation) with PK = (Ssn, Pnumber), FD1: {Ssn, Pnumber} → Hours, FD2: Ssn → Ename, and FD3: Pnumber → {Pname, Plocation}, which 2NF decomposition is correct?
a | EP1(Ssn, Pnumber, Hours, Plocation), EP2(Ssn, Ename), EP3(Pnumber, Pname) | Plocation still depends only on Pnumber (FD3), so EP1 would violate 2NF.
*b | EP1(Ssn, Pnumber, Hours), EP2(Ssn, Ename), EP3(Pnumber, Pname, Plocation) | Correct! FD1 stays in EP1, FD2 moves to EP2, and FD3 moves to EP3.
c | EP1(Ssn, Pnumber, Hours), EP2(Ssn, Ename, Pname), EP3(Pnumber, Plocation) | Pname is determined by Pnumber, not by Ssn.
d | EP1(Ssn, Pnumber, Ename, Hours), EP2(Pnumber, Pname, Plocation) | Ename still depends only on Ssn (FD2), leaving EP1 out of 2NF.
explain: Identify each dependency type in EMP_PROJ:
- FD1: {Ssn, Pnumber} → Hours (full FD on PK → stays in EP1).
- FD2: Ssn → Ename (partial FD → isolate Ssn⁺ = {Ssn, Ename} into EP2).
- FD3: Pnumber → {Pname, Plocation} (partial FD → isolate Pnumber⁺ = {Pnumber, Pname, Plocation} into EP3).
- Result: EP1(Ssn, Pnumber, Hours), EP2(Ssn, Ename), EP3(Pnumber, Pname, Plocation). All three are lossless, preserve FD1–FD3, and satisfy 2NF.
trap: Do not split Pname and Plocation away from Pnumber into separate tables — both belong together in Pnumber⁺ = EP3.
```

### Q13 · 2NF Definition Review Check
```quiz
q: Which of the following conditions is NECESSARY and SUFFICIENT for a relation R to be in 2NF?
a | R has no transitive dependencies among non-prime attributes. | That describes 3NF (beyond 2NF), not 2NF.
b | Every determinant in R is a superkey. | That describes BCNF, which is strictly stronger than 2NF.
c | Every non-key attribute is determined by at least one candidate key. | That holds for every 1NF relation (since every CK determines all attributes) — it misses the "fully" condition.
*d | R is in 1NF and every non-key (non-prime) attribute is fully functionally determined by every candidate key of R. | Correct! No non-prime attribute may be determined by a proper subset of any candidate key.
explain: Review of the exact 2NF condition:
- First prerequisite: R is in 1NF (every attribute domain is atomic).
- Second requirement: every non-prime attribute is fully functionally dependent on every candidate key of R — equivalently, zero partial dependencies of non-prime attributes on any CK.
- Options a and b define stronger normal forms (3NF and BCNF); option c drops the crucial word "fully."
trap: Watch MCQ wording carefully: "fully functionally determined by EVERY candidate key" is mandatory — checking only the primary key is incomplete.
```

### Q14 · Edge Case: When Naive R1(R − X⁺ + X), R2(X⁺) Loses a Dependency
```quiz
q: Suppose R(A, B, C, D) has F = { A → C, BC → D, CD → B } (so CKs are AB and AD, non-prime is C, and A → C violates 2NF). What happens if you apply ONLY R1 = (R − A⁺) ∪ A = (A, B, D) and R2 = A⁺ = (A, C)?
a | It is neither lossless nor dependency preserving. | R1 ∩ R2 = {A} and A → {A, C} = R2, so it IS lossless.
b | It is both lossless and dependency preserving. | Check BC → D and CD → B under the projected FDs on ABD and AC!
*c | It is lossless, but it loses BC → D and CD → B (not dependency preserving). | Correct! Removing non-prime C from R1 severs the FDs that used C on their LHS.
d | R1(A, B, D) still violates 2NF because A → C holds. | Attribute C is no longer inside R1(A, B, D).
explain: Compute the projected FDs explicitly:
- R1(A, B, D): projected FDs are { AB → D, AD → B } (check (BD)⁺ = {B, D}, nothing else).
- R2(A, C): projected FD is { A → C }.
- Union G = { AB → D, AD → B, A → C }. Under G, (BC)⁺ = {B, C} (misses D) and (CD)⁺ = {C, D} (misses B)!
- Lossless? Yes, because R1 ∩ R2 = {A} → R2.
- Dependency preserving? No — adding R3(B, C, D) restores both BC → D and CD → B while keeping all tables in 2NF!
trap: The existence theorem guarantees a lossless, dependency-preserving 2NF decomposition always EXISTS — it does NOT guarantee the blind split R − X⁺ + X, X⁺ preserves every FD when a removed non-prime attribute sits on another FD's LHS.
```
