## 1. Why Functional Dependencies Cause Redundancy

**Intuition / Analogy:** Imagine storing a student roster where 1,000 students live in Jaipur, Rajasthan. If you write "Jaipur, Rajasthan" on every single row of the student table, you are repeating the same fact—that Jaipur belongs to Rajasthan—1,000 times. Why? Because `District` is not unique per row in the student table, so the same `District` repeats, forcing its dependent `State` to repeat alongside it.

**Formal Rule:** Not every [[Functional Dependency]] causes redundancy in a [[Relation]].
- **[[Trivial FD]]** (`X → Y` where `Y ⊆ X`): Never creates redundancy, because it always holds on every relation.
- **[[Non-Trivial FD]] where LHS is a [[Superkey]]** (`X → Y`, `X` is a [[Superkey]]): Never creates redundancy, because `X` cannot repeat across distinct tuples.
- **[[Non-Trivial FD]] where LHS is NOT a [[Superkey]]** (`X → Y`, `X` is NOT a [[Superkey]]): **May** create redundancy, because `X` can repeat in multiple tuples, dragging the same `Y` value along every time.

```formula
FD may cause redundancy  ⟺  (X → Y is Non-Trivial)  AND  (X is NOT a Superkey)
```

**Worked Walkthrough 1 — Student Table:**
Consider `Students(S-id, Name, DOB, State, District)` with 20,000 students (1,000 from Jaipur), and the [[Non-Trivial FD]] `District → State`.

```schema
name: Students
tag: has redundancy
pk: S-id
cols: S-id | District | State
S1 | Jaipur | Raj
S2 | Jaipur | Raj
S3 | Jaipur | Raj
S4 | Bangalore | Karnataka
S5 | Bangalore | Karnataka
```

Because `District` is not a [[Superkey]] in `Students`, `Jaipur` repeats 1,000 times, forcing `Raj` to repeat 1,000 times. The fix is **[[Decomposition]]**: move `(District, State)` into a separate relation where `District` is the [[Primary Key]].

**Worked Walkthrough 2 — `R(A, B, C)` with `{AB → C, C → B}`:**
First find the [[Candidate Key|Candidate Keys]]: `AB` and `AC`.
- Check `AB → C`: `AB` is a [[Superkey]], so `AB` never repeats across distinct tuples → **does NOT cause redundancy**.
- Check `C → B`: `C` is NOT a [[Superkey]], so `C` can repeat (e.g., `(1, 2, 3)` and `(4, 2, 3)` or `(5, 2, 3)`) forcing `B = 2` to repeat → **MAY cause redundancy**.

```aside
label: Watch out.
A [[Boyce-Codd Normal Form|BCNF]] relation guarantees that every non-trivial FD has a [[Superkey]] on its left side. Therefore, [[Boyce-Codd Normal Form|BCNF]] is 100% free from **FD-caused redundancies**, whereas [[Third Normal Form|3NF]] may still contain FD-caused redundancies.
```

```summary
Only non-trivial FDs whose left-hand side is NOT a superkey can cause FD-based redundancy; BCNF eliminates all of them.
```

## 2. Redundancy Beyond FDs: Multivalued Dependencies (MVDs)

**Intuition / Analogy:** Suppose a student `S1` enrolls in 3 courses (`C1, C2, C3`) and likes 3 movies (`M1, M2, M3`). Courses and movies are completely independent many-to-many relationships. If you cram both into a single table `Student(Sid, Cid, Movie)`, every movie forces you to repeat all 3 courses, and every course forces you to repeat all 3 movies—producing `3 × 3 = 9` tuples instead of `3 + 3 = 6`.

**Formal Rule:** A relation in [[Boyce-Codd Normal Form|BCNF]] is free from **FD-caused redundancies**, **NOT** from **all** redundancies. When a single table tries to represent more than one independent many-to-many relationship, it gives rise to a **Multivalued Dependency (MVD)**. In that case, certain attributes become independent of one another and must appear in **all combinations** ([[Cartesian Product]]). Removing MVD-caused redundancy requires 4NF (which is outside the GATE syllabus, though knowing *that* [[Boyce-Codd Normal Form|BCNF]] is not free of MVD redundancy *is* tested).

**Worked Walkthrough 1 — `Courses` and `Movies` Joined:**
Separately, `Courses(Sid, Cid)` (3 tuples for `S1`) and `Movies(Sid, Movie)` (3 tuples for `S1`) have **zero redundancy** and **zero non-trivial FDs**. When joined into `Student(Sid, Cid, Movie)`:

```schema
name: Student
tag: MVD redundancy (still BCNF!)
pk: Sid, Cid, Movie
cols: Sid | Cid | Movie
S1 | C1 | M1
S1 | C2 | M1
S1 | C3 | M1
S1 | C1 | M2
S1 | C2 | M2
S1 | C3 | M2
S1 | C1 | M3
S1 | C2 | M3
S1 | C3 | M3
```

There are **no non-trivial FDs** here (`Sid ↛ Cid`, `Sid ↛ Movie`, `Sid, Cid ↛ Movie`), so `Student` is vacuously in [[Boyce-Codd Normal Form|BCNF]]—yet it is packed with redundancy!

**Worked Walkthrough 2 — `Course(Cid, Instructor, Book)` & `Drinkers`:**
- Similarly, merging `Course_1(Cid, Instructor)` and `Course_2(Cid, Book)` into `Course(Cid, Instructor, Book)` creates all `(Instructor, Book)` combinations for every `Cid`.
- In `Drinkers(name, addr, phones, beersLiked)`, `name → addr` is the only FD. A drinker's `phones` and `beersLiked` are independent: 3 phones and 10 beers create `3 × 10 = 30` tuples where each phone repeats 10 times and each beer repeats 3 times.

```figure
id: dbms_design_flow
caption: Figure 1 — Overall DBMS normalization and decomposition workflow.
```

```summary
BCNF eliminates 100% of FD-caused redundancy, but MVD-caused redundancy (from combining independent many-to-many relationships) can still exist in a BCNF table.
```

## 3. BCNF Definition & Two-Attribute Relations

**Intuition / Analogy:** A relation is a strict club: to enter [[Boyce-Codd Normal Form|BCNF]], every non-trivial FD `X → B` must present a [[Superkey]] card on its left-hand side `X`. If `R` has only two attributes `{A, B}`, it is *impossible* to violate the rule because there is no third attribute for a non-key determinant to determine!

**Formal Rule:**
- A relation `R` is in **[[Boyce-Codd Normal Form|BCNF]]** iff for every [[Non-Trivial FD]] `A1 A2 … An → B1 B2 … Bm` holding on `R`, the left side `{A1, A2, …, An}` is a [[Superkey]] for `R`.
- Equivalently, `R` is NOT in [[Boyce-Codd Normal Form|BCNF]] iff there exists a non-trivial FD `X → A` where `X` is NOT a [[Superkey]].
- A database schema `S = {R1, R2, …, Rn}` is in **[[Boyce-Codd Normal Form|BCNF]]** (or [[Third Normal Form|3NF]], or [[Second Normal Form|2NF]]) iff **every** individual relation schema `Ri` is in that normal form.

**Worked Walkthrough — Any 2-Attribute Relation `R(A, B)`:**
There are only 4 possible cases for non-trivial single-RHS FDs on `R(A, B)`:

| Case | Non-Trivial FDs | Candidate Key(s) | In BCNF? |
|---|---|---|---|
| 1 | None | `AB` | Yes (vacuously) |
| 2 | `A → B` only | `A` | Yes (`A` is SK) |
| 3 | `B → A` only | `B` | Yes (`B` is SK) |
| 4 | Both `A → B` and `B → A` | `A`, `B` | Yes (both SK) |

Therefore, **every 2-attribute relation is necessarily in [[Boyce-Codd Normal Form|BCNF]]**.

```aside
label: Watch out.
Just because every sub-relation in `{R1, R2, …, Rn}` is in [[Boyce-Codd Normal Form|BCNF]] does **NOT** make it a good decomposition! For example, splitting `R(A, B, C, D)` with `{A → B, C → D}` into `R1(A, B)` and `R2(C, D)` yields two BCNF relations, but `R1 ∩ R2 = ∅`, so it is a **[[Lossy Decomposition]]**.
```

**Distinguishing the Two Exam Questions:**
1. **"Do X-NF Decomposition"** (`X` = 2, 3, or BC): Must produce a **[[Lossless-Join Decomposition]]** (mandatory), and **[[Dependency Preservation|dependency preserving]]** *if possible*. (If you ignored losslessness, you could trivially chop any table into 2-attribute pairs!)
2. **"Given a decomposition, is it an X-NF Decomposition?"**: Check whether each individual sub-relation `Ri` is in `X-NF` (while noting in design contexts that "decomposition" conventionally assumes losslessness).

```summary
Every 2-attribute relation is automatically in BCNF; a schema is in X-NF iff every sub-relation is in X-NF, though a good decomposition must always be lossless.
```

## 4. The BCNF Decomposition Algorithm

**Intuition / Analogy:** Whenever you find a violating FD `X → α`, pull `X` and *everything* `X` determines (`X+`) into their own clean table `R1` where `X` is a [[Superkey]]. Leave `X` behind in `R2` as a bridge so you can always join `R1` and `R2` back together without losing a single tuple.

**Formal Rule (Recursive Algorithm 3.20):**
```steps
1 | Check BCNF | If R is already in BCNF, stop and return {R}.
2 | Pick a violation | Choose a non-trivial FD X → α where X is NOT a superkey (with X ∩ α = ∅).
3 | Compute closure | Find X+ under the FDs projected onto R.
4 | Split R | Create R1 = X+ and R2 = (R − X+) ∪ X.
5 | Recurse | Project the FDs onto R1 and R2, and recursively decompose any sub-relation not in BCNF.
```

Why is every binary split `R1 = X+`, `R2 = (R − X+) ∪ X` **guaranteed lossless**?
Because `R1 ∩ R2 = X`, and `X → X+ = R1`, so the common attributes form a [[Superkey]] of `R1`!

**Worked Walkthrough 1 — `R(A, B, C)` with `{A → B}`:**
- [[Candidate Key]]: `AC`. Violation: `A → B` (`A` is not a [[Superkey]]).
- `A+ = AB`, so `R1 = (A, B)` and `R2 = (R − AB) ∪ A = (A, C)`. Both have 2 attributes → both in BCNF.

**Worked Walkthrough 2 — `R(A, B, C, D)` with `{A → B, A → C}`:**
- [[Candidate Key]]: `AD`. Violations: `A → B` and `A → C`.
- Pick `A → C`: `A+ = ABC`, so `R1 = (A, B, C)` (projected FD `A → BC`, CK `A`, BCNF) and `R2 = (A, D)` (2 attributes, BCNF).

**Worked Walkthrough 3 — Order Matters! `R(A, B, C, D)` with `{A → B, B → C}`:**
- [[Candidate Key]]: `AD`. Violations: `A → B` and `B → C`.
- **Method 1 (pick `A → B` first):** `A+ = ABC` → `R1(A, B, C)` and `R2(A, D)` (BCNF). On `R1`, `B → C` violates BCNF (CK is `A`): `B+ = BC` → `R3(B, C)` and `R4(A, B)`. Final: `{R2(A, D), R3(B, C), R4(A, B)}`.
- **Method 2 (pick `B → C` first):** `B+ = BC` → `R1(B, C)` (BCNF) and `R2(A, B, D)`. On `R2`, `A → B` violates BCNF (CK is `AD`): `A+ = AB` → `R3(A, B)` and `R4(A, D)`. Final: `{(A, B), (B, C), (A, D)}`.
- Note: In general, different orders of choosing violating FDs can yield **different** BCNF decompositions.

**Worked Walkthrough 4 — Ullman Ex 3.19: `{title(T), year(Y), studioName(S), president(P), presAddr(A)}`:**
FDs: `TY → S`, `S → P`, `P → A`. Only [[Candidate Key]]: `TY`.
- **Method 1 (start with `S → P`):** `S+ = SPA` → `R1(S, P, A)` and `R2(T, Y, S)` (BCNF). On `R1`, CK is `S`, so `P → A` violates BCNF: `P+ = PA` → `R3(P, A)` and `R4(S, P)`. Final: `{TYS, SP, PA}`.
- **Method 2 (start with `P → A`):** `P+ = PA` → `R1(P, A)` (BCNF) and `R2(T, Y, S, P)`. On `R2`, `S → P` splits it into `SP` and `TYS`.

```summary
The BCNF decomposition algorithm splits R on a violating FD X → α into R1 = X+ and R2 = (R − X+) ∪ X, guaranteeing a lossless BCNF decomposition; however, the result depends on the order of violations chosen.
```

## 5. The BCNF Trade-off & 3NF Synthesis Algorithm

**Intuition / Analogy:** You want three things in database design: (1) zero FD redundancy ([[Boyce-Codd Normal Form|BCNF]]), (2) lossless join, and (3) [[Dependency Preservation]]. Sometimes you simply cannot have all three at once—like the classic triangle where picking any two forces you to give up the third.

**Worked Walkthrough — The Classic Impossibility Example `R(A, B, C)` with `{AB → C, C → B}`:**
- [[Candidate Key|Candidate Keys]]: `AB` and `AC`.
- Violation: `C → B` (`C` is not a [[Superkey]]).
- To get a **[[Lossless-Join Decomposition]]** into [[Boyce-Codd Normal Form|BCNF]]: `C+ = CB` → `R1(C, B)` and `R2(A, C)`. Both are in BCNF and lossless, **but `AB → C` is lost!**
- To preserve `AB → C`, the attributes `{A, B, C}` must stay together in a single table—which is **NOT** in [[Boyce-Codd Normal Form|BCNF]].

```formula
For ALL relations:  Lossless BCNF decomposition is ALWAYS possible.
For SOME relations: Lossless + Dependency-Preserving BCNF decomposition does NOT exist.
```

**3NF Decomposition — The Synthesis Algorithm (Philip A. Bernstein / Algorithm 15.4):**
Using the BCNF algorithm gives a lossless [[Third Normal Form|3NF]] decomposition (since `BCNF → 3NF`), but it might lose dependencies. The **3NF Synthesis Algorithm** guarantees **all three**: (1) every sub-relation is in [[Third Normal Form|3NF]], (2) **[[Lossless-Join Decomposition|lossless join]]** (nonadditive join), and (3) **[[Dependency Preservation]]**.

```steps
1 | Minimal cover | Find a minimal cover G for F.
2 | Group by LHS | For each LHS X appearing in G, create a schema with {X ∪ A1 ∪ A2 ∪ … ∪ Ak} where X → A1, …, X → Ak are all FDs in G with LHS X (X is a key of this schema).
3 | Ensure key of R | If no schema created in Step 2 contains a candidate key of R, add one more schema containing a candidate key of R.
4 | Remove redundant | Drop any relation schema that is a subset of (subsumed by) another relation schema.
```

```summary
Lossless BCNF is always achievable, but dependency preservation may be sacrificed; 3NF Synthesis always guarantees 3NF, lossless join, and dependency preservation together.
```


## 5. [[3NF Synthesis Algorithm]] (Bernstein's Bottom-Up Method)

**Intuition / Analogy:** Both 2NF and BCNF decomposition work **top-down** — hunt for a violation, slice the table, repeat. **[[3NF Synthesis Algorithm]]** works **bottom-up** — it *builds* clean 3NF tables straight from the [[Minimal Cover]] without even checking if `R` starts in 3NF! (Huge time-saver on 50-attribute schemas!)

### The 5 Exact Steps

```steps
1 | Find Minimal Cover Fc | Compute a minimal/canonical cover of F (single-attribute RHS).
2 | Merge Same LHS | Combine FDs in Fc sharing the same LHS (X → A₁, X → A₂ ⇒ X → A₁A₂).
3 | Emit One Relation per FD | For each X → α in merged Fc, create schema (Xα).
4 | Add Candidate Key if Missing | If NO schema from Step 3 contains any CK of R, add one table holding any single CK of R.
5 | Prune Subset Schemas | If R₁ ⊃ R₂ (proper subset), delete R₂.
```

### Worked Walkthrough 1 — Ullman Example 3.27: `R(A, B, C, D, E)`

Given `F = {AB → C, C → B, A → D}`:
1. **Minimal cover:** Already minimal!
2. **Merge LHS:** Already distinct LHS (`AB`, `C`, `A`).
3. **Emit tables:** `R₁(A, B, C)`, `R₂(C, B)`, `R₃(A, D)`.
4. **Check CKs:** Essential = `{A, E}`. `(ACE)+ = ABCDE`, `(ABE)+ = ABCDE` → CKs = **`{ACE, ABE}`**. None of `{ABC, CB, AD}` contains `ACE` or `ABE`! Add **`R₄(A, C, E)`** *(or `{A, B, E}`)*.
5. **Prune subsets:** `R₂(C, B) ⊂ R₁(A, B, C)` → **drop `R₂`!**
- **Final 3NF Synthesis:** **`{ABC, AD, ACE}`** (3NF ✓, Lossless ✓, DP ✓).

### Worked Walkthrough 2 — `Compute3NF` on `R(A, B, C, D, E, F)`

Given `F = {A → BCD, BC → DE, B → D, D → A}`:
1. **Minimal cover:** Split `A → B, A → C, A → D` and `BC → D, BC → E`. Notice `A → D` is redundant (via `A → B → D`) and `BC → D` is redundant (via `B → D`)! So `Fc = {A → B, A → C, BC → E, B → D, D → A}`.
2. **Merge LHS:** `A → BC`, `BC → E`, `B → D`, `D → A`.
3. **Emit tables:** `ABC`, `BCE`, `BD`, `AD`.
4. **Check CKs:** Essential = `{F}`. `(AF)+ = ABCDFE`, `(BF)+ = ...` (CKs include `AF, BF, DF` — none in Step 3!). Add **`AF`**.
5. **Prune subsets:** None! Final answer: **`{ABC, BCE, BD, AD, AF}`**.

### Key Theoretical Question: What If `R` Is Already in BCNF?

Can running 3NF Synthesis on a relation **already in [[Boyce-Codd Normal Form|BCNF]]** ever create a non-BCNF table?
- **NO!** Every FD `X → α` in `Fc` holds in `R`, so its LHS **`X` must already be a [[Superkey]]** of `R` (hence of its own sub-relation `Xα`!). Thus every output table remains in BCNF.

### Master Comparison Table (`3NF` vs. `BCNF` vs. `4NF`)

| Property | [[Third Normal Form]] (3NF) | [[Boyce-Codd Normal Form]] (BCNF) | 4NF |
| :--- | :---: | :---: | :---: |
| Always Lossless + DP possible? | **YES (Always!)** | No (Lossless always; DP optional) | No |
| Lose FDs possible? | **No** | Possible | Possible |
| Redundancy due to FDs? | Possible | **No (`0%`!)** | **No** |
| Redundancy due to [[Multivalued Dependency]] (MVDs)? | Possible | Possible | **No** |

```summary
3NF Synthesis (5 steps) builds a lossless, dependency-preserving 3NF decomposition for EVERY relation without checking whether R starts in 3NF.
```

## 6. [[Dependency Preservation]] Revisited: Insert vs. Delete & Practical Choice

### Does Deletion Ever Trigger an FD Check?

- **During DELETION:** **NO!** Removing a row can never create two rows sharing an LHS with different RHS values — **deletion can NEVER violate an FD**.
- **During INSERT / UPDATE:** **YES!** Every insertion or modification must preserve all FDs in `F`.

### Two Concrete Proof Scenarios

1. **DP Case — `R(A, B, C), F = {A → B, B → C, A → C}`, `D = {AB, BC}`:**
   Suppose you insert `(a=1, b=4)` into `AB` and `(b=4, c=2)` into `BC`, and later try `(a=1, b=5)` + `(b=5, c=3)`. Can you ever sneak in a violation of `A → C` while checking only `AB` and `BC` separately? **NO!** Because `AB` forbids `a=1` from mapping to *both* `4` and `5`, and `BC` forces equal `b` values to share `c` — **`A → C` is enforced automatically by transitivity with ZERO joins!**
2. **Non-DP Case — `R(A, B, C), F = {AB → C, C → B}`, `D = {AC, BC}`:**
   If `AC` holds `{(1,3), (1,4)}` and `BC` holds `{(2,3), (2,4)}`, both tables individually satisfy `C → B` (`3→2`, `4→2`) — **yet joining them yields `(1,2,3)` and `(1,2,4)`, violating `AB → C`!** You MUST join `AC ⋈ BC` before every insert/update.

### Why Industry Often Prefers `3NF` Over `BCNF`

When no decomposition is both BCNF and dependency-preserving, practitioners usually **keep DP and relax BCNF to 3NF** — making **3NF** the *"minimal relaxation of BCNF"* that guarantees both losslessness and fast single-table FD enforcement.

```summary
End of Lecture 9BC (Learn). Practice all 18 problems (including Compute3NF, Ullman Ex 3.27, DP Revisited & final HW) in the Practice deck!
```
