## 1. Architecture vs Organization

COA covers how a computer **operates**, is **designed**, and is **built** — split into two clear layers.

| Computer Architecture | Computer Organization |
| :--- | :--- |
| **Design** of functional units (what it does) | **Implementation** & interconnection (how it's built) |
| Instruction Set, Format & Addressing Modes | Memory Hierarchy (Cache / RAM / Disk) |
| Data Format, ALU, Datapath & Control Unit | Pipelining & I/O Organization |

```aside
label: Machine instruction.
A binary sequence combining opcode (operation like ADD, SUB, LOAD, STORE) + operand — e.g., an 8-bit instruction 0011 | 1101.
```

```summary
Architecture defines what machine code the CPU understands; Organization builds the hardware to run it fast.
```

## 2. Stored-Program (von Neumann) Concept

Before 1948, changing a computer's task meant **rewiring hardware**. Modern computers store programs right beside data in memory.

```figure
id: von_neumann_arch
caption: Figure 1 — The von Neumann (stored-program) model stores both instructions and data together inside main memory.
```

- **Key idea:** introduced by **Alan Turing**, published by **John von Neumann**.
- **Program** = sequence of instructions + data related to those instructions.
- A programmable computer supports primitive ops (`ADD, SUB, LOAD, STORE`) to build complex tasks like multiplication.

```summary
Instructions and data share the same main memory — making computers general-purpose and reprogrammable.
```

## 3. How a Program Executes

From C source code on disk to live instructions running inside the CPU.

- **01. Source Code** (`hello.c`) → translated by **Compiler** into executable (`hello.exe`) on Secondary Storage.
- **02. OS / Loader** copies the executable into **[[Main Memory]]** as a **Process**.
- **03. Process Layout:** `Text` (instructions), `Data` (static/globals), `Stack`, `Heap`.
- **04. CPU Execution:** starts at the entry point of the process's `Text` segment and executes sequentially via the clock.

```summary
CPU acts as the supervisor; Main Memory, Secondary Storage, and I/O act as subordinates via the System Bus.
```

## 4. I/O Devices & I/O Interface

Input devices deliver data from user → CPU; output devices send results from CPU → user.

```aside
label: Why an I/O Interface?
Peripherals never talk to the CPU directly — every I/O device connects through an I/O Interface.
```

- **1. Speed synchronization:** bridges fast CPU clock with slow I/O devices.
- **2. Address decoding:** monitors I/O bus address lines and activates the target device.
- **3. Data buffering:** temporarily holds data moving over the [[Data Bus]].

```quiz
q: Which of the following is NOT a function of the I/O Interface?
a | Synchronizing operating speed of CPU & I/O | Speed synchronization between CPU and slow peripherals is a core job of the I/O interface.
b | Decoding device addresses on the I/O bus | The interface holds an address decoder to activate the right device on the I/O bus.
*c | Compiling source code into machine instructions | Correct! Compiling high-level code into machine code is done by software (the compiler), not the I/O interface.
```

```summary
Sync speed · Decode address · Buffer data.
```

## 5. RAM, ROM & BIOS Boot Process

Main memory holds binary instructions & data in two distinct technologies.

| Type | Volatility | Access & Role |
| :--- | :--- | :--- |
| **RAM** | Volatile | Read + Write · holds active OS & processes |
| **ROM** | Non-volatile | Read only · stores **BIOS** |

### Boot Sequence After Power-On

- **1. POST (Power-On Self Test):** BIOS checks hardware components are present & functioning.
- **2. Init drivers:** initializes device drivers, interrupt handlers, and processor.
- **3. Bootstrap loader:** locates the boot disk and loads the **OS into RAM**.

```summary
End of Lecture 1. Switch to the Short Note for rapid recall.
```
