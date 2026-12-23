# Main Memory & Addressability

Every memory, bus, decoder formula & GATE result on one page.

| Concept | Formula / Rule |
| :--- | :--- |
| Memory Chip `2ᵏ × x` | `2ᵏ` cells · `k` addr bits · `2ᵏ · x` bits |
| Default addressability | **Byte-addressable** (`1` cell = `8` bits) |
| Address Bus (MAR) | Unidirectional · `log₂(#locations)` |
| Data Bus (MBR) | Bidirectional · cell / word width |
| Decoder | `k × 2ᵏ` (inputs + outputs = `k + 2ᵏ`) |
| Powers of 2 | `K=2¹⁰ · M=2²⁰ · G=2³⁰ · T=2⁴⁰` |

### GATE PYQ Recap
- **GATE 2016 Q09:** `4 GB`, `2`-byte word → `2³² / 2 = 2³¹` → **`31` addr bits**.
- **GATE 2020 Q20:** `1 KB` byte-addr decoder → `m = 10, n = 1024` → **`1034`**.
- Always check **B** (Byte) vs **b** (bit)!
