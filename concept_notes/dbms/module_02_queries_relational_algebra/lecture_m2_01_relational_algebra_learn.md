## 1. Formal Query Languages & Procedural vs. Declarative

### Intuition / Analogy
Think of a **sort function** versus a **sorting algorithm** (such as QuickSort):
- A **function** tells the system *what* output you want (given `14, 10, 18`, return `10, 14, 18`).
- An **algorithm** is a step-by-step recipe — like spoon-feeding — that tells the system *how* to compute the answer.

In database query languages, **Declarative** languages act like the function (specify *what* you want), while **Procedural** languages act like the algorithm (specify *what* you want and *how* to get it step by step).

### Formal Rule
The [[Relational Model]] introduced by Edgar (Ted) F. Codd (Turing Award, 1981) defines a database as a collection of [[Relation|relations]] (tables), each with a set of [[Attribute|attributes]] (columns) over atomic [[Domain|domains]], containing a set of [[Tuple|tuples]] (rows) with **no duplicate tuples allowed**.

| Category | Language | Style | Primary Use |
| :--- | :--- | :--- | :--- |
| Theoretical | Relational Algebra (RA) | Procedural (operational) | Semantics & query optimization |
| Theoretical | Tuple Relational Calculus (TRC) | Declarative (non-procedural) | Semantics & formal specification |
| Theoretical | Domain Relational Calculus (DRC) | Declarative (non-procedural) | Semantics & formal specification |
| Practical / Commercial | SQL (SEQUEL from System R) | Declarative (majorly RC, minorly RA) | Real-world RDBMS querying |
| Practical | QUEL (Ingres), Datalog | Declarative | Research / legacy systems |

```aside
label: Teacher Note
SQL is easier from the user's point of view (declarative), whereas Relational Algebra is easier from the query compiler / optimizer's point of view (procedural). The DBMS optimizer translates an SQL query P into an equivalent RA query Q₁, and then transforms Q₁ into an equivalent but more efficient RA query Q₂.
```

### Worked Walkthrough
In the lecture schema:
```schema
name: User
pk: uid
cols: uid | name | age | pop
142 | Bart | 10 | 0.9
123 | Milhouse | 10 | 0.2
857 | Lisa | 8 | 0.7
456 | Ralph | 8 | 0.3
```
- **Schema (metadata):** Defines the logical structure at setup time — `User (uid int, name string, age int, pop float)`, `Group (gid string, name string)`, `Member (uid int, gid string)`. Rarely changes.
- **Instance:** The actual set of tuples at a given moment, e.g., `{(142, Bart, 10, 0.9), (857, Milhouse, 10, 0.2), ...}`. Changes rapidly, but always conforms to the schema.

```figure
id: dbms_arch
caption: Figure 1 — Relational database architecture context where SQL queries are translated into Relational Algebra plans.
```

```summary
Relational Algebra is a theoretical, procedural query language whose expressions serve as query evaluation plans inside a DBMS optimizer.
```

## 2. What Is Relational Algebra & Closure Property

### Intuition / Analogy
In ordinary arithmetic, operands are numbers or variables (`a, b`) and operators are `+` or `×`. In Relational Algebra, **variables are relation schemas**, **values are relation instances**, and evaluation happens on instances to produce a new instance.

### Formal Rule
Every operator in Relational Algebra takes **one or two relation instances** as input and returns a **new relation instance** as output. This means Relational Algebra is **closed** — operators can be composed recursively into arbitrarily complex expressions.

**Six Basic (Core) Operators:**
1. **Selection (`σ`)** — unary; filters rows (tuples)
2. **Projection (`π`)** — unary; filters columns (attributes)
3. **[[Cartesian Product]] (`×`)** — binary; combines two relations
4. **Set-Difference (`−`)** — binary; tuples in R₁ but not in R₂
5. **Union (`∪`)** — binary; tuples in R₁ or R₂ (or both)
6. **Rename (`ρ`)** — unary; renames relation and/or attributes

**Additional (Derived) Operators** (do not add expressive power, only simplify queries):
- Set-Intersection (`∩`)
- [[Natural Join]] (`⋈`)
- Condition Join / Theta-Join (`⋈_c`)
- Division (`÷`)

```aside
label: Key Retrieval Rule
A query is a data-retrieval program by default. The original database relations never change; operators only produce new (temporary) relation instances.
```

```summary
Relational Algebra is closed under its six basic operators (σ, π, ×, −, ∪, ρ), allowing operators to be nested into complex query plans.
```

## 3. Selection Operator (σ)

### Intuition / Analogy
Think of Selection as a **horizontal slice (filter)** through a table. It walks through the table **one single row at a time**, checks a yes/no condition, keeps the row if true, and discards it if false.

### Formal Rule
```formula
σ_p(r) = { t | t ∈ r and p(t) }
Degree(σ_p(r)) = Degree(r)   (schema unchanged)
0 ≤ |σ_p(r)| ≤ |r|           (cardinality may decrease)
```
- `p` is a selection predicate built using `<attribute> op <attribute>` or `<attribute> op <constant>`, where `op ∈ {=, ≠, <, ≤, >, ≥}`, combined by Boolean connectives `∧` (AND), `∨` (OR), and `¬` (NOT).
- **Crucial Limitation:** Because `p` is evaluated **independently on each individual tuple**, a selection condition **cannot** compare one row against other rows (e.g., it cannot directly find "the row with maximum marks" or "the most popular user").

### Worked Walkthrough
On the `User` relation (`uid, name, age, pop`), `σ_{pop > 0.5}(User)`:

| uid | name | age | pop |
| :--- | :--- | :--- | :--- |
| 142 | Bart | 10 | 0.9 |
| 857 | Lisa | 8 | 0.7 |

On `Relation r (A, B, C, D)` with tuples `(α, α, 1, 7)`, `(α, β, 5, 7)`, `(β, β, 12, 3)`, `(β, β, 23, 10)`:
- `σ_{A=B ∧ D>5}(r)` checks each row independently and returns `(α, α, 1, 7)` and `(β, β, 23, 10)`.

On `Student (Name, GPA, Country)` with `(Bob, 3, Canada)`, `(John, 3, Britain)`, `(Tom, 3.5, Canada)`, `(Maria, 4, Mexico)`:
- `σ_{gpa>3}(Student)` returns `(Tom, 3.5, Canada)` and `(Maria, 4, Mexico)`.

On `Sells (bar, beer, price)` with `(Joe's, Bud, 2.50)`, `(Joe's, Miller, 2.75)`, `(Sue's, Bud, 2.50)`, `(Sue's, Miller, 3.00)`:
- `σ_{bar="Joe's"}(Sells)` returns `(Joe's, Bud, 2.50)` and `(Joe's, Miller, 2.75)`.

**Example of an INVALID Selection:**
On `Student (sid, marks)` with `(a, 2)`, `(b, 3)`, `(c, 4)`, writing `σ_{marks ≥ ∀ marks}(Student)` is **invalid** because `σ` can only inspect one tuple at a time. Similarly, `σ_{pop ≥ every pop in User}(User)` is wrong.

```summary
Selection (σ) filters rows horizontally using a single-tuple Boolean predicate, preserving degree while reducing or maintaining cardinality (|σ_c(R)| ≤ |R|).
```

## 4. Projection Operator (π)

### Intuition / Analogy
Think of Projection as a **vertical slice** that selects only the columns you want to keep and erases all others. Because relations are **sets** (not bags), if erasing columns causes two rows to look identical, **duplicate rows are automatically eliminated**.

### Formal Rule
```formula
π_{A₁, A₂, ..., Aₖ}(R)
Degree(π_L(R)) = |L| ≤ Degree(R)
|π_L(R)| ≤ |R|
```
- The output has **only** the attributes listed in `L`, in the exact order specified.
- **Duplicate Elimination:** Relations cannot contain duplicate tuples, so duplicates introduced by dropping columns are removed.
- **Superkey Guarantee:** `|π_L(R)| = |R|` holds **necessarily for all valid instances** if and only if `L` is a [[Superkey]] of `R` (i.e., `L` contains some [[Candidate Key]] of `R`).

### Worked Walkthrough
1. **Relation `r (A, B, C)`** with `(α, 10, 1)`, `(α, 20, 1)`, `(β, 30, 1)`, `(β, 40, 2)`:
   - `π_{A,C}(r)` first extracts `(α, 1)`, `(α, 1)`, `(β, 1)`, `(β, 2)`, then eliminates duplicates to return `(α, 1)`, `(β, 1)`, `(β, 2)`.
2. **`dogs (name, age)`** with `(Scooby, 10)`, `(Buster, 15)`, `(Buster, 20)`:
   - `π_{name}(dogs)` returns `Scooby` and `Buster` (only one `Buster` survives because ages were dropped).
3. **`User (uid, name, age, pop)`**:
   - `π_{uid, name}(User)` keeps all 4 tuples.
   - `π_{age}(User)` returns only `10` and `8` (duplicates eliminated).
4. **`Sells (bar, beer, price)`**:
   - `π_{beer, price}(Sells)` returns `(Bud, 2.50)`, `(Miller, 2.75)`, `(Miller, 3.00)` (the two `(Bud, 2.50)` rows collapse into one).
5. **Superkey Guarantee Example:** Given `R(a, b, c)` with FD set `F = {a → b, bc → a}`, the [[Candidate Key|candidate keys]] are `ac` and `bc`. Therefore:
   - `π_{ac}(r)` and `π_{a,b,c}(r)` are **guaranteed** to return the exact same number of tuples as `r`.
   - `π_a(r)`, `π_b(r)`, `π_c(r)`, and `π_{a,b}(r)` are **not** guaranteed to preserve cardinality.

```summary
Projection (π) filters columns vertically and eliminates duplicates, preserving input cardinality across all instances if and only if the projected attribute list is a Superkey.
```

## 5. Properties of Selection and Projection

### Formal Rule
1. **Cascading of Selection:** `σ_{C₁ ∧ C₂}(R) ≡ σ_{C₁}(σ_{C₂}(R))`
2. **Commutativity of Selection:** `σ_{C₁}(σ_{C₂}(R)) ≡ σ_{C₂}(σ_{C₁}(R))` — selections can always be applied in any order.
3. **Cascading (Refinement) of Projection:** `π_Y(π_Z(R)) ≡ π_Y(R)` **if `Y ⊆ Z`** (otherwise the left-hand side is invalid).
4. **Non-Commutativity of Projection:** In general, `π_{AL₁}(π_{AL₂}(R)) ≢ π_{AL₂}(π_{AL₁}(R))`. For example, on `R(A, B, C)`, `π_A(π_{AB}(R))` is valid, while `π_{AB}(π_A(R))` is **invalid**.
5. **Commutativity of Selection and Projection:**
   ```formula
   π_A(σ_C(R)) ≡ σ_C(π_A(R))   ONLY IF C uses only attributes in A
   ```

### Worked Walkthrough
On `Sailors S2 (sid, sname, rating, age)` with `(28, yuppy, 9, 35.0)`, `(31, Lubber, 8, 55.5)`, `(44, guppy, 5, 35.0)`, `(58, Rusty, 10, 35.0)`:
- `π_{sname, rating}(σ_{rating > 8}(S2))` returns `(yuppy, 9)` and `(Rusty, 10)`.
- `σ_{rating > 8}(π_{sname, rating}(S2))` gives the **same** result because `rating` is in `{sname, rating}`.

On `R(a, b)` with `(1, 2)` and `(2, 3)`:
- `π_a(σ_{b > 2}(R))` is valid and returns `(2)`.
- `σ_{b > 2}(π_a(R))` is **invalid** because `b` was already eliminated by `π_a(R)`.

```aside
label: One-Way Transformation Trap (Query Optimizer)
If `σ_C(π_A(R))` is already a valid expression, then `C` must only use attributes in `A`, so transforming `σ_C(π_A(R)) → π_A(σ_C(R))` is **always valid** (and generally more efficient because rows are filtered before projecting). The reverse transformation `π_A(σ_C(R)) → σ_C(π_A(R))` is **not** always valid!
```

```summary
Selection commutes with itself, Projection does not commute with itself, and pushing Selection inside Projection (σ_C(π_A(R)) → π_A(σ_C(R))) is always valid when the original is valid.
```

## 6. Set Operations & Cartesian Product

### Formal Rule
Because every [[Relation]] is a **set of tuples**, standard set operations apply:
- **Union (`R ∪ S`):** All tuples in `R` or `S` (or both), duplicates eliminated. **Commutative** (`r ∪ s ≡ s ∪ r` as data sets, though the **left** operand determines the output attribute names).
- **Set Difference (`R − S`):** All tuples in `R` that are **not** in `S`. **NOT commutative** (`r − s ≠ s − r`).
- **Intersection (`R ∩ S`):** All tuples in **both** `R` and `S` (derived as `R − (R − S)`).
- **[[Cartesian Product]] (`R × S`):** Pairs every tuple of `R` with every tuple of `S`. Does **not** require union compatibility. If `|r| = 2` and `|s| = 4`, then `|r × s| = 2 × 4 = 8`.

**Union Compatibility (Type Compatibility):**
Required for `∪`, `∩`, and `−`. Two relations `R(a₁, …, aₘ)` and `S(b₁, …, bₙ)` are union-compatible **if and only if**:
1. Same [[Degree]]: `m = n`
2. Corresponding attributes have the same [[Domain]]: `Domain(aᵢ) = Domain(bᵢ)` for all `1 ≤ i ≤ n`

*(Note: Attribute names do **not** need to match!)*

### Worked Walkthrough
On `r (A, B) = {(α, 1), (α, 2), (β, 1)}` and `s (A, B) = {(α, 2), (β, 3)}`:
- `r ∪ s = {(α, 1), (α, 2), (β, 1), (β, 3)}`
- `r − s = {(α, 1), (β, 1)}`
- `s − r = {(β, 3)}`
- `r ∩ s = {(α, 2)}`

On `Checking-Account (c-num: str, c-owner: str, c-balance: real)` and `Savings-Account (s-num: str, s-owner: str, s-balance: real)`:
- They are **union-compatible** despite different column names!
- `Checking-Account ∪ Savings-Account` adopts the left operand's schema `(c-num, c-owner, c-balance)` and contains all 5 tuples (`101, 102, 104, 105, 103`).
- `Checking-Account ∩ Savings-Account` returns an **empty relation** with schema `(c-num, c-owner, c-balance)`.

On `r (A, B) = {(α, 1), (β, 2)}` and `s (C, D, E) = {(α, 10, a), (β, 10, a), (β, 20, b), (γ, 10, b)}`:
- `r × s` has degree `2 + 3 = 5` and cardinality `2 × 4 = 8`.

```summary
Union, Intersection, and Set Difference require union compatibility (same degree and matching domains in order, ignoring column names), whereas Cartesian Product works on any two relations.
```


## 5. Intersection as a Derived Operator (`R ∩ S` Proofs & Trap)

**Intuition / Analogy:** Think of a Venn diagram split into 3 disjoint regions: **`1`** = `R − S` *(only `R`)*, **`2`** = `R ∩ S` *(both)*, **`3`** = `S − R` *(only `S`)*. You never need `∩` as a primitive operator because you can carve out region **`2`** using **`−`** alone!

| Expression | Regions Kept | Valid `R ∩ S`? |
| :--- | :---: | :---: |
| `R − (R − S)` | `{1, 2} − {1} = {2}` | **✓ Yes** |
| `S − (S − R)` | `{2, 3} − {3} = {2}` | **✓ Yes** |
| `(R ∪ S) − ((R − S) ∪ (S − R))` | `{1, 2, 3} − {1, 3} = {2}` | **✓ Yes** |
| `[(R ∪ S) − (R − S)] − (S − R)` | `{2, 3} − {3} = {2}` | **✓ Yes** |
| `(R ∪ S) − ((R − S) − (S − R))` | `{1, 2, 3} − {1} = {2, 3}` | **✗ WRONG!** |

```aside
label: Textbook typo caught!
tone: warn
One classic Navathe paragraph prints `R ∩ S = ((R ∪ S) − (S − R)) − (S − R)` (repeating `S − R` twice, which leaves `{1, 2} = R`!). The second term must be **`(R − S)`**!
```

### Worked Set-Operation Examples

- `Checking − Savings` (entire tuples) vs. `π_{c-owner}(Checking) − π_{s-owner}(Savings)` → `{W. Wei, M. Jones, H. Martin}`.
- `Checking ∩ Savings` = **`∅`** (different account numbers), whereas `π_{c-owner}(Checking) ∩ π_{s-owner}(Savings)` = **`{J. Smith}`**!
- `Student(Name, Country, GPA) ∪ Professor(Name, Rank)` → **Invalid (not union-compatible)**; project first: **`π_{Name}(Student) ∪ π_{Name}(Professor)`** *(left operand names the output column `Name`!)*.
- `RegisteredFor(Name, Topic)`: *"In Databases but NOT in Algorithms"* → `π_{Name}(σ_{Topic='DBMS'}(R)) − π_{Name}(σ_{Topic='Algo'}(R))`.

```summary
∩ is derived from − (R − (R − S)). Always verify set-difference identities using the 3-region Venn test {1, 2, 3}!
```

## 6. [[Cartesian Product]] (`×`), Commutativity & Immutability

**Formal Rule:** `r × s = { tq | t ∈ r and q ∈ s }` (also called **Cross Product** or **Cross Join**).
- **[[Union Compatibility]] required?** **NO!** (Unlike `∪, ∩, −`.)
- **Cardinality:** `|r × s| = |r| × |s|` (e.g., `Course` 4 rows × `Professor` 3 rows = **12 rows**; `User` 2 × `Member` 3 = **6 rows**).
- **Degree (Arity):** `Arity(r × s) = Arity(r) + Arity(s)`.
- **Duplicate column names:**
  - **Convention 1 (most used):** prefix with relation name (`R.b, S.b`, or `R1.B, R2.B`).
  - **Convention 2:** refer by column position (`1, 2, 3, 4`).

| Operator | Commutative? | Associative? | Union-Compatible Needed? |
| :--- | :---: | :---: | :---: |
| `∪` (Union) | **Yes** | **Yes** | **Yes** |
| `∩` (Intersection) | **Yes** | **Yes** | **Yes** |
| `−` (Set Difference) | **No** | **No** | **Yes** |
| `×` (Cartesian Product) | **Yes** *(up to column order)* | **Yes** | **No** |

**Immutability Rule:** Every expression in [[Relational Algebra]] (and Relational Calculus) **NEVER modifies the original database** — it only computes and returns a new relation instance!

```summary
× pairs every row of R with every row of S (no compatibility needed). Only − fails commutativity!
```

## 7. Assignment (`←`), [[Rename Operator]] (`ρ`) & Twitter Self-Join

### Assignment (`←`) & Rename (`ρ`, "rho")

- **Assignment:** Break long expressions into readable steps: `Temp₁ ← σ_P(R); Temp₂ ← π_A(Temp₁)`.
- **Rename (`ρ` — unary, zero row changes):**
  1. `ρ_S(R)` — rename relation only (`myRelation ← (r − s)` ≡ `ρ_{myRelation}(r − s)`).
  2. `ρ_(B₁,…,Bₙ)(R)` — rename columns only.
  3. `ρ_{S(B₁,…,Bₙ)}(R)` — rename both relation and columns.
  4. `ρ_{S(a→a₁, b→b₁)}(R)` — rename selected columns only.

### Worked Self-Join Walkthrough — Twitter `T(uid1, uid2)` (`"uid1 follows uid2"`)

Given rows `{A→B, B→A, B→C, A→C, C→B}`:
1. ***"Find all people whom `A` follows"*** → `π_{uid2}(σ_{uid1='A'}(T))` → `{B, C}`. *(Single table is enough!)*
2. ***"Find all true friends (`x → y` AND `y → x`)"*** → A single table cannot compare two rows at once!
   - Rename a second copy: **`T₂ ← ρ_{T₂(sid1, sid2)}(T)`**.
   - Cross-product: `T × T₂` (gives all pairs `(uid1, uid2, sid1, sid2)`).
   - Filter mutual follows: **`σ_{uid1 = sid2 ∧ uid2 = sid1}(T × T₂)`** → matches `(A,B,B,A)`, `(B,A,A,B)`, `(B,C,C,B)`, `(C,B,B,C)` (notice **`A→C` is excluded** because `C→A` doesn't exist!).
   - Project result: **`π_{uid1, uid2}(σ_{uid1=sid2 ∧ uid2=sid1}(T × ρ_{T₂(sid1, sid2)}(T)))`** *(equivalently using `ρ_R(T) × ρ_S(T)` with `R.uid1 = S.uid2 ∧ R.uid2 = S.uid1`)*.

### The 6 Core Relational Algebra Operators

`σ` (Selection) · `π` (Projection) · `×` (Cross Product) · `∪` (Union) · `−` (Set Difference) · `ρ` (Rename). *(Next lectures add Joins `⋈`, Division `÷`, and Aggregate/Tuple-Calculus queries!)*

```summary
End of Module 2 · Lecture 1 (Learn). Solve all 16 problems in the Practice deck to lock in every operator & trap!
```
