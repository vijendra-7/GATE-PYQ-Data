## 1. Intuition First: What Is a Regular Expression?

A **[[Regular Expression]] (RE)** is a compact algebraic formula that describes a **[[Regular Language]]**. By **Theorem 1**:
**`L` is regular `⇔ ∃` [[DFA]] `⇔ ∃` [[NFA]] `⇔ ∃` RE `R`** — all three have the **exact same computational power**.

Think of the building blocks intuitively:
- **`a*`** = repeat `a` **0 or more times** (`n ≥ 0`).
- **`a⁺`** = repeat `a` **1 or more times** (`n ≥ 1`).
- **`Σ* = (a+b)*`** = *"ocean of strings"* (the universal language — **no RE over `Σ` can generate more than `Σ*`!**).
- **`Σ⁺ = (a+b)⁺`** = all **non-empty** strings.
- **Union has 4 equivalent notations:** `r ∪ s ≡ r + s ≡ r | s ≡ r, s` (means **OR**, so `L(a+b) = {a, b}`, NEVER `ab`!).

### The 3 Atomic + 4 Compound Rules (Inductive Definition)

| Kind | RE | Language `L(R)` |
| :--- | :--- | :--- |
| Atomic | `∅` | `{ }` *(empty set — NOT `{ε}`!)* |
| Atomic | `ε` | `{ε}` *(contains 1 string of length 0)* |
| Atomic | `a ∈ Σ` | `{a}` |
| Compound | `R₁ \| R₂` | `L(R₁) ∪ L(R₂)` |
| Compound | `R₁ R₂` | `L(R₁) · L(R₂)` |
| Compound | `R*` | `⋃_{i≥0} L(R)ⁱ` *(with `L⁰ = {ε}`)* |
| Compound | `(R)` | `L(R)` *(parentheses idempotence)* |

**Constant vs. Variable Powers:** `a⁴ = aaaa`, `a⁵`, `a¹⁰⁰`, and in general **`r^{Constant}`** *are* valid REs (just shorthand for fixed concatenation). **Variable powers** like `aⁿ`, `aⁿbᵐ`, and `aⁿbⁿ` are **NOT** regular expressions!

```summary
Each RE maps to ONE unique language — but the converse is FALSE (infinitely many REs describe the same language).
```

## 2. Precedence, `∅`/`ε` Laws & Classic Beginner Traps

**Precedence Ladder (highest → lowest):** `( )` → `* / +` (star/plus) → `·` (concat) → `| / + / ∪` (union).
- `GO*` = `{G, GO, GOO, …}` vs `(GO)*` = `{ε, GO, GOGO, …}`.
- `AB*A` = `{ABⁿA}` vs `(AB)*A` = `{(AB)ⁿA}`.
- `a + b·c` = `a + (bc)` → `{a, bc}`, NOT `(a+b)c = {ac, bc}`!
- `ab*c | d` = `((a(b*))c) | d` → `{d} ∪ {abⁿc | n ≥ 0}`.

### Why `∅* = {ε}` While `∅⁺ = ∅`

Recall the universal rule: **`L⁰ = {ε}`** for *every* language `L` (including `∅⁰ = {ε}`!):
- **`∅*`** = `∅⁰ ∪ ∅¹ ∪ ∅² ∪ …` = `{ε} ∪ ∅ ∪ ∅ ∪ …` = **`{ε}`**.
- **`∅⁺`** = `∅¹ ∪ ∅² ∪ ∅³ ∪ …` = `∅ ∪ ∅ ∪ …` = **`∅`**.
- **`ε* = ε⁺`** = **`{ε}`**.

### Independent Exponents & Wrong Identities

- **`a*b*` = `{aⁿbᵐ | n, m ≥ 0}`** and **`a⁺b⁺` = `{aⁿbᵐ | n, m ≥ 1}`** and **`(01⁺)²` = `{01ⁿ01ᵐ | n, m ≥ 1}`**: the two stars/pluses have **nothing to do with each other**! *(Never read them as equal exponents `n = m`!)*
- **`a* + b*`** = pure `a`s OR pure `b`s → **`ab` is NOT in it!**
- **`R + ε = R`** is **FALSE** in general (fails for `R = 0`; true *iff* `ε ∈ L(R)`).
- **`R · ∅ = ∅`** *always* (equals `R` iff `L(R) = ∅`).
- **`r + st ≠ (r+s)(r+t)`** (union does NOT distribute over concat; `L(a+bb) = {a, bb}`).

```summary
Two stars side-by-side (a*b*, (01⁺)²) always pick independent counts n and m — never tied together!
```

## 3. Two Killer Strategies for Reading & Designing REs

**Tip 1 (Test strings):** When `L(r)` looks messy, test concrete strings that *can* and *cannot* be generated.
**Tip 2 (Unfold one star):** Expand `X* = ε + X + XX + …` to expose hidden structure!

### Worked Unfoldings

1. **`(0*1*)* = Σ*`:** Can it generate `10`? Yes: `(0⁰1¹)(0¹1⁰) = 1·0`! Can it generate `1011000`? Yes: `(0⁰1¹)(0¹1²)(0³1⁰)`! Outer `*` erases all ordering!
2. **`a*(ba*)* = Σ*`:** Unfold `(ba*)*` → `a*` (0 `b`s) `+ a*ba*` (1 `b`) `+ a*ba*ba*` (2 `b`s) `+ …` = every binary string over `{a, b}`!
3. **`(01⁺)*` vs `1*(01⁺)*` vs `(1 + 01)*`:**
   - `(01⁺)*`: `ε`, or starts with `0` and every `0` is followed by `≥ 1` `1` (rejects `1`, `0`, `00`).
   - `1*(01⁺)*`: adds leading `1*` → allows *any* string where every `0` is followed by `≥ 1` `1`!
   - `(1 + 01⁺)* ≡ (1 + 01)*`: the `⁺` is **completely redundant** because extra `1`s already come from repeating `1`!
4. **`a(aa + b)*` vs `(aa + b)*`:** Treat `aa` and `b` as indivisible blocks. `(aa + b)*` rejects `aba`; `a(aa + b)*` generates `a, aaa, ab, aaab, aaaaa` (first `a`-run odd, all later `a`-runs even!).

### 3 Equivalent Viewpoints for *"Contains `a`"*

```figure
id: re_contains_a_views
caption: Figure 1 — Pick the 'any a', 'first a', or 'last a' viewpoint. Replacing BOTH Σ* with b* wrongly forces exactly one 'a'!
```

- **At most one `a`:** `r₁ = b* + b*ab*` (none OR exact one) ≡ `r₂ = b*(a + ε)b*` (expand: `b*ab* + b*εb* = b*ab* + b*b* = b*ab* + b*`!).
- **Even `#a` over `{a, b}`:** `Idea 1`: `(b*ab*a)*b*` or `b*(ab*ab*)*`; `Idea 2`: `(b + ab*a)*`. *(Over `{a}`: `(aa)*` — don't forget `0` is even so `ε ∈ L`!)*
- **Short-string traps:**
  - *Start = End (`ε ∉ L`):* `aΣ*a + bΣ*b` misses `a` and `b` → fix to **`aΣ*a + bΣ*b + a + b`**!
  - *Start ≠ End:* `aΣ*b + bΣ*a` (length always `≥ 2`, no extra terms needed!).
  - *No `00`:* `(1 + 01)*` misses trailing `0`s → fix to **`(1 + 01)*(0 + ε)`**!
  - *Not ending `aa`:* `Σ*(ab + ba + bb)` misses length `< 2` → fix to **`ε + a + b + Σ*(ab + ba + bb)`**!
  - *No `ba` substring:* **`a*b*`** (once a `b` appears, no `a` can ever follow!).

```quiz
q: Why is baab NOT in R₂ = (a*b*ab)* even though baab ends with ab?
a | Because R₂ forbids starting with b | Counterexample: babab starts with b and IS in R₂ ((bab)(ab))!
*b | 1 copy can't put b before aa; 2 copies of length 4 give only abab; ≥3 copies have length ≥ 6 | Correct! Plus ε ∈ L(R₂) shows R₂ isn't "all strings ending with ab".
c | Because R₂ allows at most one b before ab | Counterexample: bbbab IS in R₂ (a⁰ b³ ab).
explain: Test every possible copy count `k` of `(a*b*ab)`:
- `k = 0`: `ε` (length 0 ≠ 4)
- `k = 1`: `a*b*ab` forces all `a`s before all `b`s in the prefix, so `b` cannot precede `aa`!
- `k = 2`: to sum to length 4, both copies must be length 2 (`ab` + `ab` = `abab ≠ baab`)!
- `k ≥ 3`: minimum length is `2k ≥ 6 > 4`!
trap: Always check `k = 0`, `k = 1`, `k = 2`, `k ≥ 3` when refuting membership in a starred RE!
```

```summary
End of Lecture 5 (Learn). Now master all 15 problems in the Practice deck!
```
