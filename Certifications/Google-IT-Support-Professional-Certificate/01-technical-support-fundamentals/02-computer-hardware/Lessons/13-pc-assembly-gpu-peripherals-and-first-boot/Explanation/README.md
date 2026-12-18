# Explanation — PC Assembly (3): GPU, Peripherals and First Boot

**Original course reference:** Unit 02, Lesson 17  
**GitHub portfolio sequence:** Lesson 13

## 1. Graphics Card (GPU) Installation Considerations

A desktop graphics card is normally installed in a compatible PCI Express x16-length slot on the motherboard. Before selecting or installing a card, verify:

- The motherboard has a compatible PCIe slot.
- The card's length, thickness, and height fit the case.
- The PSU has sufficient capacity and the correct PCIe power connectors, if required by the card.
- The card is seated correctly and secured to the case.
- Any required GPU power connector is connected according to the GPU and PSU manuals.

Never force a card or power connector. Follow the exact motherboard, GPU, case, and PSU manuals. A graphics card's physical fit and power requirements are separate compatibility checks.

## 2. Connecting Peripherals

Typical first-boot peripheral connections include:

- Keyboard and mouse: usually USB.
- Monitor: HDMI or DisplayPort, using an output supported by the GPU or motherboard.
- Network: Ethernet or Wi-Fi, depending on the system configuration.

If the computer powers on but the display remains blank, check the monitor's power, selected input source, cable seating, and whether the cable is connected to the intended graphics output. A display issue does not automatically mean the PC failed to power on.

## 3. Power-On, POST, Firmware, and Operating-System Boot

These are related but different stages:

1. **Power-on:** the system receives power and begins startup.
2. **POST (Power-On Self-Test):** firmware performs initial hardware checks.
3. **BIOS/UEFI configuration and boot selection:** firmware identifies available boot devices and selects a boot entry according to the boot configuration.
4. **Bootloader and operating system:** the selected boot process loads the operating system.

A lit power LED only confirms a limited power indication; it does not prove POST completed or that Windows loaded successfully.

The BIOS/UEFI firmware is responsible for early hardware initialization and boot selection. Windows is not required for the motherboard or CPU to begin their initial startup process.

## 4. What “Non-system Disk or Disk Error” Means

This message generally means the computer did not find a valid bootable device or boot path. It does not identify one root cause by itself.

Common possibilities include:

- No operating system has been installed on the target drive.
- Boot Order points to an unsuitable device, such as a USB drive with no bootable media.
- The internal drive is not detected by BIOS/UEFI.
- The drive is detected, but its boot entry or boot files are missing or damaged.
- Firmware boot mode or boot configuration does not match the installed system.

Do not assume the SSD is empty merely because it is not detected. An SSD can contain data and still be temporarily or permanently undetectable to the firmware.

## 5. Storage Detection vs. Boot Entry

These checks answer different questions:

- **Storage Information:** can the firmware detect the physical storage device?
- **Boot Options / Boot Order:** does the firmware have a valid boot option, and which option will it try first?
- **Windows Boot Manager:** on a typical UEFI Windows installation, this is the firmware boot entry used to start Windows.

### Scenario A — SSD detected, Windows Boot Manager absent, new PC

The SSD is visible in firmware, but Windows Boot Manager is not listed. If the customer confirms the computer is new and Windows has never been installed, the likely explanation is that no operating system has been installed yet.

However, absence of Windows Boot Manager alone is not conclusive proof. The system could also have a damaged/missing boot entry or boot files, or a boot-mode mismatch. Confirm installation history before proceeding.

If Windows is not installed, use approved installation media only after confirming the target drive and obtaining authorization. Never format or install over a drive without confirming data status and customer approval.

### Scenario B — Windows was working, then “Non-system disk” appears

If Windows previously booted successfully, do not immediately assume it was never installed. Possible causes include:

- Boot Order changed.
- A removable USB device is being selected first.
- Windows Boot Manager is missing or damaged.
- The drive is intermittently detected or has developed a fault.
- Firmware boot configuration changed.

First record the exact error and ask what changed. Then check whether the SSD is detected and whether Windows Boot Manager is available.

### Scenario C — SSD is not detected in BIOS/UEFI

If the SSD is absent from Storage Information, prioritize the storage-detection problem. Changing Boot Order cannot make an undetected drive appear.

Possible causes depend on the drive type:
- 2.5-inch SATA SSD: SATA data connection, SATA power connection, drive, port, or controller issue.
- M.2 SSD: seating, compatibility, slot configuration, drive, or motherboard issue.

These are possibilities, not confirmed causes. Do not open the device unless authorized and qualified to do so safely.

## 6. A Safe Diagnostic Workflow

1. **Gather information:** record the exact message, when it began, whether the PC ever booted successfully, and any recent hardware or firmware changes.
2. **Check removable media:** ask whether USB drives or other external boot devices are connected. Do not remove business-critical media without approval.
3. **Check storage detection:** enter BIOS/UEFI using the manufacturer's approved method and see whether the SSD/HDD appears in Storage Information.
4. **If the drive is detected:** inspect Boot Options and Boot Order. On a typical UEFI Windows system, check for Windows Boot Manager.
5. **Confirm OS installation state:** ask the customer or check the installation record. Distinguish “no OS installed” from “OS installed but boot entry/files are unavailable.”
6. **Choose an authorized next step:** only consider OS installation or repair after confirming the target drive, data status, backup status where relevant, and customer authorization.
7. **Escalate when necessary:** stop if internal hardware inspection is outside your authorization or competence, if damage is suspected, or if safe handling cannot be assured.

## 7. When to Stop and Escalate

Stop before opening the case if:
- You are not trained or authorized to inspect internal components.
- The computer is under warranty and opening it may affect support terms.
- There are signs of electrical damage, burning smell, unusual heat, liquid damage, or repeated power failures.
- The customer has not authorized internal inspection or possible data-affecting work.
- You are unsure about the correct power/data cabling or component handling.

For authorized internal inspection, shut down, switch off and disconnect AC power, follow ESD precautions, and consult the exact hardware manuals. Never open a PSU.

## 8. Key Terms

| Term | Meaning |
|---|---|
| GPU | Graphics Processing Unit; renders graphics and drives supported display outputs |
| PCIe x16 slot | A PCI Express slot commonly used for desktop graphics cards |
| POST | Initial firmware hardware checks during startup |
| BIOS/UEFI | Firmware that initializes hardware and manages boot selection |
| Storage Information | Firmware page showing detected storage devices |
| Boot Order | Priority list used by firmware to choose a boot device |
| Windows Boot Manager | UEFI boot entry commonly used to start Windows |
| Bootable device | A device or boot path containing valid startup software |
| Non-system disk | Error indicating no valid boot target was selected or found |

## References

- [MSI PRO B650-S WIFI — Official User Guide (PDF)](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf)
- [MSI PRO B650-S WIFI — Official Specifications](https://www.msi.com/Motherboard/PRO-B650-S-WIFI/Specification)

The MSI references are relevant to the illustrative motherboard used in earlier virtual assembly lessons. Always use the exact manual for the actual system being serviced.
