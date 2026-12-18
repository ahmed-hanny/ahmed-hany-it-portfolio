# Interview Questions — BIOS and UEFI

1. **What is BIOS firmware?**  
   Traditional PC firmware that initializes hardware and starts the boot process.

2. **What is UEFI?**  
   Unified Extensible Firmware Interface, the modern firmware standard that provides an EFI boot manager and supports features such as Secure Boot.

3. **What is the difference between Legacy and UEFI boot modes?**  
   Legacy uses the traditional BIOS-compatible boot chain, commonly with MBR. UEFI loads EFI boot applications, commonly from an EFI System Partition on a GPT Windows system disk.

4. **What is the difference between MBR and GPT?**  
   They are disk partitioning schemes, not firmware modes. MBR is older and limited in disk size and partition entries; GPT supports much larger disks and more partitions.

5. **Does changing Legacy to UEFI automatically convert MBR to GPT?**  
   No. Firmware mode and partition style are separate. The disk and boot files must be prepared for UEFI boot.

6. **What can happen if you switch a Legacy/MBR Windows installation directly to UEFI?**  
   Windows may fail to boot and firmware may report No Bootable Device.

7. **What is Secure Boot?**  
   A UEFI security feature that checks boot components against trusted signatures/policies before allowing them to run.

8. **What is an EFI System Partition (ESP)?**  
   A dedicated partition that stores EFI boot applications, including Windows boot files on a typical UEFI Windows installation.

9. **What is Windows Boot Manager?**  
   A Windows boot entry/application that UEFI firmware commonly lists as a selectable boot option.

10. **If Windows Boot Manager is absent in Legacy mode, does that prove the SSD is faulty?**  
    No. Legacy firmware may list the internal drive by its model/name instead.

11. **What does MBR2GPT validate do?**  
    It checks whether a Windows system disk's layout meets the tool's conversion requirements without converting the disk.

12. **What should you do after MBR2GPT reports validation failed?**  
    Stop. Review the relevant logs to identify the exact cause. Do not run conversion or change firmware mode.

13. **What is CSM?**  
    Compatibility Support Module, a UEFI firmware feature that can provide support for legacy boot methods.

14. **What key opens BIOS/System Setup on the Dell Latitude 5580?**  
    F2 immediately after the Dell logo appears. F12 opens the one-time boot menu.

15. **What is the safest way to inspect boot settings on a user's working laptop?**  
    Save work, enter setup using the manufacturer's instructions, observe only, make no changes, exit without saving, and confirm Windows boots normally.
