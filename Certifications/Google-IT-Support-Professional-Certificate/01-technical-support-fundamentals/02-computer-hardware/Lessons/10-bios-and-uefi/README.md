# Lesson 10 — BIOS and UEFI

**Portfolio sequence:** Lesson 10 (corresponding to the learner's selected original course lesson 13; original lessons 11 and 12 are intentionally skipped in this portfolio sequence).  
**Unit:** 02 — Computer Hardware  
**Status:** Learning materials documented; read-only lab partially performed and paused. No firmware settings or disk partitions were changed.

## Lesson Overview
This lesson studies firmware, POST, BIOS/UEFI boot modes, MBR/GPT partition styles, boot sequence, and safe support practices.

## Learning Materials
- [Explanation — BIOS, UEFI, Legacy and GPT/MBR](./Explanation/README.md)
- [Interview Questions](./Interview-Questions/README.md)
- [Quiz and Knowledge Check](./Quiz-and-Knowledge-Check/README.md)
- [Practical Lab — Inspect BIOS/UEFI Boot Order (Read-Only)](./labs/01-inspect-bios-boot-order-read-only/README.md)

## Learner's Device Findings — Dell Latitude 5580
- Windows System Information previously showed **BIOS Mode: Legacy**.
- Disk Management showed **Disk 0: MBR**.
- The validation-only command `mbr2gpt /validate /disk:0 /allowFullOS` returned **Disk layout validation failed**.
- The learner chose to stop the conversion investigation. The detailed log cause was not investigated.
- No `/convert` command was run; no disk or firmware settings were changed.

## Safety Rule
Do not change or save any firmware setting during this exercise. Do not switch Legacy/UEFI mode or convert the disk without a verified plan, backup, and successful validation. If an unexpected password prompt, recovery prompt, warning, or unclear screen appears, stop and exit without changes.

## Lab Status
Partially performed / paused. Windows-side read-only checks and validation attempt recorded. Firmware boot-order inspection and post-inspection boot verification remain pending.
