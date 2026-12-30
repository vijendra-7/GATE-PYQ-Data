## 1. Division Intuition, Healy Steps & Maier Method

### Q1 · Definition of `R ÷ S` on `R(Kid, Game)` and `S(Game)`
```quiz
q: Given R(Kid, Game) and S(Game), what does the query R / S output?
*a | Kids who play ALL the games listed in S | Correct! Division captures the universal quantifier ("for every game in S").
b | Kids who play at least one game listed in S | That is a natural join projected onto Kid, not division.
c | Games played by every kid in R | That swaps the roles of dividend and divisor attributes.
d | Kids who play ONLY the games listed in S and no other games | Division allows extra games outside S; it checks S ⊆ games(kid).
explain: By definition, R(Kid, Game) ÷ S(Game) produces Q(Kid) containing every Kid value a in π_Kid(R) such that (a, g) ∈ R for every game g ∈ S.
- Extra games played by a kid that are not listed in S do not disqualify the kid.
trap: Do not confuse "plays all games in S" with "plays only games in S" — extra tuples outside S are ignored.
```

### Q2 · Interpreting `π_Kid(R) × S`
```quiz
q: Given R(Kid, Game) and S(Game), what does the expression π_Kid(R) × S output?
a | Pairs (Kid, Game) where Kid does not play Game | That requires subtracting R afterwards: (π_Kid(R) × S) − R.
b | Kids who play every game in S | That is the full division result R ÷ S.
*c | All possible (Kid, S.game) pairs combining every kid in R with every game in S | Correct! It builds the ideal world where every kid plays every required game.
d | Only the (Kid, Game) pairs already recorded in R | That would be R itself (filtered to S.game), not a cross product.
explain: First, π_Kid(R) extracts every distinct kid appearing in R. Taking the Cartesian product with S pairs every such kid with every game listed in S.
- Schema: (Kid, Game); cardinality: ∣π_Kid(R)∣ × ∣S∣.
trap: This intermediate table is NOT reality — it is the full candidate grid from which R is subtracted next.
```

### Q3 · Worked Healy Division on `R(kid, game)` and `S(game)`
```schema
name: R
cols: kid | game
a | 1
a | 2
b | 2
```
```schema
name: S
cols: game
1
2
```
```quiz
q: For the tables R(kid, game) and S(game) shown above, what is the result of R / S using Healy's steps?
*a | {(a)} | Correct! Only kid a plays both game 1 and game 2; kid b misses game 1.
b | {(b)} | Kid b is in π_kid(T) — the disqualified kids who miss some game in S.
c | {(a), (b)} | That is π_kid(R), before subtracting disqualified kids.
d | {(b, 1)} | That is T = (π_kid(R) × S) − R, the missing-pair table.
explain: Trace all 5 steps of Healy's division formula π_kid(R) − π_kid((π_kid(R) × S) − R):
- Step 1: π_kid(R) = {(a), (b)}.
- Step 2: M = π_kid(R) × S = {(a, 1), (a, 2), (b, 1), (b, 2)}.
- Step 3: T = M − R = {(b, 1)} (kid b does not play game 1).
- Step 4: π_kid(T) = {(b)} (kids who do not play some S.game).
- Step 5: π_kid(R) − π_kid(T) = {(a), (b)} − {(b)} = {(a)}.
trap: Always subtract π_kid(T) from π_kid(R) — stopping at step 3 or 4 outputs missing pairs or disqualified kids instead of winners.
```

### Q4 · Interpreting `(π_Kid(R) × S) − R`
```quiz
q: Given R(Kid, Game) and S(Game), what does (π_Kid(R) × S) − R output?
a | Kids who play every game in S | That requires projecting Kid and subtracting from π_Kid(R).
*b | Those (kid, S.game) pairs where kid k_i does NOT play S.game g_j | Correct! Subtracting reality R from all ideal pairs leaves exactly the missing pairs.
c | All kids who do NOT play some S.game | That is π_Kid((π_Kid(R) × S) − R), a unary relation Q(Kid).
d | Pairs (kid, game) where kid plays a game NOT listed in S | That corresponds to R − (π_Kid(R) × S), the reverse difference.
explain: π_Kid(R) × S contains every combination (k_i, g_j) with k_i ∈ π_Kid(R) and g_j ∈ S. Removing tuples present in R leaves exactly those pairs (k_i, g_j) where k_i does NOT play required game g_j.
- Notice its schema is binary: (Kid, Game), not unary (Kid).
trap: Check whether there is a π_Kid(...) wrapper outside the set difference — without it, the output consists of (Kid, Game) pairs rather than just Kid values.
```

### Q5 · Interpreting `π_Kid((π_Kid(R) × S) − R)`
```quiz
q: Given R(Kid, Game) and S(Game), what does π_Kid((π_Kid(R) × S) − R) output?
a | All kids who play all S.games | Missing the leading π_Kid(R) − (...) subtraction!
b | Missing (Kid, S.game) pairs | The outer π_Kid(...) projects out Game, leaving only Kid.
*c | All kids who do NOT play some S.game | Correct! Any kid who missed at least one game in S appears here as disqualified.
d | Empty set whenever R is non-empty | It is empty only if every kid plays every game in S (or if S = ∅).
explain: Step 1 builds all (Kid, S.game) pairs; Step 2 subtracts R to expose every missing (k_i, g_j) pair; Step 3 projects Kid, returning all kids who fail to play at least one game in S.
- If a kid plays all S.games, they have zero rows in (π_Kid(R) × S) − R, so they do not appear in this projection.
trap: In GATE options, examiners frequently ask for this exact sub-expression hoping you jump straight to R ÷ S.
```

### Q6 · Interpreting `π_Kid(R) − π_Kid((π_Kid(R) × S) − R)`
```quiz
q: Given R(Kid, Game) and S(Game), what does π_Kid(R) − π_Kid((π_Kid(R) × S) − R) output?
a | Kids who play NO games in S | Kids playing zero games still appear in the disqualified set and get removed.
b | Kids who play at least one game in S | That is simply π_Kid(R ⋈ S), not this difference.
c | Kids who fail to play some game in S | That is the subtracted term π_Kid((π_Kid(R) × S) − R).
*d | Kids who play ALL S.games (i.e., R / S) | Correct! This is Healy's complete basic-operator implementation of division.
explain: Taking all kids in R (π_Kid(R)) and removing every kid who fails to play at least one game in S (π_Kid((π_Kid(R) × S) − R)) leaves exactly those kids who play every game in S.
- Operators used: only π, ×, and − (Healy's Division).
trap: Make sure the column order of π_Kid(R) × S matches R's column order before subtracting R. For R(A, B) ÷ S(A), write π_B(R) − π_B((S × π_B(R)) − R).
```

### Q7 · Maier's Intersection Conceptual Check
```quiz
q: Given R(Kid, Game) and non-empty S(Game), for every game g_i ∈ S let K_i be the set of kids who play g_i. What is the intersection of all K_i?
a | Kids who play at least one game in S | That is the UNION (⋃ K_i), not the intersection.
*b | R / S — kids who play ALL games in S | Correct! A kid lies in ⋂ K_i iff the kid belongs to K_i for every game g_i ∈ S.
c | Kids who play NO games in S | Those kids belong to none of the K_i sets.
d | Disqualified kids who miss some game in S | That is the complement π_Kid(R) − ⋂ K_i.
explain: Each K_i = π_Kid(σ_{Game = g_i}(R)) holds the kids who play game g_i. Intersecting across all g_i ∈ S enforces logical AND over every game in S:
- Maier's Division formula: r₁ ÷ r₂ = ⋂_{t ∈ r₂} π_A(σ_{B = t}(r₁)).
trap: Unlike Healy's formula, Maier's intersection depends on enumerating the instance tuples of r₂, so it is a hand-solving shortcut rather than a single fixed-length static RA query.
```

### Q8 · Maier's Worked Intersection Checks (`K₁ ∩ K₂` and `A₁ ∩ A₂`)
```quiz
q: In the two lecture walkthroughs of Maier's division — (i) K₁ = {1, 2, 3} for g₁ and K₂ = {1, 3} for g₂; (ii) S(B) = {b₁, b₂} with A₁ = {1, 2, 3}, A₂ = {1, 2, 4}, and an extra value b₃ ∉ S in R — what are the two quotients R ÷ S?
a | (i) {1, 2, 3} and (ii) {1, 2, 3, 4} | Those are unions (⋃), not intersections (⋂).
*b | (i) {1, 3} and (ii) {1, 2} | Correct! Intersecting across only the values present in S drops kid 2 in (i) and drops 3 and 4 in (ii), ignoring b₃.
c | (i) {1, 3} and (ii) ∅ | Extra value b₃ is NOT in S, so it does not intersect into the result.
d | (i) {2} and (ii) {3, 4} | Those are symmetric differences, not intersections.
explain: Apply Maier's formula R ÷ S = ⋂_{t ∈ S} π_A(σ_{B = t}(R)):
- Case (i): K₁ ∩ K₂ = {1, 2, 3} ∩ {1, 3} = {1, 3} (kid 2 misses g₂).
- Case (ii): Only b₁, b₂ ∈ S contribute, giving A₁ ∩ A₂ = {1, 2, 3} ∩ {1, 2, 4} = {1, 2}; b₃ is ignored because b₃ ∉ S.
trap: Never intersect with sets for B values that appear only in R and NOT in S.
```

## 2. Division Cardinality & Empty-Table Edge Cases

### Q9 · Cardinality Bounds — Non-Empty `R` and `S`
```quiz
q: For R(Kid, Game) and S(Game), assume both R and S are non-empty sets with ∣R∣ = n and ∣S∣ = m. What are the minimum and maximum possible number of tuples in R / S?
a | min = 1, max = n | min can be 0 when no kid plays every game in S, and max is bounded by ⌊n / m⌋.
b | min = 0, max = n − m | Each winner requires m distinct tuples, so dividing by m — not subtracting m — bounds the count.
*c | min = 0, max = ⌊n / m⌋ | Correct! Zero kids may cover all m games; at most ⌊n / m⌋ kids can each hold m distinct tuples in R.
d | min = 0, max = ⌈n / m⌉ | A partial remainder group of fewer than m tuples cannot form a winning kid.
explain: Under set semantics on R(Kid, Game):
- Minimum = 0: occurs whenever every kid skips at least one game in S.
- Maximum = ⌊n / m⌋: each kid k ∈ R ÷ S requires m distinct tuples (k, g₁), …, (k, g_m) in R, so ∣R ÷ S∣ × m ≤ n, giving ∣R ÷ S∣ ≤ ⌊n / m⌋.
- Slide witness for n = 7, m = 3: S = {a, b, c}, R = {(1,a),(1,b),(1,c),(2,a),(2,b),(2,c),(3,a)} yields R ÷ S = {1, 2}, size 2 = ⌊7 / 3⌋.
trap: Take the floor, never the ceiling — leftover rows below m cannot qualify an extra kid.
```

### Q10 · Cardinality Bounds — Empty Divisor `S = ∅`, Non-Empty `R`
```quiz
q: For R(Kid, Game) and S(Game), assume S is empty (∣S∣ = 0) and R is non-empty (∣R∣ = n ≠ 0). What is R / S, and what are its minimum and maximum tuple counts?
a | ∅, with min = 0, max = 0 | That happens when R is empty, NOT when S is empty and R is non-empty.
b | Undefined (division by zero) | Relational algebra division is defined via Healy's formula, which gives a clean result here.
*c | π_Kid(R), with min = 1, max = n | Correct! Every distinct kid in R passes vacuously since no game in ∅ can be missed.
d | π_Kid(R), with min = 0, max = n | Because ∣R∣ = n ≥ 1, there is at least 1 distinct Kid value in R, so min = 1.
explain: Plug S = ∅ directly into Healy's formula:
- π_Kid(R) × ∅ = ∅ (cardinality ∣π_Kid(R)∣ × 0 = 0).
- ∅ − R = ∅, and π_Kid(∅) = ∅.
- R ÷ ∅ = π_Kid(R) − ∅ = π_Kid(R).
- Minimum = 1 (all n tuples share one Kid value); Maximum = n (all n tuples have distinct Kid values).
trap: Do not confuse R ÷ ∅ with arithmetic division by zero; by vacuous truth, zero kids are disqualified.
```

### Q11 · Empty Dividend `R = ∅`
```quiz
q: For R(A, B) and S(B), assume R is empty (∣R∣ = 0) and S has any cardinality (∣S∣ = 0 or ∣S∣ > 0). What is R / S?
*a | ∅ (cardinality 0) for ANY S, including S = ∅ | Correct! π_A(∅) = ∅, so Healy's formula evaluates to ∅ − ∅ = ∅.
b | ∅ if S ≠ ∅, but undefined if S = ∅ | Under Healy's definition, ∅ ÷ ∅ cleanly evaluates to ∅ (size 0).
c | All domain values of A if S = ∅ | Relational algebra restricts candidate tuples to π_A(R), which is empty when R = ∅.
d | S itself | Schema of R ÷ S is (A), never (B).
explain: Evaluate Healy's formula with R = ∅:
- π_A(∅) = ∅.
- (∅ × S) − ∅ = ∅ − ∅ = ∅, regardless of whether S is empty or non-empty.
- Final result: π_A(∅) − π_A(∅) = ∅, so ∣R ÷ S∣ = 0 always when R = ∅.
trap: Even for R = ∅ and S = ∅, the answer is ∅ (0 tuples), not undefined and not the full domain of A.
```

## 3. Natural Joins, Outer Joins & Concept MCQs

### Q12 · Natural Join Schema Check — `R(A, B, C, D) ⋈ S(A, C, E)`
```quiz
q: Given the schemas R(A, B, C, D) and S(A, C, E), what is the schema of R ⋈ S?
a | (A, B, C, D, A, C, E) | That keeps duplicate common attributes — an equijoin or Cartesian product schema, not a natural join.
*b | (A, B, C, D, E) | Correct! Natural join takes R ∪ S and keeps each common attribute (A and C) exactly once.
c | (A, C) | That keeps only the common attributes, dropping B, D, and E.
d | (B, D, E) | That drops the join attributes A and C, which natural join retains once.
explain: A [[Natural Join]] forms an equijoin on all common [[Attribute]]s (here A and C) and eliminates one duplicate copy of each common column.
- Resulting schema: {A, B, C, D} ∪ {A, C, E} = (A, B, C, D, E), degree 5.
trap: Matching occurs on ALL common columns together: R.A = S.A AND R.C = S.C.
```

### Q13 · Natural Join Special Case — Disjoint Schemas `R(A, B, C) ⋈ S(D, E)`
```quiz
q: Given R(A, B, C) and S(D, E), what is R ⋈ S?
a | ∅ (empty relation) | With no common attributes, the join condition is vacuously TRUE, not false.
*b | R × S (Cartesian product) | Correct! Every tuple of R pairs with every tuple of S, producing ∣R∣ × ∣S∣ tuples.
c | R ∩ S | Intersection applies only when schemas are union-compatible, not disjoint.
d | Undefined / invalid operation | Natural join is completely valid with disjoint schemas and simplifies to R × S.
explain: Because R(A, B, C) and S(D, E) share zero common [[Attribute]]s, there is no equality constraint to filter pairs.
- Every pair (r, s) satisfies the empty conjunction vacuously, so R ⋈ S = R × S with schema (A, B, C, D, E) and cardinality ∣R∣ × ∣S∣.
- Furthermore, when both R and S are non-empty, zero tuples dangle, so R ⟕ S = R ⟖ S = R ⟗ S = R × S as well.
trap: Do not say "no common column means no match (empty result)" — that is the #1 natural join myth in GATE.
```

### Q14 · Natural Join Special Case — Identical Schemas `R(A, B) ⋈ S(A, B)`
```quiz
q: Given R(A, B) and S(A, B) with no NULL values, what is R ⋈ S?
a | R × S | Both attributes are common, so tuples must match on both A and B.
b | R ∪ S | Natural join keeps only matching tuples, not unmatched tuples from either table.
*c | R ∩ S | Correct! Matching on every attribute keeps exactly the tuples present in both R and S, with schema (A, B).
d | R − S | Set difference removes matching tuples rather than keeping them.
explain: Since all [[Attribute]]s {A, B} are common, R ⋈ S requires R.A = S.A AND R.B = S.B and collapses duplicates into schema (A, B).
- Assuming no [[NULL]] values (since NULL ≠ NULL in joins), a tuple survives iff it belongs to both R and S — exactly R ∩ S.
trap: If either relation contains [[NULL]] values, R ⋈ S excludes NULL-containing rows (NULL does not match NULL), whereas SQL INTERSECT treats two NULLs as equal.
```

### Q15 · HW Part (a) — `R1 ∩ R2` (Intersection)
```schema
name: R1
cols: ID | A | B
0 | A0 | B0
1 | A1 | B1
2 | A2 | B3
```
```schema
name: R2
cols: ID | B | D | E
0 | B0 | D0 | E0
2 | B99 | D2 | E2
3 | B3 | D3 | E3
```
```quiz
q: Given R1 and R2 above, what is R1 ∩ R2 (intersection)?
*a | Invalid / Undefined (not union-compatible) | Correct! R1 has degree 3 (ID, A, B) while R2 has degree 4 (ID, B, D, E).
b | {(0, A0, B0)} | You cannot intersect relations with different numbers of attributes.
c | {(0, B0)} | Intersection does not automatically project onto common columns.
d | {(0, A0, B0, D0, E0)} | That is R1 ⋈ R2 (natural join), not intersection.
explain: Set operations (∪, ∩, −) require union compatibility: identical [[Degree]] and compatible [[Domain]]s (plus matching attribute names in strict named RA).
- R1 has 3 attributes (ID, A, B); R2 has 4 attributes (ID, B, D, E). Since 3 ≠ 4, R1 ∩ R2 is invalid.
trap: Never confuse ∩ (intersection, requires identical degree/types) with ⋈ (natural join, combines different schemas).
```

### Q16 · HW Part (b) — `R1 × R2` (Cartesian Product)
```quiz
q: Using R1(ID, A, B) and R2(ID, B, D, E) from Q15 (3 rows each), what are the schema degree and tuple count of R1 × R2?
a | Degree 5, 1 tuple | That is R1 ⋈ R2 (natural join), not Cartesian product.
b | Degree 7, 3 tuples | Cartesian product multiplies row counts (3 × 3), rather than keeping 3 rows.
*c | Degree 7, 9 tuples | Correct! Schema (R1.ID, A, R1.B, R2.ID, R2.B, D, E) with 3 × 3 = 9 pairs.
d | Degree 5, 9 tuples | Cartesian product does NOT merge overlapping columns ID and B.
explain: Degree = 3 + 4 = 7: (R1.ID, A, R1.B, R2.ID, R2.B, D, E). Cardinality = 3 × 3 = 9 tuples:
- (0,A0,B0, 0,B0,D0,E0), (0,A0,B0, 2,B99,D2,E2), (0,A0,B0, 3,B3,D3,E3)
- (1,A1,B1, 0,B0,D0,E0), (1,A1,B1, 2,B99,D2,E2), (1,A1,B1, 3,B3,D3,E3)
- (2,A2,B3, 0,B0,D0,E0), (2,A2,B3, 2,B99,D2,E2), (2,A2,B3, 3,B3,D3,E3).
trap: Remember to qualify overlapping attribute names (R1.ID vs. R2.ID and R1.B vs. R2.B).
```

### Q17 · HW Part (c) — `R1 ⋈ R2` (Natural Join)
```quiz
q: Using R1(ID, A, B) and R2(ID, B, D, E) from Q15, what is the result of R1 ⋈ R2 (natural join)?
a | {(0, A0, B0, D0, E0), (2, A2, B3, D2, E2)} | Check BOTH common attributes: row ID=2 has B3 in R1 and B99 in R2!
*b | {(0, A0, B0, D0, E0)} with schema (ID, A, B, D, E) | Correct! Only ID=0 matches on both ID and B (0=0 and B0=B0).
c | {(0, A0, B0, D0, E0), (2, A2, B3, D3, E3)} | Row (3, B3, D3, E3) has ID=3 ≠ 2, so it fails R1.ID = R2.ID.
d | ∅ (empty relation) | Row ID=0 satisfies both R1.ID = R2.ID and R1.B = R2.B.
explain: R1 and R2 share two common attributes: ID and B. Natural join checks R1.ID = R2.ID AND R1.B = R2.B.
- (0, A0, B0) and (0, B0, D0, E0): ID matches (0 = 0) and B matches (B0 = B0) → MATCH!
- (1, A1, B1): no ID=1 in R2 → no match.
- (2, A2, B3) and (2, B99, D2, E2): ID matches (2 = 2), BUT B3 ≠ B99 → FAIL!
- Final output: schema (ID, A, B, D, E), single row (0, A0, B0, D0, E0).
trap: Classic trap — students join only on ID and wrongly include ID=2. Always inspect every overlapping column name!
```

### Q18 · HW Part (d) — `R1 ⟕ R2` on `R1.ID = R2.ID` (Left Outer Join)
```quiz
q: Using R1(ID, A, B) and R2(ID, B, D, E) from Q15, what is the result of R1 ⟕ R2 on R1.ID = R2.ID (left outer join)?
a | 2 rows: (0,A0,B0,0,B0,D0,E0) and (2,A2,B3,2,B99,D2,E2) | That is the inner theta join; it drops dangling tuple (1, A1, B1) from R1.
b | 3 rows: (0,A0,B0,0,B0,D0,E0), (1,A1,B1,NULL,NULL,NULL,NULL), (2,A2,B3,NULL,NULL,NULL,NULL) | The explicit condition is ONLY R1.ID = R2.ID (ignoring B), so ID=2 DOES match!
*c | 3 rows: (0,A0,B0,0,B0,D0,E0), (1,A1,B1,NULL,NULL,NULL,NULL), (2,A2,B3,2,B99,D2,E2) | Correct! Degree 7 (both ID and B kept); ID=0 and ID=2 match, dangling ID=1 is NULL-padded.
d | 4 rows: also adding (NULL,NULL,NULL,3,B3,D3,E3) | That would be a FULL outer join, not a LEFT outer join.
explain: The join predicate is explicitly R1.ID = R2.ID only (not B equality):
- R1 row (0, A0, B0) matches R2 row (0, B0, D0, E0) → (0, A0, B0, 0, B0, D0, E0).
- R1 row (1, A1, B1) has no ID=1 in R2 (dangling) → (1, A1, B1, NULL, NULL, NULL, NULL).
- R1 row (2, A2, B3) matches R2 row (2, B99, D2, E2) → (2, A2, B3, 2, B99, D2, E2).
- Schema: (R1.ID, A, R1.B, R2.ID, R2.B, D, E) — degree 7, 3 rows.
trap: Contrast Q17 (natural join enforces both ID and B) with Q18 (explicit ON condition enforces only ID and keeps both columns).
```

### Q19 · Question 4 (3 pts) — `A RIGHT OUTER JOIN B`
```quiz
q: If we have two relations, A and B, A RIGHT OUTER JOIN B ON A.id = B.id returns:
a | All rows in A and matching rows in B, where there is no match in B null values will appear | That describes A LEFT OUTER JOIN B.
*b | All rows in B and matching rows in A, where there is no match in A, null values will appear | Correct! Right outer join preserves every row of the right table B and pads missing A columns with NULL.
c | All rows in both tables, where there is no match in a relation null values will appear | That describes A FULL OUTER JOIN B.
d | None of these | Option b is the exact definition of RIGHT OUTER JOIN.
e | Only matching rows in A and B | That describes an INNER JOIN.
explain: In A ⟖_{A.id = B.id} B, B is the right (preserved) table:
- Every matching pair (a, b) with a.id = b.id is included.
- Every unmatched (dangling) row b ∈ B is included with [[NULL]] filling all attributes from A.
- Unmatched rows from A are discarded (unlike LEFT or FULL outer join).
trap: Notice the original quiz screenshot showed a light-blue highlight band on option a and grey shading on option b — ignore visual UI artifacts and verify mathematically: RIGHT preserves B (option b).
```

### Q20 · Exercise 2(a) — SQL for `σ_{A=10}(T2)`
```schema
name: T1
cols: P | R | C
10 | a | 5
15 | b | 8
25 | a | 6
15 | b | 5
10 | b | 6
```
```schema
name: T2
cols: A | B | C
10 | b | 6
25 | c | 3
10 | b | 5
25 | c | 6
```
```quiz
q: (4 pts) Write down the SQL query corresponding to σ_{A=10}(T2).
*a | SELECT * FROM T2 WHERE A = 10; | Correct! Selection σ maps directly to SQL WHERE, returning 2 rows: (10, b, 6) and (10, b, 5).
b | SELECT A FROM T2 WHERE A = 10; | Selection σ keeps ALL columns of T2, not just A.
c | SELECT DISTINCT A, B FROM T2 WHERE A = 10; | That also applies a projection π_{A,B}, which is not in the expression.
d | SELECT * FROM T2 HAVING A = 10; | HAVING filters groups after GROUP BY, not individual rows here.
explain: Selection σ_{A=10}(T2) filters rows horizontally while retaining all 3 columns (A, B, C).
- Output rows: (10, b, 6) and (10, b, 5).
trap: Never drop columns when translating σ — use SELECT * (or list all columns).
```

### Q21 · Exercise 2(b) — SQL for `π_{A,B}(T2)`
```quiz
q: (3 pts) Write down the SQL query corresponding to π_{A,B}(T2) (using T2 from Q20).
a | SELECT A, B FROM T2; | Missing DISTINCT! Plain SQL SELECT keeps duplicate rows (4 rows instead of 2).
*b | SELECT DISTINCT A, B FROM T2; | Correct! Relational algebra is set-based, so π eliminates duplicates and outputs {(10, b), (25, c)}.
c | SELECT * FROM T2 WHERE A IS NOT NULL AND B IS NOT NULL; | That filters NULLs rather than projecting columns A and B.
d | SELECT DISTINCT * FROM T2; | That includes column C, keeping all 4 rows distinct.
explain: T2 has rows (10, b, 6), (25, c, 3), (10, b, 5), (25, c, 6). Projecting (A, B) produces duplicates (10, b) twice and (25, c) twice.
- In set-based RA, π_{A,B}(T2) = {(10, b), (25, c)} (2 rows).
- SQL uses bag semantics by default, so DISTINCT is mandatory.
trap: Forgetting DISTINCT in RA-to-SQL projection questions is one of the most common mark deductions.
```

### Q22 · Exercise 2(c) — SQL for `T1 equijoin (T1.C = T2.C) T2`
```quiz
q: (4 pts) Write down the SQL query corresponding to T1 equijoin (T1.C = T2.C) T2 (using T1, T2 from Q20).
*a | SELECT * FROM T1 JOIN T2 ON T1.C = T2.C; | Correct! Equijoin keeps both T1.C and T2.C (degree 6, 6 matching rows).
b | SELECT * FROM T1 NATURAL JOIN T2; | Natural join collapses the two C columns into one (degree 5).
c | SELECT * FROM T1 LEFT OUTER JOIN T2 ON T1.C = T2.C; | Left outer join also adds unmatched T1 row (15, b, 8) with NULLs (7 rows).
d | SELECT * FROM T1 CROSS JOIN T2; | Cross join drops the condition T1.C = T2.C and produces 20 rows.
explain: Match T1.C = T2.C across all 5 × 4 pairs (degree 6: P, R, T1.C, A, B, T2.C):
- T1(10,a,5) matches T2(10,b,5) → (10,a,5,10,b,5).
- T1(15,b,8) matches none → dropped.
- T1(25,a,6) matches T2(10,b,6) and T2(25,c,6) → 2 rows.
- T1(15,b,5) matches T2(10,b,5) → (15,b,5,10,b,5).
- T1(10,b,6) matches T2(10,b,6) and T2(25,c,6) → 2 rows. Total = 6 rows.
- Equivalent classic SQL: SELECT * FROM T1, T2 WHERE T1.C = T2.C;
trap: Equijoin keeps BOTH joined columns (T1.C and T2.C); do not replace it with NATURAL JOIN.
```

### Q23 · Exercise 2(d) — SQL for `T1 natural-join T2`
```quiz
q: (4 pts) Write down the SQL query corresponding to T1 natural-join T2 [Note: the natural join is done on the common attribute(s).] (using T1, T2 from Q20).
a | SELECT * FROM T1 JOIN T2 ON T1.C = T2.C; | That keeps both T1.C and T2.C (degree 6) instead of collapsing C.
*b | SELECT * FROM T1 NATURAL JOIN T2; | Correct! Joins on the sole common column C and keeps C once (degree 5, 6 rows).
c | SELECT * FROM T1 FULL OUTER JOIN T2 ON T1.C = T2.C; | Full outer join preserves dangling tuples from both T1 (C=8) and T2 (C=3).
d | SELECT P, R, A, B FROM T1 JOIN T2 ON T1.C = T2.C; | That drops column C completely instead of keeping it once.
explain: T1(P, R, C) and T2(A, B, C) share only column C. NATURAL JOIN matches T1.C = T2.C and outputs schema (C, P, R, A, B) (or (P, R, C, A, B) depending on convention), 6 matching rows.
- Explicit equivalent: SELECT T1.P, T1.R, T1.C, T2.A, T2.B FROM T1 JOIN T2 ON T1.C = T2.C;
trap: Unlike equijoin (degree 6), natural join has degree 5.
```

### Q24 · Exercise 2(e) — SQL for `T1 left-outer-join (T1.C = T2.C) T2`
```quiz
q: (4 pts) Write down the SQL query corresponding to T1 left-outer-join (T1.C = T2.C) T2 (using T1, T2 from Q20).
a | SELECT * FROM T1 RIGHT OUTER JOIN T2 ON T1.C = T2.C; | Right outer join preserves dangling T2 row (25, c, 3), dropping T1 row (15, b, 8).
b | SELECT * FROM T1 JOIN T2 ON T1.C = T2.C; | Inner join drops dangling T1 row (15, b, 8).
*c | SELECT * FROM T1 LEFT OUTER JOIN T2 ON T1.C = T2.C; | Correct! Yields the 6 matching rows plus (15, b, 8, NULL, NULL, NULL) — 7 rows, degree 6.
d | SELECT * FROM T1 NATURAL LEFT OUTER JOIN T2; | That collapses C into one column (degree 5) rather than keeping both T1.C and T2.C.
explain: All 6 matching rows from Exercise 2(c) appear, plus the single dangling row from T1:
- T1 row (15, b, 8) has no C = 8 in T2 → (15, b, 8, NULL, NULL, NULL).
- Total: 7 rows, degree 6.
trap: T2's dangling row (25, c, 3) is NOT included in a LEFT outer join.
```

### Q25 · Exercise 2(f) — SQL for `T1 X T2` (Cartesian Product)
```quiz
q: (3 pts) Write down the SQL query corresponding to T1 X T2 (T1 Cartesian product T2) (using T1, T2 from Q20).
a | SELECT * FROM T1 NATURAL JOIN T2; | T1 and T2 share column C, so NATURAL JOIN filters to 6 rows instead of 20.
*b | SELECT * FROM T1 CROSS JOIN T2; | Correct! Equivalently SELECT * FROM T1, T2; — returns all 5 × 4 = 20 rows, degree 6.
c | SELECT * FROM T1 JOIN T2 ON T1.C = T2.C; | Adds a join filter, yielding 6 rows instead of 20.
d | SELECT * FROM T1 UNION SELECT * FROM T2; | UNION stacks rows vertically (degree 3), not horizontally (degree 6).
explain: Cross product pairs every one of the 5 rows in T1 with every one of the 4 rows in T2:
- Schema: (P, R, T1.C, A, B, T2.C) — degree 6.
- Cardinality: 5 × 4 = 20 rows.
trap: Do not use NATURAL JOIN here because T1 and T2 share attribute C.
```

### Q26 · Exercise 2(g) — SQL for `T1 intersection T2`
```quiz
q: (3 pts) Write down the SQL query corresponding to T1 intersection T2 (using T1(P,R,C) and T2(A,B,C) from Q20).
*a | SELECT * FROM T1 INTERSECT SELECT * FROM T2; | Correct positionally (SQL matches column positions & types, returning {(10, b, 6)} with T1's headers); invalid in strict named RA.
b | SELECT * FROM T1 NATURAL JOIN T2; | Natural join joins only on C and yields 6 rows of degree 5, not intersection.
c | SELECT * FROM T1 UNION SELECT * FROM T2; | UNION returns rows from either table rather than only common rows.
d | SELECT * FROM T1 EXCEPT SELECT * FROM T2; | EXCEPT computes set difference T1 − T2, not intersection.
explain: Inspect T1(P, R, C) and T2(A, B, C):
- Under SQL / positional RA: both have degree 3 and positional domains (int, char, int), so SELECT * FROM T1 INTERSECT SELECT * FROM T2; is valid and yields {(10, b, 6)}.
- Under strict named RA: column names differ (P, R vs. A, B), so T1 ∩ T2 is invalid unless columns are renamed first (e.g., ρ_{A→P, B→R}(T2)).
trap: Always state both conventions (strict named RA vs. positional SQL INTERSECT) if an exam question omits which model it uses.
```

## 4. Table-Result, Exercise B, Join MCQs & Multi-Table Problems

### Q27 · Exercise 3(a) — `σ_{P=10}(T1)`
```schema
name: T1
cols: P | R | C
10 | a | 5
15 | b | 8
25 | a | 6
15 | b | 5
10 | b | 6
```
```schema
name: T2
cols: A | B | C
10 | b | 6
25 | c | 3
10 | b | 5
25 | c | 6
```
```schema
name: T3
cols: A | B | C
10 | b | 6
30 | c | 3
25 | c | 6
```
```quiz
q: Using T1, T2, T3 above, what is the resulting table for σ_{P=10}(T1)?
a | Schema (P, R, C): {(10, a, 5)} | Missed the fifth row (10, b, 6), which also has P = 10.
*b | Schema (P, R, C): {(10, a, 5), (10, b, 6)} | Correct! Both row 1 and row 5 satisfy P = 10, keeping all 3 columns.
c | Schema (R, C): {(a, 5), (b, 6)} | Selection σ never drops the condition column P.
d | Schema (P, R, C): {(10, b, 6), (10, b, 5)} | Those are the rows of T2 with A = 10, not T1 with P = 10.
explain: Scan all 5 rows of T1 for P = 10:
- (10, a, 5) ✓; (15, b, 8) ✗; (25, a, 6) ✗; (15, b, 5) ✗; (10, b, 6) ✓.
- Result table schema (P, R, C): (10, a, 5) and (10, b, 6).
trap: Double-check the last row of T1 — easy to stop early after row 1.
```

### Q28 · Exercise 3(b) — `σ_{A=10 and C > 5}(T2)`
```quiz
q: Using T2 from Q27, what is the resulting table for σ_{A=10 and C > 5}(T2)?
*a | Schema (A, B, C): {(10, b, 6)} | Correct! Only row 1 has both A = 10 and C > 5.
b | Schema (A, B, C): {(10, b, 6), (10, b, 5)} | Row (10, b, 5) fails C > 5 because 5 is NOT strictly greater than 5.
c | Schema (A, B, C): {(10, b, 6), (25, c, 6)} | Row (25, c, 6) fails A = 10.
d | Schema (A, B, C): ∅ (empty table) | Row (10, b, 6) satisfies 10 = 10 and 6 > 5.
explain: Check both conjuncts on each row of T2:
- (10, b, 6): A=10 ✓, C=6 > 5 ✓ → KEEP.
- (25, c, 3): A=25 ✗ → drop.
- (10, b, 5): A=10 ✓, C=5 > 5 ✗ (strict inequality!) → drop.
- (25, c, 6): A=25 ✗ → drop.
trap: Watch strict `>` vs. `≥` — row (10, b, 5) sits right on the boundary!
```

### Q29 · Exercise 3(c) — `π_R(T1)`
```quiz
q: Using T1 from Q27, what is the resulting table for π_R(T1)?
a | Schema (R): {a, b, a, b, b} (5 rows) | Relational algebra projection removes duplicates (set semantics).
*b | Schema (R): {a, b} (2 rows) | Correct! Only two distinct values exist in column R of T1.
c | Schema (R): {a, b, c} (3 rows) | Value c appears in T2 and T3, not in T1.R.
d | Schema (P, R): {(10,a),(15,b),(25,a),(10,b)} | Projection keeps only column R, not P.
explain: Column R of T1 contains (a, b, a, b, b). Under set semantics, π_R(T1) deduplicates to schema (R) with 2 rows: (a) and (b).
trap: Always include the column header R and eliminate duplicate tuples.
```

### Q30 · Exercise 3(d) — `π_{A,B}(T2)`
```quiz
q: Using T2 from Q27, what is the resulting table for π_{A,B}(T2)?
a | Schema (A, B): {(10, b), (25, c), (10, b), (25, c)} (4 rows) | RA is set-based, so duplicate pairs collapse.
*b | Schema (A, B): {(10, b), (25, c)} (2 rows) | Correct! Each pair appears twice in T2 and deduplicates to 2 rows.
c | Schema (A, B): {(10, b), (30, c), (25, c)} (3 rows) | Row (30, c) belongs to T3, not T2.
d | Schema (A, B, C): all 4 rows of T2 | Column C is projected out.
explain: Extract (A, B) from T2's 4 rows: (10, b), (25, c), (10, b), (25, c). Deduplicating leaves schema (A, B) with 2 rows: (10, b) and (25, c).
trap: Keep track of which table is queried (T2 has no 30; T3 has 30).
```

### Q31 · Exercise 3(e) — `T1 X T3` (Cartesian Product)
```quiz
q: Using T1 (5 rows) and T3 (3 rows) from Q27, what are the schema degree and tuple count of T1 × T3?
a | Degree 3, 15 tuples | Cartesian product concatenates columns (3 + 3 = 6), not overlaps them.
b | Degree 5, 15 tuples | Cartesian product does NOT merge common column C.
*c | Degree 6, 15 tuples | Correct! Schema (P, R, T1.C, A, B, T3.C) with 5 × 3 = 15 tuples.
d | Degree 6, 8 tuples | Multiply row counts (5 × 3 = 15), do not add (5 + 3 = 8).
explain: Full list of all 15 rows with schema (P, R, T1.C, A, B, T3.C):
- With (10,a,5): (10,a,5,10,b,6), (10,a,5,30,c,3), (10,a,5,25,c,6).
- With (15,b,8): (15,b,8,10,b,6), (15,b,8,30,c,3), (15,b,8,25,c,6).
- With (25,a,6): (25,a,6,10,b,6), (25,a,6,30,c,3), (25,a,6,25,c,6).
- With (15,b,5): (15,b,5,10,b,6), (15,b,5,30,c,3), (15,b,5,25,c,6).
- With (10,b,6): (10,b,6,10,b,6), (10,b,6,30,c,3), (10,b,6,25,c,6).
trap: Notice T1 × T3 multiplies 5 × 3 = 15 (not T1 × T2 which has 20 rows).
```

### Q32 · Exercise B(j) — `Π_{P,B}(σ_{R<6}(r))`
```schema
name: r
cols: P | B | R
10 | a | 5
15 | b | 8
25 | a | 6
```
```schema
name: s
cols: B | A | C
b | 10 | 6
c | 25 | 3
b | 10 | 5
```
```quiz
q: Using relations r(P, B, R) and s(B, A, C) above, what is Π_{P,B}(σ_{R<6}(r))?
*a | Schema (P, B): {(10, a)} | Correct! Only (10, a, 5) satisfies R < 6; projecting (P, B) gives (10, a).
b | Schema (P, B): {(10, a), (25, a)} | Row (25, a, 6) has R = 6, which fails the strict check R < 6.
c | Schema (P, B, R): {(10, a, 5)} | Outer Π_{P,B} drops column R.
d | ∅ (makes no sense) | Column R is an integer attribute of r, so the expression is completely valid.
explain: First filter σ_{R<6}(r): (10, a, 5) passes (5 < 6); (15, b, 8) fails; (25, a, 6) fails (6 < 6 is false).
- Then project Π_{P,B}: schema (P, B), single row (10, a).
trap: Do not confuse strict `<` with `≤` on row (25, a, 6).
```

### Q33 · Exercise B(k) — `r × s`
```quiz
q: Using r(P, B, R) and s(B, A, C) from Q32, what is r × s?
a | Degree 5, 9 tuples | Cartesian product keeps both r.B and s.B (degree 3 + 3 = 6).
*b | Degree 6, 9 tuples — schema (P, r.B, R, s.B, A, C) | Correct! Pairs all 3 rows of r with all 3 rows of s.
c | Degree 5, 2 tuples | That is r ⋈ s (natural join), not r × s.
d | Degree 6, 6 tuples | Multiply (3 × 3 = 9), never add (3 + 3 = 6).
explain: All 9 tuples of r × s under schema (P, r.B, R, s.B, A, C):
- (10,a,5,b,10,6), (10,a,5,c,25,3), (10,a,5,b,10,5)
- (15,b,8,b,10,6), (15,b,8,c,25,3), (15,b,8,b,10,5)
- (25,a,6,b,10,6), (25,a,6,c,25,3), (25,a,6,b,10,5).
trap: Both relations have attribute B, so disambiguate them as r.B and s.B in the header.
```

### Q34 · Exercise B(l) — `r ⋈ s` (Natural Join)
```quiz
q: Using r(P, B, R) and s(B, A, C) from Q32, what is r ⋈ s?
a | {(15, b, 8, b, 10, 6), (15, b, 8, b, 10, 5)} (degree 6) | Natural join removes the duplicate common column B (degree 5).
*b | Schema (P, B, R, A, C): {(15, b, 8, 10, 6), (15, b, 8, 10, 5)} | Correct! Only common attribute is B; only value 'b' appears in both tables, producing 2 rows.
c | Empty table with schema (P, B, R, A, C) | r row (15, b, 8) matches both 'b' rows in s.
d | {(10, a, 5, 10, 5), (25, a, 6, 25, 3)} | That matches r.P = s.A and s.C ≤ r.R, not natural join on B.
explain: The only attribute name common to r(P, B, R) and s(B, A, C) is B (note: R is an attribute name in r, distinct from relation name r).
- Check B values: r has {'a', 'b'}, s has {'b', 'c'} → overlap is {'b'}.
- r(15, b, 8) joins with s(b, 10, 6) and s(b, 10, 5) → (15, b, 8, 10, 6) and (15, b, 8, 10, 5).
trap: Attribute names are case-sensitive/distinct: B is the sole shared attribute here, NOT P/A or R/C.
```

### Q35 · Exercise B(m) — `r ⋈_{r.R < s.C} s`
```quiz
q: Using r(P, B, R) and s(B, A, C) from Q32, what is r ⋈_{r.R < s.C} s?
a | Schema (P, r.B, R, s.B, A, C): {(10, a, 5, b, 10, 6), (10, a, 5, b, 10, 5)} | For (10,a,5) and (b,10,5), 5 < 5 is FALSE.
*b | Schema (P, r.B, R, s.B, A, C): {(10, a, 5, b, 10, 6)} | Correct! Only 5 < 6 holds across all 9 pairs of r × s.
c | Schema (P, B, R, A, C): {(10, a, 5, 10, 6)} | Theta join does NOT collapse duplicate column B (degree stays 6).
d | Empty table with schema (P, r.B, R, s.B, A, C) | r.R = 5 < s.C = 6 succeeds for row (10,a,5) × (b,10,6).
explain: Compare r.R against s.C ∈ {6, 3, 5}:
- r.R = 5 (10,a,5): 5 < 6 ✓ (b,10,6); 5 < 3 ✗; 5 < 5 ✗.
- r.R = 8 (15,b,8): 8 is not less than 6, 3, or 5.
- r.R = 6 (25,a,6): 6 is not less than 6, 3, or 5.
- Single surviving tuple (degree 6): (10, a, 5, b, 10, 6).
trap: Theta join never merges column B even though both tables have a column named B.
```

### Q36 · Exercise B(n) — `r ⋈_{r.P = s.A AND s.C ≤ r.R} s`
```quiz
q: Using r(P, B, R) and s(B, A, C) from Q32, what is r ⋈_{r.P = s.A AND s.C ≤ r.R} s?
a | {(10, a, 5, b, 10, 6), (10, a, 5, b, 10, 5), (25, a, 6, c, 25, 3)} | First pair fails s.C ≤ r.R because 6 ≤ 5 is false!
*b | Schema (P, r.B, R, s.B, A, C): {(10, a, 5, b, 10, 5), (25, a, 6, c, 25, 3)} | Correct! Both conjuncts hold for these two pairs only.
c | {(10, a, 5, b, 10, 5)} | Missed (25, a, 6) paired with (c, 25, 3): 25 = 25 and 3 ≤ 6.
d | Empty table | Both rows satisfy equality on P = A and inequality C ≤ R.
explain: Check r.P = s.A first, then filter s.C ≤ r.R:
- (10,a,5) with (b,10,6): P=A=10 ✓, C=6 ≤ R=5 ✗ → drop.
- (10,a,5) with (b,10,5): P=A=10 ✓, C=5 ≤ R=5 ✓ → KEEP.
- (15,b,8): no s row has A = 15 → drop.
- (25,a,6) with (c,25,3): P=A=25 ✓, C=3 ≤ R=6 ✓ → KEEP.
- Output degree 6, 2 rows.
trap: Remember ≤ includes equality (5 ≤ 5 is TRUE), unlike `<` in part (m).
```

### Q37 · Exercise B(o) — `Π_{B,R}(r) ÷ (Π_R σ_{R<8}(r))`
```quiz
q: Using r(P, B, R) from Q32, what is Π_{B,R}(r) ÷ (Π_R σ_{R<8}(r))?
a | Schema (B): {a, b} | Value b is paired only with R = 8, missing both 5 and 6.
*b | Schema (B): {a} | Correct! Dividend {(a,5), (a,6), (b,8)} divided by divisor {5, 6} yields {a}.
c | Schema (R): {5, 6} | Divisor attribute R disappears in division, leaving Q(B).
d | ∅ (makes no sense) | Divisor schema {R} is a proper subset of dividend schema {B, R}, so division is valid!
explain: Compute dividend and divisor separately:
- Dividend Π_{B,R}(r) = {(a, 5), (b, 8), (a, 6)} with schema (B, R).
- σ_{R<8}(r) = {(10, a, 5), (25, a, 6)} → Divisor Π_R(σ_{R<8}(r)) = {(5), (6)} with schema (R).
- Using Maier's method: A₁ (paired with 5) = {a}; A₂ (paired with 6) = {a}.
- A₁ ∩ A₂ = {a}, schema (B).
trap: Notice extra value R = 8 in the dividend does not affect division — only values in the divisor {5, 6} must be matched.
```

### Q38 · Exercise B(p) — `r ÷ s`
```quiz
q: Using r(P, B, R) and s(B, A, C) from Q32, what is r ÷ s?
*a | ∅ (makes no sense / undefined) | Correct! Attributes A and C of s are NOT in r, so S ⊄ R.
b | Empty table with schema (P, R) | You cannot even draw a result schema because the operation itself is invalid.
c | {(15, 8)} | That confuses division with natural join projected onto (P, R).
d | {(10, a), (25, a)} | Division requires every attribute of s to be a proper subset of r's attributes.
explain: Division r(R) ÷ s(S) requires S ⊂ R (every attribute of the divisor must exist in the dividend).
- Here schema(r) = {P, B, R} and schema(s) = {B, A, C}. Since A, C ∉ {P, B, R}, S ⊄ R.
- Per the prompt instruction ("Give ∅ as your answer if you think the operation makes no sense"), answer is ∅ (invalid).
trap: Distinguish "invalid operation (give ∅, no schema)" from "valid operation returning 0 tuples (draw schema)".
```

### Q39 · Exercise B(q) — `r − s`
```quiz
q: Using r(P, B, R) and s(B, A, C) from Q32, what is r − s?
a | {(10, a, 5), (15, b, 8), (25, a, 6)} | Even positionally, column domains conflict!
b | Empty table with schema (P, B, R) | Set difference is not defined on incompatible schemas.
*c | ∅ (makes no sense / invalid) | Correct! Neither attribute names nor positional column domains (int, char, int vs. char, int, int) match.
d | {(15, b, 8)} | That does not evaluate r − s.
explain: Check union compatibility for r(P, B, R) and s(B, A, C):
- Column 1: P is integer (10, 15, 25), B is character (b, c, b) → INCOMPATIBLE.
- Column 2: B is character, A is integer → INCOMPATIBLE.
- Neither named nor positional compatibility holds, so r − s makes no sense (answer: ∅).
trap: Equal degree (3 = 3) alone is NOT enough for union compatibility — column types must align too!
```

### Q40 · Exercise B(r) — `Π_{P,R}(r) ∩ Π_{A,C}(s)`
```quiz
q: Using r(P, B, R) and s(B, A, C) from Q32, what is Π_{P,R}(r) ∩ Π_{A,C}(s)?
*a | Positional RA/SQL: {(10, 5)} with schema (P, R); strict named RA: ∅ (invalid) | Correct! Both are (int, int) pairs sharing (10, 5), though attribute names differ (P,R vs. A,C).
b | Positional RA/SQL: {(10, 5), (25, 3)} | (25, 3) is NOT in Π_{P,R}(r) (r has (25, 6), not (25, 3)).
c | Positional RA/SQL: {(10, 5), (10, 6)} | (10, 6) is NOT in Π_{P,R}(r) (r has (10, 5), not (10, 6)).
d | Positional RA/SQL: empty table (0 rows) | Both relations contain the pair (10, 5).
explain: Evaluate both projections first:
- Π_{P,R}(r) = {(10, 5), (15, 8), (25, 6)} — domains (int, int).
- Π_{A,C}(s) = {(10, 6), (25, 3), (10, 5)} — domains (int, int).
- Under positional / SQL compatibility: domains match (int, int), intersection = {(10, 5)} (headers taken from left operand: P, R).
- Under strict named RA (attribute names must match): P ≠ A and R ≠ C, so invalid (∅) unless renamed via ρ_{A→P, C→R}.
trap: Notice the sharp contrast between part (q) (fails even positional types!) and part (r) (passes positional types, fails only strict names).
```

### Q41 · 3-Way Natural Join Associativity — `P`, `<`, `Q`
```schema
name: P
cols: Name1 | Age1
A | 50
B | 55
C | 60
```
```schema
name: <
cols: Age1 | Age2
50 | 55
50 | 60
55 | 60
```
```schema
name: Q
cols: Age2 | Name2
50 | E
55 | F
55 | G
```
```quiz
q: Using relations P(Name1, Age1), <(Age1, Age2), and Q(Age2, Name2) above, what are the tuple counts of P ⋈ Q, P ⋈ <, < ⋈ Q, and P ⋈ < ⋈ Q?
a | 0, 3, 2, 0 | P and Q share no common attributes, so P ⋈ Q is P × Q (9 rows), not 0!
*b | 9, 3, 2, 2 | Correct! P ⋈ Q has 9 rows (cross product); P ⋈ < has 3; < ⋈ Q has 2; P ⋈ < ⋈ Q has 2 rows: (A,50,55,F) and (A,50,55,G).
c | 9, 2, 3, 2 | P ⋈ < has 3 rows ((A,50,55), (A,50,60), (B,55,60)) and < ⋈ Q has 2 rows ((50,55,F), (50,55,G)).
d | 3, 3, 2, 3 | Only Age1=50, Age2=55 survives through all three tables, paired with F and G (2 rows).
explain: Verify every intermediate join (note "<" is simply a relation name!):
- P ⋈ Q: disjoint schemas → P × Q = 3 × 3 = 9 rows.
- P ⋈ <: join on Age1 → (A, 50, 55), (A, 50, 60), (B, 55, 60) (3 rows).
- < ⋈ Q: join on Age2 → (50, 55, F), (50, 55, G) (2 rows).
- (P ⋈ <) ⋈ Q = P ⋈ (< ⋈ Q): (A, 50, 55, F) and (A, 50, 55, G) (2 rows).
trap: Natural join is associative, so joining through `<` avoids computing the 9-row cross product P ⋈ Q first.
```

### Q42 · MCQ — True Statements Regarding Joins
```quiz
q: Which of the following is true regarding joins?
a | A theta join allows the use of various comparators, such as =, >, and ≥ in the predicate | True statement, yet options B, C, and D are also true — pick E!
b | An equijoin only allows the use of the comparator = in the predicate | True statement, yet options A, C, and D are also true — pick E!
c | A natural join is an equijoin where one occurrence of each common attribute is eliminated in the resulting relation | True statement, yet options A, B, and D are also true — pick E!
d | The result of a left outer join may have cells with a NULL value | True statement, yet options A, B, and C are also true — pick E!
*e | All of the above | Correct! Statements A, B, C, and D are all exact textbook definitions of join operators.
explain: Check every option individually:
- A: True — theta join (⋈_θ) accepts =, ≠, <, ≤, >, ≥.
- B: True — equijoin restricts θ exclusively to equality (=).
- C: True — natural join is an equijoin over all common attributes with duplicate common columns removed.
- D: True — notice "may have" (dangling tuples of the left table are padded with [[NULL]], though zero NULLs appear if every left row matches).
trap: Do not stop at option A on multi-statement MCQs — read all 5 options through E.
```

### Q43 · MCQ — Selection on Cross Product `σ_{(R.B = S.B) ∧ (A < D)}(R × S)`
```schema
name: R
cols: A | B | C
4 | 1 | 1
6 | 3 | 8
8 | 6 | 3
8 | 6 | 8
7 | 1 | 5
```
```schema
name: S
cols: B | C | D
1 | 5 | 6
3 | 7 | 8
5 | 8 | 9
```
```quiz
q: Let us consider the following two relations R(A, B, C) and S(B, C, D). Compute the following relational algebra: σ_{(R.B = S.B) ∧ (A < D)} (R × S). Which of the following tuples in the result? Assume each tuple has schema (A, R.B, R.C, S.B, S.C, D).
a | (8, 6, 3, 5, 8, 9) | Check R.B = S.B: 6 ≠ 5, so this tuple fails!
b | (4, 1, 1, 5, 8, 9) | Check R.B = S.B: 1 ≠ 5, so this tuple fails!
*c | (6, 3, 8, 3, 7, 8) | Correct! R.B = S.B (3 = 3) AND A < D (6 < 8) both hold.
d | (7, 1, 5, 1, 5, 6) | R.B = S.B holds (1 = 1), BUT A < D fails because 7 < 6 is FALSE!
explain: Test every candidate tuple directly against (R.B = S.B) ∧ (A < D) under schema (A, R.B, R.C, S.B, S.C, D):
- a: R.B = 6, S.B = 5 → 6 = 5 is FALSE.
- b: R.B = 1, S.B = 5 → 1 = 5 is FALSE.
- c: R.B = 3, S.B = 3 (TRUE) ∧ A = 6 < D = 8 (TRUE) → PASS! (Both (6,3,8) ∈ R and (3,7,8) ∈ S.)
- d: R.B = 1, S.B = 1 (TRUE) ∧ A = 7 < D = 6 (FALSE) → FAIL.
- Note: The only other tuple in the full result is (4, 1, 1, 1, 5, 6), which is not listed among options a–d.
trap: Verify BOTH conjuncts — option d is a classic partial-match distractor (satisfies R.B = S.B, fails A < D).
```

### Q44 · Exercise 1(a) (30 pts) — `Π_{CH}((R ⋈_{A=D} S) ⋈_{E>G} T)`
```schema
name: R
cols: A | B | C
a | 1 | p
c | 2 | q
b | 3 | r
```
```schema
name: S
cols: D | E
b | 3
a | 1
a | 3
```
```schema
name: T
cols: F | G | H
b | 3 | q
a | 2 | r
a | 1 | p
```
```quiz
q: Using R(ABC), S(DE), and T(FGH) above, evaluate Π_{CH}((R ⋈_{A=D} S) ⋈_{E>G} T).
a | CH: {(p, r), (r, r)} | Missed T's third row (a, 1, p), which also satisfies E = 3 > G = 1.
*b | CH: {(p, p), (p, r), (r, p), (r, r)} | Correct! 4 intermediate rows survive both joins, projecting to all 4 combinations of {p, r} × {p, r}.
c | CH: {(p, p), (p, r), (q, p), (r, r)} | R row (c, 2, q) has no matching D = c in S, so q never appears in C.
d | CH: {(p, q), (r, q)} | T row (b, 3, q) has G = 3, which fails E > G since max E in S is 3.
explain: Show every intermediate step:
- Step 1: R ⋈_{A=D} S (ABCDE) = {(a, 1, p, a, 1), (a, 1, p, a, 3), (b, 3, r, b, 3)} (3 rows).
- Step 2: Join with T on E > G:
- Step 2a: (a,1,p,a,1): E = 1 is not > any G ∈ {3, 2, 1} → dropped.
- Step 2b: (a,1,p,a,3): E = 3 > G = 2 (a,2,r) and G = 1 (a,1,p) → 2 rows.
- Step 2c: (b,3,r,b,3): E = 3 > G = 2 (a,2,r) and G = 1 (a,1,p) → 2 rows.
- Step 3: Project CH from those 4 rows → {(p, p), (p, r), (r, p), (r, r)}.
trap: Check strict `>` on E = 3 vs. G = 3 — row (b, 3, q) does NOT qualify.
```

### Q45 · Exercise 1(b) — `Π_{CH}((S ⋈_{G<E} T) ⋈_{D=A} R)`
```quiz
q: Using R(ABC), S(DE), and T(FGH) from Q44, evaluate Π_{CH}((S ⋈_{G<E} T) ⋈_{D=A} R) — and how does it relate to Exercise 1(a)?
a | Different from 1(a) because join order changed | Theta joins are associative and commutative (up to column order), and Π_{CH} aligns the output.
*b | Equivalent to 1(a): CH = {(p, p), (p, r), (r, p), (r, r)} | Correct! G < E is identical to E > G, and D = A is identical to A = D; join is commutative & associative.
c | CH: {(p, r), (r, r)} | Same 4 rows survive both joins, yielding all 4 pairs in {p, r} × {p, r}.
d | Invalid because C and H are not in S | After both joins, all 8 attributes ABCDEFGH are present, so Π_{CH} is valid.
explain: Equivalence proof (omitting duplicate computation):
- Condition G < E is logically identical to E > G, and D = A is identical to A = D.
- Since joins are commutative and associative, ((S ⋈_{G<E} T) ⋈_{D=A} R) contains the exact same tuples as ((R ⋈_{A=D} S) ⋈_{E>G} T) (just reordered columns).
- Verification: S ⋈_{G<E} T yields 4 rows (b,3,a,2,r), (b,3,a,1,p), (a,3,a,2,r), (a,3,a,1,p); joining with R on D = A gives 4 rows; projecting CH yields {(p,p), (p,r), (r,p), (r,r)}.
trap: Reordering joins changes column ordering internally, not set equivalence after a named projection Π_{CH}.
```

### Q46 · Exercise 1(c) — `Π_{CH}(σ_{A=D and E>G}(R × S × T))`
```quiz
q: Using R(ABC), S(DE), and T(FGH) from Q44, evaluate Π_{CH}(σ_{A=D and E>G}(R × S × T)).
a | Not equivalent to 1(a) because it uses × instead of ⋈ | By definition, r ⋈_θ s = σ_θ(r × s), so selection on the cross product gives the exact same result!
*b | Equivalent to 1(a) and 1(b): CH = {(p, p), (p, r), (r, p), (r, r)} | Correct! By definition of theta join, σ_{A=D ∧ E>G}(R × S × T) = (R ⋈_{A=D} S) ⋈_{E>G} T.
c | Has 27 output tuples | 27 is the size of R × S × T BEFORE applying σ_{A=D and E>G} and Π_{CH}.
d | CH: ∅ | Four of the 27 cross-product rows satisfy both A = D and E > G.
explain: By the fundamental equivalence r ⋈_θ s ≡ σ_θ(r × s) and pushing selections into joins:
- ∣R × S × T∣ = 3 × 3 × 3 = 27 intermediate tuples.
- Filtering by A = D ∧ E > G yields the exact same 4 tuples as 1(a) and 1(b).
- Projecting CH yields {(p, p), (p, r), (r, p), (r, r)}.
trap: Always recognize r ⋈_θ s = σ_θ(r × s) — this identity powers relational query optimization.
```

### Q47 · Exercise 1(d) — `(Π_{AB}(R − T)) ∪ (σ_{E>1} S)`
```quiz
q: Using R(ABC), S(DE), and T(FGH) from Q44 (assuming R, T and AB, DE are union-compatible, keeping left-hand-side attribute names), evaluate (Π_{AB}(R − T)) ∪ (σ_{E>1} S).
a | Schema (AB): {(a, 1), (a, 3), (b, 3), (c, 2)} | Row (a, 1, p) appears in both R and T, so R − T removes it!
*b | Schema (AB): {(a, 3), (b, 3), (c, 2)} | Correct! Π_{AB}(R − T) = {(c, 2), (b, 3)}, σ_{E>1}(S) = {(b, 3), (a, 3)}, union deduplicates (b, 3).
c | Schema (AB): {(b, 3), (c, 2), (b, 3), (a, 3)} (4 rows) | Relational algebra union is set-based, so duplicate (b, 3) collapses.
d | Schema (AB): {(b, 3)} | That is intersection (∩), not union (∪).
explain: Trace step by step with LHS attribute naming:
- Step 1: R − T (schema ABC): compare (a,1,p), (c,2,q), (b,3,r) against T = {(b,3,q), (a,2,r), (a,1,p)}. Only (a, 1, p) matches exactly → R − T = {(c, 2, q), (b, 3, r)}.
- Step 2: Π_{AB}(R − T) = {(c, 2), (b, 3)} (schema AB).
- Step 3: σ_{E>1}(S) = {(b, 3), (a, 3)} (drops (a, 1) since 1 is not > 1).
- Step 4: Union (keeping LHS schema AB) deduplicates (b, 3) → {(a, 3), (b, 3), (c, 2)} (3 rows).
trap: Notice (b, 3, r) in R does NOT match (b, 3, q) in T — set difference checks the ENTIRE tuple (all 3 columns), not just the first two.
```

### Q48 · Problem 1 — `π_a(σ_{b≥c}(R))`
```schema
name: R
cols: a | b | c
U101 | Daniel | Day-Lewis
U102 | Denzel | Washington
U103 | Margot | Robbie
U104 | Saoirse | Ronan
```
```schema
name: S
cols: a | d
U101 | 2.36
U103 | 3.52
U104 | 3.09
```
```schema
name: T
cols: e | f | g
0.00 | 3.00 | No
3.01 | 3.09 | Maybe
3.10 | 4.00 | Yes
```
```quiz
q: Using relations R, S, and T above, what is the result of π_a(σ_{b ≥ c}(R))?
a | Schema (a): {(U101), (U104)} | Compare 'Daniel' vs. 'Day-Lewis' character by character: 'D'='D', 'a'='a', 'n' < 'y' → FALSE!
*b | Schema (a): {(U104)} | Correct! Lexicographically, only 'Saoirse' ≥ 'Ronan' ('S' > 'R') holds.
c | Empty table with schema (a) | 'Saoirse' starts with 'S', which comes after 'R' in 'Ronan'.
d | Doesn't make sense | Strings support lexicographical comparison with ≥.
explain: Compare column b vs. column c lexicographically (alphabetical ASCII order):
- U101: 'Daniel' vs. 'Day-Lewis' → at index 2, 'n' < 'y' → FALSE.
- U102: 'Denzel' vs. 'Washington' → 'D' < 'W' → FALSE.
- U103: 'Margot' vs. 'Robbie' → 'M' < 'R' → FALSE.
- U104: 'Saoirse' vs. 'Ronan' → 'S' > 'R' → TRUE.
- Projecting a: schema (a), single row (U104).
trap: Comparing by string length instead of alphabetical order falsely picks Daniel or Denzel.
```

### Q49 · Problem 2 — `S × T`
```quiz
q: Using S(a, d) and T(e, f, g) from Q48, what are the schema and tuple count of S × T?
a | Schema (a, d, e, f, g), 6 tuples | Multiply (3 × 3 = 9), do not add (3 + 3 = 6).
*b | Schema (a, d, e, f, g), 9 tuples | Correct! Disjoint schemas concatenate to degree 5; 3 × 3 = 9 pairs.
c | Schema (a, d, g), 3 tuples | That filters by T.e ≤ S.d ≤ T.f and projects, not S × T.
d | Doesn't make sense | Cartesian product works on any two relations, including disjoint ones.
explain: S has 3 rows, degree 2; T has 3 rows, degree 3. Disjoint attribute names concatenate directly to (a, d, e, f, g) with 3 × 3 = 9 tuples:
- Each of U101 (2.36), U103 (3.52), U104 (3.09) pairs with all three rows of T: (0.00, 3.00, No), (3.01, 3.09, Maybe), (3.10, 4.00, Yes).
trap: Keep all 5 columns and all 9 rows without filtering on GPA ranges.
```

### Q50 · Problem 3 — `R ⋈ S`
```quiz
q: Using R(a, b, c) and S(a, d) from Q48, what is R ⋈ S?
*a | Schema (a, b, c, d), 3 rows: U101, U103, U104 | Correct! Common column a appears once; U102 (Denzel Washington) is dangling in R and dropped.
b | Schema (a, b, c, d), 4 rows with NULL for U102's d | That is LEFT outer join (R ⟕ S), not natural join (R ⋈ S).
c | Schema (R.a, b, c, S.a, d), 3 rows | Natural join collapses duplicate common attribute a into one column.
d | Schema (a, b, c, d), 1 row: U101 | U103 and U104 also appear in both R and S.
explain: Sole common attribute is a:
- (U101, Daniel, Day-Lewis, 2.36)
- (U103, Margot, Robbie, 3.52)
- (U104, Saoirse, Ronan, 3.09)
- U102 (Denzel, Washington) has no match in S, so inner natural join discards it.
trap: Remember inner natural join drops dangling tuples of R without padding NULL.
```

### Q51 · Problem 4 — `R ⟖ S` (Right Outer Join)
```quiz
q: Using R(a, b, c) and S(a, d) from Q48, what is R ⟖ S (right outer join)?
a | Schema (a, b, c, d), 4 rows adding (U102, Denzel, Washington, NULL) | U102 is a dangling tuple of R (left table), NOT S (right table)!
*b | Schema (a, b, c, d), 3 rows: U101, U103, U104 (zero NULLs) | Correct! Every row of S (U101, U103, U104) already matches R, so S has no dangling tuples.
c | Schema (a, b, c, d), 3 rows with NULLs for b and c | All three IDs in S exist in R, so no column becomes NULL.
d | Doesn't make sense | Right outer join on shared attribute a is completely valid.
explain: R ⟖ S keeps all matching rows plus dangling tuples of S (the right relation).
- Check S's keys: {U101, U103, U104} ⊆ {U101, U102, U103, U104} = π_a(R).
- Since S has zero dangling tuples, R ⟖ S = R ⋈ S = {(U101, Daniel, Day-Lewis, 2.36), (U103, Margot, Robbie, 3.52), (U104, Saoirse, Ronan, 3.09)}.
trap: Classic outer-join myth buster — an outer join does NOT guarantee NULLs will appear in the output!
```

### Q52 · Problem 5 — `π_{b,d,g}(R ⋈ S ⋈_{T.e ≤ S.d ≤ T.f} T)`
```quiz
q: Using R, S, and T from Q48, what is π_{b,d,g}(R ⋈ S ⋈_{T.e ≤ S.d ≤ T.f} T)?
a | {(Daniel, 2.36, No), (Denzel, NULL, NULL), (Margot, 3.52, Yes), (Saoirse, 3.09, Maybe)} | R ⋈ S is an INNER join, so U102 (Denzel) is already dropped.
*b | Schema (b, d, g): {(Daniel, 2.36, No), (Margot, 3.52, Yes), (Saoirse, 3.09, Maybe)} | Correct! Each d falls into exactly one [e, f] range in T.
c | Schema (b, d, g): {(Daniel, 2.36, No), (Margot, 3.52, Yes)} | Boundary check: 3.01 ≤ 3.09 ≤ 3.09 is TRUE (≤ includes equality!).
d | Schema (b, d, g): {(Daniel, 2.36, No)} | Both 3.52 ∈ [3.10, 4.00] and 3.09 ∈ [3.01, 3.09] match T as well.
explain: Match each row of R ⋈ S (from Problem 3) against T's closed intervals [e, f]:
- Daniel (d = 2.36): 0.00 ≤ 2.36 ≤ 3.00 → g = 'No'.
- Margot (d = 3.52): 3.10 ≤ 3.52 ≤ 4.00 → g = 'Yes'.
- Saoirse (d = 3.09): 3.01 ≤ 3.09 ≤ 3.09 → g = 'Maybe' (inclusive upper bound!).
- Project (b, d, g): {(Daniel, 2.36, No), (Margot, 3.52, Yes), (Saoirse, 3.09, Maybe)}.
trap: Check inclusive boundary `≤` on Saoirse's 3.09 matching T row (3.01, 3.09, Maybe).
```

### Q53 · Problem 6 — `ρ_{f→d}(T) ÷ π_d(S ⋈ σ_{c=Ronan}(R))`
```quiz
q: Using R, S, and T from Q48, what is ρ_{f→d}(T) ÷ π_d(S ⋈ σ_{c=Ronan}(R))?
a | Schema (e, g): {(0.00, No)} | 3.00 ≠ 3.09.
*b | Schema (e, g): {(3.01, Maybe)} | Correct! Renaming f → d aligns T(e, d, g) with divisor {(3.09)}, matching row (3.01, 3.09, Maybe).
c | Schema (e, d, g): {(3.01, 3.09, Maybe)} | Division removes the divisor attribute d, leaving schema (e, g).
d | Doesn't make sense | Rename ρ_{f→d} makes schema {d} ⊂ {e, d, g}, so division is completely valid!
explain: Evaluate divisor, dividend, and quotient:
- σ_{c = 'Ronan'}(R) = {(U104, Saoirse, Ronan)}.
- S ⋈ {(U104, Saoirse, Ronan)} = {(U104, Saoirse, Ronan, 3.09)}.
- Divisor = π_d(...) = {(3.09)} with schema (d).
- Dividend = ρ_{f→d}(T) = {(0.00, 3.00, No), (3.01, 3.09, Maybe), (3.10, 4.00, Yes)} with schema (e, d, g).
- Which (e, g) pairs are paired with d = 3.09? Only (3.01, Maybe) — schema (e, g).
trap: Notice how rename ρ_{f→d} specifically enables division by matching attribute name d, and column d is dropped in the quotient!
```
