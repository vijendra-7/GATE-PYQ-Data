# Lecture 8 · Minimal Cover of FDs (Short Note)
Shrinking a [[Functional Dependency]] set `F` into an irreducible equivalent cover `Fm` (aka canonical cover `Fc`).

- **Closure vs. Cover:** `F⁺` expands `F` and is **unique**; `Fm` shrinks `F` (`Fm ≡ F`) and is **not unique** (nor is its FD count fixed).
- **3 Conditions of `Fm`:** (1) single attribute on every RHS, (2) no extraneous attribute on any LHS, (3) no redundant FD (removing any FD or attribute breaks `Fm ≡ F`).
- **3-Step Algorithm:** (1) split all RHS into single attributes → (2) remove extraneous LHS attributes → (3) remove redundant FDs; Steps 2 & 3 can run in **any order** or be interleaved (doing Step 2 first generally saves time).
- **LHS Extraneous Test (keep FD!):** In `XA → Y`, `A` is extraneous iff `Y ⊆ X⁺` computed in the **full unmodified `F`** (dropping the FD first gives false negatives; replacing `XA → Y` with `X → Y` first gives circular false positives).
- **Redundant FD Test (drop FD!):** For single-RHS `X → A`, remove `X → A` **first**, then delete it permanently iff `A ∈ X⁺` in `F - { X → A }`.
- **Two Classic Traps:** Never delete two simultaneously extraneous attributes at once (update `F` and re-test). Checking `A ∈ (α - A)⁺` is only sufficient, **not necessary** — always check `β ⊆ (α - A)⁺` (fails on `{ A → C, AB → C }`).
- **Minimal ≠ Minimum:** Minimal means *irreducible*, not smallest cardinality (`{ A→BC, B→AC, C→AB }` yields 3-FD cycles and 4-FD stars). Asking "how many FDs?" needs extra criteria (smallest FD count or smallest total length).
- **Korth vs. Navathe:** Canonical cover = minimal cover = irreducible FD set; Navathe keeps single-attribute RHS (footnote 5 allows combining), while Korth combines identical-LHS FDs via union (`{ A→B, A→C }` vs `{ A→BC }`).
