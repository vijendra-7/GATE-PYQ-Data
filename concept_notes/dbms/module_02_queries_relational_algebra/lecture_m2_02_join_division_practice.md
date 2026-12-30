## 1. Basic Operators, Renaming & Twitter Self-Join Queries

### Q1 · True Friends on Twitter (Renaming Example)
```quiz
q: Given T(uid1, uid2) = {(A, B), (B, A), (B, C), (A, C), (C, B)} where (uid1, uid2) means uid1 follows uid2, what is π_{R.uid1, R.uid2}(σ_{R.uid1 = S.uid2 ∧ R.uid2 = S.uid1}(ρ_R(T) × ρ_S(T)))?
a | {(A, B), (B, C)} | Misses the symmetric tuples (B, A) and (C, B) because no ordering filter R.uid1 < R.uid2 was added.
*b | {(A, B), (B, A), (B, C), (C, B)} | Correct! Every directed tuple whose reverse also exists in T is returned.
c | {(A, B), (B, A), (B, C), (A, C), (C, B)} | (A, C) has no matching reverse tuple (C, A) in T.
d | {(A, B), (B, A)} | Misses the mutual pair B ↔ C.
explain: Rename T into two copies R and S, then pair every (x, y) ∈ R with (y, x) ∈ S satisfying R.uid1 = S.uid2 ∧ R.uid2 = S.uid1.
- (A, B) matches (B, A) → emits (A, B).
- (B, A) matches (A, B) → emits (B, A).
- (B, C) matches (C, B) → emits (B, C).
- (C, B) matches (B, C) → emits (C, B).
- (A, C) finds no (C, A) → excluded. Result has 4 tuples.
trap: If T contained a self-follow (A, A), this expression would include it unless R.uid1 ≠ R.uid2 is also required.
```

### Q2 · How Many Tables Do You Need?
```quiz
q: What is the practical rule for determining how many tables (or renamed copies of a table) to combine in a Relational Algebra query?
a | Always combine every table in the database using × | Combining unneeded tables wastes computation and creates unrelated pairings.
*b | Check how many rows you must inspect simultaneously to verify one answer row | Correct! 1 row needs 1 table; 2 rows need 2 tables/copies; k rows need k tables/copies.
c | Count the number of attributes in the final SELECT/projection list | Output columns can all come from 1 table (e.g., Twitter(u1, u2)) while still needing 2+ copies.
d | Always use at most 2 tables because × is binary | Queries like "follows at least 3 different people" or Dr. Monk's query combine 3 tables.
explain: Relational Algebra compares values across a single combined row produced by ×.
- To check "whom does A follow?", inspecting 1 row suffices → 1 copy of Twitter.
- To check "does x follow 2 distinct people?", inspecting 2 rows simultaneously is required → 2 renamed copies (T1 × T2).
- To trace Teacher → Topic → Student → Country, 3 tables (Teaches × RegisteredFor × Student) are needed.
trap: Even when querying a single table, self-comparisons require k renamed copies for k simultaneous rows.
```

### Q3 · Twitter: People Whom "A" Follows
```quiz
q: In Twitter(uid1, uid2) where uid1 follows uid2, which expression finds all people whom 'A' follows?
a | π_{uid1}(σ_{uid2 = 'A'}(Twitter)) | Finds people who follow 'A' (reversed columns).
*b | π_{uid2}(σ_{uid1 = 'A'}(Twitter)) | Correct! Filters rows with uid1 = 'A' and projects uid2.
c | σ_{uid1 = 'A'}(Twitter) | Retains both uid1 and uid2 columns instead of only the people followed.
d | π_{uid2}(σ_{uid1 = 'A'}(ρ_{T1}(Twitter) × ρ_{T2}(Twitter))) | Unnecessary self-join; 1 table suffices.
explain: Only 1 row must be inspected to know whether 'A' follows someone: check uid1 = 'A'.
- Step 1: Select σ_{uid1 = 'A'}(Twitter).
- Step 2: Project π_{uid2} to output only the followed users.
trap: Double-check arrow direction: uid1 is the follower, uid2 is the followee.
```

### Q4 · Twitter: People Who Follow "A"
```quiz
q: In Twitter(uid1, uid2) where uid1 follows uid2, which expression finds all people who follow 'A'?
*a | π_{uid1}(σ_{uid2 = 'A'}(Twitter)) | Correct! Filters rows where 'A' is the followee (uid2) and projects follower uid1.
b | π_{uid2}(σ_{uid1 = 'A'}(Twitter)) | Finds people whom 'A' follows, not who follows 'A'.
c | π_{uid1, uid2}(σ_{uid2 = 'A'}(Twitter)) | Includes the redundant column uid2 = 'A'.
d | π_{T1.uid1}(σ_{T1.uid2 = T2.uid2 ∧ T1.uid2 = 'A'}(T1 × T2)) | Over-complicated and still returns the same concept only if T1/T2 both exist; 1 table is exact.
explain: Inspecting 1 row is enough to check if uid1 follows 'A'.
- Step 1: σ_{uid2 = 'A'}(Twitter) keeps all rows pointing to 'A'.
- Step 2: π_{uid1} extracts the followers.
trap: Mixing up Q3 and Q4 swaps σ condition and π column.
```

### Q5 · Twitter: All Pairs Who Follow Each Other
```quiz
q: In Twitter(u1, u2), which expression (using T1 = ρ_{T1}(Twitter), T2 = ρ_{T2}(Twitter)) finds all pairs of people who follow each other (as given in the lecture)?
a | π_{T1.u1, T1.u2}(σ_{T1.u1 = T2.u1 ∧ T1.u2 = T2.u2}(T1 × T2)) | Trivially matches every row with itself — returns the whole Twitter table!
*b | π_{T1.u1, T1.u2}(σ_{T1.u1 = T2.u2 ∧ T1.u2 = T2.u1}(T1 × T2)) | Correct! Matches (x, y) in T1 with its reverse (y, x) in T2.
c | π_{T1.u1}(σ_{T1.u1 = T2.u2 ∧ T1.u2 = T2.u1}(T1 × T2)) | Projects only one user instead of the pair.
d | π_{T1.u1, T1.u2}(σ_{T1.u1 = T2.u2}(T1 × T2)) | Checks only x → y and y → z (a 2-hop path), not necessarily z = x.
explain: Need 2 rows simultaneously: (x, y) ∈ T1 and (y, x) ∈ T2.
- T1.u1 = T2.u2 checks x = x.
- T1.u2 = T2.u1 checks y = y.
- Project (T1.u1, T1.u2) to emit each mutual pair.
trap: Add T1.u1 ≠ T1.u2 if self-follows (x, x) should be excluded; add T1.u1 < T1.u2 if you want unordered pairs only once.
```

### Q6 · Twitter: People Who Follow at Least Two Different People
```quiz
q: In Twitter(u1, u2), with T1 = ρ_{T1}(Twitter) and T2 = ρ_{T2}(Twitter), which expression finds all people who follow at least two different people?
a | π_{T1.u1}(σ_{T1.u1 = T2.u1}(T1 × T2)) | Matches every row (x, y) with itself, falsely returning users who follow only 1 person!
*b | π_{T1.u1}(σ_{T1.u1 = T2.u1 ∧ T1.u2 ≠ T2.u2}(T1 × T2)) | Correct! Same follower x, two distinct followees y ≠ z.
c | π_{T1.u2}(σ_{T1.u1 ≠ T2.u1 ∧ T1.u2 = T2.u2}(T1 × T2)) | Finds people who are FOLLOWED BY at least two different people (Q9).
d | π_{T1.u1}(σ_{T1.u1 ≠ T2.u1 ∧ T1.u2 ≠ T2.u2}(T1 × T2)) | Compares two different followers instead of the same follower x.
explain: Inspect 2 rows: (x, y) in T1 and (x, z) in T2.
- T1.u1 = T2.u1 ensures both edges start from the same user x.
- T1.u2 ≠ T2.u2 guarantees y and z are genuinely different users.
- Project T1.u1 (set semantics deduplicates x even if x follows 5 people).
trap: Forgetting T1.u2 ≠ T2.u2 is the single most common bug in self-join queries.
```

### Q7 · Twitter: People Who Follow at Least Three Different People
```quiz
q: In Twitter(u1, u2), with T1, T2, T3 as renamed copies of Twitter, which condition inside σ_{...}(T1 × T2 × T3) accurately finds people who follow at least three different people?
a | T1.u1 = T2.u1 ∧ T2.u1 = T3.u1 ∧ T1.u2 ≠ T2.u2 ∧ T2.u2 ≠ T3.u2 | Fails for x following only {a, b}: (x,a), (x,b), (x,a) passes!
*b | T1.u1 = T2.u1 ∧ T2.u1 = T3.u1 ∧ T1.u2 ≠ T2.u2 ∧ T2.u2 ≠ T3.u2 ∧ T1.u2 ≠ T3.u2 | Correct! All 3 pairwise inequalities enforce 3 distinct followees.
c | T1.u1 = T2.u1 ∧ T1.u1 = T3.u1 ∧ T1.u2 ≠ T2.u2 ∧ T1.u2 ≠ T3.u2 | Fails when T2.u2 = T3.u2 (e.g., (x,a), (x,b), (x,b)).
d | T1.u1 ≠ T2.u1 ∧ T2.u1 ≠ T3.u1 ∧ T1.u1 ≠ T3.u1 ∧ T1.u2 = T2.u2 = T3.u2 | Finds people followed by at least 3 different people.
explain: Need 3 rows: (x, y) in T1, (x, z) in T2, (x, w) in T3.
- Equate follower: T1.u1 = T2.u1 ∧ T2.u1 = T3.u1 (implies T1.u1 = T3.u1 by transitivity of =).
- Separate followees: y ≠ z ∧ z ≠ w ∧ y ≠ w (must write all C(3,2) = 3 pairs because ≠ is NOT transitive!).
- Project π_{T1.u1}.
trap: = IS transitive, ≠ is NOT transitive — always list all k(k − 1)/2 pairwise inequalities for "at least k distinct".
```

### Q8 · Twitter: People Who Follow Exactly One Person
```quiz
q: In Twitter(u1, u2), which expression finds all people who follow EXACTLY one person?
a | π_{u1}(Twitter) | Returns everyone who follows at least one person (1, 2, 3, ...).
b | π_{T1.u1}(σ_{T1.u1 = T2.u1 ∧ T1.u2 = T2.u2}(T1 × T2)) | Still returns everyone who follows ≥ 1 person (every row matches itself!).
*c | π_{u1}(Twitter) − π_{T1.u1}(σ_{T1.u1 = T2.u1 ∧ T1.u2 ≠ T2.u2}(T1 × T2)) | Correct! Computes (follows ≥ 1) − (follows ≥ 2).
d | π_{T1.u1}(σ_{T1.u1 = T2.u1 ∧ T1.u2 ≠ T2.u2}(T1 × T2)) − π_{u1}(Twitter) | Always returns the empty set ∅ because (≥ 2) ⊆ (≥ 1).
explain: Use the standard Relational Algebra subtraction pattern: Exactly k = (At least k) − (At least k + 1).
- At least 1: π_{u1}(Twitter).
- At least 2: π_{T1.u1}(σ_{T1.u1 = T2.u1 ∧ T1.u2 ≠ T2.u2}(T1 × T2)).
- Difference gives strictly those following exactly 1 person (and excludes those following 0).
trap: Subtracting in the wrong order yields ∅.
```

### Q9 · Twitter: People Followed by at Least Two Different People
```quiz
q: In Twitter(u1, u2), with T1 = ρ_{T1}(Twitter) and T2 = ρ_{T2}(Twitter), which expression finds all people who are followed by at least two different people?
a | π_{T1.u1}(σ_{T1.u1 = T2.u1 ∧ T1.u2 ≠ T2.u2}(T1 × T2)) | Finds people who follow ≥ 2 others (Q6), not people followed by ≥ 2.
b | π_{T1.u1}(σ_{T1.u1 ≠ T2.u1 ∧ T1.u2 = T2.u2}(T1 × T2)) | Projects the follower u1 instead of the followee u2!
*c | π_{T1.u2}(σ_{T1.u1 ≠ T2.u1 ∧ T1.u2 = T2.u2}(T1 × T2)) | Correct! Two rows (x, y) and (z, y) with x ≠ z; projects y = T1.u2.
d | π_{T1.u2}(σ_{T1.u2 = T2.u2}(T1 × T2)) | Missing T1.u1 ≠ T2.u1, so every person with ≥ 1 follower matches.
explain: Mirror Q6 by swapping the roles of u1 and u2:
- Same followee: T1.u2 = T2.u2 (both point to y).
- Different followers: T1.u1 ≠ T2.u1 (x ≠ z).
- Project T1.u2 (or equivalently T2.u2, since they are equal).
trap: Check the projected column carefully — projecting T1.u1 instead of T1.u2 is a classic slip.
```

## 2. Multi-Table Product & Conditional (Theta) Join Questions

### Q10 · Dr. Monk's Students' Countries
```quiz
q: Using Teaches(Name, Topic) [4 rows], RegisteredFor(Name, Topic) [10 rows], and Student(Name, Country, GPA) [4 rows], what is the result of finding the Countries of students whom Dr. Monk teaches?
a | {Canada, Britain, Canada} (3 rows) | Relational Algebra uses set semantics, so duplicate 'Canada' is removed.
*b | {Canada, Britain} (2 rows) | Correct! Dr. Monk teaches Algorithms to Bob (Canada), John (Britain), and Tom (Canada).
c | {Canada, Britain, Mexico} (3 rows) | Maria takes Databases and GUI (Dr. Patel), not Algorithms.
d | {Britain} (1 row) | Bob and Tom are both from Canada and enrolled in Algorithms.
explain: Combine all 3 tables (T = Teaches, R = RegisteredFor, S = Student): π_{Country}(σ_{(T.Name='Dr. Monk') ∧ (T.Topic=R.Topic) ∧ (R.Name=S.Name)}(T × R × S)).
- T.Name = 'Dr. Monk' → (Dr. Monk, Algorithms).
- Matching Topic in R → Bob, John, Tom.
- Matching Name in S → (Bob, Canada, 3), (John, Britain, 3), (Tom, Canada, 3.5).
- π_{Country} deduplicates to {Canada, Britain} (2 rows). Note |T × R × S| = 4 × 10 × 4 = 160 rows before filtering.
trap: In set-based RA, duplicate values in the projected column are automatically removed.
```

### Q11 · Conditional Join r ⋈_{B < D} s & Dangling Row
```quiz
q: Given r(A, B, C) = {(1,2,3), (4,5,6), (7,8,9)} and s(D, E) = {(3,1), (6,2)}, how many result tuples and dangling rows are produced by r ⋈_{B < D} s?
a | 2 result tuples, 2 dangling rows | (1,2,3) matches BOTH (3,1) and (6,2), giving 3 result tuples total.
*b | 3 result tuples, 1 dangling row | Correct! {(1,2,3,3,1), (1,2,3,6,2), (4,5,6,6,2)}; (7,8,9) is dangling.
c | 6 result tuples, 0 dangling rows | That is the raw cross-product r × s without B < D.
d | 3 result tuples, 2 dangling rows | Both rows of s match at least once: (3,1) pairs with (1,2,3) and (6,2) pairs with (1,2,3) and (4,5,6).
explain: Test all 3 × 2 = 6 pairs against B < D:
- (1,2,3) & (3,1): 2 < 3 ✓ → (1,2,3,3,1).
- (1,2,3) & (6,2): 2 < 6 ✓ → (1,2,3,6,2).
- (4,5,6) & (3,1): 5 < 3 ✗.
- (4,5,6) & (6,2): 5 < 6 ✓ → (4,5,6,6,2).
- (7,8,9) & (3,1): 8 < 3 ✗; (7,8,9) & (6,2): 8 < 6 ✗ → (7,8,9) is dangling (lost).
trap: Inner join silently drops dangling rows; check both r AND s when counting dangling rows.
```

### Q12 · Sailors & Reserves Theta-Join (S1 ⋈_{S1.sid < R1.sid} R1)
```quiz
q: Given S1(sid, sname, rating, age) = {(22, Dustin, 7, 45.0), (31, Lubber, 8, 55.5), (58, Rusty, 10, 35.0)} and R1(sid, bid, day) = {(22, 101, 10/10/96), (58, 103, 11/12/96)}, what are the degree, result count, and dangling rows of S1 ⋈_{S1.sid < R1.sid} R1?
a | Degree 6, 2 rows, 1 dangling row | Schema keeps both S1.sid and R1.sid (degree 7), and R1 also has 1 dangling row.
*b | Degree 7, 2 rows, 2 dangling rows | Correct! Keeps (S1.sid, sname, rating, age, R1.sid, bid, day); Rusty (58) and reserve (22, 101) dangle.
c | Degree 7, 3 rows, 1 dangling row | (58, Rusty) has sid = 58, which is NOT strictly less than R1.sid = 58.
d | Degree 6, 3 rows, 0 dangling rows | Incorrect degree (both sids kept) and strict inequality < excludes 58 < 58.
explain: Check all 3 × 2 = 6 pairs for S1.sid < R1.sid:
- (22, Dustin) < (58, 103) ✓ → (22, Dustin, 7, 45.0, 58, 103, 11/12/96).
- (31, Lubber) < (58, 103) ✓ → (31, Lubber, 8, 55.5, 58, 103, 11/12/96).
- Dangling in S1: (58, Rusty, 10, 35.0). Dangling in R1: (22, 101, 10/10/96).
- Schema = Schema(S1 × R1) → 4 + 3 = 7 columns.
trap: Count dangling rows from BOTH relations, not just the left table.
```

### Q13 · [Q6] Theta-Join MCQ: R.A < S.C AND R.B < S.D
```quiz
q: Suppose relation R(A, B) has tuples {(1, 2), (3, 4), (5, 6)} and relation S(B, C, D) has tuples {(2, 4, 6), (4, 6, 8), (4, 7, 9)}. Compute the theta-join of R and S with condition R.A < S.C AND R.B < S.D. Which of the following tuples is in the result? Assume schema (A, R.B, S.B, C, D).
a | (5, 6, 2, 4, 6) | Fails both conditions: 5 < 4 is false and 6 < 6 is false.
*b | (1, 2, 4, 6, 8) | Correct! (1,2) ∈ R, (4,6,8) ∈ S, 1 < 6 AND 2 < 8.
c | (3, 4, 5, 7, 9) | (5, 7, 9) does NOT exist in S (S has (4, 7, 9)).
d | (1, 2, 2, 6, 8) | (2, 6, 8) does NOT exist in S (S has (4, 6, 8)).
explain: Check every option for BOTH (1) tuple existence in R and S, AND (2) condition R.A < S.C ∧ R.B < S.D:
- a) (5,6) ∈ R, (2,4,6) ∈ S, but 5 < 4 is FALSE and 6 < 6 is FALSE.
- b) (1,2) ∈ R, (4,6,8) ∈ S, 1 < 6 (TRUE) ∧ 2 < 8 (TRUE) ✓.
- c) (5,7,9) ∉ S (invalid distractor).
- d) (2,6,8) ∉ S (invalid distractor).
- Full result has 8 of the 3 × 3 = 9 pairs (only (5,6,2,4,6) fails), leaving 0 dangling rows.
trap: Always verify that the S-half and R-half of an MCQ option appear in S and R before checking inequalities!
```

### Q14 · Theta-Join MCQ: R.B = S.B AND R.A < S.C
```quiz
q: Suppose relation R(A, B) has tuples {(2, a), (4, t), (2, g), (4, c), (9, t)} and relation S(B, C, D) has tuples {(c, 5, 6), (a, 7, 8), (t, 8, 3)}. Compute the theta-join of R and S with condition R.B = S.B AND R.A < S.C. Which of the following tuples is in the result? Assume schema (A, R.B, S.B, C, D).
a | (9, t, t, 8, 3) | R.B = S.B holds (t = t), but R.A < S.C fails (9 < 8 is false).
b | (2, g, t, 8, 3) | Fails R.B = S.B because g ≠ t.
*c | (4, t, t, 8, 3) | Correct! (4,t) ∈ R, (t,8,3) ∈ S, t = t AND 4 < 8.
d | (2, g, g, 7, 8) | (g, 7, 8) does NOT exist in S (S has (a, 7, 8)).
explain: Verify existence and both join conditions:
- a) (9,t) ∈ R, (t,8,3) ∈ S; t = t ✓, but 9 < 8 ✗.
- b) (2,g) ∈ R, (t,8,3) ∈ S; g = t ✗.
- c) (4,t) ∈ R, (t,8,3) ∈ S; t = t ✓ ∧ 4 < 8 ✓.
- d) (g,7,8) ∉ S.
- (Complete result has 3 rows: (2,a,a,7,8), (4,t,t,8,3), (4,c,c,5,6).)
trap: Option d looks tempting because g = g and 2 < 7 — always check that the tuple appears in S!
```

### Q15 · Cross-Product + Selection MCQ: σ_{(R.B = S.B) ∧ (A < D)}(R × S)
```quiz
q: Given R(A, B, C) = {(4,1,1), (6,3,8), (8,6,3), (8,6,8), (7,1,5)} and S(B, C, D) = {(1,5,6), (3,7,8), (5,8,9)}, compute σ_{(R.B = S.B) ∧ (A < D)}(R × S). Which tuple is in the result? Assume schema (A, R.B, R.C, S.B, S.C, D).
a | (8, 6, 3, 5, 8, 9) | Fails R.B = S.B because 6 ≠ 5.
b | (4, 1, 1, 5, 8, 9) | Fails R.B = S.B because 1 ≠ 5.
*c | (6, 3, 8, 3, 7, 8) | Correct! (6,3,8) ∈ R, (3,7,8) ∈ S, 3 = 3 AND 6 < 8.
d | (7, 1, 5, 1, 5, 6) | R.B = S.B holds (1 = 1), but A < D fails (7 < 6 is false).
explain: First rewrite mentally as theta-join R ⋈_{(R.B=S.B) ∧ (A<D)} S.
- a) 6 = 5 ✗.
- b) 1 = 5 ✗.
- c) (6,3,8) ∈ R, (3,7,8) ∈ S; R.B = S.B (3 = 3 ✓) ∧ A < D (6 < 8 ✓).
- d) (7,1,5) ∈ R, (1,5,6) ∈ S; 1 = 1 ✓, but 7 < 6 ✗.
- (Full result also includes (4,1,1,1,5,6), which is not listed among options a–d.)
trap: Note that on the source scan, S row 1's digits transposed visually (5,1,6), whereas option d confirms row 1 is (1,5,6).
```

## 3. Equi-Join, Set Operations & Natural Join

### Q16 · Equi-Join on r(A, B, C) and Renamed s(SC, D)
```quiz
q: Given r(A, B, C) = {(4,5,6), (7,8,9)} and s(C, D) = {(6,8), (10,12)}, what is r ⋈_{r.C = SC} ρ_{S(SC, D)}(s)?
a | {(4, 5, 6, 8)} (degree 4) | That would be Natural Join; Equi-Join keeps both C and SC.
*b | {(4, 5, 6, 6, 8)} (degree 5) | Correct! Matches C = SC = 6 and keeps schema (A, B, C, SC, D).
c | {(4, 5, 6, 6, 8), (7, 8, 9, 10, 12)} | 9 ≠ 10, so the second rows do not match.
d | Empty relation | C = 6 matches SC = 6.
explain: Rename s(C, D) to S(SC, D) to avoid collision, then apply equality condition r.C = SC.
- (4,5,6) with (6,8): 6 = 6 ✓ → (4,5,6,6,8).
- All other 3 pairs fail equality.
- Because it is an Equi-Join (not Natural Join), both C and SC remain in the result.
trap: Equi-Join NEVER removes the duplicated join column automatically.
```

### Q17 · Three-Table Exercise f): T1 Equi-Join (T1.C = T3.C) T3
```quiz
q: Given T1(P, R, C) = {(10,a,5), (15,b,8), (25,a,6), (15,b,5), (10,b,6)} and T3(A, B, C) = {(10,b,6), (30,c,3), (25,c,6)}, how many rows and columns are in part f): T1 equi-join (T1.C = T3.C) T3?
a | 4 rows, 5 columns | Equi-join keeps both T1.C and T3.C (6 columns total, not 5).
*b | 4 rows, 6 columns | Correct! Two C = 6 rows in T1 × two C = 6 rows in T3 = 4 rows; schema (P, R, T1.C, A, B, T3.C).
c | 2 rows, 6 columns | Only matches one-to-one; misses the cross combinations of the two C = 6 tuples.
d | 6 rows, 6 columns | C = 5 and C = 8 in T1 have no matches in T3 (and C = 3 in T3 has none in T1).
explain: Group by join key C:
- C = 6 appears in T1 twice: (25,a,6), (10,b,6).
- C = 6 appears in T3 twice: (10,b,6), (25,c,6).
- Matches: 2 × 2 = 4 rows: (25,a,6,10,b,6), (25,a,6,25,c,6), (10,b,6,10,b,6), (10,b,6,25,c,6).
- Degree = 3 + 3 = 6 columns (one C column is redundant).
trap: When a join value occurs m times in left table and n times in right table, it yields m × n rows.
```

### Q18 · Three-Table Exercise h): T1 Equi-Join (T1.P = T3.A) T3
```quiz
q: Using the same T1(P, R, C) = {(10,a,5), (15,b,8), (25,a,6), (15,b,5), (10,b,6)} and T3(A, B, C) = {(10,b,6), (30,c,3), (25,c,6)}, what is the size of part h): T1 equi-join (T1.P = T3.A) T3?
a | 2 rows, 6 columns | Misses one of the two T1 rows with P = 10.
*b | 3 rows, 6 columns | Correct! P = A = 10 yields 2 rows; P = A = 25 yields 1 row; schema (P, R, T1.C, A, B, T3.C).
c | 3 rows, 5 columns | Equi-join does not merge T1.C and T3.C (nor P and A).
d | 0 rows because P and A have different names | Equi-join allows equating any columns with compatible domains, regardless of name.
explain: Match T1.P = T3.A:
- Value 10: (10,a,5) and (10,b,6) in T1 × (10,b,6) in T3 → 2 rows: (10,a,5,10,b,6) and (10,b,6,10,b,6).
- Value 25: (25,a,6) in T1 × (25,c,6) in T3 → 1 row: (25,a,6,25,c,6).
- Total = 3 rows, 6 columns (notice T1.C and T3.C are NOT equated here — e.g., (10,a,5,10,b,6) has 5 ≠ 6!).
trap: Do not confuse equi-join on T1.P = T3.A with Natural Join (which would match T1.C = T3.C instead).
```

### Q19 · Three-Table Exercise i): T2 ∪ T3
```quiz
q: Given T2(A, B, C) = {(10,b,6), (25,c,3), (10,b,5), (25,c,6)} and T3(A, B, C) = {(10,b,6), (30,c,3), (25,c,6)}, what is |T2 ∪ T3| in part i)?
a | 7 | Counts duplicates (10,b,6) and (25,c,6) twice — RA uses set union!
*b | 5 | Correct! |T2| + |T3| − |T2 ∩ T3| = 4 + 3 − 2 = 5.
c | 6 | Only deduplicated one of the two shared tuples.
d | 2 | That is |T2 ∩ T3|, not union.
explain: Combine all tuples and drop duplicates:
- T2 ∪ T3 = {(10,b,6), (25,c,3), (10,b,5), (25,c,6), (30,c,3)}.
- Total distinct tuples = 5.
trap: In set-based Relational Algebra, |A ∪ B| = |A| + |B| − |A ∩ B|.
```

### Q20 · Three-Table Exercise j): T2 ∩ T3
```quiz
q: Using the same T2 and T3 from Q19, what is T2 ∩ T3 in part j)?
a | {(10,b,6)} (1 row) | Misses (25,c,6), which is also in both tables.
*b | {(10,b,6), (25,c,6)} (2 rows) | Correct! Exactly those two tuples appear in both T2 and T3.
c | {(10,b,6), (25,c,6), (25,c,3)} (3 rows) | T3 has (30,c,3), NOT (25,c,3).
d | {(10,b,5), (25,c,3)} (2 rows) | That is T2 − T3.
explain: Check every tuple of T3 against T2:
- (10,b,6) ∈ T2 ✓.
- (30,c,3) ∉ T2 ✗.
- (25,c,6) ∈ T2 ✓.
- Result = {(10,b,6), (25,c,6)} (2 rows). Note T2 ∩ T3 ≡ T2 − (T2 − T3).
trap: Watch attribute A carefully: 25 vs 30 makes (25,c,3) and (30,c,3) distinct!
```

### Q21 · Three-Table Exercise k): T2 − T3
```quiz
q: Using the same T2 and T3 from Q19, what are |T2 − T3| and |T3 − T2| in part k)?
a | |T2 − T3| = 1, |T3 − T2| = 2 | Reversed order! T2 has 4 rows and 2 shared, so |T2 − T3| = 2.
*b | |T2 − T3| = 2, |T3 − T2| = 1 | Correct! T2 − T3 = {(25,c,3), (10,b,5)}; T3 − T2 = {(30,c,3)}.
c | |T2 − T3| = 2, |T3 − T2| = 2 | Set difference is NOT commutative; T3 only has 1 unique row.
d | |T2 − T3| = 3, |T3 − T2| = 2 | Forgot that 2 tuples are common to both.
explain: Compute both directional differences:
- T2 − T3 = tuples in T2 absent from T3 = {(25,c,3), (10,b,5)} → size 4 − 2 = 2.
- T3 − T2 = tuples in T3 absent from T2 = {(30,c,3)} → size 3 − 2 = 1.
trap: Set difference is NOT commutative: T2 − T3 ≠ T3 − T2.
```

### Q22 · Natural Join: R(A, B) ⋈ S(B, C, D)
```quiz
q: Given R(A, B) = {(1,2), (3,4)} and S(B, C, D) = {(2,5,6), (4,7,8), (9,10,11)}, what are the schema and rows of Natural Join R ⋈ S?
a | (A, R.B, S.B, C, D) with 6 rows | That is R × S (Cartesian Product), not Natural Join.
b | (A, R.B, S.B, C, D) with 2 rows | That is Equi-Join, not Natural Join.
*c | (A, B, C, D) with {(1,2,5,6), (3,4,7,8)} | Correct! Equates B and keeps only one copy of B; (9,10,11) dangles.
d | (A, B, C, D) with {(1,2,5,6), (3,4,7,8), (9,10,11)} | Inner Natural Join drops dangling row (9,10,11).
explain: Common attribute between R and S is {B}.
- (1,2) pairs with (2,5,6) → (1,2,5,6).
- (3,4) pairs with (4,7,8) → (3,4,7,8).
- (9,10,11) has no B = 9 in R → dangling row, excluded.
- Degree = 2 + 3 − 1 = 4.
trap: Natural Join never keeps duplicate columns (R.B, S.B).
```

### Q23 · Multi-Attribute Natural Join: U(A, B, C) ⋈ V(B, C, D)
```quiz
q: Given U(A, B, C) = {(1,2,3), (6,7,8), (9,7,8)} and V(B, C, D) = {(2,3,4), (2,3,5), (7,8,10)}, how many rows and columns are in U ⋈ V?
a | 3 rows, 4 columns | (1,2,3) matches BOTH (2,3,4) and (2,3,5), producing 2 rows for A = 1.
*b | 4 rows, 4 columns | Correct! {(1,2,3,4), (1,2,3,5), (6,7,8,10), (9,7,8,10)}.
c | 4 rows, 6 columns | Natural Join drops duplicate copies of BOTH B and C.
d | 5 rows, 4 columns | 5 rows matches U ⋈_{A < D} V, not U ⋈ V.
explain: Common attributes = {B, C}, so join condition is (U.B = V.B) ∧ (U.C = V.C).
- (1,2,3) with (2,3,4) and (2,3,5) → 2 rows.
- (6,7,8) with (7,8,10) → 1 row.
- (9,7,8) with (7,8,10) → 1 row.
- Degree = 3 + 3 − 2 = 4 → schema (A, B, C, D). Total = 4 rows.
trap: Equal (B, C) values appearing multiple times produce all matching combinations.
```

### Q24 · Theta-Join Schema vs Natural Join: U ⋈_{A < D} V
```quiz
q: Using the same U(A, B, C) and V(B, C, D) as Q23, what are the row count and degree of U ⋈_{A < D} V?
a | 4 rows, 4 columns | Confuses theta-join with Natural Join U ⋈ V.
*b | 5 rows, 6 columns | Correct! Schema (A, U.B, U.C, V.B, V.C, D); includes (1,2,3,7,8,10) too.
c | 5 rows, 4 columns | Theta-join does NOT remove duplicate columns B and C.
d | 9 rows, 6 columns | That is U × V; fails to filter A < D.
explain: Check all 3 × 3 = 9 pairs for A < D (note B and C are NOT required to match!):
- (1,2,3) matches all 3 rows of V (1 < 4, 1 < 5, 1 < 10) → 3 rows.
- (6,7,8) matches only (7,8,10) (6 < 10) → 1 row.
- (9,7,8) matches only (7,8,10) (9 < 10) → 1 row.
- Total = 5 rows, degree = 3 + 3 = 6.
trap: Having common attribute names does NOT auto-equate them inside a Theta-Join!
```

### Q25 · Complex Theta-Join & Dangling Rows: U ⋈_{A < D ∧ U.B ≠ V.B} V
```quiz
q: Using U(A, B, C) and V(B, C, D) from Q23, how many tuples and dangling rows result from U ⋈_{A < D ∧ U.B ≠ V.B} V?
a | 5 tuples, 0 dangling rows | Forgot the second conjunct U.B ≠ V.B.
*b | 1 tuple, 4 dangling rows | Correct! Only (1,2,3,7,8,10) survives; 2 rows in U and 2 in V dangle.
c | 1 tuple, 2 dangling rows | Two rows dangle in U ({(6,7,8), (9,7,8)}) AND two dangle in V ({(2,3,4), (2,3,5)}).
d | 0 tuples, 6 dangling rows | Tuple (1,2,3) with (7,8,10) satisfies 1 < 10 AND 2 ≠ 7.
explain: Filter the 5 rows of U ⋈_{A < D} V by U.B ≠ V.B:
- (1,2,3,2,3,4): 2 ≠ 2 ✗.
- (1,2,3,2,3,5): 2 ≠ 2 ✗.
- (1,2,3,7,8,10): 2 ≠ 7 ✓ → ONLY surviving tuple!
- (6,7,8,7,8,10): 7 ≠ 7 ✗.
- (9,7,8,7,8,10): 7 ≠ 7 ✗.
- Dangling: (6,7,8), (9,7,8) from U and (2,3,4), (2,3,5) from V → 4 dangling rows total.
trap: Always check dangling rows in both operands.
```

## 4. Relational Division Exercises

### Q26 · Integer Division Analogy: 19 / 5
```quiz
q: Under the mathematical integer-division view ("A / B is the largest integer Q such that Q × B ≤ A"), why is Q = 2 NOT the answer for 19 / 5?
a | Because 2 × 5 ≤ 19 is false | 2 × 5 = 10 ≤ 19 is TRUE!
*b | Because Q = 2 satisfies Q × 5 ≤ 19, yet is NOT the largest such integer | Correct! Q = 3 gives 3 × 5 = 15 ≤ 19, which is larger.
c | Because 19 / 5 is undefined when 5 does not divide 19 evenly | Integer quotient is defined as the floor value 3.
d | Because Q = 4 satisfies 4 × 5 ≤ 19 | 4 × 5 = 20 > 19, so Q = 4 violates the inequality.
explain: Two criteria BOTH matter in division:
- Criterion 1: Q × B ≤ A (feasibility). For 19 / 5, Q ∈ {..., 1, 2, 3} all pass.
- Criterion 2: Q is LARGEST (maximality). So Q = 3, NOT Q = 2.
- Relation division replaces integers with relation instances and ≤ with ⊆: Q × S ⊆ R with Q largest.
trap: Returning a non-maximal subset Q in relational division violates the "largest" requirement!
```

### Q27 · Division: r1(a, b) ÷ r2(b)
```quiz
q: Given r1(a, b) = {(1,1), (1,4), (2,1), (2,2), (2,3), (2,4), (3,1), (3,3), (3,4)} and r2(b) = {(1), (3)}, what is r1 ÷ r2?
a | {(1), (2), (3)} | Fails Q × r2 ⊆ r1 because (1, 3) ∉ r1.
b | {(2)} | Satisfies Q × r2 ⊆ r1, yet is NOT the largest valid relation (3 is missing!).
*c | {(2), (3)} | Correct! Both 2 and 3 pair with 1 and 3 in r1, and no other value does.
d | {(2, 1), (2, 3), (3, 1), (3, 3)} | Wrong schema — quotient schema is (a), not (a, b).
explain: Schema check: Q must have schema (a) so that Q × r2 has schema (a, b) ⊆ r1.
- a = 1: pairs with {1, 4} (misses 3) ✗.
- a = 2: pairs with {1, 2, 3, 4} ⊇ {1, 3} ✓.
- a = 3: pairs with {1, 3, 4} ⊇ {1, 3} ✓.
- a = 4: does not appear in r1's a column ✗.
- Largest Q satisfying Q × r2 ⊆ r1 is {(2), (3)}.
trap: Schema of Q cannot include b, because Q × r2 would then have schema (a, b, b).
```

### Q28 · Division Fig. 4.14 — A ÷ B1
```quiz
q: Given A(sno, pno) = {(s1,p1), (s1,p2), (s1,p3), (s1,p4), (s2,p1), (s2,p2), (s3,p2), (s4,p2), (s4,p4)} and B1(pno) = {(p2)}, what is A ÷ B1?
a | {(s1)} | s2, s3, and s4 also pair with p2.
*b | {(s1), (s2), (s3), (s4)} | Correct! Every supplier appearing in A is paired with p2.
c | {(s1), (s4)} | That is A ÷ B2 (divisor {p2, p4}).
d | {(s1), (s2), (s3), (s4), (s5)} | s5 does not appear in A at all, so (s5, p2) ∉ A.
explain: Quotient schema is (sno). Check Q × B1 ⊆ A:
- (s1, p2), (s2, p2), (s3, p2), (s4, p2) are ALL in A ✓.
- Any other sno (such as s5) fails (s5, p2) ∉ A ✗.
- Result: {(s1), (s2), (s3), (s4)} (4 rows).
trap: Don't drop a supplier just because it supplies extra parts (s1 supplies p1, p3, p4 too).
```

### Q29 · Division Fig. 4.14 — A ÷ B2
```quiz
q: Using A(sno, pno) from Q28 and B2(pno) = {(p2), (p4)}, what is A ÷ B2?
a | {(s1)} | Misses s4, which pairs with both p2 and p4.
*b | {(s1), (s4)} | Correct! Only s1 and s4 pair with both p2 and p4.
c | {(s4)} | Misses s1 — having extra parts p1 and p3 does NOT exclude s1!
d | {(s1), (s2), (s3), (s4)} | s2 and s3 do not pair with p4.
explain: Check each supplier's part set against B2 = {p2, p4}:
- s1 → {p1, p2, p3, p4} ⊇ {p2, p4} ✓.
- s2 → {p1, p2} (misses p4) ✗.
- s3 → {p2} (misses p4) ✗.
- s4 → {p2, p4} ⊇ {p2, p4} ✓.
- Largest Q with Q × B2 ⊆ A is {(s1), (s4)}.
trap: A common mistake is thinking division means "ONLY {p2, p4}" — it means "AT LEAST {p2, p4}".
```

### Q30 · Division Fig. 4.14 — A ÷ B3
```quiz
q: Using A(sno, pno) from Q28 and B3(pno) = {(p1), (p2), (p4)}, what is A ÷ B3?
*a | {(s1)} | Correct! Only s1 supplies all three of p1, p2, and p4.
b | {(s1), (s4)} | s4 is missing p1.
c | {(s1), (s2)} | s2 is missing p4.
d | Empty set ∅ | s1 has {p1, p2, p3, p4} ⊇ {p1, p2, p4}.
explain: Check each supplier against B3 = {p1, p2, p4}:
- s1 → {p1, p2, p3, p4} ✓.
- s2 → {p1, p2} (misses p4) ✗.
- s3 → {p2} (misses p1, p4) ✗.
- s4 → {p2, p4} (misses p1) ✗.
- Result: {(s1)} (1 row).
trap: Notice how larger divisors yield smaller (or equal) quotients: |A/B1| = 4 ≥ |A/B2| = 2 ≥ |A/B3| = 1.
```

### Q31 · Division Commutativity: R(A, B) ÷ S(A)
```quiz
q: Given R(A, B) = {(a1,b1), (a2,b1), (a3,b1), (a4,b1), (a1,b2), (a3,b2), (a2,b3), (a3,b3), (a4,b3), (a1,b4), (a2,b4), (a3,b4)} and S(A) = {(a1), (a2), (a3)}, what is R ÷ S?
a | Invalid because A is the first column of R, not the second | Column order does not matter: S(A) × Q(B) ⊆ R(A, B) works identically!
*b | Q(B) = {(b1), (b4)} | Correct! b1 pairs with {a1,a2,a3,a4} and b4 pairs with {a1,a2,a3}.
c | Q(B) = {(b4)} | b1 also contains all of {a1, a2, a3} (extra a4 is allowed).
d | Q(B) = {(b1), (b3), (b4)} | b3 is missing a1.
explain: Cross-product is commutative in terms of data (S × Q ≡ Q × S up to attribute names).
- Quotient schema = {A, B} − {A} = (B).
- b1 → {a1, a2, a3, a4} ⊇ {a1, a2, a3} ✓.
- b2 → {a1, a3} (misses a2) ✗.
- b3 → {a2, a3, a4} (misses a1) ✗.
- b4 → {a1, a2, a3} ⊇ {a1, a2, a3} ✓.
- Result: {(b1), (b4)}.
trap: Never assume the divisor attribute must appear on the right edge of the dividend!
```

### Q32 · Division Commutativity: R(A, B) ÷ T(B)
```quiz
q: Using the same R(A, B) from Q31 and T(B) = {(b1), (b4)}, what is R ÷ T?
a | Q(A) = {(a1), (a2), (a3), (a4)} | a4 pairs with {b1, b3}, missing b4.
*b | Q(A) = {(a1), (a2), (a3)} | Correct! a1, a2, and a3 all pair with both b1 and b4.
c | Q(A) = {(a3)} | a1 and a2 also pair with both b1 and b4.
d | Q(B) = {(b1), (b4)} | Wrong attribute name — quotient schema is (A), not (B).
explain: Quotient schema = {A, B} − {B} = (A).
- a1 → {b1, b2, b4} ⊇ {b1, b4} ✓.
- a2 → {b1, b3, b4} ⊇ {b1, b4} ✓.
- a3 → {b1, b2, b3, b4} ⊇ {b1, b4} ✓.
- a4 → {b1, b3} (misses b4) ✗.
- Result: {(a1), (a2), (a3)}.
trap: Always compute the quotient schema first as attrs(dividend) − attrs(divisor).
```

### Q33 · Composite Division: r(A, B, C, D, E) ÷ s(D, E)
```quiz
q: Given r(A, B, C, D, E) = {(α,a,α,a,1), (α,a,γ,a,1), (α,a,γ,b,1), (β,a,γ,a,1), (β,a,γ,b,3), (γ,a,γ,a,1), (γ,a,γ,b,1), (γ,a,β,b,1)} and s(D, E) = {(a,1), (b,1)}, what is r ÷ s?
a | {(α, a, γ), (β, a, γ), (γ, a, γ)} | (β, a, γ) pairs with (b, 3), NOT (b, 1)!
*b | {(α, a, γ), (γ, a, γ)} | Correct! Only those two (A,B,C) triples pair with both (a,1) and (b,1).
c | {(α, a, γ)} | Misses (γ, a, γ), which appears with both (a,1) and (b,1).
d | {(α, a, α), (α, a, γ), (γ, a, γ), (γ, a, β)} | (α,a,α) lacks (b,1) and (γ,a,β) lacks (a,1).
explain: Quotient schema = {A,B,C,D,E} − {D,E} = (A, B, C). Check all 5 distinct (A,B,C) candidates:
- (α, a, α) → {(a, 1)} ✗ (missing (b, 1)).
- (α, a, γ) → {(a, 1), (b, 1)} ✓.
- (β, a, γ) → {(a, 1), (b, 3)} ✗ (missing (b, 1)).
- (γ, a, γ) → {(a, 1), (b, 1)} ✓.
- (γ, a, β) → {(b, 1)} ✗ (missing (a, 1)).
- Result: {(α, a, γ), (γ, a, γ)} (2 rows).
trap: Match complete (D, E) divisor tuples as indivisible units — do not test column D and column E independently.
```

### Q34 · Invalid Division Check: r1(a, b) ÷ r2(b, c)
```quiz
q: Given r1(a, b) and r2(b, c) = {(1,1), (2,1), (4,1), (1,2), (3,2)}, what is the result of r1 ÷ r2?
a | Empty set ∅ | Not merely empty — the expression is schema-INVALID!
b | Schema Q(a) containing values paired with b ∈ {1,2,3,4} | Ignores attribute c, which violates Q × r2 ⊆ r1.
*c | Invalid operation (undefined) | Correct! Attribute c ∈ attrs(r2) is absent from attrs(r1), so no schema Q satisfies Q × r2 ⊆ r1.
d | Schema Q(a, c) | Then Q × r2 would have schema (a, b, c, c), impossible as a subset of r1(a, b).
explain: Division requires Q × r2 ⊆ r1, so every attribute of r2 MUST already belong to r1.
- Here attrs(r2) = {b, c} and attrs(r1) = {a, b}.
- Because c ∉ {a, b}, no relation schema Q exists with attrs(Q) ∪ attrs(r2) = attrs(r1).
trap: Distinguish "valid division returning empty set ∅" from "schema-invalid undefined division".
```

### Q35 · Invalid Division Check: R(A, B) ÷ S(A, B) & Schema Rule
```quiz
q: Why is R(A, B) ÷ S(A, B) invalid, and what is the necessary attribute relationship between R and S for R ÷ S to be defined?
a | Invalid because R and S must be disjoint; requires attrs(R) ∩ attrs(S) = ∅ | Opposite! R and S MUST overlap completely on attrs(S).
b | In fact valid and returns a boolean table | Standard relational algebra has no 0-attribute boolean quotient schema.
*c | Invalid because attrs(R) − attrs(S) = ∅ leaves no attributes for Q; requires attrs(S) ⊂ attrs(R) (proper subset) | Correct! And for R(A,B,C,D) ÷ S(B,D) = Q(A,C), all three schemas are distinct.
d | Requires attrs(S) ⊆ attrs(R) (non-proper allowed) | Allowing equality leaves Q with zero attributes.
explain: For R ÷ S = Q to have a valid non-empty schema AND satisfy Q × S ⊆ R:
- attrs(S) must be a **proper subset** of attrs(R) (equivalently attrs(R) ⊃ attrs(S)), with attrs(S) ≠ ∅.
- Then attrs(Q) = attrs(R) − attrs(S) is non-empty, and none of R, S, Q share the same schema.
trap: Remember the strict symbol ⊂ (proper subset), NOT ⊆!
```

### Q36 · Perspective-2 Check: Re-verifying A(sno, pno) ÷ B2(pno)
```quiz
q: Under Perspective 2 ("R(x, y) ÷ S(y) returns every x whose paired y-values in R contain all y-values in S"), which statement accurately characterizes A(sno, pno) ÷ B2(pno) where B2 = {p2, p4}?
a | s2 is included because it shares at least one part (p2) with B2 | Perspective 2 requires ALL values in B2, not "at least one".
b | s1 is excluded because it has parts p1 and p3 that are not in B2 | Containing extra y-values beyond B2 is completely allowed.
*c | s1 and s4 are included because {p1,p2,p3,p4} ⊇ {p2,p4} and {p2,p4} ⊇ {p2,p4} | Correct! Both supersets contain every tuple of B2.
d | Only s4 is included because its part set equals B2 exactly | Division tests ⊇ (contains all of B2), NOT = (exact equality).
explain: Group A by sno and test whether each part set is a superset of B2 = {p2, p4}:
- s1: {p1, p2, p3, p4} ⊇ {p2, p4} ✓.
- s2: {p1, p2} ⊉ {p2, p4} ✗.
- s3: {p2} ⊉ {p2, p4} ✗.
- s4: {p2, p4} ⊇ {p2, p4} ✓.
- Matches Perspective 1 result {(s1), (s4)} exactly!
trap: Division encodes universal quantification ("for ALL y in S"), never "ONLY y in S" or "SOME y in S".
```


### Q37 · Invalid Division Check (`r₁(a,b)` & `r₂(b,c)`)
```quiz
q: Given r₁(a, b) and r₂(b, c), which division expression is valid?
a | r₁ ÷ r₂ only | {b, c} ⊄ {a, b} — invalid!
b | r₂ ÷ r₁ only | {a, b} ⊄ {b, c} — invalid!
c | Both are valid | Neither schema is a subset of the other!
*d | Neither r₁ ÷ r₂ nor r₂ ÷ r₁ is valid | Correct! Division requires ∅ ⊂ attrs(divisor) ⊂ attrs(dividend).
explain: Schema `r₁` has `{a, b}` and `r₂` has `{b, c}`. Because `c ∉ {a, b}` and `a ∉ {b, c}`, **neither** schema is a subset of the other — so **both** divisions are invalid.
trap: Sharing one column (`b`) is NOT enough for division (it works for natural join, NOT division!).
```

### Q38 · General Schema of Division (`R(A,B,C,D) ÷ S(A,C)`)
```quiz
q: What is the output schema of R(A, B, C, D) ÷ S(A, C)?
a | Q(A, C) | Division removes the divisor's attributes, it doesn't keep them!
*b | Q(B, D) | Correct! attrs(R) − attrs(S) = {B, D}, containing pairs (b, d) paired with EVERY (a, c) in S.
c | Q(A, B, C, D) | That's the dividend schema, not the quotient schema.
explain: By the general rule `R₁(A ∪ B) ÷ R₂(B) = Q(A)`, here `attrs(R) − attrs(S) = {B, D}` — returning every `(b, d)` tuple that pairs with every `(a, c)` tuple in `S` inside `R`.
trap: Divisor columns do not have to be contiguous or sit at the right end of `R`!
```

### Q39 · Division Drills (`A÷B₃`, `R÷S`, `R÷T`, `r÷s`)
```quiz
q: For R(A, B) with S(A) = {a1, a2, a3} and T(B) = {b1, b4}, where a1, a2, a3 each pair with b1 & b4 (and only a2↔b2, a2↔b3, a3↔b3, a4↔b1), what are (R ÷ S, R ÷ T)?
a | ({b1}, {a1, a2}) | Check b4 too — a1, a2, and a3 ALL pair with b4!
*b | ({b1, b4}, {a1, a2, a3}) | Correct! Both b1 and b4 pair with all 3 of S; a1, a2, a3 each pair with both b1 and b4 (a4 lacks b4!).
c | ({b1, b4}, {a1, a2, a3, a4}) | a4 does NOT pair with b4!
explain: `R ÷ S` keeps `B`-values paired with `{a1, a2, a3}` → `{b1, b4}`. `R ÷ T` keeps `A`-values paired with `{b1, b4}` → `{a1, a2, a3}` (`a4` misses `b4`).
trap: Always check **every** single value of the divisor!
```

### Q40 · Inverse of Cross Product (`(R × S) ÷ S`)
```quiz
q: For any two non-empty relations R and S with disjoint attribute schemas, what are ((R × S) ÷ S, (R × S) ÷ R)?
*a | (R, S) | Correct! Division is literally the inverse/opposite of Cartesian product!
b | (R × S, R × S) | Dividing cancels the divisor's columns and restores the other relation!
c | (∅, ∅) | Every row of R is paired with every row of S inside R × S, so all of R survives!
explain: Because `R × S` pairs **every** tuple of `R` with **every** tuple of `S`, dividing by `S` extracts every tuple of `R` (`(R × S) ÷ S = R`), and dividing by `R` extracts every tuple of `S` (`(R × S) ÷ R = S`).
trap: Assumes `R` and `S` are non-empty and share no attribute names!
```

### Q41 · T/F Maximality Law 1 & 2 (`Y × S ⊆ R`)
```quiz
q: Evaluate both statements for R ÷ S = Q: (S1) "Q × S ⊆ R" · (S2) "If Y is ANY relation with Y × S ⊆ R, then Y = R ÷ S."
a | S1: True · S2: True | S2 fails when Y is a smaller (non-maximal) subset of Q!
*b | S1: True · S2: False | Correct! Y must be the LARGEST relation satisfying Y × S ⊆ R to equal R ÷ S!
c | S1: False · S2: False | S1 is literally the core definition of division!
explain: `Q = R ÷ S` satisfies `Q × S ⊆ R` (**S1 True**). However, *any* subset `Y ⊂ Q` (including `Y = ∅`!) also satisfies `Y × S ⊆ R` without equaling `Q` (**S2 False**). Adding **"largest"** makes `S2` True!
trap: Never drop the word **largest** (maximal) from the definition of division!
```

### Q42 · T/F Maximality Law 3 ("Largest Relation")
```quiz
q: True or False: If Y is the LARGEST relation on attrs(R) − attrs(S) such that Y × S ⊆ R, then Y = R ÷ S.
*a | True | Correct! Maximality uniquely characterizes the division quotient!
b | False | By definition, R ÷ S is literally the largest relation whose product with S is contained in R.
explain: Because `Q × S ⊆ R` holds for the union of all valid `Y`s, the largest such relation exists uniquely and equals `R ÷ S`.
```

### Q43 · HW 1 — `R(A, B, C)` Divided by `S1, S2, S3`
```quiz
q: R(A,B,C) = {(0,0,2),(0,0,3),(0,1,2),(0,1,3),(0,1,4),(1,0,3),(1,1,2),(1,1,4)}. S1 = {(2)}, S2 = {(2),(3)}, S3 = {(2),(3),(4)}. Which statement is TRUE?
*a | (0, 1) is in R ÷ S3 | Correct! (0,1) pairs with 2, 3, AND 4 in R, so R ÷ S3 = {(0,1)}.
b | (0, 0) is not in R ÷ S2 | False! (0,0) pairs with BOTH 2 and 3, so (0,0) IS in R ÷ S2!
c | (1, 0) is in R ÷ S3 | False! (1,0) pairs only with 3 (misses 2 and 4).
d | (1, 1) is in R ÷ S2 | False! (1,1) pairs with 2 and 4 (misses 3!).
explain: Compute all three quotients:
- `R ÷ S1` (has `2`): `{(0,0), (0,1), (1,1)}`
- `R ÷ S2` (has `2` and `3`): `{(0,0), (0,1)}` (`(1,1)` lacks `3`!)
- `R ÷ S3` (has `2, 3, 4`): **`{(0,1)}`** → option **(a)** is TRUE!
trap: Notice `(1,1)` has `2` and `4` — hasty readers miss that it lacks `3`!
```

### Q44 · GATE CSE 2017 Set 1 · Q46 (`CR(StudentName, CourseName)`)
```quiz
q: On CR(StudentName, CourseName) with SA:{CA,CB,CC}, SB:{CB,CC}, SC:{CA,CB,CC}, SD:{CA,CB,CC,CD}, SE:{CD,CA,CB}, SF:{CA,CB,CC}, run T₁ ← π_{CourseName}(σ_{StudentName='SA'}(CR)) and T₂ ← CR ÷ T₁. How many rows are in T₂?
a | 3 | Don't forget SA took every course taken by SA!
*b | 4 | Correct! T₁ = {CA, CB, CC}, so T₂ = {SA, SC, SD, SF} = 4 rows!
c | 5 | SB lacks CA (and SE lacks CC).
d | 1 | Division allows supersets — SD qualifies with {CA, CB, CC, CD}!
explain: `T₁ = {CA, CB, CC}`. Every student whose course set is a superset of `{CA, CB, CC}` belongs to `T₂`:
- `SA` ✓ · `SB` ✗ (misses `CA`) · `SC` ✓ · `SD` ✓ (superset with `CD`) · `SE` ✗ (misses `CC`) · `SF` ✓
- Total: **`{SA, SC, SD, SF}` = `4` rows**.
trap: Both `SA` itself and `SD` (who took an extra course `CD`) belong in `T₂`!
```
