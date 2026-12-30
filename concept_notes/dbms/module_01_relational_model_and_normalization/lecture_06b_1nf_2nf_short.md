# 6B · 1NF & 2NF (Short Note)

Every rule, quantifier trap & proof on one page.

- **1NF:** Atomic domains *(trivial in RM; `CS0012` fails if queries slice dept code!)*.
- **2NF Check:** 1. Find **ALL CKs** (Prime vs NP) · 2. Any `(Y ⊂neq CK) → NP`? Yes ⇒ NOT 2NF.
- **Sufficient Conditions:** **C1:** `NP = ∅` · **C2:** All CKs singleton *(converse FALSE!)*.
- **Common Myth:** `B → C` itself is **Full**; it makes `AB → C` **Partial** (when CK = `AB`).
- **Prime Partial FDs:** **ALLOWED** in 2NF (Codd P90: `{ABC, DE, ABE}`; P69: `{AB, BC, CD}`).
- **5 T/F Quantifiers:** Only **"ALL NP fully dep on ALL CKs"** is TRUE! *(Superkey trap fails on `AB→CD, C→D`.)*
- **Attr-Type Edges:** `NP → NP` ✓ · `P → P` ✓ · `(Y⊂CK) → P` ✓ · **`(Y⊂CK) → NP` ✗** · **`NP → P` IMPOSSIBLE!**
- **NP → P Proof:** `A→B`, CK `XB` ⇒ `XA → XB` (SK) ⇒ some CK `⊆ XA` hits `A` (contradiction).
