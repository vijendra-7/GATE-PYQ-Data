# 3B · Memory Interfacing & Expansion (Short Note)

Pins, RTN, decoders & interleaving on one page.

- **Active-low pins:** `CS̅ = 1` idle/high-Z; `(0,0,1)` Read; `(0,1,0)` Write; `(0,0,0)` never. Single `R/W̅`: `1` = Read, `0` = Write.
- **Shared bus rule:** at most **1** chip active (`N` chips → `N + 1` valid `CS̅` states).
- **RTN:** Read = `MBR ← <MAR>` · Write = `<MAR> ← MBR` · `MAR ← MBR` invalid.
- **Vertical expansion** (more rows): needs decoder. Active-low `CS̅` → **NAND**; Active-high `CS` → **AND**.
- **Horizontal expansion** (wider word): same address lines, **no decoder**, split data bus.
- **High-order (MSB select):** contiguous in chip. **Low-order (LSB select):** round-robin across chips (parallel/overlapped access).
