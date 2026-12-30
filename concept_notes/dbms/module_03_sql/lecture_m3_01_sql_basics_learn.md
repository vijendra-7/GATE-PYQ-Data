## 1. What Is SQL? Declarative Thinking & Sub-Languages

**Intuition / Analogy:** Imagine walking into a restaurant and ordering "one plate of butter masala dosa." You tell the kitchen *what* you want — you do not walk behind the counter and instruct the chef on pan temperature, ladle speed, or which burner to turn on first. **SQL** (Structured Query Language, pronounced "S-Q-L" or "sequel") works the exact same way on a database. Languages you have already met, such as C and Java, are **procedural**: you write step-by-step instructions explaining *how* to loop, filter, and assemble the answer. SQL is **declarative**: you describe *what* data you want, and the DBMS figures out how to deliver it efficiently.

**Formal Rule:**
- **SQL** is the standard, most widely used commercial relational database language supported by most DBMS products.
- **Core terminology recap:** a table is a [[Relation]], a row is a [[Tuple]], and a column is an [[Attribute]].
- SQL is split into two primary sub-languages:
  - **[[DDL]] (Data Definition Language):** manages the *schema* (definitions of tables and views), defines integrity constraints (at table creation or later), and administers users and security. Common commands: `CREATE TABLE`, `DROP TABLE`.
  - **[[DML]] (Data Manipulation Language):** manages the *data* inside tables — inserting, deleting, modifying rows, and posing retrieval queries.

| Sub-Language | Focus | Typical Operations | GATE CSE Priority |
| --- | --- | --- | --- |
| [[DDL]] | Schema (structure) | `CREATE TABLE`, `DROP TABLE`, integrity constraints, user/security admin | Lower (less emphasized in GATE) |
| [[DML]] | Data (rows) | Retrieval queries (`SELECT`), `INSERT`, `DELETE`, `UPDATE` | Very High — retrieval queries are heavily tested |

**Worked Walkthrough (`Students` Table Terminology):**
```schema
name: Students
tag: Terminology recap
pk: sid
cols: sid | name | login | age | gpa
53666 | Jones | jones@cs | 18 | 3.4
53688 | Smith | smith@ee | 18 | 3.2
```
- The table `Students` is a [[Relation]] with [[Degree]] 5 (5 [[Attribute]]s: `sid`, `name`, `login`, `age`, `gpa`) and [[Cardinality]] 2 (2 [[Tuple]]s).
- A retrieval query such as `SELECT * FROM Students;` belongs to [[DML]] and **never modifies** the stored table on the hard drive — it only produces a result in main memory.

```figure
id: dbms_arch
caption: Figure 1 — DBMS architecture showing where declarative SQL queries are parsed, converted, optimized, and executed over stored relations.
```

```summary
SQL is a declarative DML/DDL language where you specify what result you want, and GATE focuses heavily on DML retrieval queries.
```

## 2. Pure Relational Model vs Practical SQL (Bag Semantics & Case Insensitivity)

**Intuition / Analogy:** Picture a school teacher grading Test 1 for 4 students and recording their scores in a column `marks`: `10`, `10`, `2`, `2`. In pure mathematics, a **set** collapses those scores into `{10, 2}` — suddenly it looks like only 2 students took the test! In the real world, keeping duplicate rows makes far more sense, because multiplicity tells you *how many* students scored `10` and *how many* scored `2`. Pure theory (Relational Algebra, TRC, DRC) lives in set-world; SQL lives in the practical real world of **multisets (bags)**.

**Formal Rule:**
- **Set:** unordered collection where duplicates are *not* allowed.
  - `{1, 2, 2} = {1, 2}` (2 elements).
  - `{1, 1, 1, 1, 2} = {1, 2} = {2, 1}` (2 elements).
- **Multiset (Bag):** unordered collection where duplicates *are* allowed and the **number of copies is significant**.
  - `{1, 2, 2} ≠ {1, 2}` (3 elements vs 2 elements).
  - `{1, 2, 1, 2} = {2, 2, 1, 1}`, and both differ from `{1, 2, 2}`.
  - Likewise, `{a, b, b}` and `{b, a, b}` denote the same multiset, and differ from `{a, a, b}`.

| Property | Pure [[Relational Model]] (RA, TRC, DRC) | Practical SQL (Default) |
| --- | --- | --- |
| Table structure | **Set** of [[Tuple]]s | **Multiset (bag)** of [[Tuple]]s |
| Duplicate rows | Never allowed | Allowed (unless constrained by a key or `DISTINCT`) |
| [[NULL]] values | Not allowed (except outer joins) | Allowed |
| [[Primary Key]] / [[Candidate Key]] / [[Superkey]] | Exactly 1 [[Primary Key|PK]] and at least 1 [[Candidate Key|CK]] (∃1 PK, ∃ CK) | Optional — may or may not exist |

**Why SQL allows duplicate tuples (3 reasons):**
1. **Performance:** duplicate elimination (via sorting or hashing) is an expensive operation.
2. **Real-world query intent:** users often *want* duplicates (for example, `SELECT age FROM User;` gives the full age distribution, whereas `π(age)(User)` only lists each distinct possible age).
3. **Aggregate functions:** when aggregating (such as average marks), you usually want *every* tuple counted, not only distinct values.

**Case Insensitivity Rule:**
- SQL keywords (`SELECT`, `FROM`, `WHERE`, `AS`), [[Relation]] names, [[Attribute]] names, and aliases are **case-insensitive**: `WHERE`, `where`, and `wheRE` are identical. (By convention, we write keywords in ALL CAPS.)
- **Exception:** characters **inside single quotes** (string literals) *are* case-sensitive! Thus `'FROM'` and `'from'` are two different character strings — and neither is the keyword `FROM`.

```aside
label: Primary Keys in SQL Still Enforce Integrity
tone: warn
Although SQL does not *require* every table to have a [[Primary Key|PK]], **if** you declare a [[Primary Key]] (say `(A, B)`), SQL strictly enforces two rules:
1. **[[Entity Integrity]]:** neither `A` nor `B` can be [[NULL]] (PK is NOT NULL).
2. **Key Integrity:** no two rows can share the same `(A, B)` pair (PK and [[Candidate Key|CK]] are UNIQUE), so the table is forced to behave like a set.
```

**Worked Walkthrough (`Member` — Set vs Bag Projection):**
```schema
name: Member
tag: Contains duplicate row (456, gov)
cols: uid | gid
142 | dps
123 | gov
857 | abc
857 | gov
456 | abc
456 | gov
456 | gov
```
Look at the exact difference across 3 expressions over the 7-row `Member` table:
- **Relational Algebra `π(gid)(Member)`:** returns `{dps, gov, abc}` → **3 tuples** (set semantics strips duplicates).
- **SQL `SELECT gid FROM Member;`:** returns `dps, gov, abc, gov, abc, gov, gov` → **7 tuples** (`gov` appears 4 times, `abc` twice, `dps` once — bag semantics keeps all rows).
- **SQL `SELECT DISTINCT gid FROM Member;`:** returns `dps, gov, abc` → **3 tuples** (`DISTINCT` opts back into set semantics).

```figure
id: keys_hierarchy
caption: Figure 2 — Superkey, Candidate Key, and Primary Key hierarchy: mandatory in the pure Relational Model, optional in SQL unless declared.
```

```figure
id: sql_ck_to_pk
caption: Figure 3 — When a key is declared as Primary Key in SQL, it enforces both UNIQUE (no duplicate tuples) and NOT NULL (Entity Integrity).
```

```summary
SQL defaults to bag (multiset) semantics for speed, distributions, and aggregates; only quotes are case-sensitive, and PKs are optional unless explicitly declared.
```

## 3. Basic SQL Query Structure (`SFW` / `SPJ`) & Key-Based Duplicates

**Intuition / Analogy:** Think of every basic SQL query as a three-part recipe card: **FROM** gathers the ingredients (tables to combine), **WHERE** throws out any combinations that fail your filter condition, and **SELECT** keeps only the columns you want plated on the dish. When *reading* or *writing* any SQL query, always trace it in the order **`FROM` → `WHERE` → `SELECT`** — not top to bottom!

**Formal Rule:**
```formula
SELECT [DISTINCT] select-list
FROM   from-list
WHERE  qualification;
```
- **Mandatory clauses:** `SELECT` and `FROM` must appear in every SQL query.
- **Optional parts:** `WHERE` (tuple filter) and `DISTINCT` (removes duplicate tuples from the **final** result).
- `from-list`: comma-separated [[Relation]] names, each optionally followed by a range variable (alias).
- `qualification`: comparisons `Attr op const` or `Attr1 op Attr2` (with `op ∈ {<, >, =, ≤, ≥, ≠}`) combined using `AND`, `OR`, and `NOT`.
- **SFW / SPJ Mapping to Relational Algebra:**
  - `FROM R₁, R₂, ..., Rₘ` corresponds to [[Cartesian Product]] `R₁ × R₂ × ... × Rₘ`.
  - `WHERE condition` corresponds to tuple selection `σ(condition)(...)`.
  - `SELECT A₁, A₂, ..., Aₙ` corresponds to projection `π(A₁, A₂, ..., Aₙ)(...)` — **without** duplicate elimination unless `DISTINCT` is added!
  - `SELECT *` is shorthand for *all columns* of the `FROM` product (no projection).

```aside
label: Historical Naming Accident in SQL
tone: warn
In Relational Algebra, **selection (`σ`)** filters *rows* and **projection (`π`)** picks *columns*. In SQL, those English words are swapped: **`SELECT`** performs **projection** (columns), while **`WHERE`** performs **selection** (rows)! Also, `SELECT *` is handy interactively but poor style for maintained, reusable queries.
```

```formula
SQL query:  SELECT A₁, ..., Aₙ FROM R₁, ..., Rₘ WHERE c
RA analog:  π(A₁, ..., Aₙ)(σ(c)(R₁ × ... × Rₘ))   [similar, NOT strictly equivalent without DISTINCT]
```

**Worked Walkthrough 1 — When Can `SELECT ... FROM R, S WHERE ...` Produce Duplicates Even With Keys?**
Suppose `R(A, B)` has [[Primary Key]] `A`, and `S(C, D)` has [[Primary Key]] `C` (both tables contain no [[NULL]]s).

- **Case A — `SELECT A, D FROM R, S WHERE (A > 10) ∧ (C ≤ 5);`**
  Can the output have duplicate `(A, D)` tuples? **YES!**
  Why? `A` is a key of `R`, and `C` is a key of `S`, **but `D` is NOT a key of `S`**. Two distinct `C` values (both `≤ 5`) can share the same `D`.
  Slide counterexample: take `A = 11` in `R` (with any `B` value, say `3`), and take `(C = 3, D = 2)` and `(C = 4, D = 2)` in `S`. Both joined rows satisfy `(A > 10) ∧ (C ≤ 5)`, so projecting `(A, D)` outputs:

| A | D |
| --- | --- |
| 11 | 2 |
| 11 | 2 |

  Thus Case A is **not** equivalent to pure RA `π(A, D)(σ((A > 10) ∧ (C ≤ 5))(R × S))` unless you add `DISTINCT`.

- **Case B — `SELECT A, C FROM R, S WHERE (A > 10) ∧ (C ≤ 5);`** (assuming no [[NULL]]s)
  Can the output have duplicate `(A, C)` tuples? **NO!**
  Why? `A` is unique in `R` and `C` is unique in `S`, so the pair `(A, C)` forms a [[Primary Key]] (unique!) for the entire [[Cartesian Product]] `R × S`. Here the SQL query *is* strictly equivalent to `π(A, C)(σ((A > 10) ∧ (C ≤ 5))(R × S))`.

**Worked Walkthrough 2 — `SELECT *` Attribute Count Over a Cross Product:**
Given `R(A, B)` ([[Degree]] 2) and `S(A, C, D)` ([[Degree]] 3), what is the number of [[Attribute]]s in the output of:
```sql
SELECT * FROM R, S;
```
**Answer: 5 attributes (`R.A`, `B`, `S.A`, `C`, `D`).** Because `FROM R, S` takes a [[Cartesian Product]] — *not* a [[Natural Join]] — the common attribute `A` is **not** merged and appears twice!

**Worked Walkthrough 3 — Single-Table Queries on `Students`:**
```schema
name: Students
tag: 3-row instance
pk: sid
cols: sid | name | login | age | gpa
53666 | Jones | jones@cs | 18 | 3.4
53688 | Smith | smith@ee | 18 | 3.2
53777 | White | white@cs | 19 | 4.0
```
- `SELECT * FROM Students S WHERE S.age = 18;` → returns **2 rows**: `Jones` (`53666`) and `Smith` (`53688`).
- `SELECT name, login FROM Students;` → returns 3 pairs: `(Jones, jones@cs)`, `(Smith, smith@ee)`, `(White, white@cs)`.
- `SELECT * FROM Students S;` → returns all 3 rows; original table on disk stays unchanged.

```summary
Every SQL query requires SELECT (projection) and FROM (cross product); WHERE (selection) and DISTINCT are optional, and duplicates can still occur unless the projected columns form a key of the product.
```

## 4. Conceptual Evaluation vs Actual DBMS Execution

**Intuition / Analogy:** Students memorize "SQL is declarative — you never tell the DBMS the order of operations." Yet right after that, textbooks list Steps 1 (`FROM`), 2 (`WHERE`), 3 (`SELECT`), 4 (`DISTINCT`). Isn't that a contradiction? **Not at all!** Think of a cooking calorie chart or a math specification: defining the *meaning* of a sum using a slow textbook formula tells humans *what* the exact answer must be, without forcing a supercomputer to compute it the slow way. Only the "dumbest DBMS" would build a giant full [[Cartesian Product]] first!

**Formal Rule:**
```steps
1 | FROM (Cross Product) | Combine all tables listed in FROM using Cartesian Product R × S.
2 | WHERE (Selection) | Check qualification predicates and discard tuples that fail.
3 | SELECT (Projection) | Discard unwanted columns, keeping only attributes in SELECT.
4 | DISTINCT (Optional) | If DISTINCT is specified, eliminate duplicate tuples from the final bag.
```

- **Conceptual Evaluation** = human-friendly specification of **Query Semantics** (guarantees the exact *output* of the query).
- **Actual DBMS Execution** = fast, optimized internal pipeline that guarantees the **same answer** with far lower cost:

```formula
SQL Query Q₁  ──(convert)──▶  Extended RA Q₂  ──(optimize)──▶  Optimized Extended RA Q₃  ──(execute)──▶  Output
(Q₁ ≡ Q₂ ≡ Q₃: exact same result, far better efficiency)
```

| Aspect | Conceptual Evaluation | Actual Evaluation Inside RDBMS |
| --- | --- | --- |
| Purpose | Tells humans the exact output (semantics) | Provides execution efficiency |
| Strategy | Full `R × S`, then filter, then project | Push selections down before [[Natural Join]] / join |
| Output | Same answer | Same answer |
| Language class note | Declarative languages (SQL, TRC, DRC) have no query-ordering efficiency concept in user syntax | Procedural languages (Relational Algebra) explicitly distinguish efficient vs inefficient query plans |

**Worked Walkthrough 1 — Example 1 (`Students S, Enrolled E`):**
Query:
```sql
SELECT S.name, E.cid
FROM Students S, Enrolled E
WHERE S.sid = E.sid AND E.grade = 'B';
```
```schema
name: Students
tag: 2 rows
pk: sid
cols: sid | name | login | age | gpa
53666 | Jones | jones@cs | 18 | 3.4
53688 | Smith | smith@ee | 18 | 3.2
```
```schema
name: Enrolled
tag: 4 rows
cols: sid | cid | grade
53831 | Carnatic101 | C
53831 | Reggae203 | B
53650 | Topology112 | A
53666 | History105 | B
```
- **Conceptual Step 1 (`Students × Enrolled`):** `2 × 4 = 8` combined rows.
- **Conceptual Step 2 (`WHERE S.sid = E.sid AND E.grade = 'B'`):** 4 rows have `E.grade = 'B'` (rows 2, 4, 6, 8), and only **row 4** also satisfies `S.sid = E.sid` (`53666 = 53666`): `(53666, Jones, jones@cs, 18, 3.4, 53666, History105, B)`.
- **Conceptual Step 3 (`SELECT S.name, E.cid`):** returns 1 row → `(Jones, History105)`.
- **What actually happens inside the DBMS:**
  - Unoptimized Extended RA `Q₂`: `π(S.name, E.cid)(S ⋈(c) E)` where `c` is `S.sid = E.sid ∧ E.grade = 'B'`.
  - Optimized Extended RA `Q₃`: `π(S.name, cid)(S ⋈ σ(grade='B')(E))` — filters `E` to `grade='B'` *before* joining, avoiding building all 8 cross-product rows! (Some extended bag-aware version of `Q₃` is what DBMS software actually runs.)

```aside
label: Slide Slip Caught in Example 1 Cross Product
tone: warn
On the Example 1 cross-product table, row 2 `(Jones, Reggae203, B)` prints `E.sid = 53832` instead of **`53831`** (whereas the input `Enrolled` table and row 6 `Smith, Reggae203, B` correctly show `53831`). The final answer `(Jones, History105)` is unaffected.
```

**Worked Walkthrough 2 — Example 2 (`Sailors`, `Reserves`, `Boats` Join):**
Query:
```sql
SELECT sname
FROM Sailors, Reserves
WHERE Sailors.sid = Reserves.sid AND bid = 103;
```
```schema
name: Sailors
tag: Example 2
pk: sid
cols: sid | sname | rating | age
22 | Dustin | 7 | 45.0
31 | Lubber | 8 | 55.5
95 | Bob | 3 | 63.5
```
```schema
name: Reserves
tag: Example 2
pk: sid, bid, day
cols: sid | bid | day
22 | 101 | 10/10/96
95 | 103 | 11/12/96
```
*(The `Boats` table with `(101, Interlake, blue)`, `(102, Interlake, red)`, `(103, Clipper, green)`, `(104, Marine, red)` is shown alongside but not needed for this query.)*
- Conceptual `Sailors × Reserves` produces `3 × 2 = 6` rows.
- Filtering `Sailors.sid = Reserves.sid AND bid = 103` leaves only `(95, Bob, 3, 63.5, 95, 103, 11/12/96)`.
- Projecting `sname` returns **1 row: `Bob`**.

```aside
label: Slide Slip Caught in Example 2 Cross Product
tone: warn
On the Example 2 cross-product table, rows 2 and 4 print `Reserves.sid = 58` instead of **`95`** (a leftover from the textbook's `R3` instance where `sid=58` reserved boat `103`), while row 6 correctly prints `95`. Final output `Bob` is unchanged.
```

**Worked Walkthrough 3 — Sailors Q1 (On `S4` and `R3`):**
Query Q1: *"Find the names of sailors who have reserved boat number 103."*
Schema used across the remaining lecture queries:
- `Sailors(sid: integer, sname: string, rating: integer, age: real)` — PK: `sid`
- `Boats(bid: integer, bname: string, color: string)` — PK: `bid`
- `Reserves(sid: integer, bid: integer, day: date)` — PK: `(sid, bid, day)`

```schema
name: S4 (Sailors)
tag: Fig 5.7
pk: sid
cols: sid | sname | rating | age
22 | dustin | 7 | 45.0
31 | lubber | 8 | 55.5
58 | rusty | 10 | 35.0
```
```schema
name: R3 (Reserves)
tag: Fig 5.6
pk: sid, bid, day
cols: sid | bid | day
22 | 101 | 10/10/96
58 | 103 | 11/12/96
```
```sql
SELECT S.sname
FROM Sailors S, Reserves R
WHERE S.sid = R.sid AND R.bid = 103;
```
- **Conceptual Evaluation:** (1) `S4 × R3` builds `3 × 2 = 6` rows; (2) `bid = 103` crosses out rows 1, 3, 5, and `S.sid = R.sid` crosses out rows 2, 4 — only row 6 `(58, rusty, 10, 35.0, 58, 103, 11/12/96)` survives; (3) project `sname` → **`rusty`**.
- **Efficient Way:** (1) filter `R.bid = 103` *first*, discarding `(22, 101, 10/10/96)` immediately; (2) natural join on `sid` (`58` matches `rusty`); (3) project `S.sname` → **`rusty`**.

```summary
Conceptual evaluation (FROM → WHERE → SELECT → DISTINCT) defines what a query returns; actual DBMS execution translates SQL into optimized Extended Relational Algebra to compute the same result faster.
```

## 5. `DISTINCT` Semantics & Whole-Tuple Deduplication

**Intuition / Analogy:** Suppose you print a list of `(sname, age)` name tags for 10 sailors and hand the stack to a helper saying "remove duplicates." Does the helper throw out Andy's age `25.5` just because Art is also `25.5`? **No!** The helper only throws out a name tag when **every single field** printed on the tag matches another tag identically — like two identical `(Horatio, 35.0)` tags.

**Formal Rule:**
- **`DISTINCT`** applies to the **entire output tuple** in the **final multiset (bag)** result — never to just the first column beside it!
- Two output rows are treated as duplicates if and only if they match on **every** attribute in the `SELECT` list.
- For `SELECT DISTINCT A₁, A₂ FROM ...`, removing one column's repeated value alone never drops a row if the other column differs.

**Worked Walkthrough 1 — Q15 (`Sailors S3`: "Find the names and ages of all sailors"):**
```schema
name: S3 (Sailors)
tag: Fig 5.1 — 10 rows
pk: sid
cols: sid | sname | rating | age
22 | Dustin | 7 | 45.0
29 | Brutus | 1 | 33.0
31 | Lubber | 8 | 55.5
32 | Andy | 8 | 25.5
58 | Rusty | 10 | 35.0
64 | Horatio | 7 | 35.0
71 | Zorba | 10 | 16.0
74 | Horatio | 9 | 35.0
85 | Art | 3 | 25.5
95 | Bob | 3 | 63.5
```
- **Without `DISTINCT`:** `SELECT S.sname, S.age FROM Sailors S;` → **10 tuples**! Rows `sid = 64` and `sid = 74` both produce `(Horatio, 35.0)`, and SQL keeps both copies.
- **With `DISTINCT`:** `SELECT DISTINCT S.sname, S.age FROM Sailors S;` → **9 tuples**! The duplicate `(Horatio, 35.0)` collapses to 1 row, while `(Andy, 25.5)` and `(Art, 25.5)` *both stay* because their full `(sname, age)` pairs differ.

**Worked Walkthrough 2 — `R(A, B) × S(C, D)` With and Without `DISTINCT`:**
```schema
name: R
tag: 3 rows
cols: A | B
1 | 2
1 | 3
1 | 4
```
```schema
name: S
tag: 3 rows
cols: C | D
1 | a
2 | b
2 | c
```
- **`SELECT A, C FROM R, S;`** → `3 × 3 =` **9 tuples** (three copies of `(1, 1)` and six copies of `(1, 2)`).
- **`SELECT DISTINCT A, C FROM R, S;`** → **2 tuples**: `(1, 1)` and `(1, 2)`.

**Worked Walkthrough 3 — Does Adding `DISTINCT` Make a Difference? (The Classic Key vs Join Trap!)**
Compare two queries with the exact same question prompt — *"Find sailor `sid`s who have reserved at least one boat"* — and watch how changing the `FROM` clause flips the answer!

1. **Single-Table Query (Masked Variant):**
```sql
SELECT S.sid
FROM Sailors S;
```
   *(Teacher intentionally blacked out `, Reserves R` and `WHERE S.sid = R.sid` to test single-table key uniqueness.)*
   - **Add `DISTINCT` on `S.sid`?** → **NO difference!** Because `sid` is the [[Candidate Key|CK]] / [[Primary Key|PK]] of `Sailors`, every `S.sid` is already unique.
   - **Replace `S.sid` with `S.sname` — add `DISTINCT`?** → **YES, makes a difference!** Because `sname` is *not* a key (for instance, two sailors named `Horatio` appear in `S3`), so duplicates can occur.

2. **Joined Query (Full Unmasked Query):**
```sql
SELECT S.sid
FROM Sailors S, Reserves R
WHERE S.sid = R.sid;
```
   - **Add `DISTINCT` on `S.sid`?** → **YES, makes a difference!** Even though `sid` is the PK of `Sailors`, a single sailor can reserve **multiple boats** — so `sid` repeats in `Reserves` (it is *not* a key of `Reserves`), causing `S.sid` to repeat in the join result!
   - **Replace `S.sid` with `S.sname` — add `DISTINCT`?** → **YES, makes a difference!** Now duplicates can arise for *two* reasons: (1) one sailor reserving multiple boats, and (2) two different sailors sharing the same `sname`.

```aside
label: Subtlety on `DISTINCT` + Single Column Queries
tone: warn
For *"Find sailor `sid`s who have reserved at least one boat"*, you do not even need `Sailors`:
`SELECT DISTINCT sid FROM Reserves;`
Without `DISTINCT`, a sailor with 3 reservations shows up 3 times. Only when you need `sname` (as in *"Find sailor names who have reserved at least one boat"*) must you join `Sailors S, Reserves R WHERE S.sid = R.sid`.
```

```summary
DISTINCT operates on the entire final tuple; a PK stops duplicates in a single-table scan, NOT after a 1-to-many join like Sailors ⋈ Reserves.
```

## 6. Range Variables, `AS` Keyword, Aliases & Self-Joins

**Intuition / Analogy:** Think of screen names in movies: `SRK AS RA.ONE`, or `Rajni AS CHITTI` — and if you just say `Rajni CHITTI`, people still understand the nickname! In SQL, `AS` is an optional keyword that attaches a **range variable** (also called a **tuple variable** or **table alias**) to a table in `FROM`, or renames an output column header in `SELECT`.

**Formal Rule:**
1. **`AS` is optional and case-insensitive:** `Sailors AS S`, `Sailors As S`, `Sailors aS S`, and `Sailors S` are completely identical.
2. **Implicit range variables:** if a table appears only **once** in `FROM`, its own name acts as an implicit range variable (so `Sailors.sid = Reserves.sid` works without declaring `S` or `R`).
3. **Qualification rule:** only ambiguous columns appearing in *multiple* tables in `FROM` must be qualified (`S.sid`, `R.sid`); unambiguous columns (`sname`, `bid`) may omit the prefix.
4. **When aliases are mandatory:** whenever the **same table appears more than once** (2 or more times) in the `FROM` clause — called a **self-join**.
5. **The Alias-Lockout Rule (Critical Error Trap!):** **once you introduce an alias `S` for table `Students` in `FROM`, you CANNOT use the original table name `Students` in `SELECT` or `WHERE`!**

| Query | Valid or Error? | Why |
| --- | --- | --- |
| `SELECT name, login FROM Students` | Valid | Single table, unqualified attributes |
| `SELECT Students.name, Students.login FROM Students` | Valid | Table name acts as implicit range variable |
| `SELECT S.name, S.login FROM Students S` | Valid | Uses declared alias `S` consistently |
| `SELECT name, login FROM Students S` | Valid | Unqualified attributes remain valid with alias |
| `SELECT Students.name, S.login FROM Students S` | **ERROR** | Original name `Students` is hidden once alias `S` is declared |

```aside
label: Slide Slip Caught on Mandatory Alias Rule
tone: warn
One handwritten slide wrote "mandatory only when same table taken **more than two times**." That is a slip — aliases are mandatory whenever the same table appears **more than once (2 or more times)**, as shown by the 2-copy self-join `FROM Emp E1, Emp E2` right after it!
```

**Worked Walkthrough 1 — Self-Join on `Emp(empid, supervisor)`:**
```schema
name: Emp
tag: Self-referencing
pk: empid
cols: empid | supervisor
a | b
b | c
c | c
d | c
```
Task: **Find the supervisor of the supervisor of `'a'`.**
- Trace arrows: `'a'` → `'b'` (supervisor of `'a'` is `'b'`), `'b'` → `'c'` (supervisor of `'b'` is `'c'`). Output: **`c`**.
- Query (aliases `E1` and `E2` are **mandatory** because `Emp` is used twice):
```sql
SELECT E2.supervisor
FROM Emp E1, Emp E2
WHERE E1.empid = 'a' AND E1.supervisor = E2.empid;
```
*(Notation note: the handwritten slide abbreviates `supervisor` as `sv`, omits single quotes around `'a'`, and uses `∧` for `AND`; standard SQL requires single quotes around string literals and `AND`.)*

**Worked Walkthrough 2 — Self-Join on `Sailors` & Column Aliases:**
- Comparing two sailors' ages (needs two range variables `x` and `y`):
```sql
SELECT x.sname, x.age, y.sname, y.age
FROM Sailors x, Sailors y
WHERE x.age > y.age;
```
- **Column alias** renames the output header (again, `AS` is optional!):
```sql
SELECT sname AS Reserved_Sailors
FROM Sailors S, Reserves R
WHERE S.sid = R.sid;
```
*(Note: the slide writes `AS Reserved Sailors` with a space; in standard SQL a multi-word alias containing spaces must be double-quoted as `"Reserved Sailors"` or joined with an underscore like `Reserved_Sailors`.)*

```aside
label: More Basic Query Examples (Sailors Q11)
Q11 ("Find all sailors with a rating above 7"):
`SELECT * FROM Sailors WHERE rating > 7;`
(Equivalent to `SELECT S.sid, S.sname, S.rating, S.age FROM Sailors AS S WHERE S.rating > 7;`.)
```

```summary
AS is optional and case-insensitive for both table aliases (range variables) and column headers; aliases are mandatory for self-joins (≥ 2 copies of the same table) and lock out the original table name.
```

## 4. Basic Multi-Table SQL Queries (`P.177–191`)

Follow the exact **3-step method**: (1) pick only the needed tables → (2) draw them side by side and sketch the matching idea → (3) write the SQL query!

| Query | Goal | SQL Query |
| --- | --- | --- |
| `Q16` | `sid`s of sailors who reserved a red boat | `SELECT R.sid FROM Boats B, Reserves R WHERE B.bid = R.bid AND B.color = 'red';` |
| `Q2` | Names of sailors who reserved a red boat | `SELECT S.sname FROM Sailors S, Reserves R, Boats B WHERE S.sid = R.sid AND R.bid = B.bid AND B.color = 'red';` |
| `Q3` | Colors of boats reserved by Lubber | `SELECT B.color FROM Sailors S, Reserves R, Boats B WHERE S.sid = R.sid AND R.bid = B.bid AND S.sname = 'Lubber';` |
| `Q4` | Names of sailors who reserved ≥ 1 boat | `SELECT S.sname FROM Sailors S, Reserves R WHERE S.sid = R.sid;` |

Notice **`Q16`** skips `Sailors` because `R.sid` is already inside `Reserves`, whereas **`Q2`** adds `Sailors` to read `S.sname`. In **`Q3`**, if multiple sailors share the name `Lubber`, the query returns colors reserved by **some** Lubber.

## 5. SQL Set vs Bag Operations (`UNION`, `INTERSECT`, `EXCEPT` & `ALL`, `P.192–223`)

### Intuition & Critical Syntax Rule
SQL provides 3 set operations (**`UNION`**, **`INTERSECT`**, **`EXCEPT`** — Oracle calls `EXCEPT` **`MINUS`**) and 3 bag/multiset counterparts (**`UNION ALL`**, **`INTERSECT ALL`**, **`EXCEPT ALL`**). Both operands must be **union-compatible** (same number of columns and pairwise compatible types).

```aside
label: Syntax trap — R UNION S is INVALID!
tone: warn
Unlike Relational Algebra, you **cannot** write `R UNION S` in SQL! Every operand must be a query:
`(SELECT * FROM R) UNION (SELECT * FROM S);`
```

### Formal Multiplicity Rules (`m` copies in `R`, `n` copies in `S`)

| Operator | Semantics | Output Multiplicity | Rule |
| --- | --- | --- | --- |
| `UNION` | **Set** | `1` if `m + n ≥ 1` | Deduplicate inputs **and** output |
| `INTERSECT` | **Set** | `1` if `min(m, n) ≥ 1` | Deduplicate inputs first (output already unique) |
| `EXCEPT` / `MINUS` | **Set** | `1` if `m ≥ 1` and `n = 0` | Deduplicate inputs first (output already unique) |
| `UNION ALL` | **Bag** | **`m + n`** | *Frequency union* (add counts) |
| `INTERSECT ALL` | **Bag** | **`min(m, n)`** | *Frequency intersection* (smaller count) |
| `EXCEPT ALL` | **Bag** | **`max(0, m − n)`** | *Proper subtraction* (clamp negatives to `0`) |

### Worked Walkthroughs from the Slides

**1. Figure 6.5 (`P.199–211`) — `R(A) = {a1, a2, a2, a3}`, `S(A) = {a1, a2, a4, a5}`:**
- `UNION` → `{a1, a2, a3, a4, a5}` (5 rows) · `UNION ALL` → `{a1, a1, a2, a2, a2, a3, a4, a5}` (8 rows)
- `INTERSECT` → `{a1, a2}` (2 rows) · `INTERSECT ALL` → `{a1, a2}` (`min(2,1) = 1` copy of `a2`, 2 rows)
- `EXCEPT` → `{a3}` (1 row) · `EXCEPT ALL` → `{a2, a3}` (`2 − 1 = 1` copy of `a2`, `1 − 0 = 1` copy of `a3`, 2 rows)

**2. `Bag1` & `Bag2` (`P.215`) — `Bag1 = {apple, apple, orange}`, `Bag2 = {apple, orange, orange}`:**
- `UNION ALL` → `{apple×3, orange×3}` (6 rows)
- `EXCEPT ALL` (`Bag1 − Bag2`) → `{apple}` (`2−1=1`, `max(0, 1−2)=0`, 1 row)
- `INTERSECT ALL` → `{apple, orange}` (`min(2,1)=1`, `min(1,2)=1`, 2 rows)

**3. Multi-Copy Trace (`P.216–223`) — `A = {a, a, a, b, b, c}` (6 rows), `B = {a, a, b, d, d}` (5 rows):**

| Query | Output Elements | Count |
| --- | --- | ---: |
| `A ∩ B` (`INTERSECT`) | `{a, b}` | 2 |
| `A ∪ B` (`UNION`) | `{a, b, c, d}` | 4 |
| `A − B` (`EXCEPT`) | `{c}` | 1 |
| `B − A` (`EXCEPT`) | `{d}` | 1 |
| `A UNION ALL B` | `{a×5, b×3, c×1, d×2}` | **11** |
| `A INTERSECT ALL B` | `{a, a, b}` | 3 |
| `A EXCEPT ALL B` | `{a, b, c}` | 3 |
| `B EXCEPT ALL A` | `{d, d}` | 2 |

```summary
Plain UNION/INTERSECT/EXCEPT use strict set semantics (deduplicating inputs first — opposite of SELECT's default bag behavior!), while the ALL variants compute m+n, min(m,n), and max(0, m−n).
```
