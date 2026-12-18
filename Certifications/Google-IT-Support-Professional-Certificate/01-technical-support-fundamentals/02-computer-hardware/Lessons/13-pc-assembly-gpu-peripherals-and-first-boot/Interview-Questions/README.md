# Interview Questions — GPU, Peripherals and First Boot

## GPU and Peripherals

### 1. What should you check before installing a graphics card?
**Suggested answer:** Confirm motherboard PCIe compatibility, case clearance, PSU capacity, required power connectors, and the manufacturer's installation instructions.

### 2. What is the purpose of a PCIe x16 slot?
**Suggested answer:** It provides a PCI Express connection commonly used by desktop graphics cards. The physical slot and electrical lane configuration should be checked against the motherboard specifications.

### 3. What should you check if the PC powers on but the monitor shows no image?
**Suggested answer:** Check monitor power, selected input, cable seating, correct GPU or motherboard output, and whether the system appears to complete POST. Avoid assuming the cause without evidence.

### 4. Does a lit power LED prove that POST completed?
**Suggested answer:** No. It only indicates a power-related status. It does not prove that POST completed or that the operating system booted.

## First Boot and Troubleshooting

### 5. What does “Non-system disk or disk error” generally indicate?
**Suggested answer:** Firmware did not find or select a valid bootable device or boot path. Possible causes include an incorrect Boot Order, no installed OS, an undetected drive, or a missing/damaged boot entry.

### 6. What is the difference between Storage Information and Boot Options?
**Suggested answer:** Storage Information indicates whether firmware detects a physical storage device. Boot Options lists boot entries the firmware can attempt. A detected SSD does not guarantee a valid boot entry exists.

### 7. What does Windows Boot Manager do?
**Suggested answer:** It is the UEFI boot entry commonly used to start an installed Windows system.

### 8. If a new PC detects its SSD but has no Windows Boot Manager, what is one likely explanation?
**Suggested answer:** If Windows has never been installed, the likely explanation is that no Windows boot environment has been created yet. Confirm installation history; a missing/damaged boot entry or boot-mode mismatch is also possible.

### 9. Why is absence of Windows Boot Manager not absolute proof that Windows is not installed?
**Suggested answer:** The boot entry or boot files may be missing/damaged, or firmware boot configuration may not match the installation.

### 10. If Windows worked previously but the PC now shows “Non-system disk,” what should you consider?
**Suggested answer:** A changed Boot Order, removable media being selected first, missing/damaged Windows Boot Manager, changed firmware configuration, or an intermittently detected/failing drive.

### 11. If the SSD is visible but USB is first in Boot Order, what is the appropriate action?
**Suggested answer:** If the USB device is not intended for booting and Windows Boot Manager is present, set Windows Boot Manager as the first boot option, save the change, and restart. Do not remove business-critical media without approval.

### 12. If the SSD is absent from Storage Information, should you start by changing Boot Order?
**Suggested answer:** No. First investigate why firmware cannot detect the drive. Boot Order cannot select a drive that firmware does not detect.

### 13. What are possible causes of a SATA SSD not being detected?
**Suggested answer:** A loose or disconnected SATA Data cable, missing SATA Power, a faulty cable/drive/port, or a controller issue. These are hypotheses to verify, not assumptions.

### 14. What are possible causes of an M.2 SSD not being detected?
**Suggested answer:** Improper seating, slot compatibility or configuration, a faulty drive, or a motherboard/slot issue.

### 15. Why should you record the exact error message?
**Suggested answer:** Different messages indicate different stages or failure types. Exact wording helps avoid guessing and supports a reliable troubleshooting record.

### 16. What should you ask the customer before troubleshooting a first-boot error?
**Suggested answer:** When the issue began, whether the computer ever booted successfully, whether hardware or firmware settings changed, whether USB media is connected, and whether an OS was installed.

### 17. Why should you confirm whether Windows was installed before recommending installation?
**Suggested answer:** Installing or formatting can overwrite data. Confirm the OS state, target drive, data/backup status, and customer authorization first.

### 18. When should an IT support technician stop and escalate?
**Suggested answer:** When internal inspection is outside their training or authorization, when damage or electrical risk is suspected, when data-affecting actions lack approval, or when safe handling cannot be assured.

### 19. What is a safe approach before authorized internal component inspection?
**Suggested answer:** Shut down, switch off and disconnect AC power, follow ESD precautions, consult the exact manufacturer manual, and never open the PSU.

### 20. Why is changing UEFI/Legacy mode without evidence a poor troubleshooting step?
**Suggested answer:** The installed OS and partition/boot configuration may depend on the current mode. An arbitrary change can make a previously bootable installation fail to start.

## Customer Communication

### 21. How would you explain the difference between an undetected SSD and an SSD with no bootable OS?
**Suggested answer:** If the SSD is not detected, firmware cannot currently see the physical drive. If it is detected but has no valid boot entry, the drive is visible but firmware cannot find a valid startup path on it.

### 22. What should be documented after resolving a first-boot issue?
**Suggested answer:** The exact symptom, customer statements, checks performed, evidence found, root cause, approved corrective action, verification result, and any escalation.
