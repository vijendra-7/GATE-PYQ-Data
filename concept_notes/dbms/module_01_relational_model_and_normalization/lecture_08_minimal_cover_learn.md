## 1. Shrinking vs. Expanding an FD Set

Before computing a minimal cover, recall what a [[Functional Dependency]] enforces: in a [[Relation]] `R`, `A₁, ..., Aₙ → B₁, ..., Bₘ` means that whenever two [[Tuple|tuples]] agree on all attributes `A₁, ..., Aₙ`, they must also agree on all attributes `B₁, ..., Bₘ`, generalizing the idea of a key (the lecture slide prints `Bₙ` on both sides, though the two sets need not have the same size).

**Intuition / Analogy:** Think of a set of [[Functional Dependency|FDs]] `F` as a recipe book of business rules. When you **expand** `F` using [[Armstrong's Axioms]], you write down every possible rule that follows from the originals — that giant expanded book is the [[FD Set Closure]] `F⁺`. A minimal cover goes in the **opposite direction**: you cross out every rule and every input condition that can already be deduced from the remaining rules, producing the leanest equivalent rulebook that preserves the exact same meaning.

**Formal Rule:** For any FD set `F`, its closure is `F⁺ = { g | g is an FD and F ⊨ g }`, and `F ≡ F⁺` because `F` covers `F⁺` and `F⁺` covers `F`. Whereas `F⁺` is **always unique** for a given `F`, a minimal cover `Fm` (also called a canonical cover `Fc` or irreducible set of FDs `Fr`) need **not** be unique.

```formula
F⁺ = { g | F ⊨ g }    (unique — expand F)
Fm ≡ F  ⟺  Fm covers F  and  F covers Fm    (need NOT be unique — shrink F)
Irreducible: removing ANY FD or ANY attribute from Fm yields Result ≢ F
```

```figure
id: dbms_5d_fplus_tree
caption: Figure 1 — Expanding F produces the unique closure F⁺; minimal cover moves in the opposite direction to shrink F while keeping the same closure.
```

In Elmasri and Navathe's standard formulation, a set of FDs `Fm` is a minimal cover of `F` if it satisfies three conditions:

```steps
1 | Single-attribute RHS | Every FD in Fm has exactly one attribute on its right-hand side (canonical/standard form).
2 | No extraneous LHS attribute | Replacing any X → A in Fm with Y → A (where Y ⊂ X) breaks equivalence with F.
3 | No redundant FD | Removing any FD from Fm breaks equivalence with F.
```

**Worked Walkthrough — `Pay(Employee, Grade, Salary)`:** Consider the small relation `Pay(E, G, S)` with `E → GS` and `G → S`. Splitting the RHS gives `F = { E → G, E → S, G → S }`. Is `F` minimal?

| Step | Action | Verification | Status |
| :--- | :--- | :--- | :--- |
| Check `E → S` | Temporarily drop `E → S` | In `{ E → G, G → S }`, `E⁺ = { E, G, S }` contains `S` | Redundant — remove |
| Check `E → G` | Temporarily drop `E → G` | In `{ G → S }`, `E⁺ = { E }` misses `G` | Essential — keep |
| Check `G → S` | Temporarily drop `G → S` | In `{ E → G }`, `G⁺ = { G }` misses `S` | Essential — keep |

Deleting `E → S` leaves `Fm = { E → G, G → S }`, which is equivalent to `F` and irreducible — no FD and no attribute can be dropped without losing logical implication.

```figure
id: dbms_5d_cover_equiv
caption: Figure 2 — Testing FD set equivalence: Fm ≡ F holds iff every FD in F follows from Fm and every FD in Fm follows from F.
```

```summary
A minimal cover Fm is an irreducible FD set equivalent to F (Fm⁺ = F⁺): unlike the unique closure F⁺, a single F can have multiple minimal covers.
```

## 2. Extraneous Attributes on the Left-Hand Side (and the Classic Mistake)

An attribute inside a multi-attribute left-hand side is **extraneous** if dropping it leaves an FD set logically equivalent to the original `F`. Checking this correctly requires paying close attention to *which* FD set you compute the [[Attribute Closure]] inside.

**Intuition / Analogy:** Suppose a door lock says "press button `A` and button `B` to unlock `C`" (`AB → C`), and another rule already says "pressing `A` automatically presses `B`" (`A → B`). Button `B` is redundant as an input requirement: pressing `A` alone already gives you `B`, and together with the lock rule you still unlock `C`. You do **not** tear off the lock label before testing whether `A` unlocks `C` — you check what `A` can already trigger under the full rulebook!

**Formal Rule:** Given FD set `F` containing `XA → Y` (where `X` is a set of attributes, `A` is a single attribute, and `Y` is a set of attributes), `A` is extraneous on the LHS **if and only if** `X⁺` computed **in the full original set `F`** contains all of `Y` (i.e., `F ⊨ X → Y`). Why is that mathematically exact? Letting `F' = (F - { XA → Y }) ∪ { X → Y }`, `F'` always implies `F` (augmenting `X → Y` by `A` recovers `XA → Y`), while `F` implies `F'` iff `Y ⊆ X⁺` under `F`.

```formula
In F = { XA → Y, ... }  (A = single attribute):
A is extraneous on LHS  ⟺  Y ⊆ X⁺  (computed in the ENTIRE set F!)
```

**Worked Walkthrough 1 — `F = { AB → C, A → B }`:**

- **Is `B` extraneous in `AB → C`?** Keep all of `F` intact and compute `A⁺` in `F`: `A → B` gives `{ A, B }`, and `AB → C` gives `{ A, B, C }`. Because `C ∈ A⁺`, `B` **is extraneous**. Replacing `AB → C` with `A → C` yields `F' = { A → C, A → B }`, which is equivalent to `F` (in `F`, `A⁺ = ABC`; in `F'`, `(AB)⁺ = ABC`).
- **Is `A` extraneous in `AB → C`?** Compute `B⁺` in `F`: `B⁺ = { B }`. Because `C ∉ B⁺`, `A` is **not** extraneous.

```aside
label: Watch out.
tone: warn
Two opposite ways students break the LHS extraneity test:
1. Removing the FD first (False Negative): On F = { AB → C, A → B }, if you drop AB → C first and compute A⁺ in { A → B }, you get A⁺ = { A, B }, which misses C — falsely concluding B is NOT extraneous!
2. Replacing XA → Y with X → Y first (False Positive): On a schema R(A, B, C, D) containing AB → C with no FD having LHS ⊆ { A } (so true A⁺ = { A } and B is NOT extraneous), if you delete B first to write A → C and then compute A⁺, you trivially get A⁺ = { A, C } — circularly marking every LHS attribute extraneous!
Always compute X⁺ inside the UNMODIFIED current set F.
```

Also watch for a subtle wording error in a standard textbook slide summary of the test: it prints "check that `({α} - A)⁺` contains `A`" instead of "contains `β`". Checking `A ∈ (α - A)⁺` is **sufficient** (because if `α - A` determines `A`, it determines all of `α` and hence `β`), yet **not necessary**: in `F = { A → C, AB → C }`, `B` is clearly extraneous in `AB → C` even though `(AB - B)⁺ = A⁺ = { A, C }` does **not** contain `B`! The true necessary-and-sufficient condition is `β ⊆ (α - A)⁺`.

**Worked Walkthrough 2 — `R(P, Q, R, S)` with `F = { P → QR, Q → R, P → Q, PQ → R }`:** Single-attribute LHS FDs (`P → QR`, `Q → R`, `P → Q`) have nothing to check on the LHS. For `PQ → R`:
- Check `P`: `Q⁺ = { Q, R }` in `F`, which contains `R` → `P` **is extraneous**. Removing `P` turns `PQ → R` into `Q → R` (duplicate of existing `Q → R`, so drop it).
- Revisit original `F` and check `Q`: `P⁺ = { P, Q, R }` in `F`, which contains `R` → `Q` **is also extraneous**.

```aside
label: Watch out.
tone: warn
When two attributes on the same LHS (or two attributes on the same RHS) are both individually extraneous under F, NEVER delete both at once! Pick ONE to delete, update F, and re-test from the updated F. In PQ → R above, deleting both P and Q would leave the nonsense dependency ∅ → R.
```

**Worked Walkthrough 3 — Checking LHS Extraneity on the 9-FD Set:** Consider `F = { AC → G, ACD → B, BC → D, CG → B, CG → D, CE → A, CE → G, D → E, D → G }`:

| FD | Attribute Tested | Remaining LHS Closure in Full `F` | Contains RHS? | Extraneous? |
| :--- | :--- | :--- | :--- | :--- |
| `AC → G` | `A` | `C⁺ = { C }` | No | No |
| `AC → G` | `C` | `A⁺ = { A }` | No | No |
| `ACD → B` | `A` | `(CD)⁺ = { C, D, E, G, A, B }` (via `D→EG, CE→A, CG→B`) | Yes (`B`) | Yes |
| `ACD → B` | `C` | `(AD)⁺ = { A, D, E, G }` | No | No |
| `ACD → B` | `D` | `(AC)⁺ = { A, C, G, B, D, E }` (via `AC→G, CG→B, CG→D, D→E`) | Yes (`B`) | Yes |
| `BC → D` | `B` / `C` | `C⁺ = { C }`, `B⁺ = { B }` | No / No | No |
| `CG → B`, `CG → D` | `C` / `G` | `G⁺ = { G }`, `C⁺ = { C }` | No / No | No |
| `CE → A`, `CE → G` | `C` / `E` | `E⁺ = { E }`, `C⁺ = { C }` | No / No | No |

Notice that in `ACD → B`, **both** `A` and `D` are individually extraneous (but not simultaneously — `C⁺ = { C }` does not contain `B`). One classroom step removes `D` to form `AC → B`, while the next slide's `F1` instead removes `A` to form `CD → B`; either replacement is logically valid because both `AC → B` and `CD → B` follow from the remaining FDs.

**Extraneous RHS Attribute (Example 3):** You can also spot extraneity directly on the RHS when working with combined FDs. In `F = { A → C, AB → CD }`, `C` is extraneous in `AB → CD` because removing `C` leaves `{ A → C, AB → D }`, where `(AB)⁺ = { A, B, C, D }` still contains `C`. Equivalently, splitting the RHS first into `{ A → C, AB → C, AB → D }` exposes `AB → C` as a redundant FD.

```summary
Test LHS extraneity of A in XA → Y by checking Y ⊆ X⁺ in the FULL current F (do not remove or alter the FD first), and never delete two extraneous attributes at once without re-testing.
```

## 3. Eliminating Redundant FDs and the 3-Step Minimal Cover Algorithm

Once you know how to test an attribute, testing an entire FD works with the **exact opposite** rule: you **must** temporarily remove the FD before computing its closure.

**Intuition / Analogy:** To check whether a single pillar in a bridge is redundant, you temporarily imagine removing that pillar and ask whether the remaining pillars still hold up the deck. If you kept the pillar in place while checking, it would trivially hold itself up!

**Formal Rule:** Split every RHS into a single attribute first (this simplifies checking so you never miss partial-RHS redundancies such as `AB → CD` when `A → C` holds). Then, for each FD `X → A` in `F`, compute `X⁺` in `F - { X → A }`. If `A ∈ X⁺` (in `F - { X → A }`), then `X → A` is **redundant** and is permanently removed.

```formula
To test whether X → A is redundant in F  (A = single attribute):
Remove X → A FIRST, then compute X⁺ in (F - { X → A }).
X → A is redundant  ⟺  A ∈ X⁺ in (F - { X → A })
```

```figure
id: fd_split_combine_matrix
caption: Figure 3 — Splitting RHS attributes (decomposition) prepares F for redundant-FD testing; combining identical LHS attributes (union) converts between Navathe and Korth forms.
```

| Test | What to Remove First? | Closure Set Used | Condition to Delete |
| :--- | :--- | :--- | :--- |
| LHS extraneous `A` in `XA → Y` | Nothing (keep entire `F`) | `X⁺` in `F` | `Y ⊆ X⁺` |
| Redundant FD `X → A` | Remove `X → A` | `X⁺` in `F - { X → A }` | `A ∈ X⁺` |

**The Complete 3-Step Minimal Cover Procedure:**

```steps
1 | Simplify all RHS (Decomposition) | Split every X → B₁B₂...Bₖ into X → B₁, X → B₂, ..., X → Bₖ (remove duplicates and trivial FDs).
2 | Remove extraneous LHS attributes | For each multi-attribute LHS FD, delete one extraneous attribute at a time if Y ⊆ X⁺ in current F.
3 | Eliminate all redundant FDs | For each FD X → A, permanently remove it if A ∈ X⁺ in (current F - { X → A }).
```

Steps 2 and 3 can be executed in **any order** and even **interleaved** — stop only when neither an attribute nor an FD can be removed. Doing Step 2 before Step 3 generally saves time because shrinking LHS sets shrinks closures and catches duplicates sooner. Also, while single-attribute RHS is not strictly mandatory to test LHS extraneity (you can test `Y ⊆ X⁺` directly), splitting RHS is kept during redundant-FD elimination.

**Worked Walkthrough — `F1` Redundant FD Elimination:** Starting from `F1 = { AC → G, CD → B, BC → D, CG → B, CG → D, CE → A, CE → G, D → E, D → G }` (all RHS already single attributes):

| Order | FD Tested | Closure of LHS in `F - { FD }` | Contains RHS? | Decision |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `AC → G` | `(AC)⁺ = { A, C }` | No | Keep |
| 2 | `CD → B` | `(CD)⁺ = { C, D, E, G, A, B }` (via `D→E, D→G, CE→A, CG→B`) | Yes | **Remove** |
| 3 | `BC → D` | `(BC)⁺ = { B, C }` | No | Keep |
| 4 | `CG → B` | `(CG)⁺ = { C, G, D, E, A }` (via `CG→D, D→E, CE→A`) | No | Keep |
| 5 | `CG → D` | `(CG)⁺ = { C, G, B, D }` (via `CG→B, BC→D`; extends to `E, A`) | Yes | **Remove** |
| 6 | `CE → A` | `(CE)⁺ = { C, E, G, B, D }` (via `CE→G, CG→B, BC→D`) | No | Keep |
| 7 | `CE → G` | `(CE)⁺ = { C, E, A, G, B, D }` (via `CE→A, AC→G, CG→B, BC→D`) | Yes | **Remove** |
| 8 | `D → E` | `D⁺ = { D, G }` | No | Keep |
| 9 | `D → G` | `D⁺ = { D, E }` | No | Keep |

Notice how the first 4 checks confirm the lecture's exact closures (`AC → G` kept, `CD → B` removed, `BC → D` kept, `CG → B` kept), and completing steps 5–9 yields the minimal cover `{ AC → G, BC → D, CG → B, CE → A, D → E, D → G }` (or `{ AC → G, BC → D, CG → B, CE → A, D → EG }` when combined).

**Worked Walkthrough — `R(w, x, y, z)` with `F = { x → w, wz → xy, y → wxz }`:**
- **Step 1 (LHS check directly on `F`):** `x → w` and `y → wxz` have single-attribute LHS. In `wz → xy`, `w⁺ = { w }` and `z⁺ = { z }` contain neither `x` nor `y`, so no LHS attribute is extraneous.
- **Step 2 (Split RHS → 6 FDs):** `{ x → w, wz → x, wz → y, y → w, y → x, y → z }`.
  - `x → w`: `x⁺ = { x }` ↛ `w` → **Keep**.
  - `wz → x`: `(wz)⁺ = { w, z, y, x }` (via `wz → y, y → x`) → **Remove**.
  - `wz → y`: `(wz)⁺ = { w, z }` ↛ `y` → **Keep**.
  - `y → w`: `y⁺ = { y, x, z, w }` (via `y → x, x → w`) → **Remove**.
  - `y → x`: `y⁺ = { y, z }` ↛ `x` → **Keep**.
  - `y → z`: `y⁺ = { y, x, w }` ↛ `z` → **Keep**.
- **Result:** `Fm = { x → w, wz → y, y → x, y → z }`.

```summary
Split RHS first, then remove extraneous LHS attributes and redundant FDs in any order — remembering to KEEP the FD in F for LHS tests and REMOVE the FD from F for redundancy tests.
```

## 4. Non-Uniqueness, "Minimal ≠ Minimum," and Korth vs. Navathe

A classic GATE misconception is assuming every FD set has one unique minimal cover — or even a unique *count* of FDs.

**Intuition / Analogy:** Imagine a triangle of three friends `A`, `B`, `C` who can all relay secrets to one another (`A → BC`, `B → AC`, `C → AB`). To keep everyone able to reach everyone else with no wasted arrows, you could build a 3-arrow ring (`A → B → C → A`), OR a 4-arrow two-way hub centered at `C` (`A ↔ C ↔ B`). Neither graph can drop a single arrow without breaking reachability — yet one has 3 arrows and the other has 4!

**Worked Walkthrough — `F = { A → BC, B → AC, C → AB }`:** Splitting RHS gives 6 single-LHS FDs: `{ A → B, A → C, B → A, B → C, C → A, C → B }`. Testing in three different orders produces three distinct minimal covers:

| Cover | Deletion Sequence | Resulting Minimal Cover (Single-RHS) | FD Count | Combined-RHS (Korth) |
| :--- | :--- | :--- | :--- | :--- |
| `Fm1` | Drop `A → B` (`A→C→B`), drop `B → A` (`B→C→A`) | `{ A → C, B → C, C → A, C → B }` | **4** | `{ A → C, B → C, C → AB }` (3) |
| `Fm2` | Drop `A → C` (`A→B→C`), drop `B → A` (`B→C→A`), drop `C → B` (`C→A→B`) | `{ A → B, B → C, C → A }` | **3** | `{ A → B, B → C, C → A }` (3) |
| `Fm3` | Drop `A → C` (`A→B→C`), keep `B → C` (`B⁺=BA`), drop `C → A` (`C→B→A`) | `{ A → B, B → A, B → C, C → B }` | **4** | `{ A → B, B → AC, C → B }` (3) |

(By symmetry, there are two more minimal covers: the reverse 3-cycle `{ A → C, C → B, B → A }` of size 3, and the `A`-centered hub `{ B → A, C → A, A → B, A → C }` of size 4, giving 5 total!)

```aside
label: Watch out.
tone: warn
Minimal Cover is NOT "minimum" (smallest cardinality) — it means IRREDUCIBLE (inclusion-minimal)!
Asking "How many FDs are in the minimal cover of F?" without extra criteria is ill-posed in general because Fm1 above has 4 FDs while Fm2 has 3 FDs.
Navathe notes that when multiple minimal covers exist, an additional criterion must be explicitly specified: either (1) smallest number of FDs, or (2) smallest total length (total count of attributes/characters when concatenated).
```

**Canonical Cover vs. Minimal Cover — Korth vs. Navathe:** Students often ask online whether canonical cover and minimal cover are different things. In standard theory, **Canonical Cover = Minimal Cover = Irreducible Set of FDs**. The only difference is purely a **display convention** after you finish eliminating redundancies:

| Convention | Example from `{ A → B, A → C }` | Rule |
| :--- | :--- | :--- |
| **Navathe** (standard canonical form) | `{ A → B, A → C }` | Keep one attribute on every RHS (footnote 4). Footnote 5 explicitly adds that combining via union still yields a valid minimal cover. |
| **Korth** (combined RHS form) | `{ A → BC }` | After removing all redundancies, combine FDs sharing the exact same LHS using the union rule. |

Both `{ A → B, A → C }` and `{ A → BC }` are minimal covers — the underlying FD closure is identical.

**Final Big Example — `R = { A, B, C, D, E, F, G, H }`:** For `F = { AC → G, D → EG, BC → D, CG → BD, ACD → B, CE → AG }`, note that `F` and `H` appear in no FD (making them [[Essential Attribute|essential attributes]] for any [[Candidate Key]]). Expanding RHS yields 9 FDs: `{ AC → G, D → E, D → G, BC → D, CG → B, CG → D, ACD → B, CE → A, CE → G }`. Depending on which extraneous attribute (`D` vs `A` in `ACD → B`) and which redundant FDs are dropped first, **four** valid minimal covers emerge (combining `D → E, D → G` into `D → EG` to match the final slide):
1. `{ AC → B, D → EG, BC → D, CG → B, CE → A }` (5 combined / 6 single-RHS) — printed on final slide.
2. `{ AC → B, D → EG, BC → D, CG → D, CE → A }` (5 combined / 6 single-RHS) — printed on final slide.
3. `{ AC → G, D → EG, BC → D, CG → B, CE → A }` (5 combined / 6 single-RHS) — continuation of the `F1` path in Section 3.
4. `{ AC → G, D → EG, BC → D, CD → B, CG → D, CE → A }` (**6 combined / 7 single-RHS!**) — keeping `CD → B` and `CG → D` while dropping `CG → B` and `CE → G` is also fully irreducible!

```summary
Canonical cover, minimal cover, and irreducible FD set are synonyms — minimal covers are NOT unique and can differ in FD count, while Korth vs. Navathe differs only in whether same-LHS FDs are combined on the RHS.
```
