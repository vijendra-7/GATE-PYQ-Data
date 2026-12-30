## 1. Set vs. Bag Operations & Compatibility

Two query outputs can be combined with `UNION`, `INTERSECT`, or `EXCEPT` (called `MINUS` in Oracle and some systems) only when **union-compatible** (same column count / [[Degree]]; corresponding columns in left-to-right order share compatible [[Domain]]s / types). SQL tables need not have a key, so input tables may contain duplicate [[Tuple]]s.

| Operator | Semantics | Copy Count (`m` in A, `n` in B) | Notes |
| --- | --- | --- | --- |
| `UNION` | Set (`A ∪ B`) | `1` if `m + n > 0`, else `0` | Eliminates duplicates |
| `INTERSECT` | Set (`A ∩ B`) | `1` if `min(m, n) > 0`, else `0` | Eliminates duplicates |
| `EXCEPT` | Set (`A − B`) | `1` if `m > 0` and `n = 0`, else `0` | Eliminates duplicates (`MINUS` in Oracle) |
| `UNION ALL` | Bag | `m + n` | Retains all duplicates |
| `INTERSECT ALL` | Bag | `min(m, n)` | Retains shared multiplicity |
| `EXCEPT ALL` | Bag | `max(0, m − n)` | Proper subtraction (monus) |

**Reference Examples:**
- `R(A) = [a1, a2, a2, a3]`, `S(A) = [a1, a2, a4, a5]`:
  - `UNION ALL` (8 rows): `[a1, a1, a2, a2, a2, a3, a4, a5]`
  - `EXCEPT ALL` (2 rows): `[a2, a3]`
  - `INTERSECT ALL` (2 rows): `[a1, a2]`
- `Bag1 = [apple, apple, orange]`, `Bag2 = [apple, orange, orange]`:
  - `UNION ALL` (6 rows): 3 apples, 3 oranges
  - `EXCEPT ALL` (1 row): `[apple]`
  - `INTERSECT ALL` (2 rows): `[apple, orange]`

```aside
label: Watch out.
tone: warn
Basic `SELECT` **keeps** duplicates by default (unless `DISTINCT` is added), whereas `UNION`, `INTERSECT`, and `EXCEPT` **remove** duplicates by default (unless `ALL` is added).
```

```summary
Set operators deduplicate by default; ALL variants preserve multiplicity via m + n, min(m, n), and max(0, m − n).
```

## 2. Schema, Syntax & Core Safety Rules

Schema used across all examples:
- `Sailors(`**`sid`**`: integer, sname: string, rating: integer, age: real)`
- `Boats(`**`bid`**`: integer, bname: string, color: string)`
- `Reserves(`**`sid`**`: integer,` **`bid`**`: integer,` **`day`**`: date)`

**Syntax quick checks:**
- SQL keywords are **case-insensitive** (`FROM = from = From`).
- String literals are **case-sensitive** (`'Red' ≠ 'red'`, `'From' ≠ 'from'`).
- Standard SQL inequality is `<>` (some systems also allow `!=`).
- Table aliases (`Reserves R, Boats B`) rename [[Relation]]s inside a query.

```figure
id: keys_hierarchy
caption: Figure 1 — Using a Primary Key (sid/bid) keeps INTERSECT and EXCEPT exact; using a non-key attribute (sname) introduces false positives and false negatives.
```

**Non-Key Safety Matrix (Sailors schema):**

| Operation on `sname` (non-key) | Safe? | Why |
| --- | --- | --- |
| `Qred UNION Qgreen` | **Yes** (distinct names) | OR distributes safely across names sharing sailors |
| `Qred INTERSECT Qgreen` | **NO** | False positive: `s1` (`Baburao`) books red, `s2` (`Baburao`) books green → outputs `Baburao` |
| `Qred EXCEPT Qgreen` | **NO** | False negative: `s1` (`Baburao`) books red only, `s2` (`Baburao`) books green → drops `Baburao` |

```summary
Always check whether set operations act on a Primary Key or a non-key attribute before trusting INTERSECT or EXCEPT.
```

## 3. Core Query Patterns (`Q5`–`Q20`, `PQ1`–`PQ3`)

| Query Goal | Pattern | Common Wrong Query & Why |
| --- | --- | --- |
| Red **or** green (`sid`) — `Q5` | `Qred UNION Qgreen` (≡ `DISTINCT` + `OR`) or `UNION ALL` (≡ `OR` without `DISTINCT`) | Assumes no [[NULL]]s and `bid` is PK of `Boats` |
| Red **and** green (`sid`) — `Q6` | `Qred INTERSECT Qgreen` **or** 4-table self-join `R1, B1, R2, B2` (`R1.sid = R2.sid`) | `color = 'red' AND color = 'green'` → always empty (one row cannot have two colors) |
| Red **and** green (`sname`) — `Q6'` | 5-table self-join `S, R1, B1, R2, B2` (`S.sid = R1.sid = R2.sid`) or nested query on `sid` | `Qred(sname) INTERSECT Qgreen(sname)` → `Baburao`/`Horatio` false positive |
| Red **but not** green (`sid`) — `Q19` | `Qred(sid) EXCEPT Qgreen(sid)` (`Sailors` unnecessary) | `color = 'red' AND color <> 'green'` → returns all red-bookers; `EXCEPT ALL` fails if 2 red & 1 green |
| Rating 10 **or** boat 104 — `Q20` | `Sailors WHERE rating = 10 UNION Reserves WHERE bid = 104` | Inner-joining `Sailors` and `Reserves` drops rating-10 sailors with zero bookings |
| Sailors over 50 (`sname`) — `PQ1` | `SELECT S.sname FROM Sailors S WHERE S.age > 50` | `>= 50` includes age 50; joining `Reserves` drops zero-booking sailors |
| Boats booked ≥ 1 time — `PQ2` | `SELECT DISTINCT B.bname FROM Boats B, Reserves R WHERE R.bid = B.bid` | Dropping `DISTINCT` repeats names; for `bid` only, use `SELECT DISTINCT R.bid FROM Reserves R` |
| Not reserved a red boat — `PQ3` | `(SELECT sid FROM Sailors) EXCEPT Qred(sid)` | `color <> 'red'` → ≥1 non-red boat; `Reserves EXCEPT Qred` drops zero-booking sailors |

```quiz
q: Using Sailors(sid, sname, rating, age), Boats(bid, bname, color), and Reserves(sid, bid, day), what does `SELECT R.sid FROM Reserves R, Boats B WHERE R.bid = B.bid AND B.color <> 'red'` return?
a | Sailors who have never reserved a red boat | Wrong — it misses zero-booking sailors and includes sailors who booked both red and non-red boats.
*b | Sailors who reserved at least one non-red boat (whether or not they also reserved a red boat) | Correct! WHERE checks one joined row at a time.
c | Sailors who reserved only red boats | Wrong — red rows fail color <> 'red'.
d | Always the empty relation | Wrong — any non-red reservation matches.
explain: The WHERE condition evaluates each joined tuple individually. If sailor a reserves both b1 (red) and b2 (green), the row (a, b2, green) passes B.color <> 'red', so a is returned even though a reserved red.
- To exclude every sailor who ever reserved red (while keeping sailors with zero bookings), use `(SELECT S.sid FROM Sailors S) EXCEPT (SELECT R.sid FROM Boats B, Reserves R WHERE R.bid = B.bid AND B.color = 'red')`.
trap: Using Reserves instead of Sailors on the left of EXCEPT silently drops sailors who have never reserved any boat.
```

```summary
Use UNION for OR, INTERSECT or self-join for same-entity AND, and EXCEPT from the true universal set for negation.
```

## 4. Self-Join Patterns & Pair Comparisons (`PQ4`, `PQ5`)

When pairing rows inside one [[Relation]], join two aliases (`B1, B2` or `S1, S2`) and choose the inequality operator carefully:

| Operator (`B1.bid op B2.bid`) | `(b1, b1)` self-pairs | `(b1, b2)` & `(b2, b1)` mirrors | Rows (2 Red, 3 Yellow) | Distinct unordered pairs? |
| --- | --- | --- | --- | --- |
| `<` | No | Only `(b1, b2)` | 4 | **Yes ✓** |
| `>` | No | Only `(b2, b1)` | 4 | **Yes ✓** |
| `<=` | Yes | Only `(b1, b2)` | 9 | No (includes self) |
| `<>` | No | Both orders | 8 | No (double-counted) |
| *(none)* | Yes | Both orders | 13 | No (all `2² + 3²` pairs) |

- **Distinct same-color boats (`PQ4`):** `SELECT B1.bname, B2.bname FROM Boats B1, Boats B2 WHERE B1.color = B2.color AND B1.bid < B2.bid`
- **Older sailor with lower rating (`PQ5`):** `SELECT S1.sname, S2.sname FROM Sailors S1, Sailors S2 WHERE S1.age > S2.age AND S1.rating < S2.rating` (strict `>` prevents both self-pairs and mirror pairs; never add `S1.sid < S2.sid`).

```quiz
q: In `SELECT B1.bid, B2.bid FROM Boats B1, Boats B2 WHERE B1.color = B2.color AND B1.bid <> B2.bid`, if there are 2 red boats (b1, b2) and 3 yellow boats (b3, b4, b5), how many rows are returned?
a | 4 | Wrong — 4 is the count with B1.bid < B2.bid (or B1.bid > B2.bid).
*b | 8 | Correct! <> removes self-pairs but keeps both ordered directions: 2 × 1 + 3 × 2 = 8.
c | 9 | Wrong — 9 is the count with B1.bid <= B2.bid (4 unordered pairs + 5 self-pairs).
d | 13 | Wrong — 13 is the count with no B1.bid comparison at all (2² + 3² = 13).
explain: Using `<>` generates ordered pairs of distinct same-color boats:
- Red (2 boats): `(b1, b2), (b2, b1)` → 2 rows.
- Yellow (3 boats): `(b3, b4), (b4, b3), (b3, b5), (b5, b3), (b4, b5), (b5, b4)` → 6 rows.
- Total = 2 + 6 = 8 rows. Using `<` (or `>`) cuts this in half to 4 unordered pairs.
trap: `<=` gives 4 + 5 = 9 rows (adding 5 self-pairs); omitting the bid comparison entirely gives 2² + 3² = 13 rows.
```

```summary
Strict < or > on the Primary Key (or compared attribute) cleanly eliminates both self-pairs and mirror duplicates in self-joins.
```
