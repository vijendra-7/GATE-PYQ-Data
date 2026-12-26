# 5B · FD Laws, Attribute Closure & Keys (Short Note)

Armstrong's axioms, split/combine matrix, closure algorithm & GATE answers on one page.

- **Armstrong's 3 Axioms:** Reflexivity (`Y ⊆ X ⇒ X→Y`), Augmentation (`X→Y ⇒ XZ→YZ`), Transitivity (`X→Y, Y→Z ⇒ X→Z`).
- **RHS:** Combine ✓ & Split ✓ (`X → YZ ⇔ X → Y, X → Z`).
- **LHS:** Combine ✓ · **Split ✗** (`XY → Z ⇏ X → Z` or `Y → Z`).
- **Derived:** Pseudotransitivity (`X→Y, WY→Z ⇒ WX→Z`) · Composition (`X→Y, Z→W ⇒ XZ→YW`).
- **Converse Fallacy:** `X → Y ⇏ Y → X` *(1-to-1 schemas can have both independently)*.
- **Attribute Closure (`X⁺`):** Start with `X`; repeatedly add RHS when `LHS ⊆ res`.
- **Keys:** **SK** `⇔ X⁺ = R` · **CK** `⇔` minimal SK · **Essential attrs** (absent from all RHS) ∈ every CK.
- **GATE Answers:** `1994 Q3.7` **NO** · `1999 Q1.24` **B (`EC`)** · `2002 Q2.25` **C (`B ↛ C`)** · `2005 Q78` **D (`AEH, BEH, DEH`)** · `2006 Q70` **C (`{AF}⁺ = {ADEF}`)**.
