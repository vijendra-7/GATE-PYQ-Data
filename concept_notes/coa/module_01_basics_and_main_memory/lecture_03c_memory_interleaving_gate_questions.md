## 1. Horizontal & Vertical Expansion Recap

Quick check of chip wiring before tackling GATE PYQs.

- **Horizontal (`2K×4 → 2K×8`):** **2 chips**, `11` address lines unchanged, data split `D7..D4` & `D3..D0`, **no [[Decoder]]**.
- **Vertical (`4×32 → 32×32`, word-addr):** **8 chips** (`m0..m7`), `5` address lines (`A4..A0`), `3` select bits → **3×8 decoder**, `2` offset bits per chip.

| Module | High-Order (`A4 A3 A2`) | Low-Order (`A2 A1 A0`) |
| :--- | :--- | :--- |
| `m0` | `{0, 1, 2, 3}` | `{0, 8, 16, 24}` |
| `m1` | `{4, 5, 6, 7}` | `{1, 9, 17, 25}` |
| `m7` | `{28, 29, 30, 31}` | `{7, 15, 23, 31}` |

```summary
Active-low CS̅ pairs with NAND decoder; active-high CS pairs with AND decoder.
```

## 2. GATE 1991 & GATE 2023 (Q32)

```aside
label: GATE CSE 1991 · Q01(ii).
Consecutive words are stored in consecutive memory modules in low-order interleaving, and within the same module in high-order interleaving.
```

```quiz
q: GATE CSE 2023 · Q32: A 4 KB byte-addressable memory uses four 1 KB blocks with active-high CS (normal 2×4 decoder). Lines IA4, IA3 drive decoder inputs A1, A0; the other 10 lines (IA11..IA5, IA2..IA0) drive block Addr. Starting addresses (X1, X2, X3, X4)?
a | (0, 1024, 2048, 3072) | That would be high-order interleaving (IA11, IA10 wired to decoder). Here IA4, IA3 select the block!
b | (0, 1, 2, 3) | IA4, IA3 are bit weights 16 and 8 — not 1 and 2.
*c | (0, 8, 16, 24) | Correct! With all Addr bits = 0, setting (IA4, IA3) = 00, 01, 10, 11 gives 0, 8, 16, 24! (m0 holds 0–7, 32–39, …)
d | (0, 4, 8, 12) | Check the bit positions: IA3 has weight 2³ = 8, not 4.
```

```summary
Bit-weight shortcut: zero out the Addr lines and evaluate the decimal weights of the decoder lines (IA4=16, IA3=8 → 0, 8, 16, 24).
```

## 3. Designing M × N Using D × W Chips

Use these four exact formulas for combined (horizontal + vertical) memory expansion.

| Quantity | Formula |
| :--- | :--- |
| **Total #Chips** | `(M × N) / (D × W)` |
| **Horizontal chips / bank (#cols)** | `N / W` |
| **Vertical banks (#rows)** | `M / D` |
| **Decoder size** | `log₂(M / D) × (M / D)` |

- **`16×8 → 32×16`:** `4` chips (`2` horiz × `2` vert), `5` addr lines (`A4` → `1×2` decoder feeding each row pair).
- **Morris Mano 2-21 (`128×8 → 4096×16`):** `64` chips (`2` horiz × `32` vert), `12` addr lines (`5` lines → `5×32` decoder), `16` data lines.

```summary
Always split expansion cleanly into horizontal (N / W chips per bank) × vertical (M / D banks).
```

## 4. 1G × 32 Memory from 32M × 16 Chips

[[Word-Addressable]] design — five classic exam sub-questions solved step by step.

| Sub-question | Calculation | Answer |
| :--- | :--- | :--- |
| (a) Total chips | `(2³⁰ × 32) / (2²⁵ × 16)` | **`64` chips** |
| (b) Chips / bank | `32 / 16` | **`2` chips** |
| (c) #Banks | `1G / 32M = 2³⁰ / 2²⁵` | **`32` banks** |
| (d) Total addr bits | `log₂(1G) = log₂(2³⁰)` | **`30` bits** |
| (e) Low-order split | `log₂(32) = 5` LSBs | **`A4..A0` bank · `A29..A5` chip** |

```summary
With low-order interleaving, the rightmost 5 bits select the bank; the leftmost 25 bits select the word inside each chip.
```

## 5. GATE CSE 2009 · Q7 / ISRO 2015-3

```quiz
q: How many 32K × 1 RAM chips are needed to provide a memory capacity of 256K bytes?
a | 8 | Trap! 256K / 32K = 8 only if each chip held 1 BYTE per location. A 32K×1 chip holds 1 BIT per location!
b | 32 | Check units: 256K bytes = 256K × 8 bits. Divide by 32K × 1 bit.
*c | 64 | Correct! (256K × 8 bits) / (32K × 1 bit) = 8 × 8 = 64 chips!
d | 128 | Too high — double-check 256 / 32 = 8, times 8 bits/byte = 64.
```

```aside
label: Unit trap alert.
tone: warn
Always convert both numerator and denominator to bits when a question mixes bytes (target capacity) with bits (chip width like ×1 or ×4).
```

```summary
Total chips = (256K × 8 bits) / (32K × 1 bit) = 64 chips.
```

## 6. Address Map: 4K×8 → 32K×16

**16 chips** (`2` horiz × `8` vert) · **15 addr lines** (`A14..A0`) · **3×8 [[Active-Low Control|active-low]] decoder**.

| Row | High-Order (`A14..A12`) | Low-Order (`A2..A0`) |
| :--- | :--- | :--- |
| `0` | `0000 – 0FFF` | `0000, 0008, …, 7FF8` |
| `1` | `1000 – 1FFF` | `0001, 0009, …, 7FF9` |
| `2` | `2000 – 2FFF` | `0002, 000A, …, 7FFA` |
| `…` | `…` | `…` |
| `7` | `7000 – 7FFF` | `0007, 000F, …, 7FFF` |

```summary
End of 3C. Open the Short Note to keep every formula & PYQ trap on one quick sheet.
```
