# L16 · SQL Set Operations (Short Note)

Set vs. bag semantics, key traps, negation, and self-joins on Sailors–Boats–Reserves.

- **Union-compatibility:** Same column count ([[Degree]]) and matching column [[Domain]]s/types in order; result takes names from first query; `EXCEPT` is called `MINUS` in Oracle.
- **Set vs. bag default:** Basic `SELECT` keeps duplicates (add `DISTINCT` to drop); `UNION`, `INTERSECT`, `EXCEPT` drop duplicates (add `ALL` to keep).
- **Bag copy counts (`m` in A, `n` in B):** `UNION ALL` → `m + n`; `INTERSECT ALL` → `min(m, n)`; `EXCEPT ALL` → `max(0, m − n)` (proper subtraction).
- **Case sensitivity:** SQL keywords are case-insensitive (`FROM = from`); string literals are case-sensitive (`'Red' ≠ 'red'`); standard inequality is `<>`.
- **`OR` equivalence (`Q5`):** `UNION` ≡ `SELECT DISTINCT ... OR`; `UNION ALL` ≡ `SELECT ... OR` (no [[NULL]]s, disjoint colors via [[Primary Key]] `bid`).
- **Non-key `sname` trap:** `UNION` stays safe for distinct names (`Q5'`), but `INTERSECT` causes false positives (`Baburao`/`Horatio` in `Q6'`) and `EXCEPT` causes false negatives (`Q19'`).
- **Same-attribute `AND` trap (`Q6`):** `color = 'red' AND color = 'green'` returns `∅` (one row tested at a time); use `INTERSECT` on `sid` or self-join `R1, B1, R2, B2` with `R1.sid = R2.sid`.
- **Negation trap (`Q19`, `PQ3`):** `color = 'red' AND color <> 'green'` returns all red-bookers; `color <> 'red'` returns ≥ 1 non-red boat. Always use `(SELECT S.sid FROM Sailors S) EXCEPT Qred` (not `Reserves`).
- **Self-join pair operators (`PQ4`, `PQ5`):** `<` or `>` gives distinct unordered pairs once (4); `<=` adds self-pairs (9); `<>` double-counts mirrors (8); no filter gives all pairs (13). For `S1.age > S2.age AND S1.rating < S2.rating`, do not add `S1.sid < S2.sid`.
