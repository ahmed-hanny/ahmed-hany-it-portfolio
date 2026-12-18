# Quiz and Knowledge Check — GPU, Peripherals and First Boot

Choose the best answer. Suggested answers are provided at the end.

## Multiple-choice questions

### 1. What does POST refer to?
A. Installing Windows  
B. Initial firmware hardware checks during startup  
C. Updating a graphics driver  
D. Formatting a storage drive

### 2. Which statement about a lit power LED is correct?
A. It proves Windows loaded  
B. It proves the SSD is healthy  
C. It does not prove POST completed  
D. It confirms the Boot Order is correct

### 3. What does Storage Information in BIOS/UEFI primarily help verify?
A. Whether Windows is activated  
B. Whether firmware detects a storage device  
C. Whether the monitor input is correct  
D. Whether the GPU driver is installed

### 4. What does Boot Order control?
A. The order of RAM slots  
B. The order in which firmware tries boot devices/entries  
C. The speed of the CPU fan  
D. The monitor refresh rate

### 5. On a typical UEFI Windows installation, which boot entry is commonly used?
A. USB Controller  
B. Windows Boot Manager  
C. SATA Power  
D. PCIe Network Adapter

### 6. A new PC detects its SSD, but Windows Boot Manager is absent. The customer confirms Windows has never been installed. What is the most likely explanation?
A. The CPU is missing  
B. No Windows boot environment has been installed  
C. The monitor is defective  
D. The PSU is too powerful

### 7. Why is missing Windows Boot Manager not conclusive proof that Windows was never installed?
A. It may be hidden by the monitor  
B. Boot files/entry may be damaged or firmware mode may not match  
C. It always means the SSD is physically broken  
D. It means the GPU is incompatible

### 8. Windows worked previously, but now “Non-system disk” appears. What should you check early?
A. Whether the PC case is the right color  
B. Storage detection and current Boot Order/boot entries  
C. Whether the RAM brand matches the GPU  
D. Whether the monitor is 4K

### 9. The SSD is detected, Windows Boot Manager is available, but an unused USB device is first in Boot Order. What is the most appropriate action?
A. Format the SSD  
B. Replace the motherboard  
C. Set Windows Boot Manager first, if authorized and appropriate  
D. Change UEFI to Legacy without checking

### 10. The SSD is absent from Storage Information. What should you prioritize?
A. Reordering boot entries  
B. Investigating storage detection  
C. Reinstalling GPU drivers  
D. Changing the monitor input

### 11. Why will changing Boot Order not fix an undetected SSD?
A. Boot Order changes RAM speed  
B. Firmware cannot select a drive it does not detect  
C. Boot Order installs Windows  
D. It changes the SATA cable

### 12. Which two connections does a typical 2.5-inch SATA SSD require?
A. HDMI and USB  
B. SATA Data and SATA Power  
C. Ethernet and DisplayPort  
D. CPU_FAN and SYS_FAN

### 13. Before recommending Windows installation, what should you confirm?
A. The case fan color  
B. The target drive, OS state, data/backup status, and customer authorization  
C. The user's preferred wallpaper  
D. The GPU brand only

### 14. Which is the safest response when internal inspection is outside your training or authorization?
A. Open the PSU  
B. Keep power cycling  
C. Stop and escalate to a qualified technician  
D. Guess which cable is loose

### 15. Which information is most useful in a troubleshooting record?
A. Only the final fix  
B. Exact error, customer statements, checks, evidence, action, and verification  
C. Only the computer brand  
D. Only the technician's first guess

## Short knowledge checks

### 16. Explain the difference between Storage Information and Boot Options.

### 17. Why does Windows Boot Manager commonly appear on UEFI Windows systems?

### 18. Give two possible explanations for an SSD being detected while Windows Boot Manager is absent.

### 19. Why should you not immediately install Windows when a customer reports “Non-system disk”?

### 20. Name two conditions that should make a technician stop and escalate before opening a PC.

---

## Answer key

| Question | Correct answer |
|---|---|
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | C |
| 10 | B |
| 11 | B |
| 12 | B |
| 13 | B |
| 14 | C |
| 15 | B |

### Suggested points for short answers

- **16:** Storage Information shows detected physical storage devices; Boot Options lists firmware boot entries and priorities.
- **17:** Windows Boot Manager is the UEFI boot entry commonly used to launch the installed Windows bootloader.
- **18:** Windows may not have been installed; alternatively, the boot entry/files may be missing or damaged, or the firmware mode may not match.
- **19:** The drive may contain data or an existing Windows installation. Confirm OS state, target drive, backup/data status, and authorization before installation or formatting.
- **20:** Examples: lack of training/authorization, suspected electrical or physical damage, warranty restrictions, or lack of customer approval.
