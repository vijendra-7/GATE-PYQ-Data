# 6B · Non-Regular Languages (Short Note)

Fooling-set proofs, disguised regular traps, substring-balance table & 6 GATE PYQs on one page.

- **Fooling Set Proof:** Infinite `S` with `∀ x ≠ y ∈ S, ∃ z` separating `xz, yz` w.r.t. `L` ⇒ **Non-Regular**.
- **Finite Languages:** Always regular (`{aⁿbⁿ | n < 1000}`, `{aⁿbⁿcⁿ | n < 3}`, `{0ᵐ1ⁿ | 0 ≤ m ≤ n ≤ 10000}`).
- **Same-Letter Concat:** `aⁿaⁿ = (aa)*`, `1ⁿ1ⁿ = (11)*` (**Regular**).
- **Dummy Variable Trap:** `{aⁿ}·{bⁿ} = a*b* ≠ {aⁿbⁿ}` (**GATE 2014 S2 Q15: A**).
- **Shrink `w` to len 1:** `{wxwᴿ | |w|, |x| > 0} = a(a+b)⁺a + b(a+b)⁺b` (**GATE 2015 S2 Q51: A**).
- **Unary Gaps:** `0²ⁱ = (00)*` (Reg) · `0ⁱ²`, `a^(2ⁿ)`, `a^(n!)`, `0ᵖ` prime (**Non-Reg**).
- **Unary Palindromes:** `a*` (Reg over `{a}`, **Non-Reg** over `{0, 1}`).
- **`Σ = {0, 1}` Substrings:** `#01 = #10`, `#011 = #110`, `#110 ≥ #011`, `#0 = #01` (**Reg**) · `#0 = #1`, `#00 = #11`, `#010 = #101`, `#000 ≥ #111` (**Non-Reg**).
- **Add Symbol `2`:** `#01 = #10` and `#011 = #110` flip to **Non-Reg** (`#0 = #01` stays `(1 + 2 + 01)*`).
- **GATE PYQs:** `2008 Q53=A` · `2014 S2 Q15=A` · `2015 S2 Q51=A` · `2001 Q2.6=D` · `2014 S2 Q36=A` · `IT 2008 Q35=D`.
- **Slide Typos Caught:** P26 `#( ≥ #(` → `#( ≥ #)` · P75 `0ⁿ1ⁿ` → `0ᵐ1ⁿ` · P87 `"factorial"` → *powers of 2* · P142 `1Σ*0` → **`1Σ*1`**.
