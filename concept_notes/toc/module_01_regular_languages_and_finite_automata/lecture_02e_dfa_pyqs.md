## 1. String Tracing & Complement Rule

**GATE IT 2006 · Q3:** Start state `s`, only final state `t`. Test `u = abbaba`, `v = bab`, `w = aabb`.

```figure
id: dfa_it_2006_q3
caption: GATE IT 2006 Q3 — Trace each string carefully from start state s.
```

```quiz
q: Which of the following statements is true?
a | Accepts u and v, rejects w | Trace v = bab: s —b→ t —a→ t —b→ s (non-final). So v is rejected!
b | Accepts each of u, v, and w | Both v = bab and w = aabb end in state s (non-final).
c | Rejects each of u, v, and w | Trace u = abbaba: s→p→p→p→s→t→t (final!).
*d | Accepts u, rejects v and w | Correct! u ends at t (accepted), while v and w end at s (rejected).
```

| String | State Path | Result |
| :--- | :--- | :--- |
| `u = abbaba` | `s→p→p→p→s→t→t` | **Accepted** |
| `v = bab` | `s→t→t→s` | **Rejected** |
| `w = aabb` | `s→p→s→t→s` | **Rejected** |

```aside
label: NIELIT 2017 (Complement Rule).
To complement any complete DFA (Q, Σ, δ, q₀, F), swap final and non-final states: replace F with Q − F. (Same works for minimal DFAs!)
```

## 2. Interchanging Final & Non-Final States

**GATE IT 2008 · Q32:** If final and non-final states below are swapped, which language over `{a, b}` is accepted by the **new [[DFA]]**?

```figure
id: dfa_it_2008_q32
caption: GATE IT 2008 Q32 — Original DFA before complementing final/non-final states.
```

```quiz
q: Which language is accepted after swapping final and non-final states?
*a | Strings that do not end with ab | Correct! Original DFA accepts strings ending with ab; swapping F ↔ Q−F accepts all strings NOT ending with ab.
b | Strings beginning with a or b | Eliminated! New DFA accepts ε, which does not begin with a or b.
c | Strings not containing substring ab | Eliminated! Counterexample 'baba' has substring ab, yet ends at state Q (now final → accepted).
d | Regex b*aa*(ba)*b* | Eliminated! Regex b*aa*(ba)*b* requires at least one 'a', so 'b' is not in it — but new DFA accepts 'b'!
```

```summary
2-method habit: Identify L (ending with ab) and complement it; double-check fast with counterexamples (ε, baba, b).
```

## 3. Identifying the DFA Language

**GATE CSE 2009 · Q41:** This DFA accepts the set of all strings over `{0, 1}` that…

```figure
id: dfa_cse_2009_q41
caption: GATE CSE 2009 Q41 — Watch the outgoing '1' arrow from the final state!
```

```quiz
q: What language does this DFA accept?
a | begin with either 0 or 1 | Eliminated! String '11' starts with 1 but stays in q₀ (rejected).
b | end with 0 | Eliminated! String '0' ends with 0 but stops at non-final q₁.
*c | end with 00 | Correct! q₀ = no trailing 0, q₁ = trailing '0', q₂ = trailing '00' (final). Any '1' resets to q₀.
d | contain substring 00 | Eliminated! Counterexample '1001' contains '00', yet the final '1' resets the DFA to q₀ (rejected).
```

```summary
Fast clue: a '1'-transition leaving the final state back to start rules out "contains substring" instantly.
```

## 4. Which DFA Accepts Strings Ending in 011?

**GATE CSE 2021 Set 1 · Q38 (2 Marks):** Compare the **final-state transitions** in all four DFAs for `L = {w ∈ {0,1}* | w ends with 011}`.

```figure
id: dfa_cse_2021_s1_q38
caption: GATE CSE 2021 Set 1 Q38 — Compare only the outgoing arrows from the accepting state.
```

```quiz
q: Which deterministic finite automaton accepts L?
a | Option A | Eliminated! On '1' from final state, A loops back to final — wrongly accepts '01111'.
b | Option B | Eliminated! B traps in final state on 0,1 — accepts '011000' (contains 011, not ends with 011).
c | Option C | Eliminated! On '1', C bounces between q₂ and final — accepts '01111' (actually ending with 011(11)*).
*d | Option D | Correct! After '011', seeing '0' gives suffix '0' (→ q₁) and seeing '1' gives suffix '111' (no match → q₀).
```

```aside
label: Exam shortcut.
All 4 DFAs match up to the final state — only check the outgoing 0 and 1 arrows from the final state!
```

## 5. Every 'a' Followed by ≥ 2 'b's (Official Trap)

**GATE CSE 2005 · Q53:** Which language does machine `M` recognize?

```figure
id: dfa_cse_2005_q53
caption: GATE CSE 2005 Q53 — Notice start state q₀ is NOT final!
```

```aside
label: No option is strictly exact!
tone: warn
Because q₀ is non-final, strings ε, b, bb, bbb are rejected! If q₀ were also marked final, B (every a followed by ≥ 2 b's) would be exact.
```

| Option | Counterexample |
| :--- | :--- |
| A. Exactly 2 `b`'s | `abbb` (accepted by `M`, `∉ A`) |
| B. At least 2 `b`'s | `bb` (`∈ B`, rejected by `M`) |
| C. Contains `abb` | `abba` (`∈ C`, rejected by `M`) |
| D. No `aa` | `bbb` (`∈ D`, rejected by `M`) |

```summary
Always test ε and b+ strings when checking "every a is followed by..." languages.
```

## 6. Counting Accepted Fixed-Length Strings

### Q1 · GATE CSE 2021 Set 2 · Q17 (NAT)

Number of strings of **length 8** accepted by this DFA?

```figure
id: dfa_cse_2021_s2_q17
caption: GATE CSE 2021 Set 2 Q17 — Every 3-bit prefix reaches the accepting self-loop!
```

Every 3-bit prefix (`000, 001, …, 111`) reaches the final self-looping state! So it accepts **all strings of length ≥ 3** (not minimal — 4 states suffice). Answer: **`2⁸ = 256`**.

### Q2 · GATE CSE 2003 · Q50

`S` = 7-bit binary strings where bits **1, 4, and 7 are `1`**: `1 _ _ 1 _ _ 1`. How many are accepted?

```figure
id: dfa_cse_2003_q50
caption: GATE CSE 2003 Q50 — Accepts all strings containing substring '001'.
```

```quiz
q: How many strings in S are accepted by M?
a | 1 | Under-counted — there are 2² = 4 strings with '001' in bits 2–4, plus 4 with '001' in bits 5–7.
b | 5 | Remember inclusion-exclusion: 4 + 4 − 1 = 7, not 5.
*c | 7 | Correct! Case 1 (1001__1): 4 strings. Case 2 (1__1001): 4 strings. Overlap (1001001): 1. Total = 4 + 4 − 1 = 7!
d | 8 | Double-counted 1001001! Subtract the 1 overlap: 4 + 4 − 1 = 7.
```

## 7. Modulo Product Grid & Construction

**GATE CSE 2004 · Q86:** Number of `1`'s and `0`'s in accepted strings are respectively…

```figure
id: dfa_cse_2004_q86
caption: GATE CSE 2004 Q86 — Horizontal cycle counts 1s mod 3; vertical toggle counts 0s mod 2.
```

```quiz
q: Accepted strings have #1s and #0s that are respectively:
*a | divisible by 3 and 2 | Correct! Horizontal cycles count 1s mod 3; vertical toggles count 0s mod 2. Final state is (0, 0).
b | odd and even | Counterexample: ε is accepted (0 ones, 0 zeros — even, not odd).
c | even and odd | Counterexample: ε is accepted (0 ones, 0 zeros).
d | divisible by 2 and 3 | Order matters! '100' is rejected (1 one, 2 zeros → state (1,0)), eliminating 'divisible by 2 and 3'.
```

```aside
label: GATE CSE 2001 · Q5 (Construction).
(A) Substring baab → 5-state mDFA (accepting trap on baab). (B) Odd #a & odd #b → 4-state parity grid (2×2).
```

```summary
End of 2E. Open the Short Note for the 1-page PYQ pattern cheat sheet.
```
