## 1. SQL Overview vs Relational Model

Codd (1970) proposed the Relational Model for **simplicity & naturalness**. SQL (not case-sensitive) integrates **[[DDL]]** & **[[DML]]**.

| Property | Relational Model | SQL (Practical) |
| :--- | :--- | :--- |
| Primary Key (PK) | **Must** have a PK | Optional (no PK required) |
| Duplicate tuples | **NOT allowed** (set) | **Allowed** (bag/multiset) |
| Formalism | Rel. Algebra / Calculus | SQL Queries |

- **DDL (Schema):** `CREATE / DROP / ALTER TABLE` *(low GATE weight)*.
- **DML (Tuples):** `INSERT / DELETE / UPDATE` + **Querying (VERY important for GATE!)**.

```summary
SQL is loosely based on the Relational Model — it permits tables without a PK and allows duplicate tuples.
```

## 2. SQL Domain Types & DDL Commands

| Type | Meaning |
| :--- | :--- |
| `char(n)` / `varchar(n)` | Fixed length `n` / max length `n` |
| `int, smallint, real` | Integer subsets & floating-point |
| `numeric(p, d)` | `p` total digits, `d` after decimal (e.g. `numeric(12,2)`) |

- **`CREATE TABLE r (...)`** defines attributes + integrity constraints.
- **`DROP TABLE r;`** deletes both schema AND all tuples.
- **`ALTER TABLE r ADD A D;`** immediately fills `A` with **`NULL`** for every existing row.

```aside
label: ALTER ADD trap!
tone: warn
NOT NULL is NOT allowed when adding a new column via ALTER TABLE ADD, because existing rows immediately receive NULL! Populate via UPDATE first.
```

## 3. Candidate Keys (UNIQUE) vs Primary Key

```figure
id: sql_ck_to_pk
caption: Primary Key is chosen from one NOT NULL candidate key; SQL declares candidate keys with UNIQUE.
```

```quiz
q: Which statement about SQL UNIQUE and PRIMARY KEY is TRUE?
a | UNIQUE (A, B) makes both A and B separate CKs | Unique(A, B) defines ONE composite candidate key {AB} — NOT A alone or B alone!
*b | UNIQUE (A, B) makes only {AB} a CK (and allows NULL) | Correct! UNIQUE(A,B) makes {AB} one composite CK, whereas UNIQUE(A), UNIQUE(B) makes both {A} and {B} separate CKs — and UNIQUE allows NULLs!
c | SQL uses the CANDIDATE KEY keyword | CANDIDATE KEY is NOT a SQL keyword — use UNIQUE to declare a candidate key!
```

## 4. INSERT & DELETE Essentials

- **`INSERT` (positional):** values must match exact `CREATE TABLE` attribute order.
- **`INSERT` (column list):** allows custom order (`insert into account (branch_name, balance, account_number) values (...)`).
- **Explicit `NULL`:** allowed if column lacks `NOT NULL` / `PRIMARY KEY`.
- **`DELETE FROM r WHERE ...`** removes matching rows from one table at a time (unless `CASCADE`).
- **`DELETE FROM r;`** removes **all rows**; empty table & schema remain!

```summary
Three DML modification commands: INSERT, DELETE, and UPDATE.
```

## 5. DROP TABLE R; vs DELETE FROM R;

```figure
id: sql_drop_vs_delete
caption: DELETE empties the table while keeping its schema; DROP deletes the schema itself.
```

```quiz
q: Which command sequence is VALID?
a | DROP TABLE R; → INSERT INTO R VALUES (...); | Invalid! DROP TABLE R removes the schema — INSERT fails until you run CREATE TABLE R again.
*b | DELETE FROM R; → INSERT INTO R VALUES (...); | Correct! DELETE FROM R removes tuples only while keeping R's schema intact, so INSERT works immediately!
c | Both behave identically | DROP deletes the schema too; DELETE is DML and keeps the schema.
```

```summary
End of 3. Open the Short Note or continue to 4 - Integrity Constraints & Foreign Keys.
```
