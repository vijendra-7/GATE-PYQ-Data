# Overview of COA

Core architecture, von Neumann model, execution flow, and boot steps on one page.

- **Architecture** (design): ISA, instruction/data format, addressing modes, ALU, datapath, CU.
- **Organization** (implementation): memory hierarchy, pipelining, I/O organization.
- **Stored-program (von Neumann):** instructions + data stored together in main memory (idea: Turing; published: von Neumann).
- **Execution:** `hello.c` → Compiler → `hello.exe` (Disk) → Loader → Process in RAM (`Text, Data, Stack, Heap`) → CPU.
- **I/O Interface:** sync speed · decode address · buffer data.
- **RAM** (volatile, R/W) vs **ROM** (non-volatile, Read-only, stores **BIOS**).
- **Boot:** Power On → **POST** → init drivers → bootstrap loader loads OS into RAM.
