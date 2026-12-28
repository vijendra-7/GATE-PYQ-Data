# M2 L1 · Registers & Status Flags (Short Note)

All 9 special-purpose registers, 6 ALU status flags, instruction update rules & PYQs on one page.

- **Flag Formulas:** `OF (V) = Cₙ₋₁ ⊕ Cₙ` · `CF = Cₙ` · `SF = Fₙ₋₁` · `ZF = (F == 0)` · `AF = C₄` · `PF = even(ones in low 8b)`.
- **Address SPRs:** `MAR` (A-Bus), `I/O AR`, `PC` (`= IAR = IP`, self-incrementing), `SP` (`TOS` in RAM).
- **Data SPRs:** `MBR`/`MDR` (D-Bus), `I/O BR`, `IR` (current inst), `AC` (via `MBR` only), `PSW`/`FR`.
- **ALU Blindness:** ALU ignores signed / unsigned / 2's comp / BCD — CU & programmer interpret flags.
- **AF & PF Scope:** `AF` = low **4 bits** carry · `PF` = low **8 bits** even parity (`0` ones ⇒ `PF = 1`).
- **Flag Updates:** `ADD/SUB` = all 6 · `INC/DEC` = all except `CF` · `MOV/PUSH/POP/XCHG` = none.
- **`80h + 80h` (8b):** `00h (C=1)` → `Z=1, S=0, C=1, A=0, P=1, O=1`.
- **`FFFFh + FFFFh` (16b):** `FFFEh (C=1)` → `Z=0, S=1, C=1, A=1, P=0, O=0`.
- **GATE IT 2008 Q15:** `01001101 + 11101001` · `(CF, OF, SF)` = **B (`1, 0, 0`)**.
- **ISRO 2013-17:** `11000011 + 01001100` · `(OF, CF, ZF)` = **D (`0, 1, 0`)**.
- **Overflow Drill:** `11001100 + 10001111` · `(V, C, Z)` = **`1, 1, 0`**.
- **Exam Trap:** Opposite input MSBs ⇒ `OF = 0` immediately; always double-check requested flag order!
