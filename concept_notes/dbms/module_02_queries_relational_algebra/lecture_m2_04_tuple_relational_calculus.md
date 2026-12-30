## 1. Core Concept: Declarative TRC & Two Styles

**Tuple Relational Calculus (TRC)** is a **declarative (nonprocedural)** query language based on a subset of First-Order Logic (FOL). Unlike Relational Algebra (RA), it states *what* [[Tuple]]s belong in the answer without specifying evaluation order.

```formula
{ t | P(t) }     (t ∈ r : tuple variable t ranges over relation r; t.A or t[A] : attribute A value)
```

```figure
id: dbms_arch
caption: Figure 1 — DBMS architecture context: declarative query languages sit above query optimization and execution.
```

| Style | Direction | Free Vars (LHS) | Textbooks / Exam |
|---|---|---|---|
| **Way-1 (TRC-1)** | Logic → Result | 1 or more (e.g., `t.A`, `t₁, t₂`) | Navathe; GATE |
| **Way-2 (TRC-2)** | Result → Logic | Strictly **1** (`t`) | Korth, Ramakrishnan & Gehrke; GATE |

```aside
label: Key rule.
Equality (`=`) in TRC is **symmetric comparison**, never assignment. Read `x.A = t.A` as *"bound variable `x.A` supplies the value for result attribute `t.A`."*
```

## 2. All 8 Relational Algebra Operations in TRC

| Operation | RA Form | Way-1 (`TRC-1`) | Way-2 (`TRC-2`) |
|---|---|---|---|
| Select | `σ_{B=17}(r)` on `R(A,B)` | `{ t \| t ∈ r ∧ t.B = 17 }` | `{ t \| ∃ x ∈ r (t.A = x.A ∧ t.B = x.B ∧ x.B = 17) }` |
| Project | `π_A(r)` on `r(A,B,C)` | `{ t.A \| t ∈ r }` | `{ t \| ∃ x ∈ r (t.A = x.A) }` |
| Select + Project | `π_A(σ_{B=10}(r))` | `{ t.A \| t ∈ r ∧ t.B = 10 }` | `{ t \| ∃ x ∈ r (x.B = 10 ∧ t.A = x.A) }` |
| Union | `r ∪ s` (union-compat.) | `{ t \| t ∈ r ∨ t ∈ s }` | `{ t \| (∃ x ∈ r (t = x)) ∨ (∃ y ∈ s (t = y)) }` |
| Intersection | `r ∩ s` | `{ t \| t ∈ r ∧ t ∈ s }` | `{ t \| (∃ x ∈ r (t = x)) ∧ (∃ y ∈ s (t = y)) }` |
| Difference | `r − s` | `{ t \| t ∈ r ∧ t ∉ s }` | `{ t \| (∃ x ∈ r (t = x)) ∧ (∀ y ∈ s (y.A ≠ t.A ∨ y.B ≠ t.B)) }` |
| Cross Product | `A(a₁,a₂) × B(b₁)` | `{ t₁, t₂ \| t₁ ∈ A ∧ t₂ ∈ B }` | `{ t \| (∃ x ∈ A (x.a₁ = t.a₁ ∧ x.a₂ = t.a₂)) ∧ (∃ y ∈ B (y.b₁ = t.b₁)) }` |
| Natural Join | `R(A,B) ⋈ S(A,D)` | `{ x, y.D \| x ∈ R ∧ y ∈ S ∧ x.A = y.A }` | `{ t \| (∃ x ∈ R (x.(AB) = t.(AB))) ∧ (∃ y ∈ S (y.(AD) = t.(AD))) }` |
| Division | `R(A,B) ÷ S(B)` | `{ t.A \| t ∈ R ∧ ∀ x ∈ S ∃ y ∈ R (t.A = y.A ∧ y.B = x.B) }` | `{ t \| (∃ z ∈ R (z.A = t.A)) ∧ ∀ x ∈ S ∃ y ∈ R (t.A = y.A ∧ y.B = x.B) }` |

*Shorthand note: `t = x` above expands attribute-by-attribute (e.g., `t.A = x.A ∧ t.B = x.B`). In `R ⋈ S` (Way-2), `x.A = y.A` holds implicitly by transitivity through `t.A`. For same-named cross product `r(A, B) × s(A, B)`, disambiguate `t` as `(A₁, B₁, A₂, B₂)`.*

```quiz
q: Given r(A, B) = {(α, 1), (α, 2), (β, 1)} and s(A, B) = {(α, 2), (β, 3)}, which Way-2 TRC formula correctly computes r − s?
a | { t ∣ (∃ x ∈ r (x.A = t.A ∧ x.B = t.B)) ∧ (∀ y ∈ s (y.A ≠ t.A ∧ y.B ≠ t.B)) } | Wrong — using ∧ rejects (α, 1) and (β, 1), returning ∅!
*b | { t ∣ (∃ x ∈ r (x.A = t.A ∧ x.B = t.B)) ∧ (∀ y ∈ s (y.A ≠ t.A ∨ y.B ≠ t.B)) } | Correct! De Morgan flips ¬(y.A = t.A ∧ y.B = t.B) into y.A ≠ t.A ∨ y.B ≠ t.B.
c | { t ∣ (∃ x ∈ r (x.A = t.A ∧ x.B = t.B)) ∨ (∀ y ∈ s (y.A ≠ t.A ∨ y.B ≠ t.B)) } | Wrong — top-level ∨ makes the formula unsafe and admits tuples outside r.
d | { t ∣ (∃ x ∈ r (x.A = t.A ∧ x.B = t.B)) ∧ (∃ y ∈ s (y.A ≠ t.A ∨ y.B ≠ t.B)) } | Wrong — requiring only ONE unequal tuple in s keeps (α, 2) because (β, 3) ≠ (α, 2).
explain: Start from the ¬∃ form of r − s: { t | (∃ x ∈ r (x.A = t.A ∧ x.B = t.B)) ∧ ¬(∃ y ∈ s (y.A = t.A ∧ y.B = t.B)) }.
- Apply De Morgan's Law for quantifiers: ¬(∃ y (α ∧ β)) ≡ ∀ y (¬α ∨ ¬β).
- Thus ¬(∃ y ∈ s (y.A = t.A ∧ y.B = t.B)) ≡ ∀ y ∈ s (y.A ≠ t.A ∨ y.B ≠ t.B), matching option b.
- Checking r − s = {(α, 1), (β, 1)}: for (α, 1), (α, 2) differs on B and (β, 3) differs on A and B; both pass ∨.
- Option a wrongly drops (α, 1) because (α, 2) matches A, and drops (β, 1) because (β, 3) matches A, yielding ∅.
- Option d wrongly accepts (α, 2) because it differs from (β, 3) in s.
trap: In set difference under ∀, the inner connective is ALWAYS ∨, never ∧.
```

## 3. High-Yield Exam Traps, Safety & FOL Rewrites

```formula
Bounded ∀:   ∀ x ∈ r (P(x))  ≡  ∀ x (x ∈ r → P(x))  ≡  ∀ x (¬(x ∈ r) ∨ P(x))
Bounded ∃:   ∃ x ∈ r (P(x))  ≡  ∃ x (x ∈ r ∧ P(x))
Implication: P → Q  ≡  ¬P ∨ Q
```

1. **Output schema inference (Way-2):** Only attributes referenced on `t` belong to the output schema. Write `x.B = 10` (not `t.B = 10`) in `π_A(σ_{B=10}(r))` or `B` leaks into the output!
2. **Duplicate elimination:** TRC uses set semantics—`π_{A,C}(r)` on 4 rows with duplicate `(α, 1)` returns **3 tuples**. Attribute order in `{ t.A, t.C | t ∈ r }` is unordered (`π_{A,C}(r) = π_{C,A}(r)` by name).
3. **Independent quantifier scopes:** Reusing `x` inside separate quantified subformulas `(∃ x ∈ r (…)) ∧ (∃ x ∈ s (…))` is legal (independent placeholders), though distinct names (`x, y`) are clearer.
4. **No RA operators inside pure TRC:** `π, σ, ⋈, ×` are illegal in strict TRC; textbooks write `t ∈ π_A(R)` only as shorthand for `∃ z ∈ R (t.A = z.A)` (or Way-1 `t ∈ R`).
5. **Domain safety (`S = ∅` & max salary):** Unguarded `{ t | ∀ x ∈ S (t.sal ≥ x.sal) }` returns **all values ≥ max** (infinite/unsafe!)—add `∃ y ∈ S (t.sal = y.sal)` or use Way-1 `t ∈ S`. Likewise, unguarded division returns the full domain if `S = ∅`.

```quiz
q: On salary(employee, salary-amount) = {(e1, 10), (e2, 20), (e3, 20), (e5, 30), (e4, 30)}, what does the query { t.salary-amount | t ∈ salary ∧ ∀ x ∈ salary (t.salary-amount > x.salary-amount) } return?
a | {30} | Wrong — 30 > 30 is false when x binds to a tuple with salary 30.
b | {30, 30} | Wrong — TRC uses set semantics AND strict > fails against itself.
*c | ∅ (empty set) | Correct! Every candidate t ∈ salary fails t.sal > x.sal when x = t.
d | All numbers strictly greater than 30 | Wrong — that only happens if t ∈ salary is omitted (unsafe query).
explain: Because t ∈ salary binds t to existing rows in salary, t can only take salary values 10, 20, or 30.
- For t.sal = 30, universal quantifier ∀ x ∈ salary checks every row x in salary, including (e4, 30) and (e5, 30).
- Since 30 > 30 is FALSE, even the maximum fails strict >.
- Lower values (10, 20) fail even earlier against 30. Thus the result is ∅ (option c).
- Replacing > with ≥ yields {30} (option a); duplicate ties are removed by set semantics.
trap: Finding a maximum/minimum in TRC requires ≥ (or ≤), never strict > (or <), plus a membership guard (`t ∈ salary` or `∃ y ∈ salary`).
```

```quiz
q: For R(A, B) = {(1,a),(1,b),(1,c),(2,d),(2,a),(3,a),(3,b)} and S(B) = {(a),(b)}, what is the result of { t.A | t ∈ R ∧ ∀ x ∈ S ∃ y ∈ R (t[A] = y[A] ∧ y[B] = x[B]) }?
a | {(1)} | Wrong — 3 is also paired with both a and b in R.
b | {(1), (2), (3)} | Wrong — 2 is paired with {d, a}, missing b.
*c | {(1), (3)} | Correct! Both 1 ({a, b, c}) and 3 ({a, b}) contain all of S = {a, b}.
d | {(3)} | Wrong — extra value c paired with 1 does not disqualify 1 in division.
explain: This is the Way-1 (TRC-1) query for relational division R(A, B) ÷ S(B).
- A = 1 is paired with {a, b, c}. Since {a, b} ⊆ {a, b, c}, both x = a and x = b find matching rows (1, a) and (1, b) in R → included.
- A = 2 is paired with {d, a}. For x = b, no row (2, b) exists in R → excluded.
- A = 3 is paired with {a, b}. Both x = a and x = b find (3, a) and (3, b) in R → included.
- Duplicate outputs of t.A (e.g., three rows with A = 1) collapse under set semantics to {(1), (3)} (option c).
trap: Extra B-values (like (1, c)) never disqualify an A-value in division—R ÷ S checks superset (⊇), not exact equality (=).
```

```summary
Keep TRC-2 safe with explicit membership guards, pair `∀` with `→` and `∃` with `∧`, use `∨` inside `r − s`, and use `≥` (not `>`) for maximum queries.
```

## 4. Classic Sailors–Boats–Reserves Queries (`P.167–183`)

Schema: `Sailors(sid, sname, rating, age)`, `Boats(bid, bname, color)`, `Reserves(sid, bid, day)`.

| Query | Goal | Pure TRC Formula |
|---|---|---|
| `Q12` | Names & ages, rating > 7 | `{ P \| ∃ S ∈ Sailors (S.rating > 7 ∧ P.name = S.sname ∧ P.age = S.age) }` |
| `Q13` | Name, bid, day per reservation | `{ P \| ∃ R ∈ Reserves ∃ S ∈ Sailors (R.sid = S.sid ∧ P.bid = R.bid ∧ P.day = R.day ∧ P.sname = S.sname) }` |
| `Q1` | Names who reserved boat 103 | `{ P \| ∃ S ∈ Sailors ∃ R ∈ Reserves (R.sid = S.sid ∧ R.bid = 103 ∧ P.sname = S.sname) }` |
| `Q2` | Names who reserved a red boat | `{ P \| ∃ S ∈ Sailors ∃ R ∈ Reserves ∃ B ∈ Boats (R.sid = S.sid ∧ B.bid = R.bid ∧ B.color = 'red' ∧ P.sname = S.sname) }` |
| `Q7` | Names who reserved ≥ 2 boats | `{ P \| ∃ S ∈ Sailors ∃ R1 ∈ Reserves ∃ R2 ∈ Reserves (S.sid = R1.sid ∧ R1.sid = R2.sid ∧ R1.bid ≠ R2.bid ∧ P.sname = S.sname) }` |
| `Q9` | Names who reserved **all** boats | `{ P \| ∃ S ∈ Sailors ∀ B ∈ Boats (∃ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid ∧ P.sname = S.sname)) }` |
| `Q14` | Sailors who reserved **all red** boats | `{ S \| S ∈ Sailors ∧ ∀ B ∈ Boats (B.color = 'red' → (∃ R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid))) }` |

```aside
label: Three Sailors–Boats–Reserves traps.
tone: warn
- **`Q7` (at least 2 boats):** check **`R1.bid ≠ R2.bid`** (not just `R1.day ≠ R2.day`), or reserving the same boat twice passes!
- **`Q14` (all red boats):** inside `∀ B ∈ Boats`, use **`→`** (`B.color = 'red' → ...`) ≡ **`∨`** (`B.color ≠ 'red' ∨ ...`) — writing `∧` falsely requires *every* boat in `Boats` to be red!
- **`P.167` max salary shorthand:** `{ t \| ∀ p ∈ salary ⇒ p[salary-amount] ≤ t[salary-amount] }` omits the membership guard on `t`; add `∃ y ∈ salary (t.sal = y.sal)` (or `t ∈ salary`) for domain safety.
```
