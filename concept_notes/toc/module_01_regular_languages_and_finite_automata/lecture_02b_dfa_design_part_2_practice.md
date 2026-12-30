## Practice Deck — Lecture 2B: DFA Design Part 2

14 problems covering counting, `k`-th from left/right, GATE 1991 Q17b, finite/unary languages, and GATE 1993 complement DFAs.

### Q1 · At Least 2 `a`s vs At Most 2 `a`s

```quiz
q: Over Σ = {a, b}, what are (min states, ε accepted?) for 'at most 2 a's'?
a | (3, Yes) | Forgot the dead state triggered by the 3rd 'a'!
*b | (4, Yes) | Correct! States: 0a*, 1a*, 2a*, dead (3rd 'a' is hopeless).
c | (4, No) | 0 a's satisfies 0 ≤ 2, so ε IS accepted!
explain: Accepting states are `0a, 1a, 2a` (all loop on `b`). A 3rd `a` moves to a non-final dead state looping `a, b`. Total = `k + 2 = 4` states. (Also equals the complement of *"at least 3 `a`'s"*!)
trap: *"At most `k`"* has `k + 2` states (NOT `k + 1`), and always accepts `ε`.
```

### Q2 · `k`-th from Left (`Σ = {a, b}` vs `{a, b, c, d}`)

```quiz
q: What are the minimal DFA state counts for: (1) 2nd from left is 'a' over {a,b,c,d}, (2) 3rd from left is 'a' over {a,b}?
*a | (4, 5) | Correct! k + 2 for every |Σ| ≥ 2 — extra non-'a' symbols share one dead edge!
b | (6, 5) | Alphabet size ≥ 2 does NOT increase state count!
c | (3, 4) | Forgot the dead state needed when |Σ| ≥ 2!
explain: Position `1..k−1` consumes any symbol; position `k` branches `a → accept sink` and `Σ − {a} → dead sink`. Always **`k + 2`** for `|Σ| ≥ 2` (`2+2 = 4`, `3+2 = 5`).
trap: Short strings of length `< k` (including `ε`) are always rejected!
```

### Q3 · Unary `k`-th from Left AND Right

```quiz
q: Over unary Σ = {a}, how many minimal DFA states are needed for (1) 2nd from left is 'a', (2) 2nd from right is 'a'?
a | (4, 4) | Those formulas require |Σ| ≥ 2!
*b | (3, 3) | Correct! Over unary Σ = {a}, BOTH collapse to |w| ≥ 2 (k + 1 = 3, no dead state)!
c | (3, 4) | With only one symbol, you don't need 2² states to remember the last 2 symbols!
explain: Since no non-`a` symbol exists in `Σ = {a}`, both conditions simply say *"length ≥ 2"* (`q₀ —a→ q₁ —a→ q₂*` loop `a`) = **`3` states**.
trap: Always check `|Σ|` FIRST before applying `k + 2` or `2^k`!
```

### Q4 · Why Merging `aa` and `ab` Fails

```quiz
q: In the 2nd-from-right 'a' DFA over {a, b}, why can't accepting states 'aa' and 'ab' be merged into one state q₂?
*a | On input 'a', aa goes to aa (accept) while ab goes to ba (non-accept) — breaks determinism! | Correct!
b | On input 'b', both go to different non-accepting states | Actually aa+b → ab (accept) while ab+b → bb (non-accept) — ALSO differs!
c | They can be merged — only 3 states are needed | A 3-state DFA cannot exist for 2nd-from-right 'a'.
explain: Test both transitions:
- On `a`: `aa + a = aaa` (last 2 = `aa`, accept) vs `ab + a = aba` (last 2 = `ba`, reject).
- On `b`: `aa + b = aab` (last 2 = `ab`, accept) vs `ab + b = abb` (last 2 = `bb`, reject).
Because `aa` and `ab` behave differently, all `4` states must stay separate!
trap: Notice `aa` and `ab` are distinguishable even by a single symbol (`a` or `b`).
```

### Q5 · Shift-Register Start State Rule

```quiz
q: Using the shift-register construction for "2nd symbol from right is 'b'" over {a, b}, what are the start state and accepting states?
a | Start 'bb', Final {aa, ab} | That's for target 'a', NOT 'b'!
*b | Start 'aa', Final {ba, bb} | Correct! Start = all non-target symbols ('aa'), wait for trigger 'b'.
c | Start 'ab', Final {ba, bb} | Starting at 'ab' would wrongly accept 'b' or 'a' incorrectly!
explain: Fill the initial buffer with **non-target symbols** (`aa`) so leading `a`s loop safely until the trigger `b` arrives (`aa —b→ ab —a→ ba* / —b→ bb*`). Accepting states = those whose 1st char (2nd from right) is `b`: `{ba, bb}`.
trap: Flipping target `a → b` flips `q₀` from `bb` to `aa`!
```

### Q6 · GATE CSE 1991 Q17b (3rd from Right is `1`)

```quiz
q: For binary strings whose 3rd symbol from the right is 1, what are (mNFA states, mDFA states, mDFA final states)?
a | (3, 8, 4) | mNFA needs k + 1 = 4 states (include the start state looping 0, 1)!
*b | (4, 8, 4) | Correct! mDFA has 2³ = 8 states (start 000), 2² = 4 final ({100,101,110,111}).
c | (4, 5, 1) | 5 is for 3rd from LEFT, not right!
explain: **NFA (4 states):** `q₀(loop 0,1) —1→ q₁ —0,1→ q₂ —0,1→ q₃*`. **mDFA (8 states):** all 3-bit suffixes `{000..111}`, final `{100, 101, 110, 111}`. **Proof:** any two 3-bit suffixes `x, y` differing at position `i ∈ {1,2,3}` are distinguished by appending `0^{i−1}`.
trap: On descriptive exams, don't forget to give the NFA **and** the distinguishability proof!
```

### Q7 · Ternary Alphabet Reduction (`Σ = {a, b, c}`)

```quiz
q: Over Σ = {a, b, c}, how many states and final states are in the minimal DFA where the 2nd symbol from right is 'a'?
a | 9 states, 3 final | Non-a symbols {b, c} collapse to one symbol '#' → 2², not 3²!
*b | 4 states, 2 final | Correct! Alphabet reduces to {a, #}: states ##, #a, aa*, a#*.
c | 4 states, 1 final | Fixing 2nd-from-right to 'a' leaves 2 choices (a or #) for the last slot → 2¹ = 2 final!
explain: Treat `{b, c}` as `#`. States track the last 2 symbols over `{a, #}`: `##` (start), `#a`, `aa*`, `a#*` → `2² = 4` states, `2¹ = 2` final.
trap: Same `2^k` count holds for *any* `|Σ| ≥ 2`!
```

### Q8 · Special Languages (`Σ*`, `Σ⁺`, `Σ* − {a, b}`)

```quiz
q: Over Σ = {a, b}, what are the minimal DFA state counts for (Σ*, Σ⁺, Σ* − {a, b})?
*a | (1, 2, 3) | Correct! Σ* accepts ε (1); Σ⁺ rejects ε (2); |w|≠1 toggles 0*→1→≥2* (3).
b | (1, 1, 2) | Σ⁺ must reject ε (needs non-final q₀ → final q₁)!
c | (2, 2, 3) | Σ* only needs 1 final state looping a, b!
explain: `Σ*` = `q₀*` (loop `a,b`). `Σ⁺` = `q₀ → q₁*` (loop `a,b`). `Σ* − {a,b}` = `{w | |w| ≠ 1}` = `q₀* → q₁ → q₂*` (loop `a,b`).
trap: Check `ε` first: `ε ∈ Σ*`, `ε ∉ Σ⁺`, and `ε ∈ Σ* − {a, b}`!
```

### Q9 · `∅` vs `{ε}` vs `{a, b}`

```quiz
q: Over Σ = {a, b}, what are the minimal DFA state counts for (∅, {ε}, {a, b})?
*a | (1, 2, 3) | Correct! {ε} is NOT empty — it needs q₀* → dead!
b | (1, 1, 2) | {ε} must reject length ≥ 1 via a dead state; {a, b} rejects length 0 and ≥ 2!
c | (2, 2, 3) | ∅ needs only 1 non-final state looping a, b!
explain: `∅` = 1 non-final state (loop `a, b`). `{ε}` = `q₀* —a,b→ dead`. `{a, b}` = `q₀ —a,b→ q₁* —a,b→ dead`.
trap: Never confuse `∅` (0 strings) with `{ε}` (1 string of length 0)!
```

### Q10 · Finite Language State Sharing (`{a, bb, ba, abbab}`)

```quiz
q: What is the minimum number of states in a DFA over {a, b} accepting L = {a, bb, ba, abbab}?
a | 10 states | You created separate final states for bb, ba, and abbab!
*b | 8 states | Correct! bb, ba, and abbab have no valid extensions, so they share ONE final state q_end*!
c | 7 states | Cannot merge q_a* with q_end* because 'a' extends to 'abbab'!
explain: Build longest spine `q_ε —a→ q_a* —b→ q_ab —b→ q_abb —a→ q_abba —b→ q_end*` (`6` states), add `q_b` (`q_ε —b→ q_b —a,b→ q_end*`), plus `dead` = **`8` minimal states**!
trap: Merge terminal final states freely, **never** merge an extendable final state (`q_a*`) with a terminal one (`q_end*`).
```

### Q11 · Complement Precondition & `L = {0x}`

```quiz
q: Given complete minimal DFA M for L = {0x | x ∈ {0, 1}*}, what language does M̄ recognize?
a | {1x | x ∈ {0, 1}*} | Forgot ε! Start state q₀ becomes accepting when flipping F!
*b | {1x | x ∈ {0, 1}*} ∪ {ε} | Correct! And M̄ is guaranteed minimal (3 states)!
c | M̄ might not be minimal | Complementing a complete minimal DFA ALWAYS preserves minimality!
explain: Flipping `F ↔ Q − F` turns `q₀` and the `1`-branch final, giving `{1x} ∪ {ε}`. If a smaller DFA `N` recognized `L̄`, `N̄` would recognize `L` with fewer states than `M` — contradiction!
trap: Complementing fails if you forgot to draw a dead state in `M` first!
```

### Q12 · Does NOT Contain `abb`

```quiz
q: In the 4-state minimal DFA for "does NOT contain abb" over {a, b} (q₀, q₁=a, q₂=ab, q₃=abb [dead]; F̄ = {q₀,q₁,q₂}), where does δ(q₂, a) go?
a | q₀ | Wrong! In 'aba...', the trailing 'a' starts a NEW potential 'abb' — rejects 'ababb' incorrectly if sent to q₀!
*b | q₁ | Correct! Suffix 'a' matches prefix 'a' of 'abb' → q₁!
c | q₃ | Reading 'a' after 'ab' gives 'aba', NOT 'abb'!
explain: Complement of *contains `abb`*: `q₂` (`ab`) + `a` = `aba`, whose longest suffix matching a prefix of `abb` is `a` → **`q₁`**. Reading `b` gives `abb` → dead `q₃`.
trap: Always build the positive `abb` DFA completely first, then flip `F`!
```

### Q13 · GATE CSE 1993 Q27 (No 3 Consecutive `b`s)

```quiz
q: In the minimal DFA accepting {a, b}* strings with NO 3 consecutive b's, how many states exist and what happens on (q₃, a)?
*a | 4 states (F̄ = {q₀, q₁, q₂}); q₃ loops on BOTH a and b | Correct! Once 'bbb' occurs anywhere, the string is permanently dead!
b | 4 states; q₃ —a→ q₀ | Wrong! That accepts 'bbba', which HAS 3 consecutive b's!
c | 3 states | Needs 4 states: 0b, 1b, 2b, and dead (seen bbb).
explain: Flip the 4-state minimal DFA for *contains `bbb`*: `q₀(0b)*, q₁(1b)*, q₂(2b)*, q₃(dead)`. Any `a` from `q₀, q₁, q₂` resets to `q₀`; `q₃` absorbs both `a` and `b` permanently.
trap: Never reset the dead state `q₃` on `a`!
```

### Q14 · Does NOT Contain `001`

```quiz
q: In the 4-state minimal DFA for binary strings EXCEPT those containing 001 (q₀, q₁=0, q₂=00, q₃=001 [dead]; F̄ = {q₀,q₁,q₂}), where does δ(q₂, 0) go?
a | q₀ | Wrong — '000' still ends in '00', so '0001' would slip through!
b | q₁ | Wrong — '000' ends in '00', NOT just one '0'!
*c | q₂ | Correct! Self-loop on '0' keeps tracking trailing '00' until '1' triggers dead q₃!
explain: Suffix `00` + `0` = `000`, which still ends in `00` → stays at **`q₂`**. Only reading `1` completes `001` → dead `q₃`.
trap: Same overlap rule applies to both *contains `001`* and its complement *no `001`*!
```

```summary
Practice complete! Switch to the Short Note or move on to Lectures 2C & 2D.
```
