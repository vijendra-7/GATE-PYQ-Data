## 1. Outer Joins & Bag Semantics

### Q1 · Ullman Fig. 5.6 — Full Natural Outer Join (`U ⟗ V`)
```quiz
q: Given U(A,B,C) = {(1,2,3), (4,5,6), (7,8,9)} and V(B,C,D) = {(2,3,10), (2,3,11), (6,7,12)}, what is the schema and exact row set of the full natural outer join U ⟗ V?
a | Schema (A, U.B, U.C, V.B, V.C, D) with 5 tuples | Incorrect; natural outer join merges common attributes (B, C) so they appear only once.
*b | Schema (A, B, C, D) with 5 tuples: (1,2,3,10), (1,2,3,11), (4,5,6,NULL), (7,8,9,NULL), (NULL,6,7,12) | Correct! Two inner-join matches plus two dangling rows of U and one dangling row of V.
c | Schema (A, B, C, D) with 2 tuples: (1,2,3,10), (1,2,3,11) | Incorrect; that is the inner natural join U ⋈ V, which drops all dangling tuples.
d | Schema (A, B, C, D) with 4 tuples: (1,2,3,10), (1,2,3,11), (4,5,6,NULL), (7,8,9,NULL) | Incorrect; that is the left outer join U ⟕ V, omitting the dangling tuple from V.
explain: Match U and V on common attributes (B, C).
- Inner join U ⋈ V: (1,2,3) pairs with (2,3,10) and (2,3,11) → 2 tuples: (1,2,3,10) and (1,2,3,11).
- Dangling tuples of U: (4,5,6) and (7,8,9) have no matching (B,C) in V → padded with D = NULL.
- Dangling tuple of V: (6,7,12) has no matching (B,C) in U → padded with A = NULL.
- Full outer join combines all 2 + 2 + 1 = 5 tuples under merged schema (A, B, C, D).
trap: Unqualified "outer join" defaults to the full natural outer join (⟗), and textbook algebra writes NULL as ⊥.
```

### Q2 · Ullman Ex. 5.14(a) — Left Natural Outer Join (`U ⟕ V`)
```quiz
q: Using U(A,B,C) = {(1,2,3), (4,5,6), (7,8,9)} and V(B,C,D) = {(2,3,10), (2,3,11), (6,7,12)}, what is the result of the left natural outer join U ⟕ V?
a | 3 tuples: (1,2,3,10), (1,2,3,11), (NULL,6,7,12) | Incorrect; that is the right outer join U ⟖ V.
*b | 4 tuples: (1,2,3,10), (1,2,3,11), (4,5,6,NULL), (7,8,9,NULL) | Correct! Inner join rows plus only the dangling tuples of the left operand U.
c | 5 tuples including (NULL,6,7,12) | Incorrect; left outer join discards dangling tuples belonging only to V.
d | 2 tuples: (1,2,3,10), (1,2,3,11) | Incorrect; that drops U's unmatched rows (4,5,6) and (7,8,9).
explain: Left natural outer join keeps every tuple of U ⋈ V plus dangling tuples of the left relation U padded with NULL in D.
- Matched tuples: (1,2,3,10), (1,2,3,11).
- Dangling in U: (4,5,6,NULL), (7,8,9,NULL).
- Dangling in V: (6,7,12) is dropped. Total = 4 tuples on schema (A, B, C, D).
trap: Never confuse left outer join with a "left inner join" — no such operator as left/right inner join exists.
```

### Q3 · Ullman Ex. 5.14(b) — Right Natural Outer Join (`U ⟖ V`)
```quiz
q: Using U(A,B,C) = {(1,2,3), (4,5,6), (7,8,9)} and V(B,C,D) = {(2,3,10), (2,3,11), (6,7,12)}, what is the result of the right natural outer join U ⟖ V?
*a | 3 tuples: (1,2,3,10), (1,2,3,11), (NULL,6,7,12) | Correct! Inner join rows plus only the dangling tuple (6,7,12) of the right operand V.
b | 4 tuples: (1,2,3,10), (1,2,3,11), (4,5,6,NULL), (7,8,9,NULL) | Incorrect; that is U ⟕ V.
c | 5 tuples including dangling rows from both U and V | Incorrect; that is U ⟗ V.
d | 2 tuples: (1,2,3,10), (1,2,3,11) | Incorrect; (6,7,12) from V must be preserved with A = NULL.
explain: Right natural outer join preserves all tuples in V.
- Matched tuples: (1,2,3,10), (1,2,3,11).
- Dangling in V: (6,7,12) padded with A = NULL → (NULL,6,7,12).
- Dangling in U: (4,5,6) and (7,8,9) are discarded. Total = 3 tuples on schema (A, B, C, D).
trap: Common attributes (B, C) still appear only once in a natural right outer join.
```

### Q4 · Ullman Ex. 5.15(a) — Full Theta Outer Join (`U ⟗_{A > V.C} V`)
```quiz
q: For U(A,B,C) = {(1,2,3), (4,5,6), (7,8,9)} and V(B,C,D) = {(2,3,10), (2,3,11), (6,7,12)}, what are the schema and row count of U ⟗_{A > V.C} V?
a | Schema (A, B, C, D) with 6 tuples | Incorrect; theta outer join never merges common attribute names B and C.
b | Schema (A, U.B, U.C, V.B, V.C, D) with 4 tuples | Incorrect; that is the theta inner join, missing the two dangling tuples.
*c | Schema (A, U.B, U.C, V.B, V.C, D) with 6 tuples | Correct! 4 matched rows plus (1,2,3,NULL,NULL,NULL) and (NULL,NULL,NULL,6,7,12).
d | Schema (A, U.B, U.C, V.B, V.C, D) with 8 tuples | Incorrect; 7 > 7 is FALSE, so (7,8,9) does not match (6,7,12).
explain: Evaluate U.A > V.C on all 3 × 3 pairs, keeping both U and V columns qualified.
- (4,5,6) matches (2,3,10) and (2,3,11) because 4 > 3 (2 rows).
- (7,8,9) matches (2,3,10) and (2,3,11) because 7 > 3; fails 7 > 7 against (6,7,12) (2 rows).
- Dangling in U: (1,2,3) fails 1 > 3 and 1 > 7 → padded as (1,2,3,NULL,NULL,NULL).
- Dangling in V: (6,7,12) has no A > 7 → padded as (NULL,NULL,NULL,6,7,12).
- Total = 4 + 1 + 1 = 6 rows with schema (A, U.B, U.C, V.B, V.C, D).
trap: Notice the dangling row (1,2,3) gets NULL in V.B, V.C, AND D (three NULLs, not just D).
```

### Q5 · Ullman Ex. 5.15(b) — Left & Right Theta Outer Joins (`U ⟕_{A > V.C} V` & `U ⟖_{A > V.C} V`)
```quiz
q: Using U and V from Q4 with condition A > V.C, how many tuples appear in the left theta outer join (U ⟕_{A > V.C} V) and right theta outer join (U ⟖_{A > V.C} V), and which dangling tuple appears in each?
a | Left: 4 rows (none); Right: 6 rows (both dangling) | Incorrect; left retains U's dangling row and right retains only V's dangling row.
*b | Left: 5 rows with (1,2,3,NULL,NULL,NULL); Right: 5 rows with (NULL,NULL,NULL,6,7,12) | Correct! Each keeps the 4 theta-joined rows plus the dangling row from its own side.
c | Left: 5 rows with (NULL,NULL,NULL,6,7,12); Right: 5 rows with (1,2,3,NULL,NULL,NULL) | Incorrect; the left and right dangling rows are swapped.
d | Left: 6 rows; Right: 6 rows | Incorrect; only the full theta outer join keeps dangling tuples from both sides.
explain: Start from the 4 matched rows of U ⋈_{A > V.C} V.
- Left theta outer join U ⟕_{A > V.C} V adds only U's unmatched row (1,2,3,NULL,NULL,NULL) → 5 rows.
- Right theta outer join U ⟖_{A > V.C} V adds only V's unmatched row (NULL,NULL,NULL,6,7,12) → 5 rows.
trap: On the slide board scan, the full theta outer join symbol briefly resembled ⟗_L even though the annotation wrote "+ Add Dangling Tuples of R, S" (full outer join, 6 rows).
```

### Q6 · Ullman Ex. 5.2.1(k) — Left Natural Outer Join with Bag Semantics (`R ⟕ S`)
```quiz
q: Given bag relations R(A,B) = {(0,1), (2,3), (0,1), (2,4), (3,4)} (5 rows) and S(B,C) = {(0,1), (2,4), (2,5), (3,4), (0,2), (3,4)} (6 rows), how many tuples are in R ⟕ S under bag semantics (and how many under set semantics)?
a | 4 tuples in bag; 4 tuples in set | Incorrect; duplicates (0,1) in R and (3,4) in S double their appearances under bag semantics.
*b | 6 tuples in bag; 4 tuples in set | Correct! Bag: (2,3,4)×2, (0,1,NULL)×2, (2,4,NULL), (3,4,NULL).
c | 5 tuples in bag; 3 tuples in set | Incorrect; (2,3) matches two copies of (3,4) in S, yielding two (2,3,4) rows in bag mode.
d | 10 tuples in bag; 8 tuples in set | Incorrect; those are the full natural outer join counts (R ⟗ S).
explain: Join R and S on common attribute B, preserving duplicate rows for bag semantics.
- Matches (B = 3): (2,3) in R joins with both (3,4) tuples in S → (2,3,4), (2,3,4) (2 rows in bag; 1 row in set).
- Dangling tuples of R (B = 1 or B = 4 have no match in S): (0,1,NULL), (0,1,NULL), (2,4,NULL), (3,4,NULL) (4 rows in bag; 3 rows in set).
- Total R ⟕ S = 2 + 4 = 6 rows in bag semantics (1 + 3 = 4 rows in set semantics).
trap: Always inspect raw input lists for exact duplicate rows — R repeats (0,1) and S repeats (3,4)!
```

### Q7 · Ullman Ex. 5.2.1(l) — Right Natural Outer Join with Bag Semantics (`R ⟖ S`)
```quiz
q: Using the same bag relations R(A,B) = {(0,1), (2,3), (0,1), (2,4), (3,4)} and S(B,C) = {(0,1), (2,4), (2,5), (3,4), (0,2), (3,4)}, what is the exact result of R ⟖ S under bag semantics?
a | 5 tuples: (2,3,4), (NULL,0,1), (NULL,2,4), (NULL,2,5), (NULL,0,2) | Incorrect; that is set semantics (deduplicating the two (3,4) rows in S).
*b | 6 tuples: (2,3,4), (2,3,4), (NULL,0,1), (NULL,2,4), (NULL,2,5), (NULL,0,2) | Correct! Two matched (2,3,4) tuples plus four dangling tuples of S (B ∈ {0, 2}).
c | 6 tuples including (0,1,NULL)×2 | Incorrect; left-side dangling tuples from R are excluded in R ⟖ S.
d | 8 tuples including (2,4,NULL) and (3,4,NULL) | Incorrect; R's dangling rows do not appear in a right outer join.
explain: Every tuple in S (6 rows total) produces at least one output row in R ⟖ S.
- B = 3 matches (2,3) in R: both copies of (3,4) yield (2,3,4) and (2,3,4).
- B = 0 and B = 2 in S have no matching B in R: (NULL,0,1), (NULL,0,2), (NULL,2,4), (NULL,2,5).
- Bag count = 2 + 4 = 6 rows (set count = 1 + 4 = 5 rows).
trap: Notice R ⟖ S has schema (A, B, C) — common attribute B appears once.
```

### Q8 · Ullman Ex. 5.2.1(m) — Full Natural Outer Join with Bag Semantics (`R ⟗ S`)
```quiz
q: For bag relations R(A,B) = {(0,1), (2,3), (0,1), (2,4), (3,4)} and S(B,C) = {(0,1), (2,4), (2,5), (3,4), (0,2), (3,4)}, how many tuples are in R ⟗ S under bag semantics (and under set semantics)?
a | 12 tuples in bag; 9 tuples in set | Incorrect; matched tuples (2,3,4) are not added twice from left and right.
b | 6 tuples in bag; 5 tuples in set | Incorrect; that drops dangling rows from one operand.
*c | 10 tuples in bag; 8 tuples in set | Correct! 2 matched + 4 dangling from R + 4 dangling from S = 10 (bag); 1 + 3 + 4 = 8 (set).
d | 8 tuples in bag; 6 tuples in set | Incorrect; undercounts the bag duplicates (0,1) and (3,4).
explain: Combine the inner join with both dangling sets:
- Inner join R ⋈ S: (2,3,4), (2,3,4) [bag: 2 | set: 1].
- Dangling of R: (0,1,NULL), (0,1,NULL), (2,4,NULL), (3,4,NULL) [bag: 4 | set: 3].
- Dangling of S: (NULL,0,1), (NULL,0,2), (NULL,2,4), (NULL,2,5) [bag: 4 | set: 4].
- Total = 2 + 4 + 4 = 10 tuples (bag), or 1 + 3 + 4 = 8 tuples (set).
trap: Check |R ⟗ S| = |R ⟕ S| + |dangling(S)| = 6 + 4 = 10 (bag).
```

### Q9 · Ullman Ex. 5.2.1(n) — Full Theta Outer Join with Bag Semantics (`R ⟗_{R.B < S.B} S`)
```quiz
q: For bag relations R(A,B) = {(0,1), (2,3), (0,1), (2,4), (3,4)} and S(B,C) = {(0,1), (2,4), (2,5), (3,4), (0,2), (3,4)}, how many tuples are in R ⟗_{R.B < S.B} S on schema (A, R.B, S.B, C) under bag semantics (and under set semantics)?
a | 11 tuples in bag; 7 tuples in set | Incorrect; check (2,3) in R — does 3 < 3 hold? No, (2,3) is dangling!
*b | 13 tuples in bag; 8 tuples in set | Correct! 8 joined rows (bag) + 3 dangling rows of R + 2 dangling rows of S = 13 (bag); 3 + 3 + 2 = 8 (set).
c | 15 tuples in bag; 10 tuples in set | Incorrect; (2,3) does NOT match either (3,4) tuple under strict inequality <.
d | 10 tuples in bag; 8 tuples in set | Incorrect; 10 is the natural FOJ count, not the theta FOJ R.B < S.B count.
explain: Test strict inequality R.B < S.B across every pair:
- R.B = 1 matches S.B ∈ {2, 2, 3, 3} → 4 rows per copy of (0,1). With 2 copies of (0,1) in R: 2 × 4 = 8 joined rows in bag: (0,1,2,4), (0,1,2,5), (0,1,3,4), (0,1,3,4) repeated twice. (Set mode: 3 unique joined rows.)
- Dangling of R (no S.B strictly greater than 3 or 4): (2,3,NULL,NULL), (2,4,NULL,NULL), (3,4,NULL,NULL) → 3 rows in both bag and set.
- Dangling of S (no R.B strictly less than 0): (NULL,NULL,0,1), (NULL,NULL,0,2) → 2 rows in both bag and set.
- Total = 8 + 3 + 2 = 13 rows (bag), or 3 + 3 + 2 = 8 rows (set).
trap: Strict < excludes R.B = 3 vs S.B = 3, leaving (2,3) dangling — and each dangling row pads BOTH columns of the missing relation with NULL.
```

## 2. Core Operator Exercises, SQL Translations & Identities

### Q10 · R1 & R2 (a) — Intersection (`R1 ∩ R2`)
```quiz
q: Given R1(ID, A, B) = {(0,A0,B0), (1,A1,B1), (2,A2,B3)} and R2(ID, B, D, E) = {(0,B0,D0,E0), (2,B99,D2,E2), (3,B3,D3,E3)}, what is the result of R1 ∩ R2 (intersection)?
*a | Invalid (not union-compatible) | Correct! R1 has degree 3 and schema (ID,A,B), while R2 has degree 4 and schema (ID,B,D,E).
b | {(0, B0)} | Incorrect; intersection compares entire tuples, never just common columns.
c | {(0, A0, B0, D0, E0)} | Incorrect; that is R1 ⋈ R2 (natural join), not intersection.
d | Empty table with schema (ID, A, B) | Incorrect; the expression is syntactically/type invalid, not a valid empty result.
explain: Set intersection (∩) requires union compatibility: identical degree and compatible attribute domains.
- |schema(R1)| = 3 vs |schema(R2)| = 4 → incompatible! Therefore R1 ∩ R2 is Invalid.
- Note: On the printed slide, sub-parts jump directly from a. to c. and d. (sub-part b. is absent on the original slide).
trap: Never confuse intersecting tuples (same schema required) with matching common columns (natural join).
```

### Q11 · R1 & R2 (c) — Natural Join (`R1 ⋈ R2`)
```quiz
q: Using R1(ID, A, B) = {(0,A0,B0), (1,A1,B1), (2,A2,B3)} and R2(ID, B, D, E) = {(0,B0,D0,E0), (2,B99,D2,E2), (3,B3,D3,E3)}, what is R1 ⋈ R2 (natural join)?
a | {(0,A0,B0,D0,E0), (2,A2,B3,D2,E2)} | Incorrect; ID = 2 also requires matching B, and B3 ≠ B99!
*b | {(0, A0, B0, D0, E0)} on schema (ID, A, B, D, E) | Correct! Natural join equates ALL common attributes (both ID and B), and only row 0 matches on both.
c | {(0, A0, B0, 0, B0, D0, E0)} on schema (R1.ID, A, R1.B, R2.ID, R2.B, D, E) | Incorrect; natural join drops duplicate common attributes ID and B.
d | Empty relation | Incorrect; (0, A0, B0) and (0, B0, D0, E0) match on both ID = 0 and B = B0.
explain: Identify ALL attributes common to R1 and R2: {ID, B}.
- Row ID = 0: R1 has B = B0, R2 has B = B0 → MATCH! Output (0, A0, B0, D0, E0).
- Row ID = 1: no ID = 1 in R2 → no match.
- Row ID = 2: R1 has B = B3, R2 has B = B99 → B3 ≠ B99, so NO match!
- Row ID = 3: no ID = 3 in R1 → no match.
trap: Natural join NEVER joins only on ID when B is also shared by both schemas.
```

### Q12 · R1 & R2 (d) — Left Theta Outer Join (`R1 ⟕ R2 on R1.ID = R2.ID`)
```quiz
q: Using R1(ID, A, B) = {(0,A0,B0), (1,A1,B1), (2,A2,B3)} and R2(ID, B, D, E) = {(0,B0,D0,E0), (2,B99,D2,E2), (3,B3,D3,E3)}, what is R1 ⟕ R2 on R1.ID = R2.ID?
a | 2 tuples: ID=0 and ID=1 (with NULLs) | Incorrect; ID=2 matches on R1.ID = R2.ID even though B3 ≠ B99!
b | 3 tuples with merged columns (ID, A, B, D, E) | Incorrect; the explicit ON condition makes this a theta left outer join, keeping R1.ID/R2.ID and R1.B/R2.B separate.
*c | 3 tuples on (R1.ID, A, R1.B, R2.ID, R2.B, D, E): (0,A0,B0,0,B0,D0,E0), (2,A2,B3,2,B99,D2,E2), (1,A1,B1,NULL,NULL,NULL,NULL) | Correct! Only R1.ID = R2.ID is checked, so row 2 joins (keeping B3 and B99) and row 1 is padded with 4 NULLs.
d | 4 tuples including (NULL,NULL,NULL,3,B3,D3,E3) | Incorrect; left outer join does not retain unmatched rows of R2.
explain: Because the predicate is explicitly R1.ID = R2.ID (not natural join), B is NOT compared!
- ID = 0 matches → (0, A0, B0, 0, B0, D0, E0).
- ID = 2 matches → (2, A2, B3, 2, B99, D2, E2).
- ID = 1 has no match in R2 → dangling tuple of R1, padded across all 4 columns of R2: (1, A1, B1, NULL, NULL, NULL, NULL).
- ID = 3 belongs only to R2 → dropped in a left outer join.
trap: In R1 ⟕_{R1.ID = R2.ID} R2, the dangling tuple gets 4 NULLs (not 2) because R2's ID and B columns are kept separately.
```

### Q13 · Natural Join Schema — `R(A,B,C,D) ⋈ S(A,C,E)`
```quiz
q: Given schemas R(A, B, C, D) and S(A, C, E), what is the schema of R ⋈ S?
a | (A, B, C, D, A, C, E) — degree 7 | Incorrect; equijoin retains duplicate copies, not natural join.
*b | (A, B, C, D, E) — degree 5 | Correct! Natural join outputs schema(R) ∪ schema(S), listing common attributes A and C once.
c | (A, C) — degree 2 | Incorrect; that lists only the common attributes, dropping B, D, and E.
d | Invalid schema | Incorrect; natural join is defined for any two relations.
explain: schema(R ⋈ S) = {A, B, C, D} ∪ {A, C, E} = {A, B, C, D, E} (degree 4 + 3 − 2 = 5).
trap: Always subtract |R ∩ S| from |R| + |S| to find the degree of a natural join.
```

### Q14 · Natural Join Schema — Disjoint `R(A,B,C) ⋈ S(D,E)`
```quiz
q: Given disjoint schemas R(A, B, C) and S(D, E), what is R ⋈ S?
a | Empty relation on (A, B, C, D, E) | Incorrect; zero common attributes means zero equality filters, so every pair passes!
*b | R × S on schema (A, B, C, D, E) | Correct! When R ∩ S = ∅, natural join degenerates into the Cartesian product R × S.
c | Invalid (no common attribute) | Incorrect; natural join is still well-defined with an empty conjunction (TRUE).
d | R ∪ S | Incorrect; schemas differ in degree and domains.
explain: With zero common attributes, the equality predicate over R ∩ S is vacuous (evaluates to TRUE for every pair). Thus R ⋈ S ≡ R × S with schema (A, B, C, D, E) and cardinality |R| × |S|.
trap: Also remember: R ⟗ S = R × S holds only when BOTH R and S are non-empty!
```

### Q15 · Natural Join Schema — Identical `R(A,B) ⋈ S(A,B)`
```quiz
q: Given identical schemas R(A, B) and S(A, B) with no NULL values, what is R ⋈ S?
a | R × S on schema (R.A, R.B, S.A, S.B) | Incorrect; R and S share both A and B, so tuples must match on both.
b | R ∪ S on schema (A, B) | Incorrect; natural join requires agreement in both relations, not either.
*c | R ∩ S on schema (A, B) | Correct! Equating all identical attributes retains exactly the tuples common to both relations (assuming no NULLs).
d | R − S on schema (A, B) | Incorrect; matching tuples are kept, not removed.
explain: Common attributes = {A, B}. A tuple (a, b) survives R ⋈ S iff (a, b) ∈ R and (a, b) ∈ S (with no NULLs), which is exactly R ∩ S on schema (A, B).
trap: If NULL values exist, R ∩ S treats NULL = NULL (keeps matching rows) while R ⋈ S drops rows containing NULL!
```

### Q16 · Question 4 (3 points) — Right Outer Join Definition
```quiz
q: If we have two relations, A and B, A RIGHT OUTER JOIN B ON A.id = B.id returns:
a | All rows in A and matching rows in B, where there is no match in B null values will appear | Incorrect; that describes a LEFT OUTER JOIN.
*b | All rows in B and matching rows in A, where there is no match in A, null values will appear | Correct! RIGHT OUTER JOIN preserves every tuple of the right operand B, padding A's attributes with NULL when unmatched.
c | All rows in both tables, where there is no match in a relation null values will appear | Incorrect; that describes a FULL OUTER JOIN.
d | None of these | Incorrect; option b is exact.
e | Only matching rows in A and B | Incorrect; that describes an inner join.
explain: By definition, A RIGHT OUTER JOIN B ON condition keeps:
- Every matched pair satisfying A.id = B.id.
- Every unmatched (dangling) tuple of B, with NULLs filling all attributes of A.
- Unmatched tuples of A are excluded.
trap: Keep all 5 options straight — here the slide quiz includes a fifth option (e) for inner join.
```

### Q17 · T1 & T2 HW (a) — SQL for `σ_{A=10}(T2)`
```quiz
q: Given T1(P,R,C) = {(10,a,5),(15,b,8),(25,a,6),(15,b,5),(10,b,6)} and T2(A,B,C) = {(10,b,6),(25,c,3),(10,b,5),(25,c,6)}, which SQL query matches σ_{A=10}(T2) (and how many rows does it return)?
*a | SELECT DISTINCT * FROM T2 WHERE A = 10; → 2 rows: (10,b,6), (10,b,5) | Correct! Selection filters rows where A = 10 and keeps all columns (DISTINCT preserves set semantics).
b | SELECT A FROM T2 WHERE A = 10; → 1 row: (10) | Incorrect; σ retains every attribute of T2, not just A.
c | SELECT * FROM T2 WHERE A > 10; → 2 rows: (25,c,3), (25,c,6) | Incorrect; predicate is A = 10, not A > 10.
d | SELECT * FROM T1 WHERE P = 10; → 2 rows: (10,a,5), (10,b,6) | Incorrect; the query operates on T2, not T1.
explain: σ_{A=10}(T2) inspects each of the 4 rows of T2:
- (10,b,6) matches ✓
- (25,c,3) fails
- (10,b,5) matches ✓
- (25,c,6) fails
- In set-based RA, SELECT DISTINCT * FROM T2 WHERE A = 10; yields 2 tuples (same here without DISTINCT since rows are distinct).
trap: Pure relational algebra eliminates duplicates; plain SQL SELECT preserves duplicates unless DISTINCT is written.
```

### Q18 · T1 & T2 HW (b) — SQL for `π_{A,B}(T2)`
```quiz
q: Using T2(A,B,C) = {(10,b,6),(25,c,3),(10,b,5),(25,c,6)}, which SQL query matches π_{A,B}(T2) in strict set-based relational algebra?
a | SELECT A, B FROM T2; → 4 rows: (10,b), (25,c), (10,b), (25,c) | Incorrect; omitting DISTINCT leaves duplicate tuples from bag semantics in SQL.
*b | SELECT DISTINCT A, B FROM T2; → 2 rows: (10,b), (25,c) | Correct! Projection in relational algebra automatically eliminates duplicates.
c | SELECT DISTINCT C FROM T2; → 3 rows: (6), (3), (5) | Incorrect; wrong projected columns.
d | SELECT * FROM T2; → 4 rows | Incorrect; keeps column C instead of projecting A and B.
explain: Drop column C from all 4 rows of T2 → multiset {(10,b), (25,c), (10,b), (25,c)}. Deduplicating for set semantics leaves 2 rows: (10,b) and (25,c). SQL requires DISTINCT to match RA π.
trap: Forgetting DISTINCT when translating π to SQL is one of the most frequent exam errors.
```

### Q19 · T1 & T2 HW (c) — SQL for `T1 equijoin (T1.C = T2.C) T2`
```quiz
q: Using T1(P,R,C) = {(10,a,5),(15,b,8),(25,a,6),(15,b,5),(10,b,6)} and T2(A,B,C) = {(10,b,6),(25,c,3),(10,b,5),(25,c,6)}, which SQL query matches T1 ⋈_{T1.C = T2.C} T2 and how many rows result?
a | SELECT * FROM T1 NATURAL JOIN T2; → 6 rows on 5 columns | Incorrect; NATURAL JOIN merges C into a single column; equijoin keeps both T1.C and T2.C.
*b | SELECT * FROM T1 JOIN T2 ON T1.C = T2.C; → 6 rows on 6 columns (P, R, T1.C, A, B, T2.C) | Correct! C=5 gives 2×1=2 rows, C=6 gives 2×2=4 rows, C=8 and C=3 give 0 → 6 rows total.
c | SELECT * FROM T1 JOIN T2 ON T1.C = T2.C; → 4 rows | Incorrect; C=6 pairs 2 rows of T1 with 2 rows of T2 (4 pairs), plus 2 pairs for C=5 = 6.
d | SELECT * FROM T1 LEFT OUTER JOIN T2 ON T1.C = T2.C; → 7 rows | Incorrect; that adds dangling row (15,b,8).
explain: Group by C values across T1 (5: 2 rows, 6: 2 rows, 8: 1 row) and T2 (3: 1 row, 5: 1 row, 6: 2 rows):
- C = 5: 2 × 1 = 2 rows: (10,a,5,10,b,5), (15,b,5,10,b,5).
- C = 6: 2 × 2 = 4 rows: (25,a,6,10,b,6), (25,a,6,25,c,6), (10,b,6,10,b,6), (10,b,6,25,c,6).
- C = 8 (only T1) and C = 3 (only T2): 0 rows. Total = 6 rows, 6 columns.
trap: Count multiplicity per join key value: sum over v of count_T1(v) × count_T2(v).
```

### Q20 · T1 & T2 HW (d) — SQL for `T1 natural-join T2`
```quiz
q: Using T1(P,R,C) and T2(A,B,C) from Q19, which SQL query corresponds to T1 ⋈ T2 (natural join) and what is its degree and cardinality?
*a | SELECT * FROM T1 NATURAL JOIN T2; → degree 5 (P, R, C, A, B), 6 rows | Correct! Only C is common between T1 and T2, so C appears once and 6 matched rows survive.
b | SELECT * FROM T1 JOIN T2 ON T1.C = T2.C; → degree 6, 6 rows | Incorrect; ON keeps both T1.C and T2.C.
c | SELECT * FROM T1 NATURAL JOIN T2; → degree 5, 7 rows | Incorrect; (15,b,8) does not match any row in T2.
d | SELECT * FROM T1 CROSS JOIN T2; → degree 6, 20 rows | Incorrect; T1 and T2 share attribute C.
explain: The sole common attribute is C, so NATURAL JOIN equates T1.C = T2.C and merges C once: schema (P, R, C, A, B) with degree 5 and 2×1 + 2×2 = 6 tuples.
trap: Natural join matches rows identical to equijoin on C here, differing only by removing the duplicate C column.
```

### Q21 · T1 & T2 HW (e) — SQL for `T1 left-outer-join (T1.C = T2.C) T2`
```quiz
q: Using T1(P,R,C) and T2(A,B,C) from Q19, which SQL query matches T1 ⟕_{T1.C = T2.C} T2 and how many rows does it output?
a | SELECT * FROM T1 RIGHT OUTER JOIN T2 ON T1.C = T2.C; → 7 rows | Incorrect; that pads (25,c,3) from T2 instead of (15,b,8) from T1.
b | SELECT * FROM T1 FULL OUTER JOIN T2 ON T1.C = T2.C; → 8 rows | Incorrect; full outer join keeps both (15,b,8) and (25,c,3).
*c | SELECT * FROM T1 LEFT OUTER JOIN T2 ON T1.C = T2.C; → 7 rows (includes (15,b,8,NULL,NULL,NULL)) | Correct! 6 matched rows plus T1's single dangling row (15,b,8).
d | SELECT * FROM T1 LEFT OUTER JOIN T2 ON T1.C = T2.C; → 6 rows | Incorrect; omits the unmatched T1 row (15,b,8).
explain: Keep the 6 matched rows from T1 ⋈_{T1.C = T2.C} T2 and check dangling rows in T1:
- C ∈ {5, 6} matched; only (15,b,8) has no C = 8 in T2 → append (15, b, 8, NULL, NULL, NULL).
- Total = 6 + 1 = 7 rows on 6 columns (P, R, T1.C, A, B, T2.C).
trap: (25,c,3) in T2 is dangling on the RIGHT side, so it is dropped in a LEFT outer join.
```

### Q22 · T1 & T2 HW (f) — SQL for `T1 × T2`
```quiz
q: Using T1(P,R,C) (5 rows) and T2(A,B,C) (4 rows), which SQL query matches T1 × T2 and how many rows and columns result?
a | SELECT * FROM T1 JOIN T2; → 9 rows, 6 columns | Incorrect; Cartesian product multiplies cardinalities (5 × 4), never adds them.
*b | SELECT * FROM T1 CROSS JOIN T2; → 20 rows, 6 columns | Correct! Equivalently SELECT * FROM T1, T2; yields 5 × 4 = 20 rows across 3 + 3 = 6 columns.
c | SELECT * FROM T1 CROSS JOIN T2; → 20 rows, 5 columns | Incorrect; × never merges common attribute C.
d | SELECT * FROM T1 NATURAL JOIN T2; → 6 rows, 5 columns | Incorrect; that equates C instead of forming all pairs.
explain: Cartesian product pairs every row of T1 (5 rows) with every row of T2 (4 rows) → 5 × 4 = 20 rows, keeping all 3 + 3 = 6 columns (P, R, T1.C, A, B, T2.C).
trap: Remember SQL also accepts the comma form: SELECT * FROM T1, T2;.
```

### Q23 · T1 & T2 HW (g) — SQL for `T1 ∩ T2`
```quiz
q: Using T1(P,R,C) = {(10,a,5),(15,b,8),(25,a,6),(15,b,5),(10,b,6)} and T2(A,B,C) = {(10,b,6),(25,c,3),(10,b,5),(25,c,6)}, assuming positional domain compatibility (int, char, int), what does SELECT * FROM T1 INTERSECT SELECT * FROM T2; return?
*a | 1 row: (10, b, 6) | Correct! Only (10, b, 6) appears identically in both T1 and T2.
b | 2 rows: (10, b, 6), (10, b, 5) | Incorrect; T1 has (10,a,5) and (15,b,5), NOT (10,b,5).
c | Empty set | Incorrect; row 5 of T1 and row 1 of T2 are both (10, b, 6).
d | 3 rows | Incorrect; only one row matches across all three attributes.
explain: Compare rows positionally across T1 and T2 (matching (int, char, int) domains):
- (10,a,5) ∉ T2; (15,b,8) ∉ T2; (25,a,6) ∉ T2; (15,b,5) ∉ T2; (10,b,6) ∈ T2 ✓.
- Result: {(10, b, 6)} with schema taken from LHS (P, R, C) in positional algebra.
trap: In strict named algebra where attribute names must also match, P ≠ A and R ≠ B would require renaming first.
```

### Q24 · T1, T2 & T3 HW (a) — `σ_{P=10}(T1)`
```quiz
q: Given T1(P,R,C) = {(10,a,5),(15,b,8),(25,a,6),(15,b,5),(10,b,6)}, what is the exact result of σ_{P=10}(T1)?
a | {(10, a, 5)} | Incorrect; row 5 also has P = 10.
*b | Schema (P, R, C) with 2 rows: (10, a, 5), (10, b, 6) | Correct! Selection keeps all columns and selects rows 1 and 5 where P = 10.
c | {(a, 5), (b, 6)} | Incorrect; σ never drops column P.
d | {(10, b, 6), (10, b, 5)} | Incorrect; those rows belong to T2, not T1.
explain: Scan T1 for P = 10: row 1 (10,a,5) ✓, row 2 (15,b,8) ✗, row 3 (25,a,6) ✗, row 4 (15,b,5) ✗, row 5 (10,b,6) ✓. Output retains header (P, R, C) with 2 rows.
trap: Always write the output schema header (P, R, C) when showing a resulting table.
```

### Q25 · T1, T2 & T3 HW (b) — `σ_{A=10 and C>5}(T2)`
```quiz
q: Given T2(A,B,C) = {(10,b,6),(25,c,3),(10,b,5),(25,c,6)}, what is the result of σ_{A=10 and C>5}(T2)?
a | {(10, b, 6), (10, b, 5)} | Incorrect; 5 > 5 is FALSE!
*b | Schema (A, B, C) with 1 row: (10, b, 6) | Correct! Only row 1 satisfies both A = 10 and strict inequality C > 5.
c | {(10, b, 6), (25, c, 6)} | Incorrect; row 4 fails A = 10.
d | Empty table | Incorrect; (10, b, 6) has A = 10 and 6 > 5.
explain: Evaluate A = 10 ∧ C > 5 row by row in T2:
- (10,b,6): TRUE ∧ TRUE → TRUE ✓.
- (25,c,3): FALSE.
- (10,b,5): TRUE ∧ (5 > 5 FALSE) → FALSE.
- (25,c,6): FALSE.
- Output: 1 tuple {(10, b, 6)} on (A, B, C).
trap: Strict inequality > excludes boundary equality C = 5.
```

### Q26 · T1, T2 & T3 HW (c) — Missing/Clipped Operator on `(T1)` (Scan Audit)
```quiz
q: On the three-table homework slide (T1, T2, T3), sub-part c) reads "[clipped operator] (T1)" with the operator symbol absent in the scanned page. What is the safest way to handle an unreadable operator when verifying study notes?
a | Assume it is π_{P,R}(T1) and treat it as verified exam output | Incorrect; never fabricate a missing symbol from a clipped scan.
*b | Flag sub-part c) as unrendered in the scan audit without fabricating the missing operator or answer | Correct! Preserving honesty about scan dropouts avoids planting invented exam solutions.
c | Assume it is σ_{C>5}(T1) because b) uses C>5 | Incorrect; guessing from an adjacent part violates factual accuracy.
d | Silently delete sub-part c) from the practice deck | Incorrect; every printed sub-part must be accounted for explicitly.
explain: On that slide, the handwritten/printed symbol directly before "(T1)" did not render in the scan.
- Never guess or silently delete a sub-part; document it in extras_glossary_typos_figures.md under the coverage/typos audit so the learner can inspect the original recording if needed.
trap: Fabrication looks confident in revision notes but silently corrupts study accuracy.
```

### Q27 · T1, T2 & T3 HW (d) — `π_{A,B}(T2)`
```quiz
q: Given T2(A,B,C) = {(10,b,6),(25,c,3),(10,b,5),(25,c,6)}, what is the exact set-based result of π_{A,B}(T2)?
a | 4 rows: (10,b), (25,c), (10,b), (25,c) | Incorrect; set-based relational algebra removes duplicates.
*b | Schema (A, B) with 2 rows: (10, b), (25, c) | Correct! Projecting away C collapses both pairs of duplicates.
c | Schema (A, B, C) with 2 rows | Incorrect; column C is projected out.
d | 3 rows | Incorrect; (10,b) and (25,c) are the only two unique pairs.
explain: Retaining only (A, B) yields {(10,b), (25,c), (10,b), (25,c)}. Eliminating duplicates leaves 2 rows on schema (A, B).
trap: Unlike default SQL SELECT A, B, mathematical π always deduplicates.
```

### Q28 · T1, T2 & T3 HW (e) — `T1 × T3`
```quiz
q: Given T1(P,R,C) with 5 rows and T3(A,B,C) = {(10,b,6),(30,c,3),(25,c,6)} with 3 rows, what are the schema, degree, and row count of T1 × T3?
a | Schema (P, R, C, A, B) — 5 columns, 8 rows | Incorrect; × neither merges C nor adds row counts.
b | Schema (P, R, T1.C, A, B, T3.C) — 6 columns, 8 rows | Incorrect; cardinality multiplies (5 × 3 = 15), not adds (5 + 3 = 8).
*c | Schema (P, R, T1.C, A, B, T3.C) — 6 columns, 15 rows | Correct! Every row of T1 pairs with all 3 rows of T3 → 5 × 3 = 15 rows, degree 3 + 3 = 6.
d | Schema (P, R, C, A, B) — 5 columns, 4 rows | Incorrect; that describes natural join T1 ⋈ T3, not Cartesian product.
explain: Cartesian product has:
- Degree = degree(T1) + degree(T3) = 3 + 3 = 6 columns: (P, R, T1.C, A, B, T3.C).
- Cardinality = |T1| × |T3| = 5 × 3 = 15 tuples.
trap: Remember to disambiguate the shared attribute name C using table qualifiers T1.C and T3.C.
```

### Q29 · Exercise B (j) — `π_{P,B}(σ_{R<6}(r))`
```quiz
q: Given r(P,B,R) = {(10,a,5), (15,b,8), (25,a,6)} and s(B,A,C) = {(b,10,6), (c,25,3), (b,10,5)}, what is π_{P,B}(σ_{R<6}(r))?
*a | Schema (P, B) with 1 row: (10, a) | Correct! Only (10, a, 5) satisfies R < 6; projecting (P, B) gives (10, a).
b | Schema (P, B) with 2 rows: (10, a), (25, a) | Incorrect; 6 < 6 is FALSE, so (25, a, 6) is excluded.
c | Schema (P, B, R) with 1 row: (10, a, 5) | Incorrect; π_{P,B} removes column R.
d | ∅ (invalid) | Incorrect; R is numeric and valid in r.
explain: First evaluate σ_{R<6}(r):
- (10, a, 5): 5 < 6 TRUE ✓
- (15, b, 8): 8 < 6 FALSE
- (25, a, 6): 6 < 6 FALSE
- Project (P, B) → {(10, a)}.
trap: Strict inequality < excludes R = 6.
```

### Q30 · Exercise B (k) — `r × s`
```quiz
q: Using r(P,B,R) (3 rows) and s(B,A,C) (3 rows) from Q29, what are the schema and row count of r × s?
a | Schema (P, B, R, A, C) with 9 rows | Incorrect; Cartesian product keeps both r.B and s.B.
*b | Schema (P, r.B, R, s.B, A, C) with 9 rows | Correct! 3 × 3 = 9 tuples across all 3 + 3 = 6 columns.
c | Schema (P, r.B, R, s.B, A, C) with 6 rows | Incorrect; cardinalities multiply, never add.
d | Schema (P, B, R, A, C) with 2 rows | Incorrect; that is r ⋈ s (natural join).
explain: r has 3 rows and 3 columns; s has 3 rows and 3 columns. r × s outputs 3 × 3 = 9 tuples on 6 columns (P, r.B, R, s.B, A, C).
trap: Always check duplicate column name B and qualify as r.B and s.B.
```

### Q31 · Exercise B (l) — `r ⋈ s`
```quiz
q: Using r(P,B,R) = {(10,a,5), (15,b,8), (25,a,6)} and s(B,A,C) = {(b,10,6), (c,25,3), (b,10,5)}, what is the exact result of r ⋈ s?
a | 3 tuples including (10,a,5) | Incorrect; no row in s has B = 'a'.
*b | Schema (P, B, R, A, C) with 2 tuples: (15,b,8,10,6), (15,b,8,10,5) | Correct! Only B = 'b' matches across r and s; (15,b,8) pairs with both B = 'b' rows in s.
c | Schema (P, r.B, R, s.B, A, C) with 2 tuples | Incorrect; natural join merges the single common column B.
d | Empty table | Incorrect; (15,b,8) matches (b,10,6) and (b,10,5) on B = 'b'.
explain: The sole common attribute is B.
- B = 'a' in r has no match in s (dangling in r).
- B = 'c' in s has no match in r (dangling in s).
- B = 'b': (15,b,8) joins with (b,10,6) and (b,10,5) → (15,b,8,10,6) and (15,b,8,10,5).
trap: On one intermediate slide, row 3 of r was momentarily miscopied as (25,a,9) instead of (25,a,6) — keep the printed value 6!
```

### Q32 · Exercise B (m) — `r ⋈_{r.R < s.C} s`
```quiz
q: Using r(P,B,R) = {(10,a,5), (15,b,8), (25,a,6)} and s(B,A,C) = {(b,10,6), (c,25,3), (b,10,5)}, what is the result of r ⋈_{r.R < s.C} s?
a | 2 tuples: (10,a,5,b,10,6) and (25,a,6,b,10,6) | Incorrect; 6 < 6 is FALSE!
*b | Schema (P, r.B, R, s.B, A, C) with 1 tuple: (10, a, 5, b, 10, 6) | Correct! Only 5 < 6 holds among all 3 × 3 pairs.
c | Schema (P, B, R, A, C) with 1 tuple | Incorrect; conditional (theta) join retains both r.B and s.B.
d | Empty table | Incorrect; (10,a,5) with (b,10,6) satisfies 5 < 6.
explain: Test r.R < s.C across all 9 pairs (R ∈ {5, 8, 6}, C ∈ {6, 3, 5}):
- R = 5: only C = 6 satisfies 5 < 6 → (10, a, 5, b, 10, 6).
- R = 8: no C > 8.
- R = 6: no C > 6.
- Total = 1 tuple on schema (P, r.B, R, s.B, A, C).
trap: Theta join never eliminates duplicate column name B.
```

### Q33 · Exercise B (n) — `r ⋈_{r.P=s.A AND s.C≤r.R} s`
```quiz
q: Using r(P,B,R) = {(10,a,5), (15,b,8), (25,a,6)} and s(B,A,C) = {(b,10,6), (c,25,3), (b,10,5)}, what is r ⋈_{r.P=s.A AND s.C≤r.R} s?
a | 1 tuple: (25,a,6,c,25,3) | Incorrect; (10,a,5) and (b,10,5) also satisfy 10=10 and 5≤5!
b | 3 tuples: includes (10,a,5,b,10,6) | Incorrect; 6 ≤ 5 is FALSE!
*c | Schema (P, r.B, R, s.B, A, C) with 2 tuples: (10,a,5,b,10,5) and (25,a,6,c,25,3) | Correct! Both pairs satisfy equality r.P = s.A and non-strict inequality s.C ≤ r.R.
d | Empty table | Incorrect; two pairs satisfy both predicates.
explain: Check r.P = s.A first to narrow candidate pairs:
- P = A = 10: (10,a,5) with (b,10,6) → 6 ≤ 5 FALSE; (10,a,5) with (b,10,5) → 5 ≤ 5 TRUE ✓.
- P = 15: no A = 15 in s.
- P = A = 25: (25,a,6) with (c,25,3) → 3 ≤ 6 TRUE ✓.
- Total = 2 tuples on schema (P, r.B, R, s.B, A, C).
trap: Notice ≤ is non-strict, so 5 ≤ 5 passes!
```

### Q34 · Exercise B (o) — `π_{B,R}(r) ÷ (π_R σ_{R<8}(r))`
```quiz
q: Using r(P,B,R) = {(10,a,5), (15,b,8), (25,a,6)}, what is T(B,R) ÷ S(R) where T = π_{B,R}(r) and S = π_R(σ_{R<8}(r))?
*a | Schema (B) with 1 row: (a) | Correct! S = {5, 6}; only 'a' appears paired with both 5 and 6 in T.
b | Schema (B) with 2 rows: (a), (b) | Incorrect; 'b' is paired only with 8, missing both 5 and 6.
c | Empty table with schema (B) | Incorrect; both (a,5) and (a,6) exist in T.
d | ∅ (invalid) | Incorrect; schema(S) = {R} ⊆ {B, R} = schema(T), so division is valid.
explain: Compute both operands first:
- T(B, R) = π_{B,R}(r) = {(a, 5), (b, 8), (a, 6)}.
- S(R) = π_R(σ_{R<8}(r)) = {5, 6}.
- Perspective 1 (Intuitive): Largest Q(B) such that Q(B) × S(R) ⊆ T(B, R). {(a)} × {5,6} = {(a,5),(a,6)} ⊆ T ✓; 'b' fails ✗.
- Perspective 2 (Efficient): π_B(T) − π_B((π_B(T) × S) − T) = {a,b} − π_B({(b,5),(b,6)}) = {a,b} − {b} = {(a)}.
trap: Division output schema is schema(T) − schema(S) = {B}.
```

### Q35 · Exercise B (p) — `r ÷ s`
```quiz
q: Using r(P,B,R) and s(B,A,C) from Q29, what is the result of r ÷ s?
a | Empty table on schema (P, R) | Incorrect; an empty table means the operation is valid with 0 rows, which is false here!
b | Schema (P, R) with 1 row: (15, 8) | Incorrect; s contains attributes A and C that do not exist in r.
*c | ∅ (invalid — makes no sense) | Correct! Division T ÷ S requires schema(S) ⊆ schema(T), and {B, A, C} ⊈ {P, B, R}.
d | {(10, 5)} | Incorrect; that is the intersection of projections (part r).
explain: Division T ÷ S is defined strictly when schema(S) ⊆ schema(T). Here schema(s) = {B, A, C} is NOT a subset of schema(r) = {P, B, R} (A and C are absent from r). Per the prompt instructions, write ∅ (invalid).
trap: Distinguish carefully between "invalid expression" (schema violation) and "valid expression returning 0 tuples."
```

### Q36 · Exercise B (q) — `r − s`
```quiz
q: Using r(P,B,R) = {(10,a,5), (15,b,8), (25,a,6)} and s(B,A,C) = {(b,10,6), (c,25,3), (b,10,5)}, what is r − s?
a | {(10,a,5), (15,b,8), (25,a,6)} | Incorrect; r and s are not type-compatible!
*b | ∅ (invalid — not type/union-compatible) | Correct! Column domains are (int, char, int) in r vs (char, int, int) in s.
c | {(15, b, 8)} | Incorrect; set difference cannot run on incompatible domains.
d | Empty table with schema (P, B, R) | Incorrect; mismatch in domain types makes the expression invalid, not empty.
explain: Set difference (−) requires union compatibility: identical degree AND matching column domains position by position.
- r has domains (int, char, int); s has domains (char, int, int). Positions 1 and 2 mismatch → Invalid (∅).
trap: Even though both relations have degree 3, matching degree alone is not enough — domains must align too!
```

### Q37 · Exercise B (r) — `π_{P,R}(r) ∩ π_{A,C}(s)`
```quiz
q: Using r(P,B,R) = {(10,a,5), (15,b,8), (25,a,6)} and s(B,A,C) = {(b,10,6), (c,25,3), (b,10,5)}, under positional domain compatibility, what is π_{P,R}(r) ∩ π_{A,C}(s)?
a | Invalid because P ≠ A and R ≠ C | In strict named algebra you would rename first; in positional algebra (used in this course exercise) both are (int, int) and compatible!
*b | Schema (P, R) with 1 row: (10, 5) | Correct! T = {(10,5), (15,8), (25,6)} and W = {(10,6), (25,3), (10,5)} intersect on {(10,5)}.
c | 2 rows: (10, 5), (10, 6) | Incorrect; (10, 6) is in W, not T.
d | Empty table with schema (P, R) | Incorrect; (10, 5) appears in both projections.
explain: Compute T = π_{P,R}(r) = {(10,5), (15,8), (25,6)} and W = π_{A,C}(s) = {(10,6), (25,3), (10,5)}.
- Both T and W have degree 2 and domains (int, int) → union-compatible in positional algebra!
- T ∩ W = {(10, 5)}, adopting the LHS schema (P, R).
trap: Notice part (q) failed because r and s swapped (int, char), whereas projecting out B aligned both to (int, int).
```

### Q38 · Chain Natural Join — `P ⋈ < ⋈ Q`
```quiz
q: Given P(Name1, Age1) = {(A,50),(B,55),(C,60)}, <(Age1, Age2) = {(50,55),(50,60),(55,60)}, and Q(Age2, Name2) = {(50,E),(55,F),(55,G)}, what is P ⋈ < ⋈ Q?
a | 3 tuples: (A,50,55,F), (A,50,55,G), (B,55,60,G) | Incorrect; Q has no row with Age2 = 60.
*b | 2 tuples on (Name1, Age1, Age2, Name2): (A, 50, 55, F) and (A, 50, 55, G) | Correct! First P ⋈ < gives {(A,50,55), (A,50,60), (B,55,60)}; joining with Q keeps only Age2 = 55!
c | 9 tuples (full chain product) | Incorrect; equality on Age1 and Age2 filters down to 2 tuples.
d | 1 tuple: (A, 50, 55, F) | Incorrect; Age2 = 55 matches both F and G in Q.
explain: Evaluate left to right (natural join is associative):
- Step 1: P ⋈ < (common attr Age1): (A,50,55), (A,50,60), (B,55,60). (C,60) is dangling.
- Step 2: (P ⋈ <) ⋈ Q (common attr Age2): only Age2 = 55 matches Q → (A,50,55,F) and (A,50,55,G). (Age2 = 60 has no partner in Q.)
- Reverse order (< ⋈ Q first) gives {(50,55,F), (50,55,G)}, then joining P yields the exact same 2 rows!
trap: A "less-than" table <(Age1, Age2) lets pure natural joins simulate an inequality Age1 < Age2!
```

### Q39 · Join Properties MCQ (Exact 5 Options `a–e`)
```quiz
q: Which of the following is true regarding joins?
a | A theta join allows the use of various comparators, such as =, >, and [comparator blank in scan] in the predicate | True — theta join supports arbitrary comparison operators.
b | An equijoin only allows the use of the comparator = in the predicate | True — equijoin restricts predicates to equality.
c | A natural join is an equijoin where one occurrence of each common attribute is eliminated in the resulting relation | True as intended by the question (with precision caveat: natural join specifically equates ALL common attributes automatically).
d | The result of a left outer join may have cells with a NULL value | True — dangling rows from the left relation are padded with NULLs.
*e | All of the above | Correct! All four statements a–d hold as stated on the exam slide.
explain: Check each statement carefully:
- a: Theta join accepts comparison operators (=, ≠, <, ≤, >, ≥). (Note: the third comparator glyph after ">" was blank in the scanned slide.)
- b: Equijoin uses only equality (=) and retains duplicate columns.
- c: Natural join drops one occurrence of each common attribute — precision caveat: it equates ALL common attributes, not an arbitrary subset.
- d: Left outer join pads unmatched left-side rows with NULLs on the right-side columns.
- Therefore e ("All of the above") is the intended correct option.
trap: In stricter exam phrasing, a natural join is distinguished from a general equijoin on a single chosen attribute — watch whether the question asks for a subset or all common attributes.
```

### Q40 · Equijoin vs Natural Join — `R(A,B) ⋈_{R.B=S.B} S(B,C)`
```quiz
q: Given R(A, B) and S(B, C), how does the output schema of the equijoin R ⋈_{R.B=S.B} S differ from the natural join R ⋈ S?
a | They have the exact same schema (A, B, C) | Incorrect; equijoin does NOT merge duplicate join attributes.
*b | Equijoin has schema (A, R.B, S.B, C) (degree 4); natural join has schema (A, B, C) (degree 3) | Correct! Equijoin keeps both R.B and S.B, while natural join keeps B once.
c | Equijoin has schema (A, C); natural join has schema (A, B, C) | Incorrect; equijoin never drops the join column.
d | Natural join has schema (A, R.B, S.B, C); equijoin has schema (A, B, C) | Incorrect; reversed!
explain: An equijoin is simply σ_{equality}(R × S), so it inherits all columns of R × S: (A, R.B, S.B, C). Natural join goes one step further by projecting away duplicate copies of all common attributes, yielding (A, B, C).
trap: Equijoin ≠ Natural join whenever the compared attribute shares the same name in both tables (degree differs by |common attrs|).
```

### Q41 · HW MCQ — `σ_{(R.B = S.B) ∧ (A < D)}(R × S)`
```quiz
q: Given R(A,B,C) = {(4,1,1), (6,3,8), (8,6,3), (8,8,6), (7,5,1)} and S(B,C,D) = {(1,5,6), (3,7,8), (5,8,9)}, compute σ_{(R.B = S.B) ∧ (A < D)}(R × S). Which of the following tuples is in the result? Assume each tuple has schema (A, R.B, R.C, S.B, S.C, D).
a | (8, 6, 3, 5, 8, 9) | Incorrect; R.B = 6 ≠ 5 = S.B.
b | (4, 1, 1, 5, 8, 9) | Incorrect; R.B = 1 ≠ 5 = S.B.
*c | (6, 3, 8, 3, 7, 8) | Correct! R.B = 3 = S.B AND A = 6 < 8 = D, and (6,3,8) ∈ R, (3,7,8) ∈ S.
d | (7, 1, 5, 1, 5, 6) | Incorrect; sneaky swap trap — R contains (7, 5, 1), NOT (7, 1, 5), and 7 < 6 is FALSE!
explain: Match R.B = S.B and verify A < D for every R tuple:
- (4,1,1) matches S(1,5,6): 4 < 6 TRUE → (4, 1, 1, 1, 5, 6).
- (6,3,8) matches S(3,7,8): 6 < 8 TRUE → (6, 3, 8, 3, 7, 8) ← matches option c!
- (8,6,3) and (8,8,6): no S.B ∈ {6, 8}.
- (7,5,1) matches S(5,8,9): 7 < 9 TRUE → (7, 5, 1, 5, 8, 9).
- Option d swaps B and C in R AND fails 7 < 6!
trap: Always verify that each half of an option tuple actually exists unaltered in R and S before checking the predicate.
```

### Q42 · HW Problem 1 (a) — `π_{CH}((R ⋈_{A=D} S) ⋈_{E>G} T)`
```quiz
q: Given R(A,B,C) = {(a,1,p), (c,2,q), (b,3,r)}, S(D,E) = {(b,3), (a,1), (a,3)}, and T(F,G,H) = {(b,3,q), (a,2,r), (a,1,p)}, what is π_{C,H}((R ⋈_{A=D} S) ⋈_{E>G} T)?
a | 2 tuples: (p, r), (r, p) | Incorrect; E = 3 exceeds both G = 2 and G = 1, so both C = p and C = r pair with both H = r and H = p.
*b | 4 tuples on schema (C, H): (p, p), (p, r), (r, p), (r, r) | Correct! Step 1 yields 3 rows; Step 2 matches E = 3 against G ∈ {2, 1} → 4 rows; π_{C,H} outputs all 4 distinct pairs.
c | 6 tuples including (q, p) and (q, r) | Incorrect; A = c in R has no matching D = c in S.
d | 3 tuples | Incorrect; misses one of the 4 valid (C, H) combinations.
explain: Step-by-step evaluation:
- Step 1: R ⋈_{A=D} S = {(a,1,p,a,1), (a,1,p,a,3), (b,3,r,b,3)} (3 tuples).
- Step 2: Join with T on E > G:
- Sub-case: (a,1,p,a,1): E = 1 is NOT > any G ∈ {3, 2, 1} → drops!
- Sub-case: (a,1,p,a,3): E = 3 > 2 and 3 > 1 → (…,r) and (…,p) → (C,H) = (p,r), (p,p).
- Sub-case: (b,3,r,b,3): E = 3 > 2 and 3 > 1 → (…,r) and (…,p) → (C,H) = (r,r), (r,p).
- Final projection π_{C,H}: {(p, p), (p, r), (r, p), (r, r)} (4 tuples).
trap: Notice G = 3 (row (b,3,q) of T) never satisfies 3 > 3, so H = q never appears!
```

### Q43 · HW Problem 1 (b) — `π_{CH}((S ⋈_{G<E} T) ⋈_{D=A} R)`
```quiz
q: Using the same R(A,B,C), S(D,E), T(F,G,H) from Q42, how does π_{C,H}((S ⋈_{G<E} T) ⋈_{D=A} R) compare to Q42(a)?
*a | Equivalent — yields the exact same 4 tuples {(p, p), (p, r), (r, p), (r, r)} | Correct! Theta joins are commutative and associative, and G < E is identical to E > G.
b | Different — yields 2 tuples because G < E reverses the inequality | Incorrect; G < E and E > G express the exact same condition!
c | Different — column order becomes (H, C) | Incorrect; outer π_{C,H} explicitly specifies output order (C, H).
d | Empty set because S and T have no common attributes | Incorrect; theta join uses explicit condition G < E, not common attributes.
explain: Both (a) and (b) take the Cartesian product R × S × T, apply the exact same conjunctive predicate (A = D) ∧ (E > G), and project onto (C, H). By commutativity and associativity of theta join (and symmetry G < E ⟺ E > G), the result is identical: {(p,p), (p,r), (r,p), (r,r)}.
trap: Evaluating S ⋈_{G<E} T first produces 4 intermediate tuples (vs 3 in Q42a), yet the final relation is strictly identical.
```

### Q44 · HW Problem 1 (c) — `π_{CH}(σ_{A=D and E>G}(R × S × T))`
```quiz
q: Using the same R(A,B,C), S(D,E), T(F,G,H) from Q42, what is π_{C,H}(σ_{A=D and E>G}(R × S × T))?
a | 27 tuples | Incorrect; 27 is the size of the unfiltered product R × S × T before σ and π.
*b | Equivalent to Q42(a) and Q43(b): {(p, p), (p, r), (r, p), (r, r)} | Correct! Theta joins are syntactic sugar for selection over Cartesian product, so all three expressions compute the same 4 tuples.
c | Empty set | Incorrect; 4 of the 27 product tuples satisfy A = D ∧ E > G.
d | 6 tuples | Incorrect; only E = 3 (not E = 1) beats G ∈ {1, 2}.
explain: By definition, (R ⋈_{A=D} S) ⋈_{E>G} T ≡ σ_{A=D ∧ E>G}(R × S × T) because all attribute names {A,B,C,D,E,F,G,H} are distinct!
- Although R × S × T materializes 3 × 3 × 3 = 27 rows temporarily (poor space efficiency), applying σ_{A=D ∧ E>G} and π_{C,H} outputs the exact same 4 tuples: {(p,p), (p,r), (r,p), (r,r)}.
trap: Equivalence in result does NOT imply equivalence in cost — early joins beat raw R × S × T on intermediate storage.
```

### Q45 · HW Problem 1 (d) — `(π_{AB}(R − T)) ∪ (σ_{E>1} S)`
```quiz
q: Using R(A,B,C) = {(a,1,p), (c,2,q), (b,3,r)}, S(D,E) = {(b,3), (a,1), (a,3)}, and T(F,G,H) = {(b,3,q), (a,2,r), (a,1,p)} (assuming union-compatibility for R vs T and AB vs DE, taking LHS attribute names), what is (π_{AB}(R − T)) ∪ (σ_{E>1} S)?
a | 2 tuples: (c, 2), (b, 3) | Incorrect; forgets to union with σ_{E>1}(S), missing (a, 3).
b | 4 tuples: (a, 1), (a, 3), (b, 3), (c, 2) | Incorrect; (a, 1, p) is eliminated by R − T, and (a, 1) fails E > 1!
*c | 3 tuples on schema (A, B): (a, 3), (b, 3), (c, 2) | Correct! π_{AB}(R − T) = {(c,2), (b,3)} unioned with σ_{E>1}(S) = {(b,3), (a,3)} gives {(a,3), (b,3), (c,2)}.
d | 3 tuples: (a, 1), (b, 3), (c, 2) | Incorrect; (b, 3, r) ≠ (b, 3, q) so (b, 3) survives R − T, while E > 1 keeps (a, 3), not (a, 1).
explain: Evaluate both branches using LHS attribute names:
- R − T: (a,1,p) ∈ T (removed); (c,2,q) ∉ T (kept); (b,3,r) ∉ T since 'r' ≠ 'q' (kept).
- π_{AB}(R − T) = {(c, 2), (b, 3)}.
- σ_{E>1}(S) = {(b, 3), (a, 3)} ((a,1) fails 1 > 1).
- Union (deduplicating (b, 3)): {(a, 3), (b, 3), (c, 2)} on schema (A, B).
trap: Notice (b, 3, r) in R is NOT removed by (b, 3, q) in T because the full 3-tuple must match in R − T!
```

### Q46 · Actors/GPA #1 — `π_a(σ_{b ≥ c}(R))`
```quiz
q: Given R(a,b,c) = {(U101, Daniel, Day-Lewis), (U102, Denzel, Washington), (U103, Margot, Robbie), (U104, Saoirse, Ronan)}, what is π_a(σ_{b ≥ c}(R)) under standard lexicographical string comparison?
a | Empty table (no rows match) | Incorrect; compare 'Saoirse' vs 'Ronan' alphabetically!
*b | Schema (a) with 1 row: (U104) | Correct! 'S' > 'R' alphabetically, so 'Saoirse' ≥ 'Ronan' is TRUE (while D < D-a-y, D < W, M < R are all FALSE).
c | 2 rows: (U101), (U104) | Incorrect; 'Daniel' is a prefix of 'Day-Lewis' ('n' < 'y'), so 'Daniel' < 'Day-Lewis'.
d | 4 rows | Incorrect; only U104 satisfies b ≥ c.
explain: Check lexicographical comparison b ≥ c row by row:
- U101: 'Daniel' vs 'Day-Lewis' → 'n' < 'y' → FALSE.
- U102: 'Denzel' vs 'Washington' → 'D' < 'W' → FALSE.
- U103: 'Margot' vs 'Robbie' → 'M' < 'R' → FALSE.
- U104: 'Saoirse' vs 'Ronan' → 'S' > 'R' → TRUE ✓.
- Output: {(U104)} on schema (a).
trap: One margin note on the lecture board wrote "DMS" (doesn't make sense) treating first/last names as incomparable, though standard SQL/RA strings always compare lexicographically.
```

### Q47 · Actors/GPA #2 — `S × T`
```quiz
q: Given S(a,d) = {(U101,2.36), (U103,3.52), (U104,3.09)} and T(e,f,g) = {(0.00,3.00,No), (3.01,3.09,Maybe), (3.10,4.00,Yes)}, what are the degree and cardinality of S × T?
a | Degree 5, 3 tuples | Incorrect; margin note "3 Tuples" was cropped/per-table — Cartesian product multiplies 3 × 3 = 9!
b | Degree 4, 9 tuples | Incorrect; S and T share zero column names, so degree = 2 + 3 = 5.
*c | Degree 5 (a, d, e, f, g), 9 tuples | Correct! ∣S∣ × ∣T∣ = 3 × 3 = 9 tuples and 2 + 3 = 5 columns.
d | Doesn't make sense | Incorrect; Cartesian product requires zero compatibility checks.
explain: S has 3 rows × 2 cols; T has 3 rows × 3 cols. Since schemas are disjoint, S × T has schema (a, d, e, f, g) (degree 5) and 3 × 3 = 9 rows.
trap: Watch the scribbled margin "3 Tuples" typo on the slide — verify mathematically: |S| × |T| = 9!
```

### Q48 · Actors/GPA #3 — `R ⋈ S`
```quiz
q: Using R(a,b,c) = {(U101,Daniel,Day-Lewis), (U102,Denzel,Washington), (U103,Margot,Robbie), (U104,Saoirse,Ronan)} and S(a,d) = {(U101,2.36), (U103,3.52), (U104,3.09)}, what is R ⋈ S?
a | 4 tuples (U102 padded with NULL) | Incorrect; natural join drops unmatched (dangling) row U102.
*b | Schema (a, b, c, d) with 3 tuples: U101 (2.36), U103 (3.52), U104 (3.09) | Correct! Common attribute 'a' matches for U101, U103, and U104; U102 is dropped.
c | 12 tuples | Incorrect; R and S share common attribute 'a', so it is not R × S.
d | Doesn't make sense | Incorrect; natural join is valid whenever relations exist.
explain: Common attribute = {a}. Only U101, U103, U104 appear in both R and S:
- (U101, Daniel, Day-Lewis, 2.36)
- (U103, Margot, Robbie, 3.52)
- (U104, Saoirse, Ronan, 3.09)
- U102 (Denzel Washington) is dangling and omitted.
trap: Always check schema: 'a' merges once → (a, b, c, d).
```

### Q49 · Actors/GPA #4 — `R [missing op] S` (Compatibility Audit)
```quiz
q: On the Actors/GPA slide, Problem 4 shows "R [operator dropped in scan] S" marked "DMS" ("doesn't make sense") by the instructor. For R(a, b, c) and S(a, d), which family of binary operators is invalid ("DMS")?
*a | Set operators (∪, ∩, −) and division (÷) | Correct! Different degrees (3 vs 2) break ∪, ∩, −, and {a, d} ⊈ {a, b, c} breaks ÷.
b | Cartesian product (×) | Incorrect; × is always valid.
c | Natural join (⋈) | Incorrect; ⋈ is always valid and returned 3 rows in Problem 3.
d | Left outer join (⟕) | Incorrect; ⟕ is always valid and would return 4 rows (padding U102 with NULL).
explain: Compare R(a, b, c) and S(a, d):
- Set operators (∪, ∩, −) fail union compatibility (degree 3 ≠ 2).
- Division R ÷ S fails because attribute d ∉ schema(R).
- Joins (⋈, ×, ⟕, ⟖, ⟗) are all valid — proving the missing scanned symbol marked "DMS" belongs to {∪, ∩, −, ÷}.
trap: When a slide glyph drops in a scan, report the ambiguity transparently rather than claiming an exact single symbol.
```

### Q50 · Actors/GPA #5 — `π_{b,d,g}(R ⋈ S ⋈_{T.e ≤ S.d ≤ T.f} T)`
```quiz
q: Using R, S, and T from Q47–Q48, what is π_{b,d,g}(R ⋈ S ⋈_{T.e ≤ S.d ≤ T.f} T)?
a | 4 tuples including Denzel | Incorrect; U102 drops out during R ⋈ S.
*b | Schema (b, d, g) with 3 tuples: (Daniel, 2.36, No), (Margot, 3.52, Yes), (Saoirse, 3.09, Maybe) | Correct! Each matched student's GPA falls inside exactly one [e, f] range in T.
c | 2 tuples (excluding Saoirse) | Incorrect; 3.09 ≤ 3.09 is TRUE because the interval test uses ≤.
d | Doesn't make sense | Incorrect; all column references (T.e, S.d, T.f, b, d, g) exist.
explain: R ⋈ S produces U101 (2.36), U103 (3.52), U104 (3.09). Match each d against [e, f] in T:
- 2.36 ∈ [0.00, 3.00] → 'No' → (Daniel, 2.36, No).
- 3.52 ∈ [3.10, 4.00] → 'Yes' → (Margot, 3.52, Yes).
- 3.09 ∈ [3.01, 3.09] → 'Maybe' → (Saoirse, 3.09, Maybe).
- Total = 3 tuples on (b, d, g).
trap: Range joins (between e and f) are a classic real-world use of theta join!
```

### Q51 · Actors/GPA #6 — `ρ_{f → d}(T) ÷ π_d(S ⋈ σ_{c='Ronan'}(R))`
```quiz
q: Using R, S, and T from Q47–Q48, what is ρ_{f → d}(T) ÷ π_d(S ⋈ σ_{c='Ronan'}(R))?
a | Doesn't make sense (incompatible schemas) | Incorrect; renaming f → d aligns the divisor schema {d} ⊆ {e, d, g}!
b | Schema (e, g) with 3 tuples | Incorrect; only the row with d = 3.09 matches the divisor.
*c | Schema (e, g) with 1 tuple: (3.01, Maybe) | Correct! Ronan is U104 (GPA 3.09); renaming T.f to d lets division match (3.01, 3.09, Maybe) → (3.01, Maybe).
d | Schema (g) with 1 tuple: (Maybe) | Incorrect; dividing (e, d, g) by (d) keeps BOTH e and g!
explain: Evaluate inside out:
- σ_{c='Ronan'}(R) = {(U104, Saoirse, Ronan)}.
- Join with S → (U104, Saoirse, Ronan, 3.09); π_d → {(3.09)}.
- ρ_{f → d}(T) has schema (e, d, g): {(0.00,3.00,No), (3.01,3.09,Maybe), (3.10,4.00,Yes)}.
- Division removes column d and returns every (e, g) paired with d = 3.09 → {(3.01, Maybe)}.
trap: Always track the exact remaining schema after division: {e, d, g} − {d} = {e, g}.
```

### Q52 · Set-Difference Equivalence MCQ — `σ_{A>C}((r ∪ s) − (r − s) − (s − r))`
```quiz
q: Consider relations r(A,B,C) and s(A,B,C) and query σ_{A>C}((r ∪ s) − (r − s) − (s − r)). Which of the following is equivalent to the above query?
a | σ_{A>C}(r ⋈ s) | Equivalent ONLY when r and s contain no NULL values; diverges if NULLs appear (⋈ drops NULL rows while ∩ keeps NULL = NULL matches).
b | σ_{A>C}(r ∪ s) | Incorrect; union retains rows in only one relation (r − s and s − r), which were removed.
c | σ(r ∩ s) | Incorrect; omits selection predicate A > C (printed without subscript on the slide).
*d | σ_{A>C}(r ∩ s) | Correct! Unconditionally equivalent even when NULL values exist.
explain: Simplify the set expression inside σ_{A>C}:
- Set difference is left-associative: ((r ∪ s) − (r − s)) − (s − r).
- Removing (r − s) leaves s. Removing (s − r) from s leaves s ∩ r = r ∩ s.
- (Even if grouped as (r − s) − (s − r), since r − s and s − r are always disjoint, it still simplifies to r − s!)
- Comparing option a vs option d: under NULL-free data they match, but with NULLs, r ∩ s matches NULL = NULL while r ⋈ s drops NULL rows — making option d unconditionally exact.
trap: On the slide, option c intentionally/accidentally lacks subscript A > C — always check every subscript!
```

### Q53 · Division Equivalence MCQ — `t1 ← σ_θ((r × s) ÷ r)`
```quiz
q: Consider the relations r, s (disjoint schemas, non-empty r) and queries: t1 ← σ_θ((r × s) ÷ r), t2 ← σ_θ(s), t3 ← σ_θ(r). Which of the following is correct?
a | t1 = t3 | Incorrect; dividing (r × s) by r cancels r and recovers s, not r.
b | t2 = t3 | Incorrect; r and s are arbitrary distinct relations.
*c | t1 = t2 | Correct! (r × s) ÷ r yields s (when r ≠ ∅ and schemas are disjoint), so applying σ_θ gives t1 = t2.
d | None of the above | Incorrect; under standard non-empty disjoint assumption, t1 = t2 holds directly.
explain: Recall the intuitive definition of division:
- (r × s) ÷ r is the largest relation Q such that Q × r ⊆ r × s.
- When r ≠ ∅ and r, s share no common attributes, that exact largest Q is s!
- Substituting s gives t1 ← σ_θ(s) = t2.
trap: Edge case to remember for MSQs: if r = ∅, then r × s = ∅, making the algebraic division identity degenerate unless non-emptiness is guaranteed.
```

### Q54 · Expressing Left Outer Join in Basic Operators (`r ⟕ s`)
```quiz
q: To write r ⟕ s using only basic operators plus a constant NULL tuple {(NULL, …, NULL)} via (r ⋈ s) ∪ ((r − π_R(r ⋈ s)) × {(NULL, …, NULL)}), how many NULL entries must be in that constant tuple?
a | ∣R∣ + ∣S∣ | Incorrect; dangling rows of r already carry all ∣R∣ attributes of r.
b | ∣S∣ | Incorrect; common attributes ∣R ∩ S∣ are already present in r!
*c | ∣S∣ − ∣R ∩ S∣ | Correct! Only the attributes of s NOT shared with r need NULL padding.
d | ∣R∣ − ∣R ∩ S∣ | Incorrect; that is the number of NULLs needed on the left for a RIGHT outer join r ⟖ s.
explain: Check the degree of each piece in (r ⋈ s) ∪ ((r − π_R(r ⋈ s)) × {(NULL, …, NULL)}):
- r ⋈ s has degree |R ∪ S| = |R| + |S| − |R ∩ S|.
- r − π_R(r ⋈ s) isolates the dangling rows of r and has degree |R|.
- To align degrees for ∪, the constant tuple must supply exactly |S| − |R ∩ S| NULLs!
trap: Right outer join r ⟖ s reverses the roles: {(NULL, …, NULL)} × (s − π_S(r ⋈ s)) with |R| − |R ∩ S| NULLs on the left.
```

### Q55 · Disjoint-Schema Outer Join (`R ∩ S = ∅`) & Empty-Relation Trap
```quiz
q: Suppose relations r(A, B, C) and s(D, E) have NO common attributes (R ∩ S = ∅). When is the statement "r ⟗ s = r × s with zero dangling tuples" TRUE?
a | Always true, even if r or s is empty | Incorrect; test r = {(1,2,3)} and s = ∅!
*b | True whenever both r and s are non-empty; false if one is empty and the other is non-empty | Correct! If s = ∅ and r ≠ ∅, r × s = ∅, so every row of r becomes dangling in r ⟗ s!
c | Always false because outer joins require at least one common attribute | Incorrect; natural join and outer join are well-defined on disjoint schemas.
d | True only when ∣r∣ = ∣s∣ | Incorrect; unequal non-empty sizes still pair every row with at least one row on the other side.
explain: When R ∩ S = ∅:
- If r ≠ ∅ and s ≠ ∅: every tuple of r pairs with all |s| ≥ 1 tuples of s, and every tuple of s pairs with all |r| ≥ 1 tuples of r → ZERO dangling tuples, so r ⟕ s = r ⟖ s = r ⟗ s = r ⋈ s = r × s.
- If r ≠ ∅ and s = ∅: r ⋈ s = r × s = ∅, so every row of r fails to match anything and becomes a dangling tuple in r ⟕ s and r ⟗ s!
trap: Checking the empty-relation boundary condition catches a classic GATE MSQ/conceptual trap!
```

## 3. Query Writing, Optimization & Key Traps (Sailors–Reserves–Boats)

### Q56 · Q1a — Valid vs Invalid `σ` & `π` Order (Boat 103 `sid`s)
```quiz
q: Using Reserves(sid, bid, day), which query validly finds the sids of sailors who have reserved boat 103 — and why does commuting σ and π fail in the alternative?
a | σ_{bid=103}(π_{sid}(Reserves)) is valid because σ always commutes with π | Incorrect; π_{sid} throws away bid before σ can test bid = 103!
*b | π_{sid}(σ_{bid=103}(Reserves)) is valid; σ_{bid=103}(π_{sid}(Reserves)) is invalid because bid ∉ {sid} | Correct! On R2, it returns {22, 31, 74}; swapping breaks because bid is removed by π_{sid}.
c | Both are valid and return {22, 31, 74} | Incorrect; the swapped form references an attribute absent from its input schema.
d | Neither is valid without joining Sailors | Incorrect; sid is already stored in Reserves (skipping Sailors is valid under FK integrity).
explain: Recall the commutativity law: σ_c(π_A(R)) ≡ π_A(σ_c(R)) iff every attribute referenced in condition c belongs to A.
- Here c uses {bid}, while A = {sid}. Since bid ∉ {sid}, σ cannot move outside π!
- Valid query π_{sid}(σ_{bid=103}(R2)) matches rows (22,103), (31,103), (74,103) → {22, 31, 74}.
trap: Only commute σ outside π when the filtered column survives inside the projection list.
```

### Q57 · Q1 — Space vs Time: `Q1` (`×`) vs `Q2` (`⋈`) vs `Q3` (Early `σ`)
```quiz
q: To find names of sailors who reserved boat 103 using Sailors S (|S| = 1000) and Reserves R (|R| = 2000), compare Q1 = π_{sname}(σ_{S.sid=R.sid ∧ bid=103}(S × R)), Q2 = π_{sname}(σ_{bid=103}(S ⋈ R)), and Q3 = π_{sname}(S ⋈ σ_{bid=103}(R)). Which statement is TRUE?
a | Q2 makes far fewer naive comparisons than Q1 | Incorrect; naive nested-loop S ⋈ R performs the same ∣S∣ × ∣R∣ comparisons as S × R!
b | Q1 and Q2 use the same intermediate storage | Incorrect; Q1 materializes 2,000,000 rows while Q2 keeps at most 2,000 rows!
*c | Q2 beats Q1 primarily on intermediate storage (≤2,000 vs 2,000,000 rows), while Q3 beats Q2 on both comparisons and storage thanks to early selection | Correct! On S3 (10) & R2 (10), Q3 takes 10 filter + 10×3 = 30 join checks (vs 100 join checks in Q2).
d | Q3 changes the result from {Dustin, Horatio, Lubber} to a smaller set | Incorrect; all three queries are semantically equivalent and return {Dustin, Horatio, Lubber}.
explain: Compare time (comparisons) vs space (intermediate tuples):
- Q1 (×): 2,000,000 intermediate tuples on |S|=1000, |R|=2000; same naive join comparisons as Q2.
- Q2 (⋈): sid is PK of S, so each of the 2,000 R rows matches at most 1 S row → ≤ 2,000 intermediate tuples.
- Q3 (early σ): σ_{bid=103}(R2) shrinks R2 from 10 rows to 3 rows first (10 checks), then joins S3 (10 × 3 = 30 checks) + 3 projections → huge win in both time and space!
trap: Before replacing σ_{S.sid=R.sid}(S × R) with S ⋈ R, confirm sid is the ONLY common attribute between S and R.
```

### Q58 · Q2a — `sid`s of Sailors Who Reserved a Red Boat
```quiz
q: Using R2 (10 rows) and B1 (4 rows: 101 blue, 102 red, 103 green, 104 red), which query finds the sids of sailors who reserved a red boat most efficiently, and what is the result?
a | π_{sid}(σ_{color='red'}(R ⋈ B)) → 40 comparisons, {22, 31} | Incorrect; pushes σ late AND omits row 9 (64, 102)!
*b | π_{sid}(R ⋈ σ_{color='red'}(B)) → 4 filter + 20 join comparisons, {22, 31, 64} | Correct! Early σ keeps boats {102, 104} (2 rows), cutting join comparisons from 40 to 20, returning {22, 31, 64}.
c | π_{sid}(R ⋈ σ_{bid='red'}(B)) → {22, 31, 64} | Incorrect; bid is an integer key (101–104), not a color! (This catches the slide's handwritten slip.)
d | π_{sid}(S ⋈ R ⋈ σ_{color='red'}(B)) → {22, 31, 64} | Incorrect; unnecessary extra join with Sailors when only sid is requested.
explain: Push σ_{color='red'} onto Boats B1 first:
- σ_{color='red'}(B1) = {(102, Interlake, red), (104, Marine, red)} (2 rows).
- Join with R2 (10 rows): 10 × 2 = 20 comparisons (vs 10 × 4 = 40 without early selection).
- Matching R2 rows: (22,102), (22,104), (31,102), (31,104), (64,102) → distinct sids = {22, 31, 64}.
trap: Slide Q3 handwriting accidentally wrote σ_{Bid = Red}(Boat); always filter on color = 'red'!
```

### Q59 · Q2b — Names of Sailors Who Reserved a Red Boat (Row 9 Audit)
```quiz
q: Using S3 (10 rows), R2 (10 rows), and B1 (4 rows), what is the TRUE output of π_{sname}(S ⋈ π_{sid}(R ⋈ σ_{color='red'}(B))) — and how many rows does π_{sid} feed into the join with Sailors?
a | {Dustin, Lubber} with 2 rows fed into Sailors | Incorrect; misses row 9 of R2: (64, 102, 9/8/98)!
b | {Dustin, Lubber, Horatio} with 5 rows fed into Sailors | Incorrect; forgets that π_{sid} deduplicates repeated sids 22 and 31 (5 → 3).
*c | {Dustin, Lubber, Horatio} with 3 rows {22, 31, 64} fed into Sailors | Correct! π_{sid} trims 5 matched rows down to 3 unique sids (30 join comparisons vs 50 without π_{sid}), recovering Dustin (22), Lubber (31), and Horatio (64).
d | {Dustin, Lubber, Horatio, Rusty} with 4 rows | Incorrect; Rusty (58) has zero reservations in R2.
explain: Trace R2 carefully against red boats {102, 104}:
- (22, 102), (22, 104), (31, 102), (31, 104), (64, 102) → 5 rows!
- Early π_{sid} collapses duplicates to {22, 31, 64} (3 rows instead of 5), saving 20 comparisons when joining S3 (3 × 10 = 30 vs 5 × 10 = 50).
- Names: 22 → Dustin, 31 → Lubber, 64 → Horatio.
trap: On the handwritten lecture board trace, row 9 (64, 102, 9/8/98) was overlooked, yielding [22, 31] instead of [22, 31, 64]!
```

### Q60 · Q3 — Colors of Boats Reserved by Lubber & Early `π_{bid}`
```quiz
q: Using S3, R2, and B1, what does π_{color}(B ⋈ π_{bid}(R ⋈ σ_{sname='Lubber'}(S))) return — and why is π_{bid} beneficial in general?
*a | {green, red}; π_{bid} deduplicates repeated boat IDs when multiple Lubbers or multi-date reservations share the same bid | Correct! Lubber (sid 31) reserved 102 (red), 103 (green), and 104 (red); π_{bid} removes duplicate bids before joining Boats.
b | {blue, green, red}; π_{bid} prevents Cartesian products | Incorrect; Lubber never reserved blue boat 101.
c | {green, red}; π_{bid} is pointless because bid is a key in Reserves | Incorrect; Reserves PK is (sid, bid, day), so the same (sid, bid) can repeat on different days!
d | {green}; π_{bid} removes red boats | Incorrect; Lubber booked both red boats (102, 104) and green boat (103).
explain: Step-by-step on S3, R2, B1:
- σ_{sname='Lubber'}(S3) = {(31, Lubber, 8, 55.5)}.
- Join with R2 → bids {102, 103, 104}.
- If 4 sailors named Lubber reserve boat B1 across multiple dates (valid since PK of Reserves is (sid, bid, day)), B1 repeats many times; π_{bid} collapses all copies to 1 tuple before joining B!
- Colors in B1: 102 → red, 103 → green, 104 → red → deduplicated output {green, red}.
trap: Note the printed textbook typo spelling "green" as "gren"!
```

### Q61 · Q4 — `sid`s for At Least One Boat & Foreign-Key Precondition
```quiz
q: Under what schema assumption is π_{sid}(Reserves) guaranteed to return the exact sids of sailors who have reserved at least one boat — without joining Sailors or Boats?
a | Whenever sid is unique in Reserves | Incorrect; sid is NOT unique in Reserves (PK is (sid, bid, day)).
*b | Whenever Reserves.sid is a foreign key referencing Sailors.sid and Reserves.bid references Boats.bid (referential integrity) | Correct! Referential integrity guarantees every sid in Reserves is a valid sailor and every bid is a valid boat.
c | Whenever every sailor has reserved at least one boat | Incorrect; unbooked sailors like Brutus (29) simply do not appear in Reserves.
d | No assumption is needed; it works on any tables | Incorrect; without FK constraints, Reserves could hold orphan sids or invalid bids not in Sailors or Boats.
explain: Checking FK constraints (Take Care Note 3) justifies skipping Sailors and Boats:
- Every row in Reserves represents a valid booking by an existing sailor (sid ∈ Sailors.sid) for an existing boat (bid ∈ Boats.bid).
- π_{sid}(R2) = {22, 31, 64, 74}.
trap: Always ask: "What is asked? What is given? What are the PKs and FKs?" before dropping a table from a query!
```

### Q62 · Q4' — Names for At Least One Boat (`Q1` vs `Q2` Cost)
```quiz
q: On S3 (10 rows) and R2 (10 rows, 4 unique sids), compare Q1 = π_{sname}(Sailors ⋈ Reserves) against Q2 = π_{sname}(Sailors ⋈ π_{sid}(Reserves)). How many naive join comparisons does each perform?
a | Q1: 100 comparisons; Q2: 4 comparisons | Incorrect; "4" is the tuple count of π_{sid}(R2), not the join comparison count!
*b | Q1: 100 comparisons; Q2: 40 comparisons | Correct! 10 × 10 = 100 in Q1 vs 10 × 4 = 40 in Q2 — returning {Dustin, Horatio, Lubber}.
c | Q1: 40 comparisons; Q2: 10 comparisons | Incorrect; undercounts both joins.
d | Q1: 100 comparisons; Q2: 100 comparisons | Incorrect; π_{sid} cuts R2 from 10 rows down to 4 rows before the join.
explain: Compute cardinality of each join input:
- Q1: |S3| = 10, |R2| = 10 → 10 × 10 = 100 naive comparisons.
- Q2: |S3| = 10, |π_{sid}(R2)| = |{22, 31, 64, 74}| = 4 → 10 × 4 = 40 naive comparisons.
- Output names: {Dustin, Lubber, Horatio} (both Horatio 64 and Horatio 74 appear, collapsing to 1 Horatio under π_{sname}).
trap: Corrects the handwritten board slip that wrote "→ 4 comparison" next to π_{sid}(Reserve) when meaning 4 tuples.
```

### Q63 · Q5 — Red OR Green Boat Names (+ `101 or 102` Sketch Trap)
```quiz
q: Which of the following queries correctly finds the names of sailors who have reserved a red OR a green boat (and why does the single-row sketch linking R1.bid=101 and R2.bid=102 fail for OR)?
a | Only π_{sname}((Tempred ∪ Tempgreen) ⋈ Sailors) works; unioning sname directly fails | Incorrect; projection distributes over union (π_A(X ∪ Y) ≡ π_A(X) ∪ π_A(Y)), so unioning on sname ALSO succeeds for OR!
*b | All three work: single-row σ_{color='red' ∨ color='green'}, union of sids before joining S, and union of snames — while joining R1 (101) and R2 (102) on sid actually encodes AND, not OR | Correct! All three valid queries return {Dustin, Horatio, Lubber} on S3/R2/B1; the self-join requires BOTH 101 AND 102!
c | σ_{color='red' ∧ color='green'}(Boats) finds red-or-green boats | Incorrect; ∧ checks for a single boat that is simultaneously red and green (always ∅).
d | Union of snames fails because Horatio appears twice | Incorrect; union is inclusive, so if either Horatio booked a red or green boat, Horatio belongs in the result.
explain: Disjunction (OR) is forgiving:
- Boats matching red ∨ green = {102, 103, 104} → R2 sids {22, 31, 64, 74} → {Dustin, Horatio, Lubber}.
- Union distributes under projection: π_{sname}(red) ∪ π_{sname}(green) ≡ π_{sname}(red ∪ green).
- Single-row σ_{color='red' ∨ color='green'}(Boats) is cleanest and cheapest!
- By contrast, the board sketch for "101 or 102" placed S.sid = R1.sid = R2.sid with R1.bid = 101 and R2.bid = 102 side-by-side on one row — which only matches sailors who booked BOTH 101 AND 102.
trap: Remember the identity π_A(X ∪ Y) ≡ π_A(X) ∪ π_A(Y) holds for non-key A, unlike intersection!
```

### Q64 · Q6 (Trap 1) — Why `σ_{color='red' ∧ color='green'}(Boats)` Fails
```quiz
q: To find names of sailors who reserved a red AND a green boat, what does π_{sname}(S ⋈ R ⋈ σ_{color='red' ∧ color='green'}(Boats)) — or equivalently (σ_{color='red'} Boats) ∩ (σ_{color='green'} Boats) — return?
a | {Dustin, Lubber} | Incorrect; no single boat tuple in B1 has both color='red' AND color='green'.
b | {Dustin, Lubber, Horatio} | Incorrect; that is the erroneous non-key intersection output (Trap 2).
*c | Always empty (∅), because σ evaluates one single row at a time and bid is a key (one boat has only one color) | Correct! Contradictory equality predicates on one single-valued attribute always yield ∅.
d | A syntax error | Incorrect; it is syntactically valid and evaluates cleanly to an empty relation.
explain: Selection (σ) tests each tuple in isolation:
- Since bid is the primary key of Boats and color is atomic/single-valued, no tuple can simultaneously hold color = 'red' and color = 'green'.
- Thus σ_{color='red' ∧ color='green'}(Boats) = ∅, making the entire outer join chain ∅.
trap: "AND" across two distinct reservations of the same sailor CANNOT be expressed as ∧ on a single Boats row.
```

### Q65 · Q6 (Trap 2) — Why Intersecting on `sname` Fails (`Horatio` & `Baburao`)
```quiz
q: Using S3, R2, and B1, why is TempRed = π_{sname}(σ_{color='red'}(Boats) ⋈ R ⋈ S), TempGreen = π_{sname}(σ_{color='green'}(Boats) ⋈ R ⋈ S), TempRed ∩ TempGreen WRONG?
a | It returns ∅ instead of {Dustin, Lubber} | Incorrect; Dustin and Lubber still appear in both sets.
b | It fails to be union-compatible | Incorrect; both TempRed and TempGreen have schema (sname).
*c | It wrongly includes Horatio because two distinct sailors share that name (sid 64 reserved red 102; sid 74 reserved green 103) — sname is NOT a key! | Correct! Same bug hits the instructor's Baburao counterexample (sid 20 red, sid 21 green).
d | It misses Dustin because Dustin reserved boat 101 (blue) | Incorrect; Dustin reserved 101, 102 (red), 103 (green), and 104 (red).
explain: Compare the two sets projected onto non-key sname:
- TempRed = {Dustin (22), Lubber (31), Horatio (64)}.
- TempGreen = {Dustin (22), Lubber (31), Horatio (74)}.
- TempRed ∩ TempGreen = {Dustin, Lubber, Horatio} — FALSE POSITIVE! Neither Horatio 64 nor Horatio 74 reserved both colors.
- Instructor's counterexample: Baburao (sid 20, red) and Baburao (sid 21, green) wrongly survive name intersection.
trap: Take Care Note 6: ∪, ∩, −, and joins on non-key attributes can silently merge distinct entities!
```

### Q66 · Q6 (Correct) — Exact Key-Based Intersection for Red AND Green Boats
```quiz
q: Using S3, R2, and B1, what is the CORRECT relational algebra query and final output for "Find the names of sailors who have reserved a red and a green boat"?
a | π_{sname}(S ⋈ ((σ_{color='red'} Boats) ⋈ R ∩ (σ_{color='green'} Boats) ⋈ R)) → {Dustin, Lubber} | Incorrect — check the schemas: bid 102 (red) ≠ bid 103 (green), so intersecting full Boats⋈R rows yields ∅!
*b | ρ(Tempred, π_{sid}((σ_{color='red'} Boats) ⋈ Reserves)), ρ(Tempgreen, π_{sid}((σ_{color='green'} Boats) ⋈ Reserves)), π_{sname}((Tempred ∩ Tempgreen) ⋈ Sailors) → {Dustin, Lubber} | Correct! Intersect on key sid first ({22,31,64} ∩ {22,31,74} = {22,31}), then join Sailors to recover {Dustin, Lubber}.
c | Same as b, returning {Dustin, Lubber, Horatio} | Incorrect; 64 ∉ Tempgreen and 74 ∉ Tempred.
d | Same as b, returning {Dustin} | Incorrect; Lubber (sid 31) reserved both 102 (red) and 103 (green).
explain: Step-by-step evaluation on S3, R2, B1:
- Tempred = π_{sid}(σ_{color='red'}(B1) ⋈ R2) = {22, 31, 64}.
- Tempgreen = π_{sid}(σ_{color='green'}(B1) ⋈ R2) = {22, 31, 74}.
- Intersection on PRIMARY KEY sid: {22, 31, 64} ∩ {22, 31, 74} = {22, 31}.
- Join with Sailors S3 and project sname: 22 → Dustin, 31 → Lubber → {Dustin, Lubber}.
trap: Notice how intersecting BEFORE projecting to sid (keeping bid/color/day) also yields ∅ — you must project to the EXACT entity key (sid) before ∩!
```

## 5. Advanced Sailors Queries & GATE PYQs (`Q67–Q82`, `P.174–276`)

### Q67 · `Q7` — Sailors Who Reserved at Least Two Boats (`P.174–176`)
```quiz
q: Which relational algebra query returns the names of sailors who have reserved at least two DISTINCT boats?
a | π_{sname}(S ⋈ R₁ ⋈_{R₁.sid = R₂.sid} R₂) | Missing R₁.bid ≠ R₂.bid allows R₁ and R₂ to match the same row or same boat!
*b | π_{sname}((S ⋈ R₁) ⋈_{R₁.sid = R₂.sid ∧ R₁.bid ≠ R₂.bid} R₂) | Correct! Self-joining Reserves on same sid and distinct bid ensures ≥ 2 distinct boats.
c | π_{sname}(S ⋈ R₁ ⋈_{R₁.sid = R₂.sid ∧ R₁.day ≠ R₂.day} R₂) | Reserving the same boat on two different dates passes R₁.day ≠ R₂.day!
d | π_{sname}(σ_{bid ≠ bid}(S ⋈ R)) | Comparing bid ≠ bid on one row is always FALSE (∅).
explain: Create two copies R₁, R₂ of Reserves and join on R₁.sid = R₂.sid ∧ R₁.bid ≠ R₂.bid, then join Sailors S on sid and project sname.
trap: Always enforce inequality on the distinguishing attribute (R₁.bid ≠ R₂.bid), not just day or tuple identity.
```

### Q68 · `Q8` — Sailors Who Reserved Exact One Boat (`P.177–182`)
```quiz
q: Why does computing "names of sailors who reserved exact one boat" as (names with ≥ 1 boat) − (names with ≥ 2 boats) FAIL?
a | Set difference is non-commutative | True, yet the real bug here is subtracting on a non-key attribute (sname)!
*b | Two distinct sailors can share the same name (e.g., sid 20 booked 1 boat, sid 21 booked 2 boats, both named baburao) | Correct! Subtracting on sname wrongly eliminates baburao; subtract on PK sid first, then join Sailors.
c | Set difference requires bag semantics | Relational algebra uses set semantics cleanly when performed on PK sid.
d | It returns sailors with 0 boats | Sailors with 0 boats are excluded from both sets.
explain: Take Care Note 6 again: compute Temp1 = π_{sid}(Reserves) and Temp2 = π_{R₁.sid}(R₁ ⋈_{R₁.sid=R₂.sid ∧ R₁.bid≠R₂.bid} R₂), then return π_{sname}((Temp1 − Temp2) ⋈ Sailors).
trap: Union/intersection/difference/join on a non-key attribute can silently corrupt answers whenever duplicate names exist.
```

### Q69 · `Q9` — Sailors Who Reserved All Boats (`P.183–189`)
```quiz
q: Using S3, R2, and B1 (boats 101–104), what does ρ(Tempsids, π_{sid,bid}(Reserves) ÷ π_{bid}(Boats)); π_{sname}(Tempsids ⋈ Sailors) return?
*a | {Dustin} (Tempsids = {22}) | Correct! Only sid 22 reserved all 4 boats (101, 102, 103, 104).
b | {Dustin, Lubber} (Tempsids = {22, 31}) | Lubber (31) reserved {102, 103, 104}, missing boat 101.
c | {Dustin, Horatio} | Horatio (64) reserved only {101, 102}; Horatio (74) reserved only {103}.
d | {22} | Joining Tempsids with Sailors and projecting sname outputs names, not sid.
explain: Check bid-sets in R2 against π_{bid}(B1) = {101, 102, 103, 104}:
- sid 22: {101, 102, 103, 104} ✓ → Dustin.
- sid 31: {102, 103, 104} (misses 101) ✗.
- sid 64: {101, 102} ✗. sid 74: {103} ✗.
trap: Remember "all" triggers division (÷); do not forget the final join with Sailors to fetch sname.
```

### Q70 · `Q10` — Sailors Who Reserved All Interlake Boats (`P.190–194`)
```quiz
q: Using S3, R2, and B1 (where boats 101 and 102 have bname = 'Interlake'), what does ρ(Tempsids, π_{sid,bid}(Reserves) ÷ π_{bid}(σ_{bname='Interlake'}(Boats))); π_{sname}(Tempsids ⋈ Sailors) return?
a | {Dustin} | Missed Horatio (sid 64), who also reserved both 101 (9/5/98) and 102 (9/8/98)!
*b | {Dustin, Horatio} (Tempsids = {22, 64}) | Correct! Both 22 and 64 reserved both Interlake boats {101, 102}.
c | {Dustin, Lubber, Horatio} | Lubber (31) missed boat 101 (Interlake blue).
d | {Horatio} | Dustin (22) reserved all 4 boats, including both 101 and 102.
explain: First filter Boats to bname = 'Interlake' → {101, 102}. In R2, sid 22 has {101, 102, 103, 104} ⊇ {101, 102}, and sid 64 has {101, 102} ⊇ {101, 102}. Tempsids = {22, 64} → {Dustin, Horatio}.
trap: Extra non-Interlake reservations (103, 104) never disqualify sid 22 in division.
```

### Q71 · GATE CSE 2019 Q55 — Difference of Projected Theta Joins (`P.197–202`)
```schema
name: P
cols: X | Y | Z
X1 | Y1 | Z1
X1 | Y1 | Z2
X2 | Y2 | Z2
X2 | Y4 | Z4
```
```schema
name: Q
cols: X | Y | T
X2 | Y1 | 2
X1 | Y2 | 5
X1 | Y1 | 6
X3 | Y3 | 1
```
```schema
name: R
cols: Y | V
Y1 | V1
Y3 | V2
Y2 | V3
Y2 | V2
```
```quiz
q: (GATE CSE 2019 Q55) How many tuples are returned by Π_X(σ_{P.Y=R.Y ∧ R.V=V2}(P × R)) − Π_X(σ_{Q.Y=R.Y ∧ Q.T>2}(Q × R))?
a | 0 | A contains X2 and B contains only X1, so A − B is non-empty!
*b | 1 | Correct! A = {X2}, B = {X1}, so A − B = {X2} (1 tuple).
c | 2 | Only X2 survives in A (row (X2, Y2, Z2) matches R(Y2, V2)).
d | 3 | Projection onto X deduplicates values before set difference.
explain: Rewrite both selections on cross products as theta joins:
- A: R rows with V = V2 are (Y3, V2) and (Y2, V2). Matching P.Y: only (X2, Y2, Z2) → A = {X2}.
- B: Q rows with T > 2 are (X1, Y2, 5) and (X1, Y1, 6). Both Y2 and Y1 appear in R → B = {X1}.
- A − B = {X2} − {X1} = {X2} → 1 tuple.
trap: Watch strict Q.T > 2 — row (X2, Y1, 2) fails because 2 is not > 2!
```

### Q72 · GATE CSE 2021 Set 1 Q27 — Self-Join on `empAge` (`P.203–220`)
```quiz
q: (GATE CSE 2021 S1 Q27) On empAge(empNo, age) with key empNo (500 employees), what does Π_{empNo}(empAge ⋈_{age > age1} ρ_{empNo1, age1}(empAge)) generate?
a | Employee numbers of only those employees whose age is the maximum | Wrong — max employees satisfy age ≥ age1 for all, not just > some single employee.
b | Employee numbers of only those employees whose age is more than the age of exactly one other employee | Wrong — that requires (not min) − (older than ≥ 2 employees).
*c | Employee numbers of all employees whose age is not the minimum | Correct! Any employee strictly older than at least one other employee survives.
d | Employee numbers of all employees whose age is the minimum | That is Π_{empNo}(E) − Π_{E1.empNo}(E1 ⋈_{E1.age > E2.age} E2).
explain: Put two copies side by side: an empNo survives iff there exists some row in the right copy with strictly smaller age (age > age1). Only minimum-age employees have NO one younger than them.
- Flipping projection to Π_{empNo1} returns all employees whose age is NOT maximum.
- Subtracting (not min) from all empNo returns minimum-age employees; subtracting (not max) returns maximum-age employees.
trap: Do not confuse "there exists someone younger" (not min) with "older than everyone" (max) or "older than exact 1" (Option B = C − T using 3-way self-join).
```

### Q73 · GATE CSE 1998 Q1.33 — Union-Compatible Equijoin (`P.221–230`)
```quiz
q: (GATE CSE 1998 Q1.33) Given two union-compatible relations R₁(A, B) and R₂(C, D), what is the result of R₁ ⋈_{A=C ∧ B=D} R₂?
a | R₁ ∪ R₂ | Join keeps only matching tuples, not unmatched ones.
b | R₁ × R₂ | Condition A = C ∧ B = D filters out non-matching pairs.
c | R₁ − R₂ | Set difference excludes matching tuples instead of keeping them.
*d | R₁ ∩ R₂ | Correct! Matching every column pairwise keeps exact common tuples (under Ramakrishnan's convention without duplicate columns).
explain: Because R₁(A, B) and R₂(C, D) are union-compatible (same arity and domains), requiring A = C ∧ B = D selects exact identical tuples present in both relations.
- Textbook nuance: Navathe & Ullman keep duplicate columns (A, B, C, D) in equijoin, while Ramakrishnan omits duplicates, matching option D (R₁ ∩ R₂).
trap: Identical column names give R ⋈ S ≡ R ∩ S automatically; differing names need A = C ∧ B = D.
```

### Q74 · GATE CSE 1999 Q1.18 / ISRO 2016 Q53 — Natural Join Size Bounds (`P.231–239`)
```quiz
q: (GATE CSE 1999 Q1.18 / ISRO 2016 Q53) Consider the natural join of R (m tuples) with S (n tuples). The maximum and minimum sizes of the join respectively are:
a | m + n and 0 | Wrong — cross product multiplies (mn), never adds (m + n).
*b | mn and 0 | Correct! Max = mn (disjoint schemas or full match); min = 0 (iff ≥ 1 common attr with zero matching values).
c | m + n and ∣m − n∣ | Neither bound applies to natural join cardinality.
d | mn and m + n | Minimum is 0 when join attribute values are disjoint.
explain: Min = 0 whenever R and S share ≥ 1 common attribute and zero matching values occur. Max = mn whenever R and S either share zero common attributes (R × S) or match on every pair of rows.
trap: Remember the "iff" condition: min = 0 requires at least one common attribute name (for disjoint non-empty tables, size is always mn!).
```

### Q75 · GATE CSE 1992 Q13b — `FREQUENTS / SERVES / LIKES` (`P.240–246`)
```quiz
q: (GATE CSE 1992 Q13b) Given FREQUENTS(CUSTOMER, HOTEL), SERVES(HOTEL, SNACKS), LIKES(CUSTOMER, SNACKS), which optimized RA query prints the hotels that serve snacks customer Rama likes?
a | π_{HOTEL}(σ_{CUSTOMER='Rama'}(FREQUENTS ⋈ SERVES ⋈ LIKES)) | Wrongly restricts to hotels Rama visits — the prompt only asks hotels serving snacks Rama likes!
b | π_{HOTEL}(σ_{CUSTOMER='Rama'}(LIKES ⋈ SERVES)) | Correct answer, yet unoptimized (does 100 × 50 = 5,000 join checks before filtering).
*c | π_{HOTEL}(σ_{CUSTOMER='Rama'}(LIKES) ⋈ SERVES) | Correct and optimized! Early selection filters LIKES first (100 scans + 50 join checks).
d | π_{HOTEL}(LIKES ÷ SERVES) | Schemas do not even satisfy attr(SERVES) ⊆ attr(LIKES).
explain: Only LIKES and SERVES are needed (FREQUENTS is unused!). Pushing σ_{CUSTOMER='Rama'} onto LIKES before natural-joining on SNACKS slashes comparisons dramatically while preserving exact results.
trap: Never include an unused table (FREQUENTS) just because it sits in the schema.
```

### Q76 · GATE CSE 1994 Q3.8 — Minimum `(∪, −)` Operators for `R ∩ S` (`P.247–250`)
```quiz
q: (GATE CSE 1994 Q3.8) What is a relational algebra expression using the MINIMUM number of operators from (∪, −) that is equivalent to R ∩ S?
*a | R − (R − S) (or S − (S − R)) — 2 operators | Correct! Uses only two set differences and zero unions.
b | (R ∪ S) − ((R − S) ∪ (S − R)) — 5 operators | Mathematically equivalent, yet uses 5 operators instead of 2!
c | (R ∪ S) − (R − S) − (S − R) — 4 operators | Equivalent, yet uses 4 operators instead of 2.
d | R − (S − R) — 2 operators | Evaluates to R (since S − R is disjoint from R), NOT R ∩ S!
explain: Draw the Venn diagram: R − S removes the overlap R ∩ S from R; subtracting (R − S) back out of R leaves exact R ∩ S!
- Handy sister identities: R − (S − R) = R; S − (R − S) = S; R − (R − S) = S − (S − R) = R ∩ S.
trap: Option d is a classic slip — always double-check with a 2-element Venn example!
```

### Q77 · GATE CSE 1995 Q27 — `AUTHOR / PUBLISHER / BOOK` (`P.251–258`)
```quiz
q: (GATE CSE 1995 Q27) Given AUTHOR(ANAME, INSTITUTION, ACITY, AGE), PUBLISHER(PNAME, PCITY), and BOOK(TITLE, ANAME, PNAME), which optimized query lists all attributes of authors who published a book for 'TECHNICAL PUBLISHERS'?
a | π_{ANAME, INSTITUTION, ACITY, AGE}(PUBLISHER ⋈ BOOK ⋈ AUTHOR) | Missing the PNAME = 'TECHNICAL PUBLISHERS' filter (and needlessly joins PUBLISHER).
*b | π_{ANAME, INSTITUTION, ACITY, AGE}((σ_{PNAME='TECHNICAL PUBLISHERS'}(BOOK)) ⋈ AUTHOR) | Correct! Early selection on BOOK avoids joining PUBLISHER and shrinks the join input.
c | π_{ANAME}((σ_{PCITY='Madras'}(PUBLISHER)) ⋈ BOOK) | That answers part C (author names for publishers in Madras), not part B!
d | π_{PNAME}(PUBLISHER) | That answers part A (all publisher names).
explain: Check all three parts:
- Part A: π_{PNAME}(PUBLISHER).
- Part B: π_{ANAME, INSTITUTION, ACITY, AGE}((σ_{PNAME='TECHNICAL PUBLISHERS'}(BOOK)) ⋈ AUTHOR) — early σ on BOOK!
- Part C: π_{ANAME}((σ_{PCITY='Madras'}(PUBLISHER)) ⋈ BOOK) — early σ on PUBLISHER!
trap: Notice part B asks for ALL attributes of AUTHOR (not just ANAME), and PNAME is already inside BOOK so PUBLISHER isn't needed.
```

### Q78 · GATE CSE 2001 Q1.24 — Constant-Length RA Expressive Power (`P.259–272`)
```quiz
q: (GATE CSE 2001 Q1.24) A graph's adjacency relation is stored in Adj(X, Y). Which query CANNOT be expressed by a relational algebra expression of CONSTANT length?
a | List all vertices adjacent to a given vertex a₁ | Constant: π_Y(σ_{X=a₁}(Adj)).
b | List all vertices which have self-loops | Constant: π_X(σ_{X=Y}(Adj)).
c | List all vertices belonging to cycles of fewer than 3 vertices | Constant: self-loops ∪ π_{A1.X}(σ_{A1.X≠A1.Y ∧ A1.X=A2.Y ∧ A1.Y=A2.X}(A1 × A2)).
*d | List all vertices reachable from a given vertex | Correct! Needs up to n − 1 self-joins (O(n), bounded by graph diameter, NOT constant).
explain: Pure Relational Algebra has no recursion or looping operator. Any fixed-length cycle (length 1, 2, 3, 4) needs a fixed number of self-joins, whereas general reachability (transitive closure) depends on the number of vertices n (up to diameter ≤ n − 1).
- Key distinction: diameter ≠ longest simple path — diameter bounds shortest-path reachability joins.
trap: Don't confuse "finite for a fixed graph of n vertices" with "constant length independent of n".
```

### Q79 · Brainstorm HW — Cardinality Bounds on `R1(X, Y)` & `R2(X, Y)` (`P.273`)
```quiz
q: Given integer-valued relations R1(X, Y) (∣R1∣ = t₁ > 0) and R2(X, Y) (∣R2∣ = t₂ > 0) with no extra assumptions, which min–max tuple bounds are ALL correct?
a | R1 ∪ R2: [0, t₁+t₂]; R1 ∩ R2: [0, min(t₁,t₂)]; R1 − R2: [0, t₁] | Wrong — since t₁, t₂ > 0, min∣R1 ∪ R2∣ = max(t₁, t₂) > 0, and min∣R1 − R2∣ = max(0, t₁ − t₂).
*b | R1 ∪ R2: [max(t₁,t₂), t₁+t₂]; R1 ∩ R2 and R1 ⋈ R2: [0, min(t₁,t₂)]; R1 − R2: [max(0,t₁−t₂), t₁] | Correct! Under set semantics with no NULLs, identical schemas make R1 ⋈ R2 = R1 ∩ R2.
c | R1 ∪ R2: [t₁, t₁+t₂]; R1 ⋈ R2: [0, t₁·t₂] | Wrong — identical schemas (X, Y) cap R1 ⋈ R2 at min(t₁, t₂), not t₁·t₂!
d | R1 − R2: [t₁−t₂, t₁+t₂] | Difference can never exceed t₁ or drop below 0!
explain: Because both relations share schema (X, Y) with integer domains and no NULLs:
- R1 ∪ R2: min when smaller is subset of larger → max(t₁, t₂); max when disjoint → t₁ + t₂.
- R1 ∩ R2 = R1 ⋈ R2: min when disjoint → 0; max when smaller ⊆ larger → min(t₁, t₂).
- R1 − R2: min when maximum overlap occurs → max(0, t₁ − t₂); max when disjoint → t₁.
trap: Always check if R1 and R2 share ALL attributes before writing t₁ × t₂ for natural join!
```

### Q80 · GATE CSE 2005 Q30 — Lossy Natural Join Relation (`P.274`)
```quiz
q: (GATE CSE 2005 Q30) For r on (A, B, C, D), define r₁ = π_{A,B,C}(r), r₂ = π_{A,D}(r), and s = r₁ ⋈ r₂. Given the decomposition is LOSSY, which is TRUE?
a | s ⊂ r | Joining projections can never lose original tuples of r (always r ⊆ s).
b | r ∪ s = r | Would imply s ⊆ r, contradicting lossiness (s has spurious tuples).
*c | r ⊂ s | Correct! Every original tuple is always in s (r ⊆ s), and lossy adds ≥ 1 spurious tuple (r ⊂ s).
d | r ⋈ s = s | Since r ⊆ s with identical schema, r ⋈ s = r ∩ s = r (not s).
explain: Decomposition via projection + natural join is monotone: every tuple t ∈ r projects into r₁ and r₂ and re-joins into s = r₁ ⋈ r₂, guaranteeing r ⊆ s. Lossy means spurious tuples exist in s \ r, giving strict containment r ⊂ s.
trap: Never pick s ⊂ r — lossy means EXTRA (spurious) tuples, not missing original tuples!
```

### Q81 · GATE CSE 2010 Q43 — Natural Join Size Under FDs (`P.275`)
```quiz
q: (GATE CSE 2010 Q43) Relations R(A, B, C) (200 tuples) and S(B, D, E) (100 tuples) satisfy FDs B → A and A → C. What is the MAXIMUM number of tuples possible in R ⋈ S?
*a | 100 | Correct! B → A and A → C imply B⁺ = {A, B, C}, so B is a key of R; each row of S matches at most 1 row of R!
b | 200 | A row of R can fail to match S, and S only has 100 rows each matching ≤ 1 row of R.
c | 300 | Joins do not sum cardinalities.
d | 2000 | Even without FDs 200 × 100 = 20,000, and B being a key of R caps matches at 100!
explain: Compute attribute closure of common column B inside R(A, B, C):
- B → A (given), A → C (given) ⇒ B⁺ = {A, B, C}.
- Therefore B is a candidate key (superkey) of R — no two tuples of R share the same B value.
- Joining each of the 100 tuples in S(B, D, E) on B finds at most 1 matching tuple in R ⇒ max ∣R ⋈ S∣ = 100.
trap: Always compute the FD closure of the common join attributes inside both tables before guessing max join size!
```

### Q82 · GATE CSE 2015 Set 2 Q32 — Full Natural Outer Join (`P.276`)
```quiz
q: (GATE CSE 2015 S2 Q32) Given R₁(A, B) = {(1, 5), (3, 7)} and R₂(A, C) = {(1, 7), (4, 9)}, let R(A, B, C) = R₁ ⟗ R₂ (full natural outer join). Consider a=(1,5,null), b=(1,null,7), c=(3,null,9), d=(4,7,null), e=(1,5,7), f=(3,7,null), g=(4,null,9). Which statement is correct?
a | R contains a, b, e, f, g but not c, d | Tuples a and b must NOT appear because A = 1 matches across both tables!
b | R contains all a, b, c, d, e, f, g | Tuples c, d cross mismatched keys (3 vs 4) and a, b wrongly NULL-pad a matched row.
*c | R contains e, f, g but not a, b | Correct! Match (1,5,7) = e; dangling R₁ (3,7,null) = f; dangling R₂ (4,null,9) = g.
d | R contains e but not f, g | Inner join keeps only e; FULL outer join also retains dangling f and g.
explain: Common attribute is A:
- A = 1 matches (1, 5) with (1, 7) → e = (1, 5, 7) (no NULL-padded copies a or b!).
- A = 3 is dangling in R₁ → f = (3, 7, null).
- A = 4 is dangling in R₂ → g = (4, null, 9).
- Exact full outer join result: {e, f, g}.
trap: Only UNMATCHED tuples get NULL-padded — never emit a NULL-padded copy alongside a matched tuple.
```
