# Mod 2 · Lecture 5 · Division & Outer Join (Short Note)

One-page formula, edge-case, and trap sheet for Relational Algebra Division and Outer Joins.

- **Division meaning:** `r(R) ÷ s(S)` (`S ⊂ R`) yields schema `Q(R − S)` containing all `R − S` tuples paired with **every** tuple of `s` (largest `t ⊆ π_{R−S}(r)` such that `t × s ⊆ r`); extra `S`-column values in `r` outside `s` are ignored.
- **Healy's Division (`π`, `×`, `−`):** `r ÷ s = π_{R−S}(r) − π_{R−S}((π_{R−S}(r) × s) − r)` — align columns of `×` with `r` before `−` (e.g., for `R(A,B) ÷ S(A)`, use `S × π_B(R)`).
- **Healy sub-expressions on `R(Kid, Game); S(Game)`:** `π_Kid(R) × S` = all pairs; `(π_Kid(R) × S) − R` = missing pairs; `π_Kid((π_Kid(R) × S) − R)` = disqualified kids (miss ≥1 `S.game`).
- **Maier's Division (`σ`, `π`, `∩`):** `r₁(A,B) ÷ r₂(B) = ⋂_{t ∈ r₂} π_A(σ_{B=t}(r₁))` — best shortcut for hand-solving GATE instances, though instance-dependent on `r₂`.
- **Division cardinality (`|R| = n`, `|S| = m`, set semantics):** Both non-empty → `min = 0`, `max = ⌊n / m⌋`; `S = ∅, R ≠ ∅` → `R ÷ ∅ = π_A(R)`, `min = 1`, `max = n`; `R = ∅` (any `S`, even `∅`) → `∅`, size `0`.
- **Join hierarchy:** `R × S` (`|R| × |S|` rows) → Theta (`⋈_θ`, any comparator) → Equi (`=`, keeps both cols) → [[Natural Join]] (`⋈`, all common cols, kept once); disjoint schemas ⇒ `R ⋈ S = R × S`; identical schemas (no [[NULL]]s) ⇒ `R ⋈ S = R ∩ S`.
- **Outer joins & dangling tuples:** `⟕` (left), `⟖` (right), `⟗` (full) preserve unmatched tuples padded with [[NULL]]; if the preserved side has no dangling tuples, outer join equals `R ⋈ S` with zero [[NULL]]s.
- **Basic-operator outer join:** `r ⟕ s = (r ⋈ s) ∪ ((r − π_R(r ⋈ s)) × {(null, …, null)})` — always parenthesize `(r − π_R(r ⋈ s))` before `×`; `r ⟗ s = (r ⟕ s) ∪ (r ⟖ s)`.
- **Classic traps:** [[Natural Join]] matches **ALL** common [[Attribute]]s (never just `ID`); `R ÷ S` is invalid if `S ⊄ R`; SQL `π` needs **`DISTINCT`**; set ops need union compatibility (named RA checks names too, SQL `INTERSECT` checks position & type); string `≥` is lexicographical.
