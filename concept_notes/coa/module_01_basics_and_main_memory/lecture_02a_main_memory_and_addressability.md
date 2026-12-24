## 1. Main Memory Representation

[[Main Memory]] is an array of equal-sized storage cells, each uniquely identified by a binary address from `0` to `2ᵏ − 1`.

`Memory Chip = (# of locations) × (cell capacity in bits)`

For **`2ᵏ × x bits`**: **Address space** = `2ᵏ` · **Address bits** = `k` · **Total size** = `2ᵏ · x` bits.

| Unit / Prefix | Power of 2 | Case Watch |
| :--- | :--- | :--- |
| `1K` (Kilo) | `2¹⁰ = 1,024` | **B** = Byte (`8` bits) |
| `1M` (Mega) | `2²⁰` | **b** = bit (`1` bit) |
| `1G` (Giga) / `1T` | `2³⁰ / 2⁴⁰` | **`64K × 8`** = `64K` cells × `8` bits |

```summary
Cell size x is fixed at manufacturing time; log₂(#cells) gives the address bit width.
```

## 2. Byte vs Word Addressable Memory

A **word** is a CPU property — the fixed number of bits processed in one go (typically 16, 32, or 64 bits).

| Byte-Addressable (Default) | Word-Addressable |
| :--- | :--- |
| 1 cell = **1 Byte (`8` bits)** | 1 cell = **1 Word** (CPU word length) |
| Every byte gets a unique address | Every word gets a unique address |
| Ex: `64K × 8` chip (`16`-bit addr) | Ex: `64K × 16` chip for `16`-bit CPU |
| 32-bit word addresses: `0, 4, 8, …` | 32-bit word addresses: `0, 1, 2, …` |

```aside
label: Exam default.
If a question does not specify addressability, always assume byte-addressable memory.
```

```summary
Changing from word-addressable to byte-addressable multiplies the # of addressable locations (adds address lines).
```

## 3. System Bus, MAR/MBR & Decoder

Every line on the [[System Bus]] carries **1 bit** at a time — bus width determines how much moves in one cycle.

```figure
id: memory_decoder_bus
caption: Figure 1 — A k × 2ᵏ decoder turns a k-bit address from MAR into one active cell line; data flows bidirectionally via MBR.
```

| Bus | Direction | Width |
| :--- | :--- | :--- |
| **Address Bus** | Unidirectional (CPU → MM) | `k = log₂(#locations)` |
| **Data Bus** | Bidirectional (CPU ↔ MM) | word / cell size (`x`) |
| **Control Bus** | Partly bidirectional | R/W, clock, etc. |

```summary
MAR drives the address bus into a k × 2ᵏ decoder; MBR buffers the data bus.
```

## 4. Address & Data Line Drill (Q1–Q3)

Master the core calculation patterns straight from the lecture.

```quiz
q: Q1: How many address lines and data lines are required for a 16M × 32 memory system?
*a | 24 address, 32 data | Correct! 16M = 2⁴ × 2²⁰ = 2²⁴ locations ⇒ 24 address lines; 32 bits per location ⇒ 32 data lines.
b | 20 address, 32 data | 16M is 2²⁴ (not 2²⁰), and data lines equal cell width (32).
c | 32 address, 24 data | 32 is the cell width (data lines), while 16M = 2²⁴ gives 24 address lines.
```

```quiz
q: Q2: A word-addressable system has 32-bit (4-byte) words and 24 address lines. What is the maximum memory size?
a | 16 MB | 16 MB forgets to multiply the 2²⁴ = 16M locations by 4 bytes per word!
*b | 64 MB | Correct! 2²⁴ locations × 4 Bytes/location = 2²⁶ Bytes = 64 MB.
c | 256 MB | 256 MB multiplies by 16 instead of 4 bytes.
```

```quiz
q: Q3: How many data lines are required for the system in Q2?
a | 24 | 24 is the number of address lines, not data lines.
b | 26 | 26 would be address lines if byte-addressable.
*c | 32 | Correct! Each word is 32 bits wide, so 32 data lines are required.
```

```summary
Address lines = log₂(#locations). Data lines = cell/word width in bits.
```

## 5. Addressability Conversions (Q4–Q5)

Watch how changing the addressable unit changes address lines or total bits.

```quiz
q: Q4: If the 64 MB memory from Q2 were instead byte-addressable, how many address lines would it need?
a | 24 | 24 only addresses 16M locations — not enough for 64M bytes.
*b | 26 | Correct! 64 MB = 2⁶ × 2²⁰ = 2²⁶ byte locations ⇒ 26 address lines.
c | 28 | 28 would address 256 MB.
```

```quiz
q: Q5: A memory uses 22-bit addressing and each location stores 3 bits. Total storage in bits?
a | 64 Mbits | 2²² = 4M locations; multiplying by 3 bits gives 12 Mbits, not 64 Mbits.
*b | 12 Mbits | Correct! 2²² × 3 bits = 4M × 3 bits = 12 Mbits.
c | 88 bits | 22 bits gives 2²² = 4M locations, NOT 22 locations!
```

```summary
Always convert total memory into #locations of the given cell size first!
```

## 6. GATE 2016 Q09 & GATE 2020 Q20

Exact previous-year numerical problems solved directly in the lecture.

```quiz
q: GATE CSE 2016 Set 1 · Q09: A processor supports max memory of 4 GB, word-addressable with 1 word = 2 Bytes. Minimum address bus size (bits)?
a | 32 bits | 32 bits is for byte-addressable 4 GB. Here each location is 2 Bytes!
*b | 31 bits | Correct! 4 GB / 2 B = 2³² / 2 = 2³¹ locations ⇒ 31 address bits.
c | 30 bits | 30 bits would mean 4-byte words (1G locations).
```

```quiz
q: GATE CSE 2020 · Q20: A decoder has m input lines and n output lines to address a byte-addressable 1 KB RAM. Minimum value of m + n?
a | 1024 | Remember a decoder is m × 2ᵐ: 1 KB = 2¹⁰ locations ⇒ m = 10, n = 1024.
*b | 1034 | Correct! 1 KB = 2¹⁰ bytes ⇒ m = 10 inputs, n = 2¹⁰ = 1024 outputs ⇒ m + n = 1034!
c | 1032 | Watch capital B (Byte) vs lowercase b (bit): 1 KB = 2¹⁰ bytes = 1024 locations.
```

```summary
End of Lecture 2A. Switch to the Short Note for rapid formula recall.
```
