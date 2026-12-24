## 1. What Is Byte Ordering (Endianness)?

Endianness defines which byte of a **multi-byte primitive value** goes at the **lowest memory address** in [[Byte-Addressable]] memory.

```figure
id: endianness_layout
caption: Figure 1 — Only byte order changes; bit order inside each byte never changes. Endianness is a property of the CPU, not memory.
```

- **Address of multi-byte object** = the **lowest** address it occupies (a 4-byte `int` at `100` spans `100, 101, 102, 103`).
- **Property of the CPU/system** — NOT of [[Main Memory]]!
- **Bit order within a byte** always stays identical.

```summary
Big-Endian = MSB at lowest address; Little-Endian = LSB at lowest address.
```

## 2. Big-Endian vs Little-Endian

Remember each byte is 2 hex digits (8 bits). The two formats are exact byte-reversed mirrors of each other.

| Feature | Big-Endian | Little-Endian |
| :--- | :--- | :--- |
| At lowest address | **MSB** ("big end") | **LSB** ("little end") |
| At highest address | LSB | MSB |
| Int `5` (4B) | `00 00 00 05` | `05 00 00 00` |
| Used by | Sun, PowerPC, IBM z, Networks | Intel x86, AMD64, ARM (default) |

```aside
label: Quick check (0x01020304 at 0x20000000).
If memory holds 0x01, 0x02, 0x03, 0x04 in ascending addresses → Big-Endian reads 0x01020304; Little-Endian reads 0x04030201!
```

```summary
Neither is universally better — both are widely used (ARM is bi-endian, defaulting to Little-Endian).
```

## 3. Where Endianness Applies (and Doesn't!)

The #1 GATE trap is reversing things endianness never touches.

```aside
label: Watch out.
tone: warn
Endianness ONLY applies to multi-byte primitive data items (short, int, long, float, double, pointers). It does NOT apply to 1-byte char, strings, array element order, or struct field order!
```

- **`char c = 0x23;`** → stored identically (`0x23`) in both systems.
- **`char d[] = {'A','B','C','D'};`** → always `A, B, C, D` in ascending addresses!
- **`int a[] = {1, 2, 3, 4};`** → element order stays `a[0], a[1], a[2], a[3]`; endianness only reverses the 4 bytes *inside* each element.
- **Structs:** field order stays fixed; only multi-byte primitive fields reverse internally.

```quiz
q: Which of the following is unaffected by endianness across machines?
a | A 4-byte int storing 0x12345678 | int is a 4-byte primitive — its byte layout reverses between BE and LE.
*b | A char string "GATE" | Correct! A char array / string stores 1-byte elements in exact index order on both systems.
c | An 8-byte double | double is an 8-byte primitive — its byte order reverses.
```

```summary
Endianness flips bytes inside multi-byte primitives only — never strings, array order, or struct field order.
```

## 4. Addition vs Comparison Speed

Suppose a CPU fetches **1 byte per memory access** and operates against a 4-byte value already in a register.

| Operation | Preferred | Why? |
| :--- | :--- | :--- |
| **Addition (`A + B`)** | **Little-Endian** | Starts adding as soon as **LSB** arrives (carry flows LSB → MSB) |
| **Comparison (`A` vs `B`)** | **Big-Endian** | Starts comparing as soon as **MSB** arrives (can exit early!) |

```summary
Little-Endian favors byte-serial addition; Big-Endian favors human reading & early comparison.
```

## 5. Should a Programmer Care?

In **most cases, NO** — if you read a variable using the same type you wrote (`int i = 5; printf("%d", i);`), output is always `5`.

- **Type mismatch / byte inspection:** storing an `int` and reading its first byte as a `char*` gives `5` (LE) vs `0` (BE)!
- **Cross-machine sharing / networks:** files or packets sent between BE and LE hosts can be misinterpreted if not standardized.
- **Debugging raw memory dumps** or bit-serial transmission lines.

```quiz
q: int i = 5; is stored in memory. What does reading the lowest address byte as a char return on Little-Endian vs Big-Endian?
*a | LE: 5 · BE: 0 | Correct! In LE, 0x05 is at the lowest address; in BE, 0x00 is at the lowest address.
b | LE: 0 · BE: 5 | Reversed! Little-Endian puts the least significant byte (5) first.
c | LE: 5 · BE: 5 | Reading as int gives 5 on both; reading 1 byte via char* exposes endianness!
```

```summary
End of 2B. Switch to the Short Note or practice with 2C - Endianness Practice Questions.
```
