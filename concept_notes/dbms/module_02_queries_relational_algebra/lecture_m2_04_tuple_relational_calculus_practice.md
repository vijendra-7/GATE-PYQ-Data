## 1. Selection, Projection & Combined Queries (Q1–Q9)

### Q1 · Selection Operator `σ_{B=17}(r)` in TRC
```quiz
q: Given relation R = (A, B) with instance r = {(16, 17), (16, 18), (17, 17)}, which TRC query correctly expresses σ_{B=17}(r) in proper Way-1 syntax?
a | { t ∣ t ∈ r ∧ B = 17 } | Wrong — missing tuple variable prefix t. before B.
*b | { t ∣ t ∈ r ∧ t[B] = 17 } | Correct! Proper Way-1 selection returning {(16, 17), (17, 17)}.
c | { t.B ∣ t ∈ r ∧ t[B] = 17 } | Wrong — projects only column B instead of selecting whole tuples.
d | { t ∣ ∃ x ∈ r (t.A = x.A ∧ x.B = 17) } | Wrong — omits t.B = x.B, dropping column B from output schema.
explain: Selection returns complete tuples of r that satisfy the predicate B = 17.
- Way-1 checks t ∈ r ∧ t[B] = 17 (or t.B = 17), returning {(16, 17), (17, 17)} — option b.
- Option a omits the tuple variable qualifier on B (a shorthand slip found on one lecture slide).
- Option c performs π_B(σ_{B=17}(r)), changing the degree from 2 to 1.
- Option d omits t.B = x.B, so the output schema becomes (A) only: {(16), (17)}. The correct Way-2 form is { t | ∃ x ∈ r (t.A = x.A ∧ t.B = x.B ∧ x.B = 17) }.
trap: Always qualify every attribute with its tuple variable (t.B or t[B]), and remember Way-2 Selection must copy ALL attributes of r to t.
```

### Q2 · Sailors Instance S3 — Rating Above 7
```quiz
q: On Sailors(sid, sname, rating, age) instance S3 — (22, Dustin, 7, 45.0), (29, Brutus, 1, 33.0), (31, Lubber, 8, 55.5), (32, Andy, 8, 25.5), (58, Rusty, 10, 35.0), (64, Horatio, 7, 35.0), (71, Zorba, 10, 16.0), (74, Horatio, 9, 35.0), (85, Art, 3, 25.5), (95, Bob, 3, 63.5) — which set of sid values is returned by { S | S ∈ Sailors ∧ S.rating > 7 }?
a | {22, 31, 32, 58, 64, 71, 74} | Wrong — includes rating = 7 rows (22 and 64), failing strict >.
*b | {31, 32, 58, 71, 74} | Correct! Exact 5 sailors with rating strictly greater than 7.
c | {31, 32, 58, 71} | Wrong — misses Horatio with sid = 74 (rating 9).
d | {58, 71, 74} | Wrong — omits rating = 8 rows (31 and 32).
explain: Instantiate tuple variable S successively with each of the 10 rows in S3 and test S.rating > 7:
- 22 (Dustin, 7): 7 > 7 is false.
- 29 (Brutus, 1): false.
- 31 (Lubber, 8): 8 > 7 is true.
- 32 (Andy, 8): 8 > 7 is true.
- 58 (Rusty, 10): 10 > 7 is true.
- 64 (Horatio, 7): 7 > 7 is false.
- 71 (Zorba, 10): 10 > 7 is true.
- 74 (Horatio, 9): 9 > 7 is true.
- 85 (Art, 3): false.
- 95 (Bob, 3): false.
- Surviving sid set: {31, 32, 58, 71, 74} (option b). Notice two rows share sname = Horatio (64 vs 74), so check rating per row rather than name.
trap: "Above 7" means strict > 7 (excludes rating = 7), not ≥ 7.
```

### Q3 · Compound Selection on `r(A, B, C, D)`
```quiz
q: Given r(A, B, C, D) = {(α, α, 1, 7), (α, β, 5, 7), (β, β, 12, 3), (β, β, 23, 10)}, what is the output of { t | t ∈ r ∧ t.A = t.B ∧ t.D > 5 }?
a | {(α, α, 1, 7), (α, β, 5, 7), (β, β, 23, 10)} | Wrong — (α, β, 5, 7) fails t.A = t.B.
b | {(α, α, 1, 7), (β, β, 12, 3), (β, β, 23, 10)} | Wrong — (β, β, 12, 3) fails t.D > 5.
*c | {(α, α, 1, 7), (β, β, 23, 10)} | Correct! Both tuples satisfy A = B and D > 5.
d | {(α, α, 17, 17), (β, β, 23, 10)} | Wrong — merges C = 1 and D = 7 into 17; input tuple is (α, α, 1, 7).
explain: Evaluate t.A = t.B ∧ t.D > 5 on all 4 rows:
- (α, α, 1, 7): α = α (T) ∧ 7 > 5 (T) → YES.
- (α, β, 5, 7): α = β (F) ∧ 7 > 5 (T) → NO.
- (β, β, 12, 3): β = β (T) ∧ 3 > 5 (F) → NO.
- (β, β, 23, 10): β = β (T) ∧ 10 > 5 (T) → YES.
- Result: {(α, α, 1, 7), (β, β, 23, 10)} (option c). Option d reflects a spacing-merge reading slip where C = 1 and D = 7 are mashed together.
trap: Both conjuncts in ∧ must hold simultaneously; always keep attribute C = 1 and D = 7 separate.
```

### Q4 · Single-Attribute Projection `π_A(r)` (Way-1 & Way-2)
```quiz
q: Given r(A, B, C) = {(α, 10, 1), (α, 20, 1), (β, 30, 1), (β, 40, 2)}, which pair gives the equivalent Way-1 and Way-2 TRC expressions for π_A(r)?
a | Way-1: { t ∣ t ∈ r ∧ t.A }  and  Way-2: { t ∣ ∀ x ∈ r (x.A = t.A) } | Wrong — t.A is not a boolean predicate, and ∀ requires t.A to equal ALL rows in r.
*b | Way-1: { t.A ∣ t ∈ r }  and  Way-2: { t ∣ ∃ x ∈ r (x.A = t.A) } | Correct! Both return {(α), (β)} with schema (A).
c | Way-1: { t.A ∣ t ∈ r }  and  Way-2: { t ∣ ∃ x ∈ r (x.A = t.A ∧ x.B = t.B) } | Wrong — Way-2 here outputs schema (A, B), computing π_{A,B}(r).
d | Way-1: { t ∣ t ∈ r }  and  Way-2: { t ∣ ∃ x ∈ r (x.A = t.A) } | Wrong — Way-1 returns all 3 columns (A, B, C), not π_A(r).
explain: Projection π_A(r) returns {(α), (β)} with degree 1 (schema (A)).
- Way-1 (Navathe style) lists the projected attribute on the LHS: { t.A | t ∈ r }.
- Way-2 (Korth/Ramakrishnan style) keeps only free variable t on the LHS and asserts that some row x in r supplies t's A-value: { t | ∃ x ∈ r (x.A = t.A) } (option b).
- Because only t.A is mentioned in the Way-2 predicate, t's schema is implicitly (A). (On R(A, B), Korth writes { t | ∃ p ∈ r (t[A] = p[A]) }.)
trap: Never use ∀ for projection—no single value can equal both α and β simultaneously!
```

### Q5 · Two-Attribute Projection `π_{A,C}(r)` & Duplicate Elimination
```quiz
q: On r(A, B, C) = {(α, 10, 1), (α, 20, 1), (β, 30, 1), (β, 40, 2)}, how many tuples are returned by { t | ∃ x ∈ r (t.A = x.A ∧ t.C = x.C) }?
a | 4 tuples: (α, 1), (α, 1), (β, 1), (β, 2) | Wrong — TRC uses set semantics, not bag semantics.
*b | 3 tuples: (α, 1), (β, 1), (β, 2) | Correct! Duplicate (α, 1) appears only once in the result set.
c | 2 tuples: (α, 1), (β, 2) | Wrong — drops (β, 1) from row 3.
d | 1 tuple: (α, 1) | Wrong — drops rows 3 and 4.
explain: Collect (A, C) from every row of r:
- Row 1 (α, 10, 1) → (α, 1)
- Row 2 (α, 20, 1) → (α, 1) (duplicate!)
- Row 3 (β, 30, 1) → (β, 1)
- Row 4 (β, 40, 2) → (β, 2)
- Because TRC evaluates to a mathematical set, duplicate (α, 1) collapses once → {(α, 1), (β, 1), (β, 2)}, cardinality 3 (option b).
trap: Pure RA and TRC always eliminate duplicates automatically (unlike SQL without DISTINCT).
```

### Q6 · Attribute Order in `{ t.A, t.C | t ∈ r }`
```quiz
q: In the relational model, compare the Way-1 TRC query { t.A, t.C | t ∈ r } against π_{A,C}(r) and π_{C,A}(r) on r(A, B, C). Which statement is TRUE?
a | It strictly specifies column order (A, C), so it equals π_{A,C}(r) and never π_{C,A}(r). | Wrong — relations map attribute names to values; column order is immaterial.
b | It returns duplicates while π_{A,C}(r) removes duplicates. | Wrong — both use set semantics and remove duplicates.
*c | It does not prescribe display order; as named relations, π_{A,C}(r) and π_{C,A}(r) contain the exact same data. | Correct! Attribute names distinguish columns, though positional tables display them in different orders.
d | It is invalid syntax because Way-1 allows only one attribute on the LHS. | Wrong — Way-1 allows multiple attributes (e.g., t.A, t.C) on the LHS.
explain: The Way-1 query { t.A, t.C | t ∈ r } specifies *which* attributes appear in each output tuple, not their positional display order.
- From a relational data/set point of view, tuples are mappings from attribute names to domain values, so π_{A,C}(r) = π_{C,A}(r) (option c).
- Visually, tables drawn with columns (A, C) vs (C, A) look reordered, which is why formal schema definitions distinguish ordered headings from unordered attribute sets.
trap: Don't confuse positional table drawing with relational equality—named attributes carry the meaning.
```

### Q7 · Combined `π_A(σ_{B=10}(r))` — Preventing Schema Leakage
```quiz
q: On r(A, B, C) = {(α, 10, 1), (α, 20, 1), (β, 30, 1), (β, 40, 2)}, which Way-2 TRC query correctly computes π_A(σ_{B=10}(r)) with output schema (A)?
a | { t ∣ ∃ x ∈ r (t.B = 10 ∧ t.A = x.A) } | Wrong — referencing t.B adds column B to the output schema!
b | { t ∣ ∃ x ∈ r (x.B = 10 ∧ t.A = x.A ∧ t.B = x.B) } | Wrong — computes σ_{B=10}(r) projected on (A, B), returning {(α, 10)}.
*c | { t ∣ ∃ x ∈ r (x.B = 10 ∧ t.A = x.A) } | Correct! Tests B on bound variable x and exposes only t.A, yielding {(α)}.
d | { t ∣ t ∈ r ∧ t.B = 10 } | Wrong — returns entire 3-column tuple {(α, 10, 1)}.
explain: Output schema in Way-2 consists strictly of the attributes referenced on free variable t.
- In option c, x.B = 10 filters tuples inside r without mentioning t.B, while t.A = x.A populates output schema (A).
- Only row (α, 10, 1) passes x.B = 10, so the result is {(α)}.
- Option a leaks B into t's schema; option b explicitly projects (A, B); option d keeps all 3 columns (A, B, C).
- Similarly, for R(A, B), π_A(σ_{B=17}(r)) in Korth is { t | ∃ p ∈ r (t[A] = p[A] ∧ p[B] = 17) }.
trap: Always apply selection predicates on discarded columns to the bound variable (x.B = 10), never to the result variable t.
```

### Q8 · Combined `π_{A,B}(σ_{C=1}(r))`
```quiz
q: On r(A, B, C) = {(α, 10, 1), (α, 20, 1), (β, 30, 1), (β, 40, 2)}, what is the exact result of { t | ∃ x ∈ r (x.C = 1 ∧ t.A = x.A ∧ t.B = x.B) }?
a | {(α, 10, 1), (α, 20, 1), (β, 30, 1)} | Wrong — column C is NOT referenced on t, so degree is 2, not 3.
*b | {(α, 10), (α, 20), (β, 30)} | Correct! Rows 1–3 satisfy C = 1, and only (A, B) is supplied to t.
c | {(α, 10), (β, 30)} | Wrong — omits row 2 (α, 20, 1), which also has C = 1.
d | {(α), (β)} | Wrong — drops attribute B even though t.B = x.B supplies it.
explain: Bound variable x scans all 4 rows of r:
- Row 1 (α, 10, 1): C = 1 → supplies (α, 10) to t.
- Row 2 (α, 20, 1): C = 1 → supplies (α, 20) to t.
- Row 3 (β, 30, 1): C = 1 → supplies (β, 30) to t.
- Row 4 (β, 40, 2): C = 2 ≠ 1 → excluded.
- Because only t.A and t.B appear on t, the output schema is (A, B) and result is {(α, 10), (α, 20), (β, 30)} (option b). Equivalently in Way-1: { t.A, t.B | t ∈ r ∧ t.C = 1 }.
trap: Check which attributes are bound to t—not which attributes are tested on x—to determine the result degree.
```

### Q9 · Combined `π_A(σ_{B=10 ∧ A=β}(r))` (Empty Output)
```quiz
q: On r(A, B, C) = {(α, 10, 1), (α, 20, 1), (β, 30, 1), (β, 40, 2)}, what does { t | ∃ x ∈ r (x.B = 10 ∧ x.A = β ∧ t.A = x.A) } return?
a | {(α), (β)} | Wrong — confuses ∧ with ∨.
b | {(β)} | Wrong — rows with A = β have B = 30 and B = 40, neither equal to 10.
c | {(α)} | Wrong — row with B = 10 has A = α ≠ β.
*d | ∅ (empty set) | Correct! No row in r satisfies both B = 10 and A = β simultaneously.
explain: Check every tuple x ∈ r against x.B = 10 ∧ x.A = β:
- (α, 10, 1): B = 10 (T), A = β (F) → F.
- (α, 20, 1): B = 10 (F) → F.
- (β, 30, 1): B = 10 (F), A = β (T) → F.
- (β, 40, 2): B = 10 (F), A = β (T) → F.
- No witness x exists, so the output is ∅ (option d). Equivalently in Way-1: { t.A | t ∈ r ∧ t.B = 10 ∧ t.A = β }.
trap: Even when x.A = β is fixed, Way-2 still includes t.A = x.A to define the output schema and supply values when matches exist.
```

## 2. Set Operations & Cartesian Product (Q10–Q16)

### Q10 · Union `r ∪ s` & Variable Scope Independence
```quiz
q: Given union-compatible r(A, B) = {(α, 1), (α, 2), (β, 1)} and s(A, B) = {(α, 2), (β, 3)}, compare Q1: { t | (∃ x ∈ r (t.A = x.A ∧ t.B = x.B)) ∨ (∃ x ∈ s (t.A = x.A ∧ t.B = x.B)) } with Q2: { t | (∃ x ∈ r (t.A = x.A ∧ t.B = x.B)) ∨ (∃ y ∈ s (t.A = y.A ∧ t.B = y.B)) }.
a | Q1 is invalid because x cannot appear twice in one query. | Wrong — disjoint quantified scopes are independent placeholders.
b | Q1 returns {(α, 2)} (intersection) while Q2 returns {(α, 1), (α, 2), (β, 1), (β, 3)}. | Wrong — separate ∃ x scopes do NOT force x in r and x in s to be equal!
*c | Q1 and Q2 are equivalent; both return {(α, 1), (α, 2), (β, 1), (β, 3)}. | Correct! Independent quantifier scopes behave identically, and duplicate (α, 2) collapses once.
d | Both return 5 tuples including two copies of (α, 2). | Wrong — TRC uses set semantics, so cardinality is 4, not 5.
explain: In First-Order Logic, the variable x in (∃ x ∈ r (…)) is local to that parenthesized subformula, and the x in (∃ x ∈ s (…)) is a completely independent placeholder.
- Renaming the second bound variable from x to y produces an α-equivalent formula Q2 (option c).
- Result tuples: (α, 1) from r, (α, 2) from both (kept once), (β, 1) from r, (β, 3) from s → 4 tuples total.
- Way-1 equivalent: { t | t ∈ r ∨ t ∈ s }.
trap: Reusing x across separate quantified scopes is legal in FOL—only sharing one outer ∃ x across both forces the same tuple.
```

### Q11 · Intersection `r ∩ s` (Way-1 & Way-2)
```quiz
q: Given r(A, B) = {(α, 1), (α, 2), (β, 1)} and s(A, B) = {(α, 2), (β, 3)}, which TRC expression correctly computes r ∩ s and what is its result?
a | { t ∣ t ∈ r ∨ t ∈ s } → {(α, 1), (α, 2), (β, 1), (β, 3)} | Wrong — computes union r ∪ s.
*b | { t ∣ (∃ x ∈ r (x.A = t.A ∧ x.B = t.B)) ∧ (∃ y ∈ s (y.A = t.A ∧ y.B = t.B)) } → {(α, 2)} | Correct! Matches tuples present in both r and s.
c | { t ∣ (∃ x ∈ r (x.A = t.A)) ∧ (∃ y ∈ s (y.B = t.B)) } → {(α, 2)} | Wrong — matches A from r with B from s independently, wrongly returning (α, 3) and (β, 2) too!
d | { t ∣ t ∈ r ∧ t ∉ s } → {(α, 1), (β, 1)} | Wrong — computes set difference r − s.
explain: A tuple t lies in r ∩ s iff there exists an identical tuple in r AND an identical tuple in s.
- Way-1: { t | t ∈ r ∧ t ∈ s }.
- Way-2: { t | (∃ x ∈ r (x.A = t.A ∧ x.B = t.B)) ∧ (∃ y ∈ s (y.A = t.A ∧ y.B = t.B)) } (option b).
- Only (α, 2) satisfies both halves, so the result is {(α, 2)}.
- Option c decouples A and B across different tuples, fabricating spurious pairs like (α, 3) (from (α, 1) ∈ r and (β, 3) ∈ s) and (β, 2) (from (β, 1) ∈ r and (α, 2) ∈ s)!
trap: Always match ALL attributes of t to the SAME witness x ∈ r, and ALL attributes of t to the SAME witness y ∈ s.
```

### Q12 · Set Difference `r − s` & De Morgan Trap
```quiz
q: On r(A, B) = {(α, 1), (α, 2), (β, 1)} and s(A, B) = {(α, 2), (β, 3)}, what does the buggy query { t | (∃ x ∈ r (x.A = t.A ∧ x.B = t.B)) ∧ (∀ y ∈ s (y.A ≠ t.A ∧ y.B ≠ t.B)) } return compared to the true r − s?
a | Buggy returns {(α, 1)}; true r − s is {(α, 1), (β, 1)}. | Wrong — (α, 1) also fails the buggy ∧ test against (α, 2) ∈ s!
b | Buggy returns {(β, 1)}; true r − s is {(α, 1), (β, 1)}. | Wrong — (β, 1) also fails the buggy ∧ test against (β, 3) ∈ s!
*c | Buggy returns ∅; true r − s is {(α, 1), (β, 1)}. | Correct! Wrong ∧ rejects (α, 1) (shares A = α with (α, 2)) and (β, 1) (shares A = β with (β, 3)).
d | Both return {(α, 1), (β, 1)}. | Wrong — ∧ and ∨ are NOT equivalent when negating a conjunction.
explain: True r − s = {(α, 1), (β, 1)}. Its exact Way-2 forms are:
- ¬∃ form: { t | (∃ x ∈ r (x.A = t.A ∧ x.B = t.B)) ∧ ¬(∃ y ∈ s (y.A = t.A ∧ y.B = t.B)) }.
- ∀ form (by De Morgan: ¬(∃ y (α ∧ β)) ≡ ∀ y (¬α ∨ ¬β)): { t | (∃ x ∈ r (x.A = t.A ∧ x.B = t.B)) ∧ (∀ y ∈ s (y.A ≠ t.A ∨ y.B ≠ t.B)) }.
- Test the buggy ∧ version on every tuple of r:
  - (α, 1) vs (α, 2) ∈ s: α ≠ α is FALSE → rejected!
  - (α, 2) vs (α, 2) ∈ s: α ≠ α is FALSE → rejected!
  - (β, 1) vs (β, 3) ∈ s: β ≠ β is FALSE → rejected!
- Therefore the buggy query returns ∅ instead of {(α, 1), (β, 1)} (option c).
trap: Negating equality of multi-column tuples requires OR (differs on at least one column), never AND (differs on every column).
```

### Q13 · Cross Product `A × B` & Equality ≠ Assignment
```quiz
q: Given A(a₁, a₂) = {(1, 2), (3, 4), (5, 6)} and B(b₁) = {(7), (8)}, which statement about Way-1 and Way-2 TRC for A × B is TRUE?
a | Way-1 uses one free variable { t ∣ t ∈ A ∧ t ∈ B }. | Wrong — A and B have different schemas, and ∧ on one variable gives intersection, not cross product.
b | In Way-2, writing x.a₁ = t.a₁ is invalid because t.a₁ must be on the left side of =. | Wrong — = in TRC is symmetric equality, NOT assignment!
*c | Way-1 uses two free variables { t₁, t₂ ∣ t₁ ∈ A ∧ t₂ ∈ B }, while Way-2 uses one free variable t and produces 6 tuples of degree 3. | Correct! A × B has 3 × 2 = 6 rows with schema (a₁, a₂, b₁).
d | Way-2 produces 5 tuples because 3 + 2 = 5. | Wrong — Cartesian product multiplies cardinalities (3 × 2 = 6).
explain: Cross product pairs every row of A with every row of B:
- Output rows (6 total): (1,2,7), (1,2,8), (3,4,7), (3,4,8), (5,6,7), (5,6,8).
- Way-1 puts TWO free tuple variables on the LHS: { t₁, t₂ | t₁ ∈ A ∧ t₂ ∈ B }.
- Way-2 puts ONE free variable t(a₁, a₂, b₁) on the LHS: { t | (∃ x ∈ A (x.a₁ = t.a₁ ∧ x.a₂ = t.a₂)) ∧ (∃ y ∈ B (t.b₁ = y.b₁)) } (option c).
- Notice x.a₁ = t.a₁ and t.b₁ = y.b₁ both work because = is symmetric equality, not programming assignment.
trap: Count free variables carefully: Way-1 cross product puts two free variables on the LHS; Way-2 always keeps strictly one.
```

### Q14 · Cross Product with Same Attribute Names `r(A, B) × s(A, B)`
```quiz
q: Given r(A, B) = {(α, 1), (α, 2), (β, 1)} and s(A, B) = {(α, 2), (β, 3)}, how must the output tuple t be structured in Way-2 TRC for r × s, and how many tuples result?
a | Schema (A, B), 1 tuple | Wrong — that computes r ∩ s, not r × s.
b | Schema (A, B), 4 tuples | Wrong — that computes r ∪ s.
*c | Disambiguated schema (A₁, B₁, A₂, B₂), 6 tuples | Correct! Both relations share attribute names A and B, so output requires 4 distinct attributes and 3 × 2 = 6 rows.
d | Schema (A, B, A, B), 5 tuples | Wrong — duplicate column names are ambiguous in t.A, and cardinality is 3 × 2 = 6, not 3 + 2.
explain: Because both r and s contain attributes A and B, writing t.A would be ambiguous in Way-2.
- Rename the output columns to (A₁, B₁, A₂, B₂): { t | (∃ x ∈ r (x.A = t.A₁ ∧ x.B = t.B₁)) ∧ (∃ y ∈ s (y.A = t.A₂ ∧ y.B = t.B₂)) }.
- Cardinality is |r| × |s| = 3 × 2 = 6 tuples of degree 4 (option c).
- Note: Way-1 simply writes { t₁, t₂ | t₁ ∈ r ∧ t₂ ∈ s }.
trap: Always disambiguate colliding attribute names when building a single output tuple variable t for cross product.
```

### Q15 · Korth Cross Product `r(A, B) × s(C, D, E)`
```quiz
q: Given r(A, B) = {(α, 1), (β, 2)} and s(C, D, E) = {(α, 10, a), (β, 10, a), (β, 20, b), (γ, 10, b)}, what are the degree, cardinality, and Way-2 TRC query for r × s?
a | Degree 5, cardinality 6 | Wrong — multiplies 2 × 4 = 8, not 2 + 4 = 6.
*b | Degree 5, cardinality 8; { t ∣ (∃ x ∈ r (t.A = x.A ∧ t.B = x.B)) ∧ (∃ y ∈ s (t.C = y.C ∧ t.D = y.D ∧ t.E = y.E)) } | Correct! 2 + 3 = 5 attributes, 2 × 4 = 8 tuples.
c | Degree 4, cardinality 8 | Wrong — columns A and C have different names and are both retained (degree = 2 + 3 = 5).
d | Degree 5, cardinality 2 | Wrong — only natural/theta joins drop unmatched pairs; cross product pairs everything.
explain: For disjoint schemas R(A, B) and S(C, D, E):
- Degree = 2 + 3 = 5: (A, B, C, D, E).
- Cardinality = |r| × |s| = 2 × 4 = 8 tuples (option b): (α,1,α,10,a), (α,1,β,10,a), (α,1,β,20,b), (α,1,γ,10,b), (β,2,α,10,a), (β,2,β,10,a), (β,2,β,20,b), (β,2,γ,10,b).
- Notice on the slide, reusing x in both independent ∃ scopes is valid; renaming the second to y is clearer.
trap: In cross product, identical values across differently named attributes (like α in A and α in C) do NOT merge columns—degree strictly adds!
```

### Q16 · Spot the Query & Slide Typo: `t.A = t₂.C ∧ t.A = t₂.D`
```quiz
q: Given R(A, B) = {(1, 2), (3, 4)} and S(C, D) = {(1, 2), (3, 3)} with output schema t(A, B), consider Q_intended: { t | ∃ t₁ ∈ R ∃ t₂ ∈ S (t.A = t₁.A ∧ t.B = t₁.B ∧ t.A = t₂.C ∧ t.B = t₂.D) } vs Q_typo: { t | ∃ t₁ ∈ R ∃ t₂ ∈ S (t.A = t₁.A ∧ t.B = t₁.B ∧ t.A = t₂.C ∧ t.A = t₂.D) }. What do they return?
a | Both return R × S (4 tuples). | Wrong — result schema t has only 2 attributes (A, B), not 4.
b | Both return {(1, 2)}. | Wrong — Q_typo ignores t.B = t₂.D and checks t.A = t₂.D instead!
*c | Q_intended returns {(1, 2)} (positional r ∩ s); Q_typo returns {(3, 4)}. | Correct! Slide typo t.A = t₂.D matches (3, 4) with (3, 3) and rejects (1, 2) against (1, 2)!
d | Q_intended returns {(1, 2), (3, 4)}; Q_typo returns ∅. | Wrong — (3, 4) is NOT in S, and (3, 3) makes Q_typo true on (3, 4).
explain: Compare each tuple of R against S:
- Q_intended requires t₁.(A, B) = t₂.(C, D) (positional intersection r ∩ s):
  - (1, 2) matches (1, 2) ∈ S → included.
  - (3, 4) has no (3, 4) in S → excluded.
  - Result: {(1, 2)}.
- Q_typo accidentally replaced t.B = t₂.D with t.A = t₂.D, requiring t₁.A = t₂.C = t₂.D (ignoring t₁.B completely!):
  - (1, 2): needs 1 = t₂.C = t₂.D; S has (1, 2) where 1 ≠ 2 → excluded!
  - (3, 4): S has (3, 3) where 3 = 3 = 3 → included!
  - Result: {(3, 4)} (option c).
trap: Always check every attribute variable on both sides of = inside handwritten multi-column joins/intersections—one letter slip (t.A vs t.B) completely changes the query!
```

## 3. Relational Division (Q17–Q21)

### Q17 · Division `R(A, B) ÷ S(B)` (TRC-1 vs TRC-2)
```quiz
q: Given R(A, B) = {(1, a), (1, b), (1, c), (2, d), (2, a), (3, a), (3, b)} and S(B) = {(a), (b)}, what is R ÷ S and which pair correctly represents Way-1 (Perspective 2) and Way-2 (Perspective 1)?
a | {(1), (2), (3)}; Way-1 uses ∃ x ∈ S ∀ y ∈ R | Wrong — 2 lacks b, and quantifier order must be ∀ x ∈ S ∃ y ∈ R.
*b | {(1), (3)}; Way-1: { t.A ∣ t ∈ R ∧ ∀ x ∈ S ∃ y ∈ R (t[A] = y[A] ∧ y[B] = x[B]) }, Way-2: { t ∣ ∀ x ∈ S ∃ y ∈ R (t.A = y.A ∧ x.B = y.B) } | Correct! Matches Perspective 2 (R/S → Q) and Perspective 1 (Q → S → R) for nonempty S.
c | {(3)}; Way-1 uses y = t | Wrong — (1, c) does not disqualify A = 1, because {a, b} ⊆ {a, b, c}.
d | {(1), (3)}; Way-1 uses ∀ x ∈ S ∀ y ∈ R | Wrong — ∀ y ∈ R demands every single row of R to match x, impossible since S has 2 distinct values!
explain: Division R(A, B) ÷ S(B) keeps every A-value paired with *all* B-values in S:
- A = 1 → B-set {a, b, c} ⊇ {a, b} → YES.
- A = 2 → B-set {d, a} ⊅ {a, b} (missing b) → NO.
- A = 3 → B-set {a, b} ⊇ {a, b} → YES.
- Result: {(1), (3)} (option b).
- Perspective 2 (TRC-1) picks a "Main Actor" t ∈ R, puts t.A in pocket, and checks ∀ x ∈ S ∃ y ∈ R (y = t[A]·x).
- Perspective 1 (TRC-2) starts from output t ∈ Q(A) and checks ∀ x ∈ S ∃ y ∈ R (y = tx). (Note: add ∃ z ∈ R (z.A = t.A) in TRC-2 to remain safe if S = ∅.)
trap: Quantifier order in division is strictly ∀ x ∈ S ∃ y ∈ R—never flip it to ∃ y ∀ x or ∀ x ∀ y!
```

### Q18 · Mixing Relational Algebra Operators Inside TRC
```quiz
q: A slide displays { t | t ∈ π_A(R) ∧ ∀ x ∈ S ∃ y ∈ R (t[A] = y[A] ∧ y[B] = x[B]) }. Which statement is accurate in formal DBMS theory?
a | π, σ, ⋈, and × are standard built-in operators of pure TRC. | Wrong — they belong strictly to Relational Algebra, NOT pure TRC.
*b | π, σ, ⋈, and × are NOT allowed in pure TRC; replace t ∈ π_A(R) with pure TRC ∃ z ∈ R (z[A] = t[A]) (or use Way-1 t ∈ R). | Correct! Textbooks sometimes borrow π as shorthand, but pure TRC uses only logic.
c | t ∈ π_A(R) changes the output from R ÷ S to R × S. | Wrong — it only restricts t to R.A (keeping safety when S = ∅), preserving division.
d | Removing t ∈ π_A(R) produces an identical result even when S = ∅. | Wrong — when S = ∅, removing it returns the entire infinite domain!
explain: Relational Algebra operators (π, σ, ⋈, ×) are forbidden inside pure TRC formulas (option b).
- Korth writes r ÷ s = { t | t ∈ π_{R−S}(r) ∧ ∀ u ∈ s (tu ∈ r) } purely as readable shorthand.
- In strict TRC, write either Way-1 { t.A | t ∈ R ∧ ∀ x ∈ S ∃ y ∈ R (t[A] = y[A] ∧ y[B] = x[B]) } or Way-2 { t | (∃ z ∈ R (z[A] = t[A])) ∧ ∀ x ∈ S ∃ y ∈ R (t[A] = y[A] ∧ y[B] = x[B]) }.
- If given t ∈ π_A(R) in an exam question, focus on understanding the query logic rather than rejecting the question out of hand.
trap: Remember the boundary when S = ∅: t ∈ π_A(R) (or ∃ z ∈ R) yields π_A(R), whereas unguarded ∀ x ∈ ∅ is vacuously true over the whole domain.
```

### Q19 · Korth Division `r₁(a, b) ÷ r₂(b)`
```quiz
q: Given r₁(a, b) = {(1, 1), (1, 4), (2, 1), (2, 2), (2, 3), (2, 4), (3, 1), (3, 3), (3, 4)} and r₂(b) = {(1), (3)}, what is the result of r₁ ÷ r₂?
a | {(1), (2), (3)} | Wrong — a = 1 has b-values {1, 4}, missing 3.
b | {(2)} | Wrong — a = 3 has b-values {1, 3, 4}, which contains both 1 and 3!
*c | {(2), (3)} | Correct! Both 2 and 3 pair with every value in r₂ = {1, 3}.
d | {(1), (3)} | Wrong — 1 fails and 2 passes.
explain: Group r₁ by attribute a and check whether each group's b-set contains {1, 3}:
- a = 1: {1, 4} → missing 3 → NO.
- a = 2: {1, 2, 3, 4} ⊇ {1, 3} (witnesses (2, 1) and (2, 3)) → YES.
- a = 3: {1, 3, 4} ⊇ {1, 3} (witnesses (3, 1) and (3, 3)) → YES.
- Exact result: {(2), (3)} (option c).
- TRC-1: { t.a | t ∈ r₁ ∧ ∀ x ∈ r₂ ∃ y ∈ r₁ (t.a = y.a ∧ y.b = x.b) }.
- TRC-2 (guarded): { t | (∃ z ∈ r₁ (z.a = t.a)) ∧ ∀ x ∈ r₂ ∃ y ∈ r₁ (t.a = y.a ∧ y.b = x.b) }.
trap: Trace y ∈ r₁ separately for each x ∈ r₂—the witness row y can differ for x = 1 vs x = 3 and does not need to match the outer row t.
```

### Q20 · Division Exercise `A(sno, pno) ÷ B2(pno)`
```quiz
q: Given A(sno, pno) = {(s1, p1), (s1, p2), (s1, p3), (s1, p4), (s2, p1), (s2, p2), (s3, p2), (s4, p2), (s4, p4)} and B2(pno) = {(p2), (p4)}, write both TRC-1 and TRC-2 for A ÷ B2 and find its output.
a | {(s1)} | Wrong — s4 supplies {p2, p4}, which covers all of B2.
*b | {(s1), (s4)} | Correct! TRC-1: { t.sno ∣ t ∈ A ∧ ∀ x ∈ B2 ∃ y ∈ A (y.sno = t.sno ∧ y.pno = x.pno) }.
c | {(s1), (s2), (s4)} | Wrong — s2 supplies {p1, p2}, missing p4.
d | {(s1), (s2), (s3), (s4)} | Wrong — s2 and s3 both lack p4.
explain: Check parts supplied by each sno against B2 = {p2, p4}:
- s1: {p1, p2, p3, p4} ⊇ {p2, p4} → YES.
- s2: {p1, p2} → missing p4 → NO.
- s3: {p2} → missing p4 → NO.
- s4: {p2, p4} ⊇ {p2, p4} → YES.
- Result: {(s1), (s4)} (option b).
- TRC-1: { t.sno | t ∈ A ∧ ∀ x ∈ B2 ∃ y ∈ A (y.sno = t.sno ∧ y.pno = x.pno) }.
- TRC-2: { t | ∀ x ∈ B2 ∃ y ∈ A (y.sno = t.sno ∧ y.pno = x.pno) } (add ∃ z ∈ A (z.sno = t.sno) ∧ for safety when B2 = ∅).
trap: Watch the difference between "supplies p2 OR p4" (all 4 suppliers) vs "supplies p2 AND p4" (division: only s1 and s4).
```

### Q21 · Multi-Attribute Division `r(A, B, C, D, E) ÷ s(D, E)`
```quiz
q: Given r(A, B, C, D, E) = {(α, a, α, a, 1), (α, a, γ, a, 1), (α, a, γ, b, 1), (β, a, γ, a, 1), (β, a, γ, b, 3), (γ, a, γ, a, 1), (γ, a, γ, b, 1), (γ, a, β, b, 1)} and s(D, E) = {(a, 1), (b, 1)}, what is r ÷ s?
a | {(α, a, γ), (β, a, γ), (γ, a, γ)} | Wrong — (β, a, γ) is paired with (b, 3), NOT (b, 1)!
*b | {(α, a, γ), (γ, a, γ)} | Correct! Both triples pair with {(a, 1), (b, 1)}.
c | {(α, a, α), (α, a, γ), (γ, a, γ), (γ, a, β)} | Wrong — (α, a, α) lacks (b, 1) and (γ, a, β) lacks (a, 1).
d | {(γ, a, γ)} | Wrong — misses (α, a, γ) from rows 2 and 3.
explain: Group all 8 rows of r by (A, B, C) and check whether each group's (D, E) set contains s = {(a, 1), (b, 1)}:
- (α, a, α): {(a, 1)} → missing (b, 1) → NO.
- (α, a, γ): {(a, 1), (b, 1)} ⊇ s → YES.
- (β, a, γ): {(a, 1), (b, 3)} → missing (b, 1) because 3 ≠ 1 → NO.
- (γ, a, γ): {(a, 1), (b, 1)} ⊇ s → YES.
- (γ, a, β): {(b, 1)} → missing (a, 1) → NO.
- Exact result Q(A, B, C): {(α, a, γ), (γ, a, γ)} (option b).
- TRC-2: { t | ∀ x ∈ s (∃ y ∈ r (t.A = y.A ∧ t.B = y.B ∧ t.C = y.C ∧ y.D = x.D ∧ y.E = x.E)) } (add ∃ z ∈ r (z.ABC = t.ABC) for empty-s safety).
- TRC-1: { t.ABC | t ∈ r ∧ ∀ x ∈ s ∃ y ∈ r (x.DE = y.DE ∧ t.ABC = y.ABC) }.
trap: Multi-column division checks FULL tuple equality on (D, E)—matching D = b with E = 3 fails against (b, 1)!
```

## 4. Natural Join, Max Salary & FOL Rewrites (Q22–Q25)

### Q22 · Natural Join `R(A, B) ⋈ S(A, D)` — Implicit vs Explicit Equality
```quiz
q: Compare Q_implicit: { t | (∃ x ∈ R (x.A = t.A ∧ x.B = t.B)) ∧ (∃ y ∈ S (y.A = t.A ∧ y.D = t.D)) } with Q_explicit: { t | ∃ x ∈ R ∃ y ∈ S (x.A = t.A ∧ x.B = t.B ∧ y.A = t.A ∧ y.D = t.D ∧ x.A = y.A) } for R(A, B) ⋈ S(A, D). Which is TRUE?
a | Q_implicit computes R × S because x.A = y.A is missing. | Wrong — x.A = t.A and y.A = t.A force x.A = y.A!
*b | Q_implicit and Q_explicit are equivalent; both compute R(A, B) ⋈ S(A, D) with schema (A, B, D) and one free variable t. | Correct! Transitivity of equality enforces x.A = y.A automatically.
c | Q_explicit outputs degree 4 with two A columns. | Wrong — only t.A is referenced on t, so degree is 3: (A, B, D).
d | Way-1 for R ⋈ S is { t ∣ t ∈ R ∧ t ∈ S }. | Wrong — R and S are not union-compatible; Way-1 is { x, y.D ∣ x ∈ R ∧ y ∈ S ∧ x.A = y.A }.
explain: In Q_implicit, result tuple t has attributes (A, B, D):
- First clause forces x.A = t.A and x.B = t.B for some x ∈ R.
- Second clause forces y.A = t.A and y.D = t.D for some y ∈ S.
- By transitivity of =, x.A = t.A = y.A, so x.A = y.A is automatically enforced (option b).
- Korth's slide on R(A, B, C, D) ⋈ S(B, D, E) writes p[B] = q[B] ∧ p[D] = q[D] explicitly—equally valid and clear.
- Key benefit of TRC-2 across all operations: strictly ONE free variable (t) on the LHS; all RHS variables are bound.
trap: Don't mistakenly label a Way-2 natural join "wrong" just because x.A = y.A isn't written separately—check if both equate to t.A!
```

### Q23 · Maximum Salary — Safe vs Unsafe TRC-2
```quiz
q: Given salary(employee, salary-amount) = {(e1, 10), (e2, 20), (e3, 20), (e5, 30), (e4, 30)}, which statement about Q_slide: { t | ∀ x ∈ salary (t.sal ≥ x.sal) } is TRUE?
a | Q_slide is safe and returns {(30)}. | Wrong — t.sal is unconstrained! Any value ≥ 30 (e.g., 50, 999) satisfies ∀ x ∈ salary (t.sal ≥ x.sal)!
b | Q_slide returns {(30), (30)} because of the tie between e4 and e5. | Wrong — TRC removes duplicates AND Q_slide is unsafe.
*c | Q_slide is unsafe (returns all domain values ≥ 30); adding ∃ y ∈ salary (t.sal = y.sal) makes it correctly return {(30)}. | Correct! Way-1 { t.salary-amount ∣ t ∈ salary ∧ ∀ x ∈ salary (t.salary-amount ≥ x.salary-amount) } is already safe.
d | Q_slide returns ∅ because 30 ≥ 30 is false. | Wrong — 30 ≥ 30 is TRUE; only strict > fails.
explain: Test Q_slide = { t | ∀ x ∈ salary (t.sal ≥ x.sal) } with t.sal = 100:
- 100 ≥ 10 (T), 100 ≥ 20 (T), 100 ≥ 30 (T).
- Since t.sal is never required to come from the salary table, Q_slide admits 30, 31, 40, 100, … — an infinite, **unsafe** result! (Option c catches this exact slide omission!)
- Safe Way-1: { t.salary-amount | t ∈ salary ∧ ∀ x ∈ salary (t.salary-amount ≥ x.salary-amount) } → {30}.
- Safe Way-2: { t | (∃ y ∈ salary (t.sal = y.sal)) ∧ (∀ x ∈ salary (t.sal ≥ x.sal)) } → {30}.
- Both deduplicate the tie between (e5, 30) and (e4, 30) under set semantics.
trap: In universal comparison queries (max/min), an unguarded free variable t can escape to ∞ or −∞—always anchor t inside the table!
```

### Q24 · Maximum Salary — Strict `>` Trap
```quiz
q: On salary(employee, salary-amount) = {(e1, 10), (e2, 20), (e3, 20), (e5, 30), (e4, 30)}, what is returned by the guarded query { t | (∃ y ∈ salary (t.sal = y.sal)) ∧ ∀ x ∈ salary (t.sal > x.sal) }?
a | {(30)} | Wrong — fails when x binds to (e4, 30) or (e5, 30), because 30 > 30 is false.
b | {(20), (30)} | Wrong — 20 < 30 and 30 is not > 30.
*c | ∅ (empty set) | Correct! No salary in the table is strictly greater than itself.
d | All numbers > 30 | Wrong — the guard ∃ y ∈ salary (t.sal = y.sal) prevents values outside the table from appearing.
explain: Because ∃ y ∈ salary (t.sal = y.sal) limits t.sal to {10, 20, 30}:
- t.sal = 10 fails against x.sal = 20, 30 (and 10).
- t.sal = 20 fails against x.sal = 30 (and 20).
- t.sal = 30 fails against x.sal = 30 (30 > 30 is false!).
- Even if there were no tie at 30, every tuple still fails strictly > against *itself*, so the result is always ∅ (option c).
- Note: without the membership guard, { t | ∀ x ∈ salary (t.sal > x.sal) } would admit every domain value strictly greater than 30!
trap: Maximum queries always need ≥ (non-strict), and minimum queries always need ≤ (non-strict)—never > or < unless you explicitly exclude x = t / x.sal = t.sal.
```

### Q25 · FOL Bounded Quantifier Rewrite
```quiz
q: Using the implication equivalence P → Q ≡ ¬P ∨ Q, which First-Order Logic formulas are BOTH equivalent to the bounded statement ∀ x ∈ Human (mortal(x))?
a | ∀ x (Human(x) ∧ mortal(x))  and  ∀ x (¬Human(x) ∧ mortal(x)) | Wrong — demands every object in the universe be human!
b | ∃ x (Human(x) → mortal(x))  and  ∀ x (Human(x) ∨ ¬mortal(x)) | Wrong — swaps quantifier and negates the wrong side.
*c | ∀ x (Human(x) → mortal(x))  and  ∀ x (¬Human(x) ∨ mortal(x)) | Correct! Both accurately express "every human is mortal" in FOL.
d | ∀ x (mortal(x) → Human(x))  and  ∀ x (Human(x) ∨ mortal(x)) | Wrong — reverses the implication ("every mortal is human").
explain: Expand the bounded universal quantifier ∀ x ∈ r (P(x)):
- Step 1: Restrict x conditionally using implication →: ∀ x (Human(x) → mortal(x)).
- Step 2: Apply P → Q ≡ ¬P ∨ Q: ∀ x (¬Human(x) ∨ mortal(x)) (option c).
- Contrast with bounded existential: ∃ x ∈ Human (mortal(x)) ≡ ∃ x (Human(x) ∧ mortal(x)) (uses ∧, NOT →!).
- Also note the notation slip on one slide writing ∀ x ∈ Human(x): avoid mixing set membership (∈) with predicate syntax Human(x).
trap: Universal quantifier ∀ ALWAYS pairs with → (or ¬P ∨ Q); existential quantifier ∃ ALWAYS pairs with ∧.
```

## 5. Sailors–Boats–Reserves Classic Queries (`Q26–Q32`, `P.168–183`)

### Q26 · Names & Ages of Sailors With Rating Above 7 (`Q12`)
```quiz
q: On Sailors(sid, sname, rating, age) instance S3, which Way-2 TRC query correctly returns the names and ages of sailors with rating above 7, and how many tuples result?
a | { P ∣ ∃ S ∈ Sailors (S.rating > 7 ∧ P.name = S.sname ∧ P.age = S.age ∧ P.rating = S.rating) } → 5 tuples | Wrong — referencing P.rating leaks rating into the output schema (degree 3 instead of 2).
*b | { P ∣ ∃ S ∈ Sailors (S.rating > 7 ∧ P.name = S.sname ∧ P.age = S.age) } → 5 tuples | Correct! Output schema is (name, age), yielding (Lubber, 55.5), (Andy, 25.5), (Rusty, 35.0), (Zorba, 16.0), and (Horatio, 35.0).
c | { P ∣ ∃ S ∈ Sailors (S.rating ≥ 7 ∧ P.name = S.sname ∧ P.age = S.age) } → 7 tuples | Wrong — "above 7" means strict >, excluding Dustin (7) and Horatio sid=64 (7).
d | { P ∣ ∃ S ∈ Sailors (S.rating > 7 ∧ P.name = S.sname ∧ P.age = S.age) } → 4 tuples | Wrong — Horatio (sid=74, rating=9) also qualifies alongside Lubber, Andy, Rusty, and Zorba.
explain: Check every tuple in S3 for S.rating > 7:
- Qualifying sids: 31 (Lubber, 55.5), 32 (Andy, 25.5), 58 (Rusty, 35.0), 71 (Zorba, 16.0), 74 (Horatio, 35.0).
- Since only P.name and P.age appear on free variable P, its inferred schema is (name, age) (option b).
- Way-1 equivalent: { t.sname, t.age ∣ t ∈ Sailors ∧ t.rating > 7 }.
trap: Do not mention discarded fields on P, and keep rating > 7 strict (excludes sid 22 and sid 64).
```

### Q27 · Sailor Name, Boat ID & Reservation Date (`Q13`)
```quiz
q: Given Sailors(sid, sname, rating, age) and Reserves(sid, bid, day), which TRC query returns (sname, bid, day) for every reservation?
*a | { P ∣ ∃ R ∈ Reserves ∃ S ∈ Sailors (R.sid = S.sid ∧ P.bid = R.bid ∧ P.day = R.day ∧ P.sname = S.sname) } | Correct! Joins Reserves and Sailors on sid and exposes only sname, bid, and day on P.
b | { P ∣ ∃ R ∈ Reserves ∃ S ∈ Sailors (P.bid = R.bid ∧ P.day = R.day ∧ P.sname = S.sname) } | Wrong — missing join condition R.sid = S.sid produces a Cartesian product pairing every reservation with every sailor!
c | { P ∣ ∃ R ∈ Reserves ∀ S ∈ Sailors (R.sid = S.sid ∧ P.bid = R.bid ∧ P.day = R.day ∧ P.sname = S.sname) } | Wrong — ∀ S ∈ Sailors requires one reservation's sid to equal EVERY sailor's sid simultaneously.
d | { P ∣ ∃ R ∈ Reserves ∃ S ∈ Sailors (R.sid = S.sid ∧ P.sid = R.sid ∧ P.bid = R.bid ∧ P.day = R.day ∧ P.sname = S.sname) } | Wrong — adds sid to the output schema of P (degree 4 instead of 3).
explain: To pair each reservation R with the sailor S who made it:
- Quantify both tuples existentially: ∃ R ∈ Reserves ∃ S ∈ Sailors.
- Join on the common key: R.sid = S.sid.
- Populate exactly the 3 requested output fields on P: P.bid = R.bid ∧ P.day = R.day ∧ P.sname = S.sname (option a).
trap: Always verify the join predicate (R.sid = S.sid) is present — TRC does not implicitly join on identically named attributes across bound variables!
```

### Q28 · Names of Sailors Who Reserved Boat 103 (`Q1`)
```quiz
q: Which TRC query finds the names of sailors who have reserved boat 103?
a | { P ∣ ∃ S ∈ Sailors ∃ R ∈ Reserves (R.sid = S.sid ∧ P.bid = 103 ∧ P.sname = S.sname) } | Wrong — writing P.bid = 103 adds bid to the output schema!
*b | { P ∣ ∃ S ∈ Sailors ∃ R ∈ Reserves (R.sid = S.sid ∧ R.bid = 103 ∧ P.sname = S.sname) } | Correct! Tests R.bid = 103 on bound variable R and exposes only P.sname.
c | { P ∣ ∃ S ∈ Sailors ∃ R ∈ Reserves (R.bid = 103 ∧ P.sname = S.sname) } | Wrong — missing R.sid = S.sid returns ALL sailor names as long as anyone reserved boat 103.
d | { P ∣ ∃ S ∈ Sailors ∀ R ∈ Reserves (R.sid = S.sid ∧ R.bid = 103 ∧ P.sname = S.sname) } | Wrong — requires EVERY reservation in the entire table to belong to sailor S and boat 103.
explain: For each sailor S, ask whether there exists a reservation R belonging to S (R.sid = S.sid) for boat 103 (R.bid = 103).
- Output tuple P touches only P.sname (option b).
- Dropping R.sid = S.sid (option c) decouples S from R completely.
trap: Test constant filters on bound variables (R.bid = 103), never on free variable P.
```

### Q29 · Names of Sailors Who Reserved a Red Boat (`Q2`)
```quiz
q: Compare Q_nested: { P ∣ ∃ S ∈ Sailors ∃ R ∈ Reserves (R.sid = S.sid ∧ P.sname = S.sname ∧ ∃ B ∈ Boats (B.bid = R.bid ∧ B.color = 'red')) } and Q_flat: { P ∣ ∃ S ∈ Sailors ∃ R ∈ Reserves ∃ B ∈ Boats (R.sid = S.sid ∧ B.bid = R.bid ∧ B.color = 'red' ∧ P.sname = S.sname) }. Which statement is TRUE?
a | Only Q_nested is valid; Q_flat returns boats of all colors. | Wrong — B.color = 'red' filters B identically in both queries.
b | Only Q_flat is valid; TRC forbids nested ∃ quantifiers. | Wrong — First-Order Logic allows arbitrarily nested quantifiers.
*c | Q_nested and Q_flat are logically equivalent; both return the names of sailors who reserved at least one red boat. | Correct! Pulling ∃ B out across conjunctions (∧) preserves exact meaning.
d | Q_nested returns whole Sailor tuples while Q_flat returns only sname. | Wrong — both reference only P.sname on P.
explain: By standard First-Order Logic prenex equivalence, when B does not occur in α:
- α ∧ (∃ B β(B)) ≡ ∃ B (α ∧ β(B)).
- Both Q_nested and Q_flat find sailors S linked via R to some boat B with B.color = 'red' (option c).
trap: Prenex movement works cleanly across ∧ for ∃; watch scopes carefully whenever ¬ or ∀ is involved!
```

### Q30 · Names of Sailors Who Reserved at Least Two Boats (`Q7`)
```quiz
q: Which TRC query correctly finds the names of sailors who have reserved at least two DIFFERENT boats?
a | { P ∣ ∃ S ∈ Sailors ∃ R1 ∈ Reserves ∃ R2 ∈ Reserves (S.sid = R1.sid ∧ R1.sid = R2.sid ∧ P.sname = S.sname) } | Wrong — R1 and R2 can bind to the SAME row, matching sailors with only 1 reservation!
b | { P ∣ ∃ S ∈ Sailors ∃ R1 ∈ Reserves ∃ R2 ∈ Reserves (S.sid = R1.sid ∧ R1.sid = R2.sid ∧ R1.day ≠ R2.day ∧ P.sname = S.sname) } | Wrong — reserving the SAME boat on two different days satisfies R1.day ≠ R2.day!
*c | { P ∣ ∃ S ∈ Sailors ∃ R1 ∈ Reserves ∃ R2 ∈ Reserves (S.sid = R1.sid ∧ R1.sid = R2.sid ∧ R1.bid ≠ R2.bid ∧ P.sname = S.sname) } | Correct! Enforces two distinct boat IDs reserved by the same sailor S.
d | { P ∣ ∃ S ∈ Sailors ∃ R1 ∈ Reserves ∃ R2 ∈ Reserves (S.sid = R1.sid ∧ R2.sid = R1.sid ∧ R1.bid = R2.bid ∧ P.sname = S.sname) } | Wrong — R1.bid = R2.bid selects sailors who reserved the same boat (even once).
explain: To check "at least two distinct boats", introduce two bound variables R1, R2 ∈ Reserves:
- Same sailor: S.sid = R1.sid ∧ R1.sid = R2.sid.
- Different boats: R1.bid ≠ R2.bid (option c).
- Note that R1.bid ≠ R2.bid automatically guarantees R1 and R2 are distinct tuples too.
trap: In "at least two X" self-join queries, ALWAYS write the inequality on the distinguishing attribute (R1.bid ≠ R2.bid), not just day or tuple inequality!
```

### Q31 · Names of Sailors Who Reserved All Boats (`Q9`)
```quiz
q: Which TRC query finds the names of sailors who have reserved ALL boats in Boats?
a | { P ∣ ∃ S ∈ Sailors ∃ B ∈ Boats (∃ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid ∧ P.sname = S.sname)) } | Wrong — ∃ B ∈ Boats asks for sailors who reserved AT LEAST ONE boat, not all boats.
*b | { P ∣ ∃ S ∈ Sailors ∀ B ∈ Boats (∃ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid ∧ P.sname = S.sname)) } | Correct! Matches the textbook division pattern (and pulling P.sname = S.sname outside ∀ B keeps Boats = ∅ safe too).
c | { P ∣ ∃ S ∈ Sailors ∀ B ∈ Boats (∀ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid ∧ P.sname = S.sname)) } | Wrong — ∀ R requires every reservation in the table to match both S and B.
d | { P ∣ ∀ S ∈ Sailors ∀ B ∈ Boats (∃ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid ∧ P.sname = S.sname)) } | Wrong — requires EVERY sailor to reserve every boat.
explain: Translate "there exists a sailor S such that for every boat B, there exists a reservation R linking S and B":
- Outer quantifier: ∃ S ∈ Sailors.
- Universal condition: ∀ B ∈ Boats.
- Witness reservation: ∃ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid) (option b).
- Edge note: placing P.sname = S.sname outside ∀ B ∈ Boats handles the empty-Boats case cleanly without leaving P.sname unbound.
trap: Universal division pattern is strictly ∃ S ∀ B ∃ R — swapping ∃ B and ∀ B completely changes the meaning from "all" to "some".
```

### Q32 · Sailors Who Reserved All Red Boats (`Q14`)
```quiz
q: Which pair of TRC queries correctly finds entire Sailors tuples for sailors who have reserved ALL RED boats (on instances B1, R2, S3: sids 22 and 31)?
a | ∀ B ∈ Boats (B.color = 'red' ∧ (∃ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid))) | Wrong — using ∧ falsely demands that EVERY boat in Boats be red!
*b | { S ∣ S ∈ Sailors ∧ ∀ B ∈ Boats (B.color = 'red' → (∃ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid))) }  ≡  { S ∣ S ∈ Sailors ∧ ∀ B ∈ Boats (B.color ≠ 'red' ∨ (∃ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid))) } | Correct! Uses p → q ≡ ¬p ∨ q so non-red boats pass vacuously.
c | { S ∣ S ∈ Sailors ∧ ∀ B ∈ Boats (B.color = 'red' ∨ (∃ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid))) } | Wrong — makes every red boat pass vacuously without checking reservations!
d | { S ∣ S ∈ Sailors ∧ ∃ B ∈ Boats (B.color = 'red' → (∃ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid))) } | Wrong — ∃ B passes the moment ANY single non-red boat exists in Boats!
explain: For each candidate sailor S ∈ Sailors and each boat B ∈ Boats, require: "if B is red, then S reserved B."
- Implication form: B.color = 'red' → (∃ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid)).
- Disjunction form (via p → q ≡ ¬p ∨ q): B.color ≠ 'red' ∨ (∃ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid)) (option b).
- Because the result variable is S ∈ Sailors, entire Sailor tuples are returned directly (sids 22 and 31 on B1, R2, S3).
trap: Conditional universal queries ("for all red X, P(X)") ALWAYS use → (or ≠ / ¬ ... ∨ ...), NEVER ∧!
```
