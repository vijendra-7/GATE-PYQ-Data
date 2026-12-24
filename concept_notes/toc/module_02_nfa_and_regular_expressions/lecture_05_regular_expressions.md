## 1. Formal Definition & Invalid REs

**Theorem 1:** `L` is regular `⇔ ∃` RE `R` `⇔ ∃` [[DFA]] `⇔ ∃` [[NFA]]. Mapping is **many-to-one** (infinitely many REs per language).

- **Atomic REs:** `∅ → {}`, `ε → {ε}`, `a ∈ Σ → {a}`. *(Note: `{ε} ≠ ∅`!)*
- **Compound REs:** Union (`r + s` or `r | s`), Concat (`rs`), [[Kleene Star]] (`r*`), derived plus (`r⁺`), and fixed power (`a⁵`).

```aside
label: NOT valid REs!
tone: warn
Variable exponents like a^n, a^n b^m, a^n b^n are NOT regular expressions. Fixed powers (a⁵, a⁵⁰b¹⁰) and stars (a*b*) ARE valid.
```

## 2. Operator Precedence Ladder

| Priority | Operator | Example |
| :--- | :--- | :--- |
| **1 (Highest)** | `( )` | `(GO)* ≠ GO*` |
| **2** | `*` / `+` (plus) | `ab*c = a(b*)c` |
| **3** | `·` (concat) | `a + b·c = a + (bc)` |
| **4 (Lowest)** | `|` / `+` / `∪` | `ab*c|d = ((a(b*))c)|d` |

```summary
Classic trap: a + b·c gives {a, bc} — NOT (a + b)c = {ac, bc}!
```

## 3. Key Identities vs Common Mistakes

| Identity | Result |
| :--- | :--- |
| `R + ∅` · `R · ε` | `R` (identities) |
| `R · ∅` · `∅⁺` | `∅` (annihilator) |
| `∅*` · `ε*` · `ε⁺` · `L⁰` | `ε` |
| `r(s + t)` | `rs + rt` ✓ |
| `(1 + 01⁺)*` | `(1 + 01)*` ✓ |

```aside
label: 3 WRONG identities!
tone: warn
• r + st ≠ (r+s)(r+t) (union does NOT distribute over concat; a+bb ≠ {aa,ab,ba,bb}).
• R + ε ≠ R ({aa} ≠ {aa, ε}).
• a*b* ≠ {a^n b^n} (independent exponents n, m!).
```

## 4. Strings Containing 'a' & Key REs

```figure
id: re_contains_a_views
caption: Three equivalent ways to write 'contains a' — and why b*ab* is WRONG (exactly one 'a').
```

| Language | RE |
| :--- | :--- |
| At most one `a` | `b*(a + ε)b*` |
| Even / Odd length | `(ΣΣ)*` / `(ΣΣ)*Σ` |
| Start = End (`ε ∉ L`) | `aΣ*a + bΣ*b + a + b` |
| Even `#a` over `{a, b}` | `(b + ab*a)* ≡ b*(ab*ab*)*` |
| No `00` substring | `(1 + 01)*(0 + ε)` |
| Not ending `aa` | `ε + a + b + Σ*(ab + ba + bb)` |
| No `ba` substring | `a*b*` |

## 5. Subtle RE Language Traps

```quiz
q: Does L(0*1) equal (A) all strings ending with 1, or (B) all strings with exactly one 1?
a | Ending with 1 | Counterexample: '1011' ends with 1, yet is NOT in 0*1!
b | Exactly one 1 | Counterexample: '0100' has exactly one 1, yet is NOT in 0*1!
*c | Neither! (Exactly one 1, at the very end) | Correct! L(0*1) = {0^n 1 | n ≥ 0} — BOTH conditions at once.
```

```aside
label: Short-string trap.
For "start & end same", don't forget + a + b (length 1). For "not ending aa", don't forget ε + a + b!
```

## 6. R₁ = (b*aba*)* vs R₂ = (a*b*ab)*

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
R₂ is NOT "all strings ending with ab" — counterexample baab ends in ab yet is NOT in R₂!
```

```summary
End of 5. Open the Short Note or move to 5B - FA to Regular Expressions.
```
