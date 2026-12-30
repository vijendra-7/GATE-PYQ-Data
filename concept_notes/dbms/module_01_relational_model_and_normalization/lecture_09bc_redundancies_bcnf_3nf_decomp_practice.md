### Q1 · Redundancy in BCNF (GATE CSE 2002 | Q1.19)
```quiz
q: Relation R with an associated set of functional dependencies, F, is decomposed into BCNF. The redundancy (arising out of functional dependencies) in the resulting set of relations is:
*a | Zero | Correct! BCNF eliminates 100% of FD-caused redundancy.
b | More than zero but less than that of an equivalent 3NF decomposition | Incorrect — that would imply some FD still has a non-superkey LHS.
c | Proportional to the size of F+ | Incorrect — F+ closure size does not introduce FD redundancy in BCNF.
d | Indeterminate | Incorrect — it is strictly zero for FD-caused redundancy.
explain: A relation is in BCNF iff every non-trivial FD X → Y has a superkey on its left-hand side X.
- Since a superkey cannot repeat across distinct tuples, no non-trivial FD can cause tuple repetition.
- Therefore, redundancy arising out of functional dependencies is strictly Zero.
trap: BCNF is free from FD-caused redundancy, NOT free from MVD-caused redundancy.
```

### Q2 · Which FD Causes Redundancy in R(A, B, C)?
```quiz
q: Given R(A, B, C) with FDs = {AB → C, C → B}, which non-trivial FD may create redundancy in R?
a | AB → C | Incorrect — AB is a candidate key (superkey), so AB never repeats.
*b | C → B | Correct! C is NOT a superkey (CKs are AB and AC), so C can repeat and force B to repeat.
c | Both AB → C and C → B | Incorrect — only non-trivial FDs with a non-superkey LHS may cause redundancy.
d | Neither FD | Incorrect — C → B is non-trivial with a non-superkey LHS.
explain: Find candidate keys of R(A, B, C) under {AB → C, C → B}:
- (AB)+ = ABC, (AC)+ = ABC, so CKs are AB and AC.
- AB is a superkey, so AB → C cannot cause redundancy.
- C is NOT a superkey, so C can repeat across tuples and force the same B value to repeat.
trap: A non-trivial FD causes redundancy only when its LHS is NOT a superkey.
```

### Q3 · Redundancy Without Non-Trivial FDs
```quiz
q: Consider Students(Sid, Cid, Movie) formed by combining two many-to-many relationships: Courses(Sid, Cid) and Movies(Sid, Movie). Which statement is true?
a | It is NOT in BCNF because it has a lot of redundancy. | Incorrect — there are no non-trivial FDs, so it is in BCNF.
*b | It is in BCNF yet still has redundancy caused by MVDs. | Correct! Combining independent many-to-many relationships produces Multivalued Dependencies (MVDs).
c | It has the non-trivial FD Sid, Cid → Movie. | Incorrect — a student can watch multiple movies for the same course.
d | It has zero redundancy. | Incorrect — 3 courses and 3 movies for S1 create 9 tuples (Cartesian product).
explain: Students(Sid, Cid, Movie) has no non-trivial FDs (neither Sid → Cid, Sid → Movie, nor Sid, Cid → Movie holds).
- Thus it satisfies BCNF vacuously.
- However, because courses and movies are independent many-to-many relationships, every movie repeats all courses and vice versa, creating MVD-caused redundancy.
trap: Never equate "in BCNF" with "zero redundancy of any kind."
```

### Q4 · Two-Attribute Relation in BCNF
```quiz
q: Will a relation with just two attributes R(A, B) be NECESSARILY in BCNF?
*a | Yes, always | Correct! All 4 possible FD configurations on {A, B} satisfy BCNF.
b | No, only if A → B holds | Incorrect — it is in BCNF in all 4 cases.
c | No, if both A → B and B → A hold | Incorrect — then both A and B are candidate keys, so BCNF holds.
d | No, if no non-trivial FDs hold | Incorrect — then AB is the candidate key and BCNF holds vacuously.
explain: Check all 4 cases for non-trivial FDs on R(A, B):
- Case 1: No non-trivial FD → CK is AB → BCNF vacuously.
- Case 2: Only A → B → CK is A (SK) → BCNF.
- Case 3: Only B → A → CK is B (SK) → BCNF.
- Case 4: Both A → B and B → A → CKs are A and B (both SK) → BCNF.
```

### Q5 · Evaluating a BCNF Decomposition (Lossiness Check)
```quiz
q: Given R(A, B, C, D) with FD = {A → B, C → D}, consider the decomposition R1(A, B) and R2(C, D). Which statement is accurate?
a | Neither R1 nor R2 is in BCNF. | Incorrect — every 2-attribute relation is in BCNF.
b | It is both a BCNF decomposition and a lossless join decomposition. | Incorrect — R1 ∩ R2 = ∅, so it is lossy.
*c | Each sub-relation is individually in BCNF, but the decomposition is lossy (R1 ∩ R2 = ∅), so it is NOT a good BCNF decomposition. | Correct! Always verify losslessness in addition to each relation being in BCNF.
d | It is lossless because it preserves all FDs. | Incorrect — dependency preservation does not imply losslessness.
explain: Both R1(A, B) and R2(C, D) have 2 attributes, so each is individually in BCNF.
- However, R1 ∩ R2 = ∅, meaning joining them produces a Cartesian product with spurious tuples (lossy decomposition).
- Therefore, it is NOT a valid/good BCNF decomposition.
```

### Q6 · BCNF Decomposition of R(A, B, C, D, E)
```quiz
q: Given R(A, B, C, D, E) with FDs {A → BC, CD → E, B → D, E → A}, applying the BCNF decomposition algorithm starting with the violation B → D yields:
*a | R1(B, D) and R2(A, B, C, E) — both in BCNF | Correct! B+ = BD, and R2 has projected FDs A → BCE, E → ABC, BC → AE (all LHS are SKs of R2).
b | R1(B, D) and R2(A, B, C, D, E) | Incorrect — D must be removed from R2.
c | R1(A, B, C) and R2(C, D, E) | Incorrect — A → BC is not a violation since A is a candidate key.
d | No decomposition needed; R is already in BCNF | Incorrect — B is not a superkey (B+ = BD), so B → D violates BCNF.
explain: First find candidate keys of R(A, B, C, D, E):
- A+ = ABCDE (CK), E+ = ABCDE (CK), (CD)+ = ABCDE (CK), (BC)+ = ABCDE (CK).
- Check FDs: A → BC (OK), CD → E (OK), E → A (OK), B → D (violation, B is not a SK).
- Apply BCNF algorithm on B → D: B+ = BD → R1(B, D) (2 attributes, BCNF).
- R2 = (R − BD) ∪ B = (A, B, C, E). Projected FDs on R2: A → BCE, E → ABC, BC → AE. Every LHS (A, E, BC) is a superkey of R2 → R2 is in BCNF.
```

### Q7 · Achieving BCNF, Lossless, and Dependency Preservation Together
```quiz
q: For R(A, B, C) with {AB → C, C → B}, which statement is TRUE?
a | A lossless, dependency-preserving BCNF decomposition exists. | Incorrect — preserving AB → C requires keeping ABC together, which violates BCNF.
*b | A lossless BCNF decomposition exists (CB, AC), but NO lossless dependency-preserving BCNF decomposition exists. | Correct! You can get any two of {BCNF, lossless, DP}, never all three here.
c | No lossless BCNF decomposition exists. | Incorrect — splitting on C → B gives lossless BCNF decomposition {CB, AC}.
d | The relation is already in BCNF. | Incorrect — C → B violates BCNF since C is not a superkey.
explain: Candidate keys of R(A, B, C) are AB and AC. The FD C → B violates BCNF.
- Using C → B gives R1(C, B) and R2(A, C), which is lossless and in BCNF, but loses AB → C.
- Preserving AB → C requires keeping A, B, C in one table, which is not in BCNF.
- Thus, all three properties cannot be achieved together for this relation.
```

### Q8 · BCNF & 3NF Existence Guarantees
```quiz
q: Which of the following statements is FALSE?
a | For ALL relations, a lossless BCNF decomposition is always possible. | True statement — Algorithm 3.20 guarantees this.
b | For ALL relations, a lossless and dependency-preserving 3NF decomposition is always possible. | True statement — Bernstein's 3NF Synthesis Algorithm guarantees this.
c | For SOME relations, all three (BCNF, lossless, dependency preserving) can be achieved at once. | True statement — e.g., R(A, B, C, D) with {A → B, B → C} or TYSPA.
*d | For ALL relations, all three (BCNF, lossless, dependency preserving) can be achieved at once. | Correct! This statement is FALSE — counterexample: R(A, B, C) with {AB → C, C → B}.
explain: The statement "For ALL relations we can achieve BCNF + lossless + dependency preserving together" is FALSE.
- Counterexample: R(A, B, C) with {AB → C, C → B} cannot satisfy all three simultaneously.
```


### Q9 · 3NF Synthesis — Ullman Ex 3.27: `R(A, B, C, D, E)`
```quiz
q: Apply the 3NF Synthesis Algorithm to R(A, B, C, D, E) with minimal cover F = {AB → C, C → B, A → D}. What is the final decomposition (using CK ACE)?
a | {ABC, CB, AD} | Missing a CK (ACE/ABE) AND failed to prune CB ⊂ ABC!
b | {ABC, AD} | Still missing a CK containing essential attribute E!
*c | {ABC, AD, ACE} | Correct! Step 3 gives {ABC, CB, AD}; Step 4 adds CK ACE (or ABE); Step 5 drops CB ⊂ ABC.
d | {ABC, CB, AD, ACE} | Forgot Step 5: CB is a proper subset of ABC and must be deleted!
explain:
- Step 1–2: F is already minimal with distinct LHSs (AB, C, A).
- Step 3: Emit R₁(ABC), R₂(CB), R₃(AD).
- Step 4: Essential = {A, E}. CKs are {ACE, ABE}. None of R₁, R₂, R₃ contains E, so add R₄(ACE) (or ABE).
- Step 5: Since CB ⊂ ABC, delete R₂(CB).
- Final result: **{ABC, AD, ACE}** (3NF, lossless, dependency preserving!).
trap: Never skip Step 4 (adding a CK when E is missing) or Step 5 (pruning subset relation CB)!
```

### Q10 · 3NF Synthesis on a Relation Already in BCNF
```quiz
q: If a relation R is ALREADY in BCNF and you run the 3NF Synthesis Algorithm on it, can it ever produce a sub-relation that is NOT in BCNF?
a | Yes — merging FDs by LHS can introduce a non-BCNF dependency | Every LHS in the minimal cover Fc is still a superkey of R!
*b | No — every resulting relation stays in BCNF | Correct! In BCNF, every non-trivial FD in Fc has a superkey LHS, so no non-BCNF table can be formed.
explain: Because `R` is already in BCNF, every non-trivial FD `X → α` in the minimal cover `Fc` has `X` as a **superkey of `R`**. Therefore, `X` is also a superkey of the synthesized schema `Xα` (and no non-BCNF violation can appear inside it).
trap: You can run 3NF Synthesis *directly* on any relation without checking whether it starts in 3NF or BCNF!
```

### Q11 · `Compute3NF` — `R(A, B, C, D, E, F)`
```quiz
q: Run 3NF Synthesis on R(A, B, C, D, E, F) with F = {A → BCD, BC → DE, B → D, D → A}. What is the final decomposition (using CK AF)?
a | {ABC, BCE, BD, AD} | None of these 4 contains essential attribute F — violates losslessness!
*b | {ABC, BCE, BD, AD, AF} | Correct! Minimal cover merges to {A → BC, BC → E, B → D, D → A}; Step 4 adds CK AF; no subsets to drop.
c | {ABCD, BCDE, BD, AD, AF} | Forgot to remove redundant A → D (via A→B→D) and BC → D (via B→D) in Step 1!
explain:
- Step 1 (Minimal cover): Split RHS → {A→B, A→C, A→D, BC→D, BC→E, B→D, D→A}. Drop redundant A→D (A→B→D) and BC→D (B→D).
- Step 2 (Merge LHS): A→BC, BC→E, B→D, D→A.
- Step 3 (Emit tables): ABC, BCE, BD, AD.
- Step 4 (CK check): Essential = {F}. CKs include {AF, BF, DF}. Add AF.
- Step 5 (Prune): No table is a subset of another. Final: **{ABC, BCE, BD, AD, AF}**.
trap: Always compute the **minimal cover FIRST** before creating tables — skipping redundancy removal leaves bloated schemas!
```

### Q12 · Fundamental Normalization Guarantees
```quiz
q: For EVERY relation schema R and FD set F, which guarantees ALWAYS hold?
a | Both (BCNF + Lossless + DP) and (3NF + Lossless + DP) are always possible | Counterexample: R(ABC), {AB→C, C→B} has NO lossless DP BCNF split!
*b | (3NF + Lossless + DP) AND (BCNF + Lossless) are always possible; (BCNF + Lossless + DP) is NOT always possible | Correct!
c | Only (3NF + Lossless) is guaranteed; DP is never guaranteed | 3NF Synthesis ALWAYS preserves all FDs!
explain: Fundamental theorems:
1. **3NF + Lossless + DP:** ALWAYS possible (guaranteed by 3NF Synthesis / Bernstein's algorithm).
2. **BCNF + Lossless:** ALWAYS possible (guaranteed by top-down BCNF splitting).
3. **BCNF + Lossless + DP:** NOT always possible (e.g., `AB → C, C → B`).
trap: Remember the 3NF vs BCNF vs 4NF table: only 3NF guarantees **no lost FDs**, while BCNF guarantees **0% FD redundancy**!
```

### Q13 · 5-Schema 3NF Check (HW Exercise)
```quiz
q: Which of these 5 schemas are ALREADY in 3NF? (a) R(city,street,zip): {city,street→zip, zip→city} · (b) R(ABC): {A→B, B→C} · (c) R(ABCD): {AB→C, C→D, D→A} · (d) R(ABCD): {B→C, B→D} · (e) R(ABCD): {AB→C, BC→D, CD→A, AD→B}
*a | (a), (c), and (e) are in 3NF; (b) and (d) are NOT | Correct! (a), (c), (e) pass 3NF; (b) fails on B→C and (d) fails on B→C, B→D!
b | Only (a) and (e) | Check (c): CKs are {AB, BC, BD}, so ALL attributes are prime — (c) IS in 3NF!
c | All except (b) | Check (d): sole CK is AB; B→C and B→D violate 3NF (and 2NF)! Decompose (d) to {BCD, AB}.
explain:
- (a) CKs = {city,street}, {zip,street} → all prime → **IN 3NF**.
- (b) Sole CK = A → B→C is non-SK → non-prime → **NOT 3NF**.
- (c) CKs = {AB, BC, BD} → all prime → **IN 3NF**.
- (d) Sole CK = AB → B→C, B→D violate 3NF → **NOT 3NF** (decompose to `{BCD, AB}`).
- (e) CKs = {AB, BC, CD, AD} → every LHS is a CK → **IN 3NF (even BCNF)**.
trap: On (c), compute ALL CKs (`AB`, `BC`, `BD`) — missing `BC` or `BD` makes `C`/`D` look non-prime!
```

### Q14 · Deletion & FD Violations
```quiz
q: While DELETING a tuple from a database relation, do we ever need to verify any Functional Dependency (FD) violation?
a | Yes — deleting a parent row can violate an FD | That's a **Foreign Key** violation (Referential Integrity), NOT an FD violation!
*b | No — deletion can NEVER violate an FD | Correct! Removing tuples cannot create two rows with the same LHS and different RHS.
explain: An FD `X → Y` fails only when *two* rows exist with `t₁[X] = t₂[X]` and `t₁[Y] ≠ t₂[Y]`. Deleting rows only shrinks the table, so it can **never** introduce a conflicting pair. Only **insertions and modifications** trigger FD checking!
trap: Do not confuse **FD checking** (unaffected by deletion) with **Foreign Key / Referential Integrity** checking (triggered by deletion).
```

### Q15 · Definition of Dependency-Preserving Decomposition (MCQ)
```quiz
q: A decomposition D of relation R (with FD set F) is DEPENDENCY PRESERVING then:
*a | Each dependency of F can be enforced by dealing with an individual relation in D | Correct! (Either directly in one relation, or implied transitively via F₁ ∪ … ∪ Fₖ.)
b | Each dependency of F can be enforced combining 1+ relations, NOT individually | That describes a **non-DP** decomposition!
c | We need to join ALL relations of D to enforce dependencies of F | Way too strong — even non-DP decompositions only join subsets for lost FDs.
d | None of the above | Option (a) is exact!
explain: In `{AB, BC}` for `{A→B, B→C, A→C}`, enforcing `A→B` locally on `AB` and `B→C` locally on `BC` automatically enforces `A→C` with **zero joins**! So every FD of `F` is enforced without joining any tables.
trap: Don't reject (a) thinking `A → C` must sit physically inside a single table — transitive local enforcement counts!
```

### Q16 · Definition of NON-Dependency-Preserving Decomposition (MCQ)
```quiz
q: A decomposition D of relation R (with FD set F) is NOT dependency preserving. Which TWO statements are true? (A) Each FD enforced individually · (B) Some FDs may be enforced individually · (C) Some FDs need a join of one or more relations · (D) ALL FDs need a join
a | (A) and (D) | Both false! (A) is DP; (D) overstates — preserved FDs stay local!
*b | (B) and (C) | Correct! Local FDs (like C→B in {AC, BC}) stay individual; lost FDs (like AB→C) require joining!
c | (C) only | Misses (B): preserved FDs are still checked without joins.
explain: On `R(ABC), F = {AB→C, C→B}`, `D = {AC, BC}`: `C→B` is enforced inside `BC` (**B true**), while `AB→C` requires joining `AC ⋈ BC` on insert/update (**C true**).
trap: Notice the quantifiers *"some"* (`B, C`) vs *"each/all"* (`A, D`)!
```

### Q17 · Final HW 1 — `R(A, B, C, D), F = {A → B, B → C, C → D, D → A}`
```quiz
q: For R(A, B, C, D) with F = {A → B, B → C, C → D, D → A}, identify the CKs and whether it violates BCNF or 3NF.
a | CK = {A} only; fails 3NF and BCNF | It's a 4-cycle — every attribute derives every other!
*b | CKs = {A, B, C, D}; satisfies BOTH 3NF and BCNF (no decomposition needed!) | Correct! Every LHS (A, B, C, D) is a CK/superkey.
c | CKs = {A, B, C, D}; in 3NF but fails BCNF | Every single FD's LHS IS a superkey, so BCNF passes too!
explain: Compute closures: `A⁺ = B⁺ = C⁺ = D⁺ = {A, B, C, D}`. So all four single attributes `{A}, {B}, {C}, {D}` are candidate keys. Every FD has a superkey on the LHS → **already in BCNF (and 3NF)**; no decomposition required.
trap: Don't stop at finding just `{A}` — always check cycles!
```

### Q18 · Final HW 2 — `R(A, B, C, D), F = {B → C, B → D}`
```quiz
q: For R(A, B, C, D) with F = {B → C, B → D}, identify the unique CK and the clean lossless + DP BCNF/3NF decomposition.
a | CK = {B}; already in BCNF | Essential attribute A never appears on any RHS — A must be in the CK!
*b | CK = {AB}; fails 2NF, 3NF & BCNF → decompose into {BCD, AB} | Correct! Both BCD and AB are in BCNF, lossless (B → BCD), and DP!
c | CK = {AB}; in 2NF, fails 3NF → decompose into {BC, BD, AB} | B ⊂ AB determines non-prime C, D — fails 2NF too! (And merging B→C, B→D gives {BCD, AB}.)
explain:
- Essential attributes: `{A, B}` (`A` is completely isolated!). `(AB)⁺ = ABCD` → unique CK = **`AB`**.
- Prime = `{A, B}`, Non-prime = `{C, D}`.
- `B → C` and `B → D` are partial dependencies (`B ⊂ AB` → non-prime) → **fails 2NF, 3NF, and BCNF**.
- Clean decomposition (via both BCNF split on `B⁺ = BCD` and 3NF Synthesis merging `B → CD`): **`{BCD, AB}`** — both in BCNF, lossless (`B → BCD`), and DP!
trap: Never drop isolated attribute `A` from the candidate key!
```
