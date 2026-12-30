## 1. Relational Model vs SQL & Domains (Q1–Q3)

Complete practice deck covering **every conceptual check, drill, and SQL validity test** from Lecture `3` (**8 standalone questions** with full explanations).

```quiz
q: Q1 (P29) — Why did Codd's Relational Data Model become far more popular than Network and Hierarchical models?
a | It required writing physical pointer code | Pointer navigation was the weakness of Network/Hierarchical models.
*b | Simplicity & naturalness (tabular structure + data independence) | Correct! Users view data naturally as tables without navigating physical links.
c | It enforced duplicate rows by default | Pure Relational Model forbids duplicate tuples (set semantics).
d | It had no query language | Codd proposed both Relational Algebra and Relational Calculus alongside it!
explain:
- Network (graph-based, Charles Bachman's IDS) and Hierarchical (tree-based, IBM IMS) models forced programmers to navigate physical pointer chains.
- Codd (1970) represented data strictly as mathematical n-ary relations (tables) — giving simplicity, naturalness, and maximal data independence.
```

```quiz
q: Q2 (P69) — Table T(A, B) contains rows (1,2), (1,2), (1,2), (2,4) with NO primary key. Where is T valid?
a | Valid in both Relational Model and SQL | Pure Relational Model forbids duplicate rows AND requires a PK!
*b | Valid in SQL ONLY (invalid in pure Relational Model) | Correct! SQL uses bag semantics and makes PRIMARY KEY optional.
c | Valid in pure Relational Model ONLY | Exactly reversed!
d | Invalid in both SQL and Relational Model | SQL happily stores duplicate tuples when no UNIQUE/PRIMARY KEY is declared.
explain:
- Pure Relational Model enforces two strict rules: (1) every relation must have a PK, and (2) no two tuples can be completely identical (set semantics).
- SQL is loosely based on the Relational Model: it allows tables with NO PK and allows duplicate tuples (bag/multiset semantics).
- Therefore T is valid in SQL, invalid in the strict Relational Model.
```

```quiz
q: Q3 (P61–64) — How many digits before and after the decimal point does numeric(12, 2) allow?
a | 12 before, 2 after (14 total) | First argument p = 12 is the TOTAL digit count, not digits before decimal!
*b | 10 before, 2 after (12 total) | Correct! numeric(p, d) stores p total digits with d digits after the decimal point.
c | 12 before, 12 after | d = 2 sets the decimal places.
d | Variable length up to 12 bytes | numeric(p, d) specifies decimal digits, not bytes.
explain:
- SQL syntax numeric(p, d) means p total significant digits, of which d appear after the decimal point.
- For numeric(12, 2): total = 12, after decimal = 2, before decimal = 12 − 2 = 10.
trap: Classic MCQ distractor: "12 before and 2 after." Always subtract d from p!
```

## 2. `UNIQUE`, `PRIMARY KEY` & Keywords (Q4–Q6)

```quiz
q: Q4 (P84 vs P85) — Compare UNIQUE(A, B) vs UNIQUE(A), UNIQUE(B). Which statement is TRUE?
a | Both define {A} and {B} as separate candidate keys | UNIQUE(A, B) constrains only the combined pair (A, B)!
*b | UNIQUE(A, B) → one composite CK {AB}; UNIQUE(A), UNIQUE(B) → two CKs {A} and {B} | Correct! Grouping inside one UNIQUE constrains the pair; separate UNIQUE clauses constrain each column independently.
c | Both define one composite CK {AB} | Separate UNIQUE clauses prevent duplicate A alone and duplicate B alone.
d | Neither permits NULL values | SQL UNIQUE permits NULL values (only PRIMARY KEY forbids NULL).
explain:
- With UNIQUE(A, B), rows (1, 10) and (1, 20) are BOTH legal (same A, different B), and rows (1, 10) and (2, 10) are legal (different A, same B). Only repeating (1, 10) violates uniqueness.
- With UNIQUE(A), UNIQUE(B), repeating A alone OR repeating B alone is rejected — giving two separate single-attribute candidate keys.
trap: Remember SQL UNIQUE permits NULL values in contrast to PRIMARY KEY (UNIQUE + NOT NULL)!
```

```quiz
q: Q5 (P107–109) — Table R has CKs: CK1 (NULL allowed), CK2 (NOT NULL), CK3 (NULL allowed), CK4 (NOT NULL). Which can be chosen as PK?
a | Any of CK1, CK2, CK3, CK4 | PRIMARY KEY cannot permit NULL!
b | Only CK1 or CK3 | Those allow NULL — illegal for PK.
*c | Either CK2 or CK4 (one NOT NULL CK) | Correct! A table may have at most one PK, chosen from its NOT NULL candidate keys.
d | Both CK2 and CK4 simultaneously as two PKs | A table can have at most ONE Primary Key!
explain:
- Definition: Primary Key = UNIQUE + NOT NULL.
- Among candidate keys CK1–CK4, only CK2 and CK4 satisfy NOT NULL.
- A table can have at most ONE Primary Key, so the designer picks either CK2 OR CK4 (and the remaining CKs are alternate keys).
```

```quiz
q: Q6 (P110) — Which of the following is NOT an SQL keyword?
a | PRIMARY KEY | PRIMARY KEY IS a standard SQL keyword.
*b | CANDIDATE KEY | Correct! SQL has no CANDIDATE KEY keyword — use UNIQUE instead!
c | UNIQUE | UNIQUE IS the SQL keyword used to declare candidate keys.
d | NOT NULL | NOT NULL IS a standard SQL keyword.
explain:
- Standard SQL supports PRIMARY KEY, UNIQUE, NOT NULL, and FOREIGN KEY.
- There is NO "CANDIDATE KEY" keyword in SQL — candidate keys are declared with UNIQUE (plus NOT NULL if desired).
```

## 3. `DELETE`, `DROP` & `ALTER` Validity Tests (Q7–Q8)

```quiz
q: Q7 (P100, P103–104) — Evaluate these 3 SQL sequences: (I) DELETE FROM R; INSERT INTO R ...  (II) DROP TABLE R; INSERT INTO R ...  (III) DROP TABLE R; CREATE TABLE R (...); INSERT INTO R ...
a | Only I is valid | Sequence III re-creates R before inserting, so III is valid too!
*b | I and III are valid; II fails with an error | Correct! DELETE keeps R's schema; DROP destroys the schema, requiring CREATE TABLE before INSERT.
c | I and II are valid; III fails | II fails because table R no longer exists after DROP TABLE R!
d | All three are valid | DROP destroys the schema, so INSERT directly after DROP fails.
explain:
- (I) DELETE FROM R; (no WHERE clause) is DML: removes ALL tuples while leaving R's empty schema intact ⇒ subsequent INSERT succeeds!
- (II) DROP TABLE R; is DDL: destroys BOTH all tuples AND the table schema ⇒ subsequent INSERT throws an error (table does not exist).
- (III) Re-creating R with CREATE TABLE R (...) restores the schema ⇒ subsequent INSERT succeeds (assuming matching arity and types).
```

```quiz
q: Q8 (P77–79) — Why is NOT NULL forbidden on ALTER TABLE R ADD A INT; when table R already has rows?
a | SQL never allows NOT NULL on INT columns | INT columns accept NOT NULL during CREATE TABLE.
*b | All existing rows immediately receive NULL for the newly added column A | Correct! Existing tuples lack a value for A and are filled with NULL — violating NOT NULL immediately!
c | ALTER TABLE cannot add integer columns | ALTER TABLE ADD supports any valid domain type.
d | Only VARCHAR columns allow NOT NULL | Data type doesn't matter; existing rows getting NULL causes the conflict.
explain:
- When ALTER TABLE R ADD A D; executes on a non-empty table, every existing tuple immediately receives NULL in the new column A.
- Declaring NOT NULL on that ADD would immediately violate the constraint on every existing row, so SQL forbids it.
- Workaround: add the column without NOT NULL, populate values with UPDATE, and only then enforce NOT NULL.
```

```summary
Completed all 8 checks for Lecture 3! Tap Short Note → to lock in the 1-page SQL DDL/DML cheat sheet.
```
