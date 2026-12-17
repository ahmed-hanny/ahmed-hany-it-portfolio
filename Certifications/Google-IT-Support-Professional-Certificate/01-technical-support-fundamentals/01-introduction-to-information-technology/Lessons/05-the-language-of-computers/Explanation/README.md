# Lesson 05 — Explanation: The Language of Computers

## 1. Decimal Number System

The decimal system is base 10. It uses ten digits: 0, 1, 2, 3, 4, 5, 6, 7, 8, and 9. Each position represents a power of 10.

## 2. Binary Number System

The binary system is base 2 and uses only two digits: 0 and 1. Computers represent and process digital information using binary states.

## 3. Bit

A **bit** (binary digit) is the smallest unit of digital information. A bit can have one of two values: 0 or 1.

## 4. Byte

A **byte** is a group of 8 bits. Each bit has two possible states, so one byte can represent:

\[
2^8 = 256
\]

distinct patterns. When interpreted as an unsigned value, an 8-bit byte ranges from **0 to 255**.

## 5. 8-Bit Positional Weights

From left to right, the weights are:

| Position (left to right) | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Weight | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

### Binary to Decimal

Add the weights corresponding to bits set to 1. Ignore positions containing 0.

Example:

\[
01000001 = 64 + 1 = 65
\]

### Decimal to Binary

Choose the positional weights that add up to the decimal value. Write 1 in those positions and 0 in the remaining positions.

Examples:

- 65 = 64 + 1 → `01000001`
- 72 = 64 + 8 → `01001000`
- 105 = 64 + 32 + 8 + 1 → `01101001`

**Important:** Always align the bits with the weights from left to right. A misplaced 1 changes the value. For example, `00010010` equals 16 + 2 = 18, not 72.

## 6. ASCII and Text Representation

ASCII assigns numeric codes to characters. The lesson examples are:

| Character | Decimal ASCII value | 8-bit binary |
|---|---:|---|
| A | 65 | `01000001` |
| H | 72 | `01001000` |
| i | 105 | `01101001` |

Therefore, the text **Hi** is represented in these examples as two bytes:

`01001000 01101001`

Each character is represented by one 8-bit byte in these examples. Character encoding is explored further in Lesson 06.

## Key Takeaways

- Binary is base 2; decimal is base 10.
- A bit stores either 0 or 1.
- A byte contains 8 bits.
- Eight bits produce 256 possible patterns.
- An unsigned byte represents values from 0 through 255.
- For binary-to-decimal conversion, add the weights of the 1 bits.
- For decimal-to-binary conversion, place 1s under the weights that sum to the target value.
