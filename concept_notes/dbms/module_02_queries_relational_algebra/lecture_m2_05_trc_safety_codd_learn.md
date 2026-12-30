## 1. Procedural vs Declarative Query Languages

### Intuition / Analogy
Think of ordering lunch at a restaurant versus cooking it yourself.
- If you give a cook an exact recipe ("open the fridge, chop 2 onions, sauté for 5 minutes, add rice, boil for 15 minutes"), you are writing a **procedural** instruction set. That is **Relational Algebra**: you specify both *what* you want and *how* step-by-step operations compute it.
- If you simply tell the waiter "bring me vegetarian fried rice without peanuts," you only describe the properties of the dish you want—you do not prescribe the cooking steps. That is **Tuple Relational Calculus (TRC)**: a **declarative (nonprocedural)** query language rooted in **First-Order Logic (FOL)** using the universal quantifier `∀` ("for all") and existential quantifier `∃` ("there exists").

```figure
id: dbms_arch
caption: Figure 1 — DBMS architecture overview showing how declarative query languages like TRC sit above the relational data and storage layers.
```

### Formal Rule
Every TRC query describes a set of result [[Tuple|tuples]] matching a logical condition (predicate):

```formula
{ t | P(t) }
```

- `t` is a **tuple variable** whose values range over [[Tuple|tuples]] of a particular [[Relation]] schema (same number and types of [[Attribute|attributes]]).
- `P(t)` is a first-order logic predicate (formula) built from atomic conditions, Boolean connectives (`∧`, `∨`, `¬`, `⇒`), and quantifiers (`∀`, `∃`).
- `t[A]` (equivalently `t.A`) denotes the value of [[Tuple]] `t` on [[Attribute]] `A`.
- `t ∈ r` asserts that [[Tuple]] `t` belongs to [[Relation]] instance `r`.
- The result is the **set** of all [[Tuple|tuples]] `t` that make `P(t)` evaluate to true.

### Set vs Multiset Semantics (E. Codd vs SQL)
A subtle rule underpins every TRC result:

| Language / Model | Every [[Relation]] (input, intermediate, output) | Duplicate Rows |
| --- | --- | --- |
| [[Relational Model]] (E. Codd) | **Set** of [[Tuple|tuples]] | Never allowed |
| Relational Algebra | **Set** of [[Tuple|tuples]] | Eliminated automatically |
| Relational Calculus (TRC / DRC) | **Set** of [[Tuple|tuples]] | Eliminated automatically |
| Commercial SQL | **Bag (Multiset)** of [[Tuple|tuples]] | Allowed unless `DISTINCT` or key constraints remove them |

### Worked Walkthrough
When you read `{ S | S ∈ Sailors ∧ S.rating > 7 }`:
1. Take each [[Tuple]] `S` in the `Sailors` [[Relation]].
2. Evaluate the predicate `S.rating > 7` on that [[Tuple]].
3. Keep `S` in the output set if and only if the predicate is true. No algorithm, index choice, or loop order is specified—the DBMS query optimizer picks the execution plan later.

```aside
label: Watch out.
In TRC, duplicate elimination happens implicitly by set theory. If two sailors both have `sname = 'Horatio'`, projecting only `sname` returns `'Horatio'` once—never twice.
```

```summary
TRC is a declarative, set-based query language grounded in first-order logic: `{ t | P(t) }` describes what tuples belong in the answer without specifying how to compute them.
```

## 2. Basic TRC Operations: Select, Project, and Combined

### Intuition / Analogy
- **Selection (`σ`)** acts like a row filter: pass every [[Tuple]] through a sieve and keep whole rows matching a condition.
- **Projection (`Π`)** acts like a column slicer: shrink each surviving row down to only the requested [[Attribute|attributes]] and discard duplicates.
- **Combining both (`Π` over `σ`)** filters rows first and keeps only chosen columns—and in TRC both tests live together inside a single predicate.

### Formal Rules
For schema `R = (A, B)` with [[Relation]] instance `r`:

```formula
Selection:   σ_(B=17)(r)        ≡  { t | t ∈ r ∧ t[B] = 17 }
Projection:  Π_A(r)             ≡  { t | ∃p ∈ r (t[A] = p[A]) }
Combined:    Π_A(σ_(B=17)(r))   ≡  { t | ∃p ∈ r (t[A] = p[A] ∧ p[B] = 17) }
```

Notice how **projection changes the schema of `t`**. Because `t` does not appear in `t ∈ r` and only `t[A]` is mentioned inside the formula, `t` implicitly has [[Degree]] 1 with the single [[Attribute]] `A`.

```aside
label: Watch out.
tone: warn
Slide typo caught (Select Operation): the slide writes `{ t | t ∈ r ∧ B = 17 }`, omitting the tuple variable qualifier on `B`. Always write `t[B] = 17` (or `t.B = 17`) so the predicate unambiguously refers to attribute `B` of tuple `t`.
```

### Worked Walkthrough — Sailors Instance `S3` (Q11)
Query: **Find all sailors with a rating above 7.**

```formula
{ S | S ∈ Sailors ∧ S.rating > 7 }
```

Consider the exact `Sailors` instance `S3` (10 rows):

```schema
name: Sailors (S3)
tag: 10 tuples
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

Evaluating `S.rating > 7` row by row:
- Rows with `sid = 22` (`rating = 7`) and `sid = 64` (`rating = 7`) **fail** because `>` is strict.
- Rows with `sid = 29, 85, 95` (`rating = 1, 3, 3`) **fail**.
- Surviving rows (**5 tuples**): `sid = 31 (Lubber, 8, 55.5)`, `32 (Andy, 8, 25.5)`, `58 (Rusty, 10, 35.0)`, `71 (Zorba, 10, 16.0)`, and `74 (Horatio, 9, 35.0)`.

```summary
Use `t ∈ r` when outputting full rows (`σ`), and introduce a bound variable `∃p ∈ r` whenever projecting a subset of attributes (`Π`) so `t` carries only the output schema.
```

## 3. Set Operations: Union, Intersection, and Set Difference

### Intuition / Analogy
Given two compatible spreadsheets `r` and `s` having the exact same columns:
- **Union (`∪`)** stacks both sheets together and keeps every row appearing in *either* sheet (or both).
- **Intersection (`∩`)** keeps only rows appearing on *both* sheets simultaneously.
- **Set Difference (`−`)** keeps rows present on the first sheet that do *not* appear on the second sheet.

### Formal Rules
For **union-compatible** schemas `R = (A, B, C)` and `S = (A, B, C)` (same [[Degree]] and compatible [[Domain|domains]]):

```formula
Union:           r ∪ s  ≡  { t | t ∈ r ∨ t ∈ s }
Intersection:    r ∩ s  ≡  { t | t ∈ r ∧ t ∈ s }
Set Difference:  r − s  ≡  { t | t ∈ r ∧ t ∉ s }   (i.e. { t | t ∈ r ∧ ¬(t ∈ s) })
```

### Worked Walkthrough
Suppose `r = { (1, a, x), (2, b, y) }` and `s = { (2, b, y), (3, c, z) }`:
- `r ∪ s`: tests `t ∈ r ∨ t ∈ s` → `{ (1, a, x), (2, b, y), (3, c, z) }` (duplicate `(2, b, y)` kept once).
- `r ∩ s`: tests `t ∈ r ∧ t ∈ s` → `{ (2, b, y) }`.
- `r − s`: tests `t ∈ r ∧ t ∉ s` → `{ (1, a, x) }`.

```aside
label: Watch out.
Never drop `t ∈ r` from set difference. `{ t | t ∉ s }` does not anchor `t` to a finite table—it asks for every tuple in the entire universe outside `s`, turning a valid safe query into an unsafe infinite query.
```

```summary
Set operators map directly to Boolean connectives—`∪ → ∨`, `∩ → ∧`, and `− → ∧ ¬`—with `t ∈ r` anchoring set difference to stay safe.
```

## 4. Combining Relations: Cartesian Product and Natural Join

### Intuition / Analogy
- **[[Cartesian Product]] (`×`)** pairs *every* row of `r` with *every* row of `s` unconditionally—like generating all possible shirt-and-pant outfit combinations.
- **[[Natural Join]] (`⋈`)** behaves like a smart [[Cartesian Product]]: it still pairs rows from `r` and `s`, but keeps only pairs whose shared columns match, and prints each shared column once instead of duplicating it.

### Formal Rules
**[[Cartesian Product]]** for disjoint schemas `R = (A, B)` and `S = (C, D)`:

```formula
r × s  ≡  { t | ∃p ∈ r ∃q ∈ s ( t[A] = p[A] ∧ t[B] = p[B] ∧ t[C] = q[C] ∧ t[D] = q[D] ) }
```

Here `t` carries all 4 [[Attribute|attributes]] `(A, B, C, D)`. Its [[Cardinality]] equals `|r| × |s|`.

**[[Natural Join]]** for overlapping schemas `R = (A, B, C, D)` and `S = (B, D, E)` (common [[Attribute|attributes]] `B, D`):

```formula
RA:   r ⋈ s  =  Π_(r.A, r.B, r.C, r.D, s.E)( σ_(r.B = s.B ∧ r.D = s.D)(r × s) )
TRC:  r ⋈ s  ≡  { t | ∃p ∈ r ∃q ∈ s ( t[A] = p[A] ∧ t[B] = p[B] ∧ t[C] = p[C]
                        ∧ t[D] = p[D] ∧ t[E] = q[E] ∧ p[B] = q[B] ∧ p[D] = q[D] ) }
```

*(What about the **Rename (`ρ`)** operator? TRC handles renaming effortlessly through distinct tuple variables like `p, q` and explicit field assignment `t[NewName] = p[OldName]`—no separate operator needed.)*

```aside
label: Watch out.
tone: warn
Slide typo caught (Natural Join): the slide layout ends the formula with a square bracket `]` instead of a curly brace `}`, and separates `σ_(r.B=s.B)` from `∧_(r.D=s.D)` clumsily. The correct RA form is `σ_(r.B = s.B ∧ r.D = s.D)(r × s)`, and TRC always closes with `}`.
```

### Worked Walkthrough
Suppose `r(A, B, C, D) = { (1, 10, x, 5) }` and `s(B, D, E) = { (10, 5, k), (10, 9, m) }`:
- Pair `(1, 10, x, 5)` with `(10, 5, k)`: `p[B]=q[B]` (`10=10`) and `p[D]=q[D]` (`5=5`) both hold → outputs `t = (1, 10, x, 5, k)`.
- Pair `(1, 10, x, 5)` with `(10, 9, m)`: `p[D] ≠ q[D]` (`5 ≠ 9`) → rejected.
- Notice `t[B]` and `t[D]` are stored only once (so output schema is `(A, B, C, D, E)` of [[Degree]] 5, not 7).

```summary
Both `×` and `⋈` bind one `∃` variable per input relation (`∃p ∈ r ∃q ∈ s`); natural join simply adds equality predicates on all common attributes and outputs each common attribute once.
```

## 5. Division in TRC and Universal Quantification

### Intuition / Analogy
Division (`÷`) answers **"for all"** questions: imagine listing `(student, course)` enrollments in `r` and required courses in `s`. Computing `r ÷ s` finds every student enrolled in **every single** required course—even if that student also took extra electives.

### Formal Rule
Let `r` have schema `R = (A₁, …, Aₘ, B₁, …, Bₙ)` and `s` have schema `S = (B₁, …, Bₙ)` (where `S ⊂ R`). The result of `r ÷ s` has schema `R − S = (A₁, …, Aₘ)`.

**Shorthand form shown on the lecture slide:**

```formula
r ÷ s  =  { t | t ∈ Π_(R−S)(r) ∧ ∀u ∈ s (tu ∈ r) }
```

Here `tu` denotes the concatenation of tuple `t` (over `R − S`) and tuple `u` (over `S`) into a single tuple over `R`.

**Pure TRC expansion (without borrowing the RA `Π` symbol):**

```formula
r ÷ s  ≡  { t | (∃p ∈ r (t[A₁,…,Aₘ] = p[A₁,…,Aₘ]))
                ∧ ∀u ∈ s (∃q ∈ r (q[A₁,…,Aₘ] = t[A₁,…,Aₘ] ∧ q[B₁,…,Bₙ] = u[B₁,…,Bₙ])) }
```

```aside
label: Watch out.
tone: warn
Slide notation slip (Division): the slide writes `∏_(R−s)(r)` with a lowercase `s` (relation instance) instead of uppercase `S` (schema), and borrows the RA projection symbol `Π` inside TRC. In pure TRC, replace `t ∈ Π_(R−S)(r)` with `∃p ∈ r (t[A₁,…,Aₘ] = p[A₁,…,Aₘ])`.
```

### Worked Walkthrough
Let `r(A, B) = { (a1, b1), (a1, b2), (a1, b3), (a2, b1), (a3, b1), (a3, b2) }` and `s(B) = { (b1), (b2) }`:
- Candidate `t = (a1)`: `∃p ∈ r` holds. For `u = (b1)`, `(a1, b1) ∈ r` ✓. For `u = (b2)`, `(a1, b2) ∈ r` ✓. **Included** (extra `(a1, b3)` does not disqualify `a1`).
- Candidate `t = (a2)`: for `u = (b2)`, `(a2, b2) ∉ r` ✗. **Excluded**.
- Candidate `t = (a3)`: `(a3, b1) ∈ r` ✓ and `(a3, b2) ∈ r` ✓. **Included**.
- Result: `{ (a1), (a3) }`.
- **Empty-divisor edge case (`s = ∅`)**: `∀u ∈ ∅ (...)` is vacuously true for every candidate `t`, and the guard `t ∈ Π_(R−S)(r)` keeps the output equal to `Π_(R−S)(r)`—matching the RA definition of division safely!

```summary
Division `r ÷ s` pairs a domain guard `t ∈ Π_(R−S)(r)` with `∀u ∈ s (tu ∈ r)`, making "for all" queries natural and concise in TRC.
```

## 6. Quantifier Rules and Finding Max / Min Salary

### Intuition / Analogy
Universal (`∀`) and existential (`∃`) quantifiers act like strict versus lenient gatekeepers, so they pair with *opposite* Boolean connectives when restricted to a table `P`.
- Saying **"Every student in CS passed"** means: *if* a person is in CS, *then* they passed (`⇒`). Saying "every person in the universe is in CS *and* passed" would falsely require non-students to be in CS!
- Saying **"Some student in CS passed"** means: there exists a person who *is* in CS *and* passed (`∧`). Saying "there exists a person such that *if* they are in CS *then* they passed" would be trivially true as soon as there is one person who is not a CS student!

### Formal Quantifier Bounding Rules
From the teacher's first-order logic note:

```formula
Universal:    ∀x ∈ P (f(x))  ≡  ∀x ( x ∈ P  ⇒  f(x) )
Existential:  ∃x ∈ P (f(x))  ≡  ∃x ( (x ∈ P) ∧ f(x) )
```

*(Never mix `∀x ∈ P ⇒ f(x)`—either keep `∈ P` inside the quantifier header with parentheses `∀x ∈ P (f(x))`, or move `x ∈ P` right after `∀x (` before `⇒`.)*

### Worked Walkthrough 1 — Maximum Salary (and Slide Bug Catch!)
Schema: `salary = (employee, salary-amount)`.
Goal: **Find the maximum `salary-amount`.**

The slide prints:
`{ t | ∀p ∈ salary ⇒ p[salary-amount] ≤ t[salary-amount] }`

```aside
label: Watch out.
tone: warn
CRITICAL slide bugs (Max Salary): (1) Missing `t ∈ salary ∧`! Without bounding `t` to `salary`, if the largest salary is 50,000 then 50,001, 50,002, 999,999, … ALL satisfy `p[salary-amount] ≤ t[salary-amount]`, producing infinite tuples (unsafe!). (2) Malformed quantifier syntax `∀p ∈ salary ⇒ ...` mixes bounded notation with `⇒`.
```

Corrected queries:

```formula
Full tuple (TRC-1):         { t | t ∈ salary ∧ ∀p ∈ salary (p[salary-amount] ≤ t[salary-amount]) }
Only salary-amount (TRC-2): { t | ∃x ∈ salary (t[salary-amount] = x[salary-amount]
                                    ∧ ∀p ∈ salary (p[salary-amount] ≤ x[salary-amount])) }
```

### Worked Walkthrough 2 — Minimum Salary (Why `t.a = 30` Breaks It!)
Using shorthand `S` for `salary` with attribute `a` for `salary-amount`, suppose `S` contains salaries `{50, 60, 70}`.
- **Broken attempt** (tested on the board): `{ t | ∀x ∈ S (t.a ≤ x.a) }`.
  Plug in `t.a = 30` (a value not even in `S`!): `30 ≤ 50`, `30 ≤ 60`, `30 ≤ 70` — all true! So `30` (and `29`, `0`, `−100`, …) wrongly enters the output (**unsafe**).
- **Correct TRC-1 (whole employee tuple with min salary):**
  `{ t | t ∈ S ∧ ∀x (x ∈ S ⇒ t.a ≤ x.a) }`
- **Correct TRC-2 (only the min salary value `a`):**
  `{ t | ∃y ∈ S (t.a = y.a ∧ ∀x (x ∈ S ⇒ y.a ≤ x.a)) }`

```aside
label: Watch out.
tone: warn
Slide syntax slip (Min Salary): the board rewrite writes `∀x ∈ S ⇒ (t.a ≤ x.a)` and omits the `∃y ∈ S (t.a = y.a ∧ ...)` binding in TRC-2. Always bind `t` to an actual tuple in `S` and separate `∀x ∈ S ( ... )` cleanly from `∀x (x ∈ S ⇒ ... )`.
```

```summary
Pair `∀` with `⇒` and `∃` with `∧`—and always bind the output variable `t` to a table in max/min TRC queries so out-of-table numbers like `30` cannot leak in.
```

## 7. Free vs Bound Variables and Two Writing Styles (TRC-1 vs TRC-2)

### Intuition / Analogy
Think of a TRC query like a function signature `{ output | body }`:
- Every **output tuple variable** sitting to the left of `|` is a **free variable**—it represents the answer being returned.
- Every other **helper tuple variable** inside the body must be **bound (quantified)** by `∃` or `∀`—otherwise the reader wouldn't know what values that variable ranges over!

The instructor teaches two equivalent ways to construct TRC queries:
- **TRC-1 (`Relation / Logic → Result`)**: Start directly by placing `t` inside the primary [[Relation]] (`t ∈ R`), apply filtering logic, and project whichever fields of `t` you want on the left of `|` (e.g., `{ t.sname | ... }`, or even multi-variable `{ t₁.sname, t₂.bid, t₂.day | ... }` where both `t₁` and `t₂` stay free).
- **TRC-2 (`Result → Logic`, textbook standard)**: Keep a **single abstract free variable `t`** on the left (`{ t | ... }`) and ask *"why / from where is each tuple in the final result coming?"* Assign every output column explicitly (`t.col = x.col`, or `t = x` for whole-tuple equality).

### Worked Comparison — `σ_(A=10)(R)`
When outputting the **whole [[Tuple]] of one [[Relation]]**, TRC-1 and TRC-2 look nearly identical:

| Style | Query for `σ_(A=10)(R)` | How `t` gets its schema & values |
| --- | --- | --- |
| **TRC-1** | `{ t | t ∈ R ∧ t.A = 10 }` | `t` ranges directly over `R` |
| **TRC-2** | `{ t | ∃x ∈ R (t = x ∧ x.A = 10) }` | `t = x` means equality of *each corresponding* [[Attribute]] |

**Where does the difference appear?** Whenever the output needs **some [[Attribute|attributes]] of a [[Relation]]** (projection) or **[[Attribute|attributes]] from multiple [[Relation|relations]]** (join).

### Free vs Bound Variable Checklist
1. Check every variable appearing **left of `|`** → **must be FREE** (no `∃`/`∀` wrapping it).
2. Check every variable appearing **only right of `|`** → **must be BOUND** (`∃` or `∀`).
3. In TRC-2, `t` is the **only** free variable allowed.
4. In multi-variable TRC-1 like `{ t₁.sname, t₂.bid, t₂.day | t₁ ∈ Sailors ∧ t₂ ∈ Reserves ∧ t₁.sid = t₂.sid }`, both `t₁` and `t₂` are output variables (both free), and any additional variable must be quantified.

```summary
Output variables stay free and every helper variable must be quantified; TRC-1 projects on the left (`Relation → Result`), while TRC-2 binds a single free `t` on the right (`Result → Logic`).
```

## 8. Sailors–Boats–Reserves Walkthroughs: Single-Table & Join Queries

All remaining query walkthroughs share this classic three-table schema:

```schema
name: Sailors
tag: entity
pk: sid
cols: sid | sname | rating | age
integer | string | integer | real
```

```schema
name: Boats
tag: entity
pk: bid
cols: bid | bname | color
integer | string | string
```

```schema
name: Reserves
tag: relationship
pk: sid, bid, day
cols: sid | bid | day
integer | integer | date
```

*(Here `sid` is a [[Candidate Key|CK]] in `Sailors`, `bid` is a [[Candidate Key|CK]] in `Boats`, and `Reserves.sid` / `Reserves.bid` act as [[Foreign Key|foreign keys]] referencing them.)*

### 1. Names and Ages of Sailors with Rating > 7 (Q12)
- **TRC-2**: `{ P | ∃S ∈ Sailors (S.rating > 7 ∧ P.name = S.sname ∧ P.age = S.age) }`
- Notice `P` does not range over any [[Relation]]—its schema is implicitly `(name, age)` (exactly the fields mentioned on `P`).
- Result on `S3` (**5 tuples**): `(Lubber, 55.5)`, `(Andy, 25.5)`, `(Rusty, 35.0)`, `(Zorba, 16.0)`, `(Horatio, 35.0)`. *(Note: `sid = 64`, Horatio age 35.0, has rating 7 and is excluded; `sid = 74`, Horatio age 35.0, has rating 9 and is included.)*

### 2. Sailor ID vs Sailor Name, Boat ID, and Reservation Date (Q13)
- **Variant A (ask for `sid`, `bid`, `day`)**: Only `Reserves` is needed! Every column lives in `Reserves`, so `{ t | t ∈ Reserves }` returns the entire `Reserves` table.
- **Variant B (ask for `sname`, `bid`, `day` — Q13)**: Needs `Sailors` and `Reserves`.
  - Board sample trace: `Sailors: (s1, a)` + `Reserves: (s1, b1, 20)` → output `(a, b1, 20)`.
  - **TRC-1**: `{ t₁.sname, t₂.bid, t₂.day | t₁ ∈ Sailors ∧ t₂ ∈ Reserves ∧ t₁.sid = t₂.sid }`
  - **TRC-2**: `{ t | ∃x ∈ Sailors ∃y ∈ Reserves (t.sname = x.sname ∧ x.sid = y.sid ∧ t.bid = y.bid ∧ t.day = y.day) }`
  - **Textbook Q13**: `{ P | ∃R ∈ Reserves ∃S ∈ Sailors (R.sid = S.sid ∧ P.bid = R.bid ∧ P.day = R.day ∧ P.sname = S.sname) }` *(Slide note: missing opening `(` before `R.sid = S.sid` corrected here.)*

### 3. Sailors Who Reserved Boat 103 (`sid` vs `sname` — Q1)
- **Ask for `sid` (only `Reserves` needed!)**:
  - **TRC-1**: `{ t.sid | t ∈ Reserves ∧ t.bid = 103 }`
  - **TRC-2**: `{ t | ∃x ∈ Reserves (t.sid = x.sid ∧ x.bid = 103) }`
  - *(Note: assumes referential integrity—every `Reserves.sid` exists in `Sailors`.)*
- **Ask for `sname` (`Sailors` + `Reserves` needed — Q1)**:
  - Board trace: `Sailors: (s1, a)` + `Reserves: (s1, 103)` → output `a`.
  - **TRC-1**: `{ t.sname | t ∈ Sailors ∧ ∃x ∈ Reserves (x.sid = t.sid ∧ x.bid = 103) }`
  - **TRC-2**: `{ t | ∃x ∈ Sailors ∃y ∈ Reserves (t.sname = x.sname ∧ x.sid = y.sid ∧ y.bid = 103) }`
  - **Textbook Q1**: `{ P | ∃S ∈ Sailors ∃R ∈ Reserves (R.sid = S.sid ∧ R.bid = 103 ∧ P.sname = S.sname) }`

### 4. Sailors Who Reserved a Red Boat (`sid` vs `sname` — Q2)
- **Ask for `sid` (`Reserves` + `Boats` only — `Sailors` not needed!)**:
  - **TRC-1**: `{ t.sid | t ∈ Reserves ∧ ∃x ∈ Boats (t.bid = x.bid ∧ x.color = 'red') }`
  - **TRC-2**: `{ t | ∃x ∈ Reserves ∃y ∈ Boats (t.sid = x.sid ∧ x.bid = y.bid ∧ y.color = 'red') }`
- **Ask for `sname` (all three tables required — Q2)**:
  - Board trace: `Sailors: (s1, a)`, `Reserves: (s1, b1)`, `Boats: (b1, red)` → output `a`.
  - **TRC-1**: `{ t.sname | t ∈ Sailors ∧ ∃x ∈ Reserves ∃y ∈ Boats (t.sid = x.sid ∧ x.bid = y.bid ∧ y.color = 'red') }`
  - **TRC-2**: `{ t | ∃x ∈ Sailors ∃y ∈ Reserves ∃z ∈ Boats (t.sname = x.sname ∧ x.sid = y.sid ∧ y.bid = z.bid ∧ z.color = 'red') }`
  - **Textbook Q2 (nested and flat forms — equivalent)**:
    - Nested: `{ P | ∃S ∈ Sailors ∃R ∈ Reserves (R.sid = S.sid ∧ P.sname = S.sname ∧ ∃B ∈ Boats (B.bid = R.bid ∧ B.color = 'red')) }`
    - Flat: `{ P | ∃S ∈ Sailors ∃R ∈ Reserves ∃B ∈ Boats (R.sid = S.sid ∧ B.bid = R.bid ∧ B.color = 'red' ∧ P.sname = S.sname) }`

```aside
label: Watch out.
Before joining extra tables, check which columns the query needs. Asking for `sid` only skips `Sailors` (assuming foreign-key integrity on `Reserves.sid`), saving an unnecessary quantifier.
```

```summary
Include only the tables whose attributes are actually needed for the condition or output, and chain foreign-key equalities (`sid = sid`, `bid = bid`) with `∃` variables.
```

## 9. Self-Joins and "For All" Queries on Sailors–Boats–Reserves

### 1. Names of Sailors Who Have Reserved at Least Two Boats (Q7)
- **Intuition**: Think of comparing two copies of `Reserves` side-by-side (`x` and `y`) for the same sailor (`s1`): one reservation for boat `b1`, another for boat `b2`, with `b1 ≠ b2`.
- **Trap**: Checking only `x ≠ y` is **wrong**! A sailor who reserved the *same* boat `b1` on two different dates has two distinct `Reserves` tuples, yet only reserved *one* boat. You must require **`x.bid ≠ y.bid`**!
- **TRC-1**: `{ t.sname | t ∈ Sailors ∧ ∃x ∈ Reserves ∃y ∈ Reserves (t.sid = x.sid ∧ t.sid = y.sid ∧ x.bid ≠ y.bid) }`
- **TRC-2**: `{ t | ∃x ∈ Sailors ∃y ∈ Reserves ∃z ∈ Reserves (t.sname = x.sname ∧ x.sid = y.sid ∧ y.sid = z.sid ∧ y.bid ≠ z.bid) }`
- **Textbook Q7**: `{ P | ∃S ∈ Sailors ∃R1 ∈ Reserves ∃R2 ∈ Reserves (S.sid = R1.sid ∧ R1.sid = R2.sid ∧ R1.bid ≠ R2.bid ∧ P.sname = S.sname) }`
  *(Slide typo & notation note: textbook Q7 omits `∃` before `S ∈ Sailors` — printing `S ∈ Sailors ∃R1 ∈ Reserves...` — and the board writes chained `t.sid = x.sid = y.sid`; in formal logic write `∃S ∈ Sailors` and `t.sid = x.sid ∧ x.sid = y.sid`.)*

### 2. Names of Sailors Who Have Reserved ALL Boats (Q9)

```figure
id: keys_hierarchy
caption: Figure 2 — Candidate keys uniquely identify each sailor (`sid`) and boat (`bid`), allowing division-style universal quantification over `Boats`.
```

- **Intuition**: Pick a sailor `x = (a, s1)` from `Sailors`. Now inspect **every** boat `y = (bᵢ)` in `Boats` (`b1, b2, …`). Each time, ask: *"Does there exist a reservation `z ∈ Reserves` connecting `x.sid = z.sid` and `y.bid = z.bid`?"* If yes for every boat, emit `x.sname`.
- **TRC-1**: `{ t.sname | t ∈ Sailors ∧ ∀y ∈ Boats (∃z ∈ Reserves (t.sid = z.sid ∧ y.bid = z.bid)) }`
- **TRC-2 (safe even if `Boats = ∅`)**: `{ t | ∃x ∈ Sailors (t.sname = x.sname ∧ ∀y ∈ Boats (∃z ∈ Reserves (x.sid = z.sid ∧ y.bid = z.bid))) }`
- **Textbook Q9**: `{ P | ∃S ∈ Sailors ∀B ∈ Boats (∃R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid ∧ P.sname = S.sname)) }`

```aside
label: Watch out.
tone: warn
Subtle edge case in textbook Q9: `P.sname = S.sname` is placed *inside* `∀B ∈ Boats (...)`. When `Boats` is non-empty, both forms match. If `Boats = ∅`, the universal quantifier is vacuously true and `P.sname = S.sname` is never enforced—making `P.sname` unconstrained (unsafe)! Keeping `P.sname = S.sname` *outside* `∀B ∈ Boats` guarantees safety even when `Boats` is empty.
```

### 3. Sailors Who Have Reserved ALL Red Boats (Q14 — Whole Sailor Tuple)
Notice the wording says *"Find **sailors**"* (not names), so the output is the full 4-[[Attribute]] `Sailors` tuple `(sid, sname, rating, age)`.
Board trace: `Sailors: (s1, …)`, `Boats: (b1, red), (b2, red)`, `Reserves: (s1, b1), (s1, b2)` → keep `s1`.

- **TRC-1**:
  `{ t | t ∈ Sailors ∧ ∀z ∈ Boats ((z.color = 'red') ⇒ ∃y ∈ Reserves (y.sid = t.sid ∧ y.bid = z.bid)) }`
- **TRC-2 (`t = x` expands to all 4 columns: `sid, sname, rating, age`)**:
  `{ t | ∃x ∈ Sailors (t = x ∧ ∀z ∈ Boats ((z.color = 'red') ⇒ ∃y ∈ Reserves (y.sid = x.sid ∧ y.bid = z.bid))) }`
- **Textbook Q14 (implication form)**:
  `{ S | S ∈ Sailors ∧ ∀B ∈ Boats (B.color = 'red' ⇒ (∃R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid))) }`
- **Textbook Q14 (implication-free form using `p ⇒ q ≡ ¬p ∨ q`)**:
  `{ S | S ∈ Sailors ∧ ∀B ∈ Boats (B.color ≠ 'red' ∨ (∃R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid))) }`
  English reading: *"For all boats `B`, either `B` is not red, or sailor `S` has reserved `B`."*
- **Slide-reported answer on instances `B1, R2, S3`**: `Sailors` tuples with **`sid = 22` and `sid = 31`** *(note: `B1` and `R2` tables are omitted from the slide deck, so this quotes the textbook slide directly).*

```aside
label: Watch out.
tone: warn
Two traps caught on Q14: (1) Replacing `⇒` with `∧` gives `∀B ∈ Boats (B.color = 'red' ∧ ∃R ...)`, which wrongly insists that *every boat in the entire table is red*. (2) Minor board slips on the TRC-2 slides: one closing `)` is missing in both the TRC-1 (`∀z ∈ Boat (...)`) and TRC-2 (`∃x ∈ Sailor (...)`) board expressions, and the `t = x` callout box lists `sid`, `sname`, `rating` with `...` instead of writing out `t.age = x.age`.
```

```summary
"At least two" uses a self-join with `bid ≠ bid`; "all" uses `∀`; and "all red" uses `∀` with `⇒` (equivalently `B.color ≠ 'red' ∨ ...`) so non-red boats pass without blocking the sailor.
```

## 10. Safe vs Unsafe TRC Queries

### Intuition / Analogy
The database stored on disk is the **real finite data**. If a query reaches *outside* the database and invents values from the infinite universe of all integers or strings (like "give me every number that is NOT my phone number"), no computer can finish printing the answer!

Consider this exact `Student` instance from the lecture:

```schema
name: Student
tag: 3 tuples (complete instance)
pk: sid
cols: sid | sname
s1 | a
s2 | a
s3 | b
```

- Returning `(s1, a)` uses actual data from the instance → **safe** *(note: the board wrote `"s, a"`, dropping subscript `1` from `s1`)*.
- Returning `(s4, a)` pulls `s4`, which does **not** exist anywhere in the instance → **unsafe**.

```aside
label: Watch out.
tone: warn
CRITICAL slide typo caught (Safe Query definition): the slide reads *"If a TRC Query Provides **All** Data which is **NOT** in the Database then that TRC Query is **safe**."* The red underlined word **`NOT`** was left over when adapting the previous "Unsafe Query" slide—it flips the definition backwards! Intended rule: a safe query draws its output exclusively from the active database domain (plus constants appearing in the query) and yields a finite result.
```

### Precision Note: Active Domain vs Existing Rows
Two standard textbook definitions appear in the slides:
1. **Finiteness (Elmasri & Navathe)**: A safe expression is guaranteed to yield a **finite number of tuples** for any database instance; otherwise it is unsafe.
2. **Active-domain / Domain-independence (NPTEL / Ramakrishnan)**: An unsafe expression can produce **constants / values that do not appear in any [[Relation]] instance of the database** (or query literals).

Notice the nuance! A [[Tuple]] like `(s1, b)` does not appear as an existing row in `Student`, yet `{ t | ∃x ∈ Student ∃y ∈ Student (t.sid = x.sid ∧ t.sname = y.sname) }` **is completely safe** because every constant (`s1`, `b`) comes from `dom(Student) = {s1, s2, s3, a, b}`—finite and independent of the ambient universe!

### Relationship Between "Unsafe" and "Infinite Result"
- **Infinite output ⇒ DEFINITELY unsafe.** (Because real database data is always finite.)
- **Unsafe ⇒ NOT necessarily infinite output** *(though usually it is)*.
  Imagine every [[Attribute]] has a **finite [[Domain]]** (enforced by a [[Domain Constraint]]), drawn as a finite rectangle containing circle `R` (the actual DB rows). The query `{ t | t ∉ R }` still outputs a finite number of tuples (the region inside the rectangle but outside `R`), yet it depends on the external universe outside `R`—so it remains **unsafe (domain-dependent)**.

### Classic Unsafe Query Examples (All Equivalent Unrestricted Negations)

| Unsafe Query | Why It Fails |
| --- | --- |
| `{ t | t ∉ S }` | Returns all tuples in the universe not in `S` (unbounded / infinite over infinite domains) |
| `{ t | ¬(t ∈ S) }` | Identical meaning to `t ∉ S` |
| `{ S | ¬(S ∈ Sailors) }` | Syntactically valid, yet asks for infinitely many tuples outside `Sailors` |
| `{ s.rollNo | ¬student(s) }` | Predicate form returning infinite `rollNo` values not in `student` |
| `{ t | NOT(EMPLOYEE(t)) }` | Yields infinitely many non-EMPLOYEE tuples from the universe |

```summary
A TRC query is safe when its result is finite and depends only on values in the active database domain (and query literals); unrestricted negation like `{ t | t ∉ S }` is the textbook unsafe query.
```

## 11. Expressive Power: RA, Safe TRC, Safe DRC, and All TRC

### Intuition / Analogy
Think of query languages as toolboxes. You can prove two toolboxes are equally powerful if *every* job done with Toolbox A can also be done with Toolbox B, and *vice versa*. Here the two toolboxes are **basic Relational Algebra (`{σ, Π, ×, ∪, ρ, −}`)** and **Safe Relational Calculus**—both **Tuple Relational Calculus (TRC)** and **Domain Relational Calculus (DRC)**.

### Formal Equivalences (Codd's Theorem & Relational Completeness)

```formula
Safe DRC  ≡  Safe TRC  ≡  Relational Algebra  ( { σ, Π, ×, ∪, ρ, − } )
Relational Algebra  <  All TRC Queries  (strict subset!)
```

- **RA → Safe TRC** (*proven directly in this lecture*): Every operator in `{σ, Π, ×, ∪, ρ, −}` (and derived operators `∩`, `⋈`, `÷`) has an equivalent **safe** TRC expression.
- **Safe TRC → RA** (*proven by E. F. Codd*): Every **safe** TRC query can be translated into an equivalent Relational Algebra expression.
- **Why `RA < All TRC` (strictly less expressive than *unrestricted* TRC)**: An unsafe query like `{ t | t ∉ S }` exists in unrestricted TRC, yet **cannot** be expressed in Relational Algebra (no operator in RA can manufacture tuples outside the database relations!).

| Query Language | Relative Expressive Power | GATE Priority (per lecture) |
| --- | --- | --- |
| Relational Algebra (`σ, Π, ×, ∪, ρ, −`) | Baseline (= Safe TRC = Safe DRC) | **Most Important** |
| **Safe TRC** | Equivalent to RA | **Important** |
| **Safe DRC** (Domain RC) | Equivalent to RA & Safe TRC | Not required for GATE |
| **All TRC** (incl. unsafe) | Strictly **more** powerful than RA (contains `{ t | t ∉ S }`) | Tested via Safe/Unsafe concepts |

*(Scope context: Neither basic Relational Algebra nor Safe TRC/DRC supports aggregation like `SUM`/`AVG`/`COUNT`, grouping, or arbitrary recursive queries such as transitive closure without extensions.)*

```summary
By Codd's theorem, `Safe DRC ≡ Safe TRC ≡ Relational Algebra`, while unrestricted TRC is strictly larger because it permits unsafe queries like `{ t | t ∉ S }` that RA cannot express.
```

## 12. Quick Mental Checklist for Writing & Checking TRC Queries

Follow this ordered workflow on every exam query to stay fast and bug-free:

```steps
1 | Identify minimum tables | Pick only relations containing needed output or filter attributes (skip `Sailors` if only `sid` is requested).
2 | Choose output style | Use TRC-1 (`{ t.col | t ∈ R ∧ ... }`) or TRC-2 (`{ t | ∃x ∈ R (t.col = x.col ∧ ...) }`). For whole-tuple outputs, TRC-1 is shorter.
3 | Bound every variable | Left of `|` → FREE. Everywhere else → bound by `∃` or `∀`. Remember `∀x ∈ P (f(x))` ≡ `∀x (x ∈ P ⇒ f(x))` and `∃x ∈ P (f(x))` ≡ `∃x (x ∈ P ∧ f(x))`.
4 | Check "at least two" & "all" | "At least two" needs a self-join with key inequality (`x.bid ≠ y.bid`). "All red" needs `∀B ∈ Boats (B.color = 'red' ⇒ ...)` — never `∧`.
5 | Audit safety & edge cases | Ensure `t` is bounded to a relation (watch max/min and `r − s`). Check empty-table behavior (keep `P.sname = S.sname` outside `∀B ∈ Boats`). Verify no unrestricted `t ∉ S`.
```

### Complete RA-to-TRC Recap Table

| RA Operator | TRC Equivalent |
| --- | --- |
| `σ_(B=17)(r)` | `{ t | t ∈ r ∧ t[B] = 17 }` |
| `Π_A(r)` | `{ t | ∃p ∈ r (t[A] = p[A]) }` |
| `Π_A(σ_(B=17)(r))` | `{ t | ∃p ∈ r (t[A] = p[A] ∧ p[B] = 17) }` |
| `r ∪ s` | `{ t | t ∈ r ∨ t ∈ s }` |
| `r ∩ s` | `{ t | t ∈ r ∧ t ∈ s }` |
| `r − s` | `{ t | t ∈ r ∧ t ∉ s }` |
| `r × s` | `{ t | ∃p ∈ r ∃q ∈ s (t[A]=p[A] ∧ t[B]=p[B] ∧ t[C]=q[C] ∧ t[D]=q[D]) }` |
| `r ⋈ s` | `{ t | ∃p ∈ r ∃q ∈ s (t[A]=p[A] ∧ t[B]=p[B] ∧ t[C]=p[C] ∧ t[D]=p[D] ∧ t[E]=q[E] ∧ p[B]=q[B] ∧ p[D]=q[D]) }` |
| `r ÷ s` | `{ t | ∃p ∈ r (t[A]=p[A]) ∧ ∀u ∈ s (∃q ∈ r (q[A]=t[A] ∧ q[B]=u[B])) }` |

*(Note: the lecture recap slide listed `σ, π, ×, ∪, ∩, ⋈, ÷`, omitting `−` and `ρ`, though both belong to the complete RA operator set covered across the deck.)*

```summary
Five quick checks—minimal tables, TRC-1/TRC-2 choice, quantifier pairing, distinctness/implication logic, and domain safety—catch virtually every GATE TRC mistake.
```
