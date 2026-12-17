# Lesson 08 — Explanation: Supplementary Reading on Logic Gates

## 1. Truth Tables

A truth table lists every possible input combination and the output for each combination.

For two binary inputs A and B, there are four possibilities:

- 00
- 01
- 10
- 11

A NOT gate has one input, so it has two possible input states: 0 and 1.

The reading highlights an important difference between OR and XOR. Their outputs match for the first three rows, but when A=1 and B=1:

- OR = 1
- XOR = 0

## 2. Combining Gates

Logic gates are physical components that can be connected together. The output of one gate may become the input of another gate. One input signal can also be connected to more than one gate.

This makes it possible to build multi-stage circuits.

## 3. Half Adder

A Half Adder is a basic logic circuit that adds two one-bit binary inputs, A and B, and produces two outputs:

- **Sum:** `A XOR B`
- **Carry:** `A AND B`

The course reference describes a three-gate construction:

1. A and B enter an XOR gate.
2. The XOR output is also sent to a NOT gate.
3. The NOT output and the original A input enter a final AND gate.
4. The XOR output is Output 2 (Sum); the final AND output is Output 1 (Carry).

The Carry expression for that specific diagram is:

`Carry = NOT(A XOR B) AND A`

Checking all four input combinations shows that this expression matches `A AND B`.

## 4. Half Adder Truth Table

| A | B | XOR / Sum | NOT(XOR) | Carry = NOT(XOR) AND A | A AND B | Carry-Sum | A+B (decimal) |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 1 | 0 | 0 | 00 | 0 |
| 0 | 1 | 1 | 0 | 0 | 0 | 01 | 1 |
| 1 | 0 | 1 | 0 | 0 | 0 | 01 | 1 |
| 1 | 1 | 0 | 1 | 1 | 1 | 10 | 2 |

Read the two output bits as **Carry followed by Sum**. When A=1 and B=1, the output is 10 in binary, which equals 2 in decimal.

## 5. Practical Meaning for IT Support

The same Boolean thinking is useful even when an IT support technician is not designing processor circuits.

| Area | Example |
|---|---|
| Email search | `from:Ahmed AND subject:invoice NOT spam` — combine search conditions and exclude an unwanted result. |
| Script condition | `user is active AND NOT locked` — run an action only when the account is active and not locked. |
| Firewall / policy | Allow access only when required conditions are met, while excluding a disabled account or another prohibited state. |
| Spreadsheet filters | Combine conditions to narrow a list to records matching all required criteria. |

## Key Takeaways

- Two binary inputs have four possible combinations.
- Gate outputs can feed later gates.
- XOR produces the Sum output in a Half Adder.
- The reference's XOR → NOT → AND construction produces a Carry output equivalent to A AND B.
- Carry followed by Sum represents the two-bit binary addition result.
