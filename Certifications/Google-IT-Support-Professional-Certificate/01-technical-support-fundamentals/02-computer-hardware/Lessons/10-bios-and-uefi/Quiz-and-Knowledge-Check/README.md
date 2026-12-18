# Quiz and Knowledge Check — BIOS and UEFI

## Multiple Choice

### Q1. What does UEFI stand for?
A. Universal External Firmware Interface  
B. Unified Extensible Firmware Interface  
C. Universal EFI Integration  
D. Unified Electronic File Interface  

**Answer:** B

### Q2. Which pair is commonly used for a modern Windows UEFI installation?
A. Legacy + MBR  
B. UEFI + GPT  
C. Legacy + GPT only  
D. BIOS + FAT16  

**Answer:** B

### Q3. What does MBR describe?
A. Firmware mode  
B. A Windows edition  
C. A disk partitioning scheme  
D. A device driver  

**Answer:** C

### Q4. What is the purpose of Secure Boot?
A. Increase CPU frequency  
B. Verify trusted boot components  
C. Convert MBR to GPT  
D. Repair bad sectors  

**Answer:** B

### Q5. What may happen if you switch a Legacy/MBR Windows installation directly to UEFI?
A. Windows always converts automatically  
B. The laptop gains more RAM  
C. Windows may fail to boot  
D. The SSD is automatically formatted  

**Answer:** C

### Q6. What does the MBR2GPT /validate command do?
A. Converts the disk  
B. Deletes old partitions  
C. Checks whether the disk layout meets conversion requirements  
D. Changes the firmware mode  

**Answer:** C

### Q7. On a Dell Latitude 5580, which key opens System Setup?
A. F1  
B. F2  
C. F8  
D. F12  

**Answer:** B

### Q8. If Windows Boot Manager is not listed while the system is in Legacy mode, what is the best interpretation?
A. The SSD is definitely dead  
B. Windows must be reinstalled  
C. Firmware may list the internal drive directly  
D. Secure Boot is broken  

**Answer:** C

## Short Answer

1. Explain the difference between firmware boot mode and disk partition style.  
   **Expected:** Legacy/UEFI are firmware boot modes; MBR/GPT are partition-table formats on a disk.

2. Why should you not switch a working Legacy/MBR laptop to UEFI without preparation?  
   **Expected:** The current Windows boot files and disk layout may not support UEFI boot, causing a no-boot condition.

3. What should you do after MBR2GPT validation fails?  
   **Expected:** Stop and inspect the logs for the exact reason; do not convert or change firmware settings.

4. What is the safe exit procedure after read-only BIOS inspection?  
   **Expected:** Exit/discard changes without saving, then confirm Windows starts normally.

## Knowledge Check — Case Study

A user's laptop reports BIOS Mode: Legacy. Disk Management shows the system disk as MBR. A technician runs:

```cmd
mbr2gpt /validate /disk:0 /allowFullOS
```

The command returns `Disk layout validation failed`.

**What should the technician do next?**

**Expected answer:** Do not run `/convert` and do not switch the firmware to UEFI. Review the relevant MBR2GPT log to determine the exact validation failure. If the user does not want to continue conversion troubleshooting, leave the working Legacy/MBR configuration unchanged.
