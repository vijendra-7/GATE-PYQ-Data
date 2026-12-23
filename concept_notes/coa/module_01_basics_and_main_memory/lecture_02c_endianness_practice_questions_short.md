# Endianness Practice Cheat Sheet

Every classic exam result & shortcut on one page.

- **Same on BE & LE:** `0x00000000`, `0xFFFFFFFF` (`−1`), or any byte palindrome `0xMNNM`.
- **C strings / char arrays:** exact index order on both systems (`"xyz" → 78 79 7A 00`).
- **ISRO 2020-5 (2×2B int array):** BE `12 34 56 78` → LE **`34 12 78 56`**.
- **`−73` (32-bit 2's comp):** `0xFFFFFFB7` (BE: `FF FF FF B7`; don't confuse with 1's comp `B6`!).
- **GATE 2021 Q44 (2B unsigned `LE = 0xAB`):** `LE − BE = 255(A − B)` → `+255` gives **`0x6665` & `0x0100`**.
