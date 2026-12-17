# Lesson 07 — Explanation: Binary and Logic Gates

## 1. From Holes to Electrical Signals

In punched cards, the presence or absence of a hole represented two different states. Modern computers use electronic circuits and transistors to represent binary states.

At the logical level, these states are represented as **0** and **1**.

## 2. Transistors

A transistor is an electronic component that can:

- Act as a switch that allows or blocks current.
- Amplify an electrical signal.

When transistors are combined in suitable circuits, they can form logic gates.

## 3. Logic Gates

| Gate | Rule |
|---|---|
| AND | Output 1 only when every input is 1. |
| OR | Output 1 when at least one input is 1. |
| NOT | Reverses the input: 0 becomes 1 and 1 becomes 0. |
| NAND | The inverse of AND; output 0 only when all inputs are 1. |
| NOR | The inverse of OR; output 1 only when all inputs are 0. |
| XOR | For two inputs, output 1 when the inputs differ. |
| XNOR | Output 1 when the inputs are equal. |

## 4. Truth Tables

For two inputs, A and B, there are four combinations: 00, 01, 10, and 11.

| A | B | AND | OR | XOR | NAND | NOR | XNOR |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

NOT has one input and two possible states:

| A | NOT A |
|---:|---:|
| 0 | 1 |
| 1 | 0 |

**Important OR vs. XOR distinction:** When A=1 and B=1, OR outputs 1 while XOR outputs 0. OR accepts one or both inputs being 1; XOR requires the two inputs to differ.

## 5. Logic Gates Inside the CPU

Logic gates are combined into circuits that help a CPU perform arithmetic and logical operations, comparisons, decisions, and data-flow control.

## 6. Firewall Example

A simplified access rule allows an employee to connect only when:

- Department = IT
- Device = Managed
- Account Disabled = 0

The logical expression is:

`DepartmentIT AND DeviceManaged AND NOT(AccountDisabled)`

Example values:

| Department IT | Device Managed | Account Disabled | NOT Account Disabled | Result |
|---:|---:|---:|---:|---|
| 1 | 1 | 0 | 1 | ALLOW |
| 1 | 1 | 1 | 0 | DENY |

For the disabled-account case:

`1 AND 1 AND 0 = 0`

Therefore, access is denied.

## Key Takeaways

- Transistors can switch or amplify signals.
- Logic gates apply rules to binary inputs.
- A truth table lists every possible input combination and its output.
- CPU circuits combine logic gates to perform operations and decisions.
- AND can require several conditions to be true; NOT can exclude a condition such as a disabled account.
