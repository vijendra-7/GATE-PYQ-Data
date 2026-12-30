### Q1 · Select Operation σ_(B=17)(r) in TRC
```quiz
q: Given schema R = (A, B) with relation instance r, which TRC query is equivalent to σ_(B=17)(r)?
a | { t ∣ t ∈ r ∧ B = 17 } | Unqualified B lacks a tuple variable reference (slide notation slip).
*b | { t ∣ t ∈ r ∧ t[B] = 17 } | Correct! Selects every full tuple t in r whose B attribute equals 17.
c | { t ∣ ∃p ∈ r (t[A] = p[A] ∧ p[B] = 17) } | That projects only attribute A rather than keeping the full tuple (A, B).
d | { t ∣ t ∈ r ∨ t[B] = 17 } | Uses OR instead of AND, letting unbounded tuples with B = 17 leak in (unsafe).
explain: Selection keeps whole [[Tuple|tuples]] from r that satisfy the filter predicate.
- Bind t directly to r with t ∈ r so t carries the full schema (A, B).
- Conjoin (∧) the qualified attribute test t[B] = 17.
- Option a repeats the lecture slide's typo (omitting t on B).
- Option c corresponds to Π_A(σ_(B=17)(r)), dropping attribute B.
- Option d uses ∨, allowing tuples outside r whenever B = 17 (unsafe).
trap: Always qualify attribute names with their tuple variable (t[B] or t.B), and never replace ∧ with ∨ in selection.
```

### Q2 · Q11 — Sailors with Rating Above 7 (Instance S3)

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

```quiz
q: On instance S3 of Sailors above, which set of sid values is returned by { S | S ∈ Sailors ∧ S.rating > 7 }?
a | { 22, 31, 32, 58, 64, 71, 74 } | Incorrectly includes rating = 7 (strict inequality is > 7).
*b | { 31, 32, 58, 71, 74 } | Correct! Exactly 5 tuples satisfy rating > 7.
c | { 31, 32, 58, 71 } | Misses sid = 74 (Horatio, rating = 9).
d | { 22, 29, 64, 85, 95 } | These are the 5 tuples that fail S.rating > 7 (rating ≤ 7).
explain: Instantiate S successively with each of the 10 [[Tuple|tuples]] in S3 and test S.rating > 7.
- 22 (Dustin, rating 7): 7 > 7 is false.
- 29 (Brutus, rating 1): false.
- 31 (Lubber, rating 8): true.
- 32 (Andy, rating 8): true.
- 58 (Rusty, rating 10): true.
- 64 (Horatio, rating 7): 7 > 7 is false.
- 71 (Zorba, rating 10): true.
- 74 (Horatio, rating 9): true.
- 85 (Art, rating 3): false.
- 95 (Bob, rating 3): false.
- Result contains 5 tuples: sid 31, 32, 58, 71, and 74 (matching option b; option a includes boundary value 7, option c drops 74, option d is the complement).
trap: Watch strict vs non-strict inequalities (> 7 excludes rating = 7, dropping both Dustin and the first Horatio).
```

### Q3 · Project Operation Π_A(r) in TRC
```quiz
q: Given schema R = (A, B) with instance r, which TRC query computes Π_A(r)?
a | { t ∣ t ∈ r ∧ t[A] = t[A] } | Returns full (A, B) tuples rather than projecting A alone.
b | { t ∣ ∀p ∈ r (t[A] = p[A]) } | Requires t[A] to equal every row's A value simultaneously.
*c | { t ∣ ∃p ∈ r (t[A] = p[A]) } | Correct! t has degree 1 with attribute A matching some tuple p in r.
d | { t ∣ ∃p ∈ r (t = p) } | t = p copies all attributes (A, B), returning r unchanged.
explain: Projection shrinks the output [[Degree]] to only the mentioned [[Attribute|attributes]] and removes duplicate values automatically under set semantics.
- Introduce a bound variable p ∈ r and equate only t[A] = p[A].
- Because t does not appear in t ∈ r and only t[A] is referenced, t has schema (A).
- Option a and option d preserve both A and B.
- Option b wrongly uses ∀, returning empty whenever r has two distinct A values.
trap: In TRC-2 projection, never write t ∈ r alongside t[A] = p[A] — that forces t to keep the full original schema.
```

### Q4 · Combined Select and Project Π_A(σ_(B=17)(r))
```quiz
q: Given schema R = (A, B) with instance r, which TRC query represents Π_A(σ_(B=17)(r))?
*a | { t ∣ ∃p ∈ r (t[A] = p[A] ∧ p[B] = 17) } | Correct! Filters on p[B] = 17 and copies only A into t.
b | { t ∣ ∃p ∈ r (t[A] = p[A] ∧ t[B] = 17) } | Mentions t[B], expanding t's schema back to (A, B).
c | { t ∣ t ∈ r ∧ t[B] = 17 } | Computes σ_(B=17)(r) without projecting out B.
d | { t ∣ ∀p ∈ r (t[A] = p[A] ∧ p[B] = 17) } | Demands every tuple in r satisfy B = 17 and share A.
explain: When combining selection and projection in TRC, test the filter condition on the bound source variable p, never on the output variable t.
- Step 1: ∃p ∈ r binds p to a row of r.
- Step 2: p[B] = 17 enforces the selection condition on p.
- Step 3: t[A] = p[A] defines the single output column A on t.
- Option b references t[B], changing the result schema to (A, B) and even leaving t[B] unconstrained against p[B].
- Option c keeps full rows; option d misuses ∀.
trap: Writing t[B] = 17 instead of p[B] = 17 accidentally puts B back into the output schema!
```

### Q5 · Union Operation r ∪ s in TRC
```quiz
q: For union-compatible schemas R = (A, B, C) and S = (A, B, C), which TRC query computes r ∪ s?
a | { t ∣ t ∈ r ∧ t ∈ s } | Computes intersection (r ∩ s), not union.
*b | { t ∣ t ∈ r ∨ t ∈ s } | Correct! Keeps every tuple belonging to r, s, or both.
c | { t ∣ t ∈ r ∧ t ∉ s } | Computes set difference (r − s).
d | { t ∣ t ∈ r ∨ t ∉ s } | Includes tuples outside both r and s (unsafe).
explain: Union matches logical disjunction (∨) over two union-compatible [[Relation|relations]] having the same [[Degree]] and compatible [[Domain|domains]].
- Option b returns the set of tuples present in r or in s (duplicates eliminated automatically).
- Option a is intersection (r ∩ s).
- Option c is set difference (r − s).
- Option d contains an unguarded negation t ∉ s, making it unsafe.
trap: Unlike SQL UNION ALL, TRC union automatically removes duplicates because every relation is a set.
```

### Q6 · Intersection Operation r ∩ s in TRC
```quiz
q: For union-compatible schemas R = (A, B, C) and S = (A, B, C), which TRC query computes r ∩ s?
a | { t ∣ t ∈ r ∨ t ∈ s } | Computes union (r ∪ s).
b | { t ∣ t ∈ r ∧ t ∉ s } | Computes set difference (r − s).
*c | { t ∣ t ∈ r ∧ t ∈ s } | Correct! Retains tuples present in both r and s simultaneously.
d | { t ∣ ∃p ∈ r ∃q ∈ s (t[A] = p[A] ∧ t[B] = q[B]) } | Mixes columns from different rows and drops C.
explain: Intersection maps directly to logical conjunction (∧).
- t must belong to both r and s, so t ∈ r ∧ t ∈ s produces exact common [[Tuple|tuples]].
- Option a is union; option b is set difference; option d neither preserves C nor requires matching full rows.
trap: Intersection requires both schemas to be union-compatible (same degree and compatible attribute domains).
```

### Q7 · Set Difference r − s in TRC
```quiz
q: For union-compatible schemas R = (A, B, C) and S = (A, B, C), which TRC query safely computes r − s?
a | { t ∣ t ∉ s } | Unsafe! Omits t ∈ r, returning universe tuples not in s.
b | { t ∣ t ∈ s ∧ t ∉ r } | Computes s − r (reversed operands).
*c | { t ∣ t ∈ r ∧ t ∉ s } | Correct! Anchors t to r and removes any tuple found in s.
d | { t ∣ t ∈ r ∨ t ∉ s } | Unsafe! Disjunction with t ∉ s emits values outside r and s.
explain: Set difference keeps rows in r that do not appear in s, written equivalently as { t | t ∈ r ∧ t ∉ s } or { t | t ∈ r ∧ ¬(t ∈ s) }.
- Anchoring with t ∈ r guarantees every output tuple comes from r, keeping the query safe.
- Option a and option d are unsafe unrestricted negations.
- Option b reverses the subtraction to s − r.
trap: Set difference is NOT commutative, and dropping t ∈ r turns a safe difference into an unsafe complement query.
```

### Q8 · Cartesian Product r × s in TRC
```quiz
q: Given disjoint schemas R = (A, B) and S = (C, D), which TRC query computes r × s?
a | { t ∣ t ∈ r ∧ t ∈ s } | Invalid/empty semantics because r and s do not share the same schema.
*b | { t ∣ ∃p ∈ r ∃q ∈ s (t[A] = p[A] ∧ t[B] = p[B] ∧ t[C] = q[C] ∧ t[D] = q[D]) } | Correct! Concatenates every pair (p, q) into a 4-attribute tuple t.
c | { t ∣ ∃p ∈ r ∨ ∃q ∈ s (t[A] = p[A] ∧ t[C] = q[C]) } | Uses ∨ and omits B, D, leaving attributes unconstrained (unsafe).
d | { t ∣ ∀p ∈ r ∀q ∈ s (t[A] = p[A] ∧ t[C] = q[C]) } | Forces a single tuple t to match every row simultaneously.
explain: A [[Cartesian Product]] pairs every tuple p ∈ r with every tuple q ∈ s without filtering.
- Schema of t is (A, B, C, D), with [[Degree]] 2 + 2 = 4 and [[Cardinality]] |r| × |s|.
- All four attributes are explicitly assigned via ∧.
- Option a assumes union compatibility; option c omits B, D and is unsafe; option d misuses ∀.
trap: Never confuse r × s (∃p ∈ r ∃q ∈ s concatenation) with r ∩ s (t ∈ r ∧ t ∈ s on identical schemas).
```

### Q9 · Division r ÷ s in TRC (Slide Q7)
```quiz
q: Given R = (A₁, …, Aₘ, B₁, …, Bₙ) and S = (B₁, …, Bₙ), which expression correctly defines r ÷ s in TRC?
a | { t ∣ t ∈ Π_(R−S)(r) ∧ ∃u ∈ s (tu ∈ r) } | Uses ∃ instead of ∀ (finds tuples matching at least one row of s).
*b | { t ∣ t ∈ Π_(R−S)(r) ∧ ∀u ∈ s (tu ∈ r) } | Correct! Every concatenation tu with u ∈ s must appear in r.
c | { t ∣ ∀u ∈ s (tu ∈ r) } | Missing the domain guard t ∈ Π_(R−S)(r), so unsafe if s = ∅.
d | { t ∣ t ∈ Π_S(r) ∧ ∀u ∈ s (tu ∈ r) } | Projects onto S instead of R − S, producing the wrong output schema.
explain: Division is designed for "for all" queries over schema R − S = (A₁, …, Aₘ).
- Slide shorthand: r ÷ s = { t | t ∈ Π_(R−S)(r) ∧ ∀u ∈ s (tu ∈ r) }, where tu concatenates t (over R − S) and u (over S).
- Pure TRC equivalent (removing RA symbol Π): { t | (∃p ∈ r (t[A₁,…,Aₘ] = p[A₁,…,Aₘ])) ∧ ∀u ∈ s (∃q ∈ r (q[A₁,…,Aₘ] = t[A₁,…,Aₘ] ∧ q[B₁,…,Bₙ] = u[B₁,…,Bₙ])) }.
- Option a matches "at least one" rather than "all".
- Option c fails when s is empty (∀u ∈ ∅ is vacuously true, making t unbounded).
- Option d projects the wrong column set.
trap: Slide notation slip prints lowercase s in R − s instead of schema S; keep uppercase R − S, and keep the guard t ∈ Π_(R−S)(r) for safety when s is empty.
```

### Q10 · Natural Join r ⋈ s in TRC (Slide Q8)
```quiz
q: Given R = (A, B, C, D) and S = (B, D, E), which TRC query computes the natural join r ⋈ s?
a | { t ∣ ∃p ∈ r ∃q ∈ s (t[A]=p[A] ∧ t[B]=p[B] ∧ t[C]=p[C] ∧ t[D]=p[D] ∧ t[E]=q[E] ∧ p[B]=q[B]) } | Misses the second common attribute condition p[D] = q[D].
*b | { t ∣ ∃p ∈ r ∃q ∈ s (t[A]=p[A] ∧ t[B]=p[B] ∧ t[C]=p[C] ∧ t[D]=p[D] ∧ t[E]=q[E] ∧ p[B]=q[B] ∧ p[D]=q[D]) } | Correct! Equates both common attributes B and D and outputs degree 5.
c | { t ∣ ∃p ∈ r ∃q ∈ s (t[A]=p[A] ∧ t[B]=p[B] ∧ t[C]=p[C] ∧ t[D]=p[D] ∧ t[E]=q[E]) } | Omits both join predicates (acts like a deduplicated cross product).
d | { t ∣ t ∈ r ∧ t ∈ s } | Valid only when R and S have identical schemas (intersection).
explain: [[Natural Join]] matches rows on ALL common [[Attribute|attributes]] — here both B and D — and retains each common column only once.
- Equivalent RA: Π_(r.A, r.B, r.C, r.D, s.E)(σ_(r.B = s.B ∧ r.D = s.D)(r × s)).
- Result schema is (A, B, C, D, E) with [[Degree]] 5.
- Option a forgets p[D] = q[D]; option c forgets both join tests; option d computes intersection.
trap: Slide layout ends the formula with a stray square bracket ] instead of }. Always verify every common attribute is equated and close TRC sets with }.
```

### Q11 · Maximum Salary-Amount (Universal Quantifier & Slide Bug)
```quiz
q: Given salary = (employee, salary-amount), which TRC query SAFELY finds the tuple(s) with the maximum salary-amount?
a | { t ∣ ∀p ∈ salary ⇒ p[salary-amount] ≤ t[salary-amount] } | Slide bug: omits t ∈ salary (unsafe!) and mixes ∈ with ⇒.
*b | { t ∣ t ∈ salary ∧ ∀p ∈ salary (p[salary-amount] ≤ t[salary-amount]) } | Correct! Bounds t to salary and tests p ≤ t for all rows p.
c | { t ∣ t ∈ salary ∧ ∀p (p ∈ salary ∧ p[salary-amount] ≤ t[salary-amount]) } | Pairs ∀ with ∧, failing whenever any non-salary tuple exists.
d | { t ∣ t ∈ salary ∧ ∃p ∈ salary (p[salary-amount] ≤ t[salary-amount]) } | Uses ∃ instead of ∀, returning every employee in salary.
explain: The slide prints option a, which contains two bugs.
- Bug 1 (Safety): Without t ∈ salary ∧, if max salary is 50,000 then 50,001, 50,002, … all satisfy p[salary-amount] ≤ t[salary-amount], producing infinite tuples (unsafe).
- Bug 2 (Syntax): Bounded quantifier syntax is ∀p ∈ salary ( ... ), or unfolded ∀p (p ∈ salary ⇒ ... ) — never ∀p ∈ salary ⇒ ...
- Option c wrongly pairs ∀ with ∧; option d only compares against one row via ∃ (every row satisfies t ≤ t).
- If only the salary-amount column is desired in TRC-2: { t | ∃x ∈ salary (t[salary-amount] = x[salary-amount] ∧ ∀p ∈ salary (p[salary-amount] ≤ x[salary-amount])) }.
trap: Always bind the output variable t to the relation in max/min queries so values outside the table cannot leak into the result.
```

### Q12 · Minimum Salary-Amount (Counterexample t.a = 30)
```quiz
q: Suppose S = salary(employee, salary-amount) with shorthand a = salary-amount contains salaries { 50, 60, 70 }. Why is { t | ∀x ∈ S (t.a ≤ x.a) } WRONG?
a | It returns only the maximum salary (70) instead of 50 | Reversed comparison would return 70; here ≤ points the right way.
b | It returns an empty set because no salary is ≤ all others | 50 satisfies 50 ≤ 50, 50 ≤ 60, and 50 ≤ 70.
*c | It is unsafe because values not in S (like t.a = 30) satisfy 30 ≤ x.a for all x ∈ S | Correct! Any number ≤ 50 leaks into the result.
d | It rejects ties when two employees share salary 50 | ≤ allows equality, so ties would still pass.
explain: Testing the instructor's board counterexample t.a = 30 against S = { 50, 60, 70 }:
- 30 ≤ 50 (true), 30 ≤ 60 (true), 30 ≤ 70 (true) — yet 30 is NOT in S!
- Every value ≤ 50 (30, 29, 0, −100, …) satisfies the predicate, making the query unsafe.
- Correct TRC-1 (whole tuple): { t | t ∈ S ∧ ∀x (x ∈ S ⇒ t.a ≤ x.a) }.
- Correct TRC-2 (only attribute a): { t | ∃y ∈ S (t.a = y.a ∧ ∀x (x ∈ S ⇒ y.a ≤ x.a)) }.
trap: Even when the inequality sign (≤) looks right, omitting membership binding on t lets arbitrarily smaller non-table numbers pass.
```

### Q13 · Q12 — Names and Ages of Sailors with Rating Above 7
```quiz
q: Given Sailors(sid, sname, rating, age), which TRC query finds the names and ages of sailors with a rating above 7?
*a | { P ∣ ∃S ∈ Sailors (S.rating > 7 ∧ P.name = S.sname ∧ P.age = S.age) } | Correct! P implicitly has two fields (name, age) from rating > 7 rows.
b | { P ∣ P ∈ Sailors ∧ P.rating > 7 } | Returns all 4 attributes (sid, sname, rating, age), not just name and age.
c | { P ∣ ∀S ∈ Sailors (S.rating > 7 ∧ P.name = S.sname ∧ P.age = S.age) } | Requires every sailor to have rating > 7 and share one name/age.
d | { P ∣ ∃S ∈ Sailors (S.rating ≥ 7 ∧ P.name = S.sname ∧ P.age = S.age) } | Uses ≥ 7 instead of strict > 7 (wrongly includes Dustin and Horatio with rating 7).
explain: Textbook Q12 illustrates implicit schema inference for free variable P.
- Because P does not appear in P ∈ Sailors and only P.name and P.age are mentioned, the result relation has schema (name, age).
- On instance S3 (with B1, R2), the 5 output tuples are: (Lubber, 55.5), (Andy, 25.5), (Rusty, 35.0), (Zorba, 16.0), and (Horatio, 35.0) — the Horatio from sid = 74 (rating 9), not sid = 64 (rating 7).
- Option b keeps all 4 columns; option c misuses ∀; option d includes rating 7.
trap: Remember that the output schema can even rename fields on the fly (here sname → name) without needing a separate ρ operator.
```

### Q14 · Sailor ID, Boat ID, and Reservation Date (Minimal Tables)
```quiz
q: Given Sailors(sid, sname, rating, age), Boats(bid, bname, color), and Reserves(sid, bid, day), what is the minimal set of tables needed to find the sailor ID, boat ID, and reservation date for each reservation?
*a | Reserves only | Correct! sid, bid, and day all exist directly in Reserves.
b | Sailors and Reserves | Unnecessary join — sid is already present in Reserves.
c | Boats and Reserves | Unnecessary join — bid is already present in Reserves.
d | All three tables (Sailors, Boats, Reserves) | Neither sname/rating/age nor bname/color is requested.
explain: Always inspect which [[Attribute|attributes]] are needed in the output and filter condition before adding tables.
- Requested output: (sid, bid, day).
- All three attributes reside in Reserves(sid, bid, day).
- Therefore { t | t ∈ Reserves } gives the exact answer with no extra quantifiers or joins needed.
trap: Do not join Sailors automatically just because the English prompt says "sailor ID".
```

### Q15 · Q13 — Sailor Name, Boat ID, and Reservation Date
```quiz
q: Given Sailors(sid, sname, rating, age) and Reserves(sid, bid, day), which TRC query finds the sailor name, boat id, and reservation date for each reservation?
a | { t ∣ ∃R ∈ Reserves (t.sname = R.sid ∧ t.bid = R.bid ∧ t.day = R.day) } | Equates sname with sid instead of joining Sailors.
*b | { P ∣ ∃R ∈ Reserves ∃S ∈ Sailors (R.sid = S.sid ∧ P.bid = R.bid ∧ P.day = R.day ∧ P.sname = S.sname) } | Correct! Joins Reserves and Sailors on sid and emits (sname, bid, day).
c | { t₁.sname, t₂.bid, t₂.day ∣ t₁ ∈ Sailors ∧ t₂ ∈ Reserves } | Missing join condition t₁.sid = t₂.sid (produces a Cartesian product).
d | { P ∣ ∃R ∈ Reserves ∀S ∈ Sailors (R.sid = S.sid ∧ P.bid = R.bid ∧ P.day = R.day ∧ P.sname = S.sname) } | Misuses ∀S, demanding the reservation match every sailor in Sailors.
explain: Unlike Q14 (which asked for sid), asking for sname requires joining Reserves with Sailors on sid.
- TRC-1 equivalent: { t₁.sname, t₂.bid, t₂.day | t₁ ∈ Sailors ∧ t₂ ∈ Reserves ∧ t₁.sid = t₂.sid } (both t₁ and t₂ stay free).
- TRC-2 equivalent: { t | ∃x ∈ Sailors ∃y ∈ Reserves (t.sname = x.sname ∧ x.sid = y.sid ∧ t.bid = y.bid ∧ t.day = y.day) }.
- Board trace: Sailors (s1, a) + Reserves (s1, b1, 20) → (a, b1, 20).
- Option b matches textbook Q13 (note slide Q13 omits the opening ( before R.sid = S.sid).
trap: TRC-2 mental prompt from the lecture: ask "why / from where is each tuple in the final result coming?"
```

### Q16 · Set vs Bag Semantics (Relational Calculus vs SQL)
```quiz
q: In E. Codd's Relational Model, Relational Algebra, and Tuple Relational Calculus, how are duplicate tuples handled compared to commercial SQL?
a | Both TRC and SQL store sets with zero duplicates | Commercial SQL operates on bags (multisets), allowing duplicates.
b | Both TRC and SQL store bags allowing duplicates | Only SQL allows bags; RA and TRC strictly use sets.
*c | RA and TRC treat every relation (input, intermediate, output) as a set; SQL treats relations as bags (multisets) | Correct! Exact distinction emphasized on the lecture notes.
d | RA eliminates duplicates, while TRC keeps duplicates | Both RA and TRC are strictly set-based.
explain: Understanding set vs bag semantics prevents row-count errors when projecting non-key columns.
- In E. Codd's [[Relational Model]], RA, and Relational Calculus (TRC/DRC), every input, intermediate, temporary, and output [[Relation]] is a **set** — duplicate rows never exist.
- In commercial SQL, relations behave as **bags (multisets)** unless DISTINCT or key constraints remove duplicates.
trap: If two different sailors both have sname = 'Horatio', a TRC projection onto sname returns 'Horatio' once, not twice.
```

### Q17 · sid of Sailors Who Reserved Boat 103
```quiz
q: Which TRC-2 expression uses the minimal number of tables to find the sid of sailors who have reserved boat 103?
a | { t ∣ ∃x ∈ Sailors ∃y ∈ Reserves (t.sid = x.sid ∧ x.sid = y.sid ∧ y.bid = 103) } | Valid under FK integrity, yet joins Sailors unnecessarily.
*b | { t ∣ ∃x ∈ Reserves (t.sid = x.sid ∧ x.bid = 103) } | Correct! Uses only Reserves since sid and bid both live there.
c | { t ∣ t ∈ Reserves ∧ t.bid = 103 } | Returns full (sid, bid, day) tuples rather than only sid.
d | { t.sid ∣ ∃t ∈ Reserves (t.bid = 103) } | Invalid: output variable t must be free, never bound by ∃.
explain: Assuming [[Referential Integrity]] (every Reserves.sid exists in Sailors), only Reserves is required.
- TRC-1 form: { t.sid | t ∈ Reserves ∧ t.bid = 103 }.
- TRC-2 form: { t | ∃x ∈ Reserves (t.sid = x.sid ∧ x.bid = 103) } (option b).
- Option a adds an unnecessary join; option c outputs all 3 columns; option d binds the output variable t.
trap: Never quantify (∃/∀) a variable that appears to the left of |.
```

### Q18 · Q1 — Names of Sailors Who Reserved Boat 103
```quiz
q: Which TRC query correctly finds the names (sname) of sailors who have reserved boat 103?
a | { t.sname ∣ t ∈ Sailors ∧ x ∈ Reserves ∧ x.sid = t.sid ∧ x.bid = 103 } | Variable x is left unbound (missing ∃x).
b | { t ∣ ∃x ∈ Reserves (t.sname = x.sname ∧ x.bid = 103) } | Reserves does not contain an sname attribute.
*c | { P ∣ ∃S ∈ Sailors ∃R ∈ Reserves (R.sid = S.sid ∧ R.bid = 103 ∧ P.sname = S.sname) } | Correct! Properly binds S and R, joins on sid, and outputs P.sname.
d | { P ∣ ∃S ∈ Sailors ∀R ∈ Reserves (R.sid = S.sid ∧ R.bid = 103 ∧ P.sname = S.sname) } | Requires EVERY reservation in the table to belong to S for boat 103.
explain: Outputting sname requires joining Sailors and Reserves on sid.
- TRC-1: { t.sname | t ∈ Sailors ∧ ∃x ∈ Reserves (x.sid = t.sid ∧ x.bid = 103) }.
- TRC-2: { t | ∃x ∈ Sailors ∃y ∈ Reserves (t.sname = x.sname ∧ x.sid = y.sid ∧ y.bid = 103) }.
- Option c matches textbook Q1.
- Option a leaves x free even though it is not an output variable; option b misreferences x.sname; option d misuses ∀.
trap: In TRC-2, check that every variable except the single output variable t is bound by ∃ or ∀.
```

### Q19 · sid of Sailors Who Reserved a Red Boat
```quiz
q: Which TRC-1 query minimally finds the sid of sailors who have reserved a red boat?
*a | { t.sid ∣ t ∈ Reserves ∧ ∃x ∈ Boats (t.bid = x.bid ∧ x.color = 'red') } | Correct! Uses only Reserves and Boats (Sailors skipped).
b | { t.sid ∣ t ∈ Boats ∧ t.color = 'red' } | Boats has no sid attribute.
c | { t.sid ∣ t ∈ Reserves ∧ ∀x ∈ Boats (t.bid = x.bid ∧ x.color = 'red') } | Demands t.bid match every boat and every boat be red.
d | { t ∣ t ∈ Reserves ∧ ∃x ∈ Boats (t.bid = x.bid ∧ x.color = 'red') } | Outputs full (sid, bid, day) tuples instead of only sid.
explain: Finding sid with a color filter requires Reserves (sid, bid) and Boats (bid, color) — Sailors is not needed (assuming [[Referential Integrity]]).
- TRC-1: { t.sid | t ∈ Reserves ∧ ∃x ∈ Boats (t.bid = x.bid ∧ x.color = 'red') }.
- TRC-2 equivalent: { t | ∃x ∈ Reserves ∃y ∈ Boats (t.sid = x.sid ∧ x.bid = y.bid ∧ y.color = 'red') }.
- Option b references nonexistent Boats.sid; option c misuses ∀; option d outputs full Reserves rows.
trap: Always check whether the query asks for sid (2 tables here) or sname (all 3 tables).
```

### Q20 · Q2 — Names of Sailors Who Reserved a Red Boat
```quiz
q: Which pair of textbook Q2 expressions correctly finds the names of sailors who have reserved a red boat?
a | { P ∣ ∃S ∈ Sailors ∃R ∈ Reserves (R.sid = S.sid ∧ P.sname = S.sname ∧ ∃B ∈ Boats (B.color = 'red')) } | Missing join condition B.bid = R.bid — passes whenever ANY red boat exists in Boats.
*b | Nested: { P ∣ ∃S ∈ Sailors ∃R ∈ Reserves (R.sid = S.sid ∧ P.sname = S.sname ∧ ∃B ∈ Boats (B.bid = R.bid ∧ B.color = 'red')) } and Flat: { P ∣ ∃S ∈ Sailors ∃R ∈ Reserves ∃B ∈ Boats (R.sid = S.sid ∧ B.bid = R.bid ∧ B.color = 'red' ∧ P.sname = S.sname) } | Correct! Both are logically equivalent 3-table joins.
c | { P ∣ ∃S ∈ Sailors ∃R ∈ Reserves (R.sid = S.sid ∧ R.color = 'red' ∧ P.sname = S.sname) } | color lives in Boats, not Reserves.
d | { P ∣ ∃S ∈ Sailors ∃R ∈ Reserves ∃B ∈ Boats (R.sid = S.sid ∧ B.bid = R.bid ∧ B.color = 'red') } | Omits P.sname = S.sname, leaving P completely unbound (unsafe).
explain: Asking for sname with a color filter requires all three tables: Sailors → Reserves (via sid) → Boats (via bid).
- Moving ∃B ∈ Boats outward from nested form to flat form preserves meaning completely because R.sid = S.sid and P.sname = S.sname do not depend on B.
- Option a drops B.bid = R.bid (Cartesian-like bug).
- Option c uses nonexistent R.color.
- Option d never assigns P.sname, making P unconstrained.
trap: Forgetting a single join link (like B.bid = R.bid) silently changes the query into "reserved any boat AND some red boat exists in the table".
```

### Q21 · Q7 — Names of Sailors Who Reserved at Least Two Boats
```quiz
q: Which TRC query correctly finds the names of sailors who have reserved at least two DIFFERENT boats?
a | { P ∣ ∃S ∈ Sailors ∃R1 ∈ Reserves ∃R2 ∈ Reserves (S.sid = R1.sid ∧ R1.sid = R2.sid ∧ R1 ≠ R2 ∧ P.sname = S.sname) } | Fails if a sailor reserved the SAME boat on two different days (R1 ≠ R2 holds, yet R1.bid = R2.bid).
b | { P ∣ ∃S ∈ Sailors ∃R1 ∈ Reserves ∃R2 ∈ Reserves (S.sid = R1.sid ∧ R1.sid = R2.sid ∧ R1.day ≠ R2.day ∧ P.sname = S.sname) } | Checks different dates rather than different boats.
*c | { P ∣ ∃S ∈ Sailors ∃R1 ∈ Reserves ∃R2 ∈ Reserves (S.sid = R1.sid ∧ R1.sid = R2.sid ∧ R1.bid ≠ R2.bid ∧ P.sname = S.sname) } | Correct! Enforces two distinct boat IDs for the same sailor.
d | { P ∣ ∃S ∈ Sailors ∃R1 ∈ Reserves ∃R2 ∈ Reserves (S.sid = R1.sid ∧ R1.bid ≠ R2.bid ∧ P.sname = S.sname) } | Drops R1.sid = R2.sid, letting R2 belong to a completely different sailor.
explain: "At least two boats" requires a self-join of Reserves using two bound variables R1 and R2 tied to the same sailor S.
- Step 1: S.sid = R1.sid ∧ R1.sid = R2.sid links both reservations to the same sailor.
- Step 2: R1.bid ≠ R2.bid guarantees two distinct boats (not the same boat booked twice on different dates).
- Step 3: P.sname = S.sname sets the output name.
- Note slide typo in textbook Q7: it omits ∃ before S ∈ Sailors (printing S ∈ Sailors ∃R1 ∈ Reserves...). Always include ∃S ∈ Sailors!
trap: Checking R1 ≠ R2 or R1.day ≠ R2.day counts repeat bookings of the same boat; you must explicitly check R1.bid ≠ R2.bid.
```

### Q22 · Q9 — Names of Sailors Who Reserved All Boats
```quiz
q: Compare (I) { P | ∃S ∈ Sailors (P.sname = S.sname ∧ ∀B ∈ Boats (∃R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid))) } and (II) { P | ∃S ∈ Sailors ∀B ∈ Boats (∃R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid ∧ P.sname = S.sname)) }. Which statement is TRUE?
a | (I) and (II) are identical on every possible database instance, including Boats = ∅ | They differ when Boats is empty!
*b | They agree whenever Boats is non-empty, but if Boats = ∅ then (II) makes P.sname unconstrained (unsafe) while (I) safely returns all sailor names | Correct! Keeping P.sname = S.sname outside ∀B protects safety on empty Boats.
c | (I) rejects sailors who reserved extra boats | Extra reservations do not falsify ∀B ∈ Boats.
d | (II) works even when Boats = ∅ because ∃R still runs | When Boats = ∅, ∀B ∈ ∅ is vacuously true without ever evaluating ∃R.
explain: Universal quantification over an empty set is vacuously true.
- In (II) (the textbook Q9 phrasing), P.sname = S.sname sits INSIDE ∀B ∈ Boats (...). When Boats = ∅, the ∀ clause evaluates to TRUE for every conceivable tuple P without constraining P.sname!
- In (I) (the instructor's TRC-2 phrasing), P.sname = S.sname sits OUTSIDE ∀B ∈ Boats (...), so even when Boats = ∅ every P.sname is bound to an actual sailor S.sname (matching division r ÷ ∅ = Π_(R−S)(r)).
trap: Never hide an output variable's binding assignment inside a ∀ quantifier body.
```

### Q23 · Q14 — Sailors Who Reserved All Red Boats (Implication Form)
```quiz
q: Given Sailors, Boats, and Reserves, which TRC query finds whole Sailors tuples for sailors who have reserved ALL red boats?
a | { S ∣ S ∈ Sailors ∧ ∀B ∈ Boats (B.color = 'red' ∧ ∃R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid)) } | Wrongly requires EVERY boat in Boats to be red!
*b | { S ∣ S ∈ Sailors ∧ ∀B ∈ Boats (B.color = 'red' ⇒ (∃R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid))) } | Correct! Non-red boats make the implication vacuously true and are ignored.
c | { S ∣ S ∈ Sailors ∧ ∃B ∈ Boats (B.color = 'red' ⇒ (∃R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid))) } | ∃ with ⇒ is trivially true whenever any non-red boat exists!
d | { S.sname ∣ S ∈ Sailors ∧ ∀B ∈ Boats (B.color = 'red' ⇒ (∃R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid))) } | Outputs only sname, whereas the prompt asks for whole sailors tuples.
explain: "For all red boats B, sailor S reserved B" translates to an implication inside ∀B ∈ Boats.
- When B.color ≠ 'red', the antecedent (B.color = 'red') is FALSE, so (FALSE ⇒ ...) is TRUE — non-red boats never disqualify S.
- When B.color = 'red', S must have a matching reservation R with S.sid = R.sid ∧ R.bid = B.bid.
- Textbook reports answer on instances B1, R2, S3 as Sailors tuples with sid = 22 and 31 (B1 and R2 tables are not included in the slides).
- Option a uses ∧ (fails if even one blue/green boat exists); option c pairs ∃ with ⇒ (classic FOL blunder); option d projects only sname instead of returning whole tuple S.
trap: Slide board expressions for both TRC-1 and TRC-2 accidentally drop one closing parenthesis ) — always count matching parentheses around ∀z ∈ Boat ( ... ).
```

### Q24 · Q14 — Implication-Free Rewrite for All Red Boats
```quiz
q: Using the logical equivalence p ⇒ q ≡ ¬p ∨ q, which implication-free query is equivalent to finding all sailors who reserved all red boats?
a | { S ∣ S ∈ Sailors ∧ ∀B ∈ Boats (B.color = 'red' ∨ ∃R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid)) } | Missing negation on B.color = 'red' (requires non-red boats to be reserved!).
*b | { S ∣ S ∈ Sailors ∧ ∀B ∈ Boats (B.color ≠ 'red' ∨ (∃R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid))) } | Correct! Reads "either B is not red, or S has reserved B."
c | { S ∣ S ∈ Sailors ∧ ∀B ∈ Boats (B.color ≠ 'red' ∧ ∃R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid)) } | Wrongly requires zero red boats AND reserving every non-red boat.
d | { S ∣ S ∈ Sailors ∧ ∀B ∈ Boats (B.color = 'red' ∧ ¬∃R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid)) } | Negates the entire implication instead of rewriting p ⇒ q.
explain: Substitute p = (B.color = 'red') and q = (∃R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid)) into p ⇒ q ≡ ¬p ∨ q.
- ¬p becomes B.color ≠ 'red'.
- Connective becomes ∨.
- Combined formula: B.color ≠ 'red' ∨ (∃R ∈ Reserves (S.sid = R.sid ∧ R.bid = B.bid)).
- Note: if no red boats exist at all, every sailor satisfies B.color ≠ 'red' and is returned (vacuous truth).
trap: Make sure you negate ONLY the antecedent (B.color ≠ 'red') and flip ⇒ to ∨ — do not turn ∨ into ∧.
```

### Q25 · TRC-1 vs TRC-2 Equivalence on σ_(A=10)(R)
```quiz
q: Comparing TRC-1 { t | t ∈ R ∧ t.A = 10 } and TRC-2 { t | ∃x ∈ R (t = x ∧ x.A = 10) } for σ_(A=10)(R), which statement holds?
*a | Both are equivalent; t = x enforces equality on every corresponding attribute, and the styles diverge mainly on projections or multi-relation joins | Correct! Matches the lecture's exact comparison.
b | TRC-2 cannot return whole tuples from a single relation | t = x explicitly returns whole tuples.
c | TRC-1 can never express joins across multiple relations | TRC-1 handles joins using multi-variable outputs or ∃ variables.
d | TRC-2 returns duplicates while TRC-1 eliminates them | Both TRC styles are strictly set-based.
explain: The instructor highlights two construction styles:
- **TRC-1 (Relation/Logic → Result)**: places t directly in R ({ t | t ∈ R ∧ t.A = 10 }).
- **TRC-2 (Result → Logic)**: keeps abstract output variable t and asserts ∃x ∈ R (t = x ∧ x.A = 10), where t = x means equality of each corresponding [[Attribute]].
- For whole-tuple single-relation queries they look nearly identical; the difference becomes noticeable when selecting *some* attributes (projection) or attributes from *multiple* [[Relation|relations]] (join).
trap: Remember that t = x is shorthand for component-wise equality across every column of R (e.g. t.sid = x.sid ∧ t.sname = x.sname ∧ t.rating = x.rating ∧ t.age = x.age).
```

### Q26 · Free vs Bound Variables in TRC Expressions
```quiz
q: Consider the TRC-1 query { t₁.sname, t₂.bid, t₂.day | t₁ ∈ Sailors ∧ t₂ ∈ Reserves ∧ t₁.sid = t₂.sid ∧ ∃b ∈ Boats (b.bid = t₂.bid ∧ b.color = 'red') }. Which classification of variables is correct?
a | Only t₁ is free; t₂ and b are bound | t₂ appears on the left of ∣ and has no quantifier — it is free.
*b | t₁ and t₂ are free; b is bound | Correct! Output variables left of ∣ are free; helper variable b is bound by ∃.
c | t₁, t₂, and b are all free | b is quantified by ∃b ∈ Boats, making it bound.
d | t₁, t₂, and b are all bound | Neither t₁ nor t₂ is inside any quantifier.
explain: Recall the instructor's rule for well-formed TRC queries:
- Every tuple variable appearing as part of the output on the left of | **must be free** (not bound by ∃/∀).
- Every remaining helper variable appearing only on the right of | **must be quantified/bound**.
- Here t₁ and t₂ supply output fields (t₁.sname, t₂.bid, t₂.day), so both are free, while b is bound by ∃b ∈ Boats.
trap: In TRC-2, exactly ONE variable (t) is allowed to be free; in multi-variable TRC-1, every variable left of | stays free.
```

### Q27 · Safe vs Unsafe Outputs on Student Instance

```schema
name: Student
tag: 3 tuples (complete instance)
pk: sid
cols: sid | sname
s1 | a
s2 | a
s3 | b
```

```quiz
q: Based on the complete Student instance above, which statement correctly applies the active-domain safety concept from the lecture?
a | Outputting (s4, a) is safe because 'a' already appears in Student | s4 does NOT appear anywhere in dom(Student), so it is unsafe.
b | Outputting (s1, b) is unsafe because row (s1, b) is not physically stored in Student | Both s1 and b lie in dom(Student) = { s1, s2, s3, a, b }, so a finite query producing (s1, b) is safe.
*c | Outputting (s1, a) uses actual database data (safe), whereas outputting (s4, a) introduces a value outside the database (unsafe) | Correct! Matches the board example (with active-domain nuance clarified).
d | A query is safe if it provides ALL data that is NOT in the database | That repeats the critical typo on slide 117 — it actually defines an unsafe complement!
explain: Evaluating against Student = { (s1, a), (s2, a), (s3, b) }:
- Actual tuple (s1, a) uses existing values from Student (safe).
- Tuple (s4, a) introduces s4, which does not exist anywhere in the database instance (unsafe / domain-dependent).
- Precision nuance: even though (s1, b) is not a stored row, every constant inside it belongs to the active domain { s1, s2, s3, a, b }, so { t | ∃x ∈ Student ∃y ∈ Student (t.sid = x.sid ∧ t.sname = y.sname) } IS safe!
- Option d directly echoes the inverted typo on slide 117 (which accidentally kept "NOT" from the previous Unsafe Query slide).
trap: Slide 114 drops the subscript on s1 (writing "s, a"), and slide 117 flips the Safe Query definition with a stray "NOT" — rely on active-domain finiteness.
```

### Q28 · Unrestricted Negation { t | t ∉ S } & Equivalent Unsafe Forms
```quiz
q: Which of the following TRC queries is SAFE?
a | { t ∣ t ∉ S } | Classic unsafe query returning all universe tuples not in S.
b | { S ∣ ¬(S ∈ Sailors) } | Unsafe textbook example (syntactically valid, infinite over infinite domains).
c | { s.rollNo ∣ ¬student(s) } | Unsafe unrestricted negation returning infinite roll numbers.
*d | { t ∣ t ∈ R ∧ ¬(t ∈ S) } | Correct! Bounded by t ∈ R, computing safe set difference R − S.
explain: Unrestricted negation alone creates domain dependence and potentially infinite outputs:
- { t | t ∉ S }, { t | ¬(t ∈ S) }, { S | ¬(S ∈ Sailors) }, { s.rollNo | ¬student(s) }, and { t | NOT(EMPLOYEE(t)) } are all classic **unsafe** examples covered in the lecture.
- Option d anchors t to finite relation R via t ∈ R ∧ ¬(t ∈ S), yielding standard set difference R − S (finite and domain-independent).
trap: Negation (¬ or ∉) is NOT banned in TRC — *unrestricted* negation without a positive range guard (like t ∈ R) is what makes a query unsafe.
```

### Q29 · Finite Domain Trap: Unsafe vs Infinite
```quiz
q: If every attribute in a database has a finite domain, which logical relationship between "Unsafe query" and "Infinite result" is TRUE?
a | Infinite result ⇒ Safe; Finite result ⇒ Unsafe | Completely backwards — real DB data is always finite.
b | Unsafe ⟺ Infinite (both directions always hold) | Fails under finite attribute domains!
*c | Infinite result ⇒ Definitely Unsafe, while Unsafe does NOT necessarily imply Infinite result | Correct! { t ∣ t ∉ R } over a finite domain is finite yet still unsafe (domain-dependent).
d | When domains are finite, every TRC query becomes equivalent to Relational Algebra | Basic RA still cannot express complement relative to the external domain.
explain: Check the lecture's finite-domain rectangle diagram (outer box = all possible domain values; inner circle R = actual DB rows):
- Real database instances are always finite, so **infinite output ⇒ definitely unsafe**.
- Conversely, if every [[Attribute]] has a finite [[Domain]] (via a [[Domain Constraint]]), the query { t | t ∉ R } outputs the finite region inside the rectangle outside R — **finite**, yet still depending on values outside the database instance (**unsafe**).
- Hence Unsafe ⇏ Infinite, though in practice (with infinite integer/string domains) unsafe queries usually produce infinite results.
trap: Never classify { t | t ∉ R } as "safe" merely because someone tells you "attribute domains are finite."
```

### Q30 · Expressive Power: RA, Safe TRC, Safe DRC, and All TRC
```quiz
q: By Codd's theorem, which hierarchy of expressive power among Relational Algebra (RA = {σ, Π, ×, ∪, ρ, −}), Safe TRC, Safe DRC, and All TRC (including unsafe queries) is CORRECT?
a | RA < Safe TRC < Safe DRC < All TRC | Safe TRC, Safe DRC, and RA have identical expressive power.
*b | Safe DRC ≡ Safe TRC ≡ RA < All TRC | Correct! All three safe languages are equivalent, and strictly weaker than unrestricted TRC.
c | Safe DRC < Safe TRC ≡ RA ≡ All TRC | Unrestricted TRC contains { t ∣ t ∉ S }, which RA cannot express.
d | All TRC < RA because TRC is nonprocedural | Being declarative does not weaken TRC; unrestricted TRC is strictly larger than RA.
explain: Codd's theorem establishes relational completeness across the three standard query formalisms:
- **RA → Safe TRC**: Proven directly in this lecture by translating { σ, Π, ×, ∪, ρ, − } (plus ∩, ⋈, ÷) into safe TRC formulas.
- **Safe TRC → RA**: Proven by E. F. Codd.
- Therefore **Safe DRC ≡ Safe TRC ≡ Relational Algebra**.
- **RA < All TRC**: Unrestricted TRC admits unsafe queries such as { t | t ∉ S }, which cannot be expressed in Relational Algebra.
- Note for GATE scope: RA is most important, Safe TRC is important, and DRC is marked not required for GATE.
trap: Distinguish "Safe TRC" (≡ RA) from "All TRC" (> RA) — omitting the word "Safe" completely changes the answer in MCQs!
```
