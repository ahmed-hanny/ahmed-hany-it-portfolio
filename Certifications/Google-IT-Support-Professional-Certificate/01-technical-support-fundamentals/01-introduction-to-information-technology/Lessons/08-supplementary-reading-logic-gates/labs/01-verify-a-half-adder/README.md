# Practical Lab — Verify a Half Adder

**Lesson:** 08 — Supplementary Reading: Logic Gates  
**Lab type:** Supplementary logical simulation; not an official Coursera lab.  
**Status:** Workbook built and formula-checked by the assistant. Learner review is pending.

## Objective

Reproduce the three-gate Half Adder construction described in the course reference and verify its Sum and Carry outputs for all possible two-input combinations.

## Reference Circuit

The reference describes three gates:

- XOR
- NOT
- AND

The circuit has two inputs, A and B. Both enter XOR. The XOR output branches into two paths:

- Output 2 is the XOR output and represents Sum.
- A second branch passes through NOT. The NOT output and input A enter the final AND gate. Its output is Output 1 and represents Carry.

The reference Carry expression is:

`Carry = NOT(A XOR B) AND A`

For all four rows, this produces the same result as `A AND B`.

See [half-adder-circuit.mmd](./diagrams/half-adder-circuit.mmd) for the signal-flow diagram.

## Companion Workbook

File: `Lesson_08_Half_Adder_Lab.xlsx` (created and shared in the study conversation).

Worksheets:

1. **Start Here** — describes the reference circuit and the two outputs.
2. **Gate Steps** — computes XOR, NOT, final AND, Sum, Carry, and verification.
3. **Circuit Map** — lists the connections and signal paths.

## Procedure Implemented

1. Enter the four possible input combinations: 00, 01, 10, and 11.
2. Calculate `X = A XOR B`.
3. Use X as the Sum output.
4. Calculate `N = NOT X`.
5. Calculate `Carry = N AND A` using the final AND gate.
6. Compare the reference Carry result with `A AND B`.
7. Combine the two output bits as Carry-Sum and compare with the decimal result A+B.

## Verified Results

| A | B | XOR / Sum | NOT output | Carry (N AND A) | Carry-Sum | Decimal sum | Check |
|---:|---:|---:|---:|---:|---:|---:|---|
| 0 | 0 | 0 | 1 | 0 | 00 | 0 | PASS |
| 0 | 1 | 1 | 0 | 0 | 01 | 1 | PASS |
| 1 | 0 | 1 | 0 | 0 | 01 | 1 | PASS |
| 1 | 1 | 0 | 1 | 1 | 10 | 2 | PASS |

The reference Carry result matched `A AND B` in all four rows.

## Verification Summary

**PASS — 4 of 4 input combinations.** The output bits reconstruct the correct binary sum in every row.

## Lessons Learned

- A truth table can be used to verify a multi-stage circuit.
- One gate output can branch to more than one destination.
- The reference circuit's XOR output is the Sum.
- The NOT-plus-AND branch creates the Carry.
- Carry followed by Sum represents the two-bit result.

## Execution and Evidence Notes

This was implemented as an Excel formula simulation and checked by inspecting the computed outputs. It was not built on a physical electronics board and no hardware voltage measurements were taken. The learner has not yet confirmed opening or reviewing this Lesson 08 workbook.
