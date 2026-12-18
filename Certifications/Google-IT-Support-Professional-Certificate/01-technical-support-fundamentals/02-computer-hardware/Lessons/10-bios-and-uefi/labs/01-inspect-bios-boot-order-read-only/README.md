# Practical Lab — Inspect BIOS/UEFI Boot Order (Read-Only)

**Status:** Partially performed; paused before firmware setup inspection.  
**Device:** Dell Latitude 5580  
**Lab type:** Read-only inspection and compatibility assessment; no configuration changes.

## Objective
Understand the current firmware boot mode and disk partition style, inspect boot entries safely if proceeding, and avoid changing a working boot configuration.

## Safety Rules
- Save open work before restarting.
- Do not change Boot Sequence, Boot List Option, UEFI/Legacy mode, Secure Boot, SATA operation, TPM, passwords, or any other setting.
- Do not choose Save Changes or Apply.
- If a setup password, BitLocker recovery screen, warning, or unfamiliar prompt appears, stop and ask for guidance.
- Record only relevant boot-entry names. Do not publish Service Tag, serial number, asset tag, or other device identifiers.
- Never run MBR2GPT `/convert` or switch firmware mode as an experiment.

## Manufacturer Instructions
For the Dell Latitude 5580, Dell documents pressing **F2** immediately after the Dell logo appears to enter System Setup. **F12** opens the one-time boot menu; it is not required for this inspection.

Official reference: [Dell Latitude 5580 Owner's Manual — System Setup](https://dl.dell.com/topicspdf/latitude-15-5580-laptop_owners-manual_en-us.pdf)

## Procedure
1. Read the Dell manual and identify the F2 setup key.
2. Save work and restart. Tap F2 as soon as the Dell logo appears.
3. Locate Boot Sequence / Boot Order. Observe only; do not select or alter values.
4. Record whether the list shows Windows Boot Manager, an internal HDD/SSD entry, or another boot entry.
5. Exit using the option that discards changes / exits without saving. Never choose Save Changes.
6. Allow Windows to start normally and verify successful boot.

## Read-only Windows checks performed

| Item | Observation |
|---|---|
| Windows System Information — BIOS Mode | Legacy |
| Disk Management — Disk 0 Partition Style | MBR |
| Compatibility of observed configuration | Legacy + MBR; common compatible pairing |

## MBR2GPT Validation Attempt

Validation-only command used:

```cmd
mbr2gpt /validate /disk:0 /allowFullOS
```

**Observed result:** `Disk layout validation failed`.

Interpretation: validation did not approve the current disk layout for conversion. This result alone does not prove disk failure or Windows corruption. The exact reason would require reviewing the MBR2GPT logs.

**User decision:** Stop the conversion investigation. No further log analysis or conversion was performed.

**Safety outcome:** No `/convert` command was run. No partition was changed. No firmware setting was changed. The working Legacy/MBR configuration was left untouched.

## Firmware Inspection Results

| Item | Observation |
|---|---|
| Firmware setup entered with F2 | Not performed / pending |
| Boot mode observed inside firmware | Not inspected |
| Windows Boot Manager visible | Not inspected |
| Internal HDD/SSD entry visible | Not inspected |
| Exited firmware without saving | Not performed |
| Windows restarted successfully after firmware inspection | Not applicable; firmware inspection not performed |

## Important Interpretation
A Windows Boot Manager entry is normally associated with UEFI boot. On a system configured for Legacy boot, firmware may instead list the internal HDD/SSD directly. The absence of the exact label "Windows Boot Manager" does not by itself prove the drive is missing or faulty.

## Verification and Completion
This lab is **not completed**. The Windows-side read-only checks and MBR2GPT validation attempt were recorded, but the BIOS/UEFI boot-order inspection and its post-exit Windows boot verification were not performed. Mark complete only after those steps are safely performed and confirmed.

## References
- [Dell Latitude 5580 Owner's Manual](https://dl.dell.com/topicspdf/latitude-15-5580-laptop_owners-manual_en-us.pdf)
- [Microsoft: MBR2GPT](https://learn.microsoft.com/windows/deployment/mbr-to-gpt)
