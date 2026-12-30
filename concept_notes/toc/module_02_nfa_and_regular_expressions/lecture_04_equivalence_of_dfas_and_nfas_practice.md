## Practice Deck — Lecture 4: Equivalence of DFAs & NFAs

Every PYQ, T/F padding trap, `ε`-closure check, and conversion exercise from the lecture.

### Q1 · `ε` Then `a` (With Self-Loop)

```quiz
q: NFA has q —ε→ q₁, q —a→ q₂, q₁ —a→ q₁ (self-loop), q₁ —a→ q₃. On input 'a' from q, what is the target DFA subset?
a | {q₂, q₃} | Forgot q₁'s self-loop on 'a'!
*b | {q₂, q₁, q₃} | Correct! Direct 'a' reaches q₂; taking ε→q₁ then 'a' reaches both q₁ (self-loop) and q₃.
c | {q, q₁, q₂, q₃} | q has no 'a'-loop back to itself!
explain: Paths consuming exactly one `a` (plus `ε`): `q —a→ q₂`, `q —ε→ q₁ —a→ q₁`, and `q —ε→ q₁ —a→ q₃`. Target subset = **`{q₂, q₁, q₃}`**.
trap: In full subset construction, `q₁` is already part of the start subset `{q, q₁}` because subsets stay `ε`-closed.
```

### Q2 · `ε` Then `a` (WITHOUT Self-Loop)

```quiz
q: Same NFA EXCEPT q₁ has NO 'a' self-loop (q —ε→ q₁, q —a→ q₂, q₁ —a→ q₃). On input 'a' from q, what is the target subset?
*a | {q₂, q₃} | Correct! q₁ has no incoming 'a'-edge and no post-move ε-edge from q₂/q₃, so q₁ drops out!
b | {q₂, q₁, q₃} | Wrong — don't blindly keep ε-reachable states from the source!
c | {q₃} | Forgot the direct edge q —a→ q₂!
explain: Move on `a` from `{q, q₁}` gives `{q₂, q₃}`. Taking `ε-closure({q₂, q₃})` adds nothing → **`{q₂, q₃}`**.
trap: Only keep `q₁` after `a` if an `a`-edge actually lands on `q₁` (or a post-move `ε`-chain reaches it).
```

### Q3 · Direct Minimal DFA Prefix Fallback (`aba`)

```quiz
q: In the direct 4-state minimal DFA for 'ending with aba' (s₀=ε, s₁=a, s₂=ab, s₃*=aba), where do transitions (s₂, b) and (s₃, b) go?
a | (s₂, b) → s₁ and (s₃, b) → s₀ | After 'abb', no non-empty suffix matches a prefix of 'aba'.
*b | (s₂, b) → s₀ and (s₃, b) → s₂ | Correct! 'abb' resets to s₀; 'abab' ends with 'ab' → s₂!
c | (s₂, b) → s₀ and (s₃, b) → s₁ | After 'abab', the trailing 'ab' matches 2 symbols of 'aba' (s₂), not 1 (s₁).
explain: Keep the longest suffix matching a prefix of `aba`:
- `s₂` (`ab`) + `b` = `abb` → no suffix matches `a` or `ab` → **`s₀`**.
- `s₃` (`aba`) + `b` = `abab` → suffix `ab` matches prefix `ab` → **`s₂`**. (And `s₃` + `a` = `abaa` → suffix `a` → `s₁`.)
trap: Skipping subset construction and tracking prefixes directly is far faster in GATE!
```

### Q4 · Sipser 1.16(a) — Dead State Without `ε`

```quiz
q: In Sipser 1.16(a) (1* —a→ {1,2}, 1* —b→ {2}, 2 —a→ ∅, 2 —b→ {1}), how many reachable DFA states are produced, and which are accepting?
*a | 4 states ({1}, {2}, {1,2}, ∅); accepting = {1}, {1,2} | Correct! Both {1} and {1,2} contain accept state 1, and {2}—a→∅ introduces the dead state.
b | 3 states ({1}, {2}, {1,2}); accepting = {1} | Forgot BOTH the dead state ∅ AND that {1,2} contains 1!
c | 4 states; accepting = {1} only | Any subset intersecting F = {1} must be accepting!
explain: Reachable states from `{1}`: `{1}` (`a→{1,2}`, `b→{2}`), `{2}` (`a→∅`, `b→{1}`), `{1,2}` (`a,b→{1,2}`), `∅` (loop `a,b`). Accepting = `{1}` and `{1,2}`.
trap: Even with NO `ε`-moves, a missing transition (`δ(2, a) = ∅`) forces an explicit `∅` dead state in the DFA.
```

### Q5 · Sipser 1.16(b) — Accepting Subsets & `ε-closure`

```quiz
q: In Sipser 1.16(b) (1* —ε→ 2, 1* —a→ 3, 2 —a→ 1*, 3 —a,b→ 2, 3 —b→ 3), what is the start state and which reachable subsets are accepting?
a | Start {1}; accepting {1}, {1,2,3} | Forgot initial ε-closure({1}) = {1,2}!
*b | Start {1,2}; accepting {1,2}, {1,2,3} ({2,3} is NON-accepting!) | Correct! Only subsets containing 1 are accepting.
c | Start {1,2}; accepting {1,2}, {1,2,3}, {2,3} | 1 ∉ {2,3}, so {2,3} MUST be non-accepting!
explain: Start state = `ε-closure({1}) = {1, 2}`. Transitions: `{1,2}` (`a→{1,2,3}`, `b→∅`), `{1,2,3}` (`a→{1,2,3}`, `b→{2,3}`), `{2,3}` (`a→{1,2}`, `b→{2,3}`), `∅` (loop `a,b`). Only `{1,2}` and `{1,2,3}` contain `1`.
trap: Watch `{2,3} —a→ {1} → ε-closure({1}) = {1,2}` — don't forget `1 —ε→ 2`!
```

### Q6 · `Q13` Subset-Construction Trace (`λ ≡ ε`)

```quiz
q: Converting λ-NFA Q13 (q₀ —0,1→ q₁*, q₁ —0→ {q₀,q₂}, q₁ —1→ q₁, q₁ —λ→ q₂, q₂ —1→ q₁) gives 3 reachable DFA states. What are they?
*a | {q₀}, *{q₁, q₂}, {q₀, q₂} | Correct! Both 0 and 1 from {q₀} land in {q₁} → ε-closure = {q₁, q₂}.
b | {q₀}, *{q₁}, {q₀, q₂} | Forgot λ-closure of q₁ includes q₂!
c | {q₀}, *{q₁, q₂}, *{q₀, q₂} | q₁ ∉ {q₀, q₂}, so {q₀, q₂} is NON-accepting!
explain: Start `{q₀}` → `0,1` → `{q₁, q₂}*`. From `{q₁, q₂}*`: `0 → {q₀, q₂}`, `1 → {q₁, q₂}*`. From `{q₀, q₂}`: `0,1 → {q₁, q₂}*`. Accepts `000` and `01001`; rejects `00`, `0000`, `10010`!
trap: `λ` is simply another symbol for `ε` (null move).
```

### Q7 · GATE CSE 2018 Q6

```quiz
q: Let N be an NFA with n states. Let k be the number of states of a minimal DFA equivalent to N. Which is NECESSARILY true?
a | k ≥ 2^n | False — minimal DFA can be far smaller than 2^n.
b | k ≥ n | False — redundant/unreachable states in N allow k < n.
c | k ≤ n² | False — 'k-th from right is a' grows as 2^(n−1) > n².
*d | k ≤ 2^n | Correct! Subset construction yields ≤ 2^n states, and minimization never increases state count.
explain: By powerset cardinality `|P(Q)| = 2^n`, subset construction produces an equivalent DFA with at most `2^n` states. Minimizing it gives `k ≤ 2^n`.
trap: `k` can be `< n`, `= n`, `> n`, or `= 2^n`, so `k ≤ 2^n` is the only universal guarantee.
```

### Q8 · GATE IT 2008 Q6

```quiz
q: Let N be an NFA with n states and M be the minimized DFA with m states recognizing the same language. Which is NECESSARILY true?
*a | m ≤ 2^n | Correct! Unique minimal DFA always has at most 2^n states.
b | n ≤ m | False — N can contain useless states so m < n.
c | M has one accept state | False — e.g., '2nd from right is a' has 2 final states.
d | m = 2^n | False — equality does not always hold.
explain: Same upper-bound theorem: `m ≤ 2^n`. Options (b), (c), (d) all have trivial counterexamples.
trap: Don't confuse *"at most `2^n`"* (`≤`) with *"always `2^n`"* (`=`).
```

### Q9 · GATE CSE 2001 Q1.6

```quiz
q: Given an arbitrary NFA with N states, the maximum number of states in an equivalent minimized DFA is (at most):
a | N² | Too small — exponential blow-up beats N².
*b | 2^N | Correct! Up to |P(Q)| = 2^N states.
c | 2N | Too small.
d | N! | Too large (2^N is the tight subset-construction bound).
explain: Every subset of the `N` NFA states corresponds to at most one DFA state, giving a maximum of `2^N` states in an equivalent minimized DFA.
trap: The original 2001 paper accidentally printed *"maximum ... at least"* — a typo for *"is at most"*.
```

### Q10 · GATE CSE 1987 Q2j (Original vs Modified)

```quiz
q: Evaluate both statements: (S1) "A minimal DFA equivalent to an n-state NFA has ALWAYS 2^n states." (S2) "has AT MOST 2^n states."
a | S1: True · S2: True | S1 fails whenever fewer than 2^n subsets are reachable!
*b | S1: False · S2: True | Correct! Only the upper bound ≤ 2^n holds always.
c | S1: False · S2: False | S2 is literally the subset-construction theorem!
explain: `S1` is **False** (counterexample: *"ending with `aba`"* uses `4` states, not `16`). Replacing *"always"* with *"at most"* makes `S2` **True**.
trap: One quantifier word (*always* vs *at most*) flips the answer!
```

### Q11 · UGC NET Dec 2012 Q44 (Missing Word Trap)

```quiz
q: "An NFA has |Q| states. What is the maximum number of states in an equivalent finite automaton?" (Official options: |Q|, 2|Q|, 2^{|Q|} − 1, 2^{|Q|})
*a | 2^{|Q|} (under intended 'minimal DFA' assumption) | Correct for minimal DFA — note that without 'minimal', NO max exists!
b | 2^{|Q|} − 1 | Dead state ∅ can be reachable, so all 2^{|Q|} subsets can occur.
c | |Q| | Can grow exponentially up to 2^{|Q|}.
explain: The prompt accidentally omits *"minimal"*. Officially, **`2^{|Q|}`** is marked correct assuming *minimal DFA*. Strictly speaking, if non-minimal DFAs are permitted, adding unreachable states gives **no upper bound**.
trap: Always double-check whether *"minimal"* appears in state-count exam questions!
```

### Q12 · Padding T/F Pairs (`> 2^n` and `= 2^n`)

```quiz
q: For an arbitrary n-state NFA, evaluate: (S1) "∃ equivalent DFA with > 2^n states." (S2) "∃ equivalent MINIMAL DFA with > 2^n states." (S3) "∃ equivalent DFA with EXACTLY 2^n states."
*a | S1: True · S2: False · S3: True | Correct! Non-minimal DFAs can be padded to ANY count ≥ m (including exact 2^n and > 2^n); minimal DFA is unique and ≤ 2^n!
b | S1: False · S2: False · S3: True | Without 'minimal', adding unreachable states reaches > 2^n easily!
c | S1: True · S2: False · S3: False | Since m ≤ 2^n, add (2^n − m) unreachable states to hit EXACTLY 2^n!
explain: Let `m ≤ 2^n` be the unique minimal DFA size. Attaching `k` unreachable states (self-looping on `Σ`) gives an equivalent non-minimal DFA of size `m + k` for *every* `k ≥ 0` — covering both `exact 2^n` (`k = 2^n − m`) and `> 2^n` (`k > 2^n − m`). `S2` is False because the minimal DFA is unique and `m ≤ 2^n`.
trap: Look for the word **`MINIMAL`** on every single statement!
```

### Q13 · NIELIT 2016 & UGC NET Jul 2018 (Definition of Equivalence)

```quiz
q: Two finite automata M₁ and M₂ are equivalent iff they:
a | Have the same number of states and edges | Structural equality is NOT required! (N ≠ D, yet N ≡ D!)
b | Have the same number of final states | Irrelevant — state counts and final counts can differ completely.
*c | Accept the same language (same set of tokens/strings: L(M₁) = L(M₂)) | Correct! Token ≡ String in UGC NET wording.
explain: Both **NIELIT 2016 Scientist B** (`L(M₁) = L(M₂)`) and **UGC NET Jul 2018** (*"recognize the same set of tokens"*, where `Token ≡ String`) test this exact definition.
trap: Two automata with different state counts and shapes are still equivalent whenever they accept the exact same language.
```

### Q14 · NIELIT 2017 (Computational Power)

```quiz
q: What is the relation between DFA and NFA on the basis of computational power?
a | NFA > DFA | Non-determinism and ε-moves add convenience, NOT power!
b | DFA > NFA | Every DFA is already an NFA.
*c | Equal (DFA = NFA) | Correct! Main Theorem: Regular ↔ DFA ↔ NFA.
explain: Every DFA is trivially an NFA, and every NFA has an equivalent DFA via subset construction. Hence they recognize the exact same language class (regular languages).
trap: State-count efficiency (`k + 1` vs `2^k`) ≠ computational power!
```

```summary
Practice complete! Switch to the Short Note for rapid revision of Lecture 4.
```
