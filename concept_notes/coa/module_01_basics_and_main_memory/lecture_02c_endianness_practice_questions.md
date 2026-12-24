## 1. Decimal 13 & Byte Palindromes

Write lowest address on the **left**, highest address on the **right**. For 32-bit decimal `13 = 0x0000000D`:

| Format | Big-Endian | Little-Endian |
| :--- | :--- | :--- |
| Hex (4B) | `00 00 00 0D` | `0D 00 00 00` |
| Binary | `00…00 00001101` | `00001101 00…00` |

### Q1 · When Are BE and LE Identical? (32-bit)

| Value | Hex | BE vs LE |
| :--- | :--- | :--- |
| Min unsigned | `0x00000000` | **Same** |
| Max unsigned / `−1` | `0xFFFFFFFF` | **Same** |
| `+1` (two's comp) | `0x00000001` | **Different** |
| Max signed | `0x7FFFFFFF` | **Different** |
| Min signed | `0x80000000` | **Different** |

```aside
label: General pattern.
Any 4-byte byte palindrome 0xMNNM (e.g. 0xFF0000FF, 0xABABABAB) is identical in BE & LE!
```

```summary
Values whose byte sequence reads the same forward and backward never change between BE and LE.
```

## 2. C Strings & Arrays of Multi-Byte Ints

```quiz
q: Q2 (UNH): ASCII 'x'=0x78, 'y'=0x79, 'z'=0x7A, null=0x00. Bytes of C string "xyz" in ascending address order on Little-Endian?
a | 0x00 0x7A 0x79 0x78 | Common mistake! Endianness does NOT apply to 1-byte chars or strings.
*b | 0x78 0x79 0x7A 0x00 | Correct! Strings store 1-byte chars in exact sequence on BOTH Little-Endian and Big-Endian machines.
c | 0x78 0x79 0x7A | Don't forget the null terminator 0x00 at the end!
```

```quiz
q: Q3 (ISRO 2020-5): Array of two 2-byte ints in Big-Endian: 0x101:12, 0x102:34, 0x103:56, 0x104:78. Layout on Little-Endian (0x101..0x104)?
a | 78, 56, 34, 12 | Most common trap! Don't reverse the whole 4 bytes — array element order stays I₁ then I₂!
*b | 34, 12, 78, 56 | Correct! I₁ = 0x1234 reverses to (34, 12) and I₂ = 0x5678 reverses to (78, 56)!
c | 56, 78, 12, 34 | That swaps the elements without flipping bytes inside each 2-byte int.
```

```summary
Keep element order fixed; flip bytes only inside each multi-byte element.
```

## 3. Definitions & Negative Integers

```quiz
q: Q4 (ISRO 2007-53 MSQ): In a Big-Endian system, the computer stores…
*a | MSB at lowest addr AND LSB at highest addr | Correct! Both statements are TRUE: MSB goes to the lowest address AND LSB goes to the highest address.
b | LSB at lowest addr only | That describes Little-Endian, not Big-Endian.
c | MSB at highest addr only | In Big-Endian, MSB is at the lowest address.
```

```quiz
q: Q5 (UNH): What does −73 look like as a 32-bit two's complement int in ascending address order (left → right) on Big-Endian?
a | 0xFF 0xFF 0xFF 0xB6 | 0xB6 is 1's complement (−74)! Add 1 for two's complement → 0xB7.
b | 0xB7 0xFF 0xFF 0xFF | That's Little-Endian (LSB 0xB7 first).
*c | 0xFF 0xFF 0xFF 0xB7 | Correct! +73 = 0x00000049 → two's complement = 0xFFFFFFB7 (BE: FF FF FF B7).
```

```summary
Always finish two's complement (invert + 1) before ordering the bytes!
```

## 4. GATE CSE 2021 Set 2 · Q44

A classic 2-mark MSQ: *"If the numerical value of a 2-byte unsigned int on a [[Little-Endian]] computer is 255 more than on [[Big-Endian]] (`LE = BE + 255`), which choice(s) represent the value on Little-Endian?"*

```aside
label: 5-second shortcut.
Let the 2-byte value on LE be 0xAB (= 256A + B). Then BE reverses the bytes to 0xBA (= 256B + A). So LE − BE = 255(A − B) = 255 ⟺ A − B = 1!
```

| Option (LE) | BE | `LE − BE` |
| :--- | :--- | :--- |
| `A. 0x6665` (`26213`) | `0x6566` (`25958`) | **`+255 ✓`** |
| `B. 0x0001` (`1`) | `0x0100` (`256`) | `−255 ✗` |
| `C. 0x4243` (`16963`) | `0x4342` (`17218`) | `−255 ✗` |
| `D. 0x0100` (`256`) | `0x0001` (`1`) | **`+255 ✓`** |

```quiz
q: Q6: Select the GATE CSE 2021 Set 2 Q44 MSQ answer.
a | A only | Check option D too! 0x0100 (256) − 0x0001 (1) = +255.
*b | A and D | Correct! Both A (0x6665) and D (0x0100) satisfy A − B = 1, giving LE − BE = +255.
c | B and C | B and C give −255 instead of +255.
```

```summary
For 2-byte unsigned 0xAB, LE − BE = 255(A − B).
```

## 5. Quick Conceptual Drill

```quiz
q: Q7: When does endianness come into play?
a | Word-addressable memory with 1-byte int | If an integer fits in 1 cell/byte, there's no multi-byte ordering needed.
*b | Byte-addressable memory with multi-byte data | Correct! Byte-addressable memory + data spanning multiple bytes is the exact condition.
```

```quiz
q: Q8: Why is it necessary to know whether a computer is big-endian or little-endian?
a | Arithmetic errors occur if numbers are stored backwards | Arithmetic inside the same host works identically on both LE and BE.
*b | Sharing files & data between different computers can misinterpret values | Correct! Sharing binary files or network packets across BE/LE computers causes misinterpretation.
```

```summary
Endianness is invisible within a single typed program — it matters when bytes cross boundaries.
```

## 6. Endianness Exam Checklist

- **Step 1:** Confirm data is a **multi-byte primitive** (if string/`char`, keep exact order!).
- **Step 2:** Split hex value into **2-hex-digit bytes** (never reverse individual nibbles or bits!).
- **Step 3:** For arrays of multi-byte ints (like ISRO 2020-5), keep **element order fixed** and reverse bytes *inside* each element.
- **Step 4:** For `LE − BE = 255k` on 2-byte unsigned `0xAB`, simply solve **`A − B = k`**!

```summary
End of 2C. Switch to the Short Note for rapid formula recall.
```
