# Practical Lab — Binary Conversion Worksheet

**Lesson:** 09 — Binary Conversion  
**Lab type:** Supplementary practice; not an official Coursera lab.  
**Status:** Completed by the learner. The learner confirmed reviewing the Excel workbook and completing the required conversion exercises, including reverse verification. Workbook formulas and key outputs were also checked by the assistant.

## Objective

Practice converting binary values to decimal and decimal values to 8-bit binary. Compare the place-value method with repeated division by 2, perform reverse verification, and review ASCII examples.

## Companion Workbook

**Companion workbook:** The Excel workbook was reviewed and used by the learner to complete the exercises. The workbook file itself has not yet been verified as uploaded to this GitHub folder; upload it here as `Lesson_09_Binary_Conversion_Lab.xlsx` to make it downloadable directly from the repository.

The workbook contains five worksheets:

1. **Start Here** — instructions and workflow.
2. **Binary to Decimal** — editable bit inputs and formula-driven decimal outputs.
3. **Decimal to Binary** — decimal inputs, bit calculations using place values, and 8-bit output.
4. **Repeated Division** — quotient and remainder steps for sample decimal inputs.
5. **ASCII Reference** — lowercase a–e, decimal ASCII values, and calculated 8-bit binary displays.

## Required Exercises from the Lesson

1. Convert 00010011 to decimal.
2. Convert 179 to 8-bit binary.
3. Convert 10011101 to decimal.
4. Convert 87 to 8-bit binary.
5. Explain why an 8-bit result can begin with zero even though the leading zero does not change the numeric value.

## Answer Key and Verification

| Exercise | Correct result | Verification |
|---|---:|---|
| 00010011 → Decimal | 19 | 16 + 2 + 1 = 19 |
| 179 → 8-bit Binary | 10110011 | 128 + 32 + 16 + 2 + 1 = 179 |
| 10011101 → Decimal | 157 | 128 + 16 + 8 + 4 + 1 = 157 |
| 87 → 8-bit Binary | 01010111 | 64 + 16 + 4 + 2 + 1 = 87 |

## Verification Method

Convert each result back in the opposite direction. If the reverse conversion does not return the original value, check the place-value order or the direction used to read remainders.

For repeated division, read the remainders from bottom to top. Add leading zeroes only when the exercise requires an 8-bit representation.

## Workbook Formula Checks

The assistant checked the key workbook outputs:

- 00010011 → 19
- 10011101 → 157
- 179 → 10110011
- 87 → 01010111
- ASCII lowercase a–e → 01100001 through 01100101

No formula errors were found in the workbook scan.

## Lessons Learned

1. Every bit position has a fixed power-of-two weight.
2. Binary-to-decimal conversion adds the weights for 1 bits.
3. Decimal-to-binary conversion can use place-value selection or repeated division.
4. Remainders must be read from bottom to top.
5. A leading zero can preserve an 8-bit width without changing the value.
6. ASCII characters have decimal codes that can be displayed in binary.

## Execution and Evidence Notes

The learner confirmed opening and reviewing the workbook and completing all required exercises. The assistant independently checked the workbook formulas and key results. No physical hardware or production system was changed.
