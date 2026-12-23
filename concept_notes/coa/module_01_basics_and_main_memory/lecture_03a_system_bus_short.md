# 3A · System Bus (Short Note)

Bus lines, directionality & CPU registers on one page.

- **Memory matrix:** rows = `#locations`, cols = `#bits/location`. **1 bus line = 1 bit** at any instant.
- **Address Bus:** unidirectional (CPU → Mem/I/O); selects both location & device.
- **Data Bus:** bidirectional; carries data or instructions.
- **Control Bus:** partly bidirectional overall; **each individual line is unidirectional** (`Read`: CPU→I/O, `Interrupt`: I/O→CPU).
- **MAR:** `Size = #address lines = log₂ N` (`2^A = N`; `512 MB` byte-addr → `29 bits`).
- **MBR / MDR:** `Size = #data lines = word size` (wider bus = faster access).
- Address bus width & data bus width do **NOT** need to be equal.
