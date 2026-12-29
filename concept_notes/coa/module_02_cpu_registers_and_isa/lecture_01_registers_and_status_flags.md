## 1. CPU Registers & Bog-Standard Datapath

A **register** is fast internal storage inside the CPU: one flip-flop holds `1 bit`, so an `n`-bit register is a collection of `n` flip-flops.

```figure
id: cpu_register_datapath
caption: CPU internal registers, ALU, CU, and external memory bus datapath.
```

### Two Ways to Classify Registers

| Criterion | Categories |
| :--- | :--- |
| **Information Stored** | **Address Registers** (MAR, I/O AR, PC, SP) vs **Data/Instruction Registers** (MBR, I/O BR, IR, AC, Flags) |
| **Purpose / Task** | **General Purpose (GPR)** — flexible use vs **Special Purpose (SPR)** — fixed hardware role |

### The 9 Special-Purpose Registers

| Group | Registers |
| :--- | :--- |
| **Address Side** | 1. [[MAR]] · 2. I/O AR · 3. [[Program Counter]] (`PC`) · 4. [[Stack Pointer]] (`SP`) |
| **Data Side** | 5. [[MBR]] (`MDR`) · 6. I/O BR · 7. [[Instruction Register]] (`IR`) · 8. [[Accumulator]] (`AC`) · 9. [[Status Register]] (`PSW`) |

```summary
Inside the CPU live three core blocks: ALU (worker), CU (manager), and Registers (internal memory linked by internal buses).
```

## 2. PC, IR, SP, MAR, MBR & Accumulator

Each special-purpose register has a fixed wiring contract on the internal bus — notice which registers reach [[Main Memory]] directly and which do not.

```figure
id: register_transfer_fetch
caption: 4-step instruction fetch cycle through PC, MAR, Memory, MBR, and IR.
```

| SPR | Aliases / Role | Key Trap / Rule |
| :--- | :--- | :--- |
| [[MAR]] | Memory Address Register | Drives unidirectional [[Address Bus]] |
| [[MBR]] | `MDR` (holds Data or Inst) | Drives bidirectional [[Data Bus]] |
| [[Program Counter]] | `IAR` = `IP` · next inst addr | **Register + Counter** (self-increments, no ALU!) |
| [[Instruction Register]] | Current instruction → CU | Instruction enters `MBR` first, then `IR` |
| [[Stack Pointer]] | `TOS` addr of process stack | Stack itself lives in **RAM** |
| [[Accumulator]] | ALU result & operand | **No direct RAM link** (`MBR` mediates) |

```aside
label: Program vs Process.
A program sits on disk (e.g., Chrome.exe). Loaded into RAM with text / data / heap / stack sections, it becomes a running process: PC points into text, while SP points to TOS in stack.
```

```quiz
q: Why does the Program Counter NOT need the ALU to advance to the next sequential instruction?
a | Because IR stores the next instruction address automatically. | IR holds the current instruction being executed, not the next address.
*b | Because PC is a counter circuit that increments itself by a fixed constant (e.g., +4 bytes). | Correct! PC is both a register and a counter with a fixed counting sequence (+1 word or +4 in byte-addressable RAM).
c | Because main memory returns PC+1 on the unidirectional Address Bus. | The Address Bus is strictly unidirectional (CPU to Memory).
d | Because the Accumulator computes PC+1 during memory writes. | AC handles ALU operands and results, not sequential PC increments.
```

```summary
Even on byte-addressable memory with 4-byte instructions, PC simply steps by +4 (0, 4, 8, 12…) — never invoking the ALU.
```

## 3. Status Register & ALU Blindness Rule

The [[Status Register]] (also **Flag Register**, **PSR**, **PSW**, or **Status Word**) holds 1-bit metadata flags updated by the ALU about its latest result.

```figure
id: alu_status_flags_logic
caption: 8-bit ALU hardware driving V, Z, S, and C status flags (Mano Fig. 8-8).
```

```aside
label: #1 Golden Rule.
tone: warn
The ALU is just a worker — it does NOT know or care whether your bits are signed, unsigned, positive, negative, 1's comp, 2's comp, binary, or BCD! It simply adds bit patterns and sets flags mechanically. The CU / programmer interprets those flags.
```

### Common GATE Misconception

Suppose a 4-bit ALU adds two **unsigned** values: `0101 (5) + 1001 (9) = 1110 (14)`. The result MSB is `1`, so the ALU sets **[[Sign Flag]] `SF = 1`** even though the unsigned result (`14`) is positive!

```aside
label: Set vs Reset & Bit Order.
Set = make bit 1 · Reset / Clear = make bit 0. Flag strips shown as Z, S, C, AC, P, O are in teaching order — NOT physical x86 FLAGS register bit positions.
```

```summary
When a question specifies "two 2's complement numbers" vs "unsigned", the ALU's raw flag bits are identical — only your interpretation changes.
```

## 4. The 6 Status Flags & Verified Examples

| Flag | Set to `1` when… | Watch Out! |
| :--- | :--- | :--- |
| [[Zero Flag]] (`ZF`) | All result bits in `AC` are `0` | Carry-out ignored (`100h → 00h` ⇒ `ZF = 1`) |
| [[Sign Flag]] (`SF`/`N`) | Result MSB (`Fₙ₋₁`) is `1` | NOT "negative" — ALU ignores signedness |
| [[Carry Flag]] (`CF`) | End carry out of MSB (`Cₙ = 1`) | Detects **unsigned** overflow |
| [[Auxiliary Carry Flag]] (`AF`) | Carry out of bit 3 (**low nibble**) | Same rule for 8-, 16-, and 32-bit operands |
| [[Parity Flag]] (`PF`) | **Even** # of `1`s in **low 8 bits** | Zero (`0` ones) is even ⇒ **`PF = 1`**! |
| [[Overflow Flag]] (`OF`/`V`) | `Cₙ₋₁ ⊕ Cₙ = 1` (same sign in, flipped out) | Detects **2's comp** signed overflow |

```formula
OF\,(V) = C_{n-1} \oplus C_n
= (A_{\text{MSB}}=B_{\text{MSB}}=0 \land R_{\text{MSB}}=1) \lor (A_{\text{MSB}}=B_{\text{MSB}}=1 \land R_{\text{MSB}}=0)
```

### Verified Addition Examples

| Operation (width) | Result (Carry) | Z | S | C | AC | P | OF |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `43 + 94` (8b) | `1000 1001` (`0`) | 0 | 1 | 0 | **1** | 0 | 1 |
| `53 + 89` (8b) | `1000 1110` (`0`) | 0 | 1 | 0 | 0 | **1** | 1 |
| `80h + 80h` (8b) | `0000 0000` (`1`) | **1** | 0 | **1** | 0 | **1** | **1** |
| `FFFFh + FFFFh` (16b) | `FFFEh` (`1`) | 0 | **1** | **1** | **1** | 0 | 0 |

```aside
label: Slide Typo Catch.
tone: warn
The Parity Flag slide prints FFFE while the binary right below it is 1111 1111 1111 1101 (FFFD) — both have 7 ones in the low byte, so PF = 0 either way. Also, the Mano Fig. 8-8 text mentions only "negative numbers" for V, but overflow occurs for either two positives or two negatives leaving [-128, +127]. For 80h + 80h, PF = 1 because 0 is an even count of 1-bits (not simply "all bits are zero").
```

```summary
For FFFFh + FFFFh: −1 + (−1) = −2 fits inside 16-bit signed range, so OF = 0 even though CF = 1!
```

## 5. Which Instructions Update Flags?

Flags stay latched in their previous state until an instruction that **modifies** that flag executes.

| Instructions | Status Flags Affected |
| :--- | :--- |
| `ADD`, `SUB` | **All 6 flags** (`ZF, SF, CF, AF, PF, OF`) |
| `INC`, `DEC` | All flags **EXCEPT Carry Flag (`CF`)** |
| `MOV`, `XCHG`, `PUSH`, `POP` | **NONE** (all flags remain unchanged) |

### Step Trace · Initially `ZF = 0`

| Instruction | `ZF` | Why |
| :--- | :---: | :--- |
| `mov AL, 55H` | `0` | `MOV` ignores flags |
| `sub AL, 55H` | **`1`** | `55H − 55H = 0` ⇒ `ZF` set |
| `mov CX, 0` | **`1`** | `MOV` keeps old `ZF = 1`! |
| `inc CX` | `0` | Result `= 1 ≠ 0` ⇒ `ZF` cleared |

### Three Ways to Reach `ZF = 1`

- `mov AL, 0FH; add AL, F1H` → `100h → 00h` (`ZF = 1, CF = 1`)
- `mov AX, FFFFH; inc AX` → `0000h` (`ZF = 1`, **`CF` unchanged!**)
- `mov AX, 1; dec AX` → `0000h` (`ZF = 1`, **`CF` unchanged!**)

```quiz
q: Initially CF = 0. After mov AL, FFH; inc AL (8-bit), what are ZF and CF?
a | ZF = 1, CF = 1 | INC does not modify the Carry Flag!
*b | ZF = 1, CF = 0 | Correct! FFH + 1 wraps to 00H so ZF = 1, while CF stays 0.
c | ZF = 0, CF = 1 | Result wraps to 00H so ZF must be 1, and INC never sets CF.
d | ZF = 0, CF = 0 | INC updates ZF, so wrapping to zero sets ZF = 1.
```

```summary
Remember the 3-bucket rule: ADD/SUB update all 6 · INC/DEC skip CF · MOV/PUSH/POP/XCHG update none.
```

## 6. GATE IT 2008, ISRO 2013 & Overflow Drill

```aside
label: Read the flag order!
tone: warn
The three problems below ask for (CF, OF, SF), (OF, CF, ZF), and (V, C, Z) respectively — permuting the requested order is the #1 careless exam error.
```

```quiz
q: GATE IT 2008 Q15 — Add two 2's complement bytes 01001101 + 11101001. Status of (CF, OF, SF) respectively?
a | 1, 1, 0 | Different signs (+77 and −23) can never overflow! C₇ = 1, C₈ = 1 so OF = 0.
*b | 1, 0, 0 | Correct! Sum = 1 00110110 (+54). CF = 1, OF = 0, SF = 0 (also ZF = 0, AF = 1, PF = 1).
c | 0, 1, 0 | There is a carry out of MSB (CF = 1) and no overflow (OF = 0).
d | 1, 0, 1 | Result MSB is 0, so SF = 0.
```

```quiz
q: ISRO 2013-17 — Add 11000011 + 01001100 (2's complement). Values of (OF, CF, ZF) respectively?
a | 0, 1, 1 | Result is 00001111 (non-zero), so ZF = 0. (Slide option A also has a stray apostrophe.)
b | 1, 1, 0 | Inputs have opposite signs (−61 and +76) so OF = 0 (C₇ = 1, C₈ = 1).
c | 1, 0, 1 | Both OF and ZF are 0, and CF = 1.
*d | 0, 1, 0 | Correct! Sum = 1 00001111 (+15). OF = 0, CF = 1, ZF = 0 (also SF = 0, AF = 0, PF = 1).
```

```quiz
q: Practice Drill — Add 8-bit bytes 11001100 + 10001111. Values of (V, C, Z) respectively?
a | 0, 1, 0 | Two negatives (−52 and −113) sum to −165, wrapping to +91 (01011011), so V = 1!
b | 1, 0, 0 | There is a carry out of MSB (1 + 1 gives C₈ = 1).
*c | 1, 1, 0 | Correct! Sum = 1 01011011. C₇ = 0, C₈ = 1 gives V = 1, C = 1, Z = 0 (also SF = 0, AF = 1, PF = 0).
d | 1, 1, 1 | Result 01011011 is non-zero, so Z = 0.
```

```summary
Fast overflow shortcut: opposite input MSBs ⇒ OF = 0 immediately! Only check Cₙ₋₁ ⊕ Cₙ (or result sign) when both input MSBs match.
```
