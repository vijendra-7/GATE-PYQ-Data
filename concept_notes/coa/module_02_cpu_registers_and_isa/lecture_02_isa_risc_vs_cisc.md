## 1. What is an Instruction Set Architecture?

The **[[ISA]]** is the boundary between software (assembly programmer / compiler) and hardware — defining the *permissible* instructions and architecturally visible state.

| Architecture (`ISA`) | Organization (`Implementation`) |
| :--- | :--- |
| Conceptual design / blueprint (*what*) | Physical hardware realization (*how*) |
| Ops, operand count, registers, encoding | Clock cycles, latency, power, fast/slow units |

### The 5 Categories Describing an ISA

1. **Supported operations:** `ADD, SUB, MUL, AND, CMP, LOAD, STORE, JMP`
2. **Explicit operand count:** `0, 1, 2, or 3` named operands per instruction
3. **Operand location:** registers, accumulator, stack, or [[Main Memory]]
4. **Addressing modes:** register, immediate, indirect, relative, etc.
5. **Operand & instruction sizes:** byte (8b), half-word (16b), word (32b), double (64b)

```quiz
q: Cornell CS3410 iClicker — Which is NOT considered part of the ISA?
a | There is a control delay slot. | Delay slots change visible instruction behavior — part of the ISA.
b | The number of inputs each instruction can have. | Explicit operand count is Category 2 of the ISA.
c | Load-use stalls will not be detected by the processor. | Software/compiler must schedule around undetected hazards — part of the contract.
*d | The number of cycles it takes to execute a multiply. | Correct! Cycle count (timing, latency, speed) is microarchitecture/implementation, NOT ISA.
e | Each instruction is encoded in 32 bits. | Instruction encoding bit-width is Category 5 of the ISA.
```

```summary
House analogy: ISA = blueprint; Organization = how it's built, how fast it runs, and how much power it consumes.
```

## 2. Stack ISA & Accumulator ISA

Early computers saved instruction bits by making one or both ALU operands **implicit** (hardwired location known to the CPU).

```figure
id: isa_five_classes
caption: Five ISA architecture classes grouped by where ALU operands live.
```

### 1. [[Stack ISA]] (0-Address ALU · LIFO)

- **ALU ops (0-addr):** `ADD, SUB, MUL` pop the top two items from the stack in RAM and push the result back (**3 RAM accesses** for `ADD` alone!).
- **Data transfer (1-addr):** `PUSH A` (`[TOS] ← Mem[A]`), `POP C` (`Mem[C] ← [TOS]`).
- **Order trap:** For `op1 − op2`, push `op1` first, then `op2` on top (`TOS`).

### 2. [[Accumulator ISA]] (1-Address ALU)

- **ALU ops (1-addr):** `ADD loc1` means `AC ← AC + Mem[loc1]` (**1 RAM access**).
- **Data transfer (1-addr):** `LOAD X` (`AC ← Mem[X]`), `STORE Z` (`Mem[Z] ← AC`).
- **#1 Trap:** `ADD 200` adds **`Mem[200]`** to `AC` — *NOT* the literal number `200`!

```aside
label: Slide Notes (IBM 360 & AC Slip).
Historically, IBM System/360 was primarily Register–Memory (with some memory–memory string ops), even though one evolution table groups it under Memory–Memory. In the Accumulator trace for C = A + B, [C] ← AC correctly stores 25 into C (ignore the handwritten slip 15 under AC).
```

```summary
PUSH A uses the memory address A — its action is [TOS] ← [A] (copies the contents stored at A).
```

## 3. Reg–Mem, Mem–Mem & Load–Store (GPR ISAs)

Modern CPUs provide **8 to 32+ GPRs** inside the processor. Every operand is explicitly named — classified by which instructions may touch [[Main Memory]].

| GPR Subtype | ALU Example | Semantics & Data Transfer |
| :--- | :--- | :--- |
| [[Register-Memory ISA]] | `ADD R, loc` | `R ← R + Mem[loc]` (2-addr; 1 RAM read). `LOAD R, loc` / `STORE loc, R`. Used by **x86**. |
| [[Memory-Memory ISA]] | `ADD A, B, C` / `ADD A, B` | All operands in RAM (no implicit op). Classic **[[CISC]]**. 3 RAM accesses (3-addr). |
| [[Load-Store Architecture]] | `ADD R1, R2, R3` | **Reg–Reg:** ALU ops never touch RAM (`0` mem access)! *Only* `LOAD` & `STORE` access memory. Modern **[[RISC]]**. |

```aside
label: Operand-Order Watch.
tone: warn
Notice one comparison slide writes LOAD R1, A; ADD R1, B; STORE R1, C — that is Register–Memory (NOT pure Load–Store!), and it flips operand order on STORE (source first). Always read the question's convention (dst, src vs src, dst)!
```

```summary
In a Load–Store Architecture, keeping temporary values in fast CPU registers avoids expensive RAM clock cycles inside ALU instructions.
```

## 4. Comparing All 5 ISAs on Real Code

```figure
id: isa_operand_spectrum
caption: Tradeoff spectrum from 0-address to 3-address instruction formats.
```

### Task 1 · `C = A + B` (`A, B, C` in RAM)

| ISA | Assembly Code | #Inst | Data Acc.* |
| :--- | :--- | :---: | :---: |
| Stack | `PUSH A; PUSH B; ADD; POP C` | `4` | `6` (`9`*) |
| Accumulator | `LOAD A; ADD B; STORE C` | `3` | `3` |
| Reg–Mem | `LOAD R1,A; ADD R1,B; STORE C,R1` | `3` | `3` |
| Mem–Mem | `ADD C, A, B` | **`1`** | `3` |
| Reg–Reg | `LOAD R1,A; LOAD R2,B; ADD R3,R1,R2; STORE C,R3` | `4` | `3` |

*\*Note: `ADD` on Stack = 3 RAM accesses (2 pop + 1 push). If the stack lives unbuffered in RAM, each `PUSH`/`POP` touches both the variable and the stack (total 9 data accesses).*

### Task 2 · Register Reuse Wins! (`A = B + C; D = B − E;`)

All 5 variables live in main memory.

| ISA | Assembly | #Inst | Data RAM |
| :--- | :--- | :---: | :---: |
| Mem–Mem ([[CISC]]) | `ADD A,B,C; SUB D,B,E` | **`2`** | `6` |
| Reg–Reg ([[RISC]]) | `LOAD R1,B; LOAD R2,C; ADD R3,R1,R2; STORE A,R3; LOAD R4,E; SUB R5,R1,R4; STORE D,R5` | `7` | **`5`** |

```summary
Space winner: Mem–Mem (2 insts vs 7). Time winner: Reg–Reg (5 RAM accesses vs 6) because B stays cached in R1!
```

## 5. CISC vs RISC Architectures

In **1977**, 1 MB DRAM cost ~$5,000 (inflation-adjusted) → save code size (**[[CISC]]**). By **1994**, 1 MB cost ~$6 → optimize speed & compilers (**[[RISC]]**).

```figure
id: cisc_vs_risc_flow
caption: CISC single complex instruction vs RISC four simple load-store instructions for Mem[2] ← Mem[2] × Mem[5].
```

| Property | CISC | RISC |
| :--- | :--- | :--- |
| **Primary Goal** | Minimize **code size** (`#inst`) | Minimize **execution time** |
| **Emphasis** | **Hardware** (complex CPU) | **Software** (smart compiler) |
| **ISA Class** | Memory–Memory | Register–Register (Load–Store) |
| **`LOAD` / `STORE`** | Built into ALU instructions | Independent instructions |
| **Formats / Sizes** | Multiple sizes & formats | Fixed set, few formats |
| **Registers** | Fewer registers | More registers |
| **Addr Modes** | More addressing modes | Fewer addressing modes |
| **Control** | Extensive microprogramming | Hardwired / compiler-complex |
| **Cycles / Pipelining** | Multi-clock · **Hard to pipeline** | ~1 cycle · **Easy to pipeline** |

```aside
label: Slide Typo Catches.
tone: warn
Two slides contain minor typos: "Reduced Set Instruction Set Architecture" (duplicate "Set" — properly Reduced Instruction Set Computer) and "CSIS" (typo for CISC). Also compare operand order carefully: PROD C A B (destination first) vs Stanford's 2-address PROD A, B.
```

```summary
Even though RISC writes 4 instructions instead of 1 (MUL 2,2,5), uniform 1-cycle instructions make pipelining dramatically simpler!
```

## 6. CPU Performance Equation & Rapid Drills

The **[[CPU Performance Equation]]** explains the exact tug-of-war between [[CISC]] and [[RISC]].

```formula
\frac{\text{Time}}{\text{Program}} = \frac{\text{Time}}{\text{Cycle}} \times \frac{\text{Cycles}}{\text{Instruction}} \times \frac{\text{Instructions}}{\text{Program}}
```

| Approach | Minimizes | Sacrifices |
| :--- | :--- | :--- |
| **CISC** | **Instructions / Program (`IC`)** | Cycles / Instruction (`CPI ↑`) |
| **RISC** | **Cycles / Instruction (`CPI ≈ 1`)** | Instructions / Program (`IC ↑`) |

```quiz
q: In the CPU Performance Equation, which factor does a RISC architecture directly try to minimize (even if another rises)?
a | Instructions per Program (IC) | CISC minimizes IC (fewer lines of assembly) using complex instructions.
*b | Cycles per Instruction (CPI) | Correct! RISC uses simple single-cycle instructions to drive CPI toward 1 (and enable pipelining), even though IC rises.
c | Program RAM capacity (bytes) | RISC actually uses more RAM for instructions because code size is larger.
d | Number of CPU registers | RISC devotes more transistors to more registers so operands stay inside the CPU.
```

```quiz
q: Which bundle correctly describes a RISC processor?
a | Mem–Mem ISA · fewer registers · LOAD/STORE embedded in ALU ops | All three properties belong to CISC.
b | Reg–Reg ISA · more registers · emphasis on hardware | Close, but emphasis on hardware is CISC — RISC emphasizes software/compiler.
*c | Reg–Reg ISA · more registers · independent LOAD/STORE · emphasis on software | Exact RISC match! Independent LOAD/STORE, many GPRs, compiler does heavy optimization.
d | Variable instruction sizes · extensive microprogramming · easy pipelining | Variable sizes and microprogramming are CISC, making pipelining hard.
```

```quiz
q: For A = B + C; D = B − E; (all variables in RAM), how many data memory accesses do Mem–Mem (CISC) and Reg–Reg (RISC) need respectively?
*a | 6 and 5 | Correct! Mem–Mem runs two 3-addr ops (3 + 3 = 6); Reg–Reg loads B once into R1 and reuses it (B, C, A, E, D = 5)!
b | 5 and 6 | Reversed — register reuse lets RISC perform fewer RAM accesses.
c | 6 and 6 | RISC avoids reloading B by keeping it in R1.
d | 2 and 7 | 2 and 7 are instruction counts, not data memory accesses!
```

```summary
Modern Intel x86 (outwardly CISC) internally cracks complex instructions into simple RISC-like micro-ops to capture pipelining speed!
```
