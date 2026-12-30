## 1. SQL Overview, Sub-Languages & Bag Semantics

SQL is a **declarative** query language: specify *what* you want, not *how* (unlike C/Java). The DBMS chooses execution.

| Sub-Language | Scope | Commands | GATE Priority |
| --- | --- | --- | --- |
| [[DDL]] | Schema definitions & constraints | `CREATE TABLE`, `DROP TABLE`, integrity rules | Low |
| [[DML]] | Table data & queries | `SELECT`, `INSERT`, `DELETE`, `UPDATE` | Very High (queries) |

| Property | Pure [[Relational Model]] (RA, TRC, DRC) | Practical SQL (Default) |
| --- | --- | --- |
| Table model | **Set** of [[Tuple]]s | **Multiset (bag)** of [[Tuple]]s |
| Duplicates | Forbidden | Allowed (unless key or `DISTINCT`) |
| [[NULL]] values | Forbidden (except outer joins) | Allowed |
| [[Primary Key]] / [[Candidate Key]] | Mandatory (∃1 PK, ∃ CK) | Optional |

- **3 reasons SQL allows duplicates:** (1) duplicate elimination is expensive; (2) users often want multiplicities (e.g., age distribution, repeated test marks `10, 10, 2, 2`); (3) aggregate functions usually need every row counted.
- **Multiset equality:** order does not matter, multiplicity *does*. `{a, b, b} = {b, a, b} ≠ {a, a, b}`; `{1, 2, 2} ≠ {1, 2}`.
- **If a [[Primary Key]] `(A, B)` IS declared in SQL:** [[Entity Integrity]] (`NOT NULL` on both `A` and `B`) + Key Integrity (`UNIQUE`, no duplicate rows).
- **Case insensitivity:** keywords, tables, columns, and aliases are case-insensitive (`WHERE = where = wheRE`). **Exception:** string literals inside quotes are case-sensitive (`'FROM' ≠ 'from'`, and neither is the keyword `FROM`).

```figure
id: keys_hierarchy
caption: Figure 1 — Key hierarchy: mandatory in pure RA, optional in SQL.
```

```figure
id: sql_ck_to_pk
caption: Figure 2 — Declared SQL PK enforces UNIQUE + NOT NULL.
```

```quiz
q: Given R(A, B) with Primary Key A and S(C, D) with Primary Key C (no NULLs), which query is strictly equivalent to its pure Relational Algebra counterpart without adding DISTINCT?
a | SELECT A, D FROM R, S WHERE (A > 10) AND (C ≤ 5) | Incorrect — D is not a key of S, so two C values can share D and repeat (A, D).
*b | SELECT A, C FROM R, S WHERE (A > 10) AND (C ≤ 5) | Correct! (A, C) is unique in R × S, so no duplicate (A, C) tuples can form.
c | SELECT B, D FROM R, S WHERE (A > 10) AND (C ≤ 5) | Incorrect — neither B nor D is a key, so duplicates are possible.
d | SELECT A FROM R, S WHERE (A > 10) AND (C ≤ 5) | Incorrect — each A pairs with every matching C in S, repeating A.
explain: A is unique in R and C is unique in S, so (A, C) is a candidate key of the Cartesian product R × S.
- For (A, D), counterexample: A = 11 paired with (C = 3, D = 2) and (C = 4, D = 2) outputs (11, 2) twice.
- Only when the projected columns contain a key of the product (with no NULLs) is bag SQL guaranteed duplicate-free.
trap: Knowing each base table has a PK does NOT guarantee a join or projection is duplicate-free!
```

```summary
SQL uses bag semantics and case-insensitive syntax (except inside quotes); declared PKs enforce UNIQUE and NOT NULL.
```

## 2. Basic SFW Queries & Conceptual vs Actual Evaluation

```formula
SELECT [DISTINCT] select-list     -- Projection (π); optional DISTINCT deduplicates whole output tuple
FROM   from-list                  -- Cartesian Product (×); mandatory
WHERE  qualification;             -- Selection (σ); optional (AND, OR, NOT over <, >, =, ≤, ≥, ≠)
```

- **Mandatory:** `SELECT` and `FROM`. **Optional:** `WHERE`, `DISTINCT`.
- **Naming quirk:** `SELECT` does **projection** (`π`); `WHERE` does **selection** (`σ`).
- **Reading/writing order:** always trace **`FROM` → `WHERE` → `SELECT`**.
- **Read-only queries:** `SELECT` never alters the stored database on disk.
- **`SELECT * FROM R, S;` degree trap:** `FROM R, S` is a [[Cartesian Product]], *not* a [[Natural Join]] — for `R(A, B)` and `S(A, C, D)`, output has **5 attributes** (`R.A, B, S.A, C, D`).

**Conceptual Evaluation vs Actual DBMS Execution:**
1. **Conceptual Evaluation** (*semantics*): `FROM (×) → WHERE (σ) → SELECT (π) → DISTINCT`. Slowest; human model.
2. **Actual Execution** (*efficiency*): `SQL Q₁ → Extended RA Q₂ → Optimized Q₃` (`Q₁ ≡ Q₂ ≡ Q₃`), pushing filters (`σ(grade='B')(E)`, `σ(bid=103)(R)`) before joins.

```figure
id: dbms_arch
caption: Figure 3 — DBMS pipeline: SQL → Extended RA → optimized plan.
```

| Example | Query | Conceptual Rows | Final Output |
| --- | --- | --- | --- |
| `Member(uid, gid)` | `π(gid)(Member)` / `SELECT gid` / `SELECT DISTINCT gid` | 7 input rows incl. duplicate `(456, gov)` | **3** / **7** / **3** |
| `Students S, Enrolled E` | `S.sid = E.sid AND E.grade = 'B'` | `2 × 4 = 8` → 1 | `(Jones, History105)` |
| `Sailors S4, Reserves R3` (Q1) | `S.sid = R.sid AND R.bid = 103` | `3 × 2 = 6` → 1 | `rusty` |
| `R(A,B)` (3), `S(C,D)` (3) | `SELECT A, C` vs `SELECT DISTINCT A, C` | `3 × 3 = 9` | **9** vs **2** (`(1,1),(1,2)`) |

```quiz
q: On Sailors S3 (10 rows; includes (64, Horatio, 7, 35.0), (74, Horatio, 9, 35.0), (32, Andy, 8, 25.5), and (85, Art, 3, 25.5)), how many rows do SELECT sname, age FROM Sailors and SELECT DISTINCT sname, age FROM Sailors return respectively?
a | 9 and 9 | Incorrect — omitting DISTINCT preserves the duplicate (Horatio, 35.0).
b | 10 and 8 | Incorrect — (Andy, 25.5) and (Art, 25.5) differ on sname, so DISTINCT keeps both.
*c | 10 and 9 | Correct! Only (Horatio, 35.0) duplicates as a whole tuple, so DISTINCT collapses 10 → 9.
d | 10 and 10 | Incorrect — DISTINCT removes one copy of (Horatio, 35.0).
explain: Without DISTINCT, SQL returns one row per Sailor (10 rows).
- DISTINCT checks the ENTIRE projected tuple (sname, age), not individual columns.
- Only (Horatio, 35.0) repeats identically; Andy and Art share age 25.5 but have different names, leaving 9 rows.
trap: DISTINCT never deduplicates a single column independently of the rest of the SELECT list!
```

```summary
FROM → WHERE → SELECT → DISTINCT is a semantic model, while the DBMS executes optimized Extended RA; SELECT * over a cross product keeps duplicate column names.
```

## 3. `DISTINCT`, Range Variables, `AS` Aliases & Self-Joins

- **`DISTINCT` key vs join rule** (on `Sailors(sid, sname, rating, age)` and `Reserves(sid, bid, day)`):

| Query | `DISTINCT` changes `S.sid`? | `DISTINCT` changes `S.sname`? |
| --- | --- | --- |
| `FROM Sailors S` (single table) | **NO** (`sid` is PK/CK) | **YES** (`sname` not a key, e.g., two `Horatio`s) |
| `FROM Sailors S, Reserves R WHERE S.sid = R.sid` | **YES** (one sailor can reserve multiple boats) | **YES** (multiple reservations AND shared names) |

- **Range variables / aliases (`AS`):**
  - `AS` is **optional and case-insensitive** (`Sailors AS S ≡ Sailors As S ≡ Sailors S`).
  - Works for both table aliases (`FROM`) and output column headers (`SELECT sname AS Reserved_Sailors`).
  - **Implicit alias:** if a table appears once in `FROM`, its own name works (`Sailors.sid = Reserves.sid`). Qualify only ambiguous columns.
  - **Mandatory when:** the same table appears **≥ 2 times** in `FROM` (**self-join**). Example (`Emp(empid, supervisor)` rows `(a,b),(b,c),(c,c),(d,c)`):
    ```sql
    SELECT E2.supervisor FROM Emp E1, Emp E2
    WHERE E1.empid = 'a' AND E1.supervisor = E2.empid; -- returns c
    ```
  - **Alias-Lockout Error:** once `Students S` is declared, `SELECT Students.name, S.login FROM Students S` raises an **ERROR** — the original name `Students` cannot be used!

```quiz
q: Which query executes WITHOUT error on Students(sid, name, login, age, gpa)?
a | SELECT Students.name, S.login FROM Students S; | Incorrect — alias S hides the original table name Students.
*b | SELECT name, login FROM Students S; | Correct! Unqualified column names remain valid when a table alias is declared.
c | SELECT E1.empid FROM Students S; | Incorrect — E1 is not declared in the FROM clause.
d | SELECT DISTINCT FROM Students; | Incorrect — SELECT requires at least one column or *.
explain: Once a range variable (alias) S is introduced for Students in FROM, SQL forbids referencing the original table name Students in SELECT or WHERE.
- Option b is valid because unqualified columns unambiguously belong to the single table S.
- Consistent qualification (S.name, S.login) is also valid.
trap: Mixing the original table name with its declared alias in the same query always causes an error.
```

```summary
Use aliases whenever a table appears ≥ 2 times (self-join), never mix an alias with the table's original name, and always check join multiplicity before assuming DISTINCT is redundant.
```

## 4. Basic Sailors SQL Queries & Set vs Bag Operations (`P.171–223`)

| Query | SQL Form | Key Point |
| --- | --- | --- |
| `Q16` (`sid`, red boat) | `SELECT R.sid FROM Boats B, Reserves R WHERE B.bid=R.bid AND B.color='red';` | 2 tables only (no `Sailors`) |
| `Q2` (`sname`, red boat) | `SELECT S.sname FROM Sailors S, Reserves R, Boats B WHERE S.sid=R.sid AND R.bid=B.bid AND B.color='red';` | 3-table join |
| `Q3` (color by Lubber) | `SELECT B.color FROM Sailors S, Reserves R, Boats B WHERE S.sid=R.sid AND R.bid=B.bid AND S.sname='Lubber';` | Matches **some** Lubber |
| `Q4` (`sname`, ≥ 1 boat) | `SELECT S.sname FROM Sailors S, Reserves R WHERE S.sid=R.sid;` | Join drops non-booking sailors |

**SQL Set vs Bag Operations** *(must wrap queries in `SELECT`: **`R UNION S` is INVALID!**; Oracle calls `EXCEPT` → **`MINUS`**)*:

| Operation | Mode | Multiplicity (`m` in `R`, `n` in `S`) | `R={a1,a2,a2,a3}`, `S={a1,a2,a4,a5}` |
| --- | --- | --- | --- |
| `UNION` | Set | `1` if `m + n ≥ 1` (dedups inputs & output) | `{a1, a2, a3, a4, a5}` (**5**) |
| `INTERSECT` | Set | `1` if `min(m, n) ≥ 1` (dedups inputs) | `{a1, a2}` (**2**) |
| `EXCEPT` / `MINUS` | Set | `1` if `m ≥ 1, n = 0` (dedups inputs) | `{a3}` (**1**) |
| `UNION ALL` | Bag | **`m + n`** (*frequency union*) | `{a1,a1,a2,a2,a2,a3,a4,a5}` (**8**) |
| `INTERSECT ALL` | Bag | **`min(m, n)`** (*frequency intersection*) | `{a1, a2}` (**2**) |
| `EXCEPT ALL` | Bag | **`max(0, m − n)`** (*proper subtraction*) | `{a2, a3}` (**2**) |

```aside
label: Set-op duplicate elimination order
tone: warn
For `UNION`, `INTERSECT`, and `EXCEPT`: duplicates are eliminated from **both inputs first** — after that, only **`UNION`** can still create duplicates in the output (requiring output deduplication)!
```
