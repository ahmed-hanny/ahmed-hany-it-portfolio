# Practical Lab — Inspect BIOS/UEFI Boot Order (Read-Only)

**Status:** In Progress  
**Device:** Dell Latitude 5580  
**Lab type:** Read-only firmware inspection; no configuration changes.

## Objective
Enter firmware setup safely, inspect the boot order and detected Windows boot entry or internal drive, then exit without saving any changes.

## Safety Rules
- Save open work before restarting.
- Do not change Boot Sequence, Boot List Option, UEFI/Legacy mode, Secure Boot, SATA operation, TPM, passwords, or any other setting.
- Do not choose Save Changes or Apply.
- If a setup password, BitLocker recovery screen, warning, or unfamiliar prompt appears, stop and ask for guidance.
- Record only the relevant boot-entry names. Do not publish Service Tag, serial number, asset tag, or other device identifiers.

## Manufacturer Instructions
For the Dell Latitude 5580, Dell documents pressing **F2** immediately after the Dell logo appears to enter System Setup. The **F12** key opens the one-time boot menu; it is not required for this inspection.

Official reference: [Dell Latitude 5580 Owner's Manual — System Setup](https://dl.dell.com/topicspdf/latitude-15-5580-laptop_owners-manual_en-us.pdf)

## Procedure

1. Read the Dell manual and identify the F2 setup key.
2. Save work and restart. Tap F2 as soon as the Dell logo appears.
3. Locate the Boot Sequence / Boot Order section. Observe only; do not select or alter values.
4. Record whether the list shows **Windows Boot Manager**, an internal HDD/SSD entry, or another boot entry. If neither expected item appears, record exactly what is shown and stop for review.
5. Exit using the option that discards changes / exits without saving. Never choose Save Changes.
6. Allow Windows to start normally and verify successful boot.

## Results Record

| Item | Observation |
|---|---|
| Firmware setup entered with F2 | Pending |
| Boot mode shown (UEFI / Legacy / not visible) | Pending |
| Windows Boot Manager visible | Pending |
| Internal HDD/SSD entry visible | Pending |
| Other boot entries | Pending |
| Exited without saving | Pending |
| Windows restarted successfully | Pending |

## Verification
The lab is complete only after the system exits firmware setup without saving and Windows starts as it did before the inspection.

## Important Interpretation
A Windows Boot Manager entry is normally associated with UEFI boot. On a system configured for Legacy boot, the firmware may instead list the internal HDD/SSD directly. The absence of the exact label "Windows Boot Manager" does not by itself prove the drive is missing or faulty; interpret the result alongside the boot mode and detected drive information.

## Completion Status
Do not mark this lab complete until the learner reports the observed entries and confirms Windows booted successfully afterward.
