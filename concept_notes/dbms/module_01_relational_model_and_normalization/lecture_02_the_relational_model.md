## 1. Relational Model & Terminology

Proposed by **E. F. Codd (1970, Turing Award)** — stores data simply in tables and defines keys, normalization (2NF–BCNF), and two theoretical query languages (**Relational Algebra** & **Relational Calculus**). IBM later created **SQL** as the commercial language.

| Informal (Table) | Formal (Relational) |
| :--- | :--- |
| Table | **Relation** |
| Row / Record | **Tuple** |
| Column / Field | **Attribute** |
| Number of columns | **Degree (or Arity)** |
| Number of rows | **Cardinality** |

### Schema vs. Instance

| Term | Meaning |
| :--- | :--- |
| **Schema** | Structure / outline — relation name, attribute names, and their domains (e.g., `Students(roll: string, name: string, age: int, gpa: real)`). |
| **Instance** | Actual snapshot of rows stored in the table at a specific moment in time. |

```summary
Degree = #columns (schema property). Cardinality = #rows (instance property).
```

## 2. Types, Domains & Atomic Values

Every attribute draws values from a domain — and in the formal [[Relational Model]], every cell value must be **atomic (indivisible)**.

- **Type:** Class of atomic values — e.g., integers, reals, `Int[15, 80]`, strings up to 50 chars.
- **Domain (D):** Set of atomic values with application meaning — e.g., `EmployeeAge = Int[15, 80]`, `DollarPrice = Decimal(10, 2)`.

### Why Atomicity Matters

| Non-atomic (avoid) | Atomic (relational) |
| :--- | :--- |
| Single `S_name = "Ravi Kumar"` | Split into `f_name`, `l_name` (query surname easily) |
| Multi-valued `phone = {334, 555}` | Two separate tuples, one atomic number per cell |

```aside
label: Tuple access.
For tuple t in account(A-301, New York, 350), we can write t[balance] = 350 or by position t[2] = "New York".
```

```summary
Never store composite or multi-valued sets inside a single relational cell.
```

## 3. Why Is It Called "Relational"?

Because a table is formally a **mathematical relation** — a subset of the Cartesian product of its column domains:

`R ⊆ D₁ × D₂ × … × Dₙ`

Every tuple `r = (a₁, a₂, …, aₙ)` satisfies `aᵢ ∈ Dᵢ`. A relation with `n = 2` is *binary*, `n = 3` is *ternary*, and `0` rows is an **empty relation**.

### GATE Counting Result

For schema `R(A₁:D₁, A₂:D₂, A₃:D₃)` with `|D₁| = 2`, `|D₂| = 3`, `|D₃| = 3`:

| Metric | Value |
| :--- | ---: |
| Largest possible instance cardinality | **`2 × 3 × 3 = 18`** |
| Total distinct instances possible | **`2¹⁸`** |

Each of the 18 possible tuples has 2 independent choices: include or exclude.

```quiz
q: If |D₁| = 2 and |D₂| = 4, how many distinct instances of R(A₁, A₂) can exist?
a | 8 | 8 is the max number of tuples (|D₁ × D₂|), not the number of subsets.
*b | 256 (2⁸) | Correct! |D₁ × D₂| = 8, so there are 2⁸ = 256 possible subsets (instances).
c | 64 (2⁶) | You multiply domain sizes (2 × 4 = 8), not add them (2 + 4 = 6).
d | Infinitely many | Instance count is finite when domains are finite: 2^(|D₁|·|D₂|).
```

```summary
Max tuples = ∏|Dᵢ|. Total possible instances = 2^(∏|Dᵢ|).
```

## 4. Set Properties & NULL Values

A formal relation behaves strictly like a mathematical set of ordered tuples — which creates key differences from SQL tables.

| Property | Formal Relational Model |
| :--- | :--- |
| Row (tuple) order | Does **NOT** matter (set) |
| Duplicate rows | **NOT allowed** (every tuple unique) |
| Column (attribute) order | **Fixed / matters** (ordered n-tuple) |

```aside
label: Watch out.
tone: warn
Formal relations are sets (no duplicates), whereas SQL tables are multisets / bags (duplicates allowed unless constrained by keys or UNIQUE).
```

### Three Meanings of NULL

- **Not applicable** — e.g., `husband_name` for a male student or `thesis_title` for undergrads.
- **Not known / unavailable** — e.g., `passport_no` not yet provided.
- **Absent / not recorded** — value simply omitted during data entry.

In SQL: `CREATE TABLE Student(s_name string NOT NULL, pass_no integer);`

```summary
Row order ignored · duplicates forbidden · column order fixed · NULL has 3 meanings.
```

## 5. Superkeys & Candidate Keys

Keys constrain which tuples may exist in a relation and uniquely identify individual records.

```figure
id: keys_hierarchy
caption: Figure 1 — Every Primary Key is a Candidate Key, and every Candidate Key is a Superkey.
```

- **[[Superkey]] (SK):** A set of attributes `K` (singleton or composite) such that no two tuples share the same non-null values for `K`. Any superset of an SK is also an SK. Because a relation is a *set*, the **set of all attributes is always an SK** (so at least 1 SK always exists).
- **[[Candidate Key]] (CK):** A **minimal superkey** — removing any single attribute `Aᵢ` makes `(CK − Aᵢ)` *not* a superkey. Can be **simple** (`{aadhar_no}`) or **composite** (`{pincode, h_no}`).

```aside
label: Exam trap.
tone: warn
NULL values ARE allowed in Superkeys and Candidate Keys in the Relational Model — they must uniquely distinguish all non-null records.
```

```summary
All attributes always form an SK. Remove redundant attributes until minimal to get a CK.
```

## 6. Primary Key, Alternate Keys & Traps

From the set of Candidate Keys, the DB designer picks exactly one [[Primary Key]] — underlined in schema notation.

```schema
name: School_Student
tag: CK: {s_rollno}, {passport_no}, {pincode, h_no}
pk: s_rollno
cols: s_rollno | name | passport_no
101 | Alice | P1011
102 | Bob | NULL
103 | Carol | P2022
```

`passport_no` is a valid CK (unique non-nulls), but **cannot** be chosen as PK because it contains `NULL`.

- **Primary Key (PK):** Exactly **one** per relation; must be **unique AND `NOT NULL`**.
- **Composite PK rule:** If `PK = (A, B, C)`, *no individual attribute* in the PK may be `NULL` (e.g., `(NULL, 2, 3)` is forbidden).
- **[[Alternate Key|Alternate Keys]]:** All Candidate Keys not selected as the Primary Key.
- Keep **Relational Model**, **ER Model**, and **SQL** rules separate — they differ on duplicates & NULLs!

```quiz
q: In the formal Relational Model, can an entire tuple consist of all NULL values?
a | Yes, once per table | Never! Every relation has a PK whose attributes cannot be NULL.
*b | No — never | Correct! Every relation has exactly one PK, and no PK attribute can be NULL.
c | Only if the PK is composite | Even with a composite PK, NO attribute of the PK can be NULL.
```

```summary
End of Lecture 2. Switch to the Short Note for rapid recall.
```
