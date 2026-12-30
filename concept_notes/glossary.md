# GATE CS Concept Notes — Glossary

Concise definitions, verified examples, and GATE exam traps referenced by `[[wikilinks]]` across all concept notes.

## Superkey
subject: DBMS
A set of one or more attributes whose combined values **uniquely identify** a tuple in a relation (minimality is *not* required).
example: In `Student(RollNo, Email, Name)`, `{RollNo}`, `{Email}`, `{RollNo, Name}`, and `{RollNo, Email, Name}` are all superkeys.
trap: Every relation of `n` attributes with 1-attribute CK `A` has `2^(n−1)` superkeys (always at least 1: the set of all attributes).

## Candidate Key
subject: DBMS
A **minimal superkey** — no proper subset uniquely identifies a tuple. Declare in SQL with `UNIQUE`.
example: In `Student(RollNo, Email, Name)`, `{RollNo}` and `{Email}` are CKs; `{RollNo, Name}` is a superkey, **not** a CK.
trap: `CANDIDATE KEY` is **not** a SQL keyword, and `UNIQUE` permits `NULL` values (unlike `PRIMARY KEY`).

## Primary Key
subject: DBMS
One candidate key chosen as the main tuple identifier for a relation. Must satisfy **`UNIQUE + NOT NULL`** (at most one per SQL table).
example: Between `{RollNo}` (NOT NULL) and `{Email}` (nullable), choose `PRIMARY KEY (RollNo)`.
trap: A table can have **multiple** `UNIQUE` (candidate) keys, **at most one** `PRIMARY KEY` (and SQL allows tables with *zero* PKs).

## Alternate Key
subject: DBMS
Any candidate key of a relation that is **not** chosen as the primary key (`Alternate Keys = CKs − {PK}`).
example: If CKs are `{RollNo}` and `{Email}` and `RollNo` is PK, then `{Email}` is the alternate key.
trap: Every alternate key is still a minimal superkey (and therefore a valid FK target).

## Foreign Key
subject: DBMS
An attribute (or composite set) in a **child / referencing** relation matching a CK or PK in a **parent / referenced** relation (or `NULL`).
example: `Enrolled.sid` referencing `Students.sid` allows multiple enrollment rows for `sid = 53666` (duplicates ok).
trap: A foreign key need **not** be unique or a key in its own table, and may reference the **same table** (self-reference).

## Entity Integrity
subject: DBMS
No attribute participating in a **Primary Key** may hold `NULL` — forbidding even a *partial* `NULL` in a composite PK.
example: For `PRIMARY KEY (A, B)`, both `(NULL, 2)` and `(NULL, NULL)` violate entity integrity.
trap: Entity integrity applies strictly to **Primary Key** attributes, **not** to nullable `UNIQUE` candidate keys.

## Referential Integrity
subject: DBMS
Every non-null **foreign key** value in a child table must match an existing key tuple in the parent table.
example: For `R(B, C) REFERENCES S(D, E)`, if `S` has `(1,3)` and `(2,2)`, inserting `(1,2)` into `R` **violates** referential integrity.
trap: Composite FK values must appear together inside the **same tuple** of the parent table — not split across two rows!

## Domain Constraint
subject: DBMS
Every attribute value in a tuple must be an **atomic value** drawn from its associated domain `dom(A)`.
example: For `Age INT`, values `28.33` (float) or `29, 52` (multi-valued) are rejected by the DBMS.
trap: Domain checks type/atomicity only — `-50` or `500` pass `INT` unless constrained further (e.g., `CHECK`).

## DDL
subject: DBMS
**Data-Definition Language** — defines, modifies, or removes the **schema** (`CREATE TABLE`, `DROP TABLE`, `ALTER TABLE`).
example: `DROP TABLE R;` removes **both** `R`'s schema and all its rows; subsequent `INSERT` throws an error.
trap: `ALTER TABLE R ADD A INT;` fills existing rows with `NULL`, so **`NOT NULL` is forbidden** on `ADD`.

## DML
subject: DBMS
**Data-Manipulation Language** — works on **tuples / data** (`INSERT`, `DELETE`, `UPDATE`) plus **Querying / Retrieval**.
example: `DELETE FROM R;` empties all rows while keeping `R`'s schema intact, so `INSERT` still succeeds.
trap: `DELETE` is DML (schema survives); `DROP` is DDL (schema is destroyed).

## Relational Model
subject: DBMS
Data model proposed by **E. F. Codd (1970)** representing data as mathematical **relations** (tables).
example: Relation `R(A, B)` stores distinct tuples like `{(1,2), (2,4)}` — set semantics.
trap: SQL differs from the pure Relational Model: SQL permits **no PK** and allows **duplicate tuples** (bag semantics).

## Relation
subject: DBMS
A table consisting of a fixed **schema** (columns) and a time-varying **instance** (set of tuples), subset of `D₁ × … × Dₙ`.
example: With `|D₁| = 2, |D₂| = 4`, max tuples = `8`, and total possible instances = `2⁸ = 256`.
trap: Instance count is `2^(|D₁|·|D₂|)`, **not** `|D₁|·|D₂|`!

## Tuple
subject: DBMS
A single **row** of a relation representing one record or entity instance.
example: `(101, 'Alice', 'CS')` is one tuple of `Student(RollNo, Name, Dept)`.
trap: In the strict Relational Model, **row order is irrelevant** and duplicate tuples are forbidden.

## Attribute
subject: DBMS
A named **column** of a relation representing a property of the entity (values must be atomic from its domain).
example: `RollNo`, `Name`, and `CGPA` are 3 attributes of `Student`.
trap: Column order doesn't matter in the Relational Model, **but does matter** in positional SQL `INSERT INTO R VALUES (...)`.

## Degree
subject: DBMS
The **number of attributes (columns)** in a relation schema (also called *arity*).
example: `Student(RollNo, Name, Dept, Age)` has **degree = 4**.
trap: Degree changes only on DDL `ALTER TABLE`; `INSERT`/`DELETE` change *cardinality*, never degree.

## Cardinality
subject: DBMS
The **number of tuples (rows)** currently in a relation instance.
example: After inserting 15 student rows into an empty table, its **cardinality = 15**.
trap: Don't swap **degree** (columns) and **cardinality** (rows) in GATE theory MCQs!

## Domain
subject: DBMS
The set of **atomic, valid values** permitted for an attribute (e.g., `int`, `char(10)`, `numeric(12,2)`).
example: `numeric(12, 2)` allows **12 total digits**, with **2 digits after the decimal point** (10 before).
trap: `numeric(12, 2)` is **not** 12 digits before the decimal + 2 after!

## NULL
subject: DBMS
Special marker denoting a **missing, unknown, or inapplicable** value (distinct from `0` or empty string `""`).
example: A top-level CEO row has `Super_ssn = NULL` in a self-referencing `EMPLOYEE` table — completely legal.
trap: `NULL` is permitted in `UNIQUE` columns and FKs, **forbidden** in any attribute of a `PRIMARY KEY`.

## Self-Referencing
subject: DBMS
A foreign key in table `R` that references a candidate key / primary key in the **same table `R`**.
example: `EMPLOYEE.Super_ssn` references `EMPLOYEE.Ssn`; `T(A PK, C FK → A)` in GATE 2005 Q76.
trap: On `ON DELETE CASCADE`, follow rows where **`FK = deleted PK`** — never `FK = deleted row's FK`!

## ON DELETE CASCADE
subject: DBMS
Referential-integrity policy declared on the **child table**: deleting a parent row recursively deletes all matching child rows.
example: Deleting `(2, 4)` from `T(A PK, C FK→A)` cascades to `(5, 2), (7, 2)`, which then cascades to `(9, 5)`.
trap: Policies (`CASCADE`, `SET NULL`, `SET DEFAULT`, `NO ACTION`) are declared in the **child** table, independently for `DELETE` and `UPDATE`.

## Functional Dependency
subject: DBMS
A schema-level constraint `X → Y` holding iff every pair of tuples agreeing on `X` also agrees on `Y` (`t₁[X] = t₂[X] ⇒ t₁[Y] = t₂[Y]`).
example: In `Students(sid, district, state)`, `district → state` holds, while `state → district` fails (one state has many districts).
trap: One violating instance proves `X → Y` is **false** on the schema, but a satisfying instance **never** proves it holds on the schema!

## Trivial FD
subject: DBMS
A functional dependency `X → Y` where **`Y ⊆ X`**. Holds automatically in every instance of every relation.
example: `A → A`, `AB → A`, and `ABCD → AB` are all trivial FDs.
trap: Trivial FDs carry zero schema constraint information — drop them when finding keys or decomposing relations.

## Non-Trivial FD
subject: DBMS
A functional dependency `X → Y` where **`Y ⊈ X`** (at least one attribute on the RHS is not in the LHS).
example: `AB → AC` and `A → AB` are non-trivial even though LHS and RHS overlap (`A`).
trap: Non-trivial does **not** require `X ∩ Y = ∅` — that stricter case is called a *completely non-trivial* FD!

## Completely Non-Trivial FD
subject: DBMS
A functional dependency `X → Y` (per Ullman) whose LHS and RHS are completely disjoint: **`X ∩ Y = ∅`**.
example: `title year → length` is completely non-trivial; `title year → year length` is only non-trivial.
trap: **"Semi-trivial FD"** is a debunked myth — it does not exist in standard DBMS textbooks.

## Armstrong's Axioms
subject: DBMS
The complete set of 3 primary FD inference rules: **Reflexivity** (`Y ⊆ X ⇒ X→Y`), **Augmentation** (`X→Y ⇒ XZ→YZ`), and **Transitivity** (`X→Y, Y→Z ⇒ X→Z`).
example: From `A → B` and `B → C`, Transitivity derives `A → C`; Augmentation with `D` derives `AD → BD`.
trap: **LHS split** (`XY → Z ⇒ X → Z`) is **NOT** valid — only the RHS can be split!

## Pseudotransitivity
subject: DBMS
Derived FD inference rule: if `X → Y` and `WY → Z`, then **`WX → Z`**.
example: Given `A → B` and `BC → D`, augmenting `A → B` with `C` gives `AC → BC`, then transitivity yields `AC → D`.
trap: Don't drop `W`! `A → B` and `BC → D` give `AC → D`, **not** `A → D`.

## Attribute Closure
subject: DBMS
`X⁺` (or `X_F⁺`) — the set of **all** attributes functionally determined by `X` under FD set `F` (computed via Algorithm 3.7).
example: For `F = {A → B, B → C, BC → D}`, `A⁺ = {A, B, C, D}` (push out until no new FD applies).
trap: Just because `AB → ABC` is valid does **NOT** mean `(AB)⁺ = {A, B, C}` — keep pushing until fixed point!

## Essential Attribute
subject: DBMS
An attribute that **never appears on the RHS** of any FD in `F`; therefore it **must belong to every Candidate Key**.
example: In GATE 2005 Q78 (`{A→B, BC→D, E→C, D→A}` on `ABCDEH`), `E` and `H` never appear on RHS → every CK contains `EH`.
trap: Check **every** FD's RHS carefully (e.g., `E → ABC` puts `A` on RHS, so `A` is *not* essential!).

## Prime Attribute
subject: DBMS
An attribute of relation schema `R` that belongs to **at least one** Candidate Key (also called a *key attribute*).
example: In `R(ABCD)` with CKs `{AB, BC}`, the prime attributes are `{A, B, C}`.
trap: Always find **ALL** Candidate Keys before labeling attributes — missing one CK misclassifies a prime attribute as non-prime!

## Non-Prime Attribute
subject: DBMS
An attribute of relation schema `R` that belongs to **NO** Candidate Key (also called a *non-key attribute*).
example: In `R(ABC)` with `A → B, B → C` (unique CK `{A}`), the non-prime attributes are `{B, C}`.
trap: A purely non-prime set can **never** determine a prime attribute (`NP → P` is mathematically impossible!).

## Full Functional Dependency
subject: DBMS
A valid non-trivial FD `X → A` where **no proper subset** of `X` determines `A` (`∀ a ∈ X, (X − {a}) ↛ A`).
example: In `EMP_PROJ`, `{Ssn, Pnumber} → Hours` is Full — neither `Ssn` nor `Pnumber` alone determines `Hours`.
trap: Every valid non-trivial FD with a **single-attribute LHS** (`|LHS| = 1`, e.g., `B → C`) is automatically a Full FD!

## Partial Functional Dependency
subject: DBMS
A valid non-trivial FD `X → A` where **some proper subset** `Y ⊂ X` already determines `A` (`∃ a ∈ X, (X − {a}) → A`).
example: On `R(ABCD): AB → CD, B → C`, `AB → C` is Partial (since `B → C`), even though `B → C` itself is Full.
trap: In the general definition, LHS need *not* be a CK and RHS may be prime — check validity (`A ∈ X⁺`) first!

## Transitive FD
subject: DBMS
Under Korth's 5 rules, `α → A` is transitive iff `∃ β` with `α → β`, `β ↛ α`, `β → A`, `A ∉ α`, and `A ∉ β`.
example: In `R(ABCD): A→B, B→C, C→D`, `A → D` is **both** Full (`|LHS|=1`) and Transitive (witness `β = B`).
trap: Condition `β ↛ α` is mandatory — on `F={A→B, A→C}`, `AB → C` is Partial yet **NOT** transitive (since `A → AB`)!

## Atomic Domain
subject: DBMS
A domain whose elements are treated as **indivisible single units** by queries and operations on the relation.
example: An integer `Age` or whole string `Name` is atomic; a composite roll number parsed as `(dept, number)` is not.
trap: Atomicity depends on **usage** — `CS0012` is atomic if kept whole, but **non-atomic** if queries slice `'CS'`!

## First Normal Form
subject: DBMS
A relation schema is in **1NF** iff the domains of **all** its attributes are atomic (defined w.r.t. domains, not FDs).
example: Every relation in the formal Relational Model satisfies 1NF trivially by definition.
trap: 1NF checks **atomicity**; 2NF/3NF/BCNF check **non-trivial, simple FDs**.

## Second Normal Form
subject: DBMS
A 1NF relation where **every non-prime attribute** is fully dependent on **every Candidate Key** (no `(Y ⊂neq CK) → NP`).
example: `Invoice(inv_no, line_no, prod_no, prod_desc, qty)` with `prod_no → prod_desc` IS in 2NF (`NP → NP` is allowed!).
trap: Partial FDs to **prime** attributes are 100% legal in 2NF (e.g., Codd P90); **C1** (`NP=∅`) and **C2** (`|CK|=1`) guarantee 2NF!

## Third Normal Form
subject: DBMS
A 1NF relation where, for every non-trivial FD `X → A` (`A ∉ X`), either **`X` is a Superkey** or **`A` is a Prime attribute**; equivalently, in 2NF with no non-prime attribute transitively dependent on any Candidate Key.
example: `R(A, B, C, D)` with `{A → BCD, BC → AD, D → B}` (CKs `{A, BC}`, non-prime `{D}`) IS in 3NF because `B` is prime.
trap: Codd checked only the PK, whereas GATE checks **every CK**; `Non-Prime → Prime` and transitive chains landing on **prime** attributes never violate 3NF!

## Boyce-Codd Normal Form
subject: DBMS
A stricter normal form than 3NF requiring that for every non-trivial FD `X → A` (`A ∉ X`), **`X` must be a Superkey** (removing 3NF's prime-attribute RHS exception).
example: `R(A, B, C, D)` with `{A → BCD, BC → AD, D → B}` passes 3NF but fails BCNF because `D` is not a superkey in `D → B`.
trap: Every BCNF relation is in 3NF (`BCNF ⊂ 3NF ⊂ 2NF ⊂ 1NF`), and every 2-attribute relation is automatically in BCNF.

## Simple FD
subject: DBMS
A functional dependency with a **single attribute on the RHS** (`X → y`), obtained via RHS decomposition.
example: Splitting `A → BC` yields two simple FDs: `A → B` and `A → C`.
trap: For simple non-trivial FDs, `β ⊄ α` and `α ∩ β = ∅` become strictly equivalent!

## Inclusion-Exclusion Principle
subject: DBMS
Counts the union of overlapping sets without double-counting: `|A ∪ B ∪ C| = Σ|Aᵢ| − Σ|Aᵢ ∩ Aⱼ| + |A ∩ B ∩ C|`.
example: For `R(ABCGHI)` with CKs `{A}`, `{B}`, `{G}`, `|SKs| = 3·2⁵ − 3·2⁴ + 2³ = 56`.
trap: Don't forget to subtract pairwise overlaps and **add back** the triple intersection!

## Logical Implication
subject: DBMS
`F ⊨ f` (or `F ⊢ f`) — FD `f` follows from `F` iff every instance satisfying `F` also satisfies `f`; tested by `Y ⊆ X_F⁺`.
example: `{A→B, B→C} ⊨ A→C` since `C ∈ A⁺ = {A, B, C}`.
trap: Synonyms in exams: *inferred*, *implied*, *derived*, *follows from*.

## FD Set Closure
subject: DBMS
`F⁺ = {f | F ⊨ f}` — the set of **all FDs** derivable from `F` (distinct from attribute closure `X⁺`).
example: For `R(ABCD), F = {A→B, B→C}`, `|F⁺| = 113` (non-empty LHS/RHS) or `42` (single-RHS).
trap: `X⁺` is a set of **attributes**; `F⁺` is a set of **FDs**!

## FD Cover
subject: DBMS
`F` covers `G` (`F ⇒ G`) iff every FD in `G` is in `F⁺` (`G ⊆ F⁺`), i.e., `Y ⊆ X_F⁺` for all `X → Y ∈ G`.
example: `{A→B, B→C}` covers `{A→C, B→BC}`, but the converse fails (`A⁺ = {A, C}` misses `B`).
trap: Covering is **asymmetric** (one-way) — D-Mart covers a grocery store, not vice versa.

## FD Set Equivalence
subject: DBMS
`F ≡ G` iff `F⁺ = G⁺`, equivalently (`F covers G` AND `G covers F`).
example: `{A→B, A→C} ≡ {A→B, AB→C}` (both yield `A⁺ = {A, B, C}`, `B⁺ = {B}`).
trap: Must check **both** directions and include **composite** LHS closures (not just single attributes!).

## Alphabet
subject: TOC
A finite, non-empty set of symbols `Σ`. `Σ*` is the set of all finite strings over `Σ` including `ε`.
example: For `Σ = {0, 1}`, `Σ* = {ε, 0, 1, 00, 01, 10, 11, …}`.
trap: `Σ` is always **finite**, while `Σ*` is **countably infinite** (and `ε ∈ Σ*` always).

## DFA
subject: TOC
**Deterministic Finite Automaton** — 5-tuple `(Q, Σ, δ, q₀, F)` with `δ: Q × Σ → Q`.
example: "Ends with `01`" over `{0, 1}` uses 3 states: `ε`, trailing `0`, trailing `01(F)`.
trap: Every `(state, symbol)` pair must have **exactly one** outgoing transition — no `ε`-moves, no missing edges.

## NFA
subject: TOC
**Nondeterministic Finite Automaton** — `δ: Q × (Σ ∪ {ε}) → 2^Q`. Adds branching, `ε/λ`-moves, and missing edges (`∅`).
example: "10th symbol from right is `a`" needs only **`11` states** in an NFA (vs `1024` in a minimal DFA!).
trap: Swapping `F ↔ Q − F` on an NFA does **NOT** give `L̄` — convert to a complete DFA first!

## ε-closure
subject: TOC
All states reachable from state `q` (or subset `S`) by following **zero or more `ε`-transitions** without reading input.
example: If `1 —ε→ 2` and `2 —ε→ 3`, then `ε-closure(1) = {1, 2, 3}`.
trap: Always include the starting state itself, AND take `ε-closure` **after every symbol move** during subset construction!

## Minimal DFA
subject: TOC
The **unique** DFA (up to renaming) with the fewest states accepting regular language `L` (`k ≤ 2^n` for an `n`-state NFA).
example: "Does not contain `111`" has a 4-state minimal DFA (`ε, 1, 11, 111`), same size as "contains `111`".
trap: `#states(mDFA(L)) = #states(mDFA(L̄))` **always**! Also drop unreachable states *before* merging.

## Distinguishability
subject: TOC
Two states `p, q` are **distinguishable** (`p ≢ q`) if some string `w ∈ Σ*` sends one to `F` and the other to `Q − F`.
example: In GATE 2011 Q45, `p ≢ q` because `w = ba` sends `p → F` and `q → NF`.
trap: Start checking `0`-distinguishability (`F` vs `Q − F`) first; repeat until no new pairs separate.

## Product Automaton
subject: TOC
Runs two DFAs `M₁, M₂` in parallel over state pairs `(q, p) ∈ Q₁ × Q₂` (max `|Q₁|·|Q₂|` states).
example: `#a` even (`2` states) AND `#b` odd (`2` states) → `2 × 2 = 4`-state grid DFA.
trap: When GATE says "product automaton" without specifying `∩` or `∪`, **intersection (`∩`)** is the default!

## Regular Expression
subject: TOC
Declarative pattern over `∅, ε, a ∈ Σ` using union (`+`/`|`), concatenation, and Kleene star (`*`).
example: `ab*c|d` parses as `((a(b*))c)|d` → `{d} ∪ {ab^n c | n ≥ 0}`.
trap: Variable exponents like `a^n`, `a^n b^n` are **NOT** valid REs. Union does **not** distribute over concat: `r+st ≠ (r+s)(r+t)`!

## Kleene Star
subject: TOC
Unary closure operator `R* = ⋃_{k≥0} R^k` generating **zero or more** concatenations of strings from `R`.
example: `(01)* = {ε, 01, 0101, …}`; `∅* = {ε}`; `(r*)* = r*`.
trap: `∅* = {ε}` (length 1 set!), whereas **`∅⁺ = ∅`** (empty set!). Also `a*b* ≠ {a^n b^n}` (independent counts).

## State Elimination
subject: TOC
Converts an FA into an equivalent regex by bypassing state `t`: `s —E→ t(loop F) —G→ u` ⇒ `s —EF*G→ u`.
example: Bypassing `q₂` with loop `e` in `q₁ —a→ q₂ —b→ q₃` produces edge `q₁ —ae*b→ q₃`.
trap: Multiple self-loops `r, s, t` combine as **`(r + s + t)*`** — **NEVER** `r* + s* + t*`!

## Transition Function
subject: TOC
Function `δ` defining next state(s): `Q × Σ → Q` for DFAs; `Q × (Σ ∪ {ε}) → 2^Q` for NFAs.
example: In a DFA with `|Q|=4, |Σ|=2`, `δ` has exactly `4 × 2 = 8` defined transitions.
trap: In an NFA, `δ(q, a)` returns a **set** (possibly `∅`), never just a bare state.

## Accepting State
subject: TOC
A state in `F ⊆ Q` (drawn with a **double circle**). Input `w` is accepted iff computation ends in some `q ∈ F`.
example: In subset construction, subset `{1, 2, 3}` is accepting if NFA accept state `1 ∈ F`.
trap: For a DFA, `ε ∈ L ⇔ q₀ ∈ F`. For an `ε`-NFA, `q₀ ∉ F` can **still** accept `ε` via `ε`-moves!

## Dead State
subject: TOC
A non-accepting **trap state** whose outgoing transitions on every symbol loop back to itself.
example: "Starts with `a`" over `{a, b}` sends leading `b` into a dead state (so mDFA = 3 states, mNFA = 2).
trap: Don't forget to count the dead state in minimal-DFA NAT questions (e.g., `|w₁|=2, |w₂|≥3` → `7 + 1 = 8` states)!

## Unreachable State
subject: TOC
A state with **no directed path** from the start state `q₀`.
example: In GATE 2007 Q75, state `q₃` has only outgoing edges — drop it immediately before merging `q₁ ≡ q₂`.
trap: Unreachable states let **non-minimal** DFAs have unbounded size, so always check if a question says *"minimal"*.

## Equivalent States
subject: TOC
Two states `p ≡ q` that agree on acceptance (`F` vs `Q − F`) for **every** suffix string `w ∈ Σ*`.
example: In GATE 2011 Q45, accepting trap states `s` and `t` (both loop on `a, b`) merge into one state.
trap: Two states with the same acceptance status today aren't equivalent unless their transitions also agree on all future strings!

## Complement
subject: TOC
`L̄ = Σ* − L`. Complete DFA complements by swapping `F ↔ Q − F`; **preserves minimal state count**.
example: `L = Σ*0011Σ*` has `5` minimal states → `L̄` ("no `0011`") also has **`5` minimal states**.
trap: Flipping `F ↔ Q − F` works for **complete DFAs only** — it **fails for NFAs**!

## Extended Transition
subject: TOC
`δ*(q, w)` extends `δ` to full strings: `δ*(q, ε) = q` and `δ*(q, xa) = δ(δ*(q, x), a)`.
example: For "ends with `00`", `δ*(q₀, 100) = q₂ ∈ F` (accepted), while `δ*(q₀, 1001) = q₀` (rejected).
trap: On an NFA, `δ*(q, w)` returns the **set of all reachable states** after reading `w`.

## Null Move
subject: TOC
An `ε` (or `λ`) transition moving between states **without consuming any input symbol**.
example: `color / colour` ε-NFA jumps `q₄ —ε→ q₅` to skip `'u'`.
trap: A **null move** (`ε/λ`) is *not* the **null string** — same symbol, different concept!

## Regular Language
subject: TOC
Any language accepted by a DFA, NFA, `ε`-NFA, or described by a Regular Expression.
example: `{w ∈ {0,1}* | w ends with 01}` is regular; `{0^n 1^n | n ≥ 0}` is **NOT** regular.
trap: All four models (DFA, NFA, `ε`-NFA, RE) have **exact same** expressive power.

## Subset Construction
subject: TOC
Converts an `n`-state NFA into an equivalent DFA of **reachable subsets** `S ⊆ Q` (at most `2^n` states).
example: 4-state NFA for "ending with `aba`" produces only **4 reachable subsets** out of `2⁴ = 16`.
trap: If GATE asks for a *minimal* DFA, identify `L(N)` directly instead of blindly expanding all subsets!

## Non-Regular Language
subject: TOC
A language with **no** accepting DFA, NFA, `ε`-NFA, or equivalent Regular Expression.
example: `{0ⁿ1ⁿ | n ≥ 0}` and `{wwᴿ}` are non-regular.
trap: Infinite does **not** imply non-regular; every **finite** language is always regular.

## Fooling Set
subject: TOC
An infinite set `S` where every distinct pair `x ≠ y ∈ S` has a suffix `z` putting **exactly one** of `xz, yz` in `L`.
example: `S = {(ⁱ | i ≥ 1}` proves balanced parentheses is non-regular (using `z = )ⁱ`).
trap: Distinguishability must hold for **every** pair in `S`, not just adjacent elements.

## Balanced Parentheses
subject: TOC
Strings over `{(, )}` with `#( = #)` overall **and** `#( ≥ #)` in every prefix.
example: `()()` and `(())` are balanced; `)(` and `(()` are **not**.
trap: Equal counts alone fail — prefix balance `#( ≥ #)` must hold at every position!

## Context-Free Grammar
subject: TOC
4-tuple `G = (V, Σ, P, S)` with production rules `A → α`, where `A ∈ V` and `α ∈ (V ∪ Σ)*`.
example: `S → aSb | ε` generates `{aⁿbⁿ | n ≥ 0}`.
trap: The LHS must be a **single** nonterminal (`SS → aa` is illegal in a CFG!).

## Context-Free Language
subject: TOC
Language `L(G) = {w ∈ Σ* | S ⇒* w}` generated by some CFG (equivalently accepted by a PDA).
example: `{wwᴿ}` and `{aⁿbⁿ | n ≥ 0}` are CFLs.
trap: Every regular language is a CFL (`L_REG ⊂ L_CF`, strict containment).

## Chomsky Hierarchy
subject: TOC
Nested formal language classes: **Type-0 RE (TM) ⊃ Type-1 CSL (LBA) ⊃ Type-2 CFL (PDA) ⊃ Type-3 Regular (FA)**.
example: `{aⁿbⁿ}` is Type-2 (CFL), not Type-3 (Regular).
trap: Every containment level is **strict** — each outer machine is strictly more powerful.

## Derivation
subject: TOC
A sequence starting at start symbol `S`, applying **one** production rule per step until only terminals remain.
example: `S ⇒ AB ⇒ aB ⇒ ab` is a 3-step derivation.
trap: Replacing two nonterminals simultaneously in one step is **not** a valid derivation step.

## Parse Tree
subject: TOC
Ordered tree representing a CFG derivation: root `S`, internal nodes `∈ V`, leaves `∈ Σ ∪ {ε}`.
example: In `G₁` (`S → 0S1 | #`), string `00#11` has internal `S` nodes expanding `0, S, 1`.
trap: The left-to-right **yield** reads leaves only — internal nonterminals are omitted.

## Nonterminal
subject: TOC
A variable symbol in `V` replaceable by a CFG production rule (disjoint from terminal alphabet `Σ`).
example: `S` and `T` in `S → Sa | dT`, `T → bTb | c`.
trap: Sentential forms containing nonterminals (like `dTaa`) are **never** strings in `L(G)`!

## Von Neumann Architecture
subject: COA
Stored-program design where **instructions and data share main memory**, coordinated by CPU (ALU, Control Unit, Registers).
example: CPU fetches an instruction from RAM, decodes it in CU, and executes it on data from the same RAM.
trap: Single shared bus between CPU and memory creates the classic **Von Neumann bottleneck**.

## Stored-Program
subject: COA
Principle where program **instructions and data reside in the same main memory**, allowing programs to be loaded and changed in RAM.
example: Both machine opcode `ADD R1, R2` and integer operand `42` sit as binary words in main memory.
trap: Hardware doesn't inherently tag a memory word as "instruction" vs "data" — how the CPU *fetches* it decides!

## Main Memory
subject: COA
Primary addressable RAM viewed as a 2D matrix: **rows = `#locations`**, **columns = `#bits/location`**.
example: A `64 × 8` memory has `64` rows (needs `6` address bits) and `8` bits per row (`8` data lines).
trap: Address bus width (`log₂ rows`) and data bus width (`columns`) are **independent** — they need not be equal!

## Byte-Addressable
subject: COA
Each unique memory address points to **1 byte (8 bits)** — standard modern organization.
example: `512 MB` byte-addressable RAM has `2⁹ × 2²⁰ = 2²⁹` locations → **`MAR = 29` bits**.
trap: A 4-byte `int` at address `100` spans `100, 101, 102, 103`, and its address is always the **lowest** (`100`).

## Word-Addressable
subject: COA
Each unique memory address points to **1 CPU word** (e.g., 16 or 32 bits).
example: `1G × 32` word-addressable memory has `2³⁰` words → **`30` address bits** (NOT `32`).
trap: Watch unit-mix traps like GATE 2009 Q7: **`32K × 1` RAM chips** hold **1 bit/loc**, not 1 byte! (`256 KB → 64` chips.)

## Big-Endian
subject: COA
Byte ordering placing the **Most Significant Byte (MSB)** at the **lowest memory address**.
example: 32-bit `0x12345678` at `100` stores: `100→12, 101→34, 102→56, 103→78`.
trap: Flips bytes inside **multi-byte primitives only** — never `char` strings, array element order, or bits inside a byte!

## Little-Endian
subject: COA
Byte ordering placing the **Least Significant Byte (LSB)** at the **lowest memory address** (x86, AMD64, ARM default).
example: 32-bit `0x12345678` at `100` stores: `100→78, 101→56, 102→34, 103→12`.
trap: For 2-byte unsigned `0xAB`: `LE − BE = 255(A − B)`. LE is faster for byte-serial **addition**; BE for **comparison**.

## MAR
subject: COA
**Memory Address Register** — holds the address placed on the unidirectional Address Bus (`Size = #address lines = log₂ N`).
example: `24` address lines → `MAR = 24` bits → `2²⁴ = 16M` addressable locations.
trap: `MAR ← MBR` is **invalid RTN** — you must write `<MAR> ← MBR` (Memory Write) or `MBR ← <MAR>` (Memory Read).

## MBR
subject: COA
**Memory Buffer Register** (also **MDR**) — holds data sent to or read from memory via the bidirectional Data Bus (`Size = word size`).
example: A system with `512 MB` byte-addr RAM and `32`-bit data bus has `MAR = 29` bits and **`MBR = 32` bits**.
trap: Wider data bus / larger MBR speeds up memory access by transferring more bits per cycle.

## System Bus
subject: COA
Shared electrical wires connecting CPU, Memory, and I/O (**`1` line carries `1` bit** at any instant).
example: Three logical groups: **Address Bus**, **Data Bus**, and **Control Bus**.
trap: Address bus is always unidirectional; Data bus is bidirectional; Control bus is partly bidirectional *overall* (each *individual* line is unidirectional!).

## Address Bus
subject: COA
Carries addresses generated by CPU to Memory/I/O to select **both location and device**.
example: `A = 20` address lines select among `2²⁰ = 1M` locations.
trap: **Always unidirectional** (CPU → Memory/I/O) — memory never sends an address back to the CPU.

## Data Bus
subject: COA
**Bidirectional** bus transferring data or instructions between CPU and Memory/I/O.
example: On `16×8 → 16×16` horizontal expansion, the data bus doubles from `8` to `16` lines (`D15..D0`).
trap: Data bus width does **NOT** need to equal address bus width.

## Control Bus
subject: COA
Carries control/timing signals (`Read`, `Write`, `Interrupt`, `Clock`) across the system.
example: `Read` flows CPU → Memory/I/O; `Interrupt` flows I/O → CPU.
trap: **#1 trap:** the bus *as a group* is partly bidirectional, while **each individual control line is unidirectional**!

## Memory Interleaving
subject: COA
Distributing addresses across multiple memory chips/banks to organize capacity and access speed.
example: `64×8` from four `16×8` chips: high-order gives `0–15` in C0; low-order gives `0, 4, 8, …` in C0.
trap: High-order favors easy expansion; **low-order** enables overlapped/parallel sequential access.

## Active-Low Control
subject: COA
Control pin triggered by logic **`0`** (bubble or overbar, e.g., `CS̅`, `RE̅`, `WE̅`).
example: Active-low truth table: `(CS̅=1, X, X)` = idle/high-Z; `(0, 0, 1)` = Read; `(0, 1, 0)` = Write.
trap: Active-low `CS̅` requires a **NAND (active-low)** decoder; active-high `CS` requires a normal **AND** decoder!

## Chip Select
subject: COA
Enable pin (`CS` or `CS̅`) connecting a specific memory chip to the shared data bus.
example: For **4 chips** on a shared bus, there are **`5` valid `CS̅` states** (4 one-hot-low + `1111` all idle).
trap: At most **one** chip may be active at any instant — enabling two causes bus contention!

## Decoder
subject: COA
Combinational circuit (`k × 2^k`) turning `k` select lines into one-hot chip/row enables.
example: `16×8 → 64×8` needs `4` chips and a **`2×4` decoder**; `32M×16 → 1G×32` needs `32` banks and a `5×32` decoder.
trap: Always check whether the chip's `CS` pin is active-low (**NAND**) or active-high (**AND**)!

## Vertical Expansion
subject: COA
Increasing **rows (`#locations`)** while keeping word width fixed.
example: `16×8 → 64×8` uses `4` chips vertically, `6` address lines, and a `2×4` decoder.
trap: Vertical expansion **always requires a decoder** (unlike horizontal expansion).

## Horizontal Expansion
subject: COA
Increasing **columns (word width)** while keeping `#locations` fixed.
example: `16×8 → 16×16` places `2` chips side by side with `D15..D8` on chip 1 and `D7..D0` on chip 0.
trap: Uses the **same address lines — NO decoder needed**!

## Register Transfer Notation
subject: COA
**RTN** shorthand for micro-operations: angle brackets `<MAR>` denote **contents at address `MAR`**.
example: Memory Read = **`MBR ← <MAR>`** · Memory Write = **`<MAR> ← MBR`**.
trap: `MAR ← MBR` (without brackets) is **invalid** — it mixes an address register with a data register!

## High-Order Interleaving
subject: COA
Using **MSB address bits** to feed the chip-select decoder (`A5 A4` in `64×8`).
example: `4K×8 → 32K×16` (`A14..A12` select row): Row 0 holds contiguous hex range **`0000–0FFF`**.
trap: In GATE 2023 Q32, `IA4, IA3` feed the decoder — NOT high-order `(0, 1024, 2048, 3072)`!

## Low-Order Interleaving
subject: COA
Using **LSB address bits** to feed the chip-select decoder (`A1 A0` in `64×8`).
example: `4K×8 → 32K×16` (`A2..A0` select row): Row 0 holds **`0000, 0008, …, 7FF8`**.
trap: Consecutive words sit in **consecutive modules** (GATE 1991 Q01(ii)) for overlapped/parallel access!

## Program Counter
subject: COA
Special CPU register holding the memory address of the **next instruction** to fetch (aliases: `IAR`, `IP`).
example: Steps `0, 4, 8, 12` sequentially for 4-byte instructions in byte-addressable RAM.
trap: It is a **self-incrementing counter** — it does not invoke the ALU for sequential steps!

## Instruction Register
subject: COA
CPU register holding the **current instruction** fetched from memory for decoding by the Control Unit.
example: `IR` splits into `IR(opcode)` and `IR(address)` during the decode phase.
trap: Instructions enter `MBR` first from memory, then transfer into `IR` (`IR ← MBR`).

## Stack Pointer
subject: COA
Address register pointing to the **Top-of-Stack (`TOS`)** of the currently executing process.
example: Tracks `TOS` inside the process stack region of main memory.
trap: The stack itself lives in **RAM** — `SP` only holds its top address.

## Accumulator
subject: COA
Key ALU data register holding an operand and/or the computation result (`AC`).
example: `AC ← AC + B` in 1-address (accumulator) machines.
trap: `AC` cannot access RAM directly — `MBR` always mediates memory transfers.

## Status Register
subject: COA
Collection of 1-bit flags reflecting metadata about the latest ALU result (aliases: `Flag Register`, `PSR`, `PSW`, `Status Word`).
example: Tracks `ZF, SF, CF, AF, PF, OF` after arithmetic/logic operations.
trap: The ALU updates flags **blindly** without knowing signed, unsigned, or BCD interpretation!

## Zero Flag
subject: COA
`ZF = 1` iff every result bit stored in the destination / `AC` is **`0`**.
example: 8-bit `80h + 80h = 1 00h` stores `00h` → sets **`ZF = 1`**.
trap: The carry-out bit is **ignored** when testing for zero!

## Sign Flag
subject: COA
`SF = 1` iff the result MSB (`Fₙ₋₁`) is **`1`** (alias: `Negative Flag`).
example: 4-bit `0101 + 1001 = 1110` sets **`SF = 1`**.
trap: Does **not** guarantee a negative value — unsigned `5 + 9 = 14` still sets `SF = 1`!

## Carry Flag
subject: COA
`CF = 1` iff arithmetic generates an end carry (or borrow) out of the MSB (`Cₙ = 1`).
example: 16-bit `FFFFh + FFFFh = 1 FFFEh` sets **`CF = 1`**.
trap: Signals **unsigned** overflow — *not* 2's complement signed overflow!

## Auxiliary Carry Flag
subject: COA
`AF / AC = 1` iff carry/borrow crosses out of **bit 3** (the lowest 4-bit nibble).
example: 8-bit `43 + 94 = 137` (`0xB + 0xE = 0x19`) sets **`AF = 1`**.
trap: Always checks the **lowest 4 bits**, regardless of 8-, 16-, or 32-bit operand width!

## Parity Flag
subject: COA
`PF = 1` iff the **low 8 bits** of the result contain an **even** number of `1`-bits.
example: `53 + 89 = 142` (`1000 1110`) has four `1`s → **`PF = 1`**.
trap: Result `0` has zero `1`s (even!) → `PF = 1`; upper bytes in 16/32-bit results are **ignored**!

## Overflow Flag
subject: COA
`OF / V = Cₙ₋₁ ⊕ Cₙ = 1` when 2's complement addition overflows signed range (same input MSBs, flipped result MSB).
example: 8-bit `80h + 80h` (`−128 + −128 = −256 → 00h`) sets **`OF = 1`**.
trap: Opposite-sign inputs can **never** overflow (`OF = 0` immediately)!

## ISA
subject: COA
**Instruction Set Architecture** — contract/boundary between software and hardware defining valid ops, operands, modes, and encodings.
example: Operand count (`0–3`) and 32-bit instruction format belong to the ISA.
trap: Cycle counts, clock speed, and power belong to **Organization**, *not* ISA!

## Stack ISA
subject: COA
0-address ALU architecture where arithmetic implicitly pops/pushes operands at Top-of-Stack (`TOS`).
example: `PUSH A; PUSH B; ADD; POP C`.
trap: For `op1 − op2`, `op2` sits on `TOS`; `ADD` alone takes **3 RAM accesses** when stack lives in RAM.

## Accumulator ISA
subject: COA
1-address ALU architecture with one implicit operand and result in `AC`.
example: `LOAD A; ADD B; STORE C`.
trap: `ADD 200` adds **`Mem[200]`** to `AC` — *not* the literal integer `200`!

## Register-Memory ISA
subject: COA
2-address GPR architecture where ALU ops pair one register with one RAM operand.
example: `ADD R1, loc` (`R1 ← R1 + Mem[loc]`, e.g., Intel x86).
trap: Always verify operand order (`dst, src` vs `src, dst`), especially on **`STORE`**!

## Memory-Memory ISA
subject: COA
GPR architecture where all operands live directly in RAM (no implicit operand; classic CISC).
example: `ADD A, B, C` (`Mem[A] ← Mem[B] + Mem[C]`).
trap: Minimizes instruction count — *not* RAM accesses (`3` data accesses per 3-address op).

## Load-Store Architecture
subject: COA
Register-Register GPR ISA where ALU ops use **registers only**; only `LOAD`/`STORE` access RAM.
example: `LOAD R1, B; LOAD R2, C; ADD R3, R1, R2; STORE A, R3`.
trap: Modern RISC uses this — more instructions than CISC, **fewer RAM accesses** via register reuse!

## CISC
subject: COA
**Complex Instruction Set Computer** — minimizes code size (`IC`) using multi-cycle complex instructions and microprogramming.
example: Single instruction `MUL 2, 2, 5`.
trap: Emphasizes **hardware**, variable instruction formats, fewer registers; hard to pipeline.

## RISC
subject: COA
**Reduced Instruction Set Computer** — minimizes execution time (`CPI ≈ 1`) using simple fixed-format load-store instructions.
example: `LOAD / LOAD / PROD / STORE` (MIPS, SPARC).
trap: Emphasizes **software/compiler**, more registers, larger code size; easy to pipeline.

## CPU Performance Equation
subject: COA
`Time / Program = (Time / Cycle) × CPI × IC`.
example: For `A = B + C; D = B − E`, CISC cuts `IC` (`2` vs `7`), while RISC cuts `CPI` (and RAM hits: `5` vs `6`).
trap: Reducing `IC` does **not** automatically speed up execution if `CPI` rises sharply!

## Local Buckling
subject: Steel Structures
Out-of-plane rippling/buckling of a thin compression plate element (flange or web) before overall member failure or yielding.
example: Critical stress under uniform compression is `f_cr = Kπ²E / [12(1−μ²)(b/t)²]`.
trap: Controlled by limiting the **width-to-thickness ratio (`w/t`)** in IS 800:2007 Table 2 — thicker plates raise `f_cr` quadratically!

## Plastic Section
subject: Steel Structures
**Class 1** cross-section that forms a **plastic hinge** with **adequate rotation capacity** to redistribute moments (`M_d = Z_p f_y`, rectangular stress block).
example: `ISLB 350` & `ISMB 450` (Fe410) satisfy `b/2t_f ≤ 9.4ε` and `h₁/t_w ≤ 84ε` → both Plastic.
trap: Required for **indeterminate frames** using plastic collapse mechanisms.

## Compact Section
subject: Steel Structures
**Class 2** cross-section that can develop full **plastic moment `M_p` (`Z_p f_y`)**, but lacks adequate rotation capacity for plastic mechanism redistribution.
example: `ISHB 400` (`b/2t_f = 9.84 ∈ (9.4, 10.5]`, web Plastic) → governed by critical flange = **Compact**.
trap: In GATE MCQs, both Plastic & Compact have `M_d = Z_p f_y` — only **Plastic** has enough hinge rotation capacity!

## Semi-Compact Section
subject: Steel Structures
**Class 3** cross-section where the extreme fiber reaches yield stress `f_y` (triangular stress block), but local buckling prevents developing `M_p` (`M_d = Z_e f_y`).
example: Rolled flange with `10.5ε < b/t_f ≤ 15.7ε` classifies as Semi-Compact.
trap: Uses **elastic** section modulus `Z_e`, NOT plastic modulus `Z_p`!

## Slender Section
subject: Steel Structures
**Class 4** cross-section whose elements buckle locally **even before reaching yield stress `f_y`** (`M_d = Z_ee f_y`).
example: Cold-formed thin-walled sections exceeding the Class 3 `w/t` limit.
trap: Design requires **deducting excess width** beyond the Semi-Compact limit (effective elastic modulus `Z_ee`).

## Limit State Design
subject: Steel Structures
Design philosophy ensuring `Design Action (γ_f · Characteristic Load) ≤ Design Strength (f_k / γ_m)` for both **Strength** and **Serviceability** limit states.
example: `IS 800:2007` uses `γ_f = 1.0` for serviceability checks (deflection, vibration) and factored loads for collapse checks.
trap: IS 800:2007 is primarily Limit State Method, yet **still retains** the Working Stress Design (WSD) approach!

## HSFG Bolt
subject: Steel Structures
**High Strength Friction Grip** bolt (grades `8.8S`, `10.9S`) tightened to proof load `F₀ = 0.7 f_ub A_nb` so shear is transferred by **friction** between clamped plies before slip.
example: M20 Gr `8.8S` (`A_nb = 245 mm²`) has proof load `F₀ ≈ 137 kN`; in a double-cover butt joint (`n_e = 2`, `μ_f = 0.3`, `γ_mf = 1.25`), `V_dsf = 65.87 kN`/bolt.
trap: At **ultimate loads after major slip**, HSFG bolts behave like bearing-type connections — bearing must still be checked!

## Long Joint
subject: Steel Structures
A bolted/riveted joint whose length between the first and last fastener rows along the load direction exceeds **`15d`** (`l_j > 15d`).
example: For `d = 20 mm` and `l_j = 400 mm` (`20d > 15d`), `β_lj = 1.075 − 0.005(20) = 0.975`.
trap: `β_lj` is bounded inside **`[0.75, 1.0]`** — and end bolts fail progressively first (*unbuttoning*)!

## Slip Factor
subject: Steel Structures
Effective coefficient of friction (`μ_f`) between faying surfaces of an HSFG connection (ratio of slip load per interface to proof load).
example: Untreated steel `μ_f = 0.20` · clean mill scale `0.33` · sand blasted `0.48` · grit blasted `0.50` · hot-dip galvanized/red lead `0.10`.
trap: Higher `μ_f` linearly increases slip resistance `V_dsf = μ_f n_e K_h F₀ / γ_mf` — painted or galvanized surfaces slash it to `0.10`!

## Prying Action
subject: Steel Structures
Additional tensile force (`Q`) induced in bolts of flexible tension connections (e.g., T-hangers) due to flange bending and contact prying stresses at the outer tips.
example: Total bolt force becomes `T = T_e + Q`, where `Q ≈ T_e l_v / (2l_e)` (IS 800:2007 Cl. 10.4.7).
trap: Thickening or stiffening the flange kills bending deformation and makes `Q ≈ 0`.

## Block Shear
subject: Steel Structures
Combined tearing failure mode where a block of plate material detaches via **shear failure on one plane + tension failure on the perpendicular plane**.
example: Common in gusset plates and tension angles using few high-strength bolts or insufficient end distance.
trap: Check **both** shear-yield + tension-rupture and shear-rupture + tension-yield (covered quantitatively in Tension Members, Ch. 4).

## Pin Connection
subject: Steel Structures
Hinged structural joint using a cylindrical mild-steel pin (`9–330 mm` dia) to allow rotation or reduce static indeterminacy.
example: Non-removable pin diameter is sized from bending: `d = (21.33 M_u / π f_yp)^(1/3)`, then checked for shear and bearing.
trap: **Flexure** (not shear!) is the most critical failure mode in pin connections because bar clearances create bending lever arms.

## Natural Join
subject: DBMS
Binary relational operator (`R₁ ⋈ R₂`) that pairs tuples having equal values on all same-named attributes and writes each shared attribute once; collapses to Cartesian product when schemas share no attribute names.
example: `Student(Name, SSN, DOB, Grade) ⋈ Pay-Grade(Grade, Salary)` matches equal `Grade` values and keeps `Grade` once.
trap: Dangling rows drop silently without NULL padding, and matching is by column name and value—never by row position.

## Cartesian Product
subject: DBMS
Operation (`R × S`) pairing every tuple of `R` with every tuple of `S`, producing `|R| × |S|` tuples and `Degree(R) + Degree(S)` attributes.
example: `S(a, b) = {(1, 2), (2, 2)}` and `R(c, d) = {(2, 3), (1, 2)}` share no column names, so `S ⋈ R = S × R` has 4 rows.
trap: Disjoint schemas in a natural join yield `R × S`, NOT an empty relation.

## Decomposition
subject: DBMS
Replacing a relation schema `R` with a collection of sub-schemas `D = {R₁, R₂, …, Rₘ}` where each `Rᵢ ⊆ R` and `⋃ Rᵢ = R`, to reduce redundancy and anomalies.
example: Splitting `R(Name, SSN, DOB, Grade, Salary)` into `S(Name, SSN, DOB, Grade)` and `T(Grade, Salary)`.
trap: Sub-schemas do not need to be disjoint; overlap is essential for lossless joins.

## Attribute Preservation
subject: DBMS
Mandatory validity condition of any decomposition requiring `⋃ Rᵢ = R` with every `Rᵢ ⊆ R` so no original attribute is dropped and no new attribute is invented.
example: For `R(a, b, c, d, e)`, `D₁(ab, cd, e)` is valid, `D₂(ab, cd)` drops `e`, and `D₃(ab, cde, af)` invents `f`.
trap: Attribute preservation guarantees no lost columns—it does NOT guarantee a lossless join.

## Lossless-Join Decomposition
subject: DBMS
A decomposition `D = {R₁, …, Rₘ}` such that `Π_{R₁}(r) ⋈ … ⋈ Π_{Rₘ}(r) = r` for every valid instance `r` satisfying `F`; for binary `{R₁, R₂}`, iff `(R₁ ∩ R₂) → R₁` or `R₂` in `F⁺`. Also called **Non-Additive Join Decomposition**.
example: `R(A, B, C, D, E)` with `F = {A → BC, CD → E, B → D, E → A}` split into `{ABC, ADE}` is lossless because `A⁺ = ABCDE`.
trap: Always verify on the schema (`F⁺`), never from a single sample instance.

## Lossy Decomposition
subject: DBMS
A decomposition where `Π_{R₁}(r) ⋈ … ⋈ Π_{Rₘ}(r) ⊃ r` for at least one valid instance `r`, generating spurious tuples and destroying factual precision.
example: `R(a, b, c)` with `F = {a → b, a → c}` split into `{ab, bc}` yields 6 rows on `{(2,3,4), (3,3,5), (4,3,5)}`.
trap: Lossy does NOT mean losing original rows—original rows remain inside the join alongside fake rows.

## Spurious Tuple
subject: DBMS
An extra, incorrect row created by natural-joining projections of a lossy decomposition that never existed in the original relation.
example: Joining `R₁(A, B, C)` and `R₂(B, C, D)` creates `(4, 2, 3, 5)` from `(4, 2, 3)` and `(2, 3, 5)` even though it was not in `R`.
trap: Spurious tuples corrupt query answers because they are indistinguishable from real rows after the join.

## Dependency Preservation
subject: DBMS
Property of a decomposition where `(⋃ Fᵢ)⁺ = F⁺`, allowing every FD in `F` to be enforced inside individual sub-relations without performing joins.
example: `R(A, B, C)` with `F = {A → B, B → C, A → C}` split into `{AB, BC}` preserves `A → C` via transitivity without joining.
trap: An FD need not sit physically inside one table to be preserved—logical implication from `⋃ Fᵢ` suffices.

## FD Projection
subject: DBMS
The set `Fᵢ = { X → Y ∈ F⁺ | X ∪ Y ⊆ Rᵢ }` of all functional dependencies from the full closure `F⁺` whose attributes lie completely inside sub-schema `Rᵢ`.
example: On `R₁(A, B, C)` for `F = {A → BC, CD → E, B → D, E → A}`, `F₁ = {A → BC, BC → A}` even though `BC → A` is not written in `F`.
trap: Projecting only from `F` instead of `F⁺` misses hidden transitive FDs and misclassifies decompositions.

## Update Anomaly
subject: DBMS
Inconsistency created when one redundant copy of a fact is modified without updating every other copy in the relation.
example: Changing `Comp. Sci.` building from `Taylor` to `Watson` for Katz while leaving Srinivasan and Brandt at `Taylor`.
trap: NULL values cannot prevent update anomalies.

## Insertion Anomaly
subject: DBMS
Inability to insert independent parent data without child data (Type 2, blocked by non-NULL primary keys) or having to repeat parent attributes consistently on every new child row (Type 1).
example: Cannot store a new `Music`-style department (`Herapheri, 500`) with zero employees in `Emp-Dep` because `ID` cannot be NULL.
trap: Adding dummy rows with `NULL` primary keys violates Entity Integrity.

## Deletion Anomaly
subject: DBMS
Unintended loss of independent parent information when deleting the last child tuple referencing it.
example: Deleting `Mozart` from `Emp-Dep` erases `(Music, Packard, 80000)` because no other employee belongs to `Music`.
trap: Decomposing parent facts into a separate table eliminates deletion anomalies completely.

## Successive Combining Method
subject: DBMS
A one-way heuristic for testing `k ≥ 3` decompositions by repeatedly merging two subrelations `Rᵢ, Rⱼ` whenever `Rᵢ ∩ Rⱼ` is a Superkey of `Rᵢ` or `Rⱼ`.
example: Merging `{AB, BC, CD}` under `{A→B, B→C, C→D, D→A}`: `AB+BC → ABC`, `ABC+CD → ABCD` (lossless).
trap: Getting stuck does NOT prove lossiness—it produces false negatives on examples like Ullman Ex 3.22 and the 5-relation counterexample.

## Chase Algorithm
subject: DBMS
The exact (necessary and sufficient) tableau test (Algorithm 7.2) for whether any decomposition `ρ = {R₁, …, Rₖ}` is lossless under FD set `F`.
example: Start with `aⱼ` where `Aⱼ ∈ Rᵢ` and distinct `bᵢⱼ` elsewhere; enforce `X → Y` until a row becomes `(a₁…aₙ)` (lossless) or stops changing (lossy).
trap: Always keep distinct subscripts `bᵢⱼ` and update every cell sharing a `b` label when equating it to `aⱼ`.

## Minimal Cover
subject: DBMS
An irreducible set of functional dependencies `Fm` logically equivalent to a given FD set `F` (`Fm⁺ = F⁺`), such that every RHS has a single attribute (standard form) and removing any FD or any LHS attribute breaks equivalence. Need not be unique and need not have the smallest possible FD count.
example: For `Pay(E, G, S)` with `F = { E → G, E → S, G → S }`, `Fm = { E → G, G → S }` is a minimal cover.
trap: "Minimal" means inclusion-minimal (irreducible), NOT "minimum" (globally fewest FDs); different minimal covers of the same `F` can have different sizes.

## Canonical Cover
subject: DBMS
A synonym for Minimal Cover (`Fc = Fm = irreducible FD set`). In Korth's convention, FDs sharing the same LHS are combined using the union rule after removing all redundancies; in Navathe's standard canonical form, each FD keeps a single attribute on the RHS.
example: Given irreducible `{ A → B, A → C }`, Navathe writes `{ A → B, A → C }` while Korth writes `{ A → BC }`; both are valid minimal covers.
trap: Do not treat canonical cover and minimal cover as distinct mathematical closures — they are equivalent representations.

## Extraneous Attribute
subject: DBMS
An attribute inside an FD `α → β` of `F` that can be removed without changing `F⁺`. On the LHS (`A ∈ α`), `A` is extraneous iff `β ⊆ (α − { A })⁺` computed in the **full unmodified `F`**.
example: In `F = { AB → C, A → B }`, `B` is extraneous in `AB → C` because `A⁺ = { A, B, C } ⊇ C` in `F`.
trap: Never drop `α → β` before testing LHS extraneity (false negative), never replace it with `(α − { A }) → β` first (circular false positive), and never delete two extraneous attributes together without re-testing.

## Redundant FD
subject: DBMS
A functional dependency `X → A` (single-attribute RHS) in `F` that is already logically implied by `F − { X → A }`, i.e., `A ∈ X⁺` computed in `F − { X → A }`.
example: In `F = { E → G, E → S, G → S }`, `E → S` is redundant because in `{ E → G, G → S }`, `E⁺ = { E, G, S }` contains `S`.
trap: Always remove `X → A` FIRST before computing `X⁺` — opposite to the LHS extraneous attribute test.

## Multivalued Dependency
subject: DBMS
A constraint (MVD) that arises when a single relation combines more than one independent many-to-many relationship, forcing independent attribute sets to appear in all combinations (Cartesian product).
example: `Students(Sid, Cid, Movie)` repeats every course for every movie even with zero non-trivial FDs.
trap: BCNF does NOT remove MVD-caused redundancy; 4NF is required (outside GATE syllabus).

## 3NF Synthesis Algorithm
subject: DBMS
Bernstein's bottom-up algorithm that builds a decomposition from a minimal cover `Fc`, guaranteeing 3NF, lossless join, and dependency preservation simultaneously for every relation.
example: Merge FDs in `Fc` by LHS, form `Xα` for each, add a CK of `R` if missing, and prune subset relations.
trap: Never skip Step 4 (adding a CK of `R` if none of the Step 3 schemas contains one) — skipping it breaks losslessness!

## Three-Schema Architecture
subject: DBMS
Standard DBMS framework that describes data at three levels of abstraction — External (View), Conceptual (Logical), and Physical (Internal) — separating user views from logical design and physical disk storage.
example: Multiple `ES` views (`Courseinfo`, `HighPayFemales`) sit above 1 `CS` (`Students`, `Faculty`, ...) and 1 `PS` (sorted files, B⁺-trees).
trap: A single database has exactly 1 Conceptual Schema and 1 Physical Schema, but can have many External Schemas.

## External Schema
subject: DBMS
The highest, user-facing level of schema abstraction (also called View Schema) describing the subset of data and virtual derived views tailored to a particular user or user group.
example: `Courseinfo(cid, fname, enrollment)` or `HowOld(sname, Age)` derived from base CS relations.
trap: External schemas are virtual (NOT stored on disk) and are defined by application programs, not automatically generated by the hardware.

## Conceptual Schema
subject: DBMS
The middle level of schema abstraction (also called Logical Schema) describing all stored relations, attributes, domains, and relationships in the database while hiding physical storage details.
example: The 7 University DB relations (`Students`, `Faculty`, `Courses`, `Rooms`, `Enrolled`, `Teaches`, `Meets_In`).
trap: Conceptual relations are unordered sets — row order and indexes do not belong in the conceptual schema.

## Physical Schema
subject: DBMS
The lowest level of schema abstraction (also called Internal Schema) specifying how relations from the conceptual schema are physically stored on secondary storage, including file organizations and indexes.
example: Storing `RegularUser` sorted on `LastName` with a `B⁺-tree` index on `Salary`.
trap: Synonym trap — exams frequently substitute "internal schema" for "physical schema."

## Intension
subject: DBMS
The schema or structural definition of a database (relation names, attribute names, domains, and constraints), which is time-invariant and rarely changes.
example: `Students(sid: string, name: string, login: string, age: integer, gpa: real)`.
trap: Do not confuse intension (blueprint) with extension (current rows/data instance).

## Extension
subject: DBMS
The actual database instance — the collection of tuples stored in all relations at a specific moment in time — which changes continuously with inserts, updates, and deletes.
example: The live rows `{(10, a), (11, b), (9, a)}` inside `Student(sid, sname)`.
trap: Modifying row values changes the extension, never the intension.

## View
subject: DBMS
A virtual relation defined by a query over base relations in the conceptual schema; conceptually behaves like a table but its tuples are computed on demand rather than stored physically.
example: `CREATE VIEW HighPayFemales AS SELECT Email, MaidenName, Hometown FROM RegularUser WHERE Sex = 'F' AND Salary > 70000;`
trap: Storing a derivable view like `Courseinfo` in CS introduces redundancy and update anomalies (inconsistent counts).

## Data Independence
subject: DBMS
The ability to modify the schema at one level of a DBMS without having to modify the schema or application programs at the next higher level.
example: Adding a disk index without rewriting SQL queries (PDI), or splitting `Faculty` without breaking `Courseinfo` (LDI).
trap: Shielding runs strictly upward (`PS → CS → ES`), never downward.

## Physical Data Independence
subject: DBMS
Measure of how much the internal (physical) schema can change — such as file ordering, disk layout, or indexes — without altering the conceptual schema or application programs written against it.
example: Switching `Student` from unsorted heap storage to sorted storage on `sid` leaves `SELECT sid FROM Stud WHERE sname = 'John'` unchanged.
trap: PDI guarantees correctness without code edits, NOT identical query execution time (performance can shift).

## Logical Data Independence
subject: DBMS
Measure of how much the conceptual (logical) schema can change — such as splitting, merging, or adding attributes — without affecting external schemas or application programs built for them.
example: Splitting `Faculty` into `Faculty_public` and `Faculty_private` while keeping `Courseinfo` results identical.
trap: Harder to achieve than PDI (GATE CSE 1994); modern DBMSs cannot guarantee perfect LDI.

## Index
subject: DBMS
An auxiliary physical data structure (such as a B⁺-tree or key-pointer lookup table) built on one or more attributes to accelerate data retrieval without altering the conceptual schema.
example: Creating a `B⁺-tree` on `Faculty.sal` or `Rooms.capacity` in the University DB physical schema.
trap: Indexes live strictly in the Physical (Internal) Schema; dropping one alters speed, never query results.

## File Organization
subject: DBMS
The physical method used to arrange and store records of a relation on secondary storage devices (e.g., unsorted heap file vs file sorted on an attribute).
example: Storing all University DB relations as unsorted files, or sorting `RegularUser` on `LastName`.
trap: Sorting a file on disk affects performance, not the unordered-set semantics of the relation in CS.

## Data Abstraction
subject: DBMS
Hiding lower-level complexity (physical storage mechanics or unneeded base columns) behind simplified higher-level schemas so users and programs interact only with relevant concepts.
example: Hiding disk blocks and B⁺-tree pointers behind logical SQL tables and role-based views.
trap: Abstraction trades away direct visibility into internal layout to deliver maintainability, access control, and data independence.

## Access Control
subject: DBMS
Security mechanism by which a DBMS restricts which parts of a database are visible or modifiable to different individuals or user groups, commonly enforced through external schemas (views).
example: Allowing students to read `Courseinfo` (instructor names and counts) while blocking access to `Faculty.sal`.
trap: Access control does not require duplicating tables — virtual views enforce restricted visibility over one shared base table.

## Relational Algebra
subject: DBMS
A theoretical, procedural formal query language whose operands are relations and whose operators return new relation instances without modifying the original database (closed algebra).
example: `π_{sname, rating}(σ_{rating > 8}(S2))`
trap: Relational Algebra is procedural (specifies how step by step), unlike Relational Calculus and SQL which are declarative.

## Selection Operator
subject: DBMS
A unary Relational Algebra operator (`σ_p(R)`) that filters tuples horizontally according to a single-tuple Boolean predicate `p`, keeping the degree unchanged.
example: `σ_{pop > 0.5}(User)`
trap: Because `σ` evaluates one tuple independently at a time, it cannot compare across rows (e.g., cannot directly express "find max marks").

## Projection Operator
subject: DBMS
A unary Relational Algebra operator (`π_L(R)`) that filters columns vertically to the attribute list `L` in order and automatically eliminates duplicate tuples.
example: `π_{age}(User)`
trap: Cardinality `|π_L(R)|` equals `|R|` across all valid instances if and only if `L` is a Superkey of `R`.

## Union Compatibility
subject: DBMS
The requirement for binary set operations (`∪`, `∩`, `−`) that two relations have the same degree and identical domains at every corresponding column position `i`.
example: `Checking-Account(c-num, c-owner, c-balance)` and `Savings-Account(s-num, s-owner, s-balance)`.
trap: Attribute names do NOT need to match; the left operand determines the output attribute names.

## Rename Operator
subject: DBMS
A unary Relational Algebra operator (`ρ`, pronounced "rho") that renames a relation (`ρ_S(R)`), its attributes (`ρ_(B₁,…,Bₙ)(R)`), or both (`ρ_{S(B₁,…,Bₙ)}(R)`) without changing any tuples.
example: `π_{R.uid1, R.uid2}(σ_{R.uid1=S.uid2 ∧ R.uid2=S.uid1}(ρ_R(T) × ρ_S(T)))` finds mutual Twitter follows (true friends).
trap: Essential for **self-joins** (`T × ρ_{T₂}(T)`) where a table must be paired with a copy of itself.

## Self-Join
subject: DBMS
Joining or taking the cross-product of a relation with a renamed copy of itself to compare two or more rows from the same table.
example: Finding Twitter users following at least two distinct users via `ρ_{T1}(Twitter) × ρ_{T2}(Twitter)`.
trap: Requires `T1.u2 ≠ T2.u2` to prevent a row from trivially matching itself.

## Derived Operator
subject: DBMS
A relational algebra operator definable solely using the 6 basic operators (`σ, π, ∪, −, ρ, ×`), adding convenience but zero extra expressive power.
example: `∩`, Theta Join, Equi-Join, Natural Join, and Division (`÷`).
trap: Adding derived operators never allows writing a query that was impossible with the 6 core operators.

## Conditional Join
subject: DBMS
Binary derived operator `R ⋈_c S ≡ σ_c(R × S)` (also called Theta Join `R ⋈_θ S`) pairing tuples that satisfy any comparison condition `c`.
example: `r ⋈_{B < D} s` outputs 3 rows and drops dangling row `(7, 8, 9)`.
trap: Retains the full `R × S` schema with prefixed duplicate attribute names.

## Equi-Join
subject: DBMS
Special case of Conditional Join whose condition contains only equality (`=`) comparisons between chosen attributes.
example: `T1 ⋈_{T1.P = T3.A} T3` outputs 3 rows and 6 columns.
trap: Unlike Natural Join, Equi-Join keeps both copies of equated columns and works on differently named columns.

## Dangling Tuple
subject: DBMS
A row in `R` or `S` that fails to pair with any row of the other relation under an inner join condition.
example: In `S1 ⋈_{S1.sid < R1.sid} R1`, both `(58, Rusty, 10, 35.0)` and `(22, 101, 10/10/96)` are dangling.
trap: Always check *both* input relations when counting dangling rows.

## Outer Join
subject: DBMS
A join variant that retains dangling tuples by padding missing attributes from the other side with NULLs.
example: Mentioned alongside Inner Joins as the remedy for dropped rows in `r ⋈_{B < D} s`.
trap: Detailed left/right/full outer join rules are covered in later join lectures.

## Division Operator
subject: DBMS
Binary derived operator `R ÷ S` (valid when `∅ ⊂ attrs(S) ⊂ attrs(R)`) returning the largest relation `Q` on `attrs(R) − attrs(S)` with `Q × S ⊆ R`.
example: `A(sno, pno) ÷ B2(pno)` with `B2 = {p2, p4}` yields `{s1, s4}`.
trap: Expresses "for ALL tuples in S", not "only S" and not "at least one in S"; non-maximal subsets are wrong.

## Healy's Division
subject: DBMS
The pure basic-operator implementation of division: `r ÷ s = π_{R−S}(r) − π_{R−S}((π_{R−S}(r) × s) − r)`, using only `π`, `×`, and `−`.
example: Subtracting `R` from `π_Kid(R) × S` reveals every `(Kid, Game)` absence; projecting `Kid` gives disqualified kids.
trap: Attribute order inside `(π_{R−S}(r) × s) − r` must match `r` before taking set difference `−`.

## Maier's Division
subject: DBMS
The intersection-based view of division: `r₁(A, B) ÷ r₂(B) = ⋂_{t ∈ r₂} π_A(σ_{B = t}(r₁))`, intersecting the `A`-sets paired with each individual `t ∈ r₂`.
example: For `S = {b₁, b₂}`, `A₁ = {1, 2, 3}`, `A₂ = {1, 2, 4}`, `R ÷ S = A₁ ∩ A₂ = {1, 2}`.
trap: Depends on enumerating the instance rows of `r₂`, so unlike Healy's formula it cannot be written as one fixed-length static RA query.

## Left Outer Join
subject: DBMS
An outer join (`R ⟕ S`) that keeps every matched tuple plus all dangling [[Tuple]]s from the left [[Relation]] `R`, padded with [[NULL]] for `S`'s columns.
example: `(r ⋈ s) ∪ ((r − π_R(r ⋈ s)) × {(null, …, null)})`.
trap: Non-commutative: `R ⟕ S ≠ S ⟕ R` in general.

## Right Outer Join
subject: DBMS
An outer join (`R ⟖ S`) that keeps every matched tuple plus all dangling [[Tuple]]s from the right [[Relation]] `S`, padded with [[NULL]] for `R`'s columns.
example: `A RIGHT OUTER JOIN B ON A.id = B.id` preserves all rows of `B` and fills unmatched `A` columns with [[NULL]].
trap: Reading the bowtie symbol backwards: `⟖` has extending bars on the **right** side, preserving `S` (not `R`).

## Full Outer Join
subject: DBMS
An outer join (`R ⟗ S`) that equals `(R ⟕ S) ∪ (R ⟖ S)`, preserving matched pairs plus dangling [[Tuple]]s from **both** `R` and `S`.
example: For `R(name, phone) = {(A,B),(C,D)}` and `S(name, email) = {(A,F),(G,H)}`, yields `(A,B,F)`, `(C,D,NULL)`, `(G,NULL,H)`.
trap: Commutative on matching rows up to column ordering, unlike `⟕` and `⟖`.

## Tuple Relational Calculus
subject: DBMS
A declarative, nonprocedural query language based on a subset of First-Order Logic, expressed as `{ t | P(t) }`, describing desired tuples without specifying evaluation steps or operation order.
example: `{ S | S ∈ Sailors ∧ S.rating > 7 }` returns all sailors with rating strictly above 7.
trap: Pure TRC forbids Relational Algebra operators (`π, σ, ⋈, ×`) and uses set semantics (duplicates eliminated).

## Tuple Variable
subject: DBMS
A variable in TRC that takes entire tuples of a particular relation schema as values, one tuple at a time, with field access written `t.A` or `t[A]`.
example: In `t ∈ r ∧ t.B = 17`, `t` holds one row of `r` per evaluation and `t.B` reads column `B`.
trap: Always qualify attributes with their tuple variable (`t.B`, not bare `B`).

## Declarative Query Language
subject: DBMS
A query language in which the user specifies only *what* data is desired, leaving the DBMS query optimizer to choose *how* and in what order to compute it.
example: TRC (and SQL) are declarative; Relational Algebra is procedural.
trap: Do not expect operation ordering arrows or intermediate tables inside a TRC formula.

## Procedural Query Language
subject: DBMS
A query language in which the user specifies both *what* data is wanted and *how* (the sequence of operations) to compute it, like a recipe or algorithm.
example: `π_A(σ_{B=10}(r))` in Relational Algebra explicitly applies `σ` before `π`.
trap: Equating RA and TRC means comparing expressive power, not evaluation style.

## Way-1 (TRC-1)
subject: DBMS
Instructor shorthand for the *Logic → Result* style of writing TRC (Navathe convention): range over source tuples on the RHS and emit desired columns or tuple pairs on the LHS.
example: `{ t.A | t ∈ r }` for projection; `{ t₁, t₂ | t₁ ∈ A ∧ t₂ ∈ B }` for cross product.
trap: Course-specific naming — textbooks do not use the label "TRC-1", though GATE uses this syntax directly.

## Way-2 (TRC-2)
subject: DBMS
Instructor shorthand for the *Result → Logic* style of writing TRC (Korth & Ramakrishnan convention): keep strictly one free tuple variable `t` on the LHS and bind all source variables on the RHS using `∃` or `∀`.
example: `{ t | ∃ x ∈ r (t.A = x.A ∧ x.B = 10) }` for `π_A(σ_{B=10}(r))`.
trap: Any attribute written on `t` enters the output schema — filter discarded columns on `x`, never on `t`.

## Free Variable
subject: DBMS
A tuple variable appearing in a TRC formula that is not bound by any quantifier (`∃` or `∀`); its values form the query's output tuples.
example: In `{ t | ∃ x ∈ r (x.A = t.A) }`, `t` is free and `x` is bound.
trap: Way-2 permits strictly one free variable (`t`); Way-1 cross product and join allow two (`t₁, t₂`).

## Bound Variable
subject: DBMS
A tuple variable scoped under an existential (`∃`) or universal (`∀`) quantifier on the RHS of a TRC query, acting as a local placeholder.
example: In `(∃ x ∈ r (…)) ∨ (∃ x ∈ s (…))`, both `x` variables are bound in independent scopes.
trap: Do not confuse variable reuse across disjoint quantified scopes with sharing one outer quantifier.

## Universal Quantifier
subject: DBMS
The First-Order Logic symbol `∀` ("for all"), asserting that a predicate holds for every tuple in a specified range or relation.
example: `{ t.sal | t ∈ salary ∧ ∀ x ∈ salary (t.sal ≥ x.sal) }` finds the maximum salary.
trap: Always expand bounded `∀ x ∈ r (P(x))` with implication `→` (or `¬(x ∈ r) ∨ P(x)`), never with `∧`.

## Existential Quantifier
subject: DBMS
The First-Order Logic symbol `∃` ("there exists"), asserting that at least one tuple in a specified range satisfies a predicate.
example: `{ t | ∃ x ∈ r (t.A = x.A) }` keeps `t.A` if at least one row `x ∈ r` matches it.
trap: Always expand bounded `∃ x ∈ r (P(x))` with conjunction `∧`, never with `→`.

## Bounded Quantifier
subject: DBMS
A shorthand quantifier restricting a variable directly to a relation or set, written `∀ x ∈ r (P(x))` or `∃ x ∈ r (P(x))`.
example: `∀ x ∈ Human (mortal(x))` expands to `∀ x (Human(x) → mortal(x))`.
trap: Never mix `∈` and predicate syntax as `∀ x ∈ Human(x)`.

## Safe Query
subject: DBMS
A TRC query guaranteed to return a finite set of tuples drawn from the active database domain (independent of the infinite underlying attribute domain).
example: Adding `∃ y ∈ salary (t.sal = y.sal)` turns `{ t | ∀ x ∈ salary (t.sal ≥ x.sal) }` from unsafe into safe.
trap: Unguarded `∀ x ∈ S (t.sal ≥ x.sal)` and unguarded division when `S = ∅` both return infinite results.

## De Morgan's Law for Quantifiers
subject: DBMS
The FOL equivalence rules `¬(∃ x P(x)) ≡ ∀ x (¬P(x))` and `¬(∀ x P(x)) ≡ ∃ x (¬P(x))`, which also flip inner `∧` and `∨` connectives.
example: `¬(∃ y ∈ s (y.A = t.A ∧ y.B = t.B)) ≡ ∀ y ∈ s (y.A ≠ t.A ∨ y.B ≠ t.B)`.
trap: Forgetting to flip `∧` to `∨` inside `r − s` destroys valid tuples that match `s` on only one attribute.

## Implication Equivalence
subject: DBMS
The propositional and FOL identity `P → Q ≡ ¬P ∨ Q`, used to rewrite bounded universal quantifiers without implication arrows.
example: `∀ x (Human(x) → mortal(x)) ≡ ∀ x (¬Human(x) ∨ mortal(x))`.
trap: Reversing to `mortal(x) → Human(x)` changes the meaning completely (converse fallacy).

---

## Theta Outer Join
subject: DBMS
An outer join (`R ⟕_C / ⟖_C / ⟗_C S`) applied over an arbitrary predicate `C`, retaining qualified duplicate columns and padding unmatched rows across every column of the absent side.
example: `U ⟗_{A > V.C} V` pads `(1,2,3)` with `(NULL, NULL, NULL)` for `(V.B, V.C, D)`.
trap: Boundary equality (`3 < 3` or `7 > 7`) evaluates to false, which can leave rows dangling.

## Bag Semantics
subject: DBMS
Multiset semantics in which a [[Relation]] may store identical duplicate [[Tuple]]s (used by default in SQL tables and in Ullman Chapter 5 exercises).
example: `R = {(0,1),(2,3),(0,1),(2,4),(3,4)}` keeps both `(0,1)` rows, giving 10 rows in `R ⟗ S` instead of 8.
trap: Always verify whether a question asks for bag counts or deduplicated set counts.

## Early Selection
subject: DBMS
A query-optimization rewrite that pushes `σ` down to base [[Relation]]s before joins or [[Cartesian Product]]s to shrink intermediate row counts and comparison work.
example: `π_{sname}(S ⋈ σ_{bid=103}(R))` performs 10 + 30 comparisons instead of 100 + 10 in `π_{sname}(σ_{bid=103}(S ⋈ R))`.
trap: Only push predicates referencing attributes available in the target input [[Relation]].

## Early Projection
subject: DBMS
A query-optimization rewrite that inserts `π` on only the required join/output [[Attribute]]s before the next join, eliminating duplicate join keys and unneeded columns.
example: `π_{color}(B ⋈ π_{bid}(R ⋈ σ_{sname='Lubber'}(S)))` deduplicates repeated `bid` values before joining `Boats`.
trap: Never drop an [[Attribute]] needed by an outer `σ`, `⋈`, or final `π`.

## Domain Relational Calculus
subject: DBMS
A declarative relational calculus variant whose variables range over individual attribute domain values rather than whole tuples; its safe fragment has the same expressive power as Safe TRC and Relational Algebra.
example: `{ <s, n> | ∃r, a (<s, n, r, a> ∈ Sailors ∧ r > 7) }`
trap: Marked "not required for GATE" in this lecture, though its expressive equivalence `Safe DRC ≡ Safe TRC ≡ RA` is frequently tested.

## Unsafe Query
subject: DBMS
A syntactically valid TRC query that can return tuples containing values outside the active database domain (typically infinitely many over infinite domains) and cannot be expressed in basic Relational Algebra.
example: `{ t | t ∉ S }`, `{ S | ¬(S ∈ Sailors) }`, and `{ s.rollNo | ¬student(s) }`.
trap: Infinite output always implies unsafe, but unsafe does not always imply infinite output when domains are finite.

## Active Domain
subject: DBMS
The finite set of all constant values actually appearing in the current instances of the database relations referenced by a query (plus any literal constants in the query itself).
example: For `Student = { (s1, a), (s2, a), (s3, b) }`, the active domain is `{ s1, s2, s3, a, b }`.
trap: Returning `(s1, b)` uses active-domain values and can be safe even though no row `(s1, b)` exists in `Student`.

## Relational Completeness
subject: DBMS
The benchmark defined by E. F. Codd stating that a query language is relationally complete if it is at least as expressive as basic Relational Algebra (`{σ, Π, ×, ∪, ρ, −}`), equivalent to Safe TRC and Safe DRC.
example: Codd's theorem proves `Safe DRC ≡ Safe TRC ≡ Relational Algebra`.
trap: Do not confuse `Safe TRC` (`≡ RA`) with unrestricted `All TRC` (`> RA`).

## SQL
subject: DBMS
Structured Query Language (pronounced "S-Q-L" or "sequel") — the standard declarative commercial language for defining schemas and querying/updating relational databases.
example: SELECT sname FROM Sailors WHERE rating > 7;
trap: SQL treats tables as multisets (bags) by default, not strict mathematical sets.

## Multiset (Bag)
subject: DBMS
An unordered collection of elements in which duplicate occurrences are permitted and multiplicity (count of copies) is significant.
example: {a, b, b} = {b, a, b} ≠ {a, a, b}; SQL table Member has 7 rows including two identical copies of (456, gov).
trap: Comparing multisets ignores element order but strictly compares the frequency of every element.

## Set Semantics
subject: DBMS
Query evaluation semantics where every collection contains strictly unique elements and duplicate tuples are automatically eliminated.
example: Relational Algebra π(gid)(Member) and SQL SELECT DISTINCT gid FROM Member; both return 3 unique rows.
trap: Pure Relational Algebra uses set semantics, so it is not always equivalent to SELECT without DISTINCT.

## DISTINCT
subject: DBMS
An optional SQL SELECT keyword that removes duplicate tuples from the final multiset result, enforcing set semantics on the output.
example: SELECT DISTINCT sname, age FROM Sailors; reduces S3 from 10 rows to 9 by collapsing duplicate (Horatio, 35.0).
trap: DISTINCT applies to the entire projected tuple in the final output, never to a single column in isolation.

## SELECT Clause
subject: DBMS
The mandatory SQL clause specifying the target column list (or `*` for all columns) to retain in the query output, plus optional DISTINCT and column aliases.
example: SELECT S.name, E.cid FROM Students S, Enrolled E WHERE S.sid = E.sid;
trap: Despite its name, SELECT performs Relational Algebra projection (π), not selection (σ).

## FROM Clause
subject: DBMS
The mandatory SQL clause listing the input relations (with optional range variables) combined conceptually via Cartesian product.
example: FROM Sailors S, Reserves R
trap: Listing two tables R(A, B) and S(A, C, D) in FROM computes a Cartesian product (5 columns with SELECT *), not a natural join (4 columns).

## WHERE Clause
subject: DBMS
The optional SQL clause specifying boolean filter conditions (combined with AND, OR, NOT) that tuples must satisfy to survive into the output.
example: WHERE S.sid = R.sid AND R.bid = 103
trap: WHERE performs Relational Algebra selection (σ) — filtering rows — not SELECT.

## SFW Query (SPJ Query)
subject: DBMS
A basic SELECT–FROM–WHERE SQL query (also called Select–Project–Join) corresponding conceptually to π(σ(R₁ × R₂ × ... × Rₘ)).
example: SELECT S.sname FROM Sailors S, Reserves R WHERE S.sid = R.sid AND R.bid = 103;
trap: SFW corresponds closely to π(σ(×)) but differs whenever duplicate tuples arise without DISTINCT.

## Conceptual Evaluation
subject: DBMS
The human-friendly 4-step semantic model (FROM cross product → WHERE filter → SELECT projection → optional DISTINCT) used to determine the exact output of an SQL query.
example: On S4 × R3 (6 rows), filtering leaves 1 row (58, rusty, ..., 103) and projection outputs rusty.
trap: Real DBMS engines rarely materialize the full cross product; conceptual evaluation guarantees correctness, not speed.

## Query Optimization
subject: DBMS
The DBMS process of rewriting an internal query representation into an equivalent plan with lower execution cost while preserving the exact same output.
example: Rewriting π(S.name, E.cid)(S ⋈(sid, grade='B') E) into π(S.name, cid)(S ⋈ σ(grade='B')(E)).
trap: Pushing filters before joins drastically shrinks intermediate rows without changing query semantics.

## Extended Relational Algebra
subject: DBMS
An extension of classical Relational Algebra that supports practical SQL features such as multisets (bags) rather than strictly sets.
example: DBMS compilers convert SQL Q₁ into Extended RA Q₂ and optimize it to Q₃ before execution.
trap: Pure Relational Algebra cannot directly represent duplicate-preserving SQL queries without bag extensions.

## Alias (AS Keyword)
subject: DBMS
An alternative name introduced with the optional, case-insensitive AS keyword for either a relation in FROM (range variable) or an output column header in SELECT.
example: SELECT sname AS Reserved_Sailors FROM Sailors S, Reserves R WHERE S.sid = R.sid;
trap: Multi-word column aliases containing spaces require double quotes in standard SQL (e.g., "Reserved Sailors").

## Key Integrity Constraint
subject: DBMS
The rule requiring every value of a Primary Key or Candidate Key column set to be unique across all tuples in a relation.
example: In SQL, declaring AB as Primary Key prevents duplicate AB pairs and ensures uniqueness alongside Entity Integrity (NOT NULL).
trap: Key integrity applies inside a single relation; it does not stop duplicates after a 1-to-many join on a foreign key side.

## Case Insensitivity (SQL)
subject: DBMS
The SQL rule treating keywords, relation names, attribute names, and aliases identically regardless of letter case.
example: WHERE, where, and wheRE are identical keywords; as, As, and aS are identical.
trap: Characters inside string literal quotes ARE case-sensitive: 'FROM' ≠ 'from', and neither equals the keyword FROM.

## Projection vs Selection (SQL Naming)
subject: DBMS
The historical naming inversion between Relational Algebra and SQL: SQL SELECT implements RA projection (π, choosing columns), while SQL WHERE implements RA selection (σ, choosing rows).
example: SELECT sname, age FROM Sailors WHERE rating > 7  ≡  π(sname, age)(σ(rating > 7)(Sailors)) on unique rows.
trap: Never confuse SQL's SELECT keyword with the Relational Algebra σ operator.

## Proper Subtraction
subject: DBMS
Truncated subtraction (monus) defined as `max(0, m − n)`, used by SQL `EXCEPT ALL` so a tuple appearing fewer times in the left table than the right table simply has count `0`.
example: If `orange` appears 1 time in `Bag1` and 2 times in `Bag2`, its count in `Bag1 EXCEPT ALL Bag2` is `max(0, 1 − 2) = 0`.
trap: Never return negative row counts when applying `EXCEPT ALL` to values unique to the second relation.

## MINUS
subject: DBMS
Oracle SQL (and certain DBMS dialects) keyword equivalent to standard SQL `EXCEPT` for set difference.
example: `Q1 MINUS Q2` returns distinct rows present in `Q1` and absent from `Q2`.
trap: Standard SQL and textbook queries write `EXCEPT`; recognize `MINUS` as identical in GATE questions.
