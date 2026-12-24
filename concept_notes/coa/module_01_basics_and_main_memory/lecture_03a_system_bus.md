## 1. Memory Matrix & System Bus

View main memory as a 2D grid — **rows** are addressable locations and **columns** are bits per location. A **[[System Bus]]** links CPU, Memory, and I/O.

```figure
id: system_bus_architecture
caption: Figure 1 — System bus connecting CPU, Main Memory, and I/O. 1 line carries 1 bit at any instant.
```

- **Shared electrical traces:** wires shared between CPU, Memory, and I/O devices.
- **Golden rule:** **1 bus line carries 1 bit** at any point of time.
- A system bus consists of three logical groups: **Address**, **Data**, and **Control** buses.

```summary
Bus width = number of parallel wires = bits transferred simultaneously.
```

## 2. Address, Data & Control Buses

Know both what each bus carries and its directionality — especially the subtle **[[Control Bus]]** rule.

| Bus | Carries | Direction |
| :--- | :--- | :--- |
| **Address Bus** | Address from CPU (selects *which location* & *which device*) | **Unidirectional** (CPU → Mem/I/O) |
| **Data Bus** | Data or instructions | **Bidirectional** |
| **Control Bus** | Control signals: Read, Write, Interrupt, Clock/timing | **Partly bidirectional*** |

```aside
label: *Control Bus trap.
tone: warn
The control bus as a group carries signals both ways, so it is often called bidirectional (or partly bidirectional). However, each individual control line is unidirectional — e.g., Read flows CPU → I/O, while Interrupt flows I/O → CPU.
```

```summary
Address = unidirectional · Data = bidirectional · Individual control line = unidirectional.
```

## 3. MAR & MBR (MDR) Sizing

Two special-purpose CPU registers interface directly with the Address and Data buses.

| Register | Connected To | Size Formula |
| :--- | :--- | :--- |
| **MAR** | Address Bus | `Size(MAR) = #address lines = A` |
| **MBR / MDR** | Data Bus (bidir.) | `Size(MBR) = #data lines = word size` |

- **Addressable units:** `2^A = N` (with `A` address lines).
- **24 address lines** → `2^24 = 16M` addressable locations.
- **512 MB [[Byte-Addressable]] RAM** → `512 MB = 2^9 × 2^20 = 2^29` bytes → `MAR = 29 bits`.
- **Wider data bus (larger [[MBR]])** fetches more bits per cycle → speeds up memory access.
- **Independent widths:** [[Address Bus]] width does **NOT** need to equal data bus width.

```summary
MAR size tracks memory locations (log₂ N); MBR size tracks bits transferred per access.
```

## 4. Quick Practice

Verify both directionality nuances and register sizing before moving to **3B - Memory Interfacing & Expansion**.

```quiz
q: Which statement about the Control Bus is most accurate?
a | Every individual control line is bidirectional | Individual lines like Read or Interrupt only carry signals in one direction.
*b | The bus overall is partly bidirectional, while each individual line is unidirectional | Correct! Overall the bus carries signals both ways, but each individual line is unidirectional (e.g., Read: CPU→I/O, Interrupt: I/O→CPU).
c | All control lines flow strictly from CPU to Memory/I/O | Interrupt signals flow from I/O devices toward the CPU, so not all lines are CPU → I/O.
```

```quiz
q: A byte-addressable system has 512 MB of RAM and a 32-bit data bus. What are the minimum sizes of MAR and MBR?
*a | MAR = 29 bits · MBR = 32 bits | Correct! 512 MB = 2^29 bytes → MAR = 29 bits; 32-bit data bus → MBR = 32 bits.
b | MAR = 32 bits · MBR = 32 bits | Remember MAR depends on #addressable locations (512M = 2^29), not data bus width.
c | MAR = 29 bits · MBR = 29 bits | MBR holds the data word from the data bus (32 bits), independent of address bits.
```

```summary
End of 3A. Switch to the Short Note for one-page revision.
```
