## 1. Unreachable Removal & a^(nk)

**GATE CSE 2007 · Q75:** Minimum states equivalent to this FSA?

```figure
id: mdfa_cse_2007_q75
caption: GATE CSE 2007 Q75 — State q₃ is unreachable; q₁ and q₂ are equivalent finals.
```

State `q₃` is **unreachable** (drop it). Remaining finals `q₁ ≡ q₂` merge into one [[Accepting State]] → accepts strings containing `'a'` → **B. `2` states**.

### GATE CSE 2011 · Q42

```quiz
q: L = {a^(nk) | k > 0, n positive integer constant} over {a}. Minimal DFA states?
a | k + 1 | k varies over 1, 2, 3… — the number of states must depend only on the constant n!
*b | n + 1 | Correct! For n=2: {a², a⁴, …} needs 3 states (q₀→q₁→q₂, q₂→q₁). Since ε is rejected, it needs n + 1 states!
c | 2^(n+1) | No exponential blowup needed — just count mod n plus the non-final start state ε.
```

```summary
Always drop unreachable states first; when ε is excluded from multiples of n, mDFA needs n + 1 states.
```

## 2. Minimizing to a Unique Minimal DFA

**GATE CSE 2011 · Q45:** Find the [[Minimal DFA]] equivalent to `D` (over `{a, b}`).

```figure
id: mdfa_cse_2011_q45
caption: GATE CSE 2011 Q45 — Both s and t are accepting trap states on a, b.
```

| Pair | Result | Witness |
| :--- | :--- | :--- |
| `s` vs `t` | **Equivalent (merge!)** | Both accepting trap states on `a, b` |
| `p` vs `q` | Distinguishable | `ba` (`p→F, q→NF`) |
| `p, q` vs `r` | Distinguishable | `a` (`p,q→F, r→NF`) |

```summary
Answer: A (4 states, unique). L(D) = strings starting with a or ba. Other options had 3 states, 2 finals, or accepted 'b'.
```

## 3. Minimal-State NAT Drills

### Q1 · GATE CSE 2017 Set 2 · Q25

Minimal [[DFA]] states for `L = {w₁ a w₂ | |w₁| = 2, |w₂| ≥ 3}` over `{a, b}`?

- Translation: **3rd symbol must be `'a'`** and total length `≥ 6` (`a, b` fill positions 1–2; `'a'` required at position 3 — `'b'` goes to **[[Dead State]]**; then 3 more symbols to reach the accepting self-loop).
- Path: `q₀ → q₁ → q₂ → q₃ → q₄ → q₅ → q₆(F)` + `dead` = **`8` states**.

### Q2 · GATE CSE 2023 · Q53 (2 Marks)

Minimal DFA states for `L = {w ∈ {0,1}* | w does not contain three or more consecutive 1's}`?

```aside
label: Redundant phrasing!
tone: warn
"three or more consecutive 1's" is identical to "substring 111"!
```

Build mDFA for containing `111` (`4` states: `ε, 1, 11, 111(F)`) and complement it → **`4` states**.

```summary
Complement trick makes "not containing substring w" instantaneous — count states for "containing w".
```

## 4. 2-State Unary mDFAs & Language Order

```aside
label: GATE CSE 2000 · Q2.8 (4 possible languages).
tone: warn
For Σ = {a}, a 2-state minimal DFA must have both states reachable — one final, one non-final. Exactly 4 languages qualify: {ε}, {a^(even)}, a⁺, and {a^(odd)}. None of the single "must be..." options hold!
```

### GATE CSE 2018 · Q52 (NAT, 2 Marks)

Order of `L` = smallest `k` such that `L^k = L^(k+1)`. Find the order of `L₁` below:

```figure
id: mdfa_cse_2018_q52
caption: GATE CSE 2018 Q52 — Accepts ε and every odd-length string of 0s.
```

| Power | Language |
| :--- | :--- |
| `L₁⁰` | `{ε}` |
| `L₁¹` | `{ε, 0, 000, 0⁵, …} = {ε, 0^odd}` |
| `L₁²` | `L₁ · L₁ = {ε, 0^odd, 0^even} = 0*` |
| `L₁³` | `0* · L₁ = 0* = L₁² ✓` |

```summary
Answer: k = 2. Once L^k reaches 0* and ε ∈ L, every higher power stays 0*.
```

## 5. Complement Preserves Minimal State Count

```aside
label: Key Theorem.
For any regular language L, #states(mDFA(L)) = #states(mDFA(L̅)) always!
```

```quiz
q: GATE CSE 2021 Set 2 · Q9: If minimal DFA for L ⊆ {0,1}* has k states, which must also have k states?
a | L − {01} | Counterexample: L = {01} has 4 states, while L − {01} = ∅ has only 1 state!
b | L ∪ {01} | Counterexample: L = ∅ has 1 state, while L ∪ {01} = {01} has 4 states!
*c | {0,1}* − L | Correct! {0,1}* − L is the exact complement L̅, which always has the same minimal DFA state count k.
d | L · L | Counterexample: L = {0} has 3 states, while L · L = {00} has 4 states!
```

```summary
GATE CSE 2015 Set 3 · Q18: L = Σ*0011Σ* has 5 states (ε, 0, 00, 001, 0011) → complement L̅ also has 5 states (B)!
```

## 6. Last Two Same & 4-State Parity DFA

**GATE CSE 1998 · Q2.5:** Binary strings whose **last two symbols are equal** (`Σ*(00 + 11)`). States: `ε`, ends `0`, ends `1`, ends `00(F)`, ends `11(F)` → **B. `5` states**.

### GATE IT 2007 · Q47

Start `S₀`, finals `S₁, S₃`. Which language does this DFA recognize?

```figure
id: mdfa_it_2007_q47
caption: GATE IT 2007 Q47 — Horizontal transitions toggle x-parity; vertical toggle y-parity.
```

```quiz
q: What language does this DFA recognize?
a | All strings of x and y | Counterexample: xy and yy end at non-final states (rejected).
b | (even x, even y) OR (odd x, odd y) | That matches S₀ (even, even) and S₂ (odd, odd) — the NON-final states!
c | Equal number of x and y | Equal #x and #y is not regular — no DFA can recognize it!
*d | (even x, odd y) OR (odd x, even y) | Correct! S₁ = (odd x, even y), S₃ = (even x, odd y) — i.e., all odd-length strings! (Minimal DFA needs only 2 states.)
```

## 7. Completing a Partial DFA (Table Question)

**GATE CSE 2012 · Q46:** Every substring of 3 symbols has **at most two `0`s** — i.e., **no substring `000`**! Dead state = `q`. Find the 4 missing arcs:

| State | `00` | `01` | `10` | `11` | `q` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `00` | — | `1` | — | — | `?` |
| `01` | — | — | — | `?` | — |
| `10` | `?` | — | — | — | — |
| `11` | — | — | `?` | — | — |

```quiz
q: Select the 4 missing arcs to complete the partial DFA.
a | (00→01: 0, 01→11: 1, 10→00: 0, 11→10: 0) | From state 00 on '0' we get '000' — must go to dead state q, not 01!
b | (00→q: 0, 01→01: 1, 10→11: 0, 11→10: 0) | Check row 01: last two symbols of '011' are '11', not '01'!
*d | (00→q: 0, 01→11: 1, 10→00: 0, 11→10: 0) | Correct (Option D)! Shift window by 1 bit: 00+0→q(dead), 01+1→11, 10+0→00, 11+0→10. (Minimal DFA has 4 states.)
```

## 8. Alternating Bits & Product Automaton

**GATE CSE 2000 · Q7:** Strings containing **neither `00` nor `11`** = alternating bits (`ε, 0, 1, 01, 10, …`). Track only the last symbol: `ε(F)`, last `0(F)`, last `1(F)`, `dead` → **`4` states**.

### GATE CSE 2008 · Q49 (`Z × Y`)

When no operation is specified, [[Product Automaton]] defaults to **intersection (∩)**. State map: `P=(Z₁,Y₁)`, `Q=(Z₁,Y₂)`, `R=(Z₂,Y₂)` [final], `S=(Z₂,Y₁)`.

| `Z × Y` | `a` | `b` |
| :--- | :---: | :---: |
| `→ P (1,1)` | `S` | `R` |
| `Q (1,2)` | `R` | `S` |
| `R(F) (2,2)` | `Q` | `P` |
| `S (2,1)` | **`P*`** | **`Q*`** |

```aside
label: *Official typo alert.
tone: warn
Best answer is Option A, though the printed table swapped row S as (Q, P) instead of the exact (P, Q).
```

```summary
End of 2F. Open the Short Note for the complete Minimal-DFA state-count cheat sheet.
```
