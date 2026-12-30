## 1. Domain, `NOT NULL`, EIC & FK Basics (Q1–Q6)

Complete 1-to-1 practice deck covering **every IC check, `T1`/`T2` action drill, and official PYQ** from Lecture `4` (**18 standalone questions** with full explanations).

```quiz
q: Q1 (P26–27) — For Age INT, which values PASS the Domain IC (assuming no CHECK constraint)?
a | John, 28.33, (29, 52) | Wrong type, non-integer float, and multi-valued non-atomic set ALL violate INT Domain IC!
*b | -50 and 500 | Correct! Domain IC checks data type & atomicity ONLY — range checks require CHECK constraints!
c | 500 only (-50 fails) | INT domain permits negative integers!
d | None of them | Both -50 and 500 are atomic integers.
explain:
- Domain Constraint verifies two things only: (1) value matches data type (integer), and (2) value is atomic (single, indivisible).
- 'John' fails type, 28.33 fails integer type, and (29, 52) fails atomicity (multi-valued).
- Both -50 and 500 are valid atomic integers — enforcing "Age > 0" or "Age < 150" requires an extra CHECK/range constraint.
```

```quiz
q: Q2 (P47) — Table has composite PRIMARY KEY (A, B). Which tuples violate Entity Integrity (EIC)?
a | (NULL, NULL) only | Partial NULLs are forbidden in a composite PK too!
b | (NULL, 2) only | Full NULL violates EIC as well!
*c | Both (NULL, 2) AND (NULL, NULL) | Correct! NO attribute participating in a Primary Key may hold NULL.
d | Neither violates EIC | EIC forbids NULL in every PK attribute.
explain:
- Entity Integrity Constraint states that NO primary-key attribute may hold NULL.
- For composite PRIMARY KEY (A, B), inserting (NULL, 2), (1, NULL), OR (NULL, NULL) all violate EIC.
trap: Nullable UNIQUE candidate keys DO allow NULL — EIC applies strictly to Primary Keys!
```

```quiz
q: Q3 (P77–78) — Self-referencing IISc(Sid PK, Status, Advisor FK→Sid) has Sid ∈ {1,2,3,4,5,6} (Senior rows have Advisor = NULL). Which statement is TRUE?
a | Adding (7, fresher, 8) is valid if Status = fresher | Missing Sid = 8 in parent column violates FK!
*b | Senior rows with Advisor = NULL are legal; inserting a row with Advisor = 7 (absent from Sid) violates FK | Correct! Foreign keys allow NULL, while non-NULL values must exist in Sid.
c | Advisor = NULL violates FK | Top-level rows (like CEO Super_ssn = NULL) are totally legal!
d | Self-referencing FKs are illegal in SQL | Self-referencing FKs are completely valid in SQL!
explain:
- On slides P77–78, existing rows have Sid ∈ {1, 2, 3, 4, 5, 6}, with senior rows having Advisor = NULL (completely legal).
- Inserting a fresher whose Advisor = 7 (not present in Sid) immediately violates Referential Integrity!
```

```quiz
q: Q4 (P83–86) — Cyclic FKs: R(C) → S(F) and S(E) → R(A). Which statement is TRUE?
a | Illegal — creates an infinite cycle | Cyclic FKs are allowed in relational schemas!
*b | Legal — Parent/Child is defined per FK's point of view | Correct! For R(C)→S(F), R is child/S is parent; for S(E)→R(A), S is child/R is parent!
c | A table may have at most 1 FK | A table may have 0 or more FKs (e.g., EMPLOYEE has Super_ssn and Dno).
d | Both FKs must be named identically | FK and referenced attribute names can differ!
explain:
- A table can hold 0, 1, or multiple FKs, including self-referencing and mutually cyclic FKs across tables.
- "Parent (referenced)" vs "Child (referencing)" is ALWAYS relative to a specific FK constraint — never a fixed global label on a table.
```

```quiz
q: Q5 (P90–91) — Composite FK R(B, C) → S(D, E). S has (1, 3, _, _) and (2, 2, _, _). Does inserting R(_, 1, 2) violate Referential Integrity?
a | No — 1 appears in S.D and 2 appears in S.E | Values split across DIFFERENT tuples do NOT satisfy a composite FK!
*b | Yes — (1, 2) does not exist in the SAME tuple of S | Correct! Composite FK values must match together inside a single parent row.
c | Only if B or C is NULL | Partial NULLs actually skip MATCH SIMPLE checking in SQL!
d | Legal because names differ | Different names are fine, but the tuple pair (1, 2) is missing from S.
explain:
- Composite FK (B, C) REFERENCES S(D, E) requires a single row s ∈ S where BOTH s[D] = 1 AND s[E] = 2 simultaneously.
- Row 1 has (1, 3) and Row 2 has (2, 2) — neither row equals (1, 2) ⇒ Referential Integrity violation!
trap: Contrast with 2 separate FKs (B→D and C→E), which DO check columns independently across rows!
```

```quiz
q: Q6 (P111) — Is FOREIGN KEY (B, C) REFERENCES S(D) valid SQL?
a | Valid if both B and C match dom(D) | Arity mismatch — 2 attributes cannot reference 1 attribute!
*b | Invalid (arity mismatch) | Correct! Number of FK attributes must equal number of referenced attributes.
c | Valid if D is Primary Key | PK status cannot fix mismatched column counts.
d | Valid if C is NULL | Schema definition itself is illegal before any data is inserted.
explain:
- Referencing a 1-attribute column S(D) with a 2-attribute composite FK (B, C) is syntactically/semantically invalid ("nonsense").
- Both sides must have identical arity AND matching positional domains: dom(B)=dom(D), dom(C)=dom(E).
```

## 2. `T1` & `T2` Referential Action Drills (Q7–Q14)

Shared state (`T1.Q` is FK referencing `T2.R` [PK]):
`T1(P, Q)`: `(2,2), (3,8), (7,3), (5,8), (6,9), (8,5), (9,8)` · `T2(R, S)`: `(2,2), (8,3), (3,2), (9,7), (5,7), (7,2)`.
*(Note: `T2(8,3)` is referenced by 3 rows: `(3,8), (5,8), (9,8)`. `T2(7,2)` is **unreferenced**!)*

```quiz
q: Q7 (P124) — Insert (10, 20) into Parent T2. Result?
*a | Allowed — no FK or PK violation | Correct! Parent INSERT can never violate FK IC, and R=10 is new!
b | FK violation (10 missing from T1.Q) | Direction is T1.Q → T2.R, NOT T2.R → T1.Q!
c | PK violation | R = 10 does not exist in T2 yet.
d | Rejected by NO ACTION | NO ACTION applies only to violating DELETE/UPDATE on parent.
explain:
- Inserting a brand-new row into the Parent (Referenced) table T2 can NEVER violate Referential Integrity.
- Check PK IC on T2.R: 10 ∉ {2, 8, 3, 9, 5, 7} ⇒ PK IC also passes ⇒ Allowed!
```

```quiz
q: Q8 (P125) — Insert (7, 3) into Parent T2. Which constraint (if any) is violated?
a | Referential Integrity (FK IC) | Parent INSERT can NEVER violate FK IC!
*b | Primary Key IC only (NOT FK IC!) | Correct! R = 7 already exists in T2(7, 2).
c | Domain IC | Both 7 and 3 are integers.
d | No violation — allowed | Duplicate PK value R = 7 violates T2's Primary Key constraint.
explain:
- Parent T2 already contains tuple (7, 2) with PK R = 7.
- Inserting (7, 3) violates Primary Key IC (duplicate key 7) — it does NOT violate Referential Integrity (FK IC)!
trap: Don't lump every rejected parent operation into "FK violation."
```

```quiz
q: Q9 (P127) — Delete (8, 3) from Parent T2 under default NO ACTION policy. Result?
a | Allowed — (8, 3) has no children | 3 rows in T1 reference Q = 8: (3,8), (5,8), (9,8)!
*b | FK violation — deletion rejected | Correct! NO ACTION (default) disallows deleting a referenced parent row.
c | Deletes (3,8), (5,8), (9,8) automatically | That requires ON DELETE CASCADE, not NO ACTION.
d | Sets Q = NULL in T1 | That requires ON DELETE SET NULL, not NO ACTION.
explain:
- Deleting (8, 3) removes R = 8 from T2.
- Scanning child T1 for Q = 8 finds 3 referencing tuples: (3, 8), (5, 8), and (9, 8).
- Under default NO ACTION, the DBMS rejects the delete to preserve Referential Integrity.
```

```quiz
q: Q10 (P128–129) — Delete (7, 2) OR Update (7, 2) → (10, 3) in Parent T2. Result?
*a | Both allowed — zero FK violation (R = 7 is unreferenced!) | Correct! No row in T1 has Q = 7, so removing/changing 7 breaks nothing.
b | Both rejected under NO ACTION | Only referenced parent rows trigger a violation!
c | Delete allowed, Update rejected | Neither breaks any row in T1.
d | Both cascade to T1(7, 3) | (7, 3) has P = 7, Q = 3 — the FK column is Q, NOT P!
explain:
- Check child T1's FK column Q values: {2, 8, 3, 9, 5}. Value 7 does NOT appear in T1.Q!
- (Row (7, 3) has P = 7, not Q = 7 — never confuse non-FK columns with the FK!)
- Therefore deleting (7, 2) or updating (7, 2) → (10, 3) causes ZERO FK violation and succeeds immediately.
```

```quiz
q: Q11 (P130) — Update T2: (8, 3) → (10, 3) under NO ACTION. Result?
a | Allowed — S stayed 3 | The referenced key column R changed from 8 to 10!
*b | FK violation — update rejected | Correct! 3 child rows in T1 still reference R = 8.
c | Updates T1.Q to 10 | That requires ON UPDATE CASCADE, not NO ACTION.
d | Sets T1.Q to NULL | That requires ON UPDATE SET NULL, not NO ACTION.
explain:
- Referenced PK column R changes from 8 → 10, leaving T1 rows (3,8), (5,8), (9,8) dangling!
- Under default NO ACTION, the update is rejected.
```

```quiz
q: Q12 (P132–135) — Delete (8, 3) from T2 with ON DELETE CASCADE (then delete (7, 2)). Result?
*a | Deleting (8,3) cascades to delete (3,8), (5,8), (9,8); deleting (7,2) affects 0 rows in T1 | Correct! CASCADE fires ONLY for referenced parent rows.
b | Deletes all rows in T1 | Only rows referencing Q = 8 are deleted.
c | Deleting (7,2) deletes T1(7,3) | T1(7,3) has P=7, Q=3 (FK is Q, not P!).
d | Rejects deleting (8,3) | ON DELETE CASCADE deletes matching child rows instead of rejecting.
explain:
- Deleting (8, 3) triggers CASCADE on every T1 tuple with Q = 8: removes (3, 8), (5, 8), and (9, 8) (ripple effect).
- Deleting (7, 2) causes NO violation (no T1 row has Q = 7) ⇒ removes (7, 2) only; T1 is untouched.
```

```quiz
q: Q13 (P136) — Update T2: (8, 3) → (10, 4) with ON UPDATE CASCADE. What do T1's matching rows become?
a | (3, 4), (5, 4), (9, 4) | Trap! T1.Q references T2.R (new value 10), NOT T2.S (4)!
*b | (3, 10), (5, 10), (9, 10) | Correct! CASCADE copies the referenced column's new value (10) into T1.Q.
c | (3, NULL), (5, NULL), (9, NULL) | That is ON UPDATE SET NULL, not CASCADE.
d | Unchanged — rejected | ON UPDATE CASCADE updates child rows automatically.
explain:
- FK T1.Q references T2.R (first column of T2).
- When (8, 3) updates to (10, 4), T2.R changes from 8 → 10 (while T2.S = 4 is unrelated).
- Therefore (3, 8), (5, 8), (9, 8) update to (3, 10), (5, 10), (9, 10)!
```

```quiz
q: Q14 (P139–141) — On T2: (8, 3) deleted with ON DELETE SET DEFAULT (15), vs updated (8, 3)→(10, 4) with ON UPDATE SET NULL. What happens to T1's 3 rows?
*a | SET DEFAULT sets Q = 15 (caveat: 15 must exist in T2.R in real SQL!); SET NULL sets Q = NULL | Correct! Both replace dangling Q = 8 without deleting the child rows!
b | Both delete the 3 rows from T1 | Deleting child rows is CASCADE, not SET DEFAULT / SET NULL.
c | SET NULL rejects the update | NULL is legal in a nullable FK column!
d | SET DEFAULT always works even if 15 is absent from T2.R | Real SQL rejects the default value itself if 15 doesn't exist in parent T2.R!
explain:
- ON DELETE SET DEFAULT replaces Q = 8 with the declared default (15) in (3,15), (5,15), (9,15) — real-SQL caveat: 15 must exist in T2.R or the FK constraint rejects it too!
- ON UPDATE SET NULL replaces Q = 8 with NULL in (3, NULL), (5, NULL), (9, NULL) — completely legal since FKs allow NULL.
```

## 3. Official PYQs & Teacher Variation (Q15–Q18)

```quiz
q: Q15 (P154, P156 — GATE CSE 1997 Q6.10 / ISRO 2016) — R(a,b,c), S(d,e,f), d FK in S → PK of R. Ops: I. Insert R · II. Insert S · III. Delete R · IV. Delete S. Which CAN violate FK?
a | Both I and IV | Parent INSERT (I) and Child DELETE (IV) NEVER violate FK!
*b | Both II and III | Correct! Child INSERT (II) and Parent DELETE (III) can violate FK integrity.
c | All of these | Only II and III can violate FK integrity.
d | None of these | That is true only under strict literal "WILL definitely violate" (see Q16!).
explain:
- Identify roles: R = Parent (Referenced); S = Child (Referencing, holds FK d).
- I. Insert R → NEVER violates FK (PK IC only).
- II. Insert S → CAN violate FK if non-NULL d is missing in R's PK.
- III. Delete R → CAN violate FK if deleted PK is referenced in S.d.
- IV. Delete S → NEVER violates FK.
```

```quiz
q: Q16 (P155 — Teacher Variation) — Exact same GATE 1997 setup, EXCEPT "CAN" is replaced with strict literal "WILL": which operations WILL definitely cause a violation?
a | Both I and IV | Neither I nor IV can ever violate FK.
b | Both II and III | II and III MAY or MAY NOT violate — they don't always violate!
c | All of these | Clearly false.
*d | None of these | Correct! Under strict literal "WILL", none of the four ALWAYS violates Referential Integrity!
explain:
- I & IV NEVER violate FK.
- II (Insert S) succeeds whenever d exists in R or d is NULL — so it does NOT always violate.
- III (Delete R) succeeds whenever the deleted row is unreferenced by S — so it does NOT always violate.
- Therefore, strictly speaking, NONE of them "will" definitely cause a violation!
```

```quiz
q: Q17 (P157 — UGC NET July 2018 Q69) — R₁(a,b,c), R₂(x,y,z), a FK in R₁ → PK of R₂. Ops: a. Insert R₁ · b. Insert R₂ · c. Delete R₁ · d. Delete R₂. Which pair violates FK?
a | a and b | b (Insert Parent R₂) never violates FK!
b | b and c | Neither b nor c can violate FK!
c | c and d | c (Delete Child R₁) never violates FK!
*d | d and a | Correct! Roles are reversed vs GATE 1997: Child INSERT (a) + Parent DELETE (d)!
explain:
- Careful — R₁ and R₂ roles are SWAPPED compared to GATE 1997!
- Here R₁ = Child (Referencing, holds FK a); R₂ = Parent (Referenced).
- Child INSERT = operation a; Parent DELETE = operation d ⇒ Option D (d and a).
trap: Note UGC NET 2018 casually says "will cause violation" when it means "can cause violation" — read exam intent carefully!
```

```quiz
q: Q18 (P158–160 — GATE CSE 2005 Q76) — T(A PK, C FK→A, ON DELETE CASCADE): (2,4), (3,4), (4,3), (5,2), (7,2), (9,5), (6,4). Delete (2, 4). Which tuples are ADDITIONALLY deleted?
a | (3, 4) and (6, 4) | Trap! Don't follow C = 4 — (3,4) & (6,4) point to A = 4, which survived!
b | (5, 2) and (7, 2) | Missing hop 2! Deleting (5,2) deletes A = 5, triggering (9,5)!
*c | (5, 2), (7, 2) and (9, 5) | Correct! A=2 → (5,2),(7,2) → A=5 → (9,5). Terminate (no C=7 or C=9).
d | (3, 4), (4, 3) and (6, 4) | Wrong direction (A→C) — none of those reference deleted A values.
explain:
- FK direction is C → A: match C = deleted A!
- Round 1: Delete (2, 4) ⇒ removed A = 2. Rows with C = 2: (5, 2) and (7, 2).
- Round 2: Removing (5, 2) & (7, 2) removes A = 5 and A = 7. Rows with C = 5: (9, 5). Rows with C = 7: none.
- Round 3: Removing (9, 5) removes A = 9. Rows with C = 9: none. Stop!
- Tuples additionally deleted = (5, 2), (7, 2), (9, 5) (3 rows, excluding (2, 4) itself).
```

```summary
Completed all 18 standalone questions for Lecture 4! Tap Short Note → to lock in the 1-page Integrity Constraints cheat sheet.
```
