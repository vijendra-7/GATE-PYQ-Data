# Keys: Formulas & Counting

Every bound, rule, and Inclusion-Exclusion formula on one page.

### Core Rules
- **SK constraint:** `∀ t₁, t₂ : t₁[K] = t₂[K] ⇒ t₁[R] = t₂[R]`
- **Valid CK set:** never empty; **no CK is a subset** of another (overlap OK, nesting impossible).
- **PK:** non-null, unique, underlined first in schema notation.

### Counting Formulas (`n` attributes)

| Quantity | Formula |
| :--- | :--- |
| SKs from one CK of size `k` | **`2ⁿ⁻ᵏ`** |
| Max #SK (all attrs are CKs) | **`2ⁿ − 1`** |
| Max #CK simultaneously | **`C(n, ⌊n/2⌋) = C(n, ⌈n/2⌉)`** |
| If all-attr set is a CK | **`#CK = 1, #SK = 1`** |

### Inclusion-Exclusion Examples (`n = 5`)
- **CKs = `{a, bc}`:** `2⁴ + 2³ − 2² = 20`
- **CKs = `{ab, bc, cd}`:** `(8 + 8 + 8) − (4 + 2 + 4) + 2 = 16`
