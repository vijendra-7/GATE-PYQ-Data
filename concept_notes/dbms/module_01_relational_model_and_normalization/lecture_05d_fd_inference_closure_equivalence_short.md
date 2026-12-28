# 5D · FD Inference, Closure & Equivalence (Short Note)

Implication test, `|F⁺|` counting, covering, equivalence & slide typo catches on one page.

- **Notation:** `X⁺` = set of **attributes** · `F⁺` = set of **FDs** (`{f | F ⊨ f}`).
- **Logical Implication:** `F ⊨ (X → Y) ⇔ Y ⊆ X_F⁺` *(inferred ≡ implied ≡ derived ≡ follows from)*.
- **FD Identity:** `A → B` and `A → AB` are **different** FDs that mutually infer each other.
- **`|F⁺|` Formula:** `Σ (2^|X⁺| − 1)` over all non-empty LHS *(single-RHS: `Σ |X⁺|`)*.
- **`R(ABCD), {A→B, B→C}`:** `12 + 42 + 44 + 15 =` **`113`** *(single-RHS = **`42`**)*.
- **Slide Typos Caught:** **P65** wrong `AD⁺/ACD⁺` *(both `{ABCD}`)* & duplicate `BC⁺` · **P55** omits `ACD → A,B,C,D` · **P95** also check composite LHS `(CD)⁺`.
- **Covering (`F ⇒ G`):** Every FD of `G` follows from `F` (`G ⊆ F⁺`) — **asymmetric** *(D-Mart covers grocery)*.
- **Equivalence (`F ≡ G`):** `F⁺ = G⁺ ⇔ (F ⇒ G) ∧ (G ⇒ F)` *(verify BOTH ways!)*.
- **GATE IT 2005 Q70:** **B (`BD → CD`)** is NOT implied since `(BD)⁺ = {B,D}`.
- **P94–95 MSQ:** **All four (`A, B, C, D`)** are equivalent to `F = {A→B, B→ACD, CD→B}`.
