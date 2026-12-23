# 5 · Regular Expressions (Short Note)

Precedence, identities & translations on one page.

- **Precedence:** `() > * / + > concat > union (|)`.
- **Invalid REs:** variable exponents (`a^n`, `a^n b^n`).
- **Constants:** `∅* = ε* = ε⁺ = ε` · `∅⁺ = R·∅ = ∅` · `R+∅ = R·ε = R`.
- **WRONG rules:** `r+st ≠ (r+s)(r+t)` · `R+ε ≠ R` · `a*b* ≠ {a^n b^n}`.
- **Contains `a`:** `Σ*aΣ* ≡ b*aΣ* ≡ Σ*ab*` (NOT `b*ab*` = exactly 1 `a`!).
- **Classics:** no `00` = `(1+01)*(0+ε)` · no `ba` = `a*b*` · even `#a` = `(b+ab*a)*`.
