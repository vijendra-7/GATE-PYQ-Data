## 1. Unreachable States & Uniqueness

Every [[Regular Language]] has **infinitely many DFAs**, yet a **unique [[Minimal DFA]] (mDFA)** with the fewest possible states.

- **[[Unreachable State]]:** cannot be visited from the start state `q₀` on any string. Deleting it never changes `L(M)`.
- **[[DFA]] → Language:** every DFA accepts exactly **one** regular language.
- **Language → DFA:** every regular language has infinitely many DFAs, but exactly **one mDFA** (up to state renaming).

```aside
label: Minimal DFA theorem.
Suppose D has no unreachable states. Then D is minimal if and only if every pair of distinct states is distinguishable.
```

### Two Minimization Methods

| Method | Best For |
| :--- | :--- |
| 1. Equivalent State Merging | Fast, intuitive — preferred on GATE MCQs |
| 2. Hopcroft's Partition (`Πₖ`) | Systematic table / proof problems |

```summary
Always delete unreachable states FIRST before testing equivalence or partitioning.
```

## 2. Equivalent vs Distinguishable States

Two states behave identically if no future string can tell them apart by acceptance vs rejection.

- **Equivalent (`p ≡ q`):** for **every** `w ∈ Σ*`, `δ*(p, w) ∈ F ⟺ δ*(q, w) ∈ F`.
- **Distinguishable (`p ≢ q`):** there exists **some** `w ∈ Σ*` where one lands in `F` and the other in `NF`.
- **Base rule:** A **Final** state and a **Non-Final** state are **never** equivalent (distinguished by `ε`).
- **Only `F` vs `NF` matters:** ignore state labels; only check whether outcomes agree on accept/reject.
- **Transitivity:** if `p ≡ q` and `q ≡ r`, then `p ≡ r` — merge the whole group into one state.

```aside
label: Key bound (n − 2 rule).
tone: warn
To check whether two states in an n-state DFA are equivalent, you do NOT need all infinite strings — checking strings of length ≤ n − 2 is always sufficient!
```

```summary
Find one witness string w to prove p ≢ q; check up to length n − 2 to prove p ≡ q.
```

## 3. Merging Equivalent States

Spot identical-behavior pairs visually, prove they move together, and collapse them into one state.

```figure
id: dfa_minimize_mod3
caption: Figure 1 — Language { aᵐ | m ≡ 1 mod 3 }. Checking strings of length ≤ 6 − 2 = 4 collapses opposite pairs into a unique 3-state minimal DFA.
```

### Quick Equivalence Traces (`n = 6`, check `≤ 4`)

| Input `w` | State `1` | State `4` | Match? |
| :--- | :--- | :--- | :--- |
| `ε` | `NF` (`1`) | `NF` (`4`) | Same |
| `a` | `F` (`2`) | `F` (`5`) | Same |
| `aa / aaa` | `NF / NF` | `NF / NF` | Same |
| `aaaa` | `F` (`5`) | `F` (`2`) | Same |

Similarly `2 ≡ 5` and `3 ≡ 6`, while `1 ≢ 3` on `a` — leaving **`3` states**.

```summary
Once two states reach the exact same state (or merged group) on every symbol, all future strings aw, bw automatically agree!
```

## 4. Hopcroft's Partition Refinement

Start with the coarsest split and iteratively separate states whose single-symbol transitions land in different groups.

- **01. Remove unreachable** states from `q₀`.
- **02. Initialize `Π₀`:** `(Non-Final) (Final)`.
- **03. Refine `Πₘ → Πₘ₊₁`:** inside each group, check transitions on every symbol `a ∈ Σ`. Split states that jump to **different groups** of `Πₘ`.
- **04. Stop** when `Πₘ₊₁ = Πₘ`. Each remaining group becomes one state of the mDFA.

```aside
label: Meaning of Πₖ.
In partition Πₖ, states in the same group cannot be distinguished by any string of length ≤ k; states in different groups are distinguishable by some string of length ≤ k.
```

```summary
Π₀ tests length 0 (ε), Π₁ tests length ≤ 1, Π₂ tests length ≤ 2, and so on.
```

## 5. Worked Partition Examples

See how quickly `Π₀ → Π₁ → Π₂` stabilizes on standard exam DFAs.

| Example | Partitions (until `Πₘ = Πₘ₊₁`) | mDFA |
| :--- | :--- | :--- |
| `a..e` (`F={e}`): `a→₁a; b,c,d→₁e` | `Π₀: (a,b,c,d)(e)` · `Π₁: (a)(b,c,d)(e) = Π₂` | **`3` states** |
| `q₀..q₃` (`F={q₂}`): `q₀,q₁→q₂; q₃→q₃,q₁` | `Π₀: (q₀,q₁,q₃)(q₂)` · `Π₁: (q₀,q₁)(q₃)(q₂) = Π₂` | **`3` states** |
| **Quiz 1:** `p,q,r,s` (`F={q,s}`; `0→F, 1→NF`) | `Π₀: (p,r)(q,s)` · `Π₁: (p,r)(q,s) = Π₀` | **`2` states** |

```quiz
q: In Hopcroft's algorithm, if two states stay in the same group in Π₂ but split in Π₃, what is the shortest string length that distinguishes them?
a | 2 | If length ≤ 2 distinguished them, they would already have split by Π₂.
*b | 3 | Correct! Π₂ groups all states equivalent on strings of length ≤ 2, so splitting at Π₃ means shortest witness length is 3.
c | 4 | Each step Πₖ increases the tested string length by exactly 1.
```

```summary
Partitioning never needs explicit long strings — single-symbol checks propagate distinguishability backward.
```

## 6. GATE CSE 2024 Set 1 · Q40

5-state DFA `M` with start = `1`, final = `{1}`. Verify which statements are **FALSE**.

| State | `0` | `1` |
| :--- | :--- | :--- |
| **`→ * 1`** | `2` | `4` |
| `2` | `3` | `1` |
| `3` | `1` | `2` |
| `4` | `1` | `5` |
| `5` | `4` | `1` |

- `Π₀ = (1) (2, 3, 4, 5)`
- `Π₁ = (1) (2, 5) (3, 4)` *(on `0`: `3,4 → 1` (F); `2,5 →` NF)*
- **`Π₂ = Π₁`** → minimal DFA has **`3` states**: `{1}`, `{2, 5}`, `{3, 4}`!

Statements:
- **A.** States `2` and `4` are distinguishable → **TRUE** (on `0`: `3` NF vs `1` F)
- **B.** States `3` and `4` are distinguishable → **FALSE** (`3 ≡ 4`)
- **C.** States `2` and `5` are distinguishable → **FALSE** (`2 ≡ 5`)

```quiz
q: Which option gives the correct set of FALSE statements in GATE CSE 2024 Q40?
a | A only | Statement A is TRUE — string '0' takes state 2 to 3 (NF) and state 4 to 1 (F).
*b | B and C | Correct! Both 3 ≡ 4 and 2 ≡ 5, so B and C are FALSE (minimal DFA merges into {1}, {2,5}, {3,4}).
c | B only | C is also FALSE because 2 and 5 both map to {3,4} on 0 and to 1 on 1.
```

```summary
End of Lecture 2D. Switch to the Short Note for rapid recall.
```
