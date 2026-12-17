# Practical Lab — Build Truth Tables

**Lesson:** 07 — Binary and Logic Gates  
**Lab type:** Supplementary exercise; not an official Coursera lab.  
**Status:** Excel workbook created and reviewed with the learner.

## Objective

Use a spreadsheet to review the outputs of two-input logic gates, a NOT gate, and a simplified firewall access rule.

## Workbook

Companion workbook: [`Lesson_07_Logic_Gates_Lab.xlsx`](./Lesson_07_Logic_Gates_Lab.xlsx) — download the Excel workbook with four worksheets.

The workbook contains four worksheets:

1. **Start Here** — lab instructions and gate-rule overview.
2. **Truth Tables** — all four input combinations for AND, OR, XOR, NAND, NOR, and XNOR.
3. **NOT Gate** — the two possible input states and their inverted outputs.
4. **Firewall Example** — access outcomes for combinations of Department=IT, Device=Managed, and AccountDisabled.

## Verified Results

| Test | Result |
|---|---|
| Two-input combinations | 00, 01, 10, 11 |
| A=1 and B=1: OR | 1 |
| A=1 and B=1: XOR | 0 |
| Department IT=1, Device Managed=1, Account Disabled=0 | ALLOW |
| Department IT=1, Device Managed=1, Account Disabled=1 | DENY |

The learner correctly explained that a disabled account has AccountDisabled=1, so NOT AccountDisabled=0. Therefore, the complete AND condition becomes 1 AND 1 AND 0 = 0 and access is denied.

## Lessons Learned

- Use every input combination when checking a two-input gate.
- XOR and OR differ when both inputs equal 1.
- NOT reverses the account-disabled condition.
- Multiple access conditions can be combined with AND.

## Execution Notes

This was a spreadsheet simulation of logic rules. No physical logic-gate hardware was connected and no real firewall configuration was changed.
