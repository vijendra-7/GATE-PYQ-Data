## 1. Relational Model & Terminology

Proposed by **E. F. Codd (1970, Turing Award)** — stores data simply in tables and defines keys, normalization (2NF–BCNF), and two theoretical query languages (**Relational Algebra** & **Relational Calculus**). IBM later created **SQL** as the commercial language.

| Informal (Table) | Formal (Relational) |
| :--- | :--- |
| Table | **[[Relation]]** |
| Row / Record | **[[Tuple]]** |
| Column / Field | **[[Attribute]]** |
| Number of columns | **[[Degree]] (or Arity)** |
| Number of rows | **[[Cardinality]]** |

### Schema vs. Instance

| Term | Meaning |
| :--- | :--- |
| **Schema (`R`)** | Fixed logical structure — relation name, attribute names, and their domains (e.g., `Students(roll: string, name: string, age: int, gpa: real)`). |
| **Instance (`r`)** | Actual snapshot of rows stored at a specific moment in time, written `r(R)`. Multiple relations (e.g., `CHECKING-ACCOUNT`, `SAVINGS-ACCOUNT`) can share one schema! |

```summary
Degree = #columns (schema property). Cardinality = #rows (instance property).
```

## 2. Types, Domains & Atomic Values

Every attribute draws values from a [[Domain]] — and in the formal [[Relational Model]], every cell value must be **atomic (indivisible)** ([[Atomic Domain]]).

- **Type:** General class of atomic values — e.g., integers, reals, `Int[15, 80]`, strings up to 50 chars.
- **Domain (`Dᵢ = dom(Aᵢ)`):** Set of atomic values with application meaning — e.g., `EmployeeAge = Int[15, 80]`, `DollarPrice = Decimal(10, 2)`. Domains *have* a type.

### Why Atomicity Matters

| Non-atomic (avoid) | Atomic (relational) |
| :--- | :--- |
| Composite `S_name = "Ravi Kumar"` | Split into `f_name`, `l_name` (query surname directly) |
| Multi-valued `phone = {334, 555}` | Two separate tuples, one atomic value per cell |

```aside
label: Tuple access.
For a tuple variable `t` in `account(A-301, New York, 350)`, we write `t[balance] = 350` or by position `t[2] = "New York"`.
```

```summary
Never store composite or multi-valued sets inside a single relational cell.
```

## 3. Why Is It Called "Relational"?

Because a table is formally a **mathematical relation** — a subset of the Cartesian product of its column domains (`n ≥ 1`):

`R ⊆ D₁ × D₂ × … × Dₙ`

Every tuple `r = (a₁, a₂, …, aₙ)` satisfies `aᵢ ∈ Dᵢ` (values *can* repeat across columns — e.g., `(a, b, a, a, c)` is a valid 5-tuple). An empty table (`0` rows) is a valid **empty relation**.

### GATE Counting Result

For schema `R(A₁:D₁, A₂:D₂, A₃:D₃)` with `|D₁| = 2`, `|D₂| = 3`, `|D₃| = 3`:

| Metric | Value |
| :--- | ---: |
| Largest possible instance cardinality | **`2 × 3 × 3 = 18`** |
| Total distinct instances possible | **`2¹⁸`** |

Each of the 18 possible tuples has 2 independent choices: include or exclude (including the empty relation!).

```quiz
q: If |D₁| = 2 and |D₂| = 4, how many distinct instances of R(A₁, A₂) can exist?
a | 8 | 8 is the max number of tuples (|D₁ × D₂|), not the number of subsets.
*b | 256 (2⁸) | Correct! |D₁ × D₂| = 8, so there are 2⁸ = 256 possible subsets (instances).
c | 64 (2⁶) | You multiply domain sizes (2 × 4 = 8), not add them (2 + 4 = 6).
d | Infinitely many | Instance count is finite when domains are finite: 2^(|D₁|·|D₂|).
explain: Step 1: Find the Cartesian product size: |D₁ × D₂| = |D₁| × |D₂| = 2 × 4 = 8 possible tuples. Step 2: Any subset of those 8 tuples (including the empty relation ∅ and the full product) is a valid instance. Step 3: For each of the 8 tuples we have 2 independent choices (include / exclude), giving 2⁸ = 256 distinct instances.
trap: Don't confuse **max instance cardinality** (`∏|Dᵢ| = 8`) with **total distinct instances** (`2^(∏|Dᵢ|) = 256`).
```

```summary
Max tuples = ∏|Dᵢ|. Total possible instances = 2^(∏|Dᵢ|) (includes empty relation).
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
Formal relations are **sets** (no duplicates), whereas SQL tables are **multisets / bags** (duplicates allowed unless constrained by keys or `UNIQUE`).
```

### Three Meanings of [[NULL]]

- **Not applicable** — e.g., `husband_name` for John, or `thesis_title` for year 1–2 undergrads.
- **Not known / unavailable** — e.g., `passport_no` not yet provided.
- **Absent / not recorded** — value omitted during data entry.

In SQL: `CREATE TABLE Student(s_name VARCHAR(30) NOT NULL, pass_no INT);`

```summary
Row order ignored · duplicates forbidden · column order fixed · NULL has 3 meanings.
```

## 5. Superkeys & Candidate Keys

Keys are a property of the **relation schema**, constraining *all* valid instances — not just one snapshot.

```figure
id: keys_hierarchy
caption: Figure 1 — Every Primary Key is a Candidate Key, and every Candidate Key is a Superkey.
```

- **[[Superkey]] (SK):** `K ⊆ R` such that `∀ t₁, t₂ ∈ r : t₁[K] = t₂[K] ⇒ t₁[R] = t₂[R]` (note `t₁, t₂ ∈ r`, the *instance*, not schema `R`). Any superset of an SK is also an SK. Because a relation is a *set*, the **set of all attributes is always an SK** (so ≥ 1 SK always exists).
- **[[Candidate Key]] (CK):** A **minimal superkey** — no proper subset of it is a superkey. Can be **simple** (`{aadhar_no}`) or **composite** (`{pincode, h_no}`).

```aside
label: Exam traps.
tone: warn
(1) **Multiple NULLs ARE allowed** in Superkeys and Candidate Keys in the Relational Model — uniqueness is enforced only across non-null values.
(2) **Partial repeats in composite keys:** Individual attributes inside a composite key *may* repeat across rows — only the *combined* tuple `(a₁, b₁)` vs `(a₁, b₂)` must be unique.
```

```summary
All attributes always form an SK. Remove redundant attributes until minimal to get a CK.
```

## 6. Primary Key, Alternate Keys & Traps

From the set of Candidate Keys, the DB owner picks exactly one [[Primary Key]] — listed first and **underlined** in schema notation (other CKs are not underlined).

```schema
name: School_Student
tag: CK: {s_rollno}, {passport_no}, {pincode, h_no}
pk: s_rollno
cols: s_rollno | name | passport_no
101 | Alice | P1011
102 | Bob | NULL
103 | Carol | P2022
104 | David | NULL
```

`passport_no` is a valid CK even with **two `NULL` rows** (non-nulls are unique), yet **cannot** be chosen as PK because it contains `NULL`.

- **Primary Key (PK):** Exactly **one** per relation ([[Entity Integrity]]); must be **unique AND `NOT NULL`**.
- **Composite PK rule:** If `PK = (A, B, C)`, *no individual attribute* may be `NULL` (e.g., `(NULL, 2, 3)` is forbidden).
- **[[Alternate Key|Alternate Keys]]:** All Candidate Keys not chosen as PK (also called *alternate candidate keys*).
- Keep **Relational Model**, **ER Model**, and **SQL** rules separate — they differ on duplicates & NULLs!

```quiz
q: In the formal Relational Model, can an entire tuple consist of all NULL values?
a | Yes, once per table | Never! Every relation has a PK whose attributes cannot be NULL.
*b | No — never | Correct! Every relation has exactly one PK, and no PK attribute can be NULL.
c | Only if the PK is composite | Even with a composite PK, NO attribute of the PK can be NULL.
explain: Step 1: In the formal Relational Model, every relation has **exactly one Primary Key**. Step 2: Every attribute participating in the PK must satisfy `NOT NULL` (even for composite PKs like `(A, B, C)`, no single component can be `NULL`). Step 3: Therefore at least the PK attribute(s) must hold non-null values — an all-`NULL` tuple is impossible.
trap: This applies strictly to the **formal Relational Model**. In SQL, a table created *without* a `PRIMARY KEY` constraint can allow an all-`NULL` row.
```

```summary
End of Lecture 2. Practice all checks in the Practice deck, then open the Short Note.
```
