## Practice Deck — Lecture 3: Nondeterministic Finite Automata (NFA)

All core traces, `L(N)` readings, design counts, `ε`-move traps, and complement checks from the lecture.

### Q1 · Branching-Tree Trace (`w = 000`)

```quiz
q: NFA has start q₀ —0,1→ q₁ (loop 0,1), q₁ —0→ q₂* (final), q₂ —0,1→ q₀. Is w = 000 accepted?
*a | Yes — final reachable set is {q₀, q₁, q₂}, containing q₂* | Correct! Winning path: (q₀,000)→(q₁,00)→(q₁,0)→q₂*.
b | No — two branches end at non-final q₀ and q₁ | In an NFA, ONE winning path suffices — ignore rejecting branches!
c | No — q₂ is visited only before consuming all symbols | The winning path reads all three 0s and ends on q₂*.
explain: Trace sets: `{q₀} —0→ {q₁} —0→ {q₁, q₂} —0→ {q₀, q₁, q₂}`. Since `q₂ ∈ F`, `000` is **accepted** via `(q₀,000) → (q₁,00) → (q₁,0) → q₂*`.
trap: Never reject just because *some* branches land in non-final states.
```

### Q2 · Reachable Set Question (`(q₀, 101) = ?`)

```quiz
q: In the 'ends with 11' NFA (q₀ loop 0,1; q₀ —1→ q₁ —1→ q₂*; q₁ —0→ q₃; q₂ —0,1→ q₃; q₃ loop 0,1), what is δ*(q₀, 101) and is 101 accepted?
a | {q₀, q₂} — accepted | q₁ on 0 goes to q₃, not q₂!
*b | {q₀, q1, q₃} — rejected | Correct! {q₀}—1→{q₀,q₁}—0→{q₀,q₃}—1→{q₀,q₁,q₃} (no q₂).
c | {q₀, q₃} — rejected | Don't forget q₀ —1→ q₁ on the final '1'!
explain: Step 1: `{q₀} —1→ {q₀, q₁}`. Step 2: `{q₀, q₁} —0→ {q₀, q₃}` (`q₀` loops `0`; `q₁` goes to trap `q₃`). Step 3: `{q₀, q₃} —1→ {q₀, q₁, q₃}`. Since `q₂ ∉ {q₀, q₁, q₃}`, `101` is rejected.
trap: On `w = 111`, guessing `q₀ —1→ q₁` too early lands in trap `q₃` — the winning branch loops on `q₀` first.
```

### Q3 · Missing-Move Trace (`w = 0110`)

```quiz
q: For NFA q₀ —0→ q₁* —1→ q₂ —0→ q₀ (no other edges), what happens on w = 0110?
a | Accepted because it visits q₁* mid-string | Passing through a final state before finishing w does NOT accept w!
*b | Rejected — hits a dead transition at (q₂, 10) | Correct! q₂ has no '1'-transition, so the branch dies before reading all of w.
c | Accepted after skipping the extra '1' | NFAs cannot skip input symbols — only ε-moves leave the head unchanged.
explain: Trace: `(q₀, 0110) → (q₁, 110) → (q₂, 10) →` **no move** (no `1`-edge from `q₂`). Because the entire input is not consumed, `0110` is rejected.
trap: Acceptance requires ending in a final state **after reading ALL symbols of `w`**.
```

### Q4 · Language of 3-State "No Move" NFA

```quiz
q: What is L(N) for q₀ —0→ q₁* —1→ q₂ —0→ q₀ (no other edges)?
a | (010)* | ε is rejected because q₀ ∉ F!
*b | 0(100)* | Correct! Must start with 0 to reach q₁*, then loop 1→0→0 back to q₁* zero or more times.
c | (0100)* | First accepted string is '0', not 'ε' or '0100'.
explain: Shortest accepted string is `0` (`q₀ —0→ q₁*`). To return from `q₁*` back to `q₁*`, the machine must read `1 → 0 → 0`. So `L(N) = {0, 0100, 0100100, …} = 0(100)*`.
trap: Check start-state direction carefully — `q₂ → q₀` loops back before `q₁`, making the cycle `100` (not `10`).
```

### Q5 · Nondeterministic Branch Union (`L(N) = ?`)

```quiz
q: NFA has q₀ —0→ q₁ —1→ q₂*, q₁ —1→ q₄, q₀ —1→ q₃ —0→ q₄, and q₄ (loop 0,1) —0→ q₅*. What is L(N)?
a | {01} ∪ 10(0+1)*0 | Missed the diagonal nondeterministic branch q₁ —1→ q₄!
*b | {01} ∪ 10(0+1)*0 ∪ 01(0+1)*0 | Correct! L(q₂) = {01}, and q₄ is reachable via both 10 AND 01.
c | (01+10)(0+1)* | Ending with '0' is required to move from q₄ to q₅*!
explain: `L(q₂) = {01}` (no outgoing edges from `q₂`). State `q₄` can be entered via `10` (through `q₃`) **or** via `01` (through `q₁ —1→ q₄`). From `q₄`, loop `(0+1)*` then read `0` to reach `q₅*`. Total: `{01} ∪ 10(0+1)*0 ∪ 01(0+1)*0`.
trap: Always trace *every* outgoing branch from each state — `q₁` has **two** `1`-edges!
```

### Q6 · Minimal NFA for Unary + Cycle Union

```quiz
q: NFA has q₀ —a→ q₁ —a→ q₂ —a→ q₃* AND q₀ —a→ q₄ —a→ q₅* (with q₅ —a→ q₄). What is L(N)?
a | {aaa} ∪ {a^(2n) | n ≥ 0} | q₀ is non-final, so ε (n = 0) is NOT accepted!
*b | {aaa} ∪ {a^(2n) | n ≥ 1} | Correct! L(q₃) = {aaa} and L(q₅) = {aa, aaaa, a⁶, …}.
c | {a^(n) | n ≥ 2} | Length 5 is NOT accepted (q₃ has no outgoing edges; q₄→q₅ produces even lengths only).
explain: Upper branch accepts exactly `aaa`. Lower branch enters `q₄` on `a`, `q₅*` on `aa`, then cycles `q₅ ↔ q₄` adding 2 `a`s per cycle: `{aa, aaaa, a⁶, …} = {a^(2n) | n ≥ 1}`.
trap: Watch `n ≥ 1` vs `n ≥ 0` — always test whether `ε` is accepted!
```

### Q7 · `k`-th Symbol From Right Scaling

```quiz
q: For L = {w ∈ {a, b}* | 10th symbol from the right is 'a'}, what are the state counts (mNFA, mDFA)?
a | (10, 1024) | Don't forget the extra start state before the 10 guessed symbols: k + 1 = 11!
*b | (11, 1024) | Correct! mNFA = k + 1 = 11; mDFA = 2^k = 2¹⁰ = 1024.
c | (11, 2048) | 2048 is 2¹¹, not 2¹⁰!
explain: An NFA needs 1 start state (loop `a, b`) to guess where the `k`-th symbol from right sits, followed by `k` states (`a`, then `k − 1` wildcards `a/b`) = **`k + 1` states**. A DFA must memorize the last `k` symbols → **`2^k` states**. For `k = 10`: `(11, 1024)`.
trap: Remember the `+1` on mNFA (`k + 1`) vs no `+1` on mDFA (`2^k`).
```

### Q8 · NFA vs DFA State Count Trap

```quiz
q: Over Σ = {a, b}, for which language does the minimal NFA have the SAME number of states as the minimal DFA?
a | Starting with 'abb' | mNFA = 4 vs mDFA = 5 (DFA adds dead state).
b | Exactly one 'a' (b*ab*) | mNFA = 2 vs mDFA = 3 (DFA adds dead state).
*c | Containing 'a' | Correct! Both mNFA and mDFA have exactly 2 states!
d | {ε} | mNFA = 1 vs mDFA = 2 (DFA adds dead state).
explain: For *"containing `a`"*, the minimal NFA (`q₀` loop `a,b` `—a→ q₁*` loop `a,b`) and the minimal DFA (`q₀` loop `b` `—a→ q₁*` loop `a,b`) both have **2 states**!
trap: Never assume an NFA always has strictly fewer states than a DFA.
```

### Q9 · Optional-Symbol `ε`-Edge (`L(N) = ?`)

```quiz
q: NFA has q₁ (loop 0,1) —1→ q₂ —(0, ε)→ q₃ —1→ q₄* (loop 0,1). What language does it recognize?
*a | Strings containing '101' or '11' | Correct! Taking '0' matches 101; taking 'ε' skips directly to match 11.
b | Strings ending with '101' or '11' | q₄* has a self-loop on (0,1), so anything can follow!
c | Strings containing '1011' | The edge is '0 OR ε', not '0 followed by 1'.
explain: Loops on `q₁` and `q₄` match `"anything"`. Moving `q₂ → q₃` on `0` accepts substring `101`; taking `ε` accepts substring `11`.
trap: Look closely at `0, ε` — a comma means **either** `0` **or** `ε` (choice), not concatenation.
```

### Q10 · Unary `ε`-Union NFA

```quiz
q: Start state has two ε-moves: one to a 2-cycle (p* ↔ p₁ on 0), one to a 3-cycle (q* → q₁ → q₂ → q on 0). What is L(N)?
a | {0^(6n) | n ≥ 0} | That's intersection (LCM), not union!
*b | {0^(2n) | n ≥ 0} ∪ {0^(3n) | n ≥ 0} | Correct! Lengths divisible by 2 OR 3 (including ε).
c | {0^(2n) | n ≥ 1} ∪ {0^(3n) | n ≥ 1} | Both p and q are final, so ε IS accepted via ε-move!
explain: Upper branch accepts `{ε, 00, 0⁴, …}` (`2n`); lower branch accepts `{ε, 0³, 0⁶, …}` (`3n`). Union (`ε`-branching) accepts lengths divisible by 2 **or** 3, including `0⁰ = ε`.
trap: Notice the start state is non-final, yet `ε ∈ L` because of the `ε`-moves to `p*` and `q*`!
```

### Q11 · Empty-String Rule (`q₀ ∉ F`)

```quiz
q: In an NFA M, if the initial state q₀ is NON-final (q₀ ∉ F), can M still accept ε?
*a | Yes — via ε-moves to a final state | Correct! Example: q₀ —ε→ q₁* (loop a,b) accepts Σ*, including ε.
b | No — q₀ must always be final to accept ε | That holds only for DFAs (where ε ∈ L ⇔ q₀ ∈ F), NOT ε-NFAs!
explain: For DFAs, `ε ∈ L ⇔ q₀ ∈ F`. For NFAs, **`q₀ ∈ F ⇒ ε ∈ L`**, **but the converse is FALSE**: any `ε`-path from `q₀` to a final state accepts `ε` immediately with no input consumed.
trap: Remember the one-way arrow: `q₀ ∈ F ⇒ ε ∈ L`, NOT `⇔`!
```

### Q12 · Special-Language NFA for `{ε}`

```quiz
q: What is the minimum number of states in an NFA accepting L = {ε} over Σ = {a, b}?
*a | 1 state (start+final, zero transitions) | Correct! Any non-empty symbol has no transition and dies immediately.
b | 2 states (start+final plus dead state) | 2 states is for the minimal DFA, not the NFA!
c | 1 state with self-loops on a, b | That accepts Σ*, not {ε}!
explain: One state marked both start and final with **no outgoing transitions** accepts `ε` and kills every string of length ≥ 1 immediately. By contrast, a DFA must define all transitions, requiring a 2nd dead state.
trap: Contrast all three 1-state NFAs: `Σ*` (final + loop `Σ`), `{ε}` (final + no edges), `∅` (non-final + no edges).
```

### Q13 · Slide Error Trap (`(10)*` vs `(1(0+1))*`)

```quiz
q: 3-state λ-NFA: q₀* —1→ q₁, q₁ —0→ q₀, q₁ —0,1→ q₂, q₂ —λ→ q₀. Is '11' accepted?
*a | Yes — true L(N) = (1(0+1))* = {10, 11}* | Correct! Path: q₀* —1→ q₁ —1→ q₂ —λ→ q₀*.
b | No — L(N) = (10)* | Easy trap! Overlooks the q₁ —1→ q₂ —λ→ q₀ branch!
explain: Tracing from `q₀*`: `1` goes to `q₁`; then `1` takes `q₁ —1→ q₂ —λ→ q₀*`, accepting `11`! Every return to `q₀*` generates either `10` or `11`, giving `(1(0+1))*`.
trap: Never skip checking parallel or diagonal edges (`q₁ —0,1→ q₂`) on a state diagram!
```

### Q14 · Complementing NFA Final States

```quiz
q: If M is an NFA recognizing L, and we swap final ↔ non-final states to form M', what is true?
a | L(M') = L̄ always | Counterexample: 'ends with 00' gives L(M') = Σ*!
b | L(M') = L̄ never | False — a complete DFA is also an NFA, and swapping works on complete DFAs!
*c | L(M') may or may not equal L̄ | Correct! Always convert NFA → complete DFA first before flipping final states.
explain: On `M` for *"ends with `00`"* (`1` loop `0,1` `—0→ 2 —0→ 3*`), swapping finals makes **both `1` and `2` final**, so `100` (which IS in `L`) is still accepted → `L(M') = Σ* ≠ L̄`. Always convert to a complete DFA first.
trap: Watch the quantifiers: *"always"* and *"never"* are both FALSE — *"may or may not"* is exact!
```

```summary
Practice complete! Switch to the Short Note or continue to Lecture 4 (Equivalence of DFAs & NFAs).
```
