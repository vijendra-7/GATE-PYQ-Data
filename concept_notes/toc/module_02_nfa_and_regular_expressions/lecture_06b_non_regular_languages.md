## 1. Deciding Regular vs. Non-Regular

Before guessing "matching = non-regular," run a strict 5-step checklist to classify any candidate language `L` over [[Alphabet]] `Σ`.

| Step | Check | Verdict |
| :---: | :--- | :--- |
| `1` | Understand exact strings in & out of `L` | Simplify hidden syntax first! |
| `2` | Is `L` finite? | **Always Regular** |
| `3` | Can you build a [[DFA]] / [[NFA]] / [[Regular Expression]]? | **Regular** |
| `4` | Closure under [[Complement]], `∪`, `∩`, `−`, `⊕`, `·`, `*` | **Closed for Regular** |
| `5` | Infinite possibilities of independent matching/counting? | **Prove Non-Regular** |

```figure
id: nr_fooling_set_dfa
caption: Pigeonhole contradiction pattern — an infinite fooling set forces two distinct prefixes to collide in one finite DFA state, yet suffix z separates them.
```

```aside
label: Formal method.
To prove L is a [[Non-Regular Language]], construct an infinite [[Fooling Set]] S such that for every pair x ≠ y ∈ S, some distinguishing suffix z places exactly one of xz, yz inside L.
```

```summary
Any [[DFA]] has finitely many states, so an infinite [[Fooling Set]] guarantees two strings collide in the same state — impossible for a valid recognizer.
```

## 2. Canonical Non-Regular Fooling-Set Proofs

Two classic infinite-comparison languages proved non-regular via explicit [[Fooling Set]]s.

### Example 1 · [[Balanced Parentheses]] over `Σ = { (, ) }`

```formula
\text{(i) } \#(\, = \#) \text{ in } w
\text{(ii) } \forall\,\text{prefix } y \text{ of } w:\; \#(\, \ge \#)
```

- **Sample strings in `L`:** `ε`, `()`, `()()`, `(())`, `((()))`, `(()())(()())`.
- **Not in `L`:** `)(`, `())`, `((`.
- **Fooling set:** `S = { (, ((, (((, (⁴, … }`.
- **Contradiction:** Suppose `(ⁱ` and `(ʲ` (`i ≠ j`) land in the same DFA state `q₁`. Append `z = )ⁱ`: then `(ⁱ)ⁱ ∈ L`, whereas `(ʲ)ⁱ ∉ L` (unbalanced count). Contradiction!

```aside
label: Slide typo note (P26).
tone: warn
Handwritten inequality on P26 reads #( ≥ #(. The formal definition (P24, P27, P28) is #( ≥ #) in every prefix.
```

### Example 2 · `L₂ = { 010010001…0ⁱ1 | i ≥ 1 }`

- **Sample strings in `L₂`:** `01` (`i=1`), `01001` (`i=2`), `010010001` (`i=3`).
- **Not in `L₂`:** `ε`, `10`, `010001`, `0010001`.
- **Fooling set:** `S = { 01, 01001, 010010001, … }`.
- **Contradiction:** If prefix `x` (ending in `0ⁱ1`) and `y` (ending in `0ʲ1`, `i ≠ j`) share state `q₁`, suffix `z = 0ⁱ⁺¹1` keeps `xz ∈ L₂` while breaking `yz ∉ L₂`.

```summary
Always choose a [[Fooling Set]] of prefixes where the next required block strictly depends on which prefix you chose.
```

## 3. Unary Languages, Sequences & Primes

Even over a single-letter [[Alphabet]] `Σ = {0}` or `{a}`, a language is non-regular whenever the gaps between consecutive valid lengths grow without bound or lack a periodic pattern.

| Language | Lengths / Consecutive Gaps | Class |
| :--- | :--- | :---: |
| `{0²ⁱ \| i ≥ 0}` | `0, 2, 4, 6, …` *(gaps: `2, 2, 2, …` → `(00)*`)* | **Regular** |
| `{0ⁱ² \| i ≥ 0}` | `0, 1, 4, 9, 16, …` *(gaps: `1, 3, 5, 7, 9, …`)* | **Non-Regular** |
| `{a^(2ⁿ) \| n ≥ 1}` | `2, 4, 8, 16, 32, …` *(gaps: `2, 4, 8, 16, …`)* | **Non-Regular** |
| `{a^(n!) \| n ≥ 1}` | `1, 2, 6, 24, 120, …` *(gaps: `1, 4, 18, 96, …`)* | **Non-Regular** |
| `{0ᵖ \| p prime}` | `2, 3, 5, 7, 11, 13, …` *(no periodic pattern)* | **Non-Regular** |

```aside
label: Slide typo note (P87).
tone: warn
Under L = {a^(2ⁿ) | n ≥ 1}, the slide copied "consecutive factorial numbers" from P86 — it should say powers of 2.
```

```aside
label: Proof caveat for primes (P90–P93).
Slides test concrete colliding prime pairs (e.g., a², a³ + suffix a² ⇒ a⁴ accepted, a⁵ rejected; a⁷, a¹⁹ + suffix a⁶ ⇒ a²⁵ accepted, a¹³ rejected). Formally, any DFA loop of length k starting at a prime p forces p + pk = p(k+1) (composite!) to be accepted — contradicting regularity for every DFA.
```

```summary
Unary regular languages are always ultimately periodic (arithmetic progressions of length). Primes, squares, 2ⁿ, and n! never are.
```

## 4. Disguised Regular Traps & Finite Bounds

Do *not* judge a language by how its formula looks — simplify it first! Every item below trips students who skip Step 1.

| Language | True Meaning / RE | Class |
| :--- | :--- | :---: |
| `L₁·L₂`, `L₁={aⁿ}`, `L₂={bⁿ}` | `a*b*` *(independent exponents `m, n`)* | **Regular** |
| `{aⁿaⁿ \| n ≥ 0}` | `{a²ⁿ} = (aa)*` | **Regular** |
| `{1ⁿ1ⁿ \| n ≥ 0}` | `{1²ⁿ} = (11)*` | **Regular** |
| `{aⁿbⁿ \| n < 1000}` | Finite (`1000` strings) | **Regular** |
| `{aⁿbⁿcⁿ \| n < 3}` | Finite `{ε, abc, aabbcc}` *(assuming `n ≥ 0`)* | **Regular** |
| `{aᵐbⁿ \| n ≥ 10, m ≤ 10}` | `(ε + a + … + a¹⁰) b¹⁰ b*` | **Regular** |
| `{aⁿbᵐaⁿ \| n ≥ 10, m ≤ 10}` | Unbounded `n` still matches! | **Non-Regular** |
| Palindromes, `Σ = {a}` | `a*` *(unary always reads same both ways!)* | **Regular** |
| `{aᵐbⁿ \| m, n odd}` | `(aa)*a (bb)*b` | **Regular** |
| `{aᵐbⁿ ∪ bᵐaⁿ}` | `a*b* + b*a*` | **Regular** |
| `{1ᵐ01ⁿ \| m > n}` | Unbounded compare `m` vs `n` | **Non-Regular** |

```figure
id: nr_parity_grid_4state
caption: 4-state parity grid DFA for strings over {0, 1} with an even number of 0s and an even number of 1s (GATE IT 2008 Q35 L₃).
```

```aside
label: Always check Σ!
tone: warn
Palindromes are non-regular over {0, 1}, yet regular (a*) over unary {a}.
```

```summary
A bound like m ≤ 10 makes a language regular only when the matched variable is bounded — {aⁿbᵐaⁿ | n ≥ 10, m ≤ 10} stays non-regular.
```

## 5. Equal Substring Counts: Dependent vs. Independent

Comparing two substring counts is **regular** only when the [[Alphabet]] locks their difference to a bounded set.

```figure
id: nr_switch_transitions
caption: Alternating 01 (↑) and 10 (↓) transitions over {0, 1} — two ↑ moves cannot occur without a ↓ between them, locking |#01 − #10| ≤ 1.
```

| Condition | `Σ = {0, 1}` | `Σ = {0, 1, 2}` |
| :--- | :--- | :--- |
| `#0 = #1` | **Non-Reg** *(independent)* | **Non-Reg** |
| `#01 = #10` | **Reg:** `ε + Σ + 0Σ*0 + 1Σ*1` | **Non-Reg** *(`012012…`)* |
| `#00 = #11` | **Non-Reg** *(`000000…`)* | **Non-Reg** |
| `#010 = #101` | **Non-Reg** *(`010010…`)* | **Non-Reg** |
| `#0 = #01` | **Reg:** `(1 + 01)*` | **Reg:** `(1 + 2 + 01)*` |
| `#011 = #110` | **Reg** *(diff ∈ `{−1, 0, +1}`)* | **Non-Reg** *(`0112011…`)* |
| `#110 ≥ #011` | **Reg** *(starts `11` ≥ ends `11`)* | **Non-Reg** |
| `#000 ≥ #111` | **Non-Reg** *(`0ᵏ⁺²1ᵐ⁺²`)* | **Non-Reg** |

```aside
label: Slide typo note (P142).
tone: warn
Slide P142 wrote 0* + 1* + 0Σ*0 + 1Σ*0 — the last term must be 1Σ*1 (matching P127 and P129).
```

```aside
label: Exact formula for #110 vs #011.
Every maximal run of ≥2 ones starts with 011 (unless at start) and ends with 110 (unless at end). Hence over {0, 1}, #110 − #011 = [starts with 11] − [ends with 11] — finite-state checkable!
```

```summary
Adding a third symbol 2 breaks the alternation lock (012012… resets without 10), flipping #01 = #10 and #011 = #110 to non-regular.
```

## 6. GATE PYQ Practice

```quiz
q: GATE CSE 2008 Q53 — Which of I={aⁿb²ᵐ}, II={aⁿbᵐ with n=2m}, III={aⁿbᵐ with n≠m}, IV={xcy with x,y ∈ {a,b}*} are regular?
*a | I and IV only | Correct! I = a*(bb)* and IV = (a+b)*c(a+b)* (exactly one c). II and III need unbounded comparison.
b | I and III only | III (n ≠ m) is non-regular — complement intersected with a*b* gives {aⁿbⁿ}.
c | I only | IV is also regular! c need not sit in the exact middle — x and y are independent.
d | IV only | I has independent n, m: its Regular Expression is a*(bb)*.
```

```quiz
q: GATE CSE 2014 S2 Q15 — Given L₁ = {aⁿ, n ≥ 0} and L₂ = {bⁿ, n ≥ 0}, check: I. L₁·L₂ is regular; II. L₁·L₂ = {aⁿbⁿ, n ≥ 0}.
*a | Only I | Correct! Concatenation binds independent exponents: L₁·L₂ = a*b* (regular).
b | Only II | II falsely equates the dummy variable n across both sets!
c | Both I and II | II is false because a²b⁵ ∈ L₁·L₂.
d | Neither I nor II | I is true: regular languages are closed under concatenation.
```

```quiz
q: GATE CSE 2015 S2 Q51 — Which of L₁={wxwᴿ with w,x ∈ {a,b}*, len(w)>0, len(x)>0}, L₂={aⁿbᵐ with m≠n}, L₃={aᵖbᑫcʳ} are regular?
*a | L₁ and L₃ only | Correct! Shrink w to length 1: L₁ = a(a+b)⁺a + b(a+b)⁺b (regular). L₃ = a*b*c* (regular).
b | L₂ only | L₂ requires unbounded comparison and is non-regular.
c | L₂ and L₃ only | L₂ is non-regular while L₁ hides a regular pattern.
d | L₃ only | L₁ is regular because x absorbs everything except the first and last symbol.
```

```quiz
q: GATE CSE 2001 Q2.6 — Which of L1={ww}, L2={wwᴿ} (w ∈ {a,b}*), L3={0²ⁱ}, L4={0ⁱ²} (i ≥ 0) are regular?
a | Only L1 and L2 | Both {ww} and {wwᴿ} over {a,b} are non-regular.
b | Only L2, L3 and L4 | L2 and L4 (square gaps 1, 3, 5, …) are non-regular.
c | Only L3 and L4 | L4 = {0ⁱ²} has strictly growing gaps between consecutive squares.
*d | Only L3 | Correct! Only L3 = (00)* is regular.
```

```quiz
q: GATE CSE 2014 S2 Q36 — Over {0,1}*, L₁ = {#110 ≥ #011} and L₂ = {#000 ≥ #111}. Which statement is TRUE?
*a | L₁ is regular but not L₂ | Correct! #110 − #011 = [starts 11] − [ends 11] (regular). 000 and 111 are independent (non-regular).
b | L₂ is regular but not L₁ | Reversed — L₁ is regular, L₂ is not.
c | Both L₁ and L₂ are regular | L₂ requires unbounded comparison between 000 and 111 runs.
d | Neither L₁ nor L₂ is regular | L₁ is finite-state checkable by tracking the first and last two bits.
```

```aside
label: Also in lecture — GATE IT 2008 Q35.
L₁ = {0ᵐ1ⁿ | 0 ≤ m ≤ n ≤ 10000} (finite, 50,015,001 strings → Regular), L₂ = {palindromes over {0,1}} (Non-Regular), L₃ = {even 0s & even 1s} (4-state DFA → Regular). Answer: D (L₂ only). Note: P75 typo wrote 0ⁿ1ⁿ instead of 0ᵐ1ⁿ.
```

```summary
End of 6B. Always inspect alphabet Σ and variable independence before declaring a language non-regular!
```
