## Practice Deck — Lecture 2E: Keys, Counting & Combinatorics

Every single check, counting question, and formula drill from the lecture — with full step-by-step explanations.

### Q1 · Superkey Check (`account` table)

```quiz
q: Given account(acct_id, branch_name, balance) where {acct_id} is the only candidate key, is {acct_id, balance} a superkey?
*a | Yes | Correct! Every tuple has a unique (acct_id, balance) pair — adding attributes to a superkey yields another superkey.
b | No — balance is redundant | Redundancy only prevents it from being a candidate key, not a superkey.
explain: Because `{acct_id}` already distinguishes every tuple, `{acct_id, balance}` also distinguishes every tuple. Adding any attribute to a superkey always produces another superkey — though not all superkeys are minimal or equally useful.
trap: Being a superkey does NOT make `{acct_id, balance}` a candidate key (only `{acct_id}` is minimal).
```

### Q2 · Non-Key Column Check (`account` table)

```quiz
q: In account(acct_id, branch_name, balance) with rows (A-301, New York, 350), (A-307, Seattle, 275), (A-318, Los Angeles, 550), (A-319, New York, 80), (A-322, Los Angeles, 275), is {branch_name} a superkey?
a | Yes | Two accounts are in New York and two in Los Angeles — branch_name fails uniqueness.
*b | No | Correct! Each branch can have multiple accounts, so branch_name cannot uniquely identify a tuple.
explain: Both `New York` (`A-301`, `A-319`) and `Los Angeles` (`A-318`, `A-322`) repeat in the table. Therefore `t₁[branch_name] = t₂[branch_name]` does NOT imply `t₁ = t₂`.
trap: Even in a tiny snapshot without repeats, key constraints are a **schema-level** property across all valid instances.
```

### Q3 · Valid Candidate-Key Set (Antichain Test)

```quiz
q: In R(a, b, c, d, e, f), which of the following is NOT a possible set of all candidate keys?
a | {a, bc} | Valid — disjoint keys; unused attribute f is completely allowed.
b | {abcde} | Valid — single composite candidate key.
c | {a, b, c, d, e} | Valid — every attribute can be its own CK (like Passport, Aadhaar, PAN).
*d | {a, ab, bc} | Correct! a ⊂ ab violates minimality — ab cannot be a candidate key if a already is!
explain: Check every option against the two antichain rules (non-empty, no proper-subset containment): `{a, bc}` ✓, `{abcde}` ✓, `{a, b, c, d, e}` ✓ (think Passport, Aadhaar, PAN), `{ab, bc}` ✓. In `{a, ab, bc}`, **`a` is a proper subset of `ab`**, so `ab` is NOT minimal — impossible!
trap: Unused attribute `f` does NOT invalidate any option! Both overlapping keys (`{ab, bc}`) and unequal-size keys (`{a, bc}`) are valid.
```

### Q4 · Empty Candidate-Key Set Trap

```quiz
q: In R(a, b, c, d, e, f), is { } (the empty set) a valid set of all candidate keys?
a | Yes — if no single column is unique | Even then, the set of all attributes is always a superkey, guaranteeing ≥ 1 CK!
*b | No — every relation always has at least one candidate key | Correct! In the formal Relational Model, no two rows are identical, so at least one CK always exists.
explain: Because a formal relation is a mathematical set (no duplicate rows), the full attribute set `{a, b, c, d, e, f}` is always a superkey. Shrinking it until minimal guarantees **at least one candidate key always exists** — so `{ }` is impossible.
trap: Students sometimes confuse "no *simple* (1-attribute) CK exists" with "no CK exists at all".
```

### Q5 · Full-Schema CK Constraint

```quiz
q: In R(a, b, c, d, e), if abcde is known to be a candidate key, what is (max #CKs, max #SKs)?
*a | (1, 1) | Correct! By minimality no proper subset can be an SK or CK, and no larger subset exists — so only {abcde} itself.
b | (10, 31) | If any proper subset were a CK, abcde wouldn't be minimal!
c | (1, 31) | Only 1 subset contains all 5 attributes: {abcde} itself.
d | (5, 31) | No single attribute can be a CK if abcde is minimal.
explain: Since `{abcde}` is a CK, **no proper subset** of `{abcde}` can be a superkey (otherwise `{abcde}` wouldn't be minimal). And no subset of `R` is larger than `{abcde}`. Thus **exactly 1 CK** and **exactly 1 SK** exist: `{abcde}` itself.
trap: Those counts are actually *exact* `(1, 1)`, not merely loose upper bounds!
```

### Q6 · Max #Superkeys for `n = 5`

```quiz
q: For relation schema R(a, b, c, d, e), what is the MAXIMUM number of superkeys possible?
a | 10 | 10 = C(5, 2) is the max number of CANDIDATE keys, not superkeys!
b | 32 | 32 = 2⁵ includes the empty set ϕ, which is NOT a superkey!
*c | 31 | Correct! Make every single attribute a CK → every non-empty subset is an SK → 2⁵ − 1 = 31.
explain: To maximize superkeys, make every individual attribute `a, b, c, d, e` a candidate key. Every non-empty subset then contains at least one CK and becomes a superkey. Out of `2⁵ = 32` total subsets, subtract **`1`** for the **empty set `ϕ`**: `2⁵ − 1 = 31`.
trap: Never forget `− 1` to exclude the empty set `ϕ`, and never confuse max #SK (`2ⁿ − 1`) with max #CK (`C(n, ⌊n/2⌋)`).
```

### Q7 · Max #Candidate Keys Simultaneously (`n = 5`)

```quiz
q: For relation schema R(a, b, c, d, e), what is the MAXIMUM number of candidate keys possible simultaneously?
a | 5 | Taking all size-1 subsets gives only 5 CKs — middle sizes yield more!
*b | 10 | Correct! C(5, 2) = C(5, 3) = 10 — achieved by all 2-attribute or all 3-attribute subsets.
c | 31 | 31 is the max number of SUPERKEYS (2⁵ − 1), not candidate keys.
d | 20 | 20 = C(6, 3) is for n = 6, not n = 5.
explain: By Sperner's / Pascal's triangle peak rule, `max #CKs = C(n, ⌊n/2⌋) = C(n, ⌈n/2⌉)`. For `n = 5`, `⌊5/2⌋ = 2` and `⌈5/2⌉ = 3`, giving `C(5, 2) = C(5, 3) = (5 × 4) / 2 = 10` simultaneous candidate keys.
trap: Remember that for odd `n`, **two** uniform sizes (`⌊n/2⌋` and `⌈n/2⌉`) tie for the maximum!
```

### Q8 · Small Enumeration Check (`n = 3`)

```quiz
q: In R(a, b, c), what is the maximum number of candidate keys possible simultaneously, and which families achieve it?
a | 3 — only {a, b, c} | Size 2 ({ab, bc, ca}) also gives 3 simultaneous CKs!
*b | 3 — either {a, b, c} OR {ab, bc, ca} | Correct! C(3, 1) = C(3, 2) = 3.
c | 7 — all non-empty subsets | 7 = 2³ − 1 is max #SKs, not max #CKs.
explain: Because `n = 3` is odd, `⌊3/2⌋ = 1` and `⌈3/2⌉ = 2` tie at `C(3, 1) = C(3, 2) = 3`. You can take all three size-1 subsets `{a, b, c}` OR all three size-2 subsets `{ab, bc, ca}` (but not both together, since `a ⊂ ab`!).
trap: Two CK families that tie at the maximum can NEVER be combined into one set!
```

### Q9 · Small Enumeration Check (`n = 4`)

```quiz
q: In R(a, b, c, d), what is the maximum number of candidate keys possible simultaneously?
a | 4 | Size 1 ({a,b,c,d}) and size 3 ({abc,abd,acd,bcd}) give only 4.
*b | 6 | Correct! Size 2 ({ab, ac, ad, bc, bd, cd}) gives C(4, 2) = 6.
c | 15 | 15 = 2⁴ − 1 is the max number of SUPERKEYS.
explain: Enumerate all uniform-size families for `R(a, b, c, d)`:
- Size 1: `{a, b, c, d}` → `4`
- Size 2: `{ab, ac, ad, bc, bd, cd}` → **`6`** ✓
- Size 3: `{abc, acd, abd, bcd}` → `4`
- Size 4: `{abcd}` → `1`
Peak occurs at `k = 4/2 = 2`, giving `6` candidate keys.
trap: Mixing sizes (like picking `{a}` plus `{bc, bd, cd}`) reduces the total — here giving only 4 instead of 6!
```

### Q10 · Worked Example (`n = 6`)

```quiz
q: In R(a, b, c, d, e, f), what is the maximum number of candidate keys possible simultaneously?
a | 15 | 15 is C(6, 2) = C(6, 4) — pick the middle size k = 3!
*b | 20 | Correct! C(6, 3) = (6 × 5 × 4) / 6 = 20 candidate keys.
c | 63 | 63 = 2⁶ − 1 is the max number of SUPERKEYS.
explain: For `n = 6` (even), the unique peak occurs at `k = 6/2 = 3`. Take all size-3 subsets `{abc, acd, aef, bcd, …}`: `C(6, 3) = (6 × 5 × 4) / 3! = 120 / 6 = 20`.
trap: Always divide by `k!` (`3! = 6`), not by `k` (`3`)!
```

### Q11 · Maximizing `C(n, k)` (Pascal's Triangle)

```quiz
q: For a fixed n, which value(s) of k maximize the binomial coefficient C(n, k)?
a | k = 1 and k = n − 1 | C(n, 1) = n is far smaller than the center of Pascal's triangle.
*b | k = ⌊n/2⌋ and k = ⌈n/2⌉ | Correct! C(n, k) peaks at the center (both values coincide when n is even).
c | k = n | C(n, n) = 1 is the minimum value.
explain: Look at Pascal's triangle rows:
- `n = 2`: `1  ②  1` → peak at `k = 1`
- `n = 3`: `1  ③  ③  1` → equal peaks at `k = 1, 2`
- `n = 4`: `1  4  ⑥  4  1` → peak at `k = 2`
So `k = ⌊n/2⌋` and `k = ⌈n/2⌉` always maximize `C(n, k)`.
trap: Writing only `n/2` is imprecise for odd `n` — always use floor and ceiling!
```

### Q12 · 2-CK & 3-CK Inclusion-Exclusion Final Boss

```quiz
q: In R(a, b, c, d, e), compare #SKs for CKs = {a, bc} versus CKs = {ab, bc, cd}. What is the pair (#SK₁, #SK₂)?
a | (24, 14) | 24 forgets −|SK(abc)| = −4; 14 forgets +|SK(abcd)| = +2!
*b | (20, 16) | Correct! {a, bc} → 16 + 8 − 4 = 20; {ab, bc, cd} → 24 − (4 + 2 + 4) + 2 = 16.
c | (20, 18) | Check |ab ∪ cd| = |abcd| = 4 → 2⁵⁻⁴ = 2¹, NOT 2²!
d | (16, 16) | For {a, bc}, |SK(a)| = 2⁴ = 16 alone, before adding |SK(bc)| = 8 and subtracting 4.
explain: **Case 1 (`{a, bc}`, `n = 5`):** `|SK(a)| + |SK(bc)| − |SK(a ∪ bc)| = 2⁴ + 2³ − 2² = 16 + 8 − 4 = 20`.
**Case 2 (`{ab, bc, cd}`, `n = 5`):**
- `+Singles`: `|SK(ab)| + |SK(bc)| + |SK(cd)| = 2³ + 2³ + 2³ = 24`
- `−Pairs`: `−|SK(abc)| − |SK(abcd)| − |SK(bcd)| = −2² − 2¹ − 2² = −4 − 2 − 4 = −10`
- `+Triple`: `+|SK(abcd)| = +2¹ = +2`
- Total: `24 − 10 + 2 = 16` (`−2` and `+2` cancel directly!). Sanity check: 8 of 16 subsets of `{a,b,c,d}` hit a CK, times `2` for optional `e` = `16`.
trap: Pairwise union sizes aren't uniform (`|ab ∪ cd| = 4`, not `3`), and never confuse superset count `|SK(α)|` with attribute count `|α|`!
```

```summary
Practice complete! Switch to the Short Note for last-minute revision of Lecture 2E.
```
