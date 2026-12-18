# Lesson 07 — Power Supply Units (PSU)

**Course:** Technical Support Fundamentals  
**Unit:** Computer Hardware  
**Study status:** In Progress — explanation, interview questions, and quiz are published and awaiting learner review. The supplementary PSU specification-reading lab has been completed as a solved, documented specification exercise.

## Lesson Index

| Section | Status | Contents |
|---|---|---|
| [Explanation](./Explanation/README.md) | Ready for review | PSU purpose, AC-to-DC conversion, voltage/current/wattage, output rails, cooling, efficiency/protection, form factors, connectors, and PSU selection |
| [Interview Questions](./Interview-Questions/README.md) | Ready for practice | 20 interview questions with suggested answers and scenario-based reasoning |
| [Quiz & Knowledge Check](./Quiz-and-Knowledge-Check/README.md) | Ready for self-assessment | 15 multiple-choice questions, practical connector/power checks, and mastery criteria |
| [Practical Lab — Read PSU Specifications Safely](./labs/01-read-psu-specifications-safely/README.md) | **Completed** | Read-only analysis of a Corsair RM750e 750W PSU with a Ryzen 5 7600, RTX 4060 Ti, MSI B650 motherboard, and two SATA-powered drives |

## Lesson Overview

This lesson explains how a Power Supply Unit converts AC input into DC power for computer components. It introduces voltage, current, wattage, common DC output rails, cooling, PSU form factors, cable/connector types, and the checks required before selecting a PSU.

**Safety rule:** Never open a PSU or touch its internal circuitry. Internal components can retain dangerous electrical charge even when the unit is disconnected.

## Practical Lab Result

The worked example uses the Corsair RM750e (CP-9020295-NA), rated for 750W continuous output and 100–240V AC input. The selected component configuration is an AMD Ryzen 5 7600, NVIDIA RTX 4060 Ti 8GB Founders Edition, MSI PRO B650-S WIFI motherboard, one SATA SSD, and one SATA HDD.

The PSU's documented 750W output exceeds NVIDIA's 550W minimum system-power recommendation for the RTX 4060 Ti reference configuration. The cable inventory includes two EPS 4+4 CPU connectors, a native 12V-2x6 lead, PCIe 6+2 options, and six SATA power connectors. The result is a **preliminary paper compatibility check**, not a final installation approval: the exact GPU add-in-card model, PSU revision/cables, case clearance, and all component documentation must still be checked.

## Source Study Page

- [Lesson page in Notion](https://app.notion.com/p/436cbd8a6006810fbc54ed0dc9245423)
- [Unit 02 — Computer Hardware](https://app.notion.com/p/436cbd8a60068106b253fd558092207d)

## Study Completion Rule

The specification-reading exercise is recorded as completed because the worked example, component requirements, cable comparison, and final verification reasoning are documented. The explanation, interview questions, and quiz are published but remain awaiting learner review. The overall lesson remains In Progress until those study activities are completed. No quiz score is inferred or pre-filled.

---

*The PSU specification-reading exercise is supplementary learning, not an official Coursera lab. No PSU was opened, energized, installed, or modified.*
