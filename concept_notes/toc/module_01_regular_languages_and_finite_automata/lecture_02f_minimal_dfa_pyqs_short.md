# 2F · Minimal DFA PYQs (Cheat Sheet)

Every minimal state count, theorem & exam trap on one page.

| PYQ / Pattern | Minimal States / Ans |
| :--- | :--- |
| **CSE 2007 Q75** | **2** (drop unreachable `q₃`, merge `q₁≡q₂`) |
| **CSE 2011 Q42 (`a^(nk), k>0`)** | **`n + 1`** (B) |
| **CSE 2011 Q45** | **4** (A · merge `s ≡ t`) |
| **CSE 2017 S2 Q25 (`|w₁|=2, |w₂|≥3`)** | **8** (7 chain + 1 dead) |
| **CSE 2023 Q53 (no ≥3 ones)** | **4** (`≡` no substring `111`) |
| **CSE 2000 Q2.8 (unary 2-state)** | **4 possible:** `{ε}, a^even, a⁺, a^odd` |
| **CSE 2018 Q52 (Order of `L₁`)** | **`k = 2`** (`L₁² = L₁³ = 0*`) |
| **CSE 2021 S2 Q9 / 2015 S3 Q18** | **`mDFA(L) = mDFA(L̅)`** · C, B (5) |
| **CSE 1998 Q2.5 (last 2 equal)** | **5** (B) |
| **IT 2007 Q47 (parity grid)** | **D** (odd-length strings) |
| **CSE 2012 Q46 (missing arcs)** | **D** (shift 2-bit suffix, no `000`) |
| **CSE 2000 Q7 (no `00`, no `11`)** | **4** (alternating + dead) |
| **CSE 2008 Q49 (`Z × Y`)** | **A** (default `∩`; row S typo `P,Q`) |
