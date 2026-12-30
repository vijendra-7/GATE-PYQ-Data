## 1. Superkey vs. Candidate Key (Plain-English First)

Think of unlocking a college record:
- A **[[Superkey]]** is *any* combination of columns that uniquely identifies a row — even if it carries extra baggage (like **`{RollNo, Name}`**, since `RollNo` alone was already enough!).
- A **[[Candidate Key]]** is a **trimmed, minimal** superkey — drop *any* single column and it stops being unique (like **`{RollNo}`**).
- A **[[Primary Key]]** is simply the one Candidate Key the database designer picks as the main ID.

```figure
id: dbms_5c_ck_vs_sk
caption: Every Candidate Key is a Superkey, and Primary Key is one chosen Candidate Key.
```

**With [[Attribute Closure]] (`X⁺`), checking keys becomes a mechanical 2-line test:**
- **Superkey:** `X⁺ = R` *(unlocks the whole table)*.
- **Candidate Key:** `X⁺ = R`, AND dropping **any one attribute** gives closure `≠ R` *(minimal!)*.

**Worked mini-example · `R(A, B, C, D)` with `F = {A → B, B → C}`:**
- Try **`A`**: `A⁺ = {A, B, C}` *(misses `D`!)* → **NOT** a superkey.
- Try **`ABD`**: `(ABD)⁺ = {A, B, C, D} = R` → **Superkey ✓**, *NOT* a CK because dropping `B` leaves `AD⁺ = R`!
- Try **`AD`**: `(AD)⁺ = {A, B, C, D} = R`, while `A⁺ ≠ R` and `D⁺ = {D} ≠ R` → **Candidate Key ✓**!

```summary
In GATE and Ullman, bare "Key" always means Candidate Key (never Superkey).
```

## 2. Discovering New CKs by Following Arrows Backwards

Suppose you already know **`X` is a superkey**. If some smaller/different set `Y` can unlock `X` (`Y → X`), then `Y` unlocks `X`, which unlocks the entire table `R` — so **`Y` is immediately a superkey too!**

```formula
X is SK  ∧  Y → X   ⇒   Y is SK   (and CK if minimal)
```

**Worked walkthrough · `R(A, B, C, G, H, I)` with `A→BCG, BC→GH, B→G, G→A, C→I`:**
1. **`A⁺`:** `A → BCG`, `C → I`, `BC → GH` ⇒ **`{A, B, C, G, H, I} = R`** → CK **`{A}`**!
2. **`G → A`:** Since `A` is a SK, **`{G}`** is instantly a CK!
3. **`B → G`:** Since `G` is a SK, **`{B}`** is instantly a CK!
4. **Can `{C, H, I}` form a key?** `(CHI)⁺ = {C, H, I} ≠ R` — stuck! So NO other CKs exist!

```summary
All 3 Candidate Keys of R(A,B,C,G,H,I) are {A}, {B}, and {G}. No subset of {C,H,I} can ever unlock R!
```

## 3. Counting Superkeys Without Double-Counting

Every superkey contains **at least one** Candidate Key.
- If there is **only 1 CK** of size `k` inside an `n`-attribute table, you have `n − k` remaining columns — each can either be *included* or *excluded* → **`2^(n−k)` superkeys**.
- When there are **multiple overlapping CKs**, simply adding their counts **double-counts** sets that contain *both* CKs! Use the **[[Inclusion-Exclusion Principle]]** instead.

```figure
id: dbms_5c_inc_excl
caption: Three-circle Venn diagram — add singles, subtract pairs, add back the triple intersection!
```

**Worked walkthrough · `R(A, B, C, G, H, I)` (`n = 6`, CKs = `{A}, {B}, {G}`):**
- **Add singles (`|X| = 1`):** `2⁵ + 2⁵ + 2⁵ = 32 + 32 + 32 = +96`
- **Subtract pairs (`|X| = 2`):** `n(AB) + n(AG) + n(BG) = 2⁴ + 2⁴ + 2⁴ = −48`
- **Add back triple (`|X| = 3`):** `n(ABG) = 2³ = +8`
- **Total superkeys:** `96 − 48 + 8 =` **`56`**!

**Fast sanity check (complement trick):** Total subsets = `2⁶ = 64`. Subsets containing *none* of `{A, B, G}` (subsets of `{C, H, I}`) = `2³ = 8`. Superkeys = `64 − 8 =` **`56`**!

```summary
Whenever all CKs are singletons, the complement trick 2ⁿ − 2^(n − #CKs) gives the exact answer in 2 seconds!
```

## 4. Essential Attributes & Level-by-Level Pruning

Before testing subsets randomly, ask: ***"Which attributes NEVER appear on the RHS of any FD?"***
Those are **[[Essential Attribute]]s** — nothing else can unlock them, so **every Candidate Key MUST contain them all!**

```figure
id: dbms_5c_ck_workflow
caption: Level-by-level CK discovery — start with Essential attributes, grow by 1, prune supersets and non-SK closures!
```

**Pruning shortcut:** If some set `X` is *not* a superkey, then **no** subset drawn strictly from `X⁺` can ever be a superkey — skip all of them at once!

**Watch it work on `R(A, B, C, D, E)` (`A→B, BC→E, ED→A`):**
1. RHS attributes = `{A, B, E}` → **Essential = `{C, D}`**.
2. Test `(CD)⁺ = {C, D}` (not `R` — need 1 more attribute from `{A, B, E}`):
   - **`ACD`:** `A→B`, `BC→E` ⇒ `R` → **CK ✓**
   - **`BCD`:** `BC→E`, `ED→A` ⇒ `R` → **CK ✓**
   - **`CDE`:** `ED→A`, `A→B` ⇒ `R` → **CK ✓**
3. Result: **`{ACD, BCD, CDE}`** (3 CKs)!

**Watch zero-essential case `R(A..F)` (`A→BC, E→ABC, F→CD, CD→BEF`):**
1. Every letter appears on some RHS → Essential = `∅`.
2. Size 1: **`F⁺ = R`** (**CK `{F}`!**); `E⁺ = {ABCE}` (prune all subsets of `{ABCE}`!).
3. Size 2 (without `F`, skipping `{ABCE}` subsets): must include `D` → **`CD, AD, ED`** all close to `R` (**3 more CKs!**); `(BD)⁺ = {BD}`.
4. Total: **`{F, AD, CD, ED}`** (4 CKs)!

```summary
Essential attributes eliminate wrong MCQ options in 2 seconds before you compute a single closure!
```

## 5. Solving Your First GATE Candidate Key Question

**Fast 3-step GATE recipe:** (1) Collect Essential attributes (missing from all RHS), (2) eliminate options missing any essential attribute, (3) verify closure **and minimality** on what remains!

```quiz
q: GATE CSE 2014 Set 1 Q21 — R(E..N) with {E,F}→{G}, {F}→{I,J}, {E,H}→{K,L}, {K}→{M}, {L}→{N}. Key for R?
a | {E, F} | Misses essential attribute H.
*b | {E, F, H} | Correct! Essential = {E, F, H} and (EFH)⁺ = R!
c | {E, F, H, K, L} | Superkey only — NOT minimal since K and L are determined by EH!
d | {E} | Misses essential attributes F and H.
explain:
- Step 1: Collect all RHS letters: {G, I, J, K, L, M, N}. Missing from every RHS: E, F, H ⇒ every CK MUST contain {E, F, H} (eliminates A & D immediately!).
- Step 2: Compute (EFH)⁺: EF→G, F→IJ, EH→KL, K→M, L→N ⇒ {E,F,G,H,I,J,K,L,M,N} = R!
- Step 3: Since {E, F, H} are all essential (none removable), {E, F, H} is the UNIQUE Candidate Key. Option C adds redundant K, L — it's a superkey, NOT a key!
```

```summary
Finished Learn mode for DBMS 5C! Tap Practice → for ALL 14 drills & GATE PYQs with full step-by-step explanations!
```
