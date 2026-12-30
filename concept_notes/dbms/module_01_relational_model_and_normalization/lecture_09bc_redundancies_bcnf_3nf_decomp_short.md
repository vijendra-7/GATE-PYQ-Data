# Lec 15–16 · Redundancies, BCNF & 3NF Decomposition (Short Note)
Quick-revision cheat sheet for FD/MVD redundancies, BCNF decomposition, and 3NF synthesis.

* **FD Redundancy Rule:** Only a [[Non-Trivial FD]] `X → Y` where `X` is **NOT** a [[Superkey]] can cause redundancy. Trivial FDs and superkey-LHS FDs never do.
* **[[Boyce-Codd Normal Form|BCNF]] vs All Redundancies:** BCNF eliminates **100% of FD-caused redundancy** (GATE CSE 2002), but **NOT** MVD-caused redundancy (e.g., `Students(Sid, Cid, Movie)` combining independent many-to-many relationships).
* **[[Third Normal Form|3NF]]:** May still contain FD-caused redundancies.
* **2-Attribute Lemma:** Every relation `R(A, B)` is **always in BCNF**.
* **Schema NF:** `{R1, …, Rn}` is in `X-NF` iff each individual `Ri` is in `X-NF`; a *good* decomposition must also be **lossless** (e.g., `R1(AB), R2(CD)` from `R(ABCD)` is BCNF but **lossy**!).
* **BCNF Algorithm (lossless guaranteed):** Pick violating `X → α` (`X` not SK, `X ∩ α = ∅`) → `R1 = X+`, `R2 = (R − X+) ∪ X`; recurse. Different violation orders can yield different schemas.
* **Classic Counterexample:** `R(A, B, C)` with `{AB → C, C → B}` has **NO** lossless + dependency-preserving BCNF decomposition.
* **3NF Synthesis (Bernstein):** (1) Minimal cover `G`, (2) one schema per LHS `X` with `X ∪` its RHSs in `G`, (3) add a CK of `R` if missing, (4) drop redundant subset schemas. Guarantees **3NF + lossless + dependency preserving**.

* **Fundamental Guarantees:** **3NF + Lossless + DP** is **ALWAYS** possible; **BCNF + Lossless** is **ALWAYS** possible; **BCNF + Lossless + DP** is *NOT* always possible.
* **Master Comparison:** Lose FDs? 3NF **No** · BCNF/4NF Possible | FD redundancy? 3NF Possible · BCNF/4NF **No** | MVD redundancy? 3NF/BCNF Possible · 4NF **No**.
* **DP Revisited:** **Deletion can NEVER violate an FD** (no FD check needed!). On insert/update: DP = every FD enforced *individually*; non-DP = some FDs need **joins** (so 3NF is preferred as the minimal relaxation of BCNF!).
