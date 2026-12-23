# 3C · Interleaving & Expansion PYQs (Short Note)

Formulas & exam traps on one page.

- **`D×W → M×N`:** `#Chips = (M×N)/(D×W)` · `Cols = N/W` · `Rows/Banks = M/D` · `Decoder = log₂(M/D) × (M/D)`.
- **GATE 1991:** consecutive words → consecutive modules in **low-order**; same module in **high-order**.
- **GATE 2023 Q32:** `IA4, IA3` to active-high `2×4` decoder → starting addrs **`(0, 8, 16, 24)`**.
- **`1G×32` from `32M×16`:** `64` chips, `2`/bank, `32` banks, `30` addr bits (low-order: `A4..A0` bank, `A29..A5` chip).
- **GATE 2009 / ISRO 2015:** `32K×1` for `256 KB` → convert to bits! `(256K×8)/(32K×1) = 64` chips.
- **`4K×8 → 32K×16`:** `16` chips, `3×8` active-low decoder. High-order Row 0: `0000–0FFF`; Low-order Row 0: `0000, 0008, …, 7FF8`.
