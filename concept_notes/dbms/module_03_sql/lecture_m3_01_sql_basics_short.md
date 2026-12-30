# Mod 2 · Lecture 14 · SQL Basics (Short Note)
Declarative SQL, bag semantics, SFW conceptual evaluation, DISTINCT traps, and range variables.

- **Declarative + Sub-languages:** SQL states *what* (not *how*). **[[DDL]]** manages schema/constraints (`CREATE`/`DROP TABLE`); **[[DML]]** manages rows & queries (high GATE weightage). `SELECT` never alters disk data.
- **Bag vs Set Semantics:** Pure [[Relational Model]] uses **sets** (no duplicates, no [[NULL]], ∃1 [[Primary Key|PK]], ∃ [[Candidate Key|CK]]). SQL defaults to **multisets (bags)** for speed, distributions, and aggregates; `{a,b,b} = {b,a,b} ≠ {a,a,b}`.
- **PK & Case Rules:** Declared [[Primary Key|PK]] `(A,B)` → `NOT NULL` ([[Entity Integrity]]) + `UNIQUE`. Keywords/names are case-insensitive (`WHERE = where`); **only quoted strings are case-sensitive** (`'FROM' ≠ 'from'`).
- **SFW / SPJ Syntax:** `SELECT [DISTINCT] cols FROM tables WHERE cond`. Mandatory: `SELECT`, `FROM`. Optional: `WHERE`, `DISTINCT`. Quirk: `SELECT` = `π` (projection), `WHERE` = `σ` (selection). Trace `FROM → WHERE → SELECT`.
- **Bag Equivalence:** For `R(A,B)` (PK `A`), `S(C,D)` (PK `C`), `SELECT A,D` can repeat (`(11,2)` twice if `C=3,4` share `D=2`); `SELECT A,C` (no [[NULL]]s) is duplicate-free since `(A,C)` is unique in `R × S`.
- **`SELECT *` Degree:** `FROM R, S` is a [[Cartesian Product]], *not* a [[Natural Join]] — `R(A,B)`, `S(A,C,D)` yield **5 columns** (`R.A, B, S.A, C, D`).
- **Conceptual vs Actual:** `FROM (×) → WHERE (σ) → SELECT (π) → DISTINCT` gives *semantics*. DBMS runs `SQL Q₁ → Extended RA Q₂ → Optimized Q₃` (filters pushed before joins) for speed; same answer.
- **Whole-Tuple `DISTINCT`:** Deduplicates the *entire* output row (`S3`: `SELECT sname, age` = **10**; with `DISTINCT` = **9**, merging `(Horatio,35.0)` while keeping `Andy,25.5` and `Art,25.5`).
- **Key vs Join `DISTINCT` Trap:** Single table `FROM Sailors S` → `DISTINCT` leaves `S.sid` unchanged (PK), changes `S.sname`. Joined `Sailors S, Reserves R WHERE S.sid=R.sid` → changes **both** (`sid` repeats on multi-boat bookings).
- **Aliases & Self-Joins:** `AS` is optional & case-insensitive (tables & headers). Mandatory for **≥ 2 copies** of a table (`Emp E1, Emp E2`). **Lockout trap:** after `Students S`, using `Students.name` is an **ERROR**.
- **Set vs Bag Ops (`P.192–223`):** Write `(SELECT * FROM R) UNION (SELECT * FROM S)` (`R UNION S` is **invalid**; Oracle: `MINUS`). Plain `UNION`/`INTERSECT`/`EXCEPT` = **set** semantics (dedup inputs first; only `UNION` dedups output). `ALL` variants = **bag**: `UNION ALL` (`m+n`), `INTERSECT ALL` (`min(m,n)`), `EXCEPT ALL` (`max(0, m−n)`).
