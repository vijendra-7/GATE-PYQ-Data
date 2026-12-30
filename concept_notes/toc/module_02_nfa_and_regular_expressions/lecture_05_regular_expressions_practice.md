## Practice Deck — Lecture 5: Regular Expressions

15 targeted problems covering formal definitions, `∅`/`ε` traps, precedence, unfoldings, `R₁` vs `R₂`, and short-string edge cases.

### Q1 · Basic `∅` & `ε` Identities

```quiz
q: What are the three languages (L(∅*), L(∅⁺), L(ε⁺))?
a | (∅, ∅, {ε}) | Remember L⁰ = {ε} for EVERY language, so ∅* contains ∅⁰ = {ε}!
*b | ({ε}, ∅, {ε}) | Correct! ∅* = {ε} ∪ ∅ ∪ … = {ε}; ∅⁺ = ∅ ∪ ∅ ∪ … = ∅; ε⁺ = {ε}.
c | ({ε}, {ε}, {ε}) | ∅⁺ starts at ∅¹ = ∅ (no ∅⁰ term!), so L(∅⁺) = ∅!
explain: Use `L⁰ = {ε}`:
- `∅* = ∅⁰ ∪ ∅¹ ∪ ∅² ∪ … = {ε} ∪ ∅ ∪ … = {ε}`.
- `∅⁺ = ∅¹ ∪ ∅² ∪ ∅³ ∪ … = ∅`.
- `ε⁺ = {ε}¹ ∪ {ε}² ∪ … = {ε}`.
trap: Never confuse `∅*` (`{ε}`) with `∅⁺` (`∅`), or `{ε}` with `∅`!
```

### Q2 · Union vs Concatenation & Validity

```quiz
q: Which statement is TRUE?
a | a + b generates the string ab | '+' means OR (union), so L(a + b) = {a, b}.
b | aⁿ is a valid regular expression | Variable powers (aⁿ, aⁿbᵐ, aⁿbⁿ) are NOT regular expressions!
*c | a⁵ and r^{100} are valid regular expressions, while aⁿ is NOT | Correct! Fixed constant powers are shorthand for finite concatenation.
explain: `a + b` gives `{a} ∪ {b} = {a, b}` (no `ab`). For any RE `r` and fixed constant `c`, `r^c` simply repeats `r` `c` times — completely valid. Variable exponents like `aⁿ` are invalid RE syntax.
trap: Seeing `aⁿ` inside set-builder notation `{aⁿ | n ≥ 0}` often tricks beginners into treating `aⁿ` itself as an RE.
```

### Q3 · Precedence: `GO*` vs `(GO)*` and `a + b·c`

```quiz
q: What are L(GO*), L((GO)*), and L(a + b·c)?
*a | {GOⁿ | n≥0}, {(GO)ⁿ | n≥0}, {a, bc} | Correct! Star > Concat > Union.
b | {(GO)ⁿ | n≥0}, {(GO)ⁿ | n≥0}, {ac, bc} | Star binds tighter than concat, and concat binds tighter than union!
c | {GOⁿ | n≥0}, {(GO)ⁿ | n≥0}, {ac, bc} | Concat binds tighter than '+', so a + b·c = a + (bc) = {a, bc}.
explain: Priority ladder: `( )` > `* / +` > `·` > `| / +`. So `GO*` repeats only `O` (`G, GO, GOO, …`), `(GO)*` repeats `GO` (`ε, GO, GOGO, …`), and `a + b·c` parses as `a + (bc)` → `{a, bc}`.
trap: Also remember `ab*c | d` parses as `((a(b*))c) | d` = `{d} ∪ {abⁿc | n ≥ 0}`.
```

### Q4 · Independent Exponents (`a*b*`, `a⁺b⁺`, `(01⁺)²`)

```quiz
q: Which language equals L((01⁺)²)?
a | {01ⁿ01ⁿ | n ≥ 1} | That ties the two ⁺ exponents together — wrong!
*b | {01ⁿ01ᵐ | n, m ≥ 1} | Correct! Expand to (01⁺)(01⁺) — the two pluses are completely independent!
c | {01ⁿ01ᵐ | n, m ≥ 0} | '+' requires ≥ 1 occurrence of '1' in each block, not 0!
explain: Expanding `(01⁺)² = (01⁺)(01⁺)`: each `1⁺` independently picks its own count (`n ≥ 1` and `m ≥ 1`). Same rule applies to `a*b* = {aⁿbᵐ | n, m ≥ 0}` and `a⁺b⁺ = {aⁿbᵐ | n, m ≥ 1}`!
trap: `{aⁿbⁿ}` and `{01ⁿ01ⁿ}` aren't even regular languages!
```

### Q5 · `a* + b*` Membership Check

```quiz
q: Is the string 'ab' in L(a* + b*)?
a | Yes — pick a from a* and b from b* | That would be concatenation (a*b*), NOT union (a* + b*)!
*b | No — L(a* + b*) contains only all-a strings or all-b strings | Correct! L(a* + b*) = {ε, a, aa, …, b, bb, …}.
explain: `L(a* + b*) = L(a*) ∪ L(b*)` = `{aⁿ | n ≥ 0} ∪ {bᵐ | m ≥ 0}`. No string mixing `a` and `b` can be generated.
trap: Never confuse `a* + b*` (union) with `a*b*` (concat) or `(a + b)*` (universal `Σ*`).
```

### Q6 · Classic Trick: `L(0*1)`

```quiz
q: For r = 0*1 over Σ = {0, 1}, which is TRUE?
a | L(r) = all strings ending with 1 | Counterexample: 1011 ends with 1, yet 1011 ∉ L(0*1).
b | L(r) = all strings with exactly one 1 | Counterexample: 0100 has one 1, yet 0100 ∉ L(0*1).
*c | Neither — L(r) = strings with exact one 1, located at the very end | Correct! Both constraints hold at once: {0ⁿ1 | n ≥ 0}.
explain: `1011` disproves (a) and `0100` disproves (b). Exact language: `{1, 01, 001, 0001, …}`.
trap: Disproving (a) doesn't prove (b) — test BOTH!
```

### Q7 · Unfolding `(0*1*)*` and `a*(ba*)*`

```quiz
q: Evaluate L((0*1*)*) and L(a*(ba*)*), and check whether '10' is in L((0*1*)*).
*a | Both equal Σ*; YES, 10 ∈ L((0*1*)*) | Correct! Take (0⁰1¹)(0¹1⁰) = 10; unfolding a*(ba*)* partitions Σ* by #b!
b | L((0*1*)*) = 0*1* (NO to '10'); a*(ba*)* = Σ* | Outer star erases the "0s before 1s" constraint!
c | Both are strict subsets of Σ* | Each inner expression generates both single symbols (0, 1 or a, b).
explain: For `10 ∈ L((0*1*)*)`: use 2 copies `(0⁰1¹)(0¹1⁰) = 1·0` (and `1011000 = (0⁰1¹)(0¹1²)(0³1⁰)`). For `a*(ba*)*`: unfolding gives `a*` (0 `b`s) `+ a*ba*` (1 `b`) `+ a*ba*ba*` (2 `b`s) `+ … = Σ*`.
trap: Never confuse `(0*1*)*` (= `Σ*`) with `0*1*`!
```

### Q8 · Comparing `(01⁺)*` vs `1*(01⁺)*` vs `(1 + 01⁺)*` vs `(1 + 01)*`

```quiz
q: Which expression generates a DIFFERENT language from the other three?
*a | (01⁺)* | Correct! Rejects '1' and strings starting with '1' (unlike the other three!).
b | 1*(01⁺)* | Accepts all strings where every 0 is followed by ≥ 1 '1'.
c | (1 + 01⁺)* | Same! Extra '1's already come from repeating '1', so ⁺ is redundant.
d | (1 + 01)* | Same! Cleanest minimal form.
explain: Options (b), (c), and (d) all equal `{w ∈ {0,1}* | every 0 is followed by at least one 1}` (including `ε, 1, 11, 111010111`). Option (a) lacks leading `1*`, so it cannot start with `1`!
trap: Notice the `⁺` in `(1 + 01⁺)*` is **redundant** — `(1 + 01)*` generates the exact same strings.
```

### Q9 · `a(aa + b)*` True / False

```quiz
q: True or False: ALL five strings {a, aaa, ab, aaab, aaaaa} are generated by a(aa + b)*.
*a | True | Correct! a·ε, a·aa, a·b, a·aa·b, a·aa·aa!
b | False | Every string starts with 'a' and breaks the rest cleanly into 'aa' and 'b' blocks!
explain: Match each string against `a · (aa + b)*`:
- `a = a · ε`
- `aaa = a · (aa)`
- `ab = a · (b)`
- `aaab = a · (aa)(b)`
- `aaaaa = a · (aa)(aa)`
All 5 are generated!
trap: Contrast with `(aa + b)*`, which rejects `aba` (unpaired `a` between `b`s).
```

### Q10 · `R₁ = (b*aba*)*` vs `R₂ = (a*b*ab)*` (6 Strings!)

```quiz
q: Which classification of (baba, aab, babab, abba, ababa, abaaaab) under R₁ = (b*aba*)* and R₂ = (a*b*ab)* is completely right?
*a | R₁ only, R₂ only, Both, Neither, R₁ only, Both | Correct! Every single one checked!
b | R₁ only, R₂ only, Both, R₂ only, R₁ only, Both | abba ends in 'a', not 'ab', so it CANNOT be in R₂!
c | Both, R₂ only, Both, Neither, R₁ only, Both | baba ends in 'a', not 'ab', so it CANNOT be in R₂!
explain:
- `baba`: `R₁` (1 copy) ✓, `R₂` (ends in `a`) ✗ → **Only `R₁`**.
- `aab`: `R₁` (1 copy allows ≤ 1 `a` before `b`; `≥2` copies need `≥2` `b`s) ✗, `R₂` (`a·ε·ab`) ✓ → **Only `R₂`**.
- `babab`: `R₁` `(bab)(ab)` ✓, `R₂` `(bab)(ab)` ✓ → **Both**.
- `abba`: `R₁` (1 copy can't put `b` after `ab`; `≥2` copies need `≥2` `ab`s) ✗, `R₂` (ends in `a`) ✗ → **Neither**.
- `ababa`: `R₁` `(ab)(aba)` ✓, `R₂` (ends in `a`) ✗ → **Only `R₁`**.
- `abaaaab`: `R₁` `(abaaa)(ab)` ✓, `R₂` `(ab)(aaaab)` ✓ → **Both**.
trap: `R₂` is NOT *"all strings ending with `ab`"* — both `ε ∈ L(R₂)` and `baab ∉ L(R₂)` disprove that!
```

### Q11 · Three Views of *"Contains `a`"*

```quiz
q: Over Σ = {a, b}, which of the following does NOT represent "all strings containing at least one a"?
a | Σ*aΣ* | Valid — 'any a' point of view.
b | b*a(a+b)* | Valid — 'first a' point of view.
c | (a+b)*ab* | Valid — 'last a' point of view.
*d | b*ab* | Correct! b*ab* accepts EXACTLY one 'a' (misses 'aa', 'aba', …).
explain: Replacing *one* `Σ*` with `b*` still generates all strings containing `a` (anchoring on the first or last `a`). Replacing *both* restricts `#a = 1`.
trap: Pair this with *"at most one `a`"* = `b* + b*ab* ≡ b*(a + ε)b*` (and *"at most one `0`"* = `1*(0 | ε)1*`).
```

### Q12 · Short-String Traps (*Start = End* & *Not Ending `aa`*)

```quiz
q: Over Σ = {a, b}, pick the correct pair for: (1) Start = End (ε ∉ L), (2) Not ending with aa.
*a | (1) aΣ*a + bΣ*b + a + b · (2) ε + a + b + Σ*(ab + ba + bb) | Correct! Both include short strings!
b | (1) aΣ*a + bΣ*b · (2) Σ*(ab + ba + bb) | Misses length-1 strings (a, b) in (1) and length < 2 (ε, a, b) in (2)!
c | (1) aΣ*a + bΣ*b + a + b · (2) a + b + Σ*(ab + ba + bb) | Forgot ε in (2) — ε does NOT end with aa!
explain: (1) Length ≥ 2 strings are `aΣ*a + bΣ*b`; length-1 strings `a` and `b` start and end with the same symbol! (2) Length ≥ 2 not ending in `aa` end in `ab, ba, bb`; length `< 2` strings (`ε, a, b`) also do NOT end in `aa`.
trap: Always test `ε`, `a`, and `b` against every RE you build!
```

### Q13 · Even `#a` and No `00` Substring

```quiz
q: Which RE represents "no two consecutive 0s" over Σ = {0, 1}?
a | (1 + 01)* | Misses valid strings ending in '0' like '0', '10', '010'!
*b | (1 + 01)*(0 + ε) | Correct! Optional trailing '0' covers every string without '00'.
c | (0 + 1)* − 00 | Subtraction is not a basic RE operator.
explain: Every non-final `0` must be immediately followed by `1` (`(1 + 01)*`). Allowing an optional trailing `0` via `(0 + ε)` catches strings ending in `0`!
trap: Also remember even `#a` over `{a, b}` = `(b + ab*a)* ≡ b*(ab*ab*)* ≡ (b*ab*a)*b*` (and over `{a}`: `(aa)*`).
```

### Q14 · Avoiding Substring `ba`

```quiz
q: Over Σ = {a, b}, which RE represents all strings that do NOT contain the substring 'ba'?
a | a⁺b⁺ | Misses ε, 'a', 'b', 'aaa', 'bbb'!
*b | a*b* | Correct! Once a 'b' appears, no 'a' may follow — so all a's precede all b's.
c | b*a* | That forbids 'ab', not 'ba'!
explain: Forbidding `ba` means every `a` must come before every `b`, covering `ε`, `a⁺`, `b⁺`, and `a⁺b⁺` all at once → **`a*b*`**.
trap: Check `ε`, pure `a`s, and pure `b`s whenever a substring is forbidden.
```

### Q15 · Length & Identity Checks

```quiz
q: Which expression equals Σ* = (a + b)*, and what is the RE for "starting & ending with different symbols" (Σ = {a, b})?
*a | (a + b)*a*b* = Σ*; different start/end = aΣ*b + bΣ*a | Correct! No extra length-1 terms needed since start ≠ end forces length ≥ 2.
b | (a* + b*)* = Σ*; different start/end = aΣ*b + bΣ*a + a + b | Length-1 strings start and end with the SAME symbol!
c | a* + b* = Σ*; different start/end = aΣ*b + bΣ*a | a* + b* misses 'ab'!
explain: Picking `w` from `(a+b)*`, `ε` from `a*`, `ε` from `b*` generates every `w ∈ Σ*`, and no RE can exceed `Σ*`. For start ≠ end, every valid string has length ≥ 2, so `aΣ*b + bΣ*a` is exact!
trap: Also remember the RE → Regular Language mapping is **many-to-one** (converse FALSE!).
```

```summary
Practice complete! Switch to the Short Note or continue to Lecture 5B (FA → Regular Expressions).
```
