## 1. SQL Overview vs Relational Model

E. F. Codd (1970) proposed the **[[Relational Model]]** for **simplicity & naturalness** (unlike Network/Hierarchical pointer models). SQL (built at IBM System R, **not case-sensitive**) integrates **[[DDL]]** & **[[DML]]** in one language.

| Property | Relational Model (Theory) | SQL (Practical) |
| :--- | :--- | :--- |
| **[[Primary Key]]** | **Must** have a PK | Optional *(no PK required)* |
| **Duplicate [[Tuple]]s** | **NOT allowed** *(set)* | **Allowed** *(bag / multiset)* |
| **Formalism** | Rel. Algebra & Calculus | SQL Queries |

- **[[DDL]] (Schema):** `CREATE TABLE`, `DROP TABLE`, `ALTER TABLE` *(low GATE weight — know meaning, not syntax trivia)*.
- **[[DML]] (Data / Tuples):** `INSERT`, `DELETE`, `UPDATE` + **Querying / `SELECT` (VERY important for GATE!)**.

```summary
SQL is loosely based on the Relational Model — it permits tables without a PK and allows duplicate rows.
```

## 2. SQL Domain Types & DDL Commands

| Type | Exact Meaning |
| :--- | :--- |
| `char(n)` | **Fixed-length** string of length *exactly* `n` |
| `varchar(n)` | **Variable-length** string of length *at most* `n` |
| `int` / `INTEGER` | Machine-dependent finite subset of integers |
| `smallint` | Smaller subset of integer values |
| `real` | Floating-point number |
| `numeric(p, d)` | `p` **total** digits, `d` digits **after decimal** (`numeric(12,2)` ⇒ `10` before, `2` after) |

- **`CREATE TABLE r (A1 D1, ..., An Dn, ...)`** defines schema + integrity constraints (table starts **empty**).
- **`DROP TABLE r;`** deletes **both** the schema AND all tuples (cannot insert/query again until re-created!).
- **`ALTER TABLE r ADD A D;`** adds column `A` and immediately sets **`A = NULL`** for every existing row.
- **`ALTER TABLE r DROP A;`** drops column `A` *(caveat: many DBMSs restrict dropping attributes)*.

```aside
label: ALTER TABLE ADD trap!
tone: warn
NOT NULL is forbidden when adding a new column via ALTER TABLE ADD, because every existing row immediately receives NULL! Populate values with UPDATE first.
```

## 3. Candidate Keys (`UNIQUE`) vs Primary Key

```figure
id: sql_ck_to_pk
caption: Primary Key is chosen from one NOT NULL candidate key; SQL declares candidate keys with UNIQUE.
```

- **`NOT NULL`:** Excludes `[[NULL]]` from the attribute's domain.
- **`UNIQUE (A1, ..., Am)`:** Enforces uniqueness on non-null combinations (used in SQL to declare a **[[Candidate Key]]**, since **`CANDIDATE KEY` is NOT a SQL keyword**). **Permits `NULL`!**
- **`PRIMARY KEY (A1, ..., Am)`:** Enforces **`UNIQUE + NOT NULL`**. One `NOT NULL` CK is chosen as the table's PK.

```quiz
q: Which statement about SQL UNIQUE and PRIMARY KEY is TRUE?
a | UNIQUE (A, B) makes both A and B separate CKs | UNIQUE(A, B) defines ONE composite CK {AB} — neither A alone nor B alone must be unique!
*b | UNIQUE (A, B) makes only {AB} a CK (and allows NULL) | Correct! UNIQUE(A,B) constrains the pair {AB}; use UNIQUE(A), UNIQUE(B) for two separate CKs — and UNIQUE permits NULLs!
c | SQL uses the CANDIDATE KEY keyword | CANDIDATE KEY is NOT a SQL keyword — use UNIQUE to declare a candidate key!
explain:
- Composite UNIQUE(A, B) enforces uniqueness on the combined tuple pair (A, B), allowing repeated A (with different B) and repeated B (with different A).
- Separate UNIQUE(A), UNIQUE(B) creates two distinct single-attribute uniqueness constraints.
- Unlike PRIMARY KEY (which is strictly UNIQUE + NOT NULL), SQL UNIQUE permits NULL values.
trap: In standard SQL, PRIMARY KEY is a keyword and CANDIDATE KEY is NOT a keyword!
```

## 4. `INSERT`, `DELETE` & `UPDATE` Essentials

- **Positional `INSERT`:** `insert into account values ('A-9732', 'Perryridge', 1200);` — values **must** match exact `CREATE TABLE` column order.
- **Named-column `INSERT`:** `insert into account (branch_name, balance, account_number) values ('Perryridge', 1200, 'A-9732');` — allows custom order.
- **Explicit `NULL`:** `insert into account values ('A-777', 'Perryridge', null);` — allowed if column lacks `NOT NULL` / `PRIMARY KEY`.
- **`DELETE FROM r WHERE ...`** removes matching rows from **one table at a time** *(unless `CASCADE` is set on a foreign key)*.
- **`DELETE FROM r;`** (no `WHERE` clause) removes **ALL rows** — table becomes empty, **schema survives**.
- **`UPDATE`** modifies existing tuple values *(covered briefly here; used to populate columns added by `ALTER TABLE ADD`)*.

```summary
Three DML modification commands: INSERT, DELETE, and UPDATE (plus SELECT querying later).
```

## 5. `DROP TABLE R;` vs `DELETE FROM R;`

```figure
id: sql_drop_vs_delete
caption: DELETE empties the table while keeping its schema; DROP deletes the schema itself.
```

```quiz
q: Which command sequence is VALID?
a | DROP TABLE R; → INSERT INTO R VALUES (...); | Invalid! DROP TABLE R removes the schema — INSERT fails until you run CREATE TABLE R again.
*b | DELETE FROM R; → INSERT INTO R VALUES (...); | Correct! DELETE FROM R removes tuples only while keeping R's schema intact, so INSERT works immediately!
c | Both behave identically | DROP is DDL and deletes the schema too; DELETE is DML and keeps the schema.
explain:
- DELETE FROM R; is a DML command: it empties every row from R, leaving the schema intact in the catalog — so the next INSERT succeeds immediately.
- DROP TABLE R; is a DDL command: it destroys BOTH all rows AND the table definition itself — any subsequent INSERT fails with an error unless CREATE TABLE R (...) is executed first.
trap: Dropping the WHERE clause in DELETE empties the table (safe schema), never drops the table!
```

```summary
End of 3. Tap Practice → for all 8 SQL DDL/DML checks, then lock in the Short Note!
```
