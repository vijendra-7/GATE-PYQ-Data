## 1. Equivalence & Subset Construction (NFA → DFA)

Two automata are **equivalent** iff **`L(M₁) = L(M₂)`** (*structural equality is NOT required: `N ≠ D`, yet `N ≡ D`*). By the **Main Theorem**: **`Regular ↔ DFA ↔ NFA`**.

**Algorithm aliases:** *Mimicry Algorithm ≡ Subset Construction ≡ Powerset Construction*.
Each [[DFA]] state represents a **subset `S ⊆ Q`** of [[NFA]] states (`|P(Q)| = 2^n`).

- **DFA → NFA:** do nothing (every DFA is already an NFA).
- **Initial state:** `ε-closure(q₀)` (reflexive & transitive — follows multi-hop `ε` chains).
- **Transition on `a`:** follow all `a`-edges from `q ∈ S`, then take **`ε-closure`**. *(Works because `S` is already `ε`-closed!)*
- **[[Dead State]]:** if result is `∅`, add trap state `∅` looping on all `a ∈ Σ`.
- **[[Accepting State|Accepting states]]:** any subset `S` with **`S ∩ F ≠ ∅`**.

```summary
Exam tip: if GATE asks for a minimal DFA, skip subset construction — identify L(N) and build the minimal DFA directly!
```

## 2. Worked Conversions (`aba`, Sipser 1.16(a) & 1.16(b))

```figure
id: nfa_to_dfa_aba
caption: 'Ending with aba' — collapses to 4 reachable states out of 2⁴ = 16, matching the direct minimal DFA (prefixes: ε, a, ab, aba).
```

- **Sipser 1.16(a) (no `ε`-moves):** `{1}*` (`a→{1,2}`, `b→{2}`), `{2}` (`a→∅`, `b→{1}`), `{1,2}*` (`a,b→{1,2}`), **`∅`** (dead loop `a,b`).
- **Sipser 1.16(b) (with `ε`-moves):** Watch **initial `ε-closure({1}) = {1,2}`** AND **post-move `ε-closure`** (`{2,3} —a→ {1,2}`).

```figure
id: eps_nfa_to_dfa_sipser
caption: Sipser 1.16(b) — Both {1,2} and {1,2,3} contain accept state 1 (accepting). Watch out: {2,3} is NON-accepting!
```

```aside
label: Slide visual caveats to note.
tone: warn
(1) In Sipser 1.16(b), `{2,3}` contains NO accept state (`1 ∉ {2,3}`), so it is **NON-accepting** (single circle).
(2) For `λ`-NFA `q₀ —a→ q₁ —λ→ q₂ —λ→ q₀` (`λ ≡ ε`), `q₁`/`q₂` must be final to yield `L(N) = a⁺` (2-state DFA: `{q₀} —a→ {q₀,q₁,q₂}*`).
```

## 3. Minimal vs Non-Minimal DFA Bounds

| Machine (equiv to `n`-state NFA) | Uniqueness | State-Count Bound |
| :--- | :---: | :--- |
| Subset-construction DFA | — | `≤ 2^n` reachable states |
| **Unique [[Minimal DFA]]** | **Unique** | **`k ≤ 2^n` (always!)** |
| **Non-minimal equiv DFA** | Not unique | **NO upper bound** (pad w/ [[Unreachable State]]s!) |

- **Exponential separation:** For *"`k`-th symbol from right is `a`"*, minimal NFA = `k + 1` (`= n`), minimal DFA = **`2^k = 2^{n−1} = ½·2^n`** ("almost `2^n`"; `k = 10` → `11` vs `1024`).
- **Exact `2^n` padding trick:** If `n = 3` and minimal DFA has `5` states, add **`3` unreachable states** → equivalent DFA with *exact* **`8 = 2³`** states!

## 4. Key Equivalence & Bound PYQs

```quiz
q: GATE CSE 2018 Q6 / IT 2008 Q6: An NFA has n states; its minimal equivalent DFA has k states. Which is NECESSARILY true?
a | k ≥ n | Counterexample: k can be smaller than n (e.g., unreachable or redundant states in the NFA).
b | k = 2^n | GATE 1987 Q2j trap! 'Always 2^n' is FALSE — it is 'AT MOST 2^n'.
c | k ≤ n² | Counterexample: 'k-th from right is a' grows exponentially (2^(n−1)), beating n²!
*d | k ≤ 2^n | Correct! Subset construction gives an equivalent DFA with ≤ 2^n states, and minimizing can only reduce or preserve that count.
explain: Subset construction outputs an equivalent DFA `D` with at most `|P(Q)| = 2^n` reachable states. Minimizing `D` yields the unique minimal DFA with `k ≤ |Q_D| ≤ 2^n`. (Same result answers **GATE CSE 2001 Q1.6**: max states = `2^N`, noting the original exam typo *"at least"* meant *"at most"*.)
trap: Never confuse `k ≤ 2^n` (minimal DFA) with `k = 2^n` (FALSE — GATE 1987 Q2j!).
```

```quiz
q: UGC NET Dec 2012 Q44: An NFA has |Q| states. What is the maximum number of states in an equivalent (minimal?) finite automaton?
*a | 2^{|Q|} (official key — assumes 'minimal DFA') | Correct under the intended 'minimal DFA' reading — though strictly, without 'minimal', NO max exists!
b | 2^{|Q|} − 1 | Do not subtract 1: the dead state ∅ can be reachable, so up to 2^{|Q|} states are possible.
c | 2|Q| | Exponential, not linear.
explain: The prompt accidentally omits *"minimal"*. Under the exam's intended meaning (*minimal DFA*), the maximum is `2^{|Q|}`. Strictly speaking, for an arbitrary **non-minimal DFA**, you can add any number of unreachable states — so **no maximum exists**!
trap: Always check whether the question includes the word **`minimal`**!
```

```quiz
q: Given a 3-state NFA: (a) ∃ equiv DFA with 20 states? (b) ∃ equiv minimal DFA with 20 states?
*a | (a) True · (b) False | Correct! (a) TRUE — add unreachable states to reach 20; (b) FALSE — minimal DFA is unique and has ≤ 2³ = 8 states!
b | (a) False · (b) False | Without 'minimal', you can pad with unreachable states to hit 20 (or > 2^n, or exact 2^n)!
explain: (a) A non-minimal DFA is **not unique** — pad with unreachable states to hit any count ≥ `m` (e.g., 20, `> 2^n`, or exact `2^n`). (b) The **minimal DFA is unique** and satisfies `k ≤ 2³ = 8 < 20`.
trap: Pair this with **NIELIT 2016** (`M₁ ≡ M₂ ⇔ L(M₁) = L(M₂)`), **UGC NET Jul 2018** (*"same set of tokens"*, `Token ≡ String`), and **NIELIT 2017** (`DFA = NFA` in power).
```

```summary
End of Lecture 4. Master all 14 PYQs & traces in the Practice deck, then open the Short Note.
```
