# GATE CS Concept Notes — Glossary

Concise definitions, formulas, and exam traps referenced by `[[wikilinks]]` across all concept notes.

## Superkey
subject: DBMS

A set of one or more attributes whose combined values **uniquely identify** a tuple in a relation (minimality is *not* required). Every superset of a candidate key is a superkey; the set of all attributes is always a superkey.

## Candidate Key
subject: DBMS

A **minimal superkey** — no proper subset uniquely identifies a tuple. A relation may have multiple candidate keys; in SQL, declare one with `UNIQUE` (**not** `CANDIDATE KEY`, which is not a SQL keyword).

## Primary Key
subject: DBMS

One candidate key chosen as the main tuple identifier for a relation. Must satisfy **`UNIQUE + NOT NULL`** (at most one `PRIMARY KEY` per table in SQL).

## Alternate Key
subject: DBMS

Any candidate key of a relation that is **not** selected as the primary key (`Alternate Keys = Candidate Keys − {PK}`).

## Foreign Key
subject: DBMS

An attribute (or composite set) in a **child / referencing** relation whose values must match a candidate key or primary key in a **parent / referenced** relation (or be `NULL`). Need not be unique; self-referencing is allowed.

## Entity Integrity
subject: DBMS

No attribute participating in a **Primary Key** may hold `NULL` — forbidding even a *partial* `NULL` in a composite PK (e.g., `(NULL, 2)` violates EIC for `PK(A, B)`).

## Referential Integrity
subject: DBMS

Every non-null **foreign key** value in a child table must match an existing key tuple in the parent table. For composite FKs, all attribute values must match inside the **same tuple** of the parent.

## Domain Constraint
subject: DBMS

Every attribute value in a tuple must be an **atomic value** drawn from its associated domain `dom(A)` (data type). Most elementary integrity constraint checked at runtime.

## DDL
subject: DBMS

**Data-Definition Language** — deals with the **schema** (`CREATE TABLE`, `DROP TABLE`, `ALTER TABLE`). Note: `ALTER TABLE ADD` fills existing rows with `NULL`, so `NOT NULL` is disallowed there.

## DML
subject: DBMS

**Data-Manipulation Language** — deals with **tuples / data** (`INSERT`, `DELETE`, `UPDATE`) plus **Querying / Retrieval** (which is high-weightage in GATE). `DELETE FROM R;` keeps `R`'s schema intact.

## Alphabet
subject: TOC

A finite, non-empty set of symbols denoted `Σ` (e.g., `{0, 1}` or `{a, b}`). `Σ*` denotes the set of all finite strings over `Σ`, including the empty string `ε`.

## DFA
subject: TOC

**Deterministic Finite Automaton** — 5-tuple `(Q, Σ, δ, q₀, F)` with `δ: Q × Σ → Q`. Exactly **one** next state per `(state, symbol)` pair; no `ε`-moves or missing transitions.

## NFA
subject: TOC

**Nondeterministic Finite Automaton** — `δ: Q × (Σ ∪ {ε}) → 2^Q`. Adds multi-branching, `ε/λ`-moves, and missing/dead transitions (`∅`). Same expressive power as DFAs (**Regular languages**).

## ε-closure
subject: TOC

The set of all states reachable from state `q` (or subset `S`) by following **zero or more `ε`-transitions** without reading any input symbol. Always includes `q` itself.

## Minimal DFA
subject: TOC

The **unique** DFA (up to state renaming) with the fewest possible states accepting a regular language `L`. For an `n`-state NFA, its equivalent minimal DFA has **`k ≤ 2^n`** states.

## Distinguishability
subject: TOC

Two states `p, q` are **distinguishable** (`p ≢ q`) if there exists a string `w ∈ Σ*` where one ends in `F` and the other in `Q − F`. Otherwise they are equivalent (`p ≡ q`) and merge during minimization.

## Product Automaton
subject: TOC

Runs two DFAs `M₁` and `M₂` in parallel over states `(q, p) ∈ Q₁ × Q₂`. Used for closure operations (`∩`, `∪`, `−`, `Δ`). If unspecified in GATE, **intersection (`∩`)** is the default.

## Regular Expression
subject: TOC

A declarative pattern describing a regular language built from `∅, ε, a ∈ Σ` using union (`+`/`|`), concatenation, and Kleene star (`*`). Precedence: `() > * / + > concat > union`.

## Kleene Star
subject: TOC

Unary closure operator `R* = ⋃_{k≥0} R^k` generating **zero or more** concatenations of strings from `R`. Always contains `ε` (`∅* = ε`, `ε* = ε`, `(R*)* = R*`).

## State Elimination
subject: TOC

Converts a finite automaton into an equivalent regex by repeatedly bypassing intermediate state `t` using `s —E→ t(loop F) —G→ u` ⇒ `s —EF*G→ u`, merging parallel edges with `+`.

## Von Neumann Architecture
subject: COA

Stored-program computer design where **instructions and data share main memory**. CPU coordinates ALU, Control Unit, and Registers over a shared system bus.

## Byte-Addressable
subject: COA

Each unique memory address points to **1 byte (8 bits)**. Standard modern memory organization; `512 MB` byte-addressable RAM needs `log₂(2²⁹) = 29` address bits.

## Word-Addressable
subject: COA

Each unique memory address points to **1 word** (CPU-defined fixed group of bits, e.g., 16/32 bits). Always multiply `#locations × word_size` for total bits.

## Big-Endian
subject: COA

Byte ordering where the **Most Significant Byte (MSB)** is stored at the **lowest memory address** (e.g., `0x12345678` → `12 34 56 78`). Used in network byte order and PowerPC/Sun.

## Little-Endian
subject: COA

Byte ordering where the **Least Significant Byte (LSB)** is stored at the **lowest memory address** (e.g., `0x12345678` → `78 56 34 12`). Default on Intel x86, AMD64, and ARM.

## MAR
subject: COA

**Memory Address Register** — holds the memory address placed on the unidirectional Address Bus. **`Size(MAR) = #address lines = log₂ N`** (`2^A = N` addressable units).

## MBR
subject: COA

**Memory Buffer Register** (also called **MDR**) — holds data sent to or received from memory via the bidirectional Data Bus. **`Size(MBR) = #data lines = word size`**.

## System Bus
subject: COA

Shared electrical wires connecting CPU, Memory, and I/O (**1 line = 1 bit**). Address Bus is unidirectional; Data Bus is bidirectional; Control Bus is partly bidirectional overall (each *individual* line unidirectional).

## Memory Interleaving
subject: COA

Distributing addresses across multiple memory chips/banks. **High-order (MSB)** keeps consecutive addresses in one chip; **low-order (LSB)** spreads them round-robin for overlapped/parallel access.

## Active-Low Control
subject: COA

Control pin triggered by logic **`0`** (drawn with a bubble or overbar, e.g., `CS̅`, `RE̅`, `WE̅`). Match active-low `CS̅` with a **NAND (active-low)** decoder; active-high `CS` with an **AND** decoder.

## Relational Model
subject: DBMS

Data model proposed by **E. F. Codd (1970)** representing data as mathematical **relations** (tables). Requires a primary key and forbids duplicate tuples (set semantics).

## Relation
subject: DBMS

A table consisting of a **relation schema** (columns/attributes) and a **relation instance** (finite set of tuples). Formally a subset of `D₁ × D₂ × … × Dₙ`.

## Tuple
subject: DBMS

A single **row** of a relation representing one record/entity instance. In the strict Relational Model, all tuples in a relation must be distinct.

## Attribute
subject: DBMS

A named **column** of a relation representing a property of the entity (e.g., `RollNo`, `Name`). Each attribute draws atomic values from its domain.

## Degree
subject: DBMS

The **number of attributes (columns)** in a relation schema. Also called *arity* (remains fixed unless schema is altered via `ALTER TABLE`).

## Cardinality
subject: DBMS

The **number of tuples (rows)** currently present in a relation instance. Changes dynamically with `INSERT` and `DELETE`.

## Domain
subject: DBMS

The set of **atomic, valid values** permitted for an attribute (e.g., `int`, `char(10)`). If finite domains have sizes `|D₁|, |D₂|`, max tuples = `|D₁|·|D₂|`.

## NULL
subject: DBMS

A special marker denoting a **missing, unknown, or inapplicable** value (not `0` or `""`). Permitted in `UNIQUE` columns and FKs; **forbidden in `PRIMARY KEY`**.

## Self-Referencing
subject: DBMS

A foreign key in table `R` that references a candidate key / primary key in the **same table `R`** (e.g., `EMPLOYEE.Super_ssn → EMPLOYEE.Ssn`).

## ON DELETE CASCADE
subject: DBMS

Referential-integrity policy declared on the **child table**: deleting a referenced parent row automatically deletes all referencing child rows recursively.

## Transition Function
subject: TOC

Function `δ` governing automaton moves: `Q × Σ → Q` for DFAs; `Q × (Σ ∪ {ε}) → 2^Q` for NFAs / `ε`-NFAs.

## Accepting State
subject: TOC

A state in `F ⊆ Q` (drawn with a **double circle**). A string is accepted iff after reading all symbols, computation ends in some state `q ∈ F`.

## Dead State
subject: TOC

A non-accepting **trap state** whose outgoing transitions on all symbols loop back to itself. Required to complete DFAs for languages like "starts with `a`".

## Unreachable State
subject: TOC

A state with **no directed path** from the start state `q₀`. Must always be removed first during DFA minimization.

## Equivalent States
subject: TOC

Two states `p ≡ q` that agree on acceptance (`F` vs `Q − F`) for **every** suffix string `w ∈ Σ*`. Merged into a single state in the minimal DFA.

## Complement
subject: TOC

`L̄ = Σ* − L`. For a complete DFA, swapping `F ↔ Q − F` yields `L̄` with **`#states(mDFA(L)) = #states(mDFA(L̄))`**. **Fails for NFAs!**

## Extended Transition
subject: TOC

`δ*(q, w)` extends `δ` from single symbols to full strings `w ∈ Σ*`: `δ*(q, ε) = q` and `δ*(q, xa) = δ(δ*(q, x), a)`.

## Null Move
subject: TOC

An `ε` (or `λ`) transition that moves between states **without consuming any input symbol**. *(Conceptually distinct from the empty string `ε`.)*

## Regular Language
subject: TOC

Any language accepted by a **DFA**, **NFA**, `ε`-NFA, or described by a **Regular Expression** — all four have identical expressive power.

## Subset Construction
subject: TOC

Algorithm converting an `n`-state NFA into an equivalent DFA whose states are **reachable subsets** `S ⊆ Q` (at most `2^n` states; accept iff `S ∩ F ≠ ∅`).

## Stored-Program
subject: COA

Principle (Von Neumann) where program **instructions and data reside in the same main memory**, enabling general-purpose programmable execution.

## Main Memory
subject: COA

Primary addressable RAM organized as a 2D matrix: **rows = `#locations`**, **columns = `#bits/location`**.

## Address Bus
subject: COA

Bus carrying memory/device addresses from CPU to Memory/I/O. **Always unidirectional**; width `A` bits addresses `2^A` locations (`Size = MAR`).

## Data Bus
subject: COA

**Bidirectional** bus transferring data or instructions between CPU and Memory/I/O. Width = `Size(MBR)` = CPU word size.

## Control Bus
subject: COA

Carries control/timing signals (`Read`, `Write`, `Interrupt`, `Clock`). **Partly bidirectional overall**, while **each individual line is unidirectional**.

## Chip Select
subject: COA

Enable pin (`CS` or active-low `CS̅`) selecting a memory chip onto the shared bus. **At most one chip active** at any instant (`N` chips → `N + 1` valid states).

## Decoder
subject: COA

Combinational circuit (`k × 2^k`) turning `k` address/select lines into one-hot chip/row enables. Active-low `CS̅` → **NAND**; active-high `CS` → **AND**.

## Vertical Expansion
subject: COA

Increasing **number of memory locations (rows)** while keeping word width fixed (e.g., `16×8 → 64×8`). **Requires a decoder** to drive `CS` lines.

## Horizontal Expansion
subject: COA

Increasing **word width (columns)** while keeping `#locations` fixed (e.g., `16×8 → 16×16`). Uses **same address lines (no decoder)** and splits the data bus.

## Register Transfer Notation
subject: COA

**RTN** shorthand for micro-operations: `<MAR>` = contents at address `MAR`. Read = `MBR ← <MAR>`, Write = `<MAR> ← MBR`.

## High-Order Interleaving
subject: COA

Using **MSB address bits** to select the memory chip/bank. Keeps consecutive addresses inside one chip; easy expansion, poor overlapped sequential access.

## Low-Order Interleaving
subject: COA

Using **LSB address bits** to select the memory chip/bank. Spreads consecutive addresses round-robin across chips for **overlapped/parallel access**.
