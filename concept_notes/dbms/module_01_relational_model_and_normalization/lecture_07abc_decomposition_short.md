# Lecture 7ABC · Decomposition, Lossless Join & Dependency Preservation (Short Note)
One-page exam cheat sheet covering natural join, anomalies, lossless vs lossy tests, and FD preservation.

- **Natural Join (`R₁ ⋈ R₂`):** Match equal values on **all** common column names (`C = R₁ ∩ R₂`), keeping each shared column once; dangling rows drop; if `C = ∅`, it becomes Cartesian product `R₁ × R₂` (`|R₁| × |R₂|` rows).
- **FDs & Anomalies:** FDs come from the **domain / DB owner** and apply **globally** across the database. Non-key FDs cause redundancy plus **Update**, **Insertion** (Type 1: repeat parent; Type 2: parent-only blocked), and **Deletion** anomalies. **NULLs fail** because PKs cannot be NULL ([[Entity Integrity]]).
- **Valid Decomposition (`Attribute Preservation`):** Every `Rᵢ ⊆ R` AND `⋃ Rᵢ = R` (overlap allowed; losing or inventing attributes is invalid).
- **"Lossy" ≠ Losing Rows:** `R₁ ⋈ … ⋈ Rₘ ⊇ R` **always** holds. Lossy means strict superset (`⊃`) on *some* valid instance → **spurious tuples** → loss of knowledge.
- **Binary Lossless Test:** `{R₁, R₂}` is lossless ⟺ `(R₁ ∩ R₂) → R₁` **OR** `(R₁ ∩ R₂) → R₂` in `F⁺` (shared columns form a [[Superkey]] of `R₁` or `R₂`, *not necessarily of `R`*).
- **Schema, Never Instance:** FDs, keys, normal forms, losslessness, and DP are **schema properties**. A clean join on one sample instance proves nothing (e.g., `R(a,b,c)`, `{a→b, a→c}`, `{ab, bc}` passes `{(2,3,4)}` yet fails `{(2,3,4),(3,3,5),(4,3,5)}`).
- **FD Projection (`Fᵢ`):** `Fᵢ = { X → Y ∈ F⁺ | X ∪ Y ⊆ Rᵢ }` — **project from `F⁺`, NOT just `F`!** Watch hidden multi-attribute FDs like `BC → A` or `CD → B`.
- **4 Universal Subset Laws:** `(⋃ Fᵢ)⁺ ⊆ F⁺` **always** | `F⁺ ⊂ (⋃ Fᵢ)⁺` **never** | `=` means **DP** (check FDs without joins) | `⊂` means **non-DP** (joins required; e.g., `A→C` *is* preserved by `{AB, BC}` via transitivity!).
- **Priority & Independence:** **Lossless is mandatory; DP is desirable.** All 4 combos exist — even [[Third Normal Form|3NF]] tables like `{AB, CD}` with `F = {A→B, C→D}` can be **DP + Lossy**!
- **Alias & Goals:** **Lossless-Join ≡ Non-Additive Join** (zero spurious tuples). `1NF → 2NF → 3NF → BCNF` reduces FD redundancy down to **`0%` redundancy due to FDs** *(other redundancy like MVDs may remain)*.
- **Non-Binary (`k ≥ 3`) Rule:** **DP test stays identical** (`(⋃ Fᵢ)⁺ = F⁺` — e.g., Ullman 4-cycle `R(ABCD), {AB, BC, CD}` preserves `D → A`!). For **lossless/lossy**, **NEVER** pairwise-join 2-by-2 tables — use **The Chase Test**!
