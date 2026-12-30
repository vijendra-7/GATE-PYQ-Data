## 1. BCNF Definition & 3NF Comparison

A [[Relation]] `R` is in **[[Boyce-Codd Normal Form]] (BCNF)** iff for every non-trivial [[Functional Dependency]] `X → A` (`A ∉ X`) that holds in `R`, **`X` is a [[Superkey]]**.

| Normal Form | Allowed Non-Trivial FD `X → A` | Violating Non-Trivial FD `X → A` |
| :--- | :--- | :--- |
| **[[Third Normal Form]] (3NF)** | `X` is [[Superkey]] **OR** `A` is [[Prime Attribute]] | `X` is not [[Superkey]] **AND** `A` is [[Non-Prime Attribute]] |
| **[[Boyce-Codd Normal Form|BCNF]]** | `X` is [[Superkey]] | `X` is not [[Superkey]] *(even if `A` is prime!)* |

- **3NF but NOT BCNF** ⟺ `∃` non-trivial FD `X → A` where `X` is **not** a [[Superkey]] and `A` is a **[[Prime Attribute]]**.
- **Hierarchy:** **`BCNF ⊂ 3NF ⊂ 2NF ⊂ 1NF`**.
- **Why 3NF still has redundancy:** `Non-SK → Prime` repeats facts (e.g., `R(A, B, C, D)` with `AB ↔ CD, A → C` storing `(Jaipur, Rajasthan)` 10,000 times). Splitting `(District, State)` stores it once.

```figure
id: dbms_5c_ck_vs_sk
caption: Figure 1 — BCNF requires every non-trivial FD's LHS to sit on or above the Candidate Key / Superkey boundary.
```

```quiz
q: Consider a relational table R that is in 3NF, but not in BCNF. Which statement is TRUE? (GATE CSE 2020 Q36)
*a | R has a nontrivial FD X → A, where X is not a superkey and A is a prime attribute. | Correct! That is the exact gap between 3NF and BCNF.
b | R has a nontrivial FD X → A, where X is not a superkey, A is non-prime, and X is not a proper subset of any key. | That violates 3NF too.
c | R has a nontrivial FD X → A, where X is not a superkey, A is non-prime, and X is a proper subset of some key. | That violates 2NF and 3NF.
d | A cell in R holds a set instead of an atomic value. | That violates 1NF.
explain: A relation satisfies 3NF iff every non-trivial FD `X → A` has either `X` as a superkey or `A` as a prime attribute. To fail BCNF while staying in 3NF, `X` cannot be a superkey — forcing `A` to be a prime attribute.
trap: Options (b) and (c) both have a non-prime RHS, so neither can stay in 3NF.
```

```summary
BCNF removes 3NF's prime-attribute loophole: every non-trivial FD must have a superkey on the LHS.
```

## 2. Transitive, Partial & Binary-Relation Facts

| Statement | True / False | Reason |
| :--- | :---: | :--- |
| Any relation with 2 attributes `R(A, B)` is in BCNF | **True** | All 4 FD cases (`∅`, `A→B`, `B→A`, both) make every LHS a [[Superkey]]. |
| Every CK has 1 attribute ⇒ 2NF | **True** | A 1-attribute CK has no proper non-empty subset (no partial FD possible). |
| Prime attribute transitively dependent on CK in 3NF | **True** | 3NF allows `Non-SK → Prime` (e.g., `AB ↔ CD, A → C`). |
| Prime attribute transitively dependent on CK in BCNF | **False** | If `CK → β → A`, BCNF forces `β` to be a SK, contradicting transitive FD! |

```aside
label: Watch out.
tone: warn
Avoid the slogans *"2NF = no partial FD"* or *"3NF = no transitive FD"* — both restrict only **[[Non-Prime Attribute]]s**. Only **[[Boyce-Codd Normal Form|BCNF]]** forbids partial and transitive FDs to *both* prime and non-prime attributes. Also remember `R(A,B,C,D)` with `AB → CD, C → D`: every non-prime (`C, D`) is fully dependent on CK `AB` (passes 2NF!), yet `C → D` fails 3NF!
```

```quiz
q: Which of the following statements is TRUE? (GATE CSE 2012 Q2)
a | Every relation in 3NF is also in BCNF. | False! 3NF allows Non-SK → Prime, which violates BCNF.
b | A relation R is in 3NF if every non-prime attribute is fully functionally dependent on every key of R. | False! That guarantees 2NF only (counterexample: AB → CD, C → D).
*c | Every relation in BCNF is also in 3NF. | Correct! BCNF is strictly stronger than 3NF.
d | No relation can be in both BCNF and 3NF. | False! Every BCNF relation is in 3NF.
explain: BCNF requires the LHS of every non-trivial FD to be a superkey, which automatically satisfies 3NF's weaker condition (`LHS is superkey OR RHS is prime`).
trap: Option (b) describes **2NF**, not 3NF — `R(A,B,C,D)` with `{AB → CD, C → D}` has CK `AB`, non-primes `{C, D}` fully dependent on `AB`, yet fails 3NF via `C → D`!
```

```summary
Every 2-attribute relation is automatically in BCNF, and BCNF bans every partial or transitive FD — even to prime attributes.
```

## 3. [[Armstrong's Axioms]] Quick Reference (Recap)

**Core Axioms (sound & complete for [[FD Set Closure]] `F⁺`):**
- **Reflexivity:** `Y ⊆ X ⊢ X → Y`
- **Augmentation:** `X → Y ⊨ XZ → YZ`
- **Transitivity:** `X → Y, Y → Z ⊨ X → Z`

**Derived Rules:**
- **Decomposition:** `X → YZ ⊨ X → Y, X → Z`
- **Union:** `X → Y, X → Z ⊨ X → YZ`
- **Left Augmentation:** `X → Y ⊢ XZ → Y`
- **[[Pseudotransitivity]]:** `X → Y, YZ → W ⊨ XZ → W`
- **Addition:** `X → Y, Z → W ⊢ XZ → YW`

**Invalid (NEVER use):** `XZ → YZ ⊭ X → Y` (cannot cancel `Z`) and `(X → Y, W → Y) ⊭ X → W`.

```figure
id: dbms_5d_infer_test
caption: Figure 2 — Armstrong's axioms are sound and complete: use attribute closure X⁺ in practice to test logical implication X → Y.
```

```summary
End of Lecture 6E. Master all 16 problems & GATE PYQs in the Practice deck, then skim the Short Note.
```
