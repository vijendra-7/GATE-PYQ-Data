# M2 L2 · ISA: RISC vs CISC (Short Note)

All 5 ISA classes, `C = A + B` & register-reuse counts, CISC vs RISC matrix & Performance Equation on one page.

- **Formula:** `Time / Program = (Time / Cycle) × CPI × IC` · **CISC ↓ `IC`** · **RISC ↓ `CPI` (≈ 1)**.
- **ISA vs Org:** ISA = blueprint (ops, count, modes, encoding) · **Cycles/speed = Organization, NOT ISA!**
- **Stack (0-addr):** `ADD` = 0 explicit ops, 3 RAM acc (in RAM stack) · `op1 − op2`: `op2` sits on `TOS`.
- **Accumulator (1-addr):** `ADD 200` means **`AC + Mem[200]`** *(NOT literal `200`!)*.
- **Reg–Mem (2-addr):** `ADD R, loc` → 1 reg + 1 RAM (Intel x86, IBM 360/370).
- **Mem–Mem (CISC):** All operands in RAM · fewest instructions · high `CPI`.
- **Reg–Reg (RISC):** **Load–Store:** ONLY `LOAD/STORE` touch RAM · ALU ops = `0` RAM accesses.
- **`A = B + C; D = B − E`:** Mem–Mem = **2 inst, 6 RAM** · Reg–Reg = **7 inst, 5 RAM** *(reuses `B` in `R1`)*.
- **CISC vs RISC:** CISC = HW-heavy, microprog, var sizes, few regs, hard pipeline · RISC = SW-heavy, compiler, fixed, more regs, easy pipeline.
- **Cornell iClicker:** NOT part of ISA = **# cycles to multiply** (Opt **D**).
- **History Trigger:** 1 MB DRAM dropped from ~$5,000 (1977) → ~$6 (1994), shifting focus to RISC + optimizing compilers.
