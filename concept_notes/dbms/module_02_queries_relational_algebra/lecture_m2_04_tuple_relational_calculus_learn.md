## 1. Procedural vs Declarative Languages & Tuple Variables

**Intuition / Analogy.** Think of ordering dinner. If you walk into a kitchen and give step-by-step instructions ("chop onions, heat oil for 2 minutes, fry spices, stir in tomatoes"), you are acting like **Relational Algebra (RA)**: you specify *what* you want **and** *how* to compute it, including the exact order of operations—just like an algorithm or recipe. If instead you hand a waiter a clear description of the dish you want ("paneer tikka, medium spice, no cashews") and let the kitchen decide the cooking order, you are acting like **Tuple Relational Calculus (TRC)**: you specify *only what* you want, never *how* or in what order to compute it.

Now compare with basic math. When you write `x + y = 5`, both `x` and `y` are **integer variables** holding one integer value at a time (for example, `6 + (-1) = 5` satisfies the condition). TRC plays the exact same game—except instead of integers, every variable is a **tuple variable** holding one entire row ([[Tuple]]) of a [[Relation]] at a time.

```figure
id: dbms_arch
caption: Figure 1 — High-level DBMS architecture showing where query languages like TRC sit above execution planning and storage.
```

**Formal Rule.**

```formula
{ t | P(t) }
```

- **Tuple variable (`t`):** ranges over [[Tuple]]s of a [[Relation]] schema; every [[Tuple]] assigned to `t` shares the same number ([[Degree]]) and types ([[Domain]]) of fields.
- **Membership (`t ∈ r`):** states that [[Tuple]] variable `t` takes values from [[Relation]] `r`.
- **Field access (`t.A` or `t[A]`):** denotes the value of [[Attribute]] `A` in the [[Tuple]] currently bound to `t`.
- **Predicate / formula (`P(t)`):** a First-Order Logic (FOL) condition describing the desired [[Tuple]]s, built using quantifiers (`∀`, `∃`), connectives (`∧`, `∨`, `¬`, `→`), and comparisons (`=`, `≠`, `<`, `≤`, `>`, `≥`).
- **Result:** the *set* of all [[Tuple]]s `t` (no duplicates, because the [[Relational Model]] uses set semantics) for which `P(t)` evaluates to true.

| Property | Relational Algebra (RA) | Tuple Relational Calculus (TRC) |
|---|---|---|
| Language paradigm | Procedural (non-declarative) | Declarative (nonprocedural) |
| Specifies *what* is wanted? | Yes | Yes |
| Specifies *how* / operation order? | Yes (e.g., `π_A(R ⋈ S)` executes join then project) | No (query states only the logical condition) |
| Variable unit | Entire [[Relation]]s transformed by operators | Individual [[Tuple]]s (`t ∈ r`) |
| Mathematical foundation | Set algebra operators (`σ, π, ∪, −, ×, ⋈, ÷`) | Subset of First-Order Logic (`∀, ∃, ∧, ∨, ¬, →`) |

```aside
label: Study tip.
The more you study TRC only as rigid formal grammar, the harder it looks. Think *logically*—ask "which rows make this sentence true?"—and TRC becomes easier than Relational Algebra on most queries.
```

**Worked Walkthrough.** Suppose you see `{ t | t ∈ Sailors ∧ t.rating > 7 }`. Read the vertical bar `|` as "such that". Left of `|` tells you what gets returned (whole [[Tuple]] `t`); right of `|` gives the rule every returned [[Tuple]] must pass (`t` comes from `Sailors`, and its `rating` is strictly above `7`). There is no loop syntax and no instruction about indexes or scan order—just a mathematical filter.

```summary
TRC is a declarative, First-Order Logic query language written as `{ t | P(t) }`: it states what tuples belong in the answer without specifying evaluation order.
```

## 2. Two Ways to Write TRC Queries: Way-1 vs Way-2

**Intuition / Analogy.** Imagine reading a detective report in two styles. **Style 1 (Way-1 / TRC-1)** starts with the raw evidence on the table (`t ∈ R`), walks through the logic forward, and hands over whatever columns you want at the end (**Logic → Result**). **Style 2 (Way-2 / TRC-2)** starts by imagining a candidate row `t` already sitting in the final answer table, then asks: *"What evidence must exist in the input tables to justify putting `t` here?"* (**Result → Logic**). Way-2 feels stranger at first, yet it captures the true declarative spirit of TRC—and you *must* read both fluently because textbooks disagree and GATE tests both.

**Formal Rule.**

```steps
1 | Way-1 (TRC-1): Logic → Result | Pick source tuple variable(s) first (e.g., `t ∈ r`), filter on the RHS, and project or pair on the LHS (e.g., `t.A` or `t₁, t₂`).
2 | Way-2 (TRC-2): Result → Logic | Put exactly ONE free tuple variable `t` on the LHS; bind every source variable on the RHS with `∃` or `∀`, equating `t`'s attributes to the source attributes that supply them.
```

| Source / Textbook | Convention Used | Example for `π_A(r)` on `r(A, B, C)` |
|---|---|---|
| Korth (Silberschatz et al.) | Way-2 only | `{ t \| ∃ x ∈ r (t.A = x.A) }` |
| Ramakrishnan & Gehrke | Way-2 only | `{ t \| ∃ x ∈ r (t[A] = x[A]) }` |
| Navathe (Elmasri & Navathe) | Way-1 only | `{ t.A \| t ∈ r }` |
| University notes / articles | Either Way-1 or Way-2 | Both appear |
| GATE CS | **Both Way-1 and Way-2** | Must recognize both as equivalent |

```aside
label: Terminology note.
The labels "TRC-1" (Way-1) and "TRC-2" (Way-2) are course shorthand used to separate the two styles clearly—standard textbooks do not name them TRC-1 and TRC-2, though every textbook uses one of these two patterns.
```

**Worked Walkthrough.** On `r(A, B, C)`, compare how both styles ask for `π_A(r)`:
- **TRC-1:** `{ t.A | t ∈ r }` — sweep through each `t ∈ r` and collect `t.A`.
- **TRC-2:** `{ t | ∃ x ∈ r (x.A = t.A) }` — include a single-column tuple `t` in the answer if and only if some row `x` in `r` has the same `A`-value.

Notice that TRC-1 and TRC-2 are **logically equivalent** (`TRC-1 ≡ TRC-2`), yet TRC-2 has a huge formal benefit we will confirm across cross products and joins: **strictly one free variable (`t`)** on the LHS, with every variable on the RHS quantified (bound).

```summary
Master both Way-1 (Logic → Result, Navathe style) and Way-2 (Result → Logic, Korth/Ramakrishnan style, one free variable `t`) because GATE uses both.
```

## 3. Selection Operation (`σ`)

**Intuition / Analogy.** Selection keeps complete rows (same schema as the input [[Relation]]) that satisfy a row-level condition. Think of stamping "PASS" on every row of a table that passes a test and discarding the rest.

**Formal Rule.** For `R = (A, B)` and RA query `σ_{B=17}(r)`:

```formula
Way-1 (TRC-1):  { t | t ∈ r ∧ t.B = 17 }     (equivalently { t | R(t) ∧ t[B] = 17 })
Way-2 (TRC-2):  { t | ∃ x ∈ r (t.A = x.A ∧ t.B = x.B ∧ x.B = 17) }
```

```aside
label: Watch out.
A shorthand slide prints `{ t | t ∈ r ∧ B = 17 }` without `t.` before `B`. In proper TRC, always qualify every [[Attribute]] with its [[Tuple]] variable (`t.B = 17` or `t[B] = 17`).
```

**Worked Walkthrough 1 — `σ_{B=17}(r)` on `R(A, B)`.**

```schema
name: r
tag: R(A, B)
cols: A | B
16 | 17
16 | 18
17 | 17
```

Testing each row against `t ∈ r ∧ t.B = 17`:
- `(16, 17)`: `17 = 17` → **included**
- `(16, 18)`: `18 ≠ 17` → excluded
- `(17, 17)`: `17 = 17` → **included**

Result: `{(16, 17), (17, 17)}` ([[Cardinality]] 2, [[Degree]] 2). In Way-2, `∃ x ∈ r (t.A = x.A ∧ t.B = x.B ∧ x.B = 17)` copies both `A` and `B` from matching row `x` to `t`, producing the exact same two tuples.

**Worked Walkthrough 2 — `Sailors` Rating Query (Ramakrishnan & Gehrke).** Given the classic three-table schema:
- `Sailors(sid: integer, sname: string, rating: integer, age: real)`
- `Boats(bid: integer, bname: string, color: string)`
- `Reserves(sid: integer, bid: integer, day: date)`

Query: *Find all sailors with a rating above 7.*
- RA: `σ_{rating > 7}(Sailors)`
- TRC: `{ S | S ∈ Sailors ∧ S.rating > 7 }` (equivalently `{ t | t ∈ Sailors ∧ t.rating > 7 }`).

```schema
name: Sailors
tag: Instance S3 (10 rows)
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

Checking `S.rating > 7` row by row: `sid = 22` (`rating = 7`) and `sid = 64` (`rating = 7`) **fail** because `>` is strict (`7 > 7` is false). The 5 surviving sailors have `sid` = **31, 32, 58, 71, and 74** (notice two different sailors share the name `Horatio`—`sid = 64` fails while `sid = 74` passes!).

**Worked Walkthrough 3 — Compound Selection on `r(A, B, C, D)`.**

```schema
name: r
tag: Korth instance (4 rows)
cols: A | B | C | D
α | α | 1 | 7
α | β | 5 | 7
β | β | 12 | 3
β | β | 23 | 10
```

Query: `σ_{A=B ∧ D>5}(r)` → TRC: `{ t | t ∈ r ∧ t.A = t.B ∧ t.D > 5 }`.
- `(α, α, 1, 7)`: `α = α` and `7 > 5` → **included**
- `(α, β, 5, 7)`: `α ≠ β` → excluded
- `(β, β, 12, 3)`: `β = β`, but `3 > 5` is false → excluded
- `(β, β, 23, 10)`: `β = β` and `10 > 5` → **included**

Result: `{(α, α, 1, 7), (β, β, 23, 10)}`. *(Formatting check: in tightly typeset copies of row 1, `C = 1` and `D = 7` can appear cramped together—confirm against the input table that the tuple has 4 attributes: `α, α, 1, 7`.)*

```summary
For Selection `σ_θ(r)`, Way-1 writes `{ t | t ∈ r ∧ θ(t) }`, while Way-2 introduces `∃ x ∈ r`, copies every attribute of `r` to `t`, and tests `θ(x)`.
```

## 4. Projection Operation (`π`) & Implicit Output Schema

**Intuition / Analogy.** Projection cuts away unwanted columns and deduplicates identical rows. In Way-1, you just name the columns you want to keep (`{ t.A | t ∈ r }`). In Way-2, you ask from the output column's perspective: *"When does a value like `α` deserve a row in my single-column output? Whenever at least one row `x` in `r` has `x.A = α`!"* And what tells the query that `t`'s schema is `(A)` instead of `(A, B, C)`? **Only the attributes of `t` actually referenced inside the formula!**

**Formal Rule.** For `r(A, B, C)` and projection onto subset `X ⊆ {A, B, C}`:

```formula
Way-1 (TRC-1):  { t.A | t ∈ r }                    and  { t.A, t.C | t ∈ r }
Way-2 (TRC-2):  { t | ∃ x ∈ r (x.A = t.A) }        and  { t | ∃ x ∈ r (t.A = x.A ∧ t.C = x.C) }
```

For `R = (A, B)` (Korth notation): `π_A(r) ≡ { t | ∃ p ∈ r (t[A] = p[A]) }`.

**Worked Walkthrough.** Use the exact 4-row [[Relation]] `r(A, B, C)`:

```schema
name: r
tag: r(A, B, C)
cols: A | B | C
α | 10 | 1
α | 20 | 1
β | 30 | 1
β | 40 | 2
```

1. **Single-column `π_A(r)`:**
   - Candidate `t = (α)`: `∃ x ∈ r` with `x.A = α` (yes, rows 1 and 2) → **in result**.
   - Candidate `t = (β)`: `∃ x ∈ r` with `x.A = β` (yes, rows 3 and 4) → **in result**.
   - Candidate `t = (γ)`: no row has `x.A = γ` → **not in result**.
   - Result set: `{(α), (β)}` (duplicates eliminated automatically).
2. **Two-column `π_{A,C}(r)`:**
   - Raw bag values from the 4 rows are `(α, 1), (α, 1), (β, 1), (β, 2)`.
   - Because TRC returns a **set**, duplicate `(α, 1)` collapses into one row → **3 tuples**: `{(α, 1), (β, 1), (β, 2)}`.
   - Way-2 reads `{ t | ∃ x ∈ r (t.A = x.A ∧ t.C = x.C) }`, where `x` supplies the values of `A` and `C` to `t`.

```aside
label: Subtlety — attribute order in TRC.
Writing `{ t.A, t.C | t ∈ r }` does *not* enforce a fixed left-to-right column display order in the [[Relational Model]]. Because [[Attribute]]s are identified by name rather than position, `π_{A,C}(r)` and `π_{C,A}(r)` represent the exact same [[Relation]] data (even though positional renderings display columns in different orders).
```

```summary
In Way-2 Projection, the output schema of `t` is inferred directly from which attributes of `t` appear in the predicate, and set semantics always remove duplicate rows.
```

## 5. Combining Selection & Projection

**Intuition / Analogy.** Think of selecting rows with a filter, then keeping only a subset of columns as a receipt. In Way-2, your bound variable `x` walks through the *full* source row (so `x` can inspect filtered-out columns like `B` or `C`), while your result variable `t` touches **only** the projected columns (so discarded columns never leak into the output schema).

**Formal Rule.** On `r(A, B, C)` (or `R(A, B)`):

```formula
π_A(σ_{B=10}(r)):
  TRC-1:  { t.A | t ∈ r ∧ t.B = 10 }
  TRC-2:  { t | ∃ x ∈ r (x.B = 10 ∧ t.A = x.A) }

π_A(σ_{B=17}(r)) on R(A, B):
  TRC-2:  { t | ∃ p ∈ r (t[A] = p[A] ∧ p[B] = 17) }
```

```aside
label: Watch out.
In `{ t | ∃ x ∈ r (x.B = 10 ∧ t.A = x.A) }`, you **must** write `x.B = 10`, *not* `t.B = 10`. Writing `t.B = 10` would force attribute `B` into the output schema of `t` (turning `π_A` into `π_{A,B}`!). The bound variable `x` tests discarded attributes; `t` receives only projected attributes.
```

**Worked Walkthrough.** Using the same `r(A, B, C)`:

```schema
name: r
tag: r(A, B, C)
cols: A | B | C
α | 10 | 1
α | 20 | 1
β | 30 | 1
β | 40 | 2
```

| Query | TRC-1 (Way-1) | TRC-2 (Way-2) | Output Schema | Result Tuples |
|---|---|---|---|---|
| `π_A(σ_{B=10}(r))` | `{ t.A \| t ∈ r ∧ t.B = 10 }` | `{ t \| ∃ x ∈ r (x.B = 10 ∧ t.A = x.A) }` | `(A)` | `{(α)}` (`β` fails since `B ∈ {30, 40}`) |
| `π_{A,B}(σ_{C=1}(r))` | `{ t.A, t.B \| t ∈ r ∧ t.C = 1 }` | `{ t \| ∃ x ∈ r (x.C = 1 ∧ t.A = x.A ∧ t.B = x.B) }` | `(A, B)` | `{(α, 10), (α, 20), (β, 30)}` (3 rows; `C` excluded) |
| `π_A(σ_{B=10 ∧ A=β}(r))` | `{ t.A \| t ∈ r ∧ t.B = 10 ∧ t.A = β }` | `{ t \| ∃ x ∈ r (x.B = 10 ∧ x.A = β ∧ t.A = x.A) }` | `(A)` | `∅` (no row has both `B = 10` and `A = β`) |

Notice in row 3 (`π_A(σ_{B=10 ∧ A=β}(r))`) why `t.A = x.A` is still required in TRC-2 even when `x.A = β` is already written: without `t.A = x.A`, `t` would have no supplier binding it to the output schema `(A)`!

```summary
Test filter conditions on the bound variable `x` and copy only projected attributes to `t` so dropped columns never leak into the output schema.
```

## 6. Set Operations: Union, Intersection & Set Difference

**Intuition / Analogy.** All three set operations require **union-compatible** [[Relation]]s (same [[Degree]] and pairwise compatible [[Domain]]s). Think of two guest lists `r` and `s`:
- **Union (`r ∪ s`):** on list `r` **or** list `s` (logical `∨`).
- **Intersection (`r ∩ s`):** on list `r` **and** list `s` (logical `∧`).
- **Set Difference (`r − s`):** on list `r` **and not** on list `s` (logical `∧ ¬`).

**Important FOL Scoping Rule (Variable Independence).** In `(∃ x P(x)) ∨ (∃ x Q(x))` or `(∀ x P(x)) ∧ (∀ x Q(x))`, the two `x` placeholders sit inside **separate quantified scopes**—they are completely independent and do not have to refer to the same [[Tuple]]. Still, writing `x` and `y` in separate scopes is cleaner and prevents human confusion.

**Formal Rule.** For union-compatible `R(A, B)` and `S(A, B)` (generalizes cleanly to `R(A, B, C), S(A, B, C)`):

```formula
Union (r ∪ s):
  TRC-1:  { t | t ∈ r ∨ t ∈ s }
  TRC-2:  { t | (∃ x ∈ r (t.A = x.A ∧ t.B = x.B)) ∨ (∃ y ∈ s (t.A = y.A ∧ t.B = y.B)) }

Intersection (r ∩ s):
  TRC-1:  { t | t ∈ r ∧ t ∈ s }
  TRC-2:  { t | (∃ x ∈ r (x.A = t.A ∧ x.B = t.B)) ∧ (∃ y ∈ s (y.A = t.A ∧ y.B = t.B)) }

Set Difference (r − s):
  TRC-1:  { t | t ∈ r ∧ t ∉ s }
  TRC-2 (¬∃):  { t | (∃ x ∈ r (x.A = t.A ∧ x.B = t.B)) ∧ ¬(∃ y ∈ s (y.A = t.A ∧ y.B = t.B)) }
  TRC-2 (∀):   { t | (∃ x ∈ r (x.A = t.A ∧ x.B = t.B)) ∧ (∀ y ∈ s (y.A ≠ t.A ∨ y.B ≠ t.B)) }
```

**De Morgan's Law for Quantifiers.** Moving `¬` inside `∃` flips `∃` to `∀` **and** flips `∧` to `∨`:

```formula
¬(∃ y P(y))       ≡  ∀ y (¬P(y))
¬(∃ y (α ∧ β))    ≡  ∀ y (¬α ∨ ¬β)
```

```aside
label: Watch out.
In the `∀` form of `r − s`, you **must** use `∨` (`y.A ≠ t.A ∨ y.B ≠ t.B`), *never* `∧`! Two tuples are unequal if they differ in *at least one* attribute. Writing `∧` wrongly rejects `(α, 1)` just because `s` contains `(α, 2)` (matching `A`) and wrongly rejects `(β, 1)` because `s` contains `(β, 3)` (matching `A`), collapsing the answer to `∅`!
```

**Worked Walkthrough.** Using `r(A, B)` and `s(A, B)`:

```schema
name: r
tag: r(A, B)
cols: A | B
α | 1
α | 2
β | 1
```

```schema
name: s
tag: s(A, B)
cols: A | B
α | 2
β | 3
```

- `r ∪ s` → `{(α, 1), (α, 2), (β, 1), (β, 3)}` (4 rows; duplicate `(α, 2)` removed).
- `r ∩ s` → `{(α, 2)}` (1 row; only `(α, 2)` has a match in both `r` and `s`).
- `r − s` → `{(α, 1), (β, 1)}` (2 rows). Check `(α, 1)` against `s` with the `∀` form:
  - `y = (α, 2)`: `α ≠ α` (false) `∨` `2 ≠ 1` (true) → **true**
  - `y = (β, 3)`: `β ≠ α` (true) `∨` `3 ≠ 1` (true) → **true**
  - Passes for every `y ∈ s` → `(α, 1)` is kept!

```summary
Set operations map `∪ → ∨`, `∩ → ∧`, and `− → ∧ ¬∃`, and pushing `¬` past `∃` via De Morgan's Law flips `∧` to `∨` (`y.A ≠ t.A ∨ y.B ≠ t.B`).
```

## 7. Cartesian Product (`×`) & Why `=` Is Not Assignment

**Intuition / Analogy.** A [[Cartesian Product]] pairs every row `t₁` of `A` with every row `t₂` of `B`. In Way-1, you simply list **two free variables** on the LHS: `{ t₁, t₂ | t₁ ∈ A ∧ t₂ ∈ B }`. In Way-2, you only allow **one** free variable `t` holding the combined wide row `(a₁, a₂, b₁)`—then require that its left slice comes from some `x ∈ A` and its right slice comes from some `y ∈ B`.

**Crucial Mindset Shift: `=` Is Equality, NOT Assignment.** Unlike C/Python (`x = y` copies right into left), `x.A = t.A` in TRC is a **symmetric equality predicate** asserting both values are identical. Read `x.A = t.A` as *"the supplier for `t.A` is the bound variable `x.A`."* Writing `t.A = x.A` and `x.A = t.A` means the exact same thing!

**Formal Rule.**

```formula
For disjoint schemas A(a₁, a₂) and B(b₁):
  TRC-1:  { t₁, t₂ | t₁ ∈ A ∧ t₂ ∈ B }                  (2 free variables!)
  TRC-2:  { t | (∃ x ∈ A (x.a₁ = t.a₁ ∧ x.a₂ = t.a₂)) ∧ (∃ y ∈ B (t.b₁ = y.b₁)) }

For Korth's R(A, B) and S(C, D):
  TRC-2:  { t | ∃ p ∈ r ∃ q ∈ s (t[A] = p[A] ∧ t[B] = p[B] ∧ t[C] = q[C] ∧ t[D] = q[D]) }

For same-named schemas r(A, B) and s(A, B) → disambiguate output as (A₁, B₁, A₂, B₂):
  TRC-2:  { t | (∃ x ∈ r (x.A = t.A₁ ∧ x.B = t.B₁)) ∧ (∃ y ∈ s (y.A = t.A₂ ∧ y.B = t.B₂)) }
```

*(Note: chaining `∃ p ∈ r ∃ q ∈ s (...)` is equivalent to `(∃ p ∈ r (...)) ∧ (∃ q ∈ s (...))` when `p` and `q` only touch their own halves of `t`.)*

**Worked Walkthrough 1 — `A(a₁, a₂) × B(b₁)`.**

```schema
name: A
tag: 3 rows
cols: a1 | a2
1 | 2
3 | 4
5 | 6
```

```schema
name: B
tag: 2 rows
cols: b1
7
8
```

`A × B` yields `3 × 2 = 6` rows: `(1, 2, 7), (1, 2, 8), (3, 4, 7), (3, 4, 8), (5, 6, 7), (5, 6, 8)`.

**Worked Walkthrough 2 — `r(A, B) × s(C, D, E)` (Korth).** `r` has 2 rows: `(α, 1), (β, 2)`. `s` has 4 rows: `(α, 10, a), (β, 10, a), (β, 20, b), (γ, 10, b)`. Thus `r × s` has `2 × 4 = 8` rows:
- `(α, 1, α, 10, a)`, `(α, 1, β, 10, a)`, `(α, 1, β, 20, b)`, `(α, 1, γ, 10, b)`
- `(β, 2, α, 10, a)`, `(β, 2, β, 10, a)`, `(β, 2, β, 20, b)`, `(β, 2, γ, 10, b)`

TRC-2: `{ t | (∃ x ∈ r (t.A = x.A ∧ t.B = x.B)) ∧ (∃ y ∈ s (t.C = y.C ∧ t.D = y.D ∧ t.E = y.E)) }`.

**Worked Walkthrough 3 — Contrast: `r ∩ s` vs `r × s` & Catching a Slide Slip.** Suppose `R(A, B)` and `S(C, D)` have compatible domains and you write a **2-attribute** result `t(A, B)`:

```formula
Positional r ∩ s:  { t | ∃ t₁ ∈ R ∃ t₂ ∈ S (t.A = t₁.A ∧ t.B = t₁.B ∧ t.A = t₂.C ∧ t.B = t₂.D) }
```

Because `t` equates *both* `(A, B)` to `t₁.(A, B)` and `(A, B)` to `t₂.(C, D)`, this computes `r ∩ s` instead of `r × s`!

```aside
label: Watch out — slide typo catch.
In one handwritten annotation attempting this positional `r ∩ s` contrast, the final term accidentally reads `t.A = t₂.D` instead of **`t.B = t₂.D`**. That slip ignores `t.B` completely and forces `t₂.C = t₂.D = t.A`! For example, on `R = {(1, 2), (3, 4)}` and `S = {(1, 2), (3, 3)}`, the intended formula returns `{(1, 2)}`, while the typo `t.A = t₂.D` wrongly returns `{(3, 4)}`!
```

```summary
Cross product uses two free variables in Way-1 (`{ t₁, t₂ | ... }`) or one free variable `t` partitioned across `∃ x ∈ r` and `∃ y ∈ s` in Way-2, where `=` is symmetric equality, never assignment.
```

## 8. Relational Division (`÷`): Two Perspectives

**Intuition / Analogy.** Relational division answers **"for all"** queries—like *"Find suppliers who supply **every** part listed in table `B2`."* Think of `R(A, B) ÷ S(B) = Q(A)` using two equivalent mental models:

- **Perspective 1 (`Q → S → R`, gives `TRC-2`):** Stand inside the *answer* `Q(A)`. For a candidate `t` to earn a spot in `Q`, pick **every** (`∀`) tuple `x ∈ S` and demand that **there exists** (`∃`) a matching pair `y ∈ R` such that `y = tx`.
- **Perspective 2 (`R/S → Q`, gives `TRC-1`):** Cast `t ∈ R` as the **Main Actor** and `x ∈ S` as the **Side Actor**. Walk down `R` row by row, put `t.A` *"in your pocket"*, and check whether for **every** `x ∈ S`, there exists *some* row `y ∈ R` (not necessarily the same row as `t`!) matching `y = t[A] · x`. If yes, emit `t.A`.

**Formal Rule.** For `R = (A₁, …, A_m, B₁, …, B_n)` and `S = (B₁, …, B_n)`, output schema is `R − S = (A₁, …, A_m)`:

```formula
TRC-1 (Perspective 2 — safe even when S = ∅):
  { t.A | t ∈ R ∧ (∀ x ∈ S ∃ y ∈ R (t[A] = y[A] ∧ y[B] = x[B])) }

TRC-2 (Perspective 1 — matches when S ≠ ∅):
  { t | ∀ x ∈ S (∃ y ∈ R (y.A = t.A ∧ y.B = x.B)) }

TRC-2 (fully safe even when S = ∅):
  { t | (∃ z ∈ R (z.A = t.A)) ∧ ∀ x ∈ S (∃ y ∈ R (y.A = t.A ∧ y.B = x.B)) }

Korth shorthand (uses RA operator π — NOT pure TRC!):
  r ÷ s = { t | t ∈ π_{R−S}(r) ∧ ∀ u ∈ s (tu ∈ r) }
```

```aside
label: Watch out — two classic division traps.
1. **No RA inside pure TRC:** Operators `π, σ, ⋈, ×` are *not* valid syntax inside pure TRC. Textbooks sometimes write `t ∈ π_A(R)` as shorthand—if you see it in an exam, understand the intent, but write pure TRC using `t ∈ R` (Way-1) or `∃ z ∈ R (z.A = t.A)` (Way-2).
2. **Empty divisor `S = ∅`:** In unguarded TRC-2 `{ t | ∀ x ∈ S (...) }`, when `S = ∅` the `∀` clause is vacuously **true for every value in the infinite domain** (unsafe!). Guarding with `t ∈ R` (TRC-1) or `∃ z ∈ R (z.A = t.A)` (TRC-2) restricts output cleanly to `π_A(R)`.
```

**Worked Walkthrough 1 — `R(A, B) ÷ S(B)`.**

```schema
name: R
tag: 7 rows
cols: A | B
1 | a
1 | b
1 | c
2 | d
2 | a
3 | a
3 | b
```

```schema
name: S
tag: 2 rows
cols: B
a
b
```

- `A = 1`: paired with `{a, b, c}` ⊇ `{a, b}` → **in `Q`** (even picking `t = (1, c)` works because `y = (1, a)` and `y = (1, b)` are found in `R`!).
- `A = 2`: paired with `{d, a}` ⊅ `{a, b}` (missing `b`) → excluded.
- `A = 3`: paired with `{a, b}` ⊇ `{a, b}` → **in `Q`**.
- Result `Q(A)`: `{(1), (3)}`.

**Worked Walkthrough 2 — `r₁(a, b) ÷ r₂(b)` (Korth).** `r₁` has 9 rows: `(1,1), (1,4), (2,1), (2,2), (2,3), (2,4), (3,1), (3,3), (3,4)`. `r₂` has 2 rows: `(1), (3)`.
- `a = 1`: `{1, 4}` (missing `3`) → no.
- `a = 2`: `{1, 2, 3, 4}` ⊇ `{1, 3}` → **yes**.
- `a = 3`: `{1, 3, 4}` ⊇ `{1, 3}` → **yes**.
- Result: `{(2), (3)}`.

**Worked Walkthrough 3 — `A(sno, pno) ÷ B2(pno)`.** `A` has 9 rows: `(s1,p1), (s1,p2), (s1,p3), (s1,p4), (s2,p1), (s2,p2), (s3,p2), (s4,p2), (s4,p4)`. `B2` has 2 rows: `(p2), (p4)`.
- `s1`: `{p1, p2, p3, p4}` ⊇ `{p2, p4}` → **yes**.
- `s2`: `{p1, p2}` (missing `p4`) → no.
- `s3`: `{p2}` (missing `p4`) → no.
- `s4`: `{p2, p4}` ⊇ `{p2, p4}` → **yes**.
- Result: `{(s1), (s4)}`.

**Worked Walkthrough 4 — Multi-Column `r(A, B, C, D, E) ÷ s(D, E)`.**

```schema
name: r
tag: 8 rows
cols: A | B | C | D | E
α | a | α | a | 1
α | a | γ | a | 1
α | a | γ | b | 1
β | a | γ | a | 1
β | a | γ | b | 3
γ | a | γ | a | 1
γ | a | γ | b | 1
γ | a | β | b | 1
```

```schema
name: s
tag: 2 rows
cols: D | E
a | 1
b | 1
```

Checking every distinct `(A, B, C)` triple:
- `(α, a, α)`: `{(a, 1)}` → missing `(b, 1)` → no.
- `(α, a, γ)`: `{(a, 1), (b, 1)}` ⊇ `s` → **yes**.
- `(β, a, γ)`: `{(a, 1), (b, 3)}` → missing `(b, 1)` (`3 ≠ 1`!) → no.
- `(γ, a, γ)`: `{(a, 1), (b, 1)}` ⊇ `s` → **yes**.
- `(γ, a, β)`: `{(b, 1)}` → missing `(a, 1)` → no.

Result `Q(A, B, C)`: **`{(α, a, γ), (γ, a, γ)}`**. Notice how deleting `t ∈ π_{ABC}(r) ∧` from TRC-1 and letting `y.ABC` supply `t.ABC` collapses TRC-1 directly into TRC-2!

```summary
Division `R(A, B) ÷ S(B)` translates "for all `x ∈ S`, there exists `y ∈ R` pairing `t.A` with `x.B`" into `∀ x ∈ S ∃ y ∈ R (t.A = y.A ∧ y.B = x.B)`—always guard with `t ∈ R` or `∃ z ∈ R (z.A = t.A)` if `S` might be empty.
```

## 9. Natural Join (`⋈`) & Why TRC-2 Excels

**Intuition / Analogy.** A [[Natural Join]] matches rows on shared [[Attribute]] names and outputs each shared column *only once*. In Way-1, you must manually write the join equality (`x.A = y.A`) and return `{ x, y.D }` (two free variables). In Way-2, something elegant happens: result row `t(A, B, D)` shares a *single* slot `t.A`. Demanding `x.A = t.A` and `y.A = t.A` forces `x.A = y.A` automatically by **transitivity of equality**!

**Formal Rule.** For `R(A, B)` and `S(A, D)`, recall `R ⋈ S ≡ π_{R.A, B, D}(σ_{R.A = S.A}(R × S))`:

```formula
TRC-1 (Way-1):
  { x, y.D | x ∈ R ∧ y ∈ S ∧ x.A = y.A }

TRC-2 (Way-2 — join condition x.A = y.A is implicit through t.A!):
  { t | (∃ x ∈ R (x.A = t.A ∧ x.B = t.B)) ∧ (∃ y ∈ S (y.A = t.A ∧ y.D = t.D)) }

Korth's R(A, B, C, D) ⋈ S(B, D, E) (explicit join equality — equivalent!):
  { t | ∃ p ∈ r ∃ q ∈ s (t[A] = p[A] ∧ t[B] = p[B] ∧ t[C] = p[C] ∧ t[D] = p[D] ∧ t[E] = q[E] ∧ p[B] = q[B] ∧ p[D] = q[D]) }
```

**Worked Walkthrough.** Suppose `t = (1, 2, 3)` is tested against `R(A, B)` and `S(A, D)`:
- `∃ x ∈ R` with `x.(A, B) = (1, 2)` requires `(1, 2) ∈ R`.
- `∃ y ∈ S` with `y.(A, D) = (1, 3)` requires `(1, 3) ∈ S`.
- Because `x.A = 1 = t.A = y.A`, the join condition `x.A = y.A` holds automatically—writing `∧ x.A = y.A` is valid but redundant.

**Why Formal Definitions Prefer TRC-2.** Across all 8 core relational queries (Selection, Projection, Combined `π(σ)`, Union, Intersection, Difference, Cross Product, Division, Natural Join), **TRC-2 keeps strictly ONE free variable (`t`)** on the LHS while every variable on the RHS is bound by `∃` or `∀`.

```summary
In Way-2 Natural Join, equating shared attributes of both `x ∈ R` and `y ∈ S` to the same `t` attribute enforces the join condition implicitly via transitivity, while keeping only one free variable `t`.
```

## 10. Practice Deep Dive: Maximum Salary & FOL Bounded Quantifiers

**Intuition / Analogy.** Without aggregate functions like `MAX()`, how do you find the maximum salary in pure logic? Simply say: *"A salary is the maximum if it is **greater than or equal to** every salary in the table."* That single phrase hides **two** subtle exam traps—let's catch both!

**Worked Walkthrough — `salary(employee, salary-amount)`.**

```schema
name: salary
tag: 5 rows (with tie at 30)
pk: employee
cols: emp | sal
e1 | 10
e2 | 20
e3 | 20
e5 | 30
e4 | 30
```

- **Safe TRC-1 (correct!):** `{ t.salary-amount | t ∈ salary ∧ ∀ x ∈ salary (t.salary-amount ≥ x.salary-amount) }` → returns **`{30}`** (tie `(e4, 30)` and `(e5, 30)` deduplicated by set semantics!).
- **Safe TRC-2 (correct!):** `{ t | (∃ y ∈ salary (t.sal = y.sal)) ∧ (∀ x ∈ salary (t.sal ≥ x.sal)) }` → returns **`{30}`**.

```aside
label: Watch out — CRITICAL slide bug (unsafe TRC-2!).
One lecture slide writes TRC-2 for max salary as `{ t | ∀ x ∈ S (t.sal ≥ x.sal) }` **without** `∃ y ∈ S (t.sal = y.sal)`. Test `t.sal = 50` (or `100`, or `99999`): is `50 ≥ 10`, `50 ≥ 20`, `50 ≥ 30`? **YES!** That unguarded formula returns an **infinite set** `{30, 31, 40, …}`—it is an **unsafe query**! Always bind `t.sal` to an existing tuple in `salary`.
```

**Trap 2 — Strict `>` Instead of `≥`.** Replace `≥` with strict `>`:
- `{ t.sal | t ∈ salary ∧ ∀ x ∈ salary (t.sal > x.sal) }` → **Empty set `∅`!**
- Why? Even if `30` is the unique maximum, `x` ranges over *all* tuples in `salary`—including the row with salary `30` itself—and `30 > 30` is **false**! (And note again: if `t ∈ salary` / `∃ y ∈ salary` were omitted, unguarded `{ t | ∀ x ∈ S (t.sal > x.sal) }` would wrongly return all domain values strictly greater than `30` rather than `∅`!)

**Bounded Quantifier Rewrites in First-Order Logic (FOL).** Exam options frequently remove `∈ r` from under `∀` or `∃` by rewriting bounded quantifiers using standard FOL connectives:

```formula
Implication law:         P → Q  ≡  ¬P ∨ Q
Bounded universal (∀):   ∀ x ∈ r (P(x))  ≡  ∀ x (x ∈ r → P(x))  ≡  ∀ x (¬(x ∈ r) ∨ P(x))
Example from slides:     ∀ x ∈ Human (mortal(x))  ≡  ∀ x (Human(x) → mortal(x))  ≡  ∀ x (¬Human(x) ∨ mortal(x))
Bounded existential (∃): ∃ x ∈ r (P(x))  ≡  ∃ x (x ∈ r ∧ P(x))
```

```aside
label: Watch out — ∀ uses →, ∃ uses ∧.
Never mix them up! Writing `∀ x (x ∈ r ∧ P(x))` demands that *everything in the universe* belongs to `r`. Writing `∃ x (x ∈ r → P(x))` is vacuously true the moment *anything in the universe* is outside `r`! Also watch notation slips like `∀ x ∈ Human(x) (mortal(x))`—write either `∀ x ∈ Human (mortal(x))` (set membership) or `∀ x (Human(x) → mortal(x))` (predicate).
```

```summary
Maximum queries need both `≥` (never strict `>`) and an explicit membership guard (`t ∈ salary` or `∃ y ∈ salary`); in FOL rewrites, pair `∀` with `→` (or `¬P ∨ Q`) and `∃` with `∧`.
```

## 11. Classic Sailors–Boats–Reserves TRC Queries (`P.166–183`)

To cement every pattern from Sections 1–10, trace the full Ramakrishnan & Gehrke *Sailors–Boats–Reserves* query set using:
- `Sailors(sid: integer, sname: string, rating: integer, age: real)`
- `Boats(bid: integer, bname: string, color: string)`
- `Reserves(sid: integer, bid: integer, day: date)`

*(Also note the `P.166` FOL existential contrast: `∃ x ∈ Human (Immortal(x)) ≡ ∃ x (Human(x) ∧ Immortal(x))` — unlike `∀`, which expands using `→`!)*

### `Q12` — Names & Ages of Sailors With Rating Above 7 (`P.168–171`)
- **RA:** `π_{sname, age}(σ_{rating > 7}(Sailors))`
- **Way-1 (TRC-1):** `{ t.sname, t.age | t ∈ Sailors ∧ t.rating > 7 }`
- **Way-2 (TRC-2):** `{ P | ∃ S ∈ Sailors (S.rating > 7 ∧ P.name = S.sname ∧ P.age = S.age) }`
- **Why it works:** Only `P.name` and `P.age` are referenced on free variable `P`, so `P` automatically gets schema `(name, age)`. On instance `S3`, the answer is `{(Lubber, 55.5), (Andy, 25.5), (Rusty, 35.0), (Zorba, 16.0), (Horatio, 35.0)}` (`sid = 74`, not `64`).

### `Q13` — Sailor Name, Boat ID & Reservation Date (`P.172–173`)
```formula
{ P | ∃ R ∈ Reserves ∃ S ∈ Sailors
  (R.sid = S.sid ∧ P.bid = R.bid ∧ P.day = R.day ∧ P.sname = S.sname) }
```
For each reservation `R`, locate the matching sailor `S` (`R.sid = S.sid`) and build answer tuple `P(sname, bid, day)`.

### `Q1` — Names of Sailors Who Reserved Boat 103 (`P.174–175`)
```formula
{ P | ∃ S ∈ Sailors ∃ R ∈ Reserves
  (R.sid = S.sid ∧ R.bid = 103 ∧ P.sname = S.sname) }
```
Only `P.sname` appears on `P`, yielding a unary result `(sname)`. The boat filter `R.bid = 103` is tested on the bound variable `R` so `bid` does not leak into `P`.

### `Q2` — Names of Sailors Who Reserved a Red Boat (`P.176–177`)
Two equivalent forms (nested `∃ B` vs flat):
```formula
Nested: { P | ∃ S ∈ Sailors ∃ R ∈ Reserves
          (R.sid = S.sid ∧ P.sname = S.sname ∧ ∃ B ∈ Boats (B.bid = R.bid ∧ B.color = 'red')) }

Flat:   { P | ∃ S ∈ Sailors ∃ R ∈ Reserves ∃ B ∈ Boats
          (R.sid = S.sid ∧ B.bid = R.bid ∧ B.color = 'red' ∧ P.sname = S.sname) }
```
Because `∃` scopes only contain conjunctions (`∧`), pulling `∃ B ∈ Boats` to the front preserves exact logical equivalence.

### `Q7` — Names of Sailors Who Reserved at Least Two Boats (`P.178–179`)
```formula
{ P | ∃ S ∈ Sailors ∃ R1 ∈ Reserves ∃ R2 ∈ Reserves
  (S.sid = R1.sid ∧ R1.sid = R2.sid ∧ R1.bid ≠ R2.bid ∧ P.sname = S.sname) }
```
```aside
label: Watch out — same-boat self-join trap!
You need **two** separate bound variables `R1, R2 ∈ Reserves` for the same sailor (`S.sid = R1.sid ∧ R1.sid = R2.sid`) **plus** `R1.bid ≠ R2.bid`. Omitting `R1.bid ≠ R2.bid` allows `R1` and `R2` to match either the *same* row or the *same* boat reserved on two different dates!
```

### `Q9` — Names of Sailors Who Reserved ALL Boats (`P.180–181`)
```formula
{ P | ∃ S ∈ Sailors ∀ B ∈ Boats
  (∃ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid ∧ P.sname = S.sname)) }
```
This is the relational-calculus version of **division**: pick a sailor `S`, and require that for **every** boat `B ∈ Boats`, there exists a reservation `R` linking `S.sid` to `B.bid`. *(Note: pulling `P.sname = S.sname` outside `∀ B ∈ Boats` keeps `P.sname` bound even in the edge case `Boats = ∅`.)*

### `Q14` — Sailors Who Reserved ALL Red Boats (`P.182–183`)
```formula
With →:    { S | S ∈ Sailors ∧ ∀ B ∈ Boats
             (B.color = 'red' → (∃ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid))) }

No → (∨):  { S | S ∈ Sailors ∧ ∀ B ∈ Boats
             (B.color ≠ 'red' ∨ (∃ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid))) }
```
Notice how `S ∈ Sailors` returns the **entire Sailor tuple** (no separate `P` needed). Under `∀ B ∈ Boats`, non-red boats pass vacuously via `B.color ≠ 'red'`, while every red boat forces `∃ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid)`. On instances `B1, R2, S3`, the answer contains the `Sailors` tuples with `sid = 22` and `sid = 31`.

```aside
label: Watch out — P.167 Korth max-salary shorthand.
Another slide (`P.167`) shows the textbook line `{ t | ∀ p ∈ salary ⇒ p[salary-amount] ≤ t[salary-amount] }` alongside the handwritten form `{ t | ∀ p (p ∉ S ∨ p.sal_am ≤ t.sal_am) }`. Both capture the *universal quantifier idea*, yet still omit the membership guard on `t` (`∃ y ∈ salary (t.sal_am = y.sal_am)` or `t ∈ salary`) required for domain safety!
```

```summary
For conditional "all red boats" queries, always write `∀ B ∈ Boats (B.color = 'red' → ∃ R ...) ≡ ∀ B ∈ Boats (B.color ≠ 'red' ∨ ∃ R ...)`; for "at least two boats", enforce `R1.bid ≠ R2.bid` across two `Reserves` variables.
```
