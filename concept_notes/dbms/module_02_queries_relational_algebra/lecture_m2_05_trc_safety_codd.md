## 1. Core Concepts & Set vs Bag Semantics

- **Relational Algebra (RA)**: **Procedural** — specifies *what* and *how* (recipe/algorithm).
- **Tuple Relational Calculus (TRC)**: **Declarative / nonprocedural** — subset of first-order logic (`∀`, `∃`) specifying *what* only.
- **Query form**: `{ t | P(t) }`, where `t` is a tuple variable, `t[A]` (or `t.A`) reads [[Attribute]] `A`, and `t ∈ r` checks [[Tuple]] membership in [[Relation]] `r`.

```figure
id: dbms_arch
caption: Figure 1 — DBMS architecture showing where declarative query languages sit above relational storage.
```

| Model / Language | Every [[Relation]] Is A | Duplicates |
| --- | --- | --- |
| [[Relational Model]] / RA / TRC / DRC | **Set** of [[Tuple|tuples]] | Never allowed |
| Commercial SQL | **Bag (Multiset)** | Allowed unless `DISTINCT` / keys prevent |

```summary
TRC is declarative and strictly set-based: duplicates never exist in inputs, intermediates, or outputs.
```

## 2. Relational Algebra to TRC Map

| Operation | Schema | TRC Expression |
| --- | --- | --- |
| Select `σ_(B=17)(r)` | `R(A,B)` | `{ t | t ∈ r ∧ t[B] = 17 }` *(slide omits `t` on `B`)* |
| Project `Π_A(r)` | `R(A,B)` | `{ t | ∃p ∈ r (t[A] = p[A]) }` |
| Select + Project | `R(A,B)` | `{ t | ∃p ∈ r (t[A] = p[A] ∧ p[B] = 17) }` |
| Union `r ∪ s` | `R,S(A,B,C)` | `{ t | t ∈ r ∨ t ∈ s }` |
| Intersection `r ∩ s` | `R,S(A,B,C)` | `{ t | t ∈ r ∧ t ∈ s }` |
| Difference `r − s` | `R,S(A,B,C)` | `{ t | t ∈ r ∧ t ∉ s }` *(keep `t ∈ r`)* |
| [[Cartesian Product]] `r × s` | `R(A,B), S(C,D)` | `{ t | ∃p ∈ r ∃q ∈ s (t[A]=p[A] ∧ t[B]=p[B] ∧ t[C]=q[C] ∧ t[D]=q[D]) }` |
| [[Natural Join]] `r ⋈ s` | `R(A,B,C,D), S(B,D,E)` | `{ t | ∃p ∈ r ∃q ∈ s (t[A]=p[A] ∧ t[B]=p[B] ∧ t[C]=p[C] ∧ t[D]=p[D] ∧ t[E]=q[E] ∧ p[B]=q[B] ∧ p[D]=q[D]) }` |
| Division `r ÷ s` | `R(A₁..Aₘ,B₁..Bₙ), S(B₁..Bₙ)` | `{ t | t ∈ Π_(R−S)(r) ∧ ∀u ∈ s (tu ∈ r) }` |
| Rename `ρ` | Any | Handled via tuple variables & `t[New] = p[Old]` |

```aside
label: Watch out.
In pure TRC without borrowing `Π`, expand division as `{ t | (∃p ∈ r (t[A]=p[A])) ∧ ∀u ∈ s (∃q ∈ r (q[A]=t[A] ∧ q[B]=u[B])) }`. Note slide typo `R − s` instead of `R − S`.
```

```summary
Every basic RA operator `{σ, Π, ×, ∪, ρ, −}` and derived operator `{∩, ⋈, ÷}` maps to a safe TRC query.
```

## 3. Quantifiers, Free/Bound Variables & Writing Styles

```formula
∀x ∈ P (f(x))  ≡  ∀x ( x ∈ P  ⇒  f(x) )      [pair ∀ with ⇒]
∃x ∈ P (f(x))  ≡  ∃x ( (x ∈ P) ∧ f(x) )      [pair ∃ with ∧]
```

- **Free vs Bound**: Output variable(s) left of `|` stay **FREE**; all other variables must be **BOUND** (`∃`/`∀`).
- **TRC-1 (`Relation/Logic → Result`)**: `{ t | t ∈ R ∧ t.A = 10 }` or `{ t.sname | t ∈ Sailors ∧ ... }`.
- **TRC-2 (`Result → Logic`)**: Single free `t` — `{ t | ∃x ∈ R (t = x ∧ x.A = 10) }`, where `t = x` matches every corresponding [[Attribute]]. Differences appear on projections and multi-table joins.

```aside
label: Watch out.
tone: warn
Never write `{ t | ∀p ∈ salary ⇒ p.a ≤ t.a }`: missing `t ∈ salary ∧` lets arbitrary values above max leak in (unsafe), and `∈` cannot be mixed with `⇒` in a quantifier header.
```

```summary
Pair `∀` with `⇒`, `∃` with `∧`, keep only output variables free, and always bind `t` in max/min queries.
```

## 4. Sailors–Boats–Reserves & Max/Min Patterns

Schemas: `Sailors(sid, sname, rating, age)`, `Boats(bid, bname, color)`, `Reserves(sid, bid, day)`, `salary(employee, salary-amount)`.

```figure
id: keys_hierarchy
caption: Figure 2 — Candidate keys (`sid`, `bid`) uniquely identify entities across join and division TRC queries.
```

| Query Goal | Tables | Safe Canonical TRC |
| --- | --- | --- |
| Max salary (value) | `salary` | `{ t | ∃x ∈ salary (t.a=x.a ∧ ∀p ∈ salary (p.a ≤ x.a)) }` |
| Min salary (tuple) | `salary` (`S`) | `{ t | t ∈ S ∧ ∀x (x ∈ S ⇒ t.a ≤ x.a) }` |
| Rating > 7 (`name, age`) | `Sailors` | `{ P | ∃S ∈ Sailors (S.rating>7 ∧ P.name=S.sname ∧ P.age=S.age) }` |
| `sid` reserved 103 | `Reserves` | `{ t | ∃x ∈ Reserves (t.sid=x.sid ∧ x.bid=103) }` |
| `sname` reserved 103 | `S, R` | `{ P | ∃S ∈ Sailors ∃R ∈ Reserves (R.sid=S.sid ∧ R.bid=103 ∧ P.sname=S.sname) }` |
| `sid` reserved red boat | `R, B` | `{ t | ∃x ∈ Reserves ∃y ∈ Boats (t.sid=x.sid ∧ x.bid=y.bid ∧ y.color='red') }` |
| `sname` reserved red boat | `S, R, B` | `{ P | ∃S ∈ Sailors ∃R ∈ Reserves ∃B ∈ Boats (R.sid=S.sid ∧ B.bid=R.bid ∧ B.color='red' ∧ P.sname=S.sname) }` |
| `sname` ≥ 2 boats | `S, R × 2` | `{ P | ∃S ∈ Sailors ∃R1,R2 ∈ Reserves (S.sid=R1.sid ∧ R1.sid=R2.sid ∧ R1.bid≠R2.bid ∧ P.sname=S.sname) }` |
| `sname` all boats | `S, R, B` | `{ P | ∃S ∈ Sailors (P.sname=S.sname ∧ ∀B ∈ Boats (∃R ∈ Reserves (S.sid=R.sid ∧ R.bid=B.bid))) }` |
| Sailors all red boats | `S, R, B` | `{ S | S ∈ Sailors ∧ ∀B ∈ Boats (B.color≠'red' ∨ ∃R ∈ Reserves (S.sid=R.sid ∧ R.bid=B.bid)) }` |

```aside
label: Watch out.
Three top traps: (1) ≥ 2 boats needs `R1.bid ≠ R2.bid`. (2) All red boats uses `⇒` (or `≠'red' ∨ ...`), never `∧`. (3) Keep `P.sname = S.sname` outside `∀B ∈ Boats` to stay safe when `Boats = ∅`.
```

```summary
Use minimal tables, self-joins with `bid ≠ bid` for "at least two", and `∀` with `⇒` for filtered "all" queries.
```

## 5. Safety & Expressive Power

- **Safe query**: Finite result drawing only from the active database domain (plus query literals). *(Slide 117 typo: accidentally retains `NOT` inside the Safe definition.)*
- **Unsafe query**: Outputs values outside the database instance (domain-dependent), e.g. `{ t | t ∉ S }`, `{ t | ¬(t ∈ S) }`, `{ S | ¬(S ∈ Sailors) }`, `{ s.rollNo | ¬student(s) }`, `{ t | NOT(EMPLOYEE(t)) }`.
- **Key nuance**: Infinite ⇒ definitely unsafe, but unsafe ⇏ infinite (under finite [[Domain Constraint|domain constraints]], `{ t | t ∉ R }` is finite yet still domain-dependent/unsafe). Recombining active-domain values like `(s1, b)` from `Student = {(s1,a),(s2,a),(s3,b)}` is safe.

```formula
Safe DRC  ≡  Safe TRC  ≡  Relational Algebra  (Codd's Theorem)
Relational Algebra  <  All TRC Queries        ({ t | t ∉ S } ∉ RA)
```

*(Exam focus: RA = most important, Safe TRC = important, DRC = not required for GATE.)*

```summary
Safe DRC, Safe TRC, and RA share exact expressive power; unrestricted TRC is strictly larger due to unsafe queries.
```

## 6. Rapid Exam Checkpoints

```quiz
q: Which TRC expression safely finds the maximum salary-amount tuple from salary(employee, salary-amount)?
a | { t ∣ ∀p ∈ salary ⇒ p[salary-amount] ≤ t[salary-amount] } | Missing t ∈ salary (unsafe) and invalid ∀…∈…⇒ syntax.
*b | { t ∣ t ∈ salary ∧ ∀p ∈ salary (p[salary-amount] ≤ t[salary-amount]) } | Correct! Bounds t to salary with valid bounded ∀ syntax.
c | { t ∣ t ∈ salary ∧ ∀p (p ∈ salary ∧ p[salary-amount] ≤ t[salary-amount]) } | Pairs ∀ with ∧, failing whenever non-salary tuples exist.
d | { t ∣ ∃p ∈ salary (p[salary-amount] ≤ t[salary-amount]) } | Unbound t; ∃ only checks ≥ at least one row.
explain: Bind `t ∈ salary` so numbers above the max cannot enter, and verify `p[salary-amount] ≤ t[salary-amount]` for every `p ∈ salary`.
- Option a repeats the slide bug (unsafe + malformed header).
- Option c pairs `∀` with `∧` instead of `⇒`.
- Option d leaves `t` unbound and swaps `∀` for `∃`.
trap: Even on finite integer domains, omitting `t ∈ salary` returns values larger than the actual max.
```

```quiz
q: Assuming every attribute has a finite domain, which statement about { t | t ∉ R } is true?
a | Safe because its output is finite | Domain dependence still makes it unsafe.
*b | Unsafe because it yields values outside R | Correct! Unsafe does not always mean infinite.
c | Equivalent to R − R in RA | R − R is empty, not the complement.
d | Strictly weaker than RA | Basic RA cannot express complement queries.
explain: With finite attribute domains, `{ t | t ∉ R }` yields a finite complement set outside `R`—not infinite, yet domain-dependent and outside RA's expressive power.
trap: Never equate "unsafe" strictly with "infinite" when domains are finite.
```

```summary
Verify safety, quantifier scope, and `bid ≠ bid` before selecting any GATE TRC option.
```
