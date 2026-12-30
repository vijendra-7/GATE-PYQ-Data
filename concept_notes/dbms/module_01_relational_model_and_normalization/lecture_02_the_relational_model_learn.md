## 1. Intuition: From Tables to the Relational Model

Before **E. F. Codd (1970, Turing Award)** introduced the [[Relational Model]], databases used pointer-heavy **hierarchical** and **network** models — hard for non-experts to read and painful to query. Early prototypes at **IBM** and **UC-Berkeley** (mid-1970s) proved that simple tables could handle complex queries effortlessly.

Codd's paper had three parts: (1) how to store data in tables, (2) formal terminology and key concepts, and (3) two theoretical query languages — **Relational Algebra** & **Relational Calculus** (for *retrieving information*). IBM later turned those theoretical ideas into the commercial language **SQL**.

### Mapping Everyday Words to Formal Terms

Think of a spreadsheet `Student(S-no, name, DOB, P.No)`: a single cell is a **data value**, each row ties related facts together (e.g., `"A-307"`, `"Seattle"`, `275` describe *one* account), and every table in a relational database has a **unique name**.

| Informal (Table) | Formal (Relational) | Measured On |
| :--- | :--- | :--- |
| Table | **[[Relation]]** | — |
| Row / Record | **[[Tuple]]** | — |
| Column / Field | **[[Attribute]]** | — |
| Individual cell value (e.g., `b3`) | **Component** | — |
| Number of columns | **[[Degree]] (Arity)** | Schema *(fixed width)* |
| Number of rows | **[[Cardinality]]** | Instance *(changes over time)* |

### Schema vs. Instance (`r(R)`)

A **schema `R`** is the fixed blueprint (1. table name, 2. attribute names, 3. attribute domains) — e.g., `Course(c-id: integer, c-name: string, faculty: string)`. An **instance `r`** is the snapshot of rows currently inside the table.

We write **`r(R)`** — lowercase for the relation instance, uppercase for the schema. Notice that **multiple relations can share the same schema**: `CHECKING-ACCOUNT` and `SAVINGS-ACCOUNT` can both use `(branch, acc-no, cust-id, balance)`. And record format is fixed at the **logical level** (independent of how disk blocks store it).

```summary
Think of Schema R as the empty column header box, and Instance r as the rows sitting inside it right now.
```

## 2. Types, Domains & Atomic Values

Every column pulls values from a well-defined pool called its **[[Domain]]** (`Dᵢ = dom(Aᵢ)`), with schema `R(A₁:D₁, …, Aₙ:Dₙ)` requiring at least one attribute (`n ≥ 1`).

- **Type:** General class of atomic values — e.g., integers, strings up to 50 chars, `Int[15, 80]`.
- **Domain:** Set of atomic values with *application meaning* — e.g., `EmployeeAge = Int[15, 80]`, `DollarPrice = Decimal(10, 2)` (domains *have* a type). For `account`, `balance` uses nonnegative integers and `branch_name` uses valid bank branches.

### Intuition → Rule: Why Must Every Cell Be Atomic?

In the formal [[Relational Model]], every cell must hold **one indivisible value** from its domain ([[Atomic Domain]]). Watch the two classic violations break querying:

| Violation Type | Bad Cell | Why It Breaks | Relational Fix |
| :--- | :--- | :--- | :--- |
| **Composite attribute** | `S-name = "Ravi Kumar"` | Cannot query only surname `"Kumar"` directly | Split columns into `f_name = "Ravi"`, `l_name = "Kumar"` |
| **Multi-valued attribute** | `phoneno = {334, 555}` | Cannot put ≥ 2 domain elements inside one cell | Use **two rows**: `(a, 1 Jan, 334)` and `(a, 1 Jan, 555)` |

```aside
label: Tuple variable & component access.
A **tuple variable** `t` stands for any valid row in a relation. For `t = (A-301, New York, 350)` in `account`, you can read a cell by attribute name `t[balance] = 350` or by position `t[2] = "New York"`.
```

```summary
One cell = one atomic element of dom(Aᵢ). Split composite names across columns; split multi-valued lists across rows.
```

## 3. Why Is It Called "Relational"? (Full Proof)

Beginners often think "relational" means tables relate to each other with arrows. Actually, it comes straight from **discrete mathematics**!

### Step 1 — Intuition: The Cricket Triples Analogy

Suppose `A` = all countries, `B` = all players, and `C = {batsman, bowler, keeper}`. The **Cartesian (cross) product** `A × B × C` lists *every possible* ordered triple (`3-tuple`), including nonsense like `(SL, VK, batsman)`.

Now keep only the **true** triples under the rule *"`b` plays for `a` as `c`"*:
- `(India, VK, batsman) ∈ R` — **in** `R`
- `(Aus, Blee, bowler) ∈ R` — **in** `R`
- `(India, YChahal, batsman) ∉ R` — **excluded** from `R`

That filtered subset `R ⊆ A × B × C` is literally a **mathematical relation**!

### Step 2 — Formal Rule & Discrete-Math Reminders

- **Binary relation:** `R ⊆ A × B` (`(a, b) ∈ R` written `aRb`). *(Note: unlike a **function** `f: S → T`, a relation does **not** restrict each `s` to exactly one `t`.)*
- **Ordered `k`-tuple:** Elements **can repeat across columns**! `(a, b, a, a, c)` is a valid 5-tuple — unlike a set, position matters and duplicates across columns are allowed.
- **General `n`-ary table proof:** Take `Student(S-name, DOB, gender)` with `D₁ = String`, `D₂ = Date`, `D₃ = {M, F}`. Every row like `(Chintu, 2-01-2010, M)` lies in `D₁ × D₂ × D₃`, so **every instance `I` satisfies `I ⊆ D₁ × D₂ × … × Dₙ`**.
- **Product size rule:** `|D₁ × D₂ × … × Dₖ| = |D₁| × |D₂| × … × |Dₖ|`.

### Step 3 — Worked Walkthrough: Counting Possible Instances

Suppose `R(A₁:D₁, A₂:D₂, A₃:D₃)` has `|D₁| = 2`, `|D₂| = 3`, `|D₃| = 3`.
1. **Max instance cardinality** = full Cartesian product size = `2 × 3 × 3 = 18` tuples.
2. **Total distinct instances** = how many subsets can we form from those 18 tuples? For each tuple, we have **2 independent choices** (*take it* or *leave it*), giving **`2¹⁸` instances** — which **includes** the **empty relation** `{ }` (0 rows) and the full 18-row table!

```quiz
q: If D₁ = {0, 1} and D₂ = {a, b, c, d}, what is |D₁ × D₂| and how many distinct instances of R(A₁:D₁, A₂:D₂) exist?
a | 6 and 64 | Multiply domain sizes (2 × 4 = 8), never add them (2 + 4 = 6).
*b | 8 and 256 | Correct! |D₁ × D₂| = 2 × 4 = 8 max tuples, giving 2⁸ = 256 possible subsets (instances).
c | 8 and 8 | 8 counts the maximum tuples in ONE instance, not the number of subsets.
d | 8 and 255 | Don't subtract 1 — the empty relation (0 rows) IS a valid relation instance!
explain: Step 1: |D₁ × D₂| = |D₁| × |D₂| = 2 × 4 = 8 possible tuples. Step 2: Every subset of D₁ × D₂ is a valid instance — including the empty relation `∅` (0 tuples). Step 3: With 2 choices (include / exclude) per tuple, total distinct instances = 2⁸ = 256.
trap: Remember to include the **empty relation** (`∅`) in the subset count — it is `2^(∏|Dᵢ|)`, NOT `2^(∏|Dᵢ|) − 1`!
```

```summary
A table is literally a subset of D₁ × … × Dₙ. Max rows = ∏|Dᵢ|. Total instances = 2^(∏|Dᵢ|) (empty table counts!).
```

## 4. Set Properties, Empty Relation & NULLs

Because a formal relation is a **mathematical set of ordered n-tuples**, three rules follow immediately:

| Property | Formal Relational Model | SQL Tables (Contrast!) |
| :--- | :--- | :--- |
| **Row order** | Does **NOT** matter (set) | Unordered unless `ORDER BY` |
| **Duplicate rows** | **NOT allowed** (every row unique) | **Allowed** (multiset/bag) unless PK/`UNIQUE` |
| **Column order** | **Fixed / matters** (ordered n-tuple) | Referenced by name or position |

Nameless mathematical tables like `S(3, 5, 8)` rely strictly on column order — that is why the relational model names columns (*attributes*).

### Why `NULL` Exists — Worked Examples

| `S-name` | `Gender` | `Husband_name` | `Wife_name` | Why `NULL`? |
| :--- | :---: | :---: | :---: | :--- |
| `John` | `M` | `NULL` | `NULL` | Husband = **not applicable** · Wife = **not available** |
| `Deepika` | `F` | `Ranveer` | `NULL` | Wife = **not applicable** |

In a university `Student` table, year 1–2 students have `thesis_title = NULL` (*not applicable*), while year 3 student `peters` has `"A CS Survey"`. If `hons = NULL`, that means *not known / omitted*. In SQL we mark mandatory columns `NOT NULL`: `CREATE TABLE Student(s_name VARCHAR(30) NOT NULL, pass_no INT);`.

```summary
Formal relations are sets (no duplicates, row order ignored, column order fixed). SQL tables are bags. NULL covers not applicable, not known, and absent.
```

## 5. Superkeys & Candidate Keys (From Intuition to Proof)

Suppose you want to look up one exact student in `Student(Sname, DOB, Aadhar_no, Pan_no, Pincode, HNo)`. Names repeat (`(a, 1 mar)`, `(a, 1 feb)`), and even `(Sname, State)` could collide in real life despite looking unique in a 2-row snapshot!

**Crucial rule:** Keys are a property of the **relation schema**, *not* a single snapshot — they must hold across **every valid instance**.

```figure
id: keys_hierarchy
caption: Figure 1 — Primary Key ⊆ Candidate Keys ⊆ Superkeys.
```

### Formal Definitions

- **[[Superkey]] (SK):** A set of attributes `K ⊆ R` such that for every valid instance `r(R)`:
  `∀ t₁, t₂ ∈ r : t₁[K] = t₂[K] ⇒ t₁[R] = t₂[R]`
  *(Plain English: if two rows match on `K`, they must be the exact same row.)* Adding any extra attribute to an SK always gives another SK — e.g., if `{A}` is already unique, `B` in `{A, B}` is **redundant**.
- **Does every relation have at least one SK?** **Yes!** Because a formal relation is a *set*, no two rows can be identical on *all* columns — so in the worst case, the **full set of all attributes** is always a superkey.
- **[[Candidate Key]] (CK):** A **minimal superkey** — no proper subset of it is a superkey. It can be **simple** (`{Aadhar_no}`) or **composite** (`{Pincode, HNo}`).

```aside
label: Composite-key partial repeat check.
For composite superkey `{A, B}`, rows `(a₁, b₁)` and `(a₁, b₂)` are **100% VALID**! Individual columns may repeat — only the *combined pair* `(A, B)` must stay unique.
```

```summary
SK = uniquely identifies rows (extras allowed). CK = minimal SK (no redundant attributes). All-attributes is always an SK.
```

## 6. Primary Key, Multiple NULLs & Alternate Keys

When a table has several Candidate Keys, the **DB owner** picks **one** to be the **[[Primary Key]] (PK)** — listed **first** and **underlined** in schema notation (other CKs are not underlined).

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

Look closely at `passport_no`: **both Bob and David have `NULL`**! In the formal Relational Model, **multiple `NULL`s are completely legal** inside a Superkey or Candidate Key — uniqueness is checked only across *non-null* values. However, `passport_no` **cannot** be chosen as the PK because a PK must satisfy **[[Entity Integrity]]** (`unique` AND `NOT NULL`).

- **Composite PK rule:** If `PK = (A, B, C)`, **no individual attribute** may be `NULL` — `(NULL, 2, 3)` is rejected immediately!
- **[[Alternate Key|Alternate Keys]]:** Every CK not chosen as the PK (also called *alternate candidate keys*).
- **Keep the 3 worlds separate:** Relational Model (sets, 1 PK, `NOT NULL` PK), ER Model, and SQL (bags, optional PK) follow different rules!

```quiz
q: In the formal Relational Model, Student(s_rollno, name, passport_no) has unique non-null passport numbers, with two students having passport_no = NULL. Which statement is TRUE?
a | {passport_no} is neither a Candidate Key nor a valid Primary Key | Non-null passport numbers are unique, so {passport_no} IS still a valid Candidate Key!
*b | {passport_no} IS a Candidate Key, but CANNOT be chosen as the Primary Key | Correct! Multiple NULLs are allowed in CKs/SKs, but a PK must be strictly NOT NULL.
c | {passport_no} can be chosen as the Primary Key because only one NULL is forbidden | Even a single NULL disqualifies a CK from being selected as the Primary Key.
d | Adding name to passport_no fixes it so {passport_no, name} can be the PK | In a composite PK, NO individual attribute may be NULL — so passport_no still disqualifies it.
explain: Step 1: In the Relational Model, SKs and CKs require uniqueness across **non-null** values only — multiple `NULL`s are allowed, so `{passport_no}` IS a valid CK. Step 2: Every PK attribute must be strictly `NOT NULL` (Entity Integrity), so `{passport_no}` cannot be chosen as PK. Step 3: Putting `passport_no` inside a composite PK also fails because *no single component* of a composite PK may be `NULL`.
trap: Students often assume "UNIQUE" in a CK forbids multiple `NULL`s — it doesn't! Only the chosen **Primary Key** forbids `NULL`.
```

```summary
End of Lecture 2 (Learn). Next, test yourself on every check in the Practice deck, then skim the Short Note.
```
