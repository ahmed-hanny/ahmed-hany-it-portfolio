# Practical Lab — Diagnose a First-Boot Scenario

**Status:** Completed — guided diagnostic simulation.  
**Lab type:** Scenario-based reasoning and customer communication.  
**Physical activity:** None. No desktop was assembled, no BIOS/UEFI settings were changed, and no internal components were inspected. The learner's Dell Latitude 5580 was not opened or modified.

## Objective

Diagnose a new desktop PC displaying **“Non-system disk or disk error”** by gathering information, forming hypotheses, checking evidence in a safe order, and knowing when to escalate.

## Scenario

A customer has assembled a new desktop computer. On startup, the screen displays:

`Non-system disk or disk error`

The technician must not assume a root cause from the message alone.

## Initial hypotheses and evidence

| Hypothesis | Evidence to collect |
|---|---|
| Operating system is not installed | Ask the customer; check installation records; confirm whether this is the first boot and whether an OS was installed |
| Boot Order is incorrect | Inspect Boot Options and the current boot priority; check for Windows Boot Manager on a typical UEFI Windows installation |
| Storage drive is not detected | Check BIOS/UEFI Storage Information for the SSD/HDD |

## Guided Questions and Answers

### Q1. What is your first step before changing settings or opening the device, and why?

**Learner's answer (summary):** Ask the customer how the PC was assembled and whether a cable or connector may have been missed or connected incorrectly.

**Refined answer:** Begin by gathering information. Record the exact error, ask when it started, whether the PC ever booted successfully, whether Windows was installed, what changed recently, and whether any USB/removable media is connected. Ask about the assembly history, but do not assume a cable fault before checking evidence. This avoids unnecessary changes and helps choose the correct diagnostic path.

### Q2. The SSD is visible in BIOS/UEFI Storage Information, but Windows Boot Manager is absent. The customer says this is a new PC and Windows has never been installed. What is the most likely explanation, and what would you do next?

**Learner's answer (summary):** The likely issue is that Windows has not been installed yet.

**Refined answer:** Correct. If the drive is detected and the customer confirms no OS was installed, the likely explanation is that there is no Windows boot environment yet. Confirm the target drive and data status, obtain authorization, then use approved Windows installation media if installation is required. Important: missing Windows Boot Manager alone is not absolute proof that Windows was never installed; missing/damaged boot files or a boot-mode mismatch are alternatives.

### Q3. The customer says Windows was installed, the PC worked, but after a restart “Non-system disk” appeared. What new possibilities should you consider, and what should you check first?

**Learner's answer (summary):** The learner initially did not know and worked through the possibilities with guidance.

**Refined answer:** Consider a changed Boot Order, removable media selected first, missing/damaged Windows Boot Manager or boot files, changed firmware configuration, or an intermittently detected/failing drive. First record the exact message and ask what changed. Then inspect whether the SSD is detected in Storage Information and whether Windows Boot Manager is available. Do not assume Windows disappeared or reinstall it immediately.

### Q4. The SSD is detected, Windows Boot Manager is available, but an unused USB device is first in Boot Order. What would you do, and why?

**Learner's answer (summary):** Remove the unused USB device from boot priority and make Windows Boot Manager the first option.

**Refined answer:** Correct, provided the USB device is not intended for booting and the change is authorized. Set Windows Boot Manager as the first boot option, save the setting, and restart. On a typical UEFI Windows installation, Windows Boot Manager is preferred over selecting the physical SSD by name. Do not remove business-critical removable media without approval.

### Q5. The SSD is absent from BIOS/UEFI Storage Information. Would you change Boot Order or investigate storage detection first? Why?

**Learner's answer (summary):** Investigate the storage device because it is not appearing in Storage Information.

**Refined answer:** Correct. If firmware cannot detect the SSD, changing Boot Order will not solve the detection problem. Possible causes include SATA Data/Power connections for a 2.5-inch SATA SSD, M.2 seating or compatibility, a faulty drive/cable/port, or a controller/motherboard issue. These are hypotheses only; verify safely and escalate if internal inspection is outside your authorization or skill.

## Safe Diagnostic Order

1. Record the exact error and gather customer history.
2. Ask about connected USB/removable boot devices and recent changes.
3. Enter BIOS/UEFI using the manufacturer's method.
4. Check whether the SSD/HDD appears in Storage Information.
5. If the drive is detected, inspect Boot Options and Boot Order; check Windows Boot Manager on a typical UEFI Windows installation.
6. Confirm whether an OS was installed. Do not infer installation state solely from the missing boot entry.
7. Only consider repair or installation after confirming the target drive, data/backup status, and customer authorization.
8. Stop and escalate if internal inspection or repair is outside your authorization or competence.

## When to Stop and Escalate

- Internal hardware inspection is outside the technician's training or authorization.
- Suspected electrical damage, burning smell, liquid damage, unusual heat, or repeated power failure.
- Customer approval is missing for opening the case or performing data-affecting actions.
- Warranty or organizational policy requires an authorized repair provider.
- The technician is unsure how to inspect or handle internal power/data connections safely.

For authorized internal inspection: shut down, switch off and disconnect AC power, follow ESD precautions, and use the exact manufacturer manual. Never open the PSU.

## Verification Criteria

The learner demonstrated the ability to:
- Gather customer information before changing settings.
- Explain why an undetected SSD must be investigated before Boot Order.
- Distinguish a detected SSD from a valid boot entry.
- Identify an incorrect boot priority as a possible cause.
- Avoid claiming a root cause without supporting evidence.
- Recognize when to stop and escalate.

**Completion scope:** This lab is complete as a guided diagnostic simulation only. No physical assembly, live BIOS test, drive inspection, Windows installation, or repair was performed.

## Key Takeaway

**First determine whether firmware detects the drive. Then inspect boot entries and Boot Order. Finally confirm the OS installation state.** Use evidence to choose the next step; never format or reinstall Windows just because a boot error appears.
