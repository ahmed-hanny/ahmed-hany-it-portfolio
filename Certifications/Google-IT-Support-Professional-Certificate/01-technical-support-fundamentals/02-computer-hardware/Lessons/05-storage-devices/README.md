# Lesson 05 — Storage Devices: HDD, SSD, SATA and NVMe

**Course:** Technical Support Fundamentals  
**Unit:** Computer Hardware  
**Study status:** In Progress — the explanation, interview questions, and quiz are published and awaiting learner review. The supplementary Windows storage inspection lab is completed.

## Lesson Index

| Section | Status | Contents |
|---|---|---|
| [Explanation](./Explanation/README.md) | Ready for review | HDD, SSD, hybrid drives, RPM, ATA/SATA, PCIe/NVMe, form factors, performance, Windows storage inspection, and upgrade checks |
| [Interview Questions](./Interview-Questions/README.md) | Ready for practice | 22 interview questions with suggested answers and scenario-based practice |
| [Quiz & Knowledge Check](./Quiz-and-Knowledge-Check/README.md) | Ready for self-assessment | 15 multiple-choice questions, 4 practical knowledge checks, and mastery criteria |
| [Practical Lab — Inspect Storage on Windows](./labs/01-inspect-storage-on-windows/README.md) | **Completed** | Read-only inspection of Disk 0, volumes and partitions, Windows hardware identifiers, and the installed SanDisk SSD interface |

## Lesson Overview

The lesson covers the differences between HDDs, SSDs, and hybrid drives; HDD rotational speed (RPM); ATA and SATA; NVMe over PCIe; 2.5-inch, 3.5-inch, and M.2 form factors; and how storage technology can affect computer performance.

**Important concept:** M.2 is a physical form factor/connector family. It does not automatically mean NVMe. M.2 SSDs may use SATA or PCIe/NVMe depending on the specific drive and system support.

## Practical Lab Result

The inspected computer is a Dell Latitude 5580. Windows reported one physical system disk (Disk 0), identified as a SanDisk SD8SN8U-256G-1006 SSD. Manufacturer product-family specifications identify the SanDisk X400 interface as SATA III (6 Gb/s), not NVMe. Disk Management showed the physical disk divided into four partitions, including C: and D: volumes. The lab did not modify partitions, volumes, or hardware.

## Source Study Page

- [Lesson page in Notion](https://app.notion.com/p/436cbd8a6006817698c2d9dd032d1cea)
- [Unit 02 — Computer Hardware](https://app.notion.com/p/436cbd8a60068106b253fd558092207d)

## Study Completion Rule

The supplementary lab is recorded as completed because the Windows inspection and verification steps were performed and documented. The explanation, interview questions, and quiz are published but remain awaiting learner review. The overall lesson will remain In Progress until those study activities are completed. No quiz score is inferred or pre-filled.

---

*The Windows inspection exercise is supplementary practice, not an official Coursera lab.*
