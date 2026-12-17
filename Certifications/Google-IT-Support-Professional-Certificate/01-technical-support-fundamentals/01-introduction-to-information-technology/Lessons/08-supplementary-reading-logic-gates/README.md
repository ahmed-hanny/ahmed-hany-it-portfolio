# Lesson 08 — Supplementary Reading: Logic Gates

**Course:** Google IT Support Professional Certificate — Course 1: Technical Support Fundamentals  
**Unit:** Unit 01 — Introduction to Information Technology  
**Source:** Notion Lesson 08; course Word reference, supplementary reading printed pages 36–39.  
**Status:** Supplementary reading reviewed and expanded; Half Adder workbook built and formula-verified by the assistant. Learner review of the workbook is pending.  
**Classification:** This is a supplementary reading that extends Lesson 07, not a separate core topic.

## Lesson Workspace

| Section | Contents |
|---|---|
| [Explanation](./Explanation/README.md) | Truth tables, combining gates, Half Adder, and practical IT-support examples |
| [Interview Questions](./Interview-Questions/README.md) | Interview-style questions with suggested answers |
| [Quiz & Knowledge Check](./Quiz-and-Knowledge-Check/README.md) | Multiple-choice review questions and answer key |
| [Practical Lab](./labs/01-verify-a-half-adder/README.md) | Spreadsheet simulation of the three-gate Half Adder construction in the course reference |
| [Circuit Diagram](./labs/01-verify-a-half-adder/diagrams/half-adder-circuit.mmd) | Mermaid diagram of the reference circuit's signal paths |

## Learning Outcomes

- Explain truth tables for two binary inputs.
- Describe how a gate output can become another gate's input.
- Explain the difference between OR and XOR when both inputs are 1.
- Describe a Half Adder and its Sum and Carry outputs.
- Trace the three-gate circuit shown in the reference: XOR, NOT, and AND.
- Verify that the circuit's Carry expression matches A AND B across all four input combinations.
- Recognize similar logical conditions in scripts, email searches, spreadsheet filters, firewall rules, and Group Policy.

## Important Circuit Detail from the Reference

The course reference describes a three-gate construction:

- The XOR output is Output 2 and is the **Sum**.
- The XOR output also branches through a NOT gate.
- The NOT output and input A feed the final AND gate.
- The final AND output is Output 1 and is the **Carry**.

The reference Carry expression is:

`Carry = NOT(A XOR B) AND A`

For all four input combinations, this has the same output as the standard expression `A AND B`.

## Completion Record

- Supplementary explanation: reviewed and expanded.
- Half Adder workbook: created and formula-checked by the assistant.
- Physical circuit: not built; this is a spreadsheet logic simulation.
- Interview questions: completed independently by the learner; answers were reviewed privately.
- Quiz: completed independently by the learner. No score is recorded because answers were not submitted for marking in chat.

## Study Source

- [Lesson 08 in Notion](https://app.notion.com/p/436cbd8a600681e1a71bf398cdf6eccf)
- Course 1 Word reference — supplementary reading, printed pages 36–39.
