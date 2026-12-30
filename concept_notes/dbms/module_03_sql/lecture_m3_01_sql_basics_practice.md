## 1. SQL Foundations, Sub-Languages & Bag Semantics

### Q1 · SQL Sub-Languages: DDL vs DML
```quiz
q: Which SQL sub-language focuses on retrieving, inserting, deleting, and modifying rows inside tables (and carries the highest weightage for GATE)?
a | DDL (Data Definition Language) | Incorrect — DDL manages schema definitions, integrity constraints, and views, not row retrieval.
*b | DML (Data Manipulation Language) | Correct! DML covers querying and modifying data (tuples) inside relations.
c | Pure Relational Algebra | Incorrect — Relational Algebra is a formal procedural query model, not an SQL sub-language.
d | Tuple Relational Calculus | Incorrect — TRC is a theoretical declarative calculus over the pure relational model.
explain: SQL is divided into two main sub-languages in this lecture:
- [[DDL]] handles schema-level definitions (CREATE TABLE, DROP TABLE, integrity constraints, views, user/security administration).
- [[DML]] handles data-level operations: posing retrieval queries (SELECT) and inserting, deleting, and modifying tuples.
trap: In GATE CSE, DML retrieval queries are heavily tested compared to DDL syntax.
```

### Q2 · Pure Relational Model vs Practical SQL
```quiz
q: Which statement accurately contrasts the pure Relational Model (RA, TRC, DRC) with practical SQL (by default)?
a | Both forbid duplicate tuples and require at least one Candidate Key. | Incorrect — SQL allows duplicates and does not require any PK, CK, or SK.
b | Pure Relational Model allows NULLs in every column; SQL forbids NULLs. | Incorrect — it is the reverse: pure Relational Model forbids NULLs (except outer joins), while SQL allows them.
*c | Pure Relational Model treats tables as sets (no duplicates, ∃1 PK, ∃ CK); SQL treats tables as multisets (bags) where duplicates, NULLs, and keyless tables are allowed. | Correct! SQL is a practical language that relaxes pure set-model constraints unless you declare a key or DISTINCT.
d | SQL enforces set semantics automatically unless the user writes ALL. | Incorrect — SQL defaults to bag semantics; DISTINCT opts into set semantics.
explain: The theoretical side (Relational Algebra, TRC, DRC) obeys the pure [[Relational Model]]:
- Every table is a set of unique [[Tuple]]s (no two rows identical), has no [[NULL]]s (except outer joins), and has exactly one [[Primary Key|PK]] and at least one [[Candidate Key|CK]].
- Practical SQL treats every table as a multiset (bag), permits [[NULL]]s, and makes [[Primary Key|PK]] / [[Candidate Key|CK]] / [[Superkey|SK]] optional.
trap: Declaring a Primary Key in SQL restores NOT NULL (Entity Integrity) and UNIQUE (no duplicate rows) on that table.
```

### Q3 · Multiset (Bag) Equality Check
```quiz
q: Which pair represents the SAME multiset (bag)?
a | {1, 2, 2} and {1, 2} | Incorrect — element 2 has multiplicity 2 vs 1 (3 elements vs 2 elements).
b | {a, b, b} and {a, a, b} | Incorrect — counts differ: a appears 1 vs 2 times, b appears 2 vs 1 times.
c | {1, 2, 1, 2} and {1, 2, 2} | Incorrect — 1 appears twice on the left and once on the right.
*d | {a, b, b} and {b, a, b} | Correct! Both multisets are unordered and contain exactly one 'a' and two 'b's.
explain: A multiset (bag) ignores element order just like a set, but counts of duplicates are significant.
- {1, 2, 2} = {1, 2} holds only for sets, not multisets.
- {1, 2, 1, 2} = {2, 2, 1, 1} (two 1s and two 2s), whereas {1, 2, 2} has only one 1.
- {a, b, b} and {b, a, b} both have multiplicity(a) = 1 and multiplicity(b) = 2.
trap: Unordered does NOT mean duplicates collapse — check the exact frequency of every element.
```

### Q4 · Why SQL Allows Duplicate Tuples
```quiz
q: Why does SQL allow tables and query results to contain duplicate tuples?
a | Only because relational databases cannot detect identical rows mathematically. | Incorrect — databases can deduplicate rows using DISTINCT, sorting, or hashing; it is simply costly.
*b | Duplicate elimination is expensive, users may want to see multiplicities (e.g., age distributions), and aggregate functions usually should include all copies. | Correct! These are all three reasons SQL defaults to bag semantics.
c | Because SQL is strictly case-sensitive on table identifiers. | Incorrect — SQL is case-insensitive on identifiers, and case sensitivity is unrelated to duplicates.
d | Because Primary Keys are impossible to define in SQL. | Incorrect — SQL fully supports Primary Keys via DDL constraints.
explain: SQL permits duplicate rows for three practical reasons:
- Eliminating duplicates requires sorting or hashing, which is expensive.
- Real-world users often want duplicates preserved (e.g., 4 students' test marks: 10, 10, 2, 2, or user age distributions).
- Aggregate functions typically operate over every row rather than only unique values.
trap: If a user needs set semantics on a query result, SQL provides the explicit DISTINCT keyword.
```

### Q5 · SQL Case Insensitivity & Quoted Strings
```quiz
q: Which statement about case sensitivity in SQL is TRUE?
a | Keywords must be uppercase, while table names are case-sensitive. | Incorrect — SQL keywords, table names, column names, and aliases are all case-insensitive.
b | 'FROM' and 'from' evaluate to the exact same string literal. | Incorrect — inside quotes, SQL IS case-sensitive, so 'FROM' ≠ 'from'.
*c | Keywords, attribute names, relation names, and aliases are case-insensitive (WHERE = where = wheRE), but string literals inside quotes are case-sensitive ('FROM' ≠ 'from'). | Correct! Only quoted string literals distinguish letter case.
d | The quoted literal 'FROM' is treated identically to the SQL keyword FROM. | Incorrect — neither 'FROM' nor 'from' is the keyword FROM; quotes denote character strings.
explain: SQL treats keywords (e.g., FROM, From, WHERE, where, as, As, aS), [[Relation]] names, [[Attribute]] names, and aliases as case-insensitive.
- Writing keywords in ALL CAPS is purely a readability convention.
- Inside quotes, character case matters strictly: 'FROM' and 'from' are distinct string values, and neither acts as the FROM keyword.
trap: Watch WHERE name = 'Jones' vs WHERE name = 'jones' — case matters inside the quotes!
```

### Q6 · Primary Key Integrity Rules in SQL
```quiz
q: If attribute pair AB is declared as a Primary Key in SQL, which two constraints hold automatically?
a | A may be NULL if B is non-NULL, and AB may repeat at most twice. | Incorrect — no part of a composite PK may be NULL, and AB cannot repeat at all.
*b | Neither A nor B can be NULL (Entity Integrity), and no duplicate tuples can share the same AB value (Key Integrity). | Correct! Both NOT NULL on every PK attribute and UNIQUE on AB are enforced.
c | Only the combination (A, B) cannot be all-NULL; individual columns may be NULL. | Incorrect — Entity Integrity forbids NULL in ANY attribute belonging to a Primary Key.
d | AB must be the only column pair in the table. | Incorrect — a table may have additional non-key attributes.
explain: When AB is declared as the [[Primary Key]] in SQL:
- [[Entity Integrity]] rule: neither A nor B can hold [[NULL]].
- Key Integrity rule: AB is UNIQUE across all rows, so the [[Relation]] contains no duplicate tuples.
trap: Remember that SQL forces PK columns to be NOT NULL even if you forget to write NOT NULL separately.
```

### Q7 · Read-Only Behavior of SELECT Queries
```quiz
q: What happens to the stored Students table on disk when you run SELECT * FROM Students S;?
a | It removes all non-projected columns permanently from disk. | Incorrect — SELECT never alters the stored schema or rows.
b | It permanently renames the stored table Students to S. | Incorrect — S is only a temporary range variable for that query.
*c | The original database table on disk does NOT change; query output is produced in memory. | Correct! Data retrieval queries are strictly read-only.
d | It sorts and deduplicates the stored table on the hard drive. | Incorrect — SELECT neither sorts nor mutates stored data.
explain: A SQL retrieval query (SELECT) only reads the stored [[Relation]] from disk and produces a result table in main memory.
- The original table on the hard drive remains completely unchanged.
- Modifying stored tables requires DML update statements (INSERT, UPDATE, DELETE) or DDL commands.
```

## 2. Basic SFW Queries, Key-Based Duplicates & Conceptual Evaluation

### Q8 · Mandatory vs Optional Clauses in Basic SQL
```quiz
q: In a basic SELECT–FROM–WHERE SQL query, which clauses are mandatory?
a | SELECT, FROM, and WHERE are all mandatory. | Incorrect — WHERE is optional (e.g., SELECT * FROM User;).
*b | SELECT and FROM are mandatory; WHERE and DISTINCT are optional. | Correct! Every basic SQL query requires SELECT and FROM, while WHERE and DISTINCT are optional.
c | Only SELECT is mandatory. | Incorrect — a basic relational retrieval query requires FROM to specify input relations.
d | SELECT, DISTINCT, and FROM are mandatory. | Incorrect — DISTINCT is optional; omitting it preserves bag semantics.
explain: The basic SFW (SPJ) query form is SELECT [DISTINCT] select-list FROM from-list WHERE qualification.
- SELECT and FROM are mandatory in every basic SQL table query.
- WHERE (tuple filter) and DISTINCT (final duplicate elimination) are optional.
trap: Historical naming quirk — SELECT performs projection (π), while WHERE performs selection (σ)!
```

### Q9 · Bag Equivalence Test: SELECT A, D With Base-Table PKs
```quiz
q: Given tables R(A, B) with Primary Key A and S(C, D) with Primary Key C (no NULLs), can SELECT A, D FROM R, S WHERE (A > 10) AND (C ≤ 5); produce duplicate tuples?
*a | Yes — it can produce duplicates, so it is NOT strictly equivalent to π(A, D)(σ((A > 10) ∧ (C ≤ 5))(R × S)). | Correct! D is not a key of S, so different C values (≤ 5) can share the same D value and repeat (A, D).
b | No — because both R and S have Primary Keys, the output is always a set. | Incorrect — projecting non-key D destroys uniqueness from S.
c | No — because the WHERE clause restricts A > 10 and C ≤ 5. | Incorrect — range filters still allow multiple rows with A = 11 and C = 3, 4.
d | Yes — only because R and S may contain NULLs. | Incorrect — duplicates occur even with zero NULLs!
explain: Let R contain a row with A = 11 (and any B, e.g., B = 3), and let S contain rows (C = 3, D = 2) and (C = 4, D = 2).
- Both joined tuples (11, 3, 3, 2) and (11, 3, 4, 2) satisfy (A > 10) ∧ (C ≤ 5).
- Projecting (A, D) yields (11, 2) twice!
- Pure Relational Algebra removes duplicates and returns (11, 2) once; SQL without DISTINCT keeps both copies.
trap: Having PKs in both input tables never guarantees duplicate-free output when a non-key column like D replaces the key C.
```

### Q10 · Bag Equivalence Test: SELECT A, C With Base-Table PKs
```quiz
q: Given R(A, B) with Primary Key A and S(C, D) with Primary Key C (assume no NULLs), is SELECT A, C FROM R, S WHERE (A > 10) AND (C ≤ 5); strictly equivalent to π(A, C)(σ((A > 10) ∧ (C ≤ 5))(R × S))?
a | No — Cartesian products always generate duplicate rows. | Incorrect — if both A and C are unique in their own tables, every (A, C) pair in R × S is unique.
*b | Yes — (A, C) is a Primary Key (unique) of R × S, so no duplicate (A, C) tuples can exist. | Correct! With no NULLs, projecting (A, C) produces identical results in bag SQL and set RA.
c | No — unless C is also a Foreign Key referencing A. | Incorrect — no foreign key is needed for uniqueness of (A, C) in R × S.
d | No — WHERE (A > 10) creates duplicate A values. | Incorrect — filtering rows never introduces new duplicates.
explain: Since A is unique in R (PK) and C is unique in S (PK), combining every row of R with every row of S produces strictly distinct (A, C) pairs.
- With no [[NULL]]s, the query outputs zero duplicate tuples even without DISTINCT.
- Therefore SQL bag semantics and pure RA set semantics coincide exactly for SELECT A, C.
trap: Compare Q9 (SELECT A, D → can duplicate!) with Q10 (SELECT A, C → cannot duplicate!).
```

### Q11 · Conceptual Evaluation: Students × Enrolled (Example 1)
```quiz
q: Given Students = {(53666, Jones, jones@cs, 18, 3.4), (53688, Smith, smith@ee, 18, 3.2)} and Enrolled = {(53831, Carnatic101, C), (53831, Reggae203, B), (53650, Topology112, A), (53666, History105, B)}, how many rows are formed in Step 1 (cross product), and what is the final output of SELECT S.name, E.cid FROM Students S, Enrolled E WHERE S.sid = E.sid AND E.grade = 'B';?
a | 6 cross-product rows; output (Jones, Reggae203) | Incorrect — 2 × 4 = 8 rows, and Jones's sid is 53666, not 53831.
*b | 8 cross-product rows; output (Jones, History105) | Correct! 2 × 4 = 8 rows in Step 1; only row (53666, Jones, ..., 53666, History105, B) passes both predicates.
c | 8 cross-product rows; output (Jones, History105) and (Smith, Reggae203) | Incorrect — Smith has sid 53688, which does not match 53831.
d | 4 cross-product rows; output (Jones, History105) | Incorrect — cross product multiplies cardinalities: 2 × 4 = 8 rows.
explain: Trace the 3 conceptual steps:
- Step 1 (FROM): Students (2 rows) × Enrolled (4 rows) = 8 rows.
- Step 2 (WHERE): 4 rows have E.grade = 'B' (Reggae203 and History105 paired with both Jones and Smith). Only 1 row also satisfies S.sid = E.sid: (53666, Jones, jones@cs, 18, 3.4, 53666, History105, B).
- Step 3 (SELECT): keep only S.name and E.cid → (Jones, History105).
trap: The cross-product slide contains a typo printing E.sid = 53832 in row 2 instead of 53831, though the answer is unaffected.
```

### Q12 · Conceptual Evaluation: Sailors, Reserves & Boats (Example 2)
```quiz
q: Given Sailors = {(22, Dustin, 7, 45.0), (31, Lubber, 8, 55.5), (95, Bob, 3, 63.5)} and Reserves = {(22, 101, 10/10/96), (95, 103, 11/12/96)} (plus Boats with 4 rows), what does SELECT sname FROM Sailors, Reserves WHERE Sailors.sid = Reserves.sid AND bid = 103; return?
a | Dustin | Incorrect — Dustin (sid 22) reserved boat 101, not 103.
b | Lubber | Incorrect — Lubber (sid 31) has no reservation in Reserves.
*c | Bob | Correct! Only Bob (sid 95) satisfies both Sailors.sid = Reserves.sid and bid = 103.
d | Empty result | Incorrect — row (95, Bob, 3, 63.5, 95, 103, 11/12/96) matches both predicates.
explain: Trace conceptual evaluation (Boats is not referenced in FROM):
- Step 1 (FROM): Sailors (3 rows) × Reserves (2 rows) = 6 rows.
- Step 2 (WHERE): bid = 103 keeps the 3 rows paired with (95, 103, 11/12/96); Sailors.sid = Reserves.sid keeps only (95, Bob, 3, 63.5, 95, 103, 11/12/96).
- Step 3 (SELECT): project sname → Bob (1 row).
trap: The cross-product slide accidentally prints Reserves.sid = 58 in rows 2 and 4 instead of 95 (leftover from R3).
```

### Q13 · Set vs Bag Count on Member(uid, gid)
```quiz
q: Given the 7-row Member(uid, gid) table: (142, dps), (123, gov), (857, abc), (857, gov), (456, abc), (456, gov), (456, gov) — how many tuples do (i) π(gid)(Member), (ii) SELECT gid FROM Member;, and (iii) SELECT DISTINCT gid FROM Member; return respectively?
a | 3, 6, 3 | Incorrect — Member has 7 rows (including two identical (456, gov) rows), so SELECT gid returns 7, not 6.
*b | 3, 7, 3 | Correct! Pure RA and DISTINCT return 3 unique groups (dps, gov, abc); default SQL keeps all 7 rows (gov ×4, abc ×2, dps ×1).
c | 7, 7, 3 | Incorrect — pure Relational Algebra π(gid) uses set semantics and collapses duplicates to 3.
d | 3, 7, 6 | Incorrect — DISTINCT removes ALL duplicates, reducing 7 rows to 3 unique values.
explain: Notice Member itself contains a duplicate tuple (456, gov) appearing twice:
- (i) Pure Relational Algebra π(gid)(Member) = {dps, gov, abc} → 3 tuples.
- (ii) SQL SELECT gid FROM Member; (bag semantics) = dps, gov, abc, gov, abc, gov, gov → 7 tuples.
- (iii) SQL SELECT DISTINCT gid FROM Member; (set semantics) = dps, gov, abc → 3 tuples.
trap: Do not miss the duplicate row (456, gov) inside the input table — SQL allows duplicate rows in base tables too!
```

### Q14 · Declarative SQL vs Conceptual & Actual Evaluation
```quiz
q: Why does teaching the evaluation order (1. FROM → 2. WHERE → 3. SELECT → 4. DISTINCT) NOT contradict the claim that SQL is declarative?
a | Because every commercial DBMS actually builds the full R × S Cartesian product on disk before filtering. | Incorrect — building the full cross product first is usually the least efficient strategy!
*b | Because FROM → WHERE → SELECT → DISTINCT is only a conceptual semantic model showing what the output is; the DBMS converts SQL into optimized Extended Relational Algebra (Q₁ ≡ Q₂ ≡ Q₃) to run faster. | Correct! Conceptual evaluation defines meaning; query optimization chooses the actual fast plan.
c | Because SQL is secretly a procedural language just like C and Java. | Incorrect — SQL is declarative; the user never writes physical execution steps.
d | Because Relational Algebra has no concept of query efficiency. | Incorrect — procedural Relational Algebra *does* distinguish efficient vs inefficient plans.
explain: Actual execution inside an RDBMS follows:
- SQL Q₁ → converted to Extended Relational Algebra Q₂ (e.g., π(S.name, E.cid)(S ⋈(c) E)) → rewritten by the query optimizer to Q₃ (e.g., π(S.name, cid)(S ⋈ σ(grade='B')(E))).
- All three are equivalent (Q₁ ≡ Q₂ ≡ Q₃) and yield the exact same answer, while Q₃ avoids materializing huge intermediate products.
trap: Reading/writing order (FROM → WHERE → SELECT) is a semantic aid for humans, NOT an instruction forcing the DBMS to run slowly.
```

### Q15 · Sailors Q1: Reserved Boat 103 (S4 and R3)
```quiz
q: Using S4 = {(22, dustin, 7, 45.0), (31, lubber, 8, 55.5), (58, rusty, 10, 35.0)} and R3 = {(22, 101, 10/10/96), (58, 103, 11/12/96)}, what query finds the names of sailors who have reserved boat number 103, and what are (conceptual S4 × R3 rows, final output)?
*a | SELECT S.sname FROM Sailors S, Reserves R WHERE S.sid = R.sid AND R.bid = 103; → (6 rows, rusty) | Correct! 3 × 2 = 6 rows in S4 × R3; only (58, rusty, ..., 58, 103, ...) passes, yielding rusty.
b | SELECT S.sname FROM Sailors S, Reserves R WHERE S.sid = R.sid AND R.bid = 103; → (5 rows, rusty) | Incorrect — 3 × 2 = 6 rows in S4 × R3, not 5.
c | SELECT S.sname FROM Sailors S, Boats B WHERE B.bid = 103; → (12 rows, rusty) | Incorrect — joining Sailors with Boats without Reserves cannot tell who reserved boat 103.
d | SELECT S.sname FROM Sailors S WHERE S.bid = 103; → (3 rows, dustin) | Incorrect — bid is not an attribute of Sailors.
explain: Trace both ways:
- Conceptual Evaluation: S4 × R3 gives 3 × 2 = 6 rows. Predicate R.bid = 103 eliminates rows 1, 3, 5; predicate S.sid = R.sid eliminates rows 2, 4; row 6 survives → projects sname = rusty.
- Efficient Execution: filter R.bid = 103 FIRST (leaves only (58, 103, 11/12/96)), natural join on sid with S4 (matches 58 → rusty), then project sname.
trap: Remember the Boats table is NOT needed here because bid = 103 already lives in Reserves!
```

### Q16 · Sailors Q15 (Without DISTINCT) on Instance S3
```quiz
q: Given Sailors S3 (10 rows): (22, Dustin, 7, 45.0), (29, Brutus, 1, 33.0), (31, Lubber, 8, 55.5), (32, Andy, 8, 25.5), (58, Rusty, 10, 35.0), (64, Horatio, 7, 35.0), (71, Zorba, 10, 16.0), (74, Horatio, 9, 35.0), (85, Art, 3, 25.5), (95, Bob, 3, 63.5) — how many tuples does SELECT S.sname, S.age FROM Sailors S; return?
a | 8 | Incorrect — SQL keeps all rows unless DISTINCT is specified.
b | 9 | Incorrect — 9 is the result WITH DISTINCT; without DISTINCT, (Horatio, 35.0) appears twice.
*c | 10 | Correct! Without DISTINCT, SQL emits one pair (sname, age) for every row in S3, including two copies of (Horatio, 35.0).
d | 1 | Incorrect — projection does not collapse rows to a single tuple.
explain: Both sid = 64 (rating 7) and sid = 74 (rating 9) have sname = Horatio and age = 35.0.
- Because DISTINCT is omitted, SQL returns a multiset of all 10 projected pairs, containing (Horatio, 35.0) twice.
trap: S.sid being a Primary Key does NOT prevent duplicates once S.sid is excluded from the SELECT list!
```

### Q17 · Sailors Q15 (With DISTINCT) on Instance S3
```quiz
q: On the exact same 10-row Sailors S3 instance as Q16, how many tuples does SELECT DISTINCT S.sname, S.age FROM Sailors S; return?
a | 7 | Incorrect — only rows matching on ALL projected attributes are eliminated.
b | 8 | Incorrect — Andy (25.5) and Art (25.5) differ on sname, and Rusty (35.0) differs from Horatio (35.0).
*c | 9 | Correct! DISTINCT collapses only the two identical (Horatio, 35.0) tuples into one, leaving 9 rows.
d | 10 | Incorrect — (Horatio, 35.0) appears twice, so DISTINCT removes 1 duplicate copy.
explain: DISTINCT evaluates the **whole tuple** (sname, age) in the final output multiset:
- (Horatio, 35.0) appears twice (from sid = 64 and sid = 74) → collapsed to 1 row.
- (Andy, 25.5) and (Art, 25.5) share age 25.5 but have different names → BOTH stay.
- (Rusty, 35.0) and (Horatio, 35.0) share age 35.0 but have different names → BOTH stay.
- Total output = 10 − 1 = 9 tuples.
trap: DISTINCT never deduplicates a single column independently of the other columns in SELECT.
```

### Q18 · Cross Product R × S With and Without DISTINCT
```quiz
q: Given R(A, B) = {(1, 2), (1, 3), (1, 4)} and S(C, D) = {(1, a), (2, b), (2, c)}, how many tuples do (i) SELECT A, C FROM R, S; and (ii) SELECT DISTINCT A, C FROM R, S; return respectively?
a | 3 and 2 | Incorrect — R × S produces 3 × 3 = 9 pairs before projection.
*b | 9 and 2 | Correct! Query (i) emits 3 × 3 = 9 rows; query (ii) collapses them to {(1, 1), (1, 2)} (2 rows).
c | 9 and 3 | Incorrect — the distinct values of C are {1, 2}, while A is always 1, giving only 2 distinct (A, C) pairs.
d | 6 and 2 | Incorrect — cross product multiplies sizes (3 × 3 = 9), it does not add them (3 + 3 = 6).
explain: R has 3 rows (all A = 1) and S has 3 rows (one C = 1, two C = 2):
- (i) Without DISTINCT: 3 × 3 = 9 rows — specifically three copies of (1, 1) and six copies of (1, 2).
- (ii) With DISTINCT: removes duplicate (A, C) pairs → returns exactly 2 rows: (1, 1) and (1, 2).
trap: Notice A takes only 1 value (1) and C takes 2 values (1, 2), so max distinct (A, C) tuples = 1 × 2 = 2.
```

### Q19 · Sailors Q11 & SQL Naming Inversion
```quiz
q: Which query answers Q11 ("Find all sailors with a rating above 7"), and which Relational Algebra operation does the SELECT clause implement?
a | SELECT * FROM Sailors WHERE rating ≥ 7; — SELECT implements selection (σ). | Incorrect — "above 7" is strictly > 7 (not ≥ 7), and SELECT implements projection (π).
*b | SELECT * FROM Sailors WHERE rating > 7; — SELECT implements projection (π), while WHERE implements selection (σ). | Correct! Strictly > 7 with * returning all columns, and SELECT corresponds to projection (π).
c | SELECT * FROM Sailors WHERE rating > 7; — SELECT implements selection (σ), while WHERE implements projection (π). | Incorrect — the names are inverted relative to Relational Algebra!
d | SELECT rating > 7 FROM Sailors; — SELECT filters rows matching rating > 7. | Incorrect — row filters belong in the WHERE clause, not SELECT.
explain: Q11 returns all attributes of Sailors with rating > 7:
- SELECT * FROM Sailors WHERE rating > 7; (equivalent to listing S.sid, S.sname, S.rating, S.age from Sailors AS S).
- Historical naming quirk: SELECT performs RA **projection (π)** (picking columns), whereas WHERE performs RA **selection (σ)** (picking rows).
trap: Always read "above 7" as strictly > 7, and remember SELECT ≠ σ!
```

### Q20 · Attribute Count of SELECT * Over a Cross Product
```quiz
q: Given relations R(A, B) and S(A, C, D), how many attributes (columns) are in the output of SELECT * FROM R, S;?
a | 4 (A, B, C, D) | Incorrect — 4 would be the degree of a Natural Join (R ⋈ S), NOT a comma cross product!
*b | 5 (R.A, B, S.A, C, D) | Correct! FROM R, S computes the Cartesian product R × S, so shared attribute A appears twice.
c | 3 (A, C, D) | Incorrect — * retains columns from BOTH tables in FROM.
d | 6 | Incorrect — degree(R × S) = degree(R) + degree(S) = 2 + 3 = 5.
explain: Comma-separated tables in FROM compute a [[Cartesian Product]], not a [[Natural Join]].
- [[Degree]] of R(A, B) = 2; [[Degree]] of S(A, C, D) = 3.
- [[Degree]] of R × S = 2 + 3 = 5 columns: R.A, B, S.A, C, D.
trap: Common GATE trap — never merge duplicate column names for SELECT * FROM R, S!
```

### Q21 · Single-Table Selection on Students (age = 18)
```quiz
q: Given Students = {(53666, Jones, jones@cs, 18, 3.4), (53688, Smith, smith@ee, 18, 3.2), (53777, White, white@cs, 19, 4.0)}, how many rows and columns does SELECT * FROM Students S WHERE S.age = 18; return?
a | 3 rows, 5 columns | Incorrect — White has age 19 and fails the WHERE filter.
b | 2 rows, 2 columns | Incorrect — SELECT * keeps all 5 columns of Students.
*c | 2 rows, 5 columns | Correct! Jones (53666) and Smith (53688) pass S.age = 18, and * returns all 5 attributes.
d | 2 rows, 1 column | Incorrect — * returns every column, not just sid or age.
explain: Trace FROM → WHERE → SELECT:
- FROM Students S gives 3 rows of degree 5.
- WHERE S.age = 18 keeps Jones (age 18) and Smith (age 18) and discards White (age 19).
- SELECT * keeps all 5 columns (sid, name, login, age, gpa).
trap: Notice the English phrase "Select students with age 18" corresponds to WHERE (σ), not the SELECT column list!
```

## 3. Range Variables, Aliases (`AS`) & Self-Joins

### Q22 · Minimal Qualification & Optional AS Keyword
```quiz
q: In Q1 ("Find the names of sailors who have reserved boat number 103"), which query is VALID and correctly qualifies only the ambiguous column?
a | SELECT sname FROM Sailors, Reserves WHERE sid = sid AND bid = 103; | Incorrect — unqualified sid is ambiguous because it appears in both Sailors and Reserves!
*b | SELECT sname FROM Sailors, Reserves WHERE Sailors.sid = Reserves.sid AND bid = 103; | Correct! Table names act as implicit range variables, and only sid needs qualification.
c | SELECT sname FROM Sailors S, Reserves R WHERE Sailors.sid = Reserves.sid AND bid = 103; | Incorrect — once aliases S and R are declared, original names Sailors and Reserves cannot be used.
d | SELECT S.sname FROM Sailors, Reserves WHERE S.sid = R.sid AND bid = 103; | Incorrect — S and R are undeclared in FROM.
explain: When each table appears once in FROM, table names serve implicitly as range variables, and AS is optional (Sailors AS S ≡ Sailors As S ≡ Sailors S).
- Only sid appears in both tables, so only sid must be qualified (Sailors.sid = Reserves.sid or S.sid = R.sid).
- sname (only in Sailors) and bid (only in Reserves) are unambiguous.
trap: You may use either the original table name OR its alias — never both for the same table occurrence!
```

### Q23 · The Alias-Lockout Error Check
```quiz
q: On Students(sid, name, login, age, gpa), which single query causes an ERROR in SQL?
a | SELECT name, login FROM Students; | Valid — single table, no aliases.
b | SELECT Students.name, Students.login FROM Students; | Valid — Students acts as an implicit range variable.
c | SELECT S.name, S.login FROM Students S; | Valid — consistently uses the declared alias S.
*d | SELECT Students.name, S.login FROM Students S; | Correct — this raises an ERROR! Alias S hides the original table name Students.
explain: Rule: once an explicit range variable (alias) is introduced for a table in the FROM clause, the original table name can NO longer be used as an implicit range variable in that query.
- SELECT name, login FROM Students S; is also valid (unqualified columns).
- Mixing Students.name and S.login fails because Students is out of scope once aliased to S.
trap: Even when a table appears only once, declaring alias S immediately disables Students.<col>.
```

### Q24 · Self-Join on Emp(empid, supervisor)
```quiz
q: Given Emp(empid, supervisor) with PK empid and rows (a, b), (b, c), (c, c), (d, c), which query finds the supervisor of the supervisor of 'a', and what is its output?
a | SELECT supervisor FROM Emp WHERE empid = 'a'; → b | Incorrect — that gives only the direct supervisor of 'a' (b), not the supervisor of b.
*b | SELECT E2.supervisor FROM Emp E1, Emp E2 WHERE E1.empid = 'a' AND E1.supervisor = E2.empid; → c | Correct! E1 matches ('a', 'b'), E2 matches ('b', 'c'), and E2.supervisor outputs 'c'.
c | SELECT E2.supervisor FROM Emp, Emp WHERE empid = 'a' AND supervisor = empid; → c | Incorrect — aliases are mandatory when the same table appears 2 or more times in FROM!
d | SELECT E2.supervisor FROM Emp E1, Emp E2 WHERE E1.empid = 'a' AND E1.empid = E2.supervisor; → d | Incorrect — that matches E2.supervisor = 'a', yielding an empty result instead of 'c'.
explain: Trace the hierarchy edges on Emp: a → b, b → c, d → c, and self-loop c → c.
- Supervisor of 'a' is 'b'; supervisor of 'b' is 'c'.
- Joining Emp with itself (2 occurrences) makes distinct aliases E1, E2 **mandatory**.
- E1 picks row ('a', 'b'), join condition E1.supervisor = E2.empid picks row ('b', 'c') in E2, and SELECT E2.supervisor outputs 'c'.
trap: Ignore the slide slip saying "more than two times" — aliases are mandatory whenever a table appears **2 or more times**!
```

### Q25 · Interpreting a Self-Join on Sailors
```quiz
q: What does the query SELECT x.sname, x.age, y.sname, y.age FROM Sailors x, Sailors y WHERE x.age > y.age; return?
a | All pairs of sailors who share the same age. | Incorrect — the predicate is strictly >, not =.
b | The single oldest sailor in the database. | Incorrect — it outputs every qualifying ordered pair (x, y), not just one row.
*c | All ordered pairs of sailors where the first sailor (x) is strictly older than the second sailor (y), showing both names and ages. | Correct! Two range variables x and y range independently over Sailors and keep pairs with x.age > y.age.
d | An error because a table cannot be joined with itself. | Incorrect — self-joins are completely legal when distinct range variables (x, y) are declared.
explain: Because Sailors appears twice in FROM with distinct aliases x and y, SQL conceptually forms Sailors × Sailors and keeps every tuple where x.age > y.age.
- For every such pair, it outputs x.sname, x.age, y.sname, y.age.
- Comparing two different rows of the same table is the classic use case for a self-join.
trap: Remember x and y range independently over ALL rows, and no row pairs with itself here because x.age > x.age is always false.
```

### Q26 · Sailor sids & Names Who Reserved at Least One Boat (+ Column Alias)
```quiz
q: Which statements are TRUE for (i) "Find sailor sids who have reserved at least one boat" and (ii) "Find sailor names who have reserved at least one boat" (with renamed output column header)?
a | Query (i) must join Sailors and Reserves; AS is required to rename column headers. | Incorrect — sid is already in Reserves (no join needed for (i)), and AS is optional for column aliases too.
*b | Query (i) needs only Reserves (add DISTINCT to avoid repeating sids across multiple boats); Query (ii) joins Sailors and Reserves, and SELECT sname AS Reserved_Sailors (or omitting AS) renames the output header. | Correct! Avoid unnecessary joins for (i), join for sname in (ii), and AS is optional for both table and column aliases.
c | Query (ii) needs only Reserves because sname is stored in Reserves. | Incorrect — Reserves has only (sid, bid, day); sname is in Sailors.
d | SELECT sname AS "Reserved Sailors" modifies the stored column name sname in the Sailors table permanently. | Incorrect — column aliases only change the header of the query's result table, never the stored schema.
explain: Check the minimal tables needed:
- (i) Reserves(sid, bid, day) already holds every reserving sailor's sid → SELECT DISTINCT sid FROM Reserves; (note: slide has typo DISTICNT).
- (ii) To output sname, join Sailors S and Reserves R on S.sid = R.sid (add DISTINCT if unique names are desired).
- Column alias syntax: AS is optional (sname AS Reserved_Sailors ≡ sname Reserved_Sailors), and multi-word headers containing spaces need double quotes in standard SQL ("Reserved Sailors").
trap: Always check whether a query actually needs Sailors before doing an unnecessary join!
```

## 4. The `DISTINCT` Key vs Join Trap (Masked & Unmasked Variants)

### Q27 · DISTINCT Check — Masked Single-Table Query on Sailors
```quiz
q: Consider the teacher's masked single-table query: SELECT S.sid FROM Sailors S; (where Reserves R and WHERE S.sid = R.sid were blacked out). (i) Would adding DISTINCT to this query make a difference? (ii) What is the effect of replacing S.sid by S.sname in the SELECT clause — would adding DISTINCT to this variant make a difference?
a | (i) No, (ii) No | Incorrect — sname is not a key (e.g., two Horatios appear in S3), so DISTINCT changes the S.sname query.
*b | (i) No, (ii) Yes | Correct! sid is PK/CK of Sailors so S.sid is already unique; sname is non-key so duplicates can occur.
c | (i) Yes, (ii) No | Incorrect — the opposite: sid is unique in Sailors, whereas sname can repeat.
d | (i) Yes, (ii) Yes | Incorrect — on a single-table scan of Sailors, S.sid has no duplicates because sid is the Primary Key.
explain: On the single-table query SELECT S.sid FROM Sailors S:
- (i) **NO:** sid is the [[Primary Key]] ([[Candidate Key]]) of Sailors, so every row has a distinct sid — adding DISTINCT changes nothing.
- (ii) **YES:** replacing S.sid with S.sname returns sailor names instead of IDs. Because sname is NOT a key (for example, S3 has two sailors named Horatio with sid 64 and 74), duplicate names can appear unless DISTINCT is added.
trap: Note that blacking out Reserves R and WHERE changes the query's meaning to "all sailors in Sailors" — purely to contrast single-table PK uniqueness against a join!
```

### Q28 · DISTINCT Check — Full Joined Query on Sailors & Reserves
```quiz
q: Consider the full unmasked query ("Find sailor sids who have reserved at least one boat"): SELECT S.sid FROM Sailors S, Reserves R WHERE S.sid = R.sid; (i) Would adding DISTINCT to this query make a difference? (ii) What is the effect of replacing S.sid by S.sname in the SELECT clause — would adding DISTINCT to this variant make a difference?
a | (i) No, (ii) No | Incorrect — a sailor can reserve multiple boats, repeating S.sid in the join!
b | (i) No, (ii) Yes | Incorrect — even S.sid can repeat here because sid is NOT a key of Reserves!
c | (i) Yes, (ii) No | Incorrect — S.sname can repeat from both multiple reservations and shared names.
*d | (i) Yes, (ii) Yes | Correct! Joining with Reserves introduces duplicate rows whenever a sailor reserves > 1 boat (affecting S.sid and S.sname), plus different sailors can share the same sname.
explain: Now Reserves is included in the FROM clause:
- (i) **YES:** although sid is PK of Sailors, one sailor can reserve multiple boats (sid repeats in Reserves, whose PK is (sid, bid, day)). Thus the join outputs S.sid once per reservation unless DISTINCT is added!
- (ii) **YES:** replacing S.sid with S.sname outputs names instead of IDs, and duplicates arise for two reasons: (1) a sailor reserving multiple boats, and (2) two different sailors sharing the same name (like Horatio).
trap: Compare Q27 (single table: No, Yes) vs Q28 (1:N join: Yes, Yes) — always check multiplicity on the MANY side of the join!
```

## 5. Sailors Basic Queries & SQL Set/Bag Operations (`Q29–Q38`, `P.177–223`)

### Q29 · `Q16` — `sid`s of Sailors Who Reserved a Red Boat (`P.179–184`)
```quiz
q: Which minimal-table SQL query finds the sids of sailors who have reserved a red boat (on Sailors, Boats, Reserves)?
*a | SELECT R.sid FROM Boats B, Reserves R WHERE B.bid = R.bid AND B.color = 'red'; | Correct! Only Boats and Reserves are needed since sid is already in Reserves.
b | SELECT S.sid FROM Sailors S, Boats B WHERE B.color = 'red'; | Missing Reserves — creates a Cartesian product with no reservation check!
c | SELECT B.sid FROM Boats B, Reserves R WHERE B.bid = R.bid AND B.color = 'red'; | Boats has no column named sid.
d | SELECT R.sid FROM Reserves R WHERE R.color = 'red'; | Reserves has no column named color.
explain: Follow the 3-step method: pick only needed tables (Boats for color, Reserves for sid and bid), join on B.bid = R.bid, filter B.color = 'red', and project R.sid.
trap: Do not join Sailors unnecessarily when only sid is requested (unlike Q2 which requests sname).
```

### Q30 · `Q2` & `Q3` — 3-Table Join for `sname` / `color` (`P.182–189`)
```quiz
q: For Q3 ("Find the colors of boats reserved by Lubber"): SELECT B.color FROM Sailors S, Reserves R, Boats B WHERE S.sid = R.sid AND R.bid = B.bid AND S.sname = 'Lubber'; — what happens if two different sailors are named 'Lubber'?
a | SQL raises a runtime error | SQL allows duplicate non-key sname values cleanly.
b | Returns empty set | Matching rows are still returned for every sailor named Lubber.
*c | Returns colors of boats reserved by ANY (some) sailor named Lubber | Correct! Both Lubbers pass S.sname = 'Lubber' and contribute their reserved boat colors.
d | Returns only colors reserved by BOTH Lubbers together | That requires an intersection/division on sid, not a plain WHERE filter.
explain: Because sname is not a key of Sailors, WHERE S.sname = 'Lubber' accepts every row named 'Lubber', joins through Reserves to Boats, and projects B.color for all of them.
trap: Contrast Q3 ("by some Lubber") with queries that ask for intersection across distinct entities sharing a name.
```

### Q31 · SQL Set-Operation Syntax Trap (`P.199–207`)
```quiz
q: Given two union-compatible tables R(A) and S(A), which SQL statement is VALID in standard SQL?
a | R UNION S; | INVALID SQL! Set operators cannot take bare table names directly.
*b | (SELECT * FROM R) UNION (SELECT * FROM S); | Correct! Standard SQL requires SELECT queries as operands (Oracle uses MINUS for EXCEPT).
c | R MINUS S; | Invalid — bare table names cannot be passed directly to MINUS/EXCEPT.
d | SELECT * FROM R, S UNION; | Malformed syntax with no second SELECT operand.
explain: Unlike Relational Algebra where R ∪ S operates directly on relations, SQL set constructs (UNION, INTERSECT, EXCEPT/MINUS) require query expressions on both sides.
trap: Remember Oracle DBMS calls standard SQL EXCEPT by the keyword MINUS.
```

### Q32 · Duplicate Elimination Order in `UNION / INTERSECT / EXCEPT` (`P.209`)
```quiz
q: In standard SQL set operations (UNION, INTERSECT, EXCEPT — without ALL), duplicates are eliminated from both input tables first. After that, which operation(s) can still produce duplicate rows requiring output deduplication?
*a | Only UNION | Correct! Because both inputs are now sets, INTERSECT and EXCEPT cannot produce duplicates; only UNION can repeat a tuple appearing in both inputs.
b | All three (UNION, INTERSECT, EXCEPT) | Neither INTERSECT nor EXCEPT can duplicate an element once both inputs are sets.
c | Only INTERSECT | Once inputs are sets, every shared element appears exact once in the intersection.
d | Only EXCEPT | Removing elements from a set always produces a subset (already duplicate-free).
explain: Let R' and S' be the deduplicated input sets:
- R' ∩ S' ⊆ R' (no duplicates possible).
- R' − S' ⊆ R' (no duplicates possible).
- R' ∪ S' can contain an element x twice (once from R' and once from S'), so only UNION still needs output deduplication.
trap: Plain SQL UNION/INTERSECT/EXCEPT use SET semantics — the exact opposite of plain SELECT's default BAG semantics!
```

### Q33 · Figure 6.5 — `R(A)={a1,a2,a2,a3}` & `S(A)={a1,a2,a4,a5}` (`P.199–211`)
```quiz
q: Using R(A) = {a1, a2, a2, a3} and S(A) = {a1, a2, a4, a5}, how many tuples are returned by UNION, UNION ALL, INTERSECT, INTERSECT ALL, EXCEPT, and EXCEPT ALL respectively?
a | 5, 8, 2, 3, 1, 2 | INTERSECT ALL takes min(2, 1) = 1 copy of a2 (total 2 rows, not 3!).
*b | 5, 8, 2, 2, 1, 2 | Correct! UNION={a1..a5}(5), UNION ALL(8), INTERSECT={a1,a2}(2), INTERSECT ALL={a1,a2}(2), EXCEPT={a3}(1), EXCEPT ALL={a2,a3}(2).
c | 5, 8, 2, 2, 1, 1 | EXCEPT ALL keeps 2 − 1 = 1 copy of a2 alongside a3 (total 2 rows, not 1!).
d | 8, 8, 2, 2, 2, 2 | Plain UNION and EXCEPT remove duplicates (5 and 1 rows, not 8 and 2).
explain: Track counts (m in R, n in S) for each value:
- a1: (1, 1) · a2: (2, 1) · a3: (1, 0) · a4: (0, 1) · a5: (0, 1).
- UNION (set): {a1,a2,a3,a4,a5} = 5 · UNION ALL (m+n): 2+3+1+1+1 = 8.
- INTERSECT (set): {a1,a2} = 2 · INTERSECT ALL (min): 1+1 = 2.
- EXCEPT (set): {a3} = 1 · EXCEPT ALL (max(0,m−n)): a2→1, a3→1 = 2.
trap: Remember EXCEPT ALL does NOT wipe out all copies of a2 — it cancels only 1-for-1 (2 − 1 = 1 remaining!).
```

### Q34 · `Bag1` & `Bag2` — Fruit Bag Operations (`P.215`)
```quiz
q: Given Bag1 = {apple, apple, orange} and Bag2 = {apple, orange, orange}, what are the exact outputs of UNION ALL, EXCEPT ALL (Bag1 − Bag2), and INTERSECT ALL?
*a | UNION ALL: 6 rows (apple×3, orange×3); EXCEPT ALL: {apple}; INTERSECT ALL: {apple, orange} | Correct! Counts: apple (2,1), orange (1,2).
b | UNION ALL: 6 rows; EXCEPT ALL: {apple, orange}; INTERSECT ALL: {apple, orange} | For orange, max(0, 1 − 2) = 0 (not 1!).
c | UNION ALL: 2 rows; EXCEPT ALL: {apple}; INTERSECT ALL: {apple, orange} | UNION ALL keeps all 6 rows (m + n), not 2!
d | UNION ALL: 6 rows; EXCEPT ALL: {apple}; INTERSECT ALL: {apple, apple, orange} | For apple, min(2, 1) = 1 copy (not 2).
explain: Multiplicity pairs (m in Bag1, n in Bag2): apple = (2, 1), orange = (1, 2).
- UNION ALL (m + n): apple×3, orange×3 (6 rows).
- EXCEPT ALL (max(0, m − n)): apple→1, orange→0 → {apple} (1 row).
- INTERSECT ALL (min(m, n)): apple→1, orange→1 → {apple, orange} (2 rows).
trap: Proper subtraction clamps negative counts to zero: 1 − 2 = 0 (never −1!).
```

### Q35 · `A={a,a,a,b,b,c}` & `B={a,a,b,d,d}` — Set Ops (`P.216–219`)
```quiz
q: For A = {a, a, a, b, b, c} and B = {a, a, b, d, d}, what are the row counts of (A INTERSECT B), (A UNION B), (A EXCEPT B), and (B EXCEPT A) in SQL?
a | 3, 11, 3, 2 | Those are the ALL (bag) counts, not the plain set-op counts!
*b | 2, 4, 1, 1 | Correct! {a,b} (2), {a,b,c,d} (4), {c} (1), and {d} (1).
c | 2, 4, 2, 1 | In plain EXCEPT (set semantics), A deduplicates to {a,b,c} and B to {a,b,d}, so A − B = {c} (1 row).
d | 2, 6, 1, 1 | UNION deduplicates output to {a, b, c, d} (4 rows).
explain: Deduplicate both inputs first: A' = {a, b, c}, B' = {a, b, d}.
- A' ∩ B' = {a, b} (2 rows).
- A' ∪ B' = {a, b, c, d} (4 rows).
- A' − B' = {c} (1 row); B' − A' = {d} (1 row).
trap: Do not confuse plain EXCEPT (removes ALL copies of matched keys) with EXCEPT ALL (cancels 1-for-1).
```

### Q36 · `A` & `B` — `UNION ALL` Count (`P.220`)
```quiz
q: For A = {a, a, a, b, b, c} (6 rows) and B = {a, a, b, d, d} (5 rows), how many tuples are in (SELECT * FROM A) UNION ALL (SELECT * FROM B)?
a | 4 | That is plain UNION (set semantics).
b | 9 | UNION ALL adds both counts cleanly without removing overlap: 6 + 5 = 11.
*c | 11 | Correct! a×(3+2=5), b×(2+1=3), c×(1+0=1), d×(0+2=2) → 11 tuples.
d | 30 | UNION ALL sums (m + n), never multiplies (m × n).
explain: Frequency union sums counts across both tables: 6 + 5 = 11 rows ({a×5, b×3, c×1, d×2}).
trap: Always verify whether ALL is present — UNION gives 4 rows while UNION ALL gives 11 rows.
```

### Q37 · `A` & `B` — `INTERSECT ALL` Count (`P.221`)
```quiz
q: For A = {a, a, a, b, b, c} and B = {a, a, b, d, d}, what is the exact result of (SELECT * FROM A) INTERSECT ALL (SELECT * FROM B)?
a | {a, b} (2 rows) | That is plain INTERSECT (set semantics).
*b | {a, a, b} (3 rows) | Correct! min(3, 2) = 2 copies of a, min(2, 1) = 1 copy of b.
c | {a, a, a, b, b} (5 rows) | INTERSECT ALL takes min(m, n), not max(m, n)!
d | {a, a, b, c, d, d} (6 rows) | c and d have count 0 in one table, so min = 0.
explain: Apply min(m, n) per distinct row: a → min(3,2)=2, b → min(2,1)=1, c → min(1,0)=0, d → min(0,2)=0. Result: {a, a, b} (3 rows).
trap: Remember frequency intersection = minimum count, never maximum or sum.
```

### Q38 · `A` & `B` — `EXCEPT ALL` Both Directions (`P.222–223`)
```quiz
q: For A = {a, a, a, b, b, c} and B = {a, a, b, d, d}, what are (A EXCEPT ALL B) and (B EXCEPT ALL A)?
*a | A EXCEPT ALL B = {a, b, c} (3 rows); B EXCEPT ALL A = {d, d} (2 rows) | Correct! Proper subtraction max(0, m − n) cancels matching copies 1-for-1.
b | A EXCEPT ALL B = {c} (1 row); B EXCEPT ALL A = {d} (1 row) | Those are plain EXCEPT (set semantics) results!
c | A EXCEPT ALL B = {a, b, c} (3 rows); B EXCEPT ALL A = {d} (1 row) | B has two copies of d and A has zero, so 2 − 0 = 2 copies of d remain!
d | A EXCEPT ALL B = {a, a, b, c} (4 rows); B EXCEPT ALL A = {d, d} (2 rows) | For a: 3 − 2 = 1 copy remains (not 2).
explain: Apply proper subtraction max(0, m − n) in each direction:
- A EXCEPT ALL B: a→3−2=1, b→2−1=1, c→1−0=1, d→max(0,0−2)=0 ⇒ {a, b, c} (3 rows).
- B EXCEPT ALL A: a→max(0,2−3)=0, b→max(0,1−2)=0, c→max(0,0−1)=0, d→2−0=2 ⇒ {d, d} (2 rows).
trap: EXCEPT ALL is non-commutative — always check which table is on the left!
```
