## 1. Intuition First: Reading Real Tables for Keys

Before touching a single combinatorics formula, ground yourself in two concrete tables so *superkey*, *candidate key*, and *primary key* never blur together.

### Worked Table A — `account(acct_id, branch_name, balance)`

| `acct_id` | `branch_name` | `balance` |
| :--- | :--- | ---: |
| `A-301` | `New York` | `350` |
| `A-307` | `Seattle` | `275` |
| `A-318` | `Los Angeles` | `550` |
| `A-319` | `New York` | `80` |
| `A-322` | `Los Angeles` | `275` |

- **Is `{branch_name}` a superkey?** **No** — `New York` repeats (`A-301`, `A-319`) and `Los Angeles` repeats (`A-318`, `A-322`).
- **Is `{balance}` a superkey?** **No** — `275` repeats (`A-307`, `A-322`).
- **Is `{acct_id, balance}` a superkey?** **Yes!** Every row has a unique pair — *adding attributes to any superkey always creates another superkey*.
- **Is `{acct_id, balance}` a candidate key?** **No!** Because its proper subset `{acct_id}` is already a superkey.

### Worked Table B — `customer(cust_id, cust_name, address)`

| `cust_id` | `cust_name` | `address` |
| :--- | :--- | :--- |
| `23-652` | `Joe Smith` | `123 Evergreen Way` |
| `15-202` | `Ellen Jones` | `35 Market St. #214` |
| `23-521` | `Dave Johnson` | `621 Washington Rd.` |
| `× 15-202` | `Albert Stevens` | `92 Terrace Lane` |

Two candidate keys can exist together (`{cust_id}` and composite `{cust_name, address}`). Picking **`{cust_id}`** as PK immediately rejects the 4th row `15-202` because PK values must stay unique.

### Formal Rules & Notation

- **Minimal superkey:** A superkey for which **no proper subset** is a superkey.
- **Formal superkey definition:** `K ⊆ R` is a superkey iff for every valid instance `r(R)`: `∀ t₁, t₂ ∈ r : t₁[K] = t₂[K] ⇒ t₁[R] = t₂[R]`. *(Watch out: tuples live in the **instance `r`**, not the schema `R`!)*
- **Composite PK rule:** *No* single attribute of the PK may be `NULL`, and *no* two tuples may agree on *all* PK attributes — individual components *may* repeat across rows.
- **Schema convention:** Underline PK attributes and list them first: `Account_schema = (acct_id, branch_name, balance)`. Keys are a property of the **relation schema**, not one snapshot.

```summary
Superkey = unique. Candidate Key = unique + no proper subset is a superkey. Primary Key = one chosen NOT-NULL CK.
```

## 2. Valid Sets of All Candidate Keys (Antichain Intuition)

Suppose someone hands you a candidate-key set for **`R(a, b, c, d, e, f)`** and asks: *"Is this even possible?"* Check just **two rules**:

1. **Non-empty:** At least 1 CK must always exist — so **`{ }`** is **impossible**.
2. **No containment (Antichain):** **No CK may be a proper subset of another CK** — otherwise the larger one violates minimality!

What about **unused attributes** like `f` (never appearing in any CK)? **Completely valid!** Non-prime attributes exist in almost every real table. What about **every attribute being its own CK**? Think of a government table:

| `Passport_no ✓` | `Aadhaar_no ✓` | `PAN_no ✓` |
| :---: | :---: | :---: |
| Unique | Unique | Unique |

Each column independently identifies a person — so `{a, b, c, d, e}` is 100% realistic!

| Candidate-Key Set for `R(a,b,c,d,e,f)` | Valid? | Why |
| :--- | :---: | :--- |
| `{a, bc}` | **✓ Yes** | Disjoint (`f` unused — totally fine) |
| `{ }` | **✗ No** | Empty set violates guaranteed CK existence |
| `{abcde}` | **✓ Yes** | Single composite CK |
| `{a, b, c, d, e}` | **✓ Yes** | Like Passport, Aadhaar, PAN… |
| `{a, ab, bc}` | **✗ No** | **`a ⊂ ab`** — `ab` is NOT minimal! |
| `{ab, bc}` | **✓ Yes** | Overlapping attributes are fine without containment |

```quiz
q: In R(a, b, c, d, e, f), why is {ab, bc} valid while {a, ab, bc} is invalid?
a | Overlapping attributes are only allowed when no attribute is unused | Unused attribute f doesn't affect validity at all.
*b | {ab, bc} has no subset containment, whereas in {a, ab, bc} we have a ⊂ ab | Correct! Overlap is allowed; proper-subset containment breaks minimality.
c | Candidate keys must all have the same size | {a, bc} is completely valid even though sizes 1 and 2 differ!
explain: Overlap (`b` appearing in both `ab` and `bc`) does NOT violate minimality because neither `ab ⊆ bc` nor `bc ⊆ ab`. In contrast, `{a, ab, bc}` contains `a ⊂ ab`, making `ab` non-minimal — impossible for a set of *all* candidate keys.
trap: Students often wrongly reject `{ab, bc}` (thinking keys must be disjoint) or reject `{a, bc}` (thinking `f` must appear somewhere).
```

```summary
Valid CK family = non-empty + no key contains another. Overlap & unused attributes are totally legal!
```

## 3. Max #Superkeys & Max #Candidate Keys (Derived Step-by-Step)

### Part A — How to Maximize **#Superkeys** (`2ⁿ − 1`)

To make as many subsets as possible superkeys, make **every single attribute `a₁, a₂, …, aₙ` a Candidate Key**!
- There are **`2ⁿ`** total subsets of `n` attributes.
- Every **non-empty** subset contains at least one `aᵢ`, so it becomes a superkey!
- Only the **empty set `ϕ`** is excluded → **`max #SK = 2ⁿ − 1`**.

For `R(a, b, c, d, e)` (`n = 5`): `2⁵ − 1 = 31` superkeys. *(Careful not to confuse `2⁵` with `C(5,2)` — always raise `2` to the power `n`!)*

### Part B — How to Maximize **#Candidate Keys Simultaneously**

Why can't we just mix sizes? Because picking a small key (like `a`) *kills* every larger subset containing `a`! Let's test **uniform-size families** by hand:

- **`R(a, b, c)` (`n = 3`):** Size 1 `{a, b, c}` gives **`3`**, and size 2 `{ab, bc, ca}` also gives **`3`**. *(Both middle sizes tie!)*
- **`R(a, b, c, d)` (`n = 4`):**
  - Size 1: `{a, b, c, d}` → `4`
  - **Size 2: `{ab, ac, ad, bc, bd, cd}` → `6` ✓ (Winner!)**
  - Size 3: `{abc, acd, abd, bcd}` → `4`
  - Size 4: `{abcd}` → `1`
- **`R(a, b, c, d, e, f)` (`n = 6`):** Pick all size-3 subsets `{abc, acd, aef, bcd, …}` → **`C(6, 3) = (6 × 5 × 4) / 3! = 20`**.

### Pascal's Triangle — Why `⌊n/2⌋` and `⌈n/2⌉` Always Win

| `n` | Row of Pascal's Triangle (`C(n, 0) … C(n, n)`) | Max occurs at `k` |
| :---: | :--- | :---: |
| `2` | `1   ②   1` | `k = 1` |
| `3` | `1   ③   ③   1` | `k = 1, 2` *(tie!)* |
| `4` | `1   4   ⑥   4   1` | `k = 2` |

In general, for `R(a₁, …, aₙ)`: **`max #CKs = C(n, ⌊n/2⌋) = C(n, ⌈n/2⌉)`** (equal for both even and odd `n`!).

```quiz
q: In R(a, b, c, d), how many candidate keys can exist simultaneously at maximum, and using what key size?
a | 4 keys of size 1 | Size 1 only gives 4 — try the middle of Pascal's triangle!
*b | 6 keys of size 2 ({ab, ac, ad, bc, bd, cd}) | Correct! C(4, 2) = 6 is the peak of row n = 4.
c | 15 keys | 15 = 2⁴ − 1 is the max number of SUPERKEYS, not candidate keys.
explain: Enumerating all uniform-size families for `n = 4`: size 1 → `4`, size 2 → `6`, size 3 → `4`, size 4 → `1`. By symmetry of Pascal's triangle (`1, 4, ⑥, 4, 1`), `k = 2` attains the unique maximum of `6` simultaneous CKs.
trap: `n/2` works cleanly only when `n` is even — always remember `⌊n/2⌋` and `⌈n/2⌉` for odd `n` (where *two* uniform sizes tie!).
```

```summary
Max #SK = 2ⁿ − 1 (minus ϕ). Max #CK = C(n, ⌊n/2⌋) = C(n, ⌈n/2⌉) (middle peak of Pascal's triangle).
```

## 4. Counting Superkeys with [[Inclusion-Exclusion Principle|Inclusion-Exclusion]]

### Why One CK `X` of Size `k` Gives `2ⁿ⁻ᵏ` Superkeys

To build a superkey containing `X`, all **`k`** attributes of `X` are **locked in** (`1` choice each). The remaining **`n − k`** attributes are **optional** (`2` choices each: *take* or *leave*). So:

**`|SK(X)| = 2ⁿ⁻ᵏ`**

```aside
label: Notation trap to avoid.
If we label CKs `α = ab`, `β = bc`, `γ = cd`, be careful: **`|α|`** normally means the *number of attributes* in `α` (`2`), NOT the number of supersets of `α`! Always write **`|SK(α)|`** for superkey counts so you never confuse `|U|` with `|SK(U)|`.
```

### Worked Example 1 — 2 Candidate Keys: `R(a, b, c, d, e)`, CKs `= {a, bc}`

```figure
id: venn_sk_count
caption: Figure 1 — Subtract the overlap SK(a ∪ bc) = SK(abc) so superkeys containing both a and bc are counted exactly once.
```

1. `|SK(a)| = 2⁵⁻¹ = 2⁴ = 16`
2. `|SK(bc)| = 2⁵⁻² = 2³ = 8`
3. Overlap = supersets of **both** `a` AND `bc` = supersets of **`a ∪ bc = abc`** (`k = 3`): `|SK(abc)| = 2⁵⁻³ = 2² = 4`
4. Total: `16 + 8 − 4 =` **`20`**

### Worked Example 2 — 3 Candidate Keys: `R(a, b, c, d, e)`, CKs `= {ab, bc, cd}`

| Step | Term | Union | Count |
| :--- | :--- | :--- | ---: |
| `+ Singles` | `SK(ab) + SK(bc) + SK(cd)` | sizes `2, 2, 2` | `8 + 8 + 8 = +24` |
| `− Pairs` | `−SK(ab∪bc) − SK(ab∪cd) − SK(bc∪cd)` | `abc (3), abcd (4), bcd (3)` | `−4 − 2 − 4 = −10` |
| `+ Triple` | `+SK(ab∪bc∪cd)` | `abcd (4)` | `+2` |
| **Total** | | | **`16`** |

- **Shortcut:** `−|SK(abcd)|` (`−2`) and `+|SK(abcd)|` (`+2`) **cancel immediately** → `24 − 4 − 4 = 16`!
- **Subset sanity check:** Attribute `e` never appears in any CK. Of the `16` subsets of `{a, b, c, d}`, exactly **8** contain at least one of `{ab, bc, cd}` (`ab, bc, cd, abc, abd, acd, bcd, abcd`). With `e` optional (`× 2`), that's **`8 × 2 = 16`**!

```summary
End of Lecture 2E (Learn). Now solve all 12 problems in the Practice deck to lock in full speed!
```
