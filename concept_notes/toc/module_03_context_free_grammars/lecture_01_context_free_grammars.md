## 1. Chomsky Hierarchy & CFG 4-Tuple

Every [[Regular Language]] is a [[Context-Free Language]], and a [[Context-Free Grammar]] extends expressive power to matching and nesting like `{aⁿbⁿ}` and `{wwᴿ}`.

```figure
id: cfg_hierarchy_map
caption: Nested Chomsky hierarchy (Types 0–3) showing each grammar family and its matching automaton model.
```

```formula
G = (V, \Sigma, P, S)
P \subseteq V \times (V \cup \Sigma)^* \quad\cdot\quad S \in V \quad\cdot\quad V \cap \Sigma = \emptyset
```

| Automaton Term | Grammar Counterpart |
| :--- | :--- |
| Initial state `q₀` | Start variable `S ∈ V` |
| States `Q` | [[Nonterminal]]s (variables) `V` |
| Alphabet `Σ` | Terminals `Σ` (or `T`) |
| Transition `q → q′` | Production rule `A → α` *(LHS = **single variable**!)* |

```aside
label: CFG rule test (P52).
tone: warn
Productions like SS → aa and aA → AAA | ε are NOT CFG rules because the LHS contains more than one symbol!
```

```summary
The [[Chomsky Hierarchy]] places Type-2 (CFG / PDA) strictly above Type-3 (Regular / FA) and strictly below Type-1 (CSG / LBA) and Type-0 (Unrestricted / TM).
```

## 2. Derivations & Parse Trees

A [[Derivation]] starts from the start symbol `S`, applies **exactly one** production rule per step, and stops once only terminals remain.

```formula
L(G) = \{\, w \in \Sigma^* \mid S \Rightarrow^* w \,\}
```

### Derivation Length Trap (P43–P44)

For `S → AB, A → a, B → b`, deriving `ab`:

- **Valid (length 3):** `S ⇒ AB ⇒ aB ⇒ ab` *(one rule applied per step)*.
- **Invalid:** `S ⇒ AB ⇒ ab` *(two rules applied simultaneously in one step!)*.

```figure
id: cfg_parse_tree_g1
caption: Parse tree for G₁ (A → 0A1 | B, B → #) yielding 00#11 — root is start variable, internal nodes ∈ V, leaves ∈ Σ ∪ {ε}.
```

- **Root:** start symbol `S` *(here `A` in `G₁`)*.
- **Internal nodes:** [[Nonterminal]]s; every node plus its ordered children matches some production `A → ω`.
- **Leaves (left-to-right yield):** terminals or `ε`; concatenating them gives `w ∈ L(G)`.

```summary
A [[Parse Tree]] captures the exact derivation structure pictorially, independent of replacement order.
```

## 3. Bottom-Up Reading, Templates & Substitution

Think **recursively** when writing CFGs, and evaluate **bottom-up** (starting from self-contained variables) when reading them.

### Standard Kleene Star Templates (P74–P79)

| Goal | CFG Production(s) |
| :--- | :--- |
| `r*` *(right / left recursion)* | `S → rS \| ε` &nbsp;or&nbsp; `S → Sr \| ε` |
| `a*b` | `S → Ab,  A → aA \| ε` |
| `a*b*` | `S → AB,  A → aA \| ε,  B → bB \| ε` *(or `S → aS \| Sb \| ε`)* |
| `(a + b)* = Σ*` | `S → aS \| bS \| ε` &nbsp;or&nbsp; `S → SS \| a \| b \| ε` |
| `{aⁿ \| n even}` | `S → aaS \| ε` |
| `{ab, bab, abab}` | `S → ab \| bab \| abab` *(finite → list directly)* |

### Bottom-Up Walkthrough (P66–P69)

Grammar: `S → aX,  X → b | C,  C → Cc | ε`

1. `C` depends on no other variable → `C ⇒* c*`.
2. `X → b | C` → `X ⇒* {b} ∪ c*`.
3. `S → aX` → **`L(G) = {ab} ∪ ac*`**.

```figure
id: cfg_substitution_flow
caption: Inline variable substitution — replace V₂ with its RHS alternatives inside V₁, then drop V₂ rules if unreachable from S.
```

```aside
label: Slide typo note (P76).
tone: warn
The top green line writes S → abbS | ε (which generates (abb)*), while the teacher rewrote aabS | ε below and concluded (aab)*. Match carefully!
```

```summary
Apply substitution (P107–P109) only when it simplifies the grammar — e.g., S → 0S1 | B, B → # collapses cleanly to S → 0S1 | #.
```

## 4. Classic Verified Context-Free Grammars

Every grammar below was brute-force verified in Python on small lengths — watch the **two famous broken attempts** called out below!

| Language (`Σ = {a, b}` unless noted) | Verified CFG |
| :--- | :--- |
| `{aⁿbⁿ \| n ≥ 0}` | `S → aSb \| ε` |
| `{aⁿb²ⁿ \| n ≥ 0}` | `S → aSbb \| ε` |
| `{aⁿbⁿ⁺¹ \| n ≥ 0}` | `S → aSb \| b` *(or `S → Ab, A → aAb \| ε`)* |
| `{aⁿbᵐ \| n > m ≥ 0}` | `S → AB,  A → aA \| a,  B → aBb \| ε` |
| `{aⁿbᵐa²ⁿ \| n, m ≥ 0}` | `S → aSaa \| A,  A → bA \| ε` |
| `{0ⁱ1ʲ \| i ≠ j}` *(P54)* | `S → A \| B, A → 0A \| 0C, B → B1 \| C1, C → 0C1 \| ε` |
| Even palindromes `wwᴿ` | `S → aSa \| bSb \| ε` |
| Odd palindromes `w(a\|b)wᴿ` | `S → aSa \| bSb \| a \| b` |
| All palindromes `w = wᴿ` | `S → aSa \| bSb \| a \| b \| ε` |
| Nonempty same start & end | `S → aXa \| bXb \| a \| b,  X → aX \| bX \| ε` |
| `{w \| #a = #b}` *(G₁, G₂)* | `S → aSb \| bSa \| SS \| ε` &nbsp;/&nbsp; `S → aSbS \| bSaS \| ε` |
| `{w \| #a > #b}` *(P138)* | `S → Aa \| MS \| SMA, A → Aa \| ε, M → ε \| MM \| bMa \| aMb` |
| [[Balanced Parentheses]] | `S → (S) \| SS \| ε` |

```aside
label: Why naïve recursion fails!
tone: warn
• S → aSb | bSa | ε misses abba (and baab) — it needs S → SS!
• S → (SS) | ε misses ()() — use S → (S) | SS | ε!
```

```summary
Whenever a CFL is closed under concatenation (equal counts, [[Balanced Parentheses]]), don't forget the SS rule (or split positions like aSbS).
```

## 5. Tricky Slides & Verified Corrections

Every slip-prone slide from the lecture, exhaustively checked with Python DP string generation.

| Slide | Written on Slide | Verified Truth |
| :---: | :--- | :--- |
| **P141** | `S → aaS \| aa` for `n even, n > 3` | **Bug!** Generates `aa` (`n = 2`). Fix: **`S → aaS \| aaaa`** |
| **P76** | `S → abbS \| ε` → `(aab)*` | Top line generates **`(abb)*`**; rewritten rule below is `aabS \| ε` |
| **P90** | `d bⁿ a bⁿ aᵐ` *(bottom-right)* | Middle symbol is **`c`**: `d bⁿ c bⁿ aᵐ` *(fixed on P91)* |
| **P91** | `S → aS` *(left margin)* | Original rule (P85) is **`S → Sa \| dT`** |
| **P138** | `S → Aa \| MS \| SMA, A → Aa \| ε` | Looks suspicious, yet **EXACT**! *(`Aa = a⁺`, never `ε`; 462 strings len ≤ 9)* |

```aside
label: Option-elimination strategy (P136–P137).
Test small strings (ε, a, b, aa, ab, ba, bb, abba, ()()) both ways: generated by the CFG but NOT in L, and in L but NOT generated.
```

```summary
P141 proves why testing the smallest legal string (aa vs aaaa) catches fatal off-by-one bugs instantly.
```

## 6. CFG Practice Questions

```quiz
q: P85–P91 — Grammar S → Sa, S → dT, T → bTb, T → c over Σ={a,b,c,d}. How many of {dca, cad, bcb, dTaa} are in L(G)?
a | 0 | dca is derivable: S ⇒ Sa ⇒ dTa ⇒ dca.
*b | 1 | Correct! Only dca! cad and bcb lack leading d; dTaa still contains nonterminal T.
c | 2 | dTaa is only a sentential form — T is not a terminal symbol.
d | 3 | Every string in L(G) = {d bⁿ c bⁿ aᵐ} starts with d and contains terminals only.
```

```quiz
q: P92–P93 — What language does S → aAb / λ, A → aAb / λ generate?
a | {aⁿbⁿ with n ≥ 1} | S → λ includes n = 0 (the empty string ε).
*b | {aⁿbⁿ with n ≥ 0} | Correct! A ⇒* {aⁿbⁿ, n ≥ 0}, so aAb gives m ≥ 1, union {λ} gives n ≥ 0.
c | {aⁿbᵐ with n, m ≥ 0} | Every a is strictly paired with one matching b.
d | {a²ⁿb²ⁿ with n ≥ 0} | Each step adds one a and one b, not two.
```

```quiz
q: P139–P141 — Which CFG generates {aⁿ where n is even and n > 3}?
a | S → aaS / ε | Generates ε and aa — both violate n > 3.
b | S → aaS / aa | Generates aa (n = 2) — the slide P141 bug!
*c | S → aaS / aaaa | Correct! Smallest string is a⁴, then a⁶, a⁸, …
d | S → aS / aaaa | Generates odd lengths like a⁵.
```

```quiz
q: P122–P125 — Why does S → aSb / bSa / ε fail to generate {w ∈ {a,b}* with #a = #b}?
a | It generates strings with #a ≠ #b | Every rule adds exactly one a and one b, so #a = #b always holds.
*b | It misses strings like abba | Correct! Every non-empty string starts and ends with different symbols, missing abba. Add S → SS.
c | It cannot generate ε | S → ε is explicitly included.
d | It is not a valid CFG | Every LHS is a single variable S — valid CFG, wrong language.
```

```quiz
q: P101–P103 — What language does S → aS / Sb / ε generate?
a | {aⁿbⁿ with n ≥ 0} | Counts of a and b are completely independent.
b | (a + b)* | An a can never appear to the right of a b!
*c | a*b* | Correct! Every a stays strictly left of every b, with independent counts.
d | a⁺b⁺ | S → ε allows ε, a*, and b*.
```

```summary
End of Module 3 Lecture 1. Open the Short Note for the 1-page CFG revision sheet.
```
