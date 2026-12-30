## 1. Redundancies: FD-Caused vs MVD-Caused

| Dependency Type | Condition | May Cause Redundancy? | Eliminated By |
|---|---|---|---|
| [[Trivial FD]] | `Y ⊆ X` | No | Always safe |
| [[Non-Trivial FD]] | `X` is a [[Superkey]] | No | Already in [[Boyce-Codd Normal Form|BCNF]] |
| [[Non-Trivial FD]] | `X` is NOT a [[Superkey]] | **Yes** | [[Boyce-Codd Normal Form|BCNF]] |
| MVD (Multivalued Dep.) | ≥2 independent many-to-many relationships in 1 table | **Yes** (all combinations) | 4NF (not in GATE syllabus) |

- **Key rule:** [[Boyce-Codd Normal Form|BCNF]] is **100% free from FD-caused redundancies**, but **NOT** free from all redundancies (MVDs still occur, e.g., `Student(Sid, Cid, Movie)` or `Drinkers(name, addr, phones, beersLiked)`).
- [[Third Normal Form|3NF]] may still have **FD-caused redundancies**.

```quiz
q: Relation R with an associated set of functional dependencies F is decomposed into BCNF. The redundancy (arising out of functional dependencies) in the resulting set of relations is: (GATE CSE 2002)
*a | Zero | Correct! BCNF enforces that every non-trivial FD has a superkey on its LHS, eliminating all FD-caused redundancy.
b | More than zero but less than that of an equivalent 3NF decomposition | No — BCNF eliminates all FD-caused redundancy completely.
c | Proportional to the size of F+ | No — F+ size does not create redundancy in a BCNF schema.
d | Indeterminate | No — it is guaranteed to be zero for FD-caused redundancy.
explain: By definition of BCNF, every non-trivial FD X → Y holds only when X is a superkey of the relation. Because a superkey cannot repeat across distinct tuples, no FD can cause tuple-value repetition.
trap: Only FD-caused redundancy is zero. Total redundancy (including MVD-caused redundancy) can still be non-zero in BCNF.
```

## 2. BCNF & Decomposition Rules

- **[[Boyce-Codd Normal Form|BCNF]] Definition:** For every [[Non-Trivial FD]] `X → Y`, `X` is a [[Superkey]].
- **2-Attribute Lemma:** Every relation `R(A, B)` is **always in [[Boyce-Codd Normal Form|BCNF]]** (all 4 cases: no FD, `A → B`, `B → A`, or both).
- **Schema NF:** `{R1, …, Rn}` is in `X-NF` iff each individual `Ri` is in `X-NF`.
- **Two Exam Question Types:**
  - *"Do X-NF Decomposition"* → Must be **lossless** (+ dependency preserving if possible).
  - *"Is this an X-NF Decomposition?"* → Check each sub-relation individually (keep losslessness in mind for design quality, e.g., `R1(A, B), R2(C, D)` from `R(A, B, C, D)` is BCNF but **lossy**!).

```formula
BCNF Split for violation X → α (X not SK, X ∩ α = ∅):
R1 = X+
R2 = (R − X+) ∪ X
Lossless proof: R1 ∩ R2 = X and X → R1
```

```figure
id: dbms_design_flow
caption: Figure 1 — Normalization and decomposition decision flow.
```

## 3. Worked BCNF Decomposition Takeaways

- **Order matters:** On `R(A, B, C, D)` with `{A → B, B → C}`, decomposing on `A → B` vs `B → C` first can produce different decompositions (here both end up with `{(A, B), (B, C), (A, D)}`, though in general different orders yield distinct schemas).
- **Ullman Ex 3.19 (`TYSPA`, `{TY → S, S → P, P → A}`):** CK = `TY`. Both violation orders (`S → P` first or `P → A` first) decompose cleanly to `{TYS, SP, PA}`.
- **Counterexample (`R(A, B, C)`, `{AB → C, C → B}`):**
  - Lossless BCNF: `R1(C, B), R2(A, C)` — **loses** `AB → C`.
  - Lossless + DP BCNF: **does NOT exist** for this relation.

## 4. BCNF vs 3NF Synthesis Algorithm

| Property | BCNF Decomposition Algo | 3NF Synthesis Algo (Bernstein) |
|---|---|---|
| Normal form guaranteed | [[Boyce-Codd Normal Form|BCNF]] | [[Third Normal Form|3NF]] |
| [[Lossless-Join Decomposition]] | **Always** | **Always** |
| [[Dependency Preservation]] | **Not always** | **Always** |
| FD-caused redundancy | **Zero** | Possible |

```steps
1 | Minimal cover | Compute minimal cover G of F.
2 | Form schemas | For each LHS X in G, create a schema with X and all RHS attributes determined by X in G.
3 | Add key if missing | If no schema contains a candidate key of R, add a schema containing one candidate key of R.
4 | Prune subsets | Remove any schema subsumed by (subset of) another schema.
```

```summary
For all relations, lossless BCNF is always possible and 3NF Synthesis guarantees 3NF + lossless + dependency preservation; however, BCNF + lossless + dependency preservation is NOT always achievable together.
```


## 4. [[3NF Synthesis Algorithm]] (Bernstein's 5 Steps)

Unlike 2NF/BCNF decomposition (top-down splitting on violations), 3NF Synthesis works **bottom-up** — no need to check whether `R` is already in 3NF!

```steps
1 | Find Minimal Cover Fc | Convert F into a canonical/minimal cover (single-attribute RHS).
2 | Merge Common LHS | Combine FDs sharing the same LHS (X → A₁, X → A₂ ⇒ X → A₁A₂).
3 | Create One Table per FD | For every X → α in Fc, emit relation schema (Xα).
4 | Ensure Losslessness | If NO relation from Step 3 contains a CK of R, add one table with any single CK of R.
5 | Prune Subset Schemas | Whenever R₁ ⊃ R₂, delete R₂.
```

- **Key Guarantees (for ALL relations):**
  - **3NF + Lossless + DP** is **ALWAYS** possible.
  - **BCNF + Lossless** is **ALWAYS** possible.
  - Running 3NF Synthesis on a relation **already in BCNF** can **NEVER** produce a non-BCNF table!

| Property | [[Third Normal Form]] (3NF) | [[Boyce-Codd Normal Form]] (BCNF) | 4NF |
| :--- | :---: | :---: | :---: |
| Lose FDs? | **No** | Possible | Possible |
| Redundancy due to FDs? | Possible | **No** (`0%`) | **No** |
| Redundancy due to [[Multivalued Dependency]] (MVDs)? | Possible | Possible | **No** |

```summary
3NF Synthesis (5 steps) always achieves 3NF + lossless + dependency preservation — and never breaks BCNF if R is already in BCNF.
```

## 5. [[Dependency Preservation]] Revisited (Insert vs. Delete)

- **During DELETION:** Do we *ever* check for an FD violation? **NO!** Deleting a row can **never** break an FD.
- **During INSERT / UPDATE:** **Yes!**
  - **DP decomposition:** *Every* FD of `F` can be enforced by inspecting **individual relations** (no joins; e.g., `{AB, BC}` enforces `A → C` transitively).
  - **Non-DP decomposition:** *Some* FDs require **joining 2+ relations** before every insert/update (e.g., `{AC, BC}` for `{AB → C, C → B}` allows `(1,2,3)` + `(1,2,4)` if checked separately!).
- **Why 3NF wins in practice:** 3NF is a minimal relaxation of BCNF that guarantees both lossless join and zero join overhead on updates.

```quiz
q: A decomposition D of relation R (with FD set F) is NOT dependency preserving. Which statement(s) hold?
a | Each dependency of F can be enforced by dealing with an individual relation in D | False — that defines a dependency-preserving decomposition!
b | All dependencies of F need a join of one or more relations to enforce them | False — some FDs (like C → B in {AC, BC}) are still enforced locally!
*c | Some dependencies may be enforced individually, while some need a join of two or more relations to enforce them | Correct! Local FDs stay cheap; only lost FDs require joins on insert/update.
explain: For `R(ABC), F = {AB → C, C → B}` split into `{AC, BC}`: `C → B` is enforced locally inside `BC`, while `AB → C` requires joining `AC ⋈ BC` on every insert or update to catch conflicts like `(1,2,3)` + `(1,2,4)`.
trap: Deleting rows can NEVER violate any FD — only insertions and modifications trigger FD checks!
```

```summary
End of Lecture 9BC. Master all 18 problems in the Practice deck (including Compute3NF, Ullman Ex 3.27, and DP Revisited), then skim the Short Note.
```
