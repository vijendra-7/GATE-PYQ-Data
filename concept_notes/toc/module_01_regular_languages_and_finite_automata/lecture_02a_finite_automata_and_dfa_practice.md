## Practice Deck — Lecture 2A: Finite Automata & DFA

15 validity checks, execution traces, design counts, parity/substring traps, and divisibility drills.

### Q1 · Fan Regulator Trace (`CCAACACCCA` & `CCCAAAC`)

```quiz
q: Fan regulator (states 0–3, start 0, F = {2, 3}, C = +1 mod 4, A = −1 mod 4). Classify w₁ = CCAACACCCA and w₂ = CCCAAAC.
*a | w₁ Accepted (ends at 2) · w₂ Rejected (ends at 1) | Correct! Only the final state after reading ALL symbols counts.
b | Both Accepted (both visit state 2 mid-string) | Passing through a final state mid-string does NOT trigger acceptance!
c | w₁ Rejected · w₂ Accepted | Trace w₁: 0→1→2→1→0→1→0→1→2→3→2 ∈ F!
explain:
- `w₁ = CCAACACCCA`: `0→1→2→1→0→1→0→1→2→3→2` (**Accepted**).
- `w₂ = CCCAAAC`: `0→1→2→3→2→1→0→1` (**Rejected**).
trap: Both strings pass through accepting states mid-way — always trace to the very last character!
```

### Q2 · Acceptance Timing (Odd `#1`s)

```quiz
q: In the 2-state 'odd #1s' DFA (q₀ start, q₁ final, 0 loops, 1 toggles), classify w₁ = 00101 and w₂ = 0010011.
a | Both Accepted | 00101 has TWO 1s (even) — ends on q₀!
*b | w₁ Rejected · w₂ Accepted | Correct! 00101 visits q₁ twice yet finishes at q₀; 0010011 has three 1s → finishes at q₁.
c | Both Rejected | 0010011 finishes on q₁ ∈ F!
explain: `00101`: `q₀→q₀→q₀→q₁→q₁→q₀` (rejected). `0010011`: `q₀→q₀→q₀→q₁→q₁→q₁→q₀→q₁` (accepted).
trap: Never accept on first visit to `q₁` — read until the end of the tape!
```

### Q3 · 4-State Parity Trace (`Odd #0 AND Odd #1`)

```quiz
q: In the 4-state 'odd #0 AND odd #1' DFA (q₀=(e,e), q₁=(o,e), q₂*=(o,o), q₃=(e,o)), is w = 11011100 accepted?
*a | Yes — 3 zeros (odd) and 5 ones (odd) → ends at q₂* | Correct! Trace: q₀→q₃→q₀→q₁→q₂→q₁→q₂→q₃→q₂*.
b | No — the opening '11' cancels out into dead state | There is no dead state — '11' simply returns to q₀!
explain: Count check confirms immediately: `11011100` has **three `0`s** (odd) and **five `1`s** (odd) → **`q₂*` (Accepted)**.
trap: Remember `010110` also accepts (`3, 3`), while `101000` rejects (`4, 2`).
```

### Q4 · Formal DFA Validity (Missing Arrows vs `F = ∅`)

```quiz
q: Evaluate three candidate machines over Σ = {0, 1}: (M1) cycle q₀→q₁→q₂→q₃→q₀ on (0,1) with F = ∅; (M2) cycle q₀—0→q₁—1→q₂—0→q₀ with F = ∅; (M3) q₁ has both 0→q₁ and 0→q₂.
*a | M1 Valid · M2 Invalid · M3 Invalid | Correct! M1 is total & deterministic (L = ∅); M2 misses edges; M3 is nondeterministic!
b | All three Invalid | F = ∅ is completely allowed in a DFA!
c | M1 Invalid · M2 Invalid · M3 Valid | M3 has two 0-transitions from q₁, violating determinism!
explain: Check the single rule `δ : Q × Σ → Q` (total & deterministic): `M1` passes (recognizes `∅`), `M2` fails (missing `(q₀,1)`, `(q₁,0)`, `(q₂,1)`), `M3` fails (duplicate `0`-arrow at `q₁`).
trap: `F = ∅` is NEVER the reason a DFA fails!
```

### Q5 · Multiple Finals & Skipped Labels

```quiz
q: A machine over Σ = {0, 1} has states {q₀, q₁, q₂, q₃, q₅} (no q₄), F = {q₃, q₅}, and exactly one outgoing 0 and one 1 arrow from every state. Is it a valid DFA?
*a | Yes | Correct! Multiple final states and arbitrary state names are completely legal.
b | No — q₄ is missing | State names are arbitrary labels.
c | No — a DFA can have at most one final state | F ⊆ Q allows 0, 1, or multiple accepting states.
explain: Only uniqueness of `q₀`, finiteness of `Q` and `Σ`, `F ⊆ Q`, and totality/determinism of `δ` matter.
trap: Don't confuse `q₀` (must be **unique**) with `F` (can have **any** size from `0` to `|Q|`).
```

### Q6 · Empty String `ε` on Tape

```quiz
q: How is w = ε represented on an FA's input tape, and when is ε accepted by a DFA?
*a | Empty tape (0 cells); accepted iff q₀ ∈ F | Correct! Zero transitions occur, so acceptance depends solely on q₀.
b | One cell containing 'ε'; accepted iff δ(q₀, ε) ∈ F | Never write ε inside a tape cell — cells hold only symbols of Σ!
explain: Because `ε` has length 0, the tape has 0 cells. The DFA performs 0 moves and halts at `q₀` — accepted iff `q₀ ∈ F`.
trap: Contrast with `ε`-NFAs (where `q₀ ∉ F` can still accept `ε` via `ε`-moves).
```

### Q7 · Starts With `'ab'` Dead-State Trap

```quiz
q: In the 4-state minimal DFA for 'starts with ab' (q₀ —a→ q₁ —b→ q₂* loop a,b), where does (q₁, a) go?
a | Loops back to q₁ | Wrong! That would wrongly accept 'aab'!
b | Resets to q₀ | Wrong! Once position 2 fails to be 'b', NO suffix can ever fix the prefix 'aa'!
*c | Goes to Dead state D (loop a, b) | Correct! Any string starting with 'aa' is permanently hopeless.
explain: Position 2 is fixed to `b`. Seeing `a` in position 2 produces prefix `aa`, which can never start with `ab` regardless of what follows → **`Dead`**.
trap: Contrast *"starts with `ab`"* (`q₁ —a→ Dead`) with *"contains `ab`"* (`q₁ —a→ q₁`!).
```

### Q8 · Contains `'001'` Prefix-Suffix Overlap

```quiz
q: In the 4-state minimal DFA for 'contains 001' (q₁=none, q₂=0, q₃=00, q₄*=001), what are δ(q₂, 1) and δ(q₃, 0)?
a | δ(q₂, 1) = q₂ · δ(q₃, 0) = q₁ | Wrong — '01' breaks progress, while '000' keeps suffix '00'!
*b | δ(q₂, 1) = q₁ · δ(q₃, 0) = q₃ | Correct! '01' resets to q₁; '000' still ends in '00' → stays at q₃!
c | δ(q₂, 1) = q₁ · δ(q₃, 0) = q₂ | Wrong! Sending q₃ on '0' to q₂ would reject '0001'!
explain: Track the longest suffix matching a prefix of `001`:
- `0` + `1` = `01` → no suffix matches `0` or `00` → **`q₁`**.
- `00` + `0` = `000` → suffix `00` matches `00` → **`q₃`**.
trap: Always test `0001` on your *"contains `001`"* DFA before finalizing!
```

### Q9 · Three Consecutive `0`s Reset

```quiz
q: In the 4-state DFA for 'contains 000' (q₀=0 trailing 0s, q₁=1, q₂=2, q₃*=≥3), where does δ(q₂, 1) go?
*a | q₀ | Correct! '1' breaks the consecutive streak completely (00100 does NOT contain 000).
b | q₁ | Wrong — stepping back one state forgets '001' has 0 trailing zeros!
c | q₂ | Wrong — ignores the '1'!
explain: Any `1` before `q₃` resets the count of consecutive trailing `0`s back to `0` (`q₀`). Once `q₃` is reached, `0, 1` loop forever.
trap: Only `q₃` stays accepting on `1`; all earlier states reset all the way to `q₀`.
```

### Q10 · Ends With `'01'` Back-Edges

```quiz
q: In the 3-state minimal DFA for 'ends with 01' (q₀=none, q₁=0, q₂*=01), where do (q₂, 0) and (q₂, 1) go?
*a | (q₂, 0) → q₁ · (q₂, 1) → q₀ | Correct! '010' ends with '0' (q₁); '011' matches nothing (q₀).
b | (q₂, 0) → q₂ · (q₂, 1) → q₂ | That's 'CONTAINS 01', not 'ENDS WITH 01'!
c | (q₂, 0) → q₀ · (q₂, 1) → q₀ | Wrong — rejects '0101'!
explain: Reading `0` after `01` gives suffix `010` (waiting for `1` → `q₁`). Reading `1` after `01` gives `011` (waiting for `01` → `q₀`).
trap: Never loop on the final state for *"ends with"* languages!
```

### Q11 · Even `#a` OR Odd `#b` (vs AND)

```quiz
q: In the 4-state parity DFA (ee, eo, oe, oo; start = ee) over {a, b}, is ε accepted by: (1) Even #a OR Odd #b, (2) Even #a AND Odd #b?
*a | (1) Yes · (2) No | Correct! ε is (0, 0) = ee — satisfies 'even #a', fails 'odd #b'.
b | (1) No · (2) No | 0 is EVEN, so ε has even #a!
c | (1) Yes · (2) Yes | 0 is NOT odd, so ε fails AND!
explain: `ee = (0 a's, 0 b's)`. For inclusive **OR**, `F = {ee, eo, oo}` (`ee ∈ F`, so `ε` accepted). For **AND**, `F = {eo}` (`ee ∉ F`, so `ε` rejected).
trap: Also test `abaababba` (`5 a's, 4 b's = oe`): rejected by **both**!
```

### Q12 · Length `> 5` vs `aⁿb` vs At Least/Most 2 `a`s

```quiz
q: Over Σ = {a, b}, what are the minimal DFA state counts for (|w| > 5, aⁿb with n ≥ 0, ≥ 2 a's, ≤ 2 a's)?
*a | (7, 3, 3, 4) | Correct! |w|>k = k+2; aⁿb adds dead; ≤2 a's adds dead for 3rd 'a'!
b | (6, 3, 3, 3) | Forgot that |w|=5 is rejected (7 states) AND ≤2 a's needs a dead state (4)!
c | (7, 2, 3, 4) | aⁿb requires a dead state after 'b' (3 states in a DFA)!
explain: `|w| > 5`: states `0,1,2,3,4,5,>5*` = **`7`**. `aⁿb`: `q₀(loop a) —b→ q₁* —a,b→ dead` = **`3`**. `≥ 2 a's`: `0a, 1a, ≥2a*` = **`3`**. `≤ 2 a's`: `0a*, 1a*, 2a*, dead` = **`4`**.
trap: Watch strict `>` (`k + 2`) vs `≥` (`k + 1`)!
```

### Q13 · `|w| mod 3 = 0` vs `#a(w) mod 3 = 0`

```quiz
q: How do the 3-state DFAs for '|w| mod 3 = 0' and '#a(w) mod 3 = 0' over {a, b} differ?
*a | '|w| mod 3' advances on BOTH a and b; '#a mod 3' advances only on a (b loops) | Correct! Both have F = {Rem 0} and accept ε.
b | '#a mod 3' rejects ε | 0 a's is 0 mod 3 = 0, so ε IS accepted!
explain: Both use `Rem 0* → Rem 1 → Rem 2 → Rem 0*`. Length counts every symbol (`a, b` advance); `#a` counts only `a` (`b` self-loops on all 3 states).
trap: `b, bb, bbb` are all accepted by `#a mod 3 = 0`!
```

### Q14 · Binary Mod 3 Transition Formula

```quiz
q: In the binary mod-3 DFA (ε accepted), what are δ(R₁, 1) and δ(R₂, 0)?
*a | δ(R₁, 1) = R₀ and δ(R₂, 0) = R₁ | Correct! (2×1+1)%3 = 0; (2×2+0)%3 = 1.
b | δ(R₁, 1) = R₂ and δ(R₂, 0) = R₀ | Double the remainder and add the new bit before taking mod 3!
explain: General base-`B` rule: **`δ(r, d) = (B·r + d) mod k`**. With `B = 2, k = 3`:
- `R₁` (`1`) + `1` = `11₂ = 3` → `3 mod 3 = 0` (`R₀`).
- `R₂` (`10`) + `0` = `100₂ = 4` → `4 mod 3 = 1` (`R₁`).
trap: Remember `Decimal(ε)` is undefined — if `ε` is excluded, add a separate non-final start state!
```

### Q15 · Binary Mod 4 Minimization Trap

```quiz
q: What is the minimum number of states in a DFA accepting binary strings divisible by 4 (assuming ε accepted)?
a | 4 states (one per remainder 0, 1, 2, 3) | Rem 1 and Rem 3 are equivalent — merge them!
*b | 3 states (Rem 0*, merged {Rem 1, Rem 3}, Rem 2) | Correct! (And 4 states if ε is rejected!)
c | 2 states | Rem 0 (ends in 00) and Rem 2 (ends in 10) differ on input '0'!
explain: `Rem 1` (`0→2, 1→3`) and `Rem 3` (`0→2, 1→3`) are both non-final with identical next states → merge into `q_odd` → **`3` states** (`ε` accepted). If `ε` is rejected, add a non-final `q_start` → **`4` states**.
trap: The `k`-state remainder DFA is NOT guaranteed to be minimal when `gcd(base, k) > 1`!
```

```summary
Practice complete! Switch to the Short Note or continue to Lecture 2B (DFA Design Part 2).
```
