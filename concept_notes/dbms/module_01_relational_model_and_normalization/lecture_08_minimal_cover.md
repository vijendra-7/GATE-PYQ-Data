## 1. Core Definition & Contrast with `F⁺`

For a [[Functional Dependency]] set `F` on a [[Relation]] `R`, expansion yields the unique [[FD Set Closure]] `F⁺ = { g | F ⊨ g }`, whereas shrinking yields a minimal cover `Fm` (also written `Fc` or `Fr`).

```formula
Fm ≡ F  (Fm covers F  and  F covers Fm)
1. Single attribute on RHS of every FD  (standard canonical form)
2. No extraneous attribute on any LHS  (replacing X → A with Y → A, Y ⊂ X breaks Fm ≡ F)
3. No redundant FD  (removing any FD breaks Fm ≡ F)
```

```figure
id: dbms_5d_cover_equiv
caption: Figure 1 — Minimal cover Fm must be logically equivalent to F (mutual closure coverage) while remaining irreducible.
```

| Property | Closure `F⁺` | Minimal Cover `Fm` |
| :--- | :--- | :--- |
| Direction | Expand `F` via [[Armstrong's Axioms]] | Shrink `F` by removing redundancies |
| Equivalent to `F`? | Yes (`F⁺ ≡ F`) | Yes (`Fm ≡ F`) |
| Unique? | **Yes** | **No** |
| Fixed number of FDs? | Yes | **No** (can vary across covers) |

Classic starter example: `Pay(E, G, S)` with `E → GS, G → S` decomposes to `{ E → G, E → S, G → S }`; dropping redundant `E → S` yields `Fm = { E → G, G → S }`.

```summary
Fm is an irreducible FD set equivalent to F — unlike F⁺, neither the set nor its cardinality need be unique.
```

## 2. Testing Extraneous Attributes vs. Redundant FDs

Always separate the two closure rules — mixing up *whether to drop the FD first* causes most exam errors.

| Test | Drop FD First? | Closure Computed | Delete Condition |
| :--- | :--- | :--- | :--- |
| **LHS extraneous** `A` in `XA → Y` | **NO** — keep entire `F` | `X⁺` in `F` | `Y ⊆ X⁺` |
| **Redundant FD** `X → A` (single RHS) | **YES** — form `F - { X → A }` | `X⁺` in `F - { X → A }` | `A ∈ X⁺` |

```aside
label: Watch out.
tone: warn
Three high-yield traps:
- Dropping XA → Y before testing LHS A causes false negatives (in { AB → C, A → B }, A⁺ without AB → C is { A, B } ∌ C, missing that B is extraneous).
- Replacing XA → Y with X → Y before testing LHS A causes false positives (circularly puts X → Y into the set so X⁺ trivially contains Y).
- Testing A ∈ (α - A)⁺ instead of β ⊆ (α - A)⁺ is only sufficient, NOT necessary (fails on { A → C, AB → C }, where B is extraneous even though B ∉ A⁺).
```

```figure
id: fd_split_combine_matrix
caption: Figure 2 — Decomposition splits multi-attribute RHS before redundant-FD checks; union recombines identical LHS in Korth's display style.
```

**3-Step Algorithm:**
```steps
1 | Simplify RHS | Decompose every X → B₁...Bₖ into single-attribute RHS FDs.
2 | Remove LHS extraneous | Drop one extraneous LHS attribute at a time (if Y ⊆ X⁺ in full current F).
3 | Drop redundant FDs | Remove X → A permanently if A ∈ X⁺ in (current F - { X → A }).
```

Steps 2 and 3 can be executed in **any order or interleaved**; running Step 2 first saves time in general. Never delete two simultaneously extraneous attributes (e.g., `P` and `Q` in `PQ → R` under `{ P → QR, Q → R, P → Q, PQ → R }`) — pick one and re-test.

```quiz
q: Given F = { AB → C, A → B }, which attributes on the LHS of AB → C are extraneous?
a | Only A | B⁺ = { B }, which does not contain C.
*b | Only B | Correct! In the full set F, A⁺ = { A, B, C } contains C, so B is extraneous, while B⁺ = { B } misses C.
c | Both A and B | Removing both leaves ∅ → C, which is invalid.
d | Neither A nor B | Computing A⁺ in F - { AB → C } omits AB → C and gives a false negative.
explain: Always compute the remaining LHS closure in the ENTIRE unmodified set F.
- Test B: compute A⁺ in F. A → B gives { A, B }; AB → C gives { A, B, C }. Since C ∈ A⁺, B is extraneous.
- Test A: compute B⁺ in F. B⁺ = { B }, which does not contain C, so A is NOT extraneous.
- Equivalence check: { A → C, A → B } covers AB → C via augmentation and shares the exact closure of F.
trap: Do NOT drop AB → C before computing A⁺ — doing so gives A⁺ = { A, B }, which wrongly flags B as non-extraneous.
```

```summary
Keep the FD in F to test LHS extraneity (check Y ⊆ X⁺); remove the FD from F to test FD redundancy (check A ∈ X⁺).
```

## 3. Non-Uniqueness, Cardinality, and Korth vs. Navathe

For `F = { A → BC, B → AC, C → AB }`, splitting RHS produces 6 FDs, yielding **different-sized** minimal covers depending on removal order:
- `Fm1 = { A → C, B → C, C → A, C → B }` (**4 FDs**; Korth: `{ A → C, B → C, C → AB }`).
- `Fm2 = { A → B, B → C, C → A }` (**3 FDs**; same in Korth).
- `Fm3 = { A → B, B → A, B → C, C → B }` (**4 FDs**; Korth: `{ A → B, B → AC, C → B }`).

**Minimal ≠ Minimum:** Minimal cover means *inclusion-minimal* (irreducible), not globally smallest. If a question asks for a unique count across multiple minimal covers, additional criteria must be stated: (1) smallest number of FDs, or (2) smallest total attribute length.

**Canonical Cover = Minimal Cover = Irreducible FD Set**. Navathe keeps single-attribute RHS (footnote 5 allows combining via union while remaining a minimal cover); Korth combines FDs sharing the same LHS after minimization.

| Quick Example | Minimal Cover(s) |
| :--- | :--- |
| `R(w,x,y,z)`, `F = { x→w, wz→xy, y→wxz }` | `{ x → w, wz → y, y → x, y → z }` |
| `R(A,B,C)`, `F = { A→BC, B→C, A→B, AB→C }` | `{ A → B, B → C }` |
| `R={A..H}`, `F = { AC→G, D→EG, BC→D, CG→BD, ACD→B, CE→AG }` | `{ AC→B, D→EG, BC→D, CG→B, CE→A }`, `{ AC→B, D→EG, BC→D, CG→D, CE→A }` (plus 2 more!) |

```quiz
q: For F = { A → BC, B → AC, C → AB }, what is true about the number of FDs in a single-RHS minimal cover of F?
a | Every minimal cover of F has exactly 3 FDs | Fm1 = { A → C, B → C, C → A, C → B } is irreducible and has 4 FDs.
b | Every minimal cover of F has exactly 4 FDs | Fm2 = { A → B, B → C, C → A } is irreducible and has 3 FDs.
*c | Different minimal covers can have 3 or 4 FDs | Correct! Cycles have 3 FDs and bidirected stars have 4 FDs; both are irreducible.
d | F has a unique minimal cover | Symmetrical deletion orders yield 5 distinct minimal covers.
explain: Minimal cover means irreducible (no FD or attribute can be removed), NOT minimum cardinality.
- Removing A → B and B → A yields Fm1 = { A → C, B → C, C → A, C → B } (4 FDs, irreducible).
- Removing A → C, B → A, and C → B yields Fm2 = { A → B, B → C, C → A } (3 FDs, irreducible).
- Removing A → C and C → A yields Fm3 = { A → B, B → A, B → C, C → B } (4 FDs, irreducible).
trap: Never answer "how many FDs are in the minimal cover?" assuming a single universal count — without Navathe's extra tie-breaking criteria (smallest FD count or smallest total length), the count can vary.
```

```summary
Canonical cover, minimal cover, and irreducible FD set are identical concepts; only Korth's combined-RHS formatting differs from Navathe's single-RHS form.
```
