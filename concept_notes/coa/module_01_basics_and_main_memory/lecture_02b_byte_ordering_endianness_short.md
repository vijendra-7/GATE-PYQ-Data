# Byte Ordering & Endianness

Core rules, tradeoffs & traps on one page.

- **Big-Endian:** MSB at lowest addr · LSB at highest (Sun, PowerPC, Networks).
- **Little-Endian:** LSB at lowest addr · MSB at highest (x86, AMD64, ARM default).
- **CPU property** (not memory); **bit order inside a byte** never changes.
- **Golden rule:** applies ONLY to **multi-byte primitives** — NOT `char`, strings, array order, or struct field order.
- **Tradeoff:** LE faster for byte-serial **add**; BE faster for **compare**.
- **Matters only when:** inspecting bytes (`char*` on `int`) or sharing data across machines/networks.
