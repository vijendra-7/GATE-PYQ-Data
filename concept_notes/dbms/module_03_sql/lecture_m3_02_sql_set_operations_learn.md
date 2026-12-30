## 1. SQL Set vs. Bag Operations

Think of two query results as two stacks of index cards. If both stacks have the exact same card layout — same number of columns, and matching column types in the same order — you can merge them, find overlapping cards, or remove one stack's cards from the other. The big surprise when moving from Relational Algebra to SQL is **duplicates**: basic SQL `SELECT` queries are bags (multisets) that keep duplicates by default, whereas SQL's set operators (`UNION`, `INTERSECT`, `EXCEPT`) suddenly switch back to pure mathematical sets and **remove duplicates** unless you explicitly add `ALL`.

Two SQL query results can be combined with `UNION`, `INTERSECT`, or `EXCEPT` only when they are **union-compatible** (also called **type-compatible** or **set-compatible**):

- Same number of columns (same [[Degree]]).
- Corresponding columns, taken in left-to-right order, share compatible [[Domain]]s / data types.
- Column names do not have to match; the result inherits column names from the first query.

Notice an important foundational rule of SQL tables: in general, an SQL table is **not** required to have a key (though most tables do have one), so input tables can legitimately hold duplicate [[Tuple]]s. In some database systems (such as Oracle), the set-difference keyword is written `MINUS` instead of `EXCEPT`.

```formula
Set Semantics (duplicates eliminated from inputs and result):
  UNION     → A ∪ B     (distinct rows in A or B)
  INTERSECT → A ∩ B     (distinct rows in both A and B)
  EXCEPT    → A − B     (distinct rows in A but not in B)

Bag / Multiset Semantics (let row r appear m times in A, n times in B):
  UNION ALL     → m + n copies
  INTERSECT ALL → min(m, n) copies
  EXCEPT ALL    → max(0, m − n) copies   (proper subtraction)
```

```aside
label: Watch out.
tone: warn
Basic SQL `SELECT` keeps duplicates by default (you must write `SELECT DISTINCT` to remove them). `UNION`, `INTERSECT`, and `EXCEPT` do the **exact opposite**: they eliminate duplicates by default (you must add `ALL` to keep duplicates). Also note that `EXCEPT ALL` uses **proper subtraction** `max(0, m − n)` — a row can never appear a negative number of times if n > m.
```

### Worked Walkthrough 1 — Multiset Operations on `R(A)` and `S(A)`

Suppose two single-column tables `R(A)` and `S(A)` contain duplicates (4 rows each):

| R(A) | S(A) |
| --- | --- |
| a1 | a1 |
| a2 | a2 |
| a2 | a4 |
| a3 | a5 |

Count each value's multiplicity (`m` in `R`, `n` in `S`):

| Value | m (in R) | n (in S) | `UNION ALL` (m + n) | `EXCEPT ALL` (max(0, m − n)) | `INTERSECT ALL` (min(m, n)) |
| --- | --- | --- | --- | --- | --- |
| a1 | 1 | 1 | 2 | 0 | 1 |
| a2 | 2 | 1 | 3 | 1 | 1 |
| a3 | 1 | 0 | 1 | 1 | 0 |
| a4 | 0 | 1 | 1 | 0 | 0 |
| a5 | 0 | 1 | 1 | 0 | 0 |

Resulting tables:

- **`R(A) UNION ALL S(A)`** (8 rows): `a1, a1, a2, a2, a2, a3, a4, a5`
- **`R(A) EXCEPT ALL S(A)`** (2 rows): `a2, a3`
- **`R(A) INTERSECT ALL S(A)`** (2 rows): `a1, a2`

Compare that with plain `UNION` (5 rows: `a1, a2, a3, a4, a5`), `EXCEPT` (1 row: `a3`), and `INTERSECT` (2 rows: `a1, a2`). Notice how `a2` disappears from `R EXCEPT S` under set semantics, because set semantics first collapses the extra `a2` inside `R` before subtracting!

### Worked Walkthrough 2 — `Bag1` and `Bag2`

```schema
name: Bag1
tag: 3 rows (bag)
cols: fruit
apple
apple
orange
```

```schema
name: Bag2
tag: 3 rows (bag)
cols: fruit
apple
orange
orange
```

Multiplicities: `apple` has `(m = 2, n = 1)`, `orange` has `(m = 1, n = 2)`.

- **`(SELECT * FROM Bag1) UNION ALL (SELECT * FROM Bag2);`** → 6 rows: `apple, apple, orange, apple, orange, orange` (`2 + 1 = 3` apples, `1 + 2 = 3` oranges).
- **`(SELECT * FROM Bag1) EXCEPT ALL (SELECT * FROM Bag2);`** → 1 row: `apple` (`max(0, 2 − 1) = 1` apple, `max(0, 1 − 2) = 0` oranges).
- **`(SELECT * FROM Bag1) INTERSECT ALL (SELECT * FROM Bag2);`** → 2 rows: `apple, orange` (`min(2, 1) = 1` apple, `min(1, 2) = 1` orange).

```summary
UNION, INTERSECT, and EXCEPT use set semantics (removing duplicates), while their ALL variants use bag semantics with counts m + n, min(m, n), and max(0, m − n).
```

## 2. Running Schema, Syntax Rules & Two Golden Warnings

Every query in this lecture operates on the classic three-[[Relation]] boating schema:

```schema
name: Sailors
tag: entity
pk: sid
cols: sid: integer | sname: string | rating: integer | age: real
```

```schema
name: Boats
tag: entity
pk: bid
cols: bid: integer | bname: string | color: string
```

```schema
name: Reserves
tag: relationship
pk: sid, bid, day
cols: sid: integer | bid: integer | day: date
```

```figure
id: dbms_composite_fk
caption: Figure 1 — Modeling a composite-key relationship table referencing separate entity tables, just as Reserves(sid, bid, day) links Sailors(sid) and Boats(bid).
```

Before writing a query, lock in these practical SQL syntax rules:

- **Aliases (Tuple Variables):** Writing `FROM Reserves R, Boats B` renames tables to short aliases `R` and `B` inside the query so you can qualify columns like `R.bid = B.bid` cleanly (and instantiate the same table twice in a self-join).
- **Case Sensitivity:**
  - **SQL keywords are case-insensitive:** `FROM`, `from`, `From`, and `fRoM` all mean the exact same thing.
  - **String literals are case-sensitive** in standard SQL: `'Red' ≠ 'red'`, and `'From' ≠ 'from'`. Quoted text like `'From'` is treated as a string value, not an SQL keyword.
  - Standard SQL writes "not equal" as `<>` (many engines also accept `!=`).
- **GATE Exam Focus:** In exam questions, focus on the **logical meaning** of the SQL query rather than minor capitalization quirks (unless a question explicitly tests string matching).
- **Non-Key Warning:** Always check whether a set operator is applied to a key or a non-key [[Attribute]] such as `sname`.

```aside
label: Watch out.
tone: warn
Two golden rules carried straight over from Relational Algebra:
1. **Key vs. Non-Key Attribute:** Applying `UNION`, `INTERSECT`, or `EXCEPT` on a **non-key** Attribute (like `sname`) can silently produce WRONG results — not always, so check carefully!
2. **`AND` is trickier than `OR`:** Never blindly replace English "and" with SQL `AND` on the same attribute in a `WHERE` clause. Always test the idea on a small sample table.
```

```figure
id: keys_hierarchy
caption: Figure 2 — Primary Keys uniquely identify rows, which is why set operations on sid or bid stay sound while INTERSECT and EXCEPT on non-key sname can misfire.
```

```summary
SQL keywords are case-insensitive while string values are case-sensitive, and every set operation must be checked for key vs. non-key attributes and duplicate handling.
```

## 3. "OR" Queries with `UNION` (`Q5`, `Q5'`, `Q20`)

Intuitively, "reserved a red **or** a green boat" means a sailor qualifies if **at least one** reservation matches red, or **at least one** matches green. Because each row only needs to pass one condition on its own, both `OR` in `WHERE` and `UNION` work cleanly — the only difference is whether duplicate `sid`s survive.

### `Q5` — Find the `sid`s of sailors who have reserved a red or a green boat

Four ways to write this query:

- **`Q1` (`UNION` — no duplicates):**
```sql
SELECT R.sid
FROM   Reserves R, Boats B
WHERE  R.bid = B.bid AND B.color = 'red'
UNION
SELECT R.sid
FROM   Reserves R, Boats B
WHERE  R.bid = B.bid AND B.color = 'green'
```

- **`Q2` (`UNION ALL` — retains duplicates):**
```sql
SELECT R.sid
FROM   Reserves R, Boats B
WHERE  R.bid = B.bid AND B.color = 'red'
UNION ALL
SELECT R.sid
FROM   Reserves R, Boats B
WHERE  R.bid = B.bid AND B.color = 'green'
```

- **`Q3` (`SELECT DISTINCT` with `OR` — no duplicates):**
```sql
SELECT DISTINCT R.sid
FROM   Reserves R, Boats B
WHERE  R.bid = B.bid AND (B.color = 'red' OR B.color = 'green')
```

- **`Q4` (`SELECT` with `OR`, no `DISTINCT` — retains duplicates):**
```sql
SELECT R.sid
FROM   Reserves R, Boats B
WHERE  R.bid = B.bid AND (B.color = 'red' OR B.color = 'green')
```

**Duplicate Equivalence Rule:** Assuming no [[NULL]] values — and because `bid` is the [[Primary Key]] of `Boats`, so no single boat is both `'red'` and `'green'` — the two branches are disjoint on every `(R, B)` pair:

- **`Q1 ≡ Q3`** (both produce a **set** — zero duplicates)
- **`Q2 ≡ Q4`** (both produce the **exact same bag** — exact same tuple multiplicity)

Check why `Q2 ≡ Q4`: if sailor `s1` reserved red boat `b1` twice and green boat `b2` once, `Q2` outputs `s1` `2 + 1 = 3` times (`UNION ALL`), and `Q4` also matches 3 joined rows and outputs `s1` 3 times. (If a single row could satisfy both sides of an `OR`, `UNION ALL` would count that row twice while `OR` would count it once — the key `bid` prevents that here.)

### `Q5'` — Find the names (`sname`) of sailors who have reserved a red or a green boat

```sql
SELECT S.sname
FROM   Sailors S, Reserves R, Boats B
WHERE  S.sid = R.sid AND R.bid = B.bid AND B.color = 'red'
UNION
SELECT S2.sname
FROM   Sailors S2, Boats B2, Reserves R2
WHERE  S2.sid = R2.sid AND R2.bid = B2.bid AND B2.color = 'green'
```

Even though `sname` is **not** a key of `Sailors`, `Qred(sname) UNION Qgreen(sname)` is **still logically correct** for finding distinct names! Logical OR distributes cleanly across people: a name belongs to "some sailor who reserved red or green" if and only if it belongs to "some sailor who reserved red" OR "some sailor who reserved green."

- For **distinct** names: use `UNION` (or `SELECT DISTINCT S.sname ... (B.color = 'red' OR B.color = 'green')`).
- For **bag** names (duplicates kept): use `UNION ALL` (or `SELECT S.sname ... (B.color = 'red' OR B.color = 'green')`).

### `Q20` — Find all `sid`s of sailors who have a rating of 10 or have reserved boat 104

Here the two branches read from **different** tables (`Sailors` vs. `Reserves`), yet both project a single `integer` column (`sid`), so the outputs are union-compatible:

```sql
SELECT S.sid
FROM   Sailors S
WHERE  S.rating = 10
UNION
SELECT R.sid
FROM   Reserves R
WHERE  R.bid = 104
```

We do **not** need to join `Sailors` in the second branch because `Reserves` already stores `sid` (and if `R.sid` is a [[Foreign Key]] referencing `Sailors.sid`, every `sid` in `Reserves` is a valid sailor). Also note: joining `Sailors` and `Reserves` in a single `WHERE S.rating = 10 OR R.bid = 104` query would wrongly drop rating-10 sailors who have zero reservations!

```aside
label: Note
In one handwritten lecture sketch, the boat ID was written as `103` instead of `104`. Every printed problem statement for `Q20` asks for boat `104`.
```

```summary
For "red or green" queries, Q1 (UNION) ≡ Q3 (DISTINCT + OR) and Q2 (UNION ALL) ≡ Q4 (OR without DISTINCT) when no NULLs exist and bid is a key of Boats; UNION even stays sound on non-key sname.
```

## 4. "AND" Queries, `INTERSECT`, Self-Joins & the Non-Key Bug (`Q6`, `Q6'`)

Imagine checking reservations one row at a time with a magnifying glass: "Is this single boat red AND green at the same time?" Each boat has one unique `bid` and therefore one color. A sailor reserves *both* colors across **two separate rows**, not on one row.

### `Q6` — Find the `sid`s of sailors who have reserved both a red and a green boat

**Wrong Attempt (Naive `OR → AND` swap):**
```sql
SELECT R.sid
FROM   Reserves R, Boats B
WHERE  R.bid = B.bid AND B.color = 'red' AND B.color = 'green'
```
Because `bid` is the [[Primary Key]] of `Boats`, every boat has a single color. The `WHERE` predicate runs on **one joined tuple at a time**, so `B.color = 'red' AND B.color = 'green'` is FALSE on every row — the query returns the **empty relation** (`∅`).

**Contrast — When `AND` IS Safe:** `AND` works directly when testing **different** attributes of the same row, for example finding sailors whose `rating > 7` AND `age < 60`:
```sql
SELECT *
FROM   Sailors
WHERE  (rating > 7) AND (age < 60)
```
Here a single sailor row carries both a `rating` and an `age`.

**Correct Method 1 — `INTERSECT` (clean and readable, safe because `sid` is a key):**
```sql
SELECT R.sid
FROM   Reserves R, Boats B
WHERE  R.bid = B.bid AND B.color = 'red'
INTERSECT
SELECT R2.sid
FROM   Reserves R2, Boats B2
WHERE  R2.bid = B2.bid AND B2.color = 'green'
```

**Correct Method 2 — Self-Join (pairs two reservations for the same `sid`):**
```sql
SELECT R1.sid
FROM   Boats B1, Reserves R1, Boats B2, Reserves R2
WHERE  R1.sid = R2.sid
       AND R1.bid = B1.bid
       AND R2.bid = B2.bid
       AND (B1.color = 'red' AND B2.color = 'green')
```
Here `(R1, B1)` proves the sailor reserved a red boat, and `(R2, B2)` proves the **same** sailor (`R1.sid = R2.sid`) reserved a green boat. To return `sname` safely via self-join, join a 5th table `Sailors S` with `S.sid = R1.sid AND S.sid = R2.sid`:
```sql
SELECT S.sname
FROM   Sailors S, Reserves R1, Boats B1, Reserves R2, Boats B2
WHERE  S.sid = R1.sid AND R1.bid = B1.bid
       AND S.sid = R2.sid AND R2.bid = B2.bid
       AND B1.color = 'red' AND B2.color = 'green'
```

### `Q6'` — Find the names (`sname`) of sailors who have reserved both a red and a green boat

**The Non-Key `INTERSECT` Trap:** What happens if we replace `R.sid` with `S.sname` inside `INTERSECT`?
```sql
SELECT S.sname
FROM   Sailors S, Reserves R, Boats B
WHERE  S.sid = R.sid AND R.bid = B.bid AND B.color = 'red'
INTERSECT
SELECT S2.sname
FROM   Sailors S2, Reserves R2, Boats B2
WHERE  S2.sid = R2.sid AND R2.bid = B2.bid AND B2.color = 'green'
```
It produces a **WRONG result** whenever two different sailors share the same name!

**Walkthrough — The "Baburao" Counterexample:**

| Sailors (sid, sname) | Boats (bid, color) | Reserves (sid, bid) |
| --- | --- | --- |
| (s1, Baburao) | (b1, red) | (s1, b1) |
| (s2, Baburao) | (b2, green) | (s2, b2) |

- Red query outputs: `{Baburao}` (because `s1` reserved `b1`, which is red).
- Green query outputs: `{Baburao}` (because `s2` reserved `b2`, which is green).
- `INTERSECT` outputs: **`{Baburao}`** — even though **no individual sailor** reserved both red and green! (Similarly, two sailors both named `Horatio` trigger the same bug.)

```aside
label: Watch out.
tone: warn
For `Q6'`, the issue is a **wrong result** (false positive from a non-key Attribute), which is far more dangerous than merely getting duplicate rows. Fix it with the 5-table self-join (`S, R1, B1, R2, B2`) tied by `sid`, or with a nested query on `sid`.
```

```summary
Never swap OR for AND on the same attribute in a single-row WHERE clause; use INTERSECT on a key (sid) or a self-join, because INTERSECT on non-key sname gives false positives when two sailors share a name.
```

## 5. Negation & Set-Difference Queries with `EXCEPT` (`Q19`, `Q19'`, Practice Q3)

In SQL, `<>` ("not equal") only inspects **one reservation row at a time**. Think of inspecting a sailor's receipt stack: finding one receipt for a green boat does **not** prove the sailor has zero receipts for red boats. Negating a condition across *all* of a sailor's reservations requires set difference (`EXCEPT`).

### `Q19` — Find the `sid`s of all sailors who have reserved red boats but not green boats

**Wrong Attempt (`color = 'red' AND color <> 'green'`):**
```sql
SELECT R.sid
FROM   Reserves R, Boats B
WHERE  R.bid = B.bid AND (B.color = 'red') AND (B.color <> 'green')
```
Since `'red'` is already not equal to `'green'`, `B.color <> 'green'` is completely redundant. Every red-boat row passes both tests, so this query simply returns **all `sid`s who booked some red boat — whether or not they also booked a green boat**.

Test it with sailor `a` reserving both `b1 (red)` and `b2 (green)`:
- On joined row `(a, b1, red)`: `color = 'red'` is TRUE **and** `color <> 'green'` is TRUE → `a` is wrongly output.
- The query never inspects `a`'s other row `(a, b2, green)` to disqualify `a`.

**Correct Query (`EXCEPT` on key `sid`):**
```sql
SELECT R.sid
FROM   Boats B, Reserves R
WHERE  R.bid = B.bid AND B.color = 'red'
EXCEPT
SELECT R2.sid
FROM   Boats B2, Reserves R2
WHERE  R2.bid = B2.bid AND B2.color = 'green'
```
We do not even need `Sailors` in either branch because `Reserves` already carries `sid`. (Including `Sailors S` with `S.sid = R.sid` gives the same result.)

Also note why `EXCEPT ALL` would fail here: if a sailor reserved **2 red boats** and **1 green boat**, `EXCEPT ALL` computes `2 − 1 = 1` and wrongly leaves that sailor in the result!

### `Q19'` — Find the names (`sname`) of all sailors who have reserved red boats but not green boats

```sql
SELECT S.sname
FROM   Sailors S, Reserves R, Boats B
WHERE  S.sid = R.sid AND R.bid = B.bid AND B.color = 'red'
EXCEPT
SELECT S2.sname
FROM   Sailors S2, Reserves R2, Boats B2
WHERE  S2.sid = R2.sid AND R2.bid = B2.bid AND B2.color = 'green'
```

Just like `INTERSECT`, **`EXCEPT` fails on non-key `sname`**!

**Counterexample:** Two sailors share the same name `Baburao`:
- `s1` (`Baburao`) reserved a red boat (`b1`), and **no** green boat → `s1`'s name **should** be in the output.
- `s2` (`Baburao`) reserved a green boat (`b2`).

Now run `Qred(sname) EXCEPT Qgreen(sname)`:
- `Qred` = `{Baburao}`, `Qgreen` = `{Baburao}`.
- `EXCEPT` subtracts `Baburao` and outputs **`∅`** (empty) — falsely erasing `s1`!

### Practice Q3 — Find all sailors who have **not** reserved a red boat

**Wrong Attempt (`color <> 'red'`):**
```sql
SELECT R.sid
FROM   Reserves R, Boats B
WHERE  R.bid = B.bid AND B.color <> 'red'
```
What does this query **actually** return? *"All `sid`s who reserved **at least one non-red boat** — regardless of whether they also reserved a red boat."*

Walk through the exact 7 joined `(sid, color)` rows from the lecture instance:

| Joined (sid, color) | `color <> 'red'`? | Should be in output? |
| --- | --- | --- |
| a — Red | No | No (reserved red) |
| a — Green | **Yes ✓** | **No** (false positive) |
| a — Yellow | **Yes ✓** | **No** (false positive) |
| b — Red | No | No (reserved red) |
| c — Yellow | **Yes ✓** | Yes |
| d — Red | No | No (reserved red) |
| d — Yellow | **Yes ✓** | **No** (false positive) |

The buggy query outputs `[a, a, c, d]` — wrongly including `a` (twice!) and `d` even though both reserved red boats.

**Crucial Universal-Set Choice (`Sailors` vs. `Reserves`):**
- `(All sid in Sailors) − (sid who reserved red)` → **CORRECT:** includes sailors who booked non-red boats **AND** sailors who never booked *any* boat at all.
- `(All sid in Reserves) − (sid who reserved red)` → **INCOMPLETE:** only returns sailors who did not reserve red **but booked at least one boat** (drops sailors with zero reservations).

**Correct Query:**
```sql
SELECT S.sid
FROM   Sailors S
EXCEPT
SELECT R.sid
FROM   Boats B, Reserves R
WHERE  R.bid = B.bid AND B.color = 'red'
```

```summary
Never use color <> 'red' to mean "has not reserved a red boat"; subtract the red-boat sid set from Sailors (not Reserves, so zero-booking sailors are kept), and never run EXCEPT on non-key sname.
```

## 6. Basic Queries & Self-Joins for Pair Comparisons (`PQ1`, `PQ2`, `PQ4`, `PQ5`)

### Practice Q1 — Find the names of all sailors over 50 years old

```sql
SELECT S.sname
FROM   Sailors S
WHERE  S.age > 50
```
Only `Sailors` is needed. Use strict `>` ("over 50"), not `>=`, and do not join `Reserves` (otherwise sailors over 50 with zero reservations disappear).

### Practice Q2 — Find the names (or `bid`s) of all boats reserved at least once

```sql
SELECT DISTINCT B.bname
FROM   Boats B, Reserves R
WHERE  R.bid = B.bid
```
Joining `Boats` and `Reserves` matches every boat that appears in at least one reservation; `DISTINCT` collapses repeat entries for boats booked multiple times. (For the `bid`-only variant sketched on an earlier slide, `SELECT DISTINCT R.bid FROM Reserves R` suffices without joining `Boats`.)

### Self-Joins — Comparing Pairs from the Same Table

Whenever a question asks for **pairs of items from the same table**, picture placing two identical copies of that table side by side (`B1` and `B2`, or `S1` and `S2`) and pairing rows across them using a **self-join** — a filtered [[Cartesian Product]] of a [[Relation]] with itself.

### Practice Q4 — Find all distinct pairs of same-color boats (different boats of same color)

Suppose `Boats` has:
- `b1 — Red`, `b2 — Red`
- `b3 — Yellow`, `b4 — Yellow`, `b5 — Yellow`

We want each unordered pair of **distinct** same-color boats **once**:
- Keep: `(b1, b2)`, `(b3, b4)`, `(b3, b5)`, `(b4, b5)` (4 pairs)
- Reject: `(b2, b1)`, `(b4, b3)` (mirror duplicates), `(b1, b1)` (self-pairs)

Compare all four comparison operators on `B1.bid` vs. `B2.bid` (together with `B1.color = B2.color`):

| Condition | Self-pairs `(b1, b1)`? | Mirror pairs `(b1, b2)` & `(b2, b1)`? | Row count (2 Red, 3 Yellow) | Result |
| --- | --- | --- | --- | --- |
| `B1.bid < B2.bid` | Excluded | One order only | `1 + 3 = 4` | **Correct ✓** |
| `B1.bid <= B2.bid` | **Included** | One order only | `4 + 5 = 9` | Wrong (adds self-pairs) |
| `B1.bid <> B2.bid` | Excluded | **Both orders** | `2 + 6 = 8` | Wrong (double-counts) |
| `B1.bid > B2.bid` | Excluded | One order only | `1 + 3 = 4` | **Correct ✓** (reversed order) |
| *(no bid filter)* | **Included** | **Both orders** | `2² + 3² = 13` | Wrong (all pairs) |

**Correct Query:**
```sql
SELECT B1.bname, B2.bname
FROM   Boats B1, Boats B2
WHERE  B1.color = B2.color
       AND B1.bid < B2.bid
```

```aside
label: Watch out.
tone: warn
Because the `SELECT` clause projects `bname` (not `bid`), two different boats with the same color and identical `bname` would still print a repeated name pair — if you need guaranteed distinct boat identities, project `B1.bid, B2.bid`.
```

### Practice Q5 — Find all pairs of sailor names in which the older sailor has a lower rating

Map the two copies of `Sailors` to roles: `S1` is the **older** sailor (`a`), and `S2` is the **younger** sailor (`b`).
Conditions: `Age(a) > Age(b)` AND `Rating(a) < Rating(b)`.

```sql
SELECT S1.sname, S2.sname
FROM   Sailors S1, Sailors S2
WHERE  S1.age > S2.age
       AND S1.rating < S2.rating
```

Why is no extra `S1.sid <> S2.sid` needed? Because `S1.age > S2.age` is a **strict** inequality — a sailor cannot be strictly older than themselves (no self-pairs), and if `(a, b)` matches, `(b, a)` automatically fails `S2.age > S1.age` (no mirror pairs). Do **not** add `S1.sid < S2.sid` either, since that would wrongly drop valid pairs where the older sailor has a larger `sid`.

```summary
Use a strict inequality (< or >) on the Primary Key (or on the compared attribute like age) inside a self-join to eliminate both self-pairs and mirror-duplicate pairs in one stroke.
```
