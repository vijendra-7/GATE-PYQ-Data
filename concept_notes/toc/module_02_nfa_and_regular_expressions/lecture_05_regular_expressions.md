## 1. Formal Definition & Invalid REs

**Theorem 1:** `L` is regular `⇔ ∃` [[Regular Expression|RE]] `R` `⇔ ∃` [[DFA]] `⇔ ∃` [[NFA]] (mapping RE → Language is **many-to-one**: infinitely many REs per language, converse is FALSE).

- **3 Atomic REs:** `∅ → {}`, `ε → {ε}`, `a ∈ Σ → {a}`. *(Note: `{ε} ≠ ∅`!)*
- **4 Compound rules:** Union (`r + s` ≡ `r | s` ≡ `r ∪ s` ≡ `r, s`), Concat (`rs`), [[Kleene Star]] (`r*`), Parentheses `(r)` (`L((r)) = L(r)`). Derived: `r⁺`, fixed power `r^c`.

```aside
label: NOT valid REs!
tone: warn
Variable exponents like `aⁿ`, `aⁿbᵐ`, `aⁿbⁿ` are **NOT** regular expressions. Fixed powers (`a⁴`, `a⁵`, `a¹⁰⁰`, `r^{Constant}`) and stars (`a*b*`) **ARE** valid.
```

## 2. Operator Precedence Ladder

| Priority | Operator | Example | Resulting Language |
| :---: | :--- | :--- | :--- |
| **1 (Highest)** | `( )` | `(GO)* ≠ GO*` | `{(GO)ⁿ}` vs `{GOⁿ}` |
| **2** | `*` / `+` (plus) | `AB*A ≠ (AB)*A` | `{ABⁿA}` vs `{(AB)ⁿA}` |
| **3** | `·` (concat) | `a + b·c = a + (bc)` | `{a, bc}` (NOT `{ac, bc}`) |
| **4 (Lowest)** | `\|` / `+` / `∪` | `ab*c \| d = ((a(b*))c) \| d` | `{d} ∪ {abⁿc \| n ≥ 0}` |

## 3. Key Identities vs Common Mistakes

| Identity | Result (Language) |
| :--- | :--- |
| `R + ∅` · `R · ε` | `R` (identities) |
| `R · ∅` · `∅⁺` | `∅` (annihilator; `∅⁺ = ∅¹ ∪ ∅² ∪ … = ∅`) |
| `∅*` · `ε*` · `ε⁺` · `L⁰` | **`{ε}`** (`∅* = ∅⁰ ∪ ∅¹ ∪ … = {ε}`) |
| `r(s + t)` | `rs + rt` *(distributive!)* |
| `b*b*` · `b*εb*` | `b*` *(used in `b*(a+ε)b* = b*ab* + b*`)* |
| `(1 + 01⁺)*` ≡ `1*(01⁺)*` | **`(1 + 01)*`** *(`⁺` redundant!)* |
| `(0*1*)*` ≡ `a*(ba*)*` | **`Σ* = (a + b)*`** *(and `(a+b)*a*b* = Σ*`)* |

```aside
label: 4 WRONG identities!
tone: warn
• `r + st ≠ (r+s)(r+t)` (`L(a+bb) = {a, bb}` ≠ `{aa, ab, ba, bb}`).
• `R + ε ≠ R` in general (holds **iff** `ε ∈ L(R)` — fails for `R = 0`).
• `a*b* ≠ {aⁿbⁿ}` and `a⁺b⁺ ≠ {aⁿbⁿ}` (independent `n, m`!).
• `a* + b*` excludes `ab` (union of pure `a`s and pure `b`s only).
```

## 4. Strings Containing 'a' & Essential REs

```figure
id: re_contains_a_views
caption: Three equivalent views for 'contains a' — Σ*aΣ* (any a), b*aΣ* (first a), Σ*ab* (last a). b*ab* is WRONG (exact one a).
```

| Language (`Σ = {a, b}` unless noted) | RE |
| :--- | :--- |
| Exact length `4` over `{0,1}` | `(0+1)⁴ = Σ⁴` |
| At most one `a` | `b* + b*ab* ≡ b*(a + ε)b*` |
| Even / Odd / Multiple-of-3 length | `(ΣΣ)*` / `(ΣΣ)*Σ` / `(ΣΣΣ)*` |
| Start ≠ End | `aΣ*b + bΣ*a` |
| Start = End (`ε ∉ L`) | `aΣ*a + bΣ*b + a + b` *(keep `a+b`!)* |
| Even `#a` (`Σ={a}` / `{a,b}`) | `(aa)*` / `(b + ab*a)* ≡ b*(ab*ab*)* ≡ (b*ab*a)*b*` |
| Every `0` followed by `≥ 1` `1` | `(1 + 01)* ≡ 1*(01⁺)*` |
| No `00` substring | `(1 + 01)*(0 + ε)` *(keep `0+ε`!)* |
| Not ending `aa` | `ε + a + b + Σ*(ab + ba + bb)` |
| No `ba` substring | `a*b*` |

## 5. Subtle RE Language Traps

```quiz
q: Does L(0*1) equal (A) all strings ending with 1, or (B) all strings with exactly one 1?
a | Ending with 1 | Counterexample: '1011' ends with 1, yet is NOT in 0*1!
b | Exactly one 1 | Counterexample: '0100' has exactly one 1, yet is NOT in 0*1!
*c | Neither! (Exactly one 1, at the very end) | Correct! L(0*1) = {0ⁿ1 | n ≥ 0} — BOTH conditions at once.
explain: `0*1` forces zero or more `0`s followed by **one final `1`**. `1011` refutes (A); `0100` refutes (B). Both conditions hold simultaneously.
trap: Failing one option with a counterexample never proves the other option!
```

## 6. `R₁ = (b*aba*)*` vs `R₂ = (a*b*ab)*`

| String | `R₁` | `R₂` | Result |
| :--- | :---: | :---: | :--- |
| `baba` | ✓ | ✗ | Only `R₁` |
| `aab` | ✗ | ✓ | Only `R₂` |
| `babab` | ✓ | ✓ | Both |
| `abba` | ✗ | ✗ | Neither |
| `ababa` | ✓ | ✗ | Only `R₁` |
| `abaaaab` | ✓ | ✓ | Both |

```aside
label: Trap on R₂!
tone: warn
`R₂` is **NOT** *"all strings ending with `ab`"*: (1) `ε ∈ L(R₂)`, and (2) **`baab`** ends in `ab` yet is NOT in `R₂` (1 copy can't put `b` before `aa`; 2 copies of length 4 give only `abab`; `≥3` copies have length `≥ 6`).
```

```summary
End of Lecture 5. Drill all 15 problems in the Practice deck, then open the Short Note.
```
