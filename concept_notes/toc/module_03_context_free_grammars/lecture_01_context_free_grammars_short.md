# 1 · Context-Free Grammars (Short Note)

Chomsky hierarchy, derivations, parse trees, classic CFGs & slide corrections on one page.

- **CFG 4-Tuple:** `G = (V, Σ, P, S)`, `P ⊆ V × (V ∪ Σ)*`, `S ∈ V`, `V ∩ Σ = ∅` *(LHS = **single variable**!)*.
- **Language:** `L(G) = {w ∈ Σ* | S ⇒* w}` *(sentential forms like `dTaa` are **never** in `L(G)`)*.
- **Chomsky (0→3):** RE (TM) ⊃ CSL (LBA) ⊃ CFL (PDA) ⊃ Regular (FA).
- **Derivation Length:** Exactly **1 rule per step** (`S ⇒ AB ⇒ aB ⇒ ab` = length **3**, not 2).
- **Parse Tree:** Root = `S`, internal nodes ∈ `V`, left-to-right leaves ∈ `Σ ∪ {ε}` (yield).
- **Kleene Star Template:** `r* ⇒ S → rS | ε` *(or `Sr | ε`)*.
- **`a*b*` vs `(a+b)*`:** `S → aS | Sb | ε` = **`a*b*`** · `S → aS | bS | ε` = **`(a+b)*`**.
- **Classic CFGs:** `aⁿbⁿ` (`S→aSb|ε`) · `aⁿb²ⁿ` (`S→aSbb|ε`) · `aⁿbᵐa²ⁿ` (`S→aSaa|A, A→bA|ε`).
- **Palindromes:** Even `S→aSa|bSb|ε` · Odd `S→aSa|bSb|a|b` · All `S→aSa|bSb|a|b|ε`.
- **`#a = #b` & Parens:** `S→aSb|bSa|SS|ε` *(without `SS` misses **`abba`**)* · `S→(S)|SS|ε` *(`(SS)` misses **`()()`**)*.
- **Substitution Rule:** Replace `V₂` inline inside `V₁`, drop unreachable `V₂` rules (`L(Ĝ) = L(G)`).
- **Slide Typos Caught:** P76 `(abb)*` vs `(aab)*` · P90 `c`/`a` · P91 `Sa`/`aS` · **P141 bug:** `S→aaS|aa` → **`S→aaS|aaaa`**.
