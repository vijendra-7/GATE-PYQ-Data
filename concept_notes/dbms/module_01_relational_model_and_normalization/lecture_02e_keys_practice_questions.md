## 1. Key Constraints & Formal Definition

Keys are a property of the **[[Relation]] schema** (not a single table snapshot) and constrain every valid instance.

- **[[Superkey]] rule:** `K ⊆ R` is a superkey iff `∀ t₁, t₂ ∈ r : t₁[K] = t₂[K] ⇒ t₁[R] = t₂[R]` *(note: tuples belong to the **instance `r`**, not the schema `R`)*.
- **Minimal superkey:** A [[Candidate Key]] is a superkey for which **no proper subset** is a superkey.
- **Schema notation:** List and underline [[Primary Key]] [[Attribute|attributes]] first — e.g., `Account_schema = (acct_id, branch_name, balance)`, `Customer_schema = (cust_id, cust_name, address)`. Other CKs are not underlined.
- **Composite PK rule:** No tuple may have `NULL` in *any* PK attribute, and no two tuples may match on *all* PK attributes (individual components *may* repeat).
- **Superset property:** Adding attributes to any superkey always yields another superkey.

```quiz
q: In account(acct_id, branch_name, balance) where {acct_id} is the only candidate key, which statement is TRUE?
a | {branch_name} is a superkey | Each branch can have multiple accounts, so branch_name alone cannot identify a tuple.
*b | {acct_id, balance} is a superkey, but NOT a candidate key | Correct! {acct_id, balance} is a superset of CK {acct_id}, so it is a superkey — just not minimal.
c | {acct_id, balance} is neither a superkey nor a candidate key | Any superset of a superkey is guaranteed to be a superkey.
explain: Because `{acct_id}` uniquely identifies every row, adding `balance` keeps every tuple unique on `{acct_id, balance}` — so it IS a superkey. However, its proper subset `{acct_id}` is already a superkey, so `{acct_id, balance}` fails minimality and is NOT a candidate key.
trap: Don't confuse *superkey* (unique) with *candidate key* (unique AND minimal).
```

```summary
Every CK is a minimal SK; adding any extra attribute creates a non-minimal SK.
```

## 2. Valid Sets of All Candidate Keys

Before counting superkeys or CKs, verify that the given set of candidate keys is mathematically possible.

```aside
label: Antichain rule.
tone: warn
In any valid set of ALL candidate keys: (1) it can **never be empty** (`{ }`), (2) **no CK can be a proper subset of another CK**, and (3) unused attributes (like `f` below) are **completely allowed**!
```

| Set for `R(a,b,c,d,e,f)` | Valid? | Reason |
| :--- | :---: | :--- |
| `{a, bc}` | **Yes** | Disjoint — neither contains the other |
| `{ }` | **No** | At least 1 CK always exists |
| `{abcde}` | **Yes** | Single composite CK |
| `{a, b, c, d, e}` | **Yes** | Like Passport, Aadhaar, PAN… |
| `{a, ab, bc}` | **No** | **`a ⊂ ab`** — `ab` is NOT minimal! |
| `{ab, bc}` | **Yes** | Overlap allowed if no containment |

```quiz
q: Which of the following is NOT a possible set of all candidate keys for R(a, b, c, d, e, f)?
a | {ab, bc} | Valid! Overlapping keys like ab and bc are allowed as long as neither is a subset of the other.
b | {a, b, c, d, e} | Valid! Every attribute can be its own CK (e.g., Aadhaar, PAN, Passport).
*c | {a, ab, bc} | Correct! Since a is already a CK, ab is a strict superset and cannot be minimal!
explain: A valid family of candidate keys must be a non-empty antichain: no CK may be a subset of another CK. In `{a, ab, bc}`, `a ⊂ ab`, which violates minimality. (Note: `{ }` is also invalid, and unused attribute `f` causes no issue.)
trap: Overlapping keys (`{ab, bc}`) are **valid**; nested keys (`{a, ab}`) and the empty set (`{ }`) are **invalid**.
```

```summary
Overlapping CKs like {ab, bc} are valid; nested CKs like {a, ab} and { } are impossible.
```

## 3. Maximum #Superkeys & #Candidate Keys

For a relation `R(a₁, a₂, …, aₙ)` with `n` attributes:

- **Max #Superkeys:** **`2ⁿ − 1`** *(make every single attribute `aᵢ` a CK; `−1` removes only the empty set `ϕ`)*
- **Max #Candidate Keys:** **`C(n, ⌊n/2⌋) = C(n, ⌈n/2⌉)`** *(all subsets of middle size — peaks in Pascal's triangle)*

| `n` (#attrs) | Max #SK (`2ⁿ − 1`) | Max #CK (`C(n, ⌊n/2⌋)`) |
| :---: | :---: | :---: |
| `3` | `7` | `C(3,1) = C(3,2) = 3` |
| `4` | `15` | `C(4,2) = 6` |
| `5` | `31` | `C(5,2) = C(5,3) = 10` |
| `6` | `63` | `C(6,3) = 20` |

### Pascal's Triangle Peak Rule

| Row `n` | Binomial Coefficients `C(n, k)` | Peak `k` |
| :---: | :--- | :---: |
| `2` | `1  ·  ②  ·  1` | `k = 1` |
| `3` | `1  ·  ③  ·  ③  ·  1` | `k = 1, 2` |
| `4` | `1  ·  4  ·  ⑥  ·  4  ·  1` | `k = 2` |

```quiz
q: In R(a, b, c, d, e), if abcde is known to be a candidate key, what is (max #CKs, max #SKs)?
*a | (1, 1) | Correct! No proper subset can be an SK or CK, so only {abcde} exists.
b | (10, 31) | If any smaller subset were a CK, abcde wouldn't be minimal!
c | (1, 31) | Only 1 subset contains all 5 attributes: {abcde} itself.
explain: If `{abcde}` is a CK, minimality guarantees **no proper subset** can be a superkey (or CK). Since `R` has no larger subset, `{abcde}` is the *only* CK and the *only* SK — so the count is strictly `(1, 1)`.
trap: Don't reflexively jump to `10` or `31` without reading the constraint that `{abcde}` is already a CK!
```

```summary
Middle binomial coefficient maximizes CKs (⌊n/2⌋ or ⌈n/2⌉); single-attr CKs maximize SKs (2ⁿ − 1).
```

## 4. Counting Superkeys via [[Inclusion-Exclusion Principle|Inclusion-Exclusion]]

Given `n` attributes and a CK `X` of size `k`, fixing the `k` attributes of `X` leaves `n − k` optional attributes (include/exclude) — so `X` alone generates **`2ⁿ⁻ᵏ`** superkeys.

```figure
id: venn_sk_count
caption: Figure 1 — Inclusion-Exclusion removes the overlap SK(a ∪ bc) = SK(abc) so superkeys containing both a and bc aren't double-counted.
```

```aside
label: 2-CK formula & notation warning.
For CKs `X, Y`: `#SK = |SK(X)| + |SK(Y)| − |SK(X ∪ Y)|`. Always write `|SK(α)|` rather than `|α|` for the superset count, because `|α|` normally means the *number of attributes* in `α`!
```

```quiz
q: In R(a, b, c, d, e), if the candidate keys are {a, bc}, how many superkeys exist?
a | 24 | 24 = 16 + 8 forgets to subtract the 4 superkeys containing both a and bc (abc, abcd, abce, abcde).
*b | 20 | Correct! 2⁴ + 2³ − 2² = 16 + 8 − 4 = 20 superkeys.
c | 16 | 16 counts only |SK(a)| (or confuses this with the 3-CK problem {ab, bc, cd} = 16).
explain: Using Inclusion-Exclusion with `n = 5`: `|SK(a)| = 2^(5−1) = 16`, `|SK(bc)| = 2^(5−2) = 8`, overlap `|SK(a ∪ bc)| = |SK(abc)| = 2^(5−3) = 4`. Total = `16 + 8 − 4 = 20`.
trap: The intersection of two superkey sets uses the **union** of their CKs in the exponent (`|X ∪ Y|`), never `|X| + |Y|` when keys overlap!
```

```summary
Overlap of SK(X) and SK(Y) is 2^(n − |X ∪ Y|) — always put the union size in the exponent!
```

## 5. Three-CK Inclusion-Exclusion

Worked example for `R(a, b, c, d, e)` (`n = 5`) with candidate keys **`{ab, bc, cd}`**.

| Term | Union | Count (`2⁵⁻|U|`) |
| :--- | :--- | ---: |
| `+ Singles` | `ab, bc, cd` | `2³ + 2³ + 2³ = 24` |
| `− ab ∩ bc` | `abc` (size `3`) | `− 2² = −4` |
| `− ab ∩ cd` | `abcd` (size `4`) | `− 2¹ = −2` |
| `− bc ∩ cd` | `bcd` (size `3`) | `− 2² = −4` |
| `+ Triple` | `abcd` (size `4`) | `+ 2¹ = +2` |

**Cancellation shortcut:** Notice `−|SK(abcd)|` (`−2`) and `+|SK(abcd)|` (`+2`) cancel directly, leaving `24 − 4 − 4 = 16`!

```aside
label: Quick sanity check.
Attribute `e` is never in any CK! Among the 16 subsets of `{a,b,c,d}`, 8 contain at least one of `ab, bc, cd` (`ab, bc, cd, abc, abd, acd, bcd, abcd`); with `e` optional that's `8 × 2 = 16`!
```

```quiz
q: In R(a, b, c, d, e) with CKs {ab, bc, cd}, what is the total number of superkeys?
a | 14 | 24 − 10 = 14 forgets to add back the triple intersection +|SK(abcd)| = +2!
*b | 16 | Correct! 24 − (4 + 2 + 4) + 2 = 16 superkeys.
c | 18 | Watch the non-uniform union size: |ab ∪ cd| = |abcd| = 4 gives 2¹ = 2, not 2² = 4.
explain: `+Singles = 8 + 8 + 8 = 24`. `−Pairs = −|SK(abc)| − |SK(abcd)| − |SK(bcd)| = −4 − 2 − 4 = −10`. `+Triple = +|SK(abcd)| = +2`. Notice `−2` and `+2` cancel cleanly: `24 − 8 = 16`!
trap: Pairwise union sizes aren't always equal! `|ab ∪ bc| = 3`, but `|ab ∪ cd| = 4`.
```

```summary
End of Lecture 2E. Complete all 12 problems in the Practice deck, then open the Short Note.
```
