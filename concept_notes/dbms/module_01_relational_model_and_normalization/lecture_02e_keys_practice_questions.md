## 1. Key Constraints & Formal Definition

Keys are a property of the **[[Relation]] schema** (not a single table snapshot) and constrain every valid instance.

- **[[Superkey]] rule:** `K ⊆ R` is a superkey iff `∀ t₁, t₂ ∈ R : t₁[K] = t₂[K] ⇒ t₁[R] = t₂[R]`.
- **Schema notation:** underline [[Primary Key]] [[Attribute|attributes]] first — e.g., `Account(acct_id, branch_name, balance)`, `Customer(cust_id, cust_name, address)`.
- **Primary Key (PK):** one chosen [[Candidate Key]] — must be **non-null** and **unique**. Other CKs are not shown in underline notation.
- **Superset property:** adding attributes to any superkey always produces another superkey.

```quiz
q: In account(acct_id, branch_name, balance) where {acct_id} is the only candidate key, which statement is TRUE?
a | {branch_name} is a superkey | Each branch can have multiple accounts, so branch_name alone cannot identify a tuple.
*b | {acct_id, balance} is a superkey, but NOT a candidate key | Correct! {acct_id, balance} is a superset of the CK {acct_id}, so it is a superkey — just not minimal (not a CK).
c | {acct_id, balance} is neither a superkey nor a candidate key | Any superset of a superkey is guaranteed to be a superkey.
```

```summary
Every CK is a minimal SK; adding any extra attribute creates a non-minimal SK.
```

## 2. Valid Sets of All Candidate Keys

Before counting superkeys or CKs, make sure the given set of candidate keys is mathematically possible.

```aside
label: Antichain rule.
tone: warn
In any valid set of ALL candidate keys: (1) it can never be empty, and (2) no CK can be a proper subset of another CK (otherwise the larger one isn't minimal!).
```

| Set for `R(a,b,c,d,e,f)` | Valid? | Reason |
| :--- | :--- | :--- |
| `{a, bc}` | **Yes** | Disjoint — neither contains the other |
| `{ }` | **No** | At least 1 CK always exists |
| `{abcde}` | **Yes** | Single composite CK |
| `{a, b, c, d, e}` | **Yes** | Like passport, Aadhaar, PAN… |
| `{a, ab, bc}` | **No** | **`a ⊂ ab`** — `ab` is NOT minimal! |
| `{ab, bc}` | **Yes** | Overlap allowed if no containment |

```quiz
q: Which of the following is NOT a possible set of all candidate keys for R(a, b, c, d, e, f)?
a | {ab, bc} | Valid! Overlapping keys like ab and bc are completely allowed as long as neither is a subset of the other.
b | {a, b, c, d, e} | Valid! Every attribute can be its own CK (e.g., Aadhaar, PAN, Passport).
*c | {a, ab, bc} | Correct! Since a is already a CK, ab is a strict superset and cannot be minimal — so {a, ab, bc} is impossible!
```

```summary
Overlapping CKs like {ab, bc} are totally valid; nested CKs like {a, ab} are impossible.
```

## 3. Maximum #Superkeys & #Candidate Keys

For a relation `R(a₁, a₂, …, aₙ)` with `n` attributes:

- **Max #Superkeys:** **`2ⁿ − 1`** *(make every single attribute `aᵢ` a CK!)*
- **Max #Candidate Keys:** **`C(n, ⌊n/2⌋) = C(n, ⌈n/2⌉)`** *(all subsets of middle size)*

| `n` (#attrs) | Max #SK (`2ⁿ − 1`) | Max #CK (`C(n, ⌊n/2⌋)`) |
| :--- | :--- | :--- |
| `3` | `7` | `C(3,1) = C(3,2) = 3` |
| `4` | `15` | `C(4,2) = 6` |
| `5` | `31` | `C(5,2) = C(5,3) = 10` |
| `6` | `63` | `C(6,3) = 20` |

```quiz
q: In R(a, b, c, d, e), if abcde is known to be a candidate key, what is (max #CKs, max #SKs)?
*a | (1, 1) | Correct! If all 5 attributes form a CK, no proper subset can be an SK or CK — so only 1 CK and 1 SK exist.
b | (10, 31) | If any smaller subset were a CK, abcde wouldn't be minimal!
c | (1, 31) | Only 1 subset contains all 5 attributes: {abcde} itself.
```

```quiz
q: What is the maximum number of candidate keys possible simultaneously in R(a, b, c, d, e)?
a | 5 | 5 is only when all CKs have size 1 (or size 4). Middle size 2 or 3 gives more!
*b | 10 | Correct! C(5, 2) = C(5, 3) = 10 — achieved by taking all 2-attribute (or all 3-attribute) subsets.
c | 31 | 31 is the max number of SUPERKEYS (2⁵ − 1), not candidate keys.
```

```summary
Middle binomial coefficient maximizes CKs (⌊n/2⌋ or ⌈n/2⌉); single-attr CKs maximize SKs (2ⁿ − 1).
```

## 4. Counting Superkeys via Inclusion-Exclusion

Given `n` attributes and a CK `X` of size `k`, every remaining attribute is optional — so `X` alone generates **`2ⁿ⁻ᵏ`** superkeys.

```figure
id: venn_sk_count
caption: Figure 1 — Inclusion-Exclusion removes the overlap SK(a ∪ bc) = SK(abc) so superkeys containing both a and bc aren't double-counted.
```

```aside
label: 2-CK formula.
For CKs X, Y: #SK = |SK(X)| + |SK(Y)| − |SK(X ∪ Y)|. Note that the intersection of their superkey sets is the set of supersets of their union X ∪ Y!
```

```quiz
q: In R(a, b, c, d, e), if the candidate keys are {a, bc}, how many superkeys exist?
a | 24 | 24 = 16 + 8 forgets to subtract the 4 superkeys containing both a and bc (abc, abcd, abce, abcde).
*b | 20 | Correct! 2⁴ + 2³ − 2² = 16 + 8 − 4 = 20 superkeys.
c | 16 | Check exponents: |a| = 1 ⇒ 2^(5−1) = 16; |bc| = 2 ⇒ 2^(5−2) = 8; |abc| = 3 ⇒ 2^(5−3) = 4.
```

```summary
Overlap of SK(X) and SK(Y) is 2^(n − |X ∪ Y|) — always take the union size in the exponent!
```

## 5. Three-CK Inclusion-Exclusion

Worked example for `R(a, b, c, d, e)` (`n = 5`) with candidate keys **`{ab, bc, cd}`**.

| Term | Union | Count (`2⁵⁻|U|`) |
| :--- | :--- | :--- |
| `+ Singles` | `ab, bc, cd` | `2³ + 2³ + 2³ = 24` |
| `− ab ∩ bc` | `abc` (size `3`) | `− 2² = −4` |
| `− ab ∩ cd` | `abcd` (size `4`) | `− 2¹ = −2` |
| `− bc ∩ cd` | `bcd` (size `3`) | `− 2² = −4` |
| `+ Triple` | `abcd` (size `4`) | `+ 2¹ = +2` |

```aside
label: Quick sanity check.
Notice e is never in any CK! Among the 16 subsets of {a,b,c,d}, 8 contain at least one of ab, bc, cd; with e optional that's 8 × 2 = 16!
```

```quiz
q: In R(a, b, c, d, e) with CKs {ab, bc, cd}, what is the total number of superkeys?
a | 14 | 24 − 10 = 14 forgets to add back the triple intersection +|abcd| = +2!
*b | 16 | Correct! 24 − (4 + 2 + 4) + 2 = 16 superkeys.
c | 18 | Don't forget |ab ∪ cd| = |abcd| = 4 gives 2¹ = 2, not 2² = 4.
```

```summary
For 3 CKs: +Singles − Pairs + Triple. Watch out for non-uniform union sizes like |ab ∪ cd| = 4!
```

## 6. Combinatorics Drill & Wrap-Up

Test the remaining lecture questions from Pascal's triangle & max-CK formulas.

```quiz
q: For fixed n, which value(s) of k maximize the binomial coefficient C(n, k)?
a | k = 1 and k = n − 1 | k = 1 gives only n, which is much smaller than the middle of Pascal's triangle.
*b | k = ⌊n/2⌋ and k = ⌈n/2⌉ | Correct! C(n, k) peaks at the center: k = ⌊n/2⌋ and k = ⌈n/2⌉ (both equal for even n).
c | k = n | C(n, n) = 1 is the minimum value.
```

```quiz
q: In R(a, b, c, d, e, f), what is the maximum number of candidate keys possible simultaneously?
a | 15 | 15 is C(6, 2) — try size k = 3!
*b | 20 | Correct! C(6, 3) = (6 × 5 × 4) / 6 = 20 candidate keys.
c | 63 | 63 is the max number of SUPERKEYS (2⁶ − 1).
```

```summary
End of Lecture 2E. Switch to the Short Note for rapid formula recall.
```
