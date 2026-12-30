## Practice Deck — Lecture 5B: FA to Regular Expressions

14 conversions, equivalence checks, template drills, and GATE CSE 2022 Q2 — with full step-by-step explanations.

### Q1 · All 7 Equivalent Forms of `(x + y)*`

```quiz
q: For ANY regular expressions x and y, which expression is NOT always equivalent to (x + y)*?
a | (x* + y)* | Equivalent — contains x (from x*) and y.
b | (x + yx*)* | Equivalent — contains x and y (= y·ε).
c | x*(yx*)* | Equivalent — unfolds by #y to (x + y)*.
*d | x* + y* | Correct! x* + y* rejects 'xy' and 'yx' (no interleaving!).
explain: By the redundancy principle, `(x*+y)*`, `x*(x+y)*`, `(x+yx*)*`, `(x*y*)*`, `x*(yx*)*`, and `(x*y)*x*` all equal `(x+y)*`. Only `x* + y*` forbids mixing `x` and `y`!
trap: Works not just for single symbols `a, b`, but for **arbitrary REs `x, y`**.
```

### Q2 · Tile Membership (`(a + bb)*` & `(aa + bb)*`)

```quiz
q: Which string is accepted by (a + bb)* AND which by (aa + bb)*?
a | (bab) and (aaaa) | bab has an isolated 'b' — rejected by (a + bb)*!
*b | (bbaaaabba) and (aaaaaabb) | Correct! (bb)(a)(a)(a)(a)(bb)(a) and (aa)(aa)(aa)(bb) both tile cleanly!
c | (bbb) and (abab) | bbb has an odd b-run; abab has odd runs of both a and b!
explain: `(a + bb)*` splits `bbaaaabba` into `(bb)(a)(a)(a)(a)(bb)(a)`. `(aa + bb)*` splits `aaaaaabb` into `(aa)(aa)(aa)(bb)`. Both accept cleanly!
trap: Every maximal `b`-run in `(a + bb)*` must have **even** length; in `(aa + bb)*`, *both* `a`-runs and `b`-runs must have even length!
```

### Q3 · Non-Identities & Non-Commutativity

```quiz
q: Which identity is TRUE for all regular expressions r, s, a, b?
a | r + ε = r | False — for r = ab, ab + ε contains ε while ab does not!
b | ba* = a*b | False — concat is NOT commutative ('ba' ∈ L(ba*), but 'ba' ∉ L(a*b)!).
*c | aa* + ba* = (a + b)a* | Correct! Right-factoring a* is valid (right distributivity!).
d | rr = r | False — for r = a, {aa} ≠ {a}.
explain: Only **union (`+`)** is commutative. Concatenation distributes on both sides: `R₁(R₂ + R₃) = R₁R₂ + R₁R₃` and `(R₁ + R₂)R₃ = R₁R₃ + R₂R₃`, so `aa* + ba* = (a + b)a*`.
trap: Never slide `a*` left past `b` — `ba* ≠ a*b`!
```

### Q4 · Factoring Common Prefix (`ε` Trap)

```quiz
q: FA has 1(start) —0→ 2* —1→ 3* —1→ 4*. Which RE is exact?
a | 0(1 + 11) | Drops the string '0' (from L(2))!
*b | 0 + 01 + 011 = 0(ε + 1 + 11) | Correct! Factoring '0' out of '0' leaves ε!
c | 01* | Accepts '0111', which is NOT accepted!
explain: `L = L(2) ∪ L(3) ∪ L(4) = {0} ∪ {01} ∪ {011}`. Factoring out the common prefix `0` leaves `ε + 1 + 11`, giving **`0(ε + 1 + 11)`**.
trap: Dropping `ε` when factoring a prefix is one of the most common GATE mistakes!
```

### Q5 · Multiple Self-Loops Trap

```quiz
q: Single start+final state has three self-loops labeled r, s, and t. What is its RE?
a | r* + s* + t* | Misses alternating strings like 'rs' and 'st'!
*b | (r + s + t)* | Correct! Union first, then star ONCE.
c | r*s*t* | Forces all r's before all s's before all t's!
explain: Every return trip can pick `r`, `s`, or `t` in *any* order, any number of times → **`(r + s + t)*`**.
trap: Never write `r* + s* + t*` for parallel self-loops!
```

### Q6 · Unary 3-Cycle (`Σ = {1}`)

```quiz
q: FA has q₀(start) —1→ q₁ —1→ q₂ —1→ q₃*(final) —1→ q₁. What is L(q₃)?
a | (111)* | Wrong — q₀ is non-final, so ε is NOT accepted!
*b | 111(111)* = (111)⁺ | Correct! Reach q₃ via 111, then repeat the 3-edge cycle q₃→q₁→q₂→q₃!
c | 1(111)* | First path from q₀ to q₃ uses THREE 1s, not one!
explain: Initial path `q₀→q₁→q₂→q₃` = `111`. Return cycle `q₃→q₁→q₂→q₃` = `111`. Combining: **`111(111)* = (111)⁺`** (positive multiples of 3).
trap: Always check whether `ε` belongs in `L` before picking `*` vs `⁺`!
```

### Q7 · Dead Suffix & Trap Pruning

```quiz
q: FA has s(start) —E→ t*(loop F) —G→ u (non-final). What is the exact RE?
a | EF*G | u is non-final and has no path back to t*!
*b | EF* | Correct! Prune dead suffix state u completely.
c | EF*G* | G doesn't loop, and u isn't accepting!
explain: `L = L(t)`. Since `u` has no path back to `t`, deleting `u` leaves `s —E→ t*(loop F)` → **`EF*`**.
trap: Same rule applies to a trap state `B` with `A —a→ C*, A —b→ B(loop a,b), C —a→ B`: `L(C) = {a}`!
```

### Q8 · Multi-Final Target-Dependent Pruning

```quiz
q: Start 0 —a→ 1* —b→ 2* —b→ 3*(loop b), and 2 —c→ 4 —b→ 5*. What is L?
*a | a + ab + abbb* + abcb | Correct! L(1)∪L(2)∪L(3)∪L(5).
b | a + ab + abb* + abcb | For L(3), need 'ab' to reach 2, then 'b' to reach 3, then 'b*' → abbb* (= abb⁺)!
c | a + ab + abbb* + abc | State 4 is non-final — must include the final 'b' edge to 5*!
explain: Compute `L(q)` separately for each final state: `L(1) = a`, `L(2) = ab`, `L(3) = abbb*`, `L(5) = abcb`. Take their union!
trap: Don't permanently delete state `3` or `4` while computing `L(1)` — only prune *for the current target state*.
```

### Q9 · Path-Completeness When Deleting `r`

```quiz
q: FA has q(start) —a→ r —b→ f*, and f* —c→ r. After deleting r, what is the RE?
a | ab | Forgot the return loop f → r → f!
*b | ab(cb)* | Correct! Path q→r→f gives 'ab'; loop f→r→f gives self-loop 'cb'!
c | a(cb)*b | Wrong — produces 'acbb', NOT 'abcb'!
explain: When removing `r`, handle **every** `(in → r, r → out)` pair:
1. `q → r → f`: direct edge `ab`.
2. `f → r → f`: self-loop `cb` on `f*`.
Result: **`ab(cb)*`** (also equals `a(bc)*b` by shifting!).
trap: Most students catch `q→r→f` and forget `f→r→f`!
```

### Q10 · 3-State NFA Elimination (`A, B, C`)

```quiz
q: NFA has A(start) —a→ B(loop b), A —b→ C*(loop a,b), B —a→ C*. What is the RE?
a | (b + aba)(a + b)* | Forgot B's self-loop b*!
*b | (b + ab*a)(a + b)* | Correct! Eliminating B adds parallel edge ab*a beside b; C loops (a+b)*.
c | (b + ab*a)(a* + b*) | Self-loop a, b on C is (a + b)*, NOT a* + b*!
explain: Delete `B` → adds edge `A —ab*a→ C`. Merge with `A —b→ C` → `b + ab*a`. Append `C`'s self-loop `(a + b)*` → **`(b + ab*a)(a + b)*`**.
trap: Two traps in one question: don't drop `b*`, and don't turn loop `a, b` into `a* + b*`!
```

### Q11 · Start = Final 3-State Elimination

```quiz
q: FA has A*(start+final) —a→ B —b→ A*, A* —b→ C —a→ A*, C —b→ B. After deleting C then B, what is the RE?
*a | (ba + ab + bbb)* | Correct! Delete C → loop ba & edge A—bb→B; delete B → loop (a+bb)b = ab+bbb!
b | (ba)* + (ab)* + (bbb)* | Wrong! Combine all self-loops on A* inside ONE star!
c | (ba + ab)* | Forgot path A —b→ C —b→ B —b→ A (= bbb)!
explain: Step 1 (delete `C`): `A→C→A` adds loop **`ba`**; `A→C→B` adds edge **`bb`** parallel to `a` (`A —(a+bb)→ B`). Step 2 (delete `B`): `A→B→A` adds loop **`(a+bb)b = ab + bbb`**. Step 3: combine loops on `A*` → **`(ba + ab + bbb)*`**.
trap: Always verify arrow direction (`C —b→ B`, not `B → C`)!
```

### Q12 · Template 1 (`A—0→B*, B—1→A` & General)

```quiz
q: Which pair matches Template 1 (q₁ loop r₁, q₁ —r₂→ q_f* loop r₄, q_f —r₃→ q₁) AND its special case A —0→ B*, B —1→ A?
*a | (r₁ + r₂r₄*r₃)* r₂r₄*  and  (01)*0 ≡ 0(10)* | Correct! Idea 1 and shifting rule!
b | r₁*r₂ (r₄ + r₃r₁*r₂)*  and  (01)* | Missing the final '0' to reach B*!
c | (r₁ + r₂r₃)* r₂  and  0(10)* | Dropped r₄* completely!
explain: **Idea 1:** `(r₁ + r₂r₄*r₃)* r₂r₄*`. **Idea 2:** `r₁*r₂ (r₄ + r₃r₁*r₂)*`. Plugging `r₁ = r₄ = ∅`, `r₂ = 0`, `r₃ = 1` gives `(01)*0 ≡ 0(10)*`.
trap: Both Idea 1 and Idea 2 are always equivalent!
```

### Q13 · Template 2 (Middle State `q₂` Elimination)

```quiz
q: Removing middle state q₂ (loop e) with edges q₁—a→q₂, q₂—d→q₁, q₂—b→q₃*, q₃—c→q₂ yields which 4 direct edges?
*a | q₁→q₁: ae*d · q₁→q₃: ae*b · q₃→q₃: ce*b · q₃→q₁: ce*d | Correct! Every (in, out) pair through e*!
b | q₁→q₁: ae*d · q₁→q₃: ae*b · q₃→q₃: ce*d · q₃→q₁: ce*d | Trap! q₃→q₃ exits via b (ce*b), NOT d!
c | q₁→q₁: ad · q₁→q₃: ab · q₃→q₃: cb · q₃→q₁: cd | Forgot q₂'s self-loop e*!
explain: Trace all 4 `(in → q₂, q₂ → out)` paths through `e*`:
- `q₁ → q₂ → q₁`: `ae*d`
- `q₁ → q₂ → q₃`: `ae*b`
- `q₃ → q₂ → q₃`: **`ce*b`**
- `q₃ → q₂ → q₁`: `ce*d`
Then plug directly into Template 1!
trap: Some printed slides accidentally write `ce*d` for the `q₃` self-loop — always trace `(q₃→q₂→q₃)` yourself!
```

### Q14 · GATE CSE 2022 Q2

```quiz
q: Start P (non-final), finals Q (loop b) & R (loop a); edges P—a→Q, Q—b→P, P—b→R, R—a→P. Which RE accepts L?
a | ab*bab* + ba*aba* | Rejects single-letter 'a' and 'b' (accepted at Q and R).
b | (ab*b)*ab* + (ba*a)*ba* | Cannot switch sides — rejects 'abbaa' (P→Q→P→R→R→R) and 'abbbbaa'.
c | (ab*b + ba*a)*(a* + b*) | Accepts ε (from a* + b*), yet start state P is non-final!
*d | (ba*a + ab*b)*(ab* + ba*) | Correct! L(P) = (ab*b + ba*a)*, then exit via (ab* + ba*)!
explain: **Method 1 (State Elimination):** `L = L(Q) ∪ L(R) = L(P)(ab* + ba*)`. Deleting `Q` and `R` creates self-loops `ab*b` and `ba*a` on `P`, so `L(P) = (ab*b + ba*a)*`. By union commutativity, `(ba*a + ab*b)*(ab* + ba*)` = **D**!
**Method 2 (Elimination):** `A` misses `a, b`; `B` misses `abbaa`; `C` wrongly accepts `ε`.
trap: Check the full 5-transition trace for `abbaa`: `P —a→ Q —b→ P —b→ R —a→ R —a→ R` (length 5!).
```

```summary
Practice complete! Switch to the Short Note for last-minute revision of Lecture 5B.
```
