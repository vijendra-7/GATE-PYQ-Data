# DFA Design Part 2

Every minimal state-count formula & complement shortcut on one page.

| Language | `|Σ| ≥ 2` | Unary `|Σ| = 1` |
| :--- | :--- | :--- |
| At least `k` `a`'s | `k + 1` | `k + 1` |
| At most `k` `a`'s | `k + 2` | `k + 2` |
| `k`-th from left is `a` | `k + 2` | `k + 1` |
| `k`-th from right is `a` | **`2ᵏ` (`2ᵏ⁻¹` F)** | **`k + 1`** |
| `Σ*` / `∅` | `1` | `1` |
| `Σ⁺` / `{ε}` | `2` | `2` |

### Key Guidelines
- **Finite language:** Build path for the *longest* string first, mark shorter matches final, route leftovers to dead state.
- **Complement:** `M̄ = (Q, Σ, δ, q₀, Q − F)`. Flipping `F ↔ Q − F` on a **minimal DFA** yields the minimal DFA for `L̄`.
- **Always check `|Σ|`** before applying `2ᵏ` or `k + 2`!
