# Lesson 09 — Explanation: Binary Conversion

## 1. Why Convert Between Decimal and Binary?

People commonly use the decimal system (base 10), while computer data is represented using binary values (base 2). Understanding both forms helps explain how numeric data is represented and processed.

## 2. 8-bit Place Values

An 8-bit byte has these weights from left to right:

| Bit position | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Place value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

Each weight is a power of two. For each bit:

- If the bit is 1, include its place value.
- If the bit is 0, add nothing.

## 3. Binary to Decimal

Example: `10011101`

The 1 bits are in the 128, 16, 8, 4, and 1 positions.

`128 + 16 + 8 + 4 + 1 = 157`

Therefore, `10011101₂ = 157₁₀`.

Another example:

`00010011 = 16 + 2 + 1 = 19`

## 4. Decimal to 8-bit Binary Using Place Values

Example: Convert decimal 87.

Choose the place values that add up to 87:

`64 + 16 + 4 + 2 + 1 = 87`

Write 1 in those positions and 0 in the others:

`87 = 01010111`

The leading zero keeps the representation eight bits long. It does not change the numeric value.

## 5. Repeated Division by 2

This is another way to convert a decimal number to binary:

1. Divide the number by 2 using integer division.
2. Record the remainder (0 or 1).
3. Divide the quotient by 2 again.
4. Continue until the quotient becomes 0.
5. Read the remainders from bottom to top.

Example: 87

| Current value | Quotient ÷ 2 | Remainder |
|---:|---:|---:|
| 87 | 43 | 1 |
| 43 | 21 | 1 |
| 21 | 10 | 1 |
| 10 | 5 | 0 |
| 5 | 2 | 1 |
| 2 | 1 | 0 |
| 1 | 0 | 1 |

Read the remainders upward: `1010111`. Pad to eight bits: `01010111`.

The first remainder is the least significant bit (rightmost bit), which is why the remainders are read in reverse order.

## 6. ASCII Values and Binary

ASCII assigns numeric codes to basic English characters. These decimal values can be represented in binary.

| Character | ASCII decimal | 8-bit binary representation |
|---|---:|---|
| a | 97 | `01100001` |
| b | 98 | `01100010` |
| c | 99 | `01100011` |
| d | 100 | `01100100` |
| e | 101 | `01100101` |

**Important:** Standard ASCII is a 7-bit standard (values 0–127). The examples above show those values inside an 8-bit byte, with a leading zero. Representing an ASCII value in a byte does not make standard ASCII an 8-bit standard.

## 7. Reverse Verification

After converting a value:

- Binary → Decimal: convert the decimal result back to 8-bit binary.
- Decimal → Binary: add the selected place values and check that the sum equals the original decimal value.

The result should return to the original number. If it does not, check the place-value order or the direction used to read remainders.

## Key Takeaways

- 8-bit place values are 128, 64, 32, 16, 8, 4, 2, and 1.
- Binary-to-decimal conversion adds the weights for all 1 bits.
- Decimal-to-binary conversion can use either place-value selection or repeated division by 2.
- Repeated-division remainders are read bottom to top.
- A leading zero pads a binary representation to 8 bits without changing its value.
- ASCII decimal codes can be displayed as 8-bit binary byte values.
