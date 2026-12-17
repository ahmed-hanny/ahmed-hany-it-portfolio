# Practical Lab — Binary Representation Practice

**Lesson:** 05 — The Language of Computers  
**Lab type:** Supplementary guided practice; not an official Coursera lab.  
**Status:** Completed and checked in the guided study session.

## Objective

Practice converting between decimal and 8-bit binary, then represent a short text string using the lesson’s ASCII examples.

## Required 8-Bit Weights

Read the weights from left to right:

`128 | 64 | 32 | 16 | 8 | 4 | 2 | 1`

- Binary to decimal: add the weights under bits set to 1.
- Decimal to binary: place 1 under the weights that add up to the target value, and 0 under the remaining weights.

## Tasks and Verified Results

### Task 1 — Convert 65 Decimal to 8-Bit Binary

65 = 64 + 1.

Result: **`01000001`**

### Task 2 — Convert `01000001` to Decimal

The 1 bits align with weights 64 and 1.

64 + 1 = 65.

Result: **65**

### Task 3 — Convert 72 Decimal to 8-Bit Binary

72 = 64 + 8.

Result: **`01001000`**

**Correction note:** During the exercise, `00010010` was initially suggested. Aligning the bits with the weights from left to right shows that this pattern equals 16 + 2 = 18. The correct representation of 72 is `01001000`.

### Task 4 — Convert 105 Decimal to 8-Bit Binary

105 = 64 + 32 + 8 + 1.

Result: **`01101001`**

### Task 5 — Represent “Hi” as Binary Bytes

Using the lesson’s ASCII examples:

- H = 72 decimal = `01001000`
- i = 105 decimal = `01101001`

Result:

**`01001000 01101001`**

The text contains two characters, represented here by two bytes (16 bits).

### Task 6 — Explain Why a Byte Contains 8 Bits

Each bit has two possible states. Eight bits therefore produce:

`2⁸ = 256` possible patterns.

For an unsigned byte, these patterns represent values from 0 through 255.

## Verification Summary

| Task | Verified result | Status |
|---|---|---|
| 65 decimal → binary | `01000001` | Correct |
| `01000001` → decimal | 65 | Correct |
| 72 decimal → binary | `01001000` | Correct after bit-position clarification |
| 105 decimal → binary | `01101001` | Correct |
| “Hi” → binary | `01001000 01101001` | Correct |
| 8-bit combinations | 256 patterns; unsigned range 0–255 | Correct |

## Lessons Learned

1. Always align bit positions with the weights from left to right.
2. A 1 means that the corresponding weight is included in the sum.
3. A 0 means that the corresponding weight is not included.
4. Eight bits create 256 possible patterns, not a maximum value of 256; the unsigned range starts at zero and ends at 255.

## Execution and Evidence Notes

This was a guided calculation and knowledge-practice exercise completed in the study conversation. No commands were executed on a physical or virtual machine, no system configuration was changed, and no device screenshots were produced. The results were verified mathematically by converting the binary values back to decimal.
