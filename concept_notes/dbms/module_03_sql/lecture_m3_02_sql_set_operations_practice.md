## 1. Bag Semantics & Equivalence Checks

### Q1 · `R(A)` and `S(A)` Multiset Operations
```quiz
q: Given single-column tables R(A) with rows [a1, a2, a2, a3] and S(A) with rows [a1, a2, a4, a5], what are the exact result bags for (i) R UNION ALL S, (ii) R EXCEPT ALL S, and (iii) R INTERSECT ALL S?
*a | (i) [a1, a1, a2, a2, a2, a3, a4, a5], (ii) [a2, a3], (iii) [a1, a2] | Correct! Exact counts follow m + n, max(0, m − n), and min(m, n).
b | (i) [a1, a2, a3, a4, a5], (ii) [a3], (iii) [a1, a2] | Wrong — those are set-semantics results without ALL.
c | (i) [a1, a1, a2, a2, a2, a3, a4, a5], (ii) [a2, a3, a4, a5], (iii) [a1, a2] | Wrong — EXCEPT ALL is not symmetric; a4 and a5 have m = 0 so max(0, 0 − 1) = 0.
d | (i) [a1, a1, a2, a2, a2, a2, a3, a3, a4, a5], (ii) [a2, a3], (iii) [a1, a2, a2] | Wrong — a2 appears 2 times in R and 1 time in S, so m + n = 3 and min(2, 1) = 1.
explain: Tally multiplicity (m in R, n in S) for each value:
- a1: m = 1, n = 1 → UNION ALL: 2, EXCEPT ALL: max(0, 1 − 1) = 0, INTERSECT ALL: min(1, 1) = 1.
- a2: m = 2, n = 1 → UNION ALL: 3, EXCEPT ALL: max(0, 2 − 1) = 1, INTERSECT ALL: min(2, 1) = 1.
- a3: m = 1, n = 0 → UNION ALL: 1, EXCEPT ALL: max(0, 1 − 0) = 1, INTERSECT ALL: min(1, 0) = 0.
- a4: m = 0, n = 1 → UNION ALL: 1, EXCEPT ALL: max(0, 0 − 1) = 0, INTERSECT ALL: min(0, 1) = 0.
- a5: m = 0, n = 1 → UNION ALL: 1, EXCEPT ALL: max(0, 0 − 1) = 0, INTERSECT ALL: min(0, 1) = 0.
- Totals: UNION ALL = 8 rows, EXCEPT ALL = 2 rows, INTERSECT ALL = 2 rows.
trap: Plain EXCEPT removes duplicate a2 from R before subtracting, leaving only [a3]; EXCEPT ALL keeps one copy of a2.
```

### Q2 · `Bag1` and `Bag2` Fruit Multiset Queries
```quiz
q: Given Bag1(fruit) = [apple, apple, orange] and Bag2(fruit) = [apple, orange, orange], what are the outputs of (SELECT * FROM Bag1) op (SELECT * FROM Bag2) for UNION ALL, EXCEPT ALL, and INTERSECT ALL?
a | UNION ALL: [apple, orange]; EXCEPT ALL: [apple]; INTERSECT ALL: [apple, orange] | Wrong — UNION ALL keeps all 3 + 3 = 6 rows.
*b | UNION ALL: [apple, apple, orange, apple, orange, orange]; EXCEPT ALL: [apple]; INTERSECT ALL: [apple, orange] | Correct! 3 apples and 3 oranges in UNION ALL; 1 apple in EXCEPT ALL; 1 apple and 1 orange in INTERSECT ALL.
c | UNION ALL: [apple, apple, orange, apple, orange, orange]; EXCEPT ALL: [apple, orange]; INTERSECT ALL: [apple, orange] | Wrong — orange has m = 1 and n = 2, so max(0, 1 − 2) = 0.
d | UNION ALL: [apple, apple, apple, orange, orange]; EXCEPT ALL: [apple]; INTERSECT ALL: [apple, apple, orange] | Wrong — Bag1 + Bag2 has 3 oranges (not 2), and min(2, 1) = 1 apple (not 2).
explain: Compare counts (m in Bag1, n in Bag2):
- apple: m = 2, n = 1 → UNION ALL: 3, EXCEPT ALL: max(0, 2 − 1) = 1, INTERSECT ALL: min(2, 1) = 1.
- orange: m = 1, n = 2 → UNION ALL: 3, EXCEPT ALL: max(0, 1 − 2) = 0, INTERSECT ALL: min(1, 2) = 1.
- Thus UNION ALL has 6 rows (3 apples, 3 oranges), EXCEPT ALL has 1 row (apple), and INTERSECT ALL has 2 rows (apple, orange).
trap: Unlike UNION/INTERSECT/EXCEPT, the ALL variants do NOT collapse duplicates present inside Bag1 or Bag2 first.
```

### Q3 · Duplicate Equivalence of `Q1`, `Q2`, `Q3`, `Q4` (`Q5` Variants)
```quiz
q: For finding sids of sailors who reserved a red or a green boat (no NULLs, bid is PK of Boats): Q1 uses UNION, Q2 uses UNION ALL, Q3 uses SELECT DISTINCT sid ... (color = 'red' OR color = 'green'), and Q4 uses SELECT sid ... (color = 'red' OR color = 'green'). Which equivalences hold including duplicates?
a | Q1 ≡ Q2 and Q3 ≡ Q4 | Wrong — UNION eliminates duplicates while UNION ALL retains them.
b | Q1 ≡ Q4 and Q2 ≡ Q3 | Wrong — Q1 and Q3 deduplicate; Q2 and Q4 keep duplicates.
*c | Q1 ≡ Q3 and Q2 ≡ Q4 | Correct! Both Q1 and Q3 output sets; both Q2 and Q4 output identical bags.
d | All four queries are equivalent including duplicates | Wrong — set vs. bag multiplicity differs whenever a sailor reserves red/green boats multiple times.
explain: Let r(s) be the number of red-boat reservations by sailor s and g(s) the number of green-boat reservations by sailor s.
- Because bid is the Primary Key of Boats, no boat row is both red and green, so red and green matches are disjoint.
- Q1 (UNION) and Q3 (SELECT DISTINCT + OR) both return s exactly once whenever r(s) + g(s) ≥ 1, so Q1 ≡ Q3.
- Q2 (UNION ALL) outputs s exactly r(s) + g(s) times, and Q4 (OR without DISTINCT) matches r(s) + g(s) disjoint rows, so Q2 ≡ Q4.
trap: Q2 ≡ Q4 holds specifically because the two conditions (`color = 'red'` and `color = 'green'`) are mutually exclusive on any single boat row; for overlapping predicates, UNION ALL double-counts rows satisfying both.
```

### Q4 · SQL Case Sensitivity & Keyword Rule
```quiz
q: Which statement accurately describes case sensitivity in standard SQL?
a | Both SQL keywords and string literals are case-insensitive | Wrong — string literals are case-sensitive in standard SQL.
b | Both SQL keywords and string literals are case-sensitive | Wrong — keywords like FROM/from/From are case-insensitive.
*c | SQL keywords are case-insensitive (FROM = from), whereas string literals are case-sensitive ('Red' ≠ 'red') | Correct! Also 'From' inside quotes is treated as a string, not a keyword.
d | String literals are case-insensitive, whereas SQL keywords must be UPPERCASE | Wrong — exact opposite of SQL rules.
explain: In standard SQL:
- `FROM = from = From = fRoM` (all valid keywords).
- `'Red' ≠ 'red'` and `'From' ≠ 'from'` (string comparisons are case-sensitive).
- For exam questions, focus on the logical meaning of the query unless a question explicitly tests string matching.
```

## 2. Core Set-Operation Queries (`Q5`, `Q5'`, `Q6`, `Q6'`, `Q19`, `Q19'`, `Q20`)

### Q5 · `Q5` — `sid`s Who Reserved a Red or a Green Boat
```quiz
q: Which query returns the distinct sids of sailors who have reserved a red or a green boat?
a | `SELECT R.sid FROM Reserves R, Boats B WHERE R.bid = B.bid AND (B.color = 'red' OR B.color = 'green')` | Wrong — without DISTINCT, duplicate sids can appear.
*b | `SELECT R.sid FROM Reserves R, Boats B WHERE R.bid = B.bid AND B.color = 'red' UNION SELECT R.sid FROM Reserves R, Boats B WHERE R.bid = B.bid AND B.color = 'green'` | Correct! UNION eliminates duplicates automatically.
c | `SELECT R.sid FROM Reserves R, Boats B WHERE R.bid = B.bid AND B.color = 'red' UNION ALL SELECT R.sid FROM Reserves R, Boats B WHERE R.bid = B.bid AND B.color = 'green'` | Wrong — UNION ALL retains duplicates.
d | `SELECT R.sid FROM Reserves R, Boats B WHERE R.bid = B.bid AND B.color = 'red' AND B.color = 'green'` | Wrong — AND on color returns empty.
explain: Both branches project the union-compatible column R.sid.
- UNION combines sailors who reserved red and sailors who reserved green while eliminating duplicates (matching Q3 with DISTINCT).
- Option a (no DISTINCT) and Option c (UNION ALL) can emit the same sid multiple times.
- Option d asks for one boat to be both red and green at once, returning ∅.
```

### Q6 · `Q5'` — Names (`sname`) Who Reserved a Red or a Green Boat
```quiz
q: Is `Qred(sname) UNION Qgreen(sname)` guaranteed to return the correct set of distinct names of sailors who reserved a red or a green boat, even though sname is NOT a key?
*a | Yes — OR distributes safely over UNION even on non-key sname | Correct! A name qualifies iff some sailor with that name reserved red OR some sailor with that name reserved green.
b | No — two sailors named Baburao break UNION the same way they break INTERSECT | Wrong — for OR, having one Baburao book red and another book green genuinely means a Baburao booked red or green.
c | No — UNION always fails unless all columns are keys | Wrong — UNION is safe for existential OR queries.
d | Only if UNION ALL is used instead | Wrong — UNION ALL changes duplicates, not logical validity.
explain: Check both directions for any name x:
- If some sailor s named x reserved red or green, then s reserved red (so x ∈ Qred) OR s reserved green (so x ∈ Qgreen), hence x ∈ Qred ∪ Qgreen.
- Conversely, if x ∈ Qred ∪ Qgreen, then some sailor named x reserved red or some sailor named x reserved green — either way, some sailor named x reserved a red or green boat.
trap: Do NOT over-generalize the non-key warning: non-key sname breaks INTERSECT and EXCEPT, NOT distinct UNION.
```

### Q7 · `Q6` — Why Replacing `OR` with `AND` Fails
```quiz
q: What does `SELECT S.sname FROM Sailors S, Reserves R, Boats B WHERE S.sid = R.sid AND R.bid = B.bid AND (B.color = 'red' AND B.color = 'green')` return?
a | Names of sailors who reserved both a red boat and a green boat | Wrong — a single boat row cannot have two colors.
b | Names of sailors who reserved at least one red or green boat | Wrong — AND requires both conditions true on the same row.
*c | The empty relation (assuming bid is a key of Boats) | Correct! A single boat cannot be both 'red' and 'green' simultaneously.
d | All sailor names with rating > 7 | Wrong — unrelated predicate.
explain: The WHERE clause checks one joined tuple `(S, R, B)` at a time.
- Because `bid` is the Primary Key of Boats, each boat has exactly one `color` value.
- Therefore `B.color = 'red' AND B.color = 'green'` fails on every single row, yielding ∅.
- Correct fixes for Q6 (on `sid`): `INTERSECT`, or a self-join using `Boats B1, Reserves R1, Boats B2, Reserves R2` with `R1.sid = R2.sid`.
```

### Q8 · Safe Multi-Attribute `AND` vs. Same-Attribute `AND`
```quiz
q: Why does `SELECT * FROM Sailors WHERE (rating > 7) AND (age < 60)` work directly, whereas `WHERE (B.color = 'red') AND (B.color = 'green')` returns ∅?
*a | rating and age are two different attributes evaluated simultaneously on the same sailor row | Correct! One sailor row holds both a rating and an age, whereas one boat row holds only one color.
b | Sailors has no Primary Key | Wrong — sid is the Primary Key of Sailors.
c | Numeric comparisons evaluate across multiple rows at once | Wrong — WHERE always evaluates one row at a time.
d | SQL treats AND as OR for numeric columns | Wrong — AND always means logical conjunction.
explain: Every WHERE predicate runs tuple-by-tuple:
- On a single `Sailors` row, `rating > 7` AND `age < 60` can easily both be TRUE (two independent columns).
- On a single `Boats` row (with `bid` as PK), `color` has one value, so `color = 'red'` AND `color = 'green'` can never both be TRUE simultaneously.
trap: "AND is trickier than OR" specifically strikes when two conditions target the **same single-valued attribute** across different rows (requiring a self-join or INTERSECT).
```

### Q9 · `Q6` — `INTERSECT` Solution for Red **and** Green (`sid`)
```quiz
q: Which set-operation query correctly computes the sids of sailors who have reserved both a red boat and a green boat?
*a | `Qred(sid) INTERSECT Qgreen(sid)` | Correct! Because sid is the Primary Key of Sailors, intersection finds sailors present in both reservation sets.
b | `Qred(sid) UNION Qgreen(sid)` | Wrong — UNION returns sailors who reserved red OR green.
c | `Qred(sid) EXCEPT Qgreen(sid)` | Wrong — EXCEPT returns sailors who reserved red but NOT green.
d | `Qred(sid) INTERSECT ALL Qgreen(sid)` | Wrong — INTERSECT ALL can return duplicate sids if a sailor booked multiple red and multiple green boats.
explain: Define `Qred(sid)` as `SELECT R.sid FROM Reserves R, Boats B WHERE R.bid = B.bid AND B.color = 'red'` and `Qgreen(sid)` analogously for `'green'`.
- Because `sid` uniquely identifies a sailor, `s ∈ Qred ∩ Qgreen` iff sailor `s` reserved at least one red boat AND at least one green boat.
- Plain `INTERSECT` (set semantics) returns each qualifying `sid` exactly once.
```

### Q10 · `Q6` — Self-Join Solution for Red **and** Green (`sid`)
```quiz
q: Which self-join query correctly finds sids of sailors who reserved both a red boat and a green boat?
*a | `SELECT R1.sid FROM Boats B1, Reserves R1, Boats B2, Reserves R2 WHERE R1.sid = R2.sid AND R1.bid = B1.bid AND R2.bid = B2.bid AND (B1.color = 'red' AND B2.color = 'green')` | Correct! (R1, B1) proves red and (R2, B2) proves green for the same R1.sid = R2.sid.
b | `SELECT R1.sid FROM Boats B1, Reserves R1, Boats B2, Reserves R2 WHERE R1.bid = B1.bid AND R2.bid = B2.bid AND (B1.color = 'red' AND B2.color = 'green')` | Wrong — missing R1.sid = R2.sid, so red and green can be booked by different sailors.
c | `SELECT R1.sid FROM Boats B1, Reserves R1 WHERE R1.bid = B1.bid AND (B1.color = 'red' AND B1.color = 'green')` | Wrong — returns empty.
d | `SELECT R1.sid FROM Boats B1, Reserves R1, Boats B2, Reserves R2 WHERE R1.sid = R2.sid AND R1.bid = R2.bid AND B1.color = 'red' AND B2.color = 'green'` | Wrong — forces the same bid to be both red and green (empty).
explain: To prove a single sailor booked two differently colored boats, instantiate two copies of Reserves (`R1, R2`) and two copies of Boats (`B1, B2`):
- `R1.bid = B1.bid AND B1.color = 'red'` establishes a red reservation.
- `R2.bid = B2.bid AND B2.color = 'green'` establishes a green reservation.
- `R1.sid = R2.sid` ensures both reservations belong to the **same** sailor.
- To output `sname` safely, add `Sailors S` with `S.sid = R1.sid AND S.sid = R2.sid`.
trap: Leaving out `R1.sid = R2.sid` mixes reservations from unrelated sailors; adding `R1.bid = R2.bid` collapses back to the empty result.
```

### Q11 · `Q6'` — Non-Key `INTERSECT` Bug ("Baburao" / "Horatio")
```quiz
q: Given Sailors = {(s1, Baburao), (s2, Baburao)}, Boats = {(b1, red), (b2, green)}, Reserves = {(s1, b1), (s2, b2)}, what does `Qred(sname) INTERSECT Qgreen(sname)` return, and is it correct for "names of sailors who reserved both a red and a green boat"?
a | Returns ∅; correct | Wrong — both queries emit Baburao.
b | Returns {Baburao}; correct | Wrong — neither s1 nor s2 reserved both colors.
*c | Returns {Baburao}; WRONG (false positive due to non-key sname) | Correct! s1 gives Baburao in Qred, s2 gives Baburao in Qgreen, so INTERSECT wrongly keeps Baburao.
d | Returns {Baburao, Baburao}; WRONG (duplicate issue only) | Wrong — INTERSECT removes duplicates; the bug is a false positive, not duplicates.
explain: Trace both branches:
- `Qred`: joins `(s1, Baburao)` with `(s1, b1)` and `(b1, red)` → `{Baburao}`.
- `Qgreen`: joins `(s2, Baburao)` with `(s2, b2)` and `(b2, green)` → `{Baburao}`.
- `Qred INTERSECT Qgreen` = `{Baburao}`, even though `s1` only reserved red and `s2` only reserved green.
- The textbook notes the same bug when two different sailors share the name Horatio.
- Fix: intersect on key `sid` first (or use a 5-table self-join `S, R1, B1, R2, B2` tied by `S.sid = R1.sid AND S.sid = R2.sid`).
```

### Q12 · `Q19` — Red Boats but NOT Green Boats (`sid`)
```quiz
q: Which query correctly finds the sids of all sailors who have reserved red boats but NOT green boats?
a | `SELECT R.sid FROM Reserves R, Boats B WHERE R.bid = B.bid AND B.color = 'red' AND B.color <> 'green'` | Wrong — returns every sid who booked red, even if they also booked green.
*b | `SELECT R.sid FROM Boats B, Reserves R WHERE R.bid = B.bid AND B.color = 'red' EXCEPT SELECT R2.sid FROM Boats B2, Reserves R2 WHERE R2.bid = B2.bid AND B2.color = 'green'` | Correct! Subtracts every sid who reserved any green boat from the red-boat sids.
c | `SELECT R.sid FROM Boats B, Reserves R WHERE R.bid = B.bid AND B.color = 'red' EXCEPT ALL SELECT R2.sid FROM Boats B2, Reserves R2 WHERE R2.bid = B2.bid AND B2.color = 'green'` | Wrong — if s1 reserved 2 red boats and 1 green boat, EXCEPT ALL leaves s1 in the output once.
d | `SELECT S.sid FROM Sailors S EXCEPT SELECT R2.sid FROM Boats B2, Reserves R2 WHERE R2.bid = B2.bid AND B2.color = 'green'` | Wrong — includes sailors who never reserved a red boat at all.
explain: Because `bid` is a key of Boats, `B.color = 'red'` already implies `B.color <> 'green'` on the same tuple, making `<> 'green'` redundant in Option a.
- Option b computes `{sid with ≥ 1 red} − {sid with ≥ 1 green}` under set semantics (so a sailor is completely removed if they reserved any green boat).
- `Sailors` does not need to be joined because `Reserves` already contains `sid`.
trap: `EXCEPT ALL` (Option c) fails because booking 2 red boats and 1 green boat yields `2 − 1 = 1` surviving copy of `sid`.
```

### Q13 · `Q19'` — Non-Key `EXCEPT` Bug on `sname`
```quiz
q: Suppose s1 (Baburao) reserved only a red boat and s2 (Baburao) reserved a green boat. What does `Qred(sname) EXCEPT Qgreen(sname)` return for "names of sailors who reserved red but not green"?
a | {Baburao} (correct) | Wrong — Baburao is present in Qgreen, so EXCEPT deletes it.
*b | ∅ (WRONG — false negative because sname is non-key) | Correct! s2's green booking erases s1's qualifying name from the output.
c | {s1} | Wrong — the query projects sname, not sid.
d | {Baburao, Baburao} | Wrong — EXCEPT eliminates duplicates and returns empty here.
explain: Evaluate both branches:
- `Qred(sname)` = `{Baburao}` (from s1).
- `Qgreen(sname)` = `{Baburao}` (from s2).
- `Qred EXCEPT Qgreen` = `∅`, falsely dropping Baburao even though sailor s1 DID reserve red and did NOT reserve green.
- Fix: perform `EXCEPT` on key `sid` first, then look up `sname` from `Sailors`.
```

### Q14 · `Q20` — Rating 10 or Boat 104 (`sid`)
```quiz
q: Which query returns all sids of sailors who have a rating of 10 OR have reserved boat 104?
*a | `SELECT S.sid FROM Sailors S WHERE S.rating = 10 UNION SELECT R.sid FROM Reserves R WHERE R.bid = 104` | Correct! Both sides project union-compatible sid values, and UNION deduplicates.
b | `SELECT S.sid FROM Sailors S, Reserves R WHERE S.sid = R.sid AND (S.rating = 10 OR R.bid = 104)` | Wrong — inner join drops sailors with rating 10 who have zero reservations.
c | `SELECT S.sid FROM Sailors S WHERE S.rating = 10 INTERSECT SELECT R.sid FROM Reserves R WHERE R.bid = 104` | Wrong — INTERSECT means AND, not OR.
d | `SELECT S.sid FROM Sailors S WHERE S.rating = 10 EXCEPT SELECT R.sid FROM Reserves R WHERE R.bid = 104` | Wrong — EXCEPT excludes sailors who reserved boat 104.
explain: Option a unions the two independent conditions without requiring a rating-10 sailor to appear in Reserves:
- Left branch finds all sids with `rating = 10` in Sailors.
- Right branch finds all sids with `bid = 104` in Reserves (no join with Sailors needed since Reserves stores `sid`).
- Option b's inner join silently loses every rating-10 sailor who has never made any reservation.
trap: A handwritten sketch in the deck wrote `R.bid = 103` instead of `104`; the printed problem statement asks for boat `104`.
```

## 3. "Your Turn" Practice Exercises (All 5 Questions + Variant)

### Q15 · Practice Q1 — Sailors Over 50 Years Old
```quiz
q: Write the SQL query to find the names of all sailors who are over 50 years old.
*a | `SELECT S.sname FROM Sailors S WHERE S.age > 50` | Correct! Single-table selection with strict inequality `>`.
b | `SELECT S.sname FROM Sailors S WHERE S.age >= 50` | Wrong — "over 50" means strictly greater than 50 (`>`), not `>=`.
c | `SELECT S.sid FROM Sailors S WHERE S.age > 50` | Wrong — returns sid instead of name (sname).
d | `SELECT S.sname FROM Sailors S, Reserves R WHERE S.sid = R.sid AND S.age > 50` | Wrong — drops sailors over 50 who have never reserved a boat.
explain: Only the Sailors table is needed because `age` and `sname` both live in Sailors.
- `WHERE S.age > 50` filters strictly to sailors older than 50.
- `SELECT S.sname` projects their names (add `DISTINCT` if duplicate names should be collapsed).
```

### Q16 · Practice Q2 — Boat Names Reserved at Least Once
```quiz
q: Which query returns the names (bname) of all boats that have been reserved at least once?
a | `SELECT B.bname FROM Boats B, Reserves R WHERE R.bid = B.bid` | Wrong — omits DISTINCT, so a boat reserved k times appears k times.
*b | `SELECT DISTINCT B.bname FROM Boats B, Reserves R WHERE R.bid = B.bid` | Correct! Matches the printed answer; DISTINCT removes repeat entries from multiple reservations.
c | `SELECT B.bname FROM Boats B EXCEPT SELECT B.bname FROM Boats B, Reserves R WHERE R.bid = B.bid` | Wrong — finds boats that were NEVER reserved (and bname is non-key).
d | `SELECT DISTINCT R.bid FROM Reserves R` | Wrong — returns bid rather than bname (that is the bid-only variant).
explain: A boat has been reserved at least once iff its `bid` appears in at least one row of Reserves.
- Joining `Boats B` and `Reserves R` on `R.bid = B.bid` links each reservation to its boat name.
- `DISTINCT` prevents printing the same boat name repeatedly if booked multiple times.
```

### Q17 · Practice Q2 Variant — Boat IDs (`bid`) Reserved at Least Once
```quiz
q: Which simplest query returns the distinct boat IDs (bid) of all boats that have been reserved at least once?
*a | `SELECT DISTINCT R.bid FROM Reserves R` | Correct! Reserves already stores bid, so no join with Boats is required.
b | `SELECT R.bid FROM Reserves R` | Wrong — retains duplicate bid values for boats reserved multiple times.
c | `SELECT DISTINCT B.bid FROM Boats B` | Wrong — includes boats that have never been reserved.
d | `SELECT DISTINCT B.bid FROM Boats B, Reserves R` | Wrong — missing join condition R.bid = B.bid, so it outputs every bid in Boats once Reserves is non-empty.
explain: Every reserved boat appears in `Reserves.bid` at least once.
- `SELECT DISTINCT R.bid FROM Reserves R` returns each reserved boat's ID once without paying for a join with `Boats`.
- Option d is a classic Cartesian-product trap: forgetting `R.bid = B.bid` returns ALL boats as long as Reserves has at least one row.
```

### Q18 · Practice Q3 — Sailors Who Have **Not** Reserved a Red Boat
```quiz
q: Find all sailors (sid) who have NOT reserved a red boat. Compare: (1) `SELECT R.sid FROM Reserves R, Boats B WHERE R.bid = B.bid AND B.color <> 'red'`, (2) `(SELECT R.sid FROM Reserves R) EXCEPT Qred`, (3) `(SELECT S.sid FROM Sailors S) EXCEPT Qred`, where Qred is `SELECT R.sid FROM Boats B, Reserves R WHERE R.bid = B.bid AND B.color = 'red'`.
a | Only (1) is correct | Wrong — (1) includes sailors a and d who booked both red and non-red boats.
b | Only (2) is correct | Wrong — (2) misses sailors who have never booked ANY boat.
*c | Only (3) is correct | Correct! (3) keeps non-red bookers AND zero-booking sailors, while excluding every sailor who booked any red boat.
d | Both (2) and (3) are always identical | Wrong — they differ whenever Sailors contains someone with zero rows in Reserves.
explain: Trace the 7 joined (sid, color) rows from the lecture: `(a, red), (a, green), (a, yellow), (b, red), (c, yellow), (d, red), (d, yellow)`.
- Query (1) returns `[a, a, c, d]` — wrongly outputs `a` (twice!) and `d` because they also reserved non-red boats.
- Query (2) returns *"sids who did not reserve red, BUT booked at least one boat"* → omits zero-booking sailors.
- Query (3) subtracts all red-boat sids from the complete set of `Sailors.sid`, returning `c` plus any sailor with zero reservations.
trap: In negation questions, always ask: "What is the universal set?" Here it is Sailors, NOT Reserves.
```

### Q19 · Practice Q4 — All Distinct Pairs of Same-Color Boats
```quiz
q: Given Boats with (b1, Red), (b2, Red), (b3, Yellow), (b4, Yellow), (b5, Yellow), which SQL query returns every distinct unordered pair of different same-color boats once (4 pairs)?
*a | `SELECT B1.bname, B2.bname FROM Boats B1, Boats B2 WHERE B1.color = B2.color AND B1.bid < B2.bid` | Correct! `<` excludes self-pairs (b1, b1) and mirror pairs (b2, b1); `>` is equally valid.
b | `SELECT B1.bname, B2.bname FROM Boats B1, Boats B2 WHERE B1.color = B2.color AND B1.bid <= B2.bid` | Wrong — includes self-pairs like (b1, b1) and (b2, b2) (9 rows total).
c | `SELECT B1.bname, B2.bname FROM Boats B1, Boats B2 WHERE B1.color = B2.color AND B1.bid <> B2.bid` | Wrong — outputs both (b1, b2) and (b2, b1), double-counting every pair (8 rows total).
d | `SELECT B1.bname, B2.bname FROM Boats B1, Boats B2 WHERE B1.color = B2.color` | Wrong — includes both self-pairs and mirror duplicates (2² + 3² = 13 rows total).
explain: Self-joining Boats as `B1` and `B2` with `B1.color = B2.color` pairs same-color boats:
- `B1.bid < B2.bid` yields exact 4 pairs: `(b1, b2), (b3, b4), (b3, b5), (b4, b5)`.
- `B1.bid > B2.bid` is equally valid (reverse canonical order).
- `<=` adds 5 self-pairs (`4 + 5 = 9` rows).
- `<>` keeps ordered mirrors (`2 + 6 = 8` rows).
- Omitting the `bid` comparison keeps all `2² + 3² = 4 + 9 = 13` rows.
trap: Projecting `B1.bname, B2.bname` can still show identical-looking name pairs if two distinct boats share the exact same `bname` and color.
```

### Q20 · Practice Q5 — Pairs of Sailors (Older Has Lower Rating)
```quiz
q: Which query returns all pairs of sailor names `(older, younger)` in which the older sailor has a lower rating?
*a | `SELECT S1.sname, S2.sname FROM Sailors S1, Sailors S2 WHERE S1.age > S2.age AND S1.rating < S2.rating` | Correct! Assigns S1 as older (a) and S2 as younger (b), enforcing Age(a) > Age(b) and Rating(a) < Rating(b).
b | `SELECT S1.sname, S2.sname FROM Sailors S1, Sailors S2 WHERE S1.age < S2.age AND S1.rating < S2.rating` | Wrong — selects pairs where the older sailor has a HIGHER rating.
c | `SELECT S1.sname, S2.sname FROM Sailors S1, Sailors S2 WHERE S1.age >= S2.age AND S1.rating <= S2.rating` | Wrong — includes self-pairs (a, a) and equal-age/equal-rating pairs.
d | `SELECT S1.sname, S2.sname FROM Sailors S1, Sailors S2 WHERE S1.age > S2.age AND S1.rating < S2.rating AND S1.bid < S2.bid` | Wrong — Sailors has no `bid` column, and enforcing `S1.sid < S2.sid` would wrongly drop valid pairs where the older sailor has a larger sid.
explain: Let `S1` represent sailor `a` (older) and `S2` represent sailor `b` (younger):
- Condition 1: `S1.age > S2.age` (a is strictly older than b).
- Condition 2: `S1.rating < S2.rating` (a has a strictly lower rating than b).
- Because `>` is strict, neither self-pairs `(a, a)` nor reversed pairs `(b, a)` can pass.
trap: Adding `S1.sid < S2.sid` here would be a bug — order is already fixed as `(older, younger)` via `S1.age > S2.age`.
```
