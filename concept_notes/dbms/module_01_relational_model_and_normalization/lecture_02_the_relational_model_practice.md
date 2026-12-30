## Practice Deck — Lecture 2: The Relational Model & Keys

Work through every check, counting problem, and key rule from the lecture.

### Q1 · Atomicity (Composite Attribute)

```quiz
q: In Student(S-name, DOB) where S-name stores "Ravi Kumar" with domain Strings, can you directly retrieve only the surname "Kumar" as a separate attribute value?
*a | No — S-name holds one atomic string value | Correct! Decompose S-name into f_name and L_name to retrieve the surname directly.
b | Yes — Strings automatically split on spaces | Relational values are treated as indivisible atomic elements of their domain.
c | Only if DOB is also composite | Atomicity applies independently to each attribute's domain.
explain: In the formal Relational Model, `"Ravi Kumar"` is a single indivisible element of `dom(S-name) = Strings`. You cannot query just `"Kumar"` as its own attribute value unless you split the schema into `f_name | L_name | DOB`, placing `"Kumar"` in its own cell.
trap: What counts as "atomic" depends on how the schema defines its attributes — design columns around the smallest piece you need to query directly.
```

### Q2 · Atomicity (Multi-Valued Attribute)

```quiz
q: In Student(S-name, DOB, phoneno) with dom(phoneno) = integer, how must you store a student who has two phone numbers {334, 555}?
a | Put "334, 555" inside a single phoneno cell | Violates atomicity — you cannot place two domain elements in one cell.
*b | Create two separate tuples: (a, 1 Jan, 334) and (a, 1 Jan, 555) | Correct! Every cell must hold exactly one indivisible element from its domain.
c | Store NULL in phoneno | You would lose both phone numbers unnecessarily.
explain: In the formal Relational Model, **≥ 2 elements of a domain cannot sit in one cell of a row**. To keep `phoneno` atomic (`dom = integer`), represent the two phone numbers as two separate tuples: `(a, 1 Jan, 334)` and `(a, 1 Jan, 555)`.
trap: Multi-valued attributes are legal in ER diagrams, NOT inside a single relational table cell.
```

### Q3 · Formal Definition of a Relation

```quiz
q: Why is a table formally called a "relation" in the Relational Model?
a | Because tables point to each other using foreign keys | Tables can stand alone without any foreign keys and are still called relations.
*b | Because a table is a subset of the Cartesian product of its column domains (R ⊆ D₁ × … × Dₙ) | Correct! Every row is an ordered n-tuple drawn from the product of attribute domains.
c | Because columns must always hold distinct values | Tuple components CAN repeat across columns, e.g., (a, b, a, a, c) is a valid 5-tuple.
explain: Formally, a relation `R(A₁:D₁, …, Aₙ:Dₙ)` is a **subset of the Cartesian product `D₁ × D₂ × … × Dₙ`**. Informally, it looks like a table with rows and columns. Think of the cricket triple analogy: `A × B × C` holds *all* country-player-role triples, and the relation keeps only the valid ones (e.g., `(India, VK, batsman) ∈ R`, `(India, YChahal, batsman) ∉ R`).
trap: The word "relation" comes from **discrete mathematics**, not from relationships between tables.
```

### Q4 · Tuple Elements & Product Size

```quiz
q: If D₁ = {0, 1} and D₂ = {a, b, c, d}, what is |D₁ × D₂|?
a | 6 | You added 2 + 4 instead of multiplying domain sizes.
*b | 8 | Correct! |D₁ × D₂| = |D₁| × |D₂| = 2 × 4 = 8 ordered pairs.
c | 16 | 16 would be 2⁴, not |D₁| × |D₂|.
d | 256 | 256 = 2⁸ is the total number of distinct relation instances (subsets), not |D₁ × D₂|.
explain: By the Cartesian product cardinality rule: `|D₁ × D₂ × … × Dₖ| = |D₁| × |D₂| × … × |Dₖ|`. Here `|D₁| = 2` and `|D₂| = 4`, so `|D₁ × D₂| = 2 × 4 = 8` ordered pairs.
trap: Watch notation carefully: `|D₁ × D₂|` is the number of tuples (`8`), while `2^(|D₁ × D₂|)` is the number of subsets/instances (`256`).
```

### Q5 · Largest Possible Instance Cardinality

```quiz
q: For schema R(A₁:D₁, A₂:D₂, A₃:D₃) with |D₁| = 2, |D₂| = 3, |D₃| = 3, what is the cardinality of the LARGEST possible instance?
a | 8 | Adding 2 + 3 + 3 = 8 is wrong — multiply domain sizes!
*b | 18 | Correct! Largest instance = full product D₁ × D₂ × D₃ ⇒ 2 × 3 × 3 = 18 rows.
c | 2¹⁸ | 2¹⁸ is the number of possible INSTANCES, not the row count of the largest instance.
explain: Cardinality means **number of tuples (rows)**. The largest possible instance contains *every* tuple in `D₁ × D₂ × D₃`, which has `|D₁| × |D₂| × |D₃| = 2 × 3 × 3 = 18` records.
trap: Cardinality of the largest instance = `∏|Dᵢ|`; count of all possible instances = `2^(∏|Dᵢ|)`.
```

### Q6 · Total Distinct Instances Possible

```quiz
q: Continuing R(A₁:D₁, A₂:D₂, A₃:D₃) with |D₁| = 2, |D₂| = 3, |D₃| = 3, how many distinct relation instances are possible?
a | 18 | 18 is the maximum number of rows in a single instance.
b | 2¹⁸ − 1 | Don't exclude the empty relation — 0 rows IS a valid instance!
*c | 2¹⁸ | Correct! Each of the 18 possible tuples has 2 choices (take / don't take), giving 2¹⁸ subsets.
explain: To build an instance `I ⊆ D₁ × D₂ × D₃`, each of the 18 possible tuples has **2 independent choices** (*include* or *exclude*). That produces `2¹⁸` subsets — including both the **empty relation** `{ }` (0 tuples) and the full 18-tuple product.
trap: Never subtract `1` for the empty set — an empty table is a completely valid relation instance!
```

### Q7 · Guaranteed Superkey Existence

```quiz
q: True or False: In the formal Relational Model, at least one superkey is DEFINITELY present in every relation.
*a | True | Correct! A relation is a mathematical set (no duplicate rows), so all attributes combined always form a superkey.
b | False | Duplicate rows are forbidden in the formal Relational Model, so at least the full attribute set always uniquely identifies every tuple.
explain: Step 1: In the formal Relational Model, a relation is a **set** of tuples — two rows can *never* be entirely identical across all columns. Step 2: Therefore, in the worst case, the **set of all attributes combined** uniquely identifies every row and acts as a superkey. Hence ≥ 1 superkey (and therefore ≥ 1 candidate key) always exists.
trap: This holds for the **formal Relational Model** (sets). SQL tables are **multisets/bags**, so without a key or `UNIQUE` constraint SQL can store completely identical rows.
```

### Q8 · Superkey vs. Candidate Key Check (account table)

```quiz
q: Given account(acct_id, branch_name, balance) where {acct_id} is the only candidate key, is {acct_id, balance} a superkey?
*a | Yes | Correct! Adding attributes to any superkey always yields another superkey (even though it is not minimal).
b | No — balance is redundant | Redundancy disqualifies it from being a CANDIDATE key, NOT from being a superkey!
explain: Every tuple has a unique combination of `(acct_id, balance)` because `acct_id` alone is already unique. By definition, any superset of a superkey is also a superkey — it is just **not minimal**, so it is a non-candidate superkey.
trap: Don't confuse **superkey** (uniqueness only) with **candidate key** (uniqueness *plus* minimality).
```

### Q9 · Repeating Column Check (account table)

```quiz
q: In account(acct_id, branch_name, balance) with rows (A-301, New York, 350), (A-307, Seattle, 275), (A-319, New York, 80), is {branch_name} a superkey?
a | Yes | New York appears on both A-301 and A-319 — branch_name fails uniqueness!
*b | No | Correct! One branch holds multiple accounts, so branch_name cannot uniquely identify a tuple.
explain: In the instance, `New York` repeats across `A-301` and `A-319` (and `Los Angeles` repeats across `A-318` and `A-322`), violating the formal rule `t₁[K] = t₂[K] ⇒ t₁[R] = t₂[R]`. More fundamentally, keys are a **schema-level** constraint: even if a small snapshot happened to show distinct branches, the domain semantics allow multiple accounts per branch.
trap: Never declare a column a key just because a 2-row sample snapshot happens to have no repeats!
```

### Q10 · All-NULL Tuple Check

```quiz
q: In the formal Relational Model, can a complete tuple consist of all NULL values?
a | Yes, at most once per table | Never — Entity Integrity forbids NULL in any PK attribute.
*b | No — NEVER | Correct! Every relation has exactly one PK, and no attribute of the PK can be NULL.
c | Only if the PK is composite | Even for a composite PK (A, B, C), (NULL, 2, 3) is forbidden — NO PK attribute may be NULL.
explain: Step 1: In the formal Relational Model, every relation has **exactly one Primary Key**. Step 2: Every attribute of that PK must satisfy `NOT NULL` (Entity Integrity). Even in a composite PK `(A, B, C)`, *each* individual component must be non-null. Step 3: Thus at least the PK attribute(s) must hold non-null values — an all-`NULL` tuple can never exist.
trap: Keep **Relational Model** separate from **SQL**: an SQL table created *without* a `PRIMARY KEY` constraint can allow an all-`NULL` row.
```

```summary
Practice complete! Jump to the Short Note for rapid formula recall, or continue to Lecture 2E.
```
