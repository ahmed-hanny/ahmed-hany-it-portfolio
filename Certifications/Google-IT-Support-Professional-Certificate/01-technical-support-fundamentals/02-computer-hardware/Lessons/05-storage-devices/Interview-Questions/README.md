# Interview Questions — Lesson 05: Storage Devices

**Course:** Technical Support Fundamentals  
**Unit:** 02 — Computer Hardware  
**Lesson:** 05 — Storage Devices

Use these questions to practise explaining storage concepts in clear IT Support language. The suggested answers are study guides: try answering aloud before reading them.

## Core Concepts

### 1. What is the difference between an HDD and an SSD?

**Suggested answer:** An HDD stores data magnetically on rotating platters and uses moving read/write heads. An SSD stores data in flash memory and has no moving mechanical parts. SSDs generally provide lower access latency and faster boot and application-loading experiences than traditional HDDs.

### 2. What does RPM mean in an HDD?

**Suggested answer:** RPM means Revolutions Per Minute. It describes how many times the HDD platters rotate in one minute. Common examples are 5,400 RPM and 7,200 RPM. RPM describes rotational speed, not storage capacity.

### 3. Why does an HDD have mechanical access delays?

**Suggested answer:** The platters must rotate and the read/write heads must move to the required location. Those mechanical movements introduce waiting time before the requested data can be accessed.

### 4. Why is an SSD generally more resistant to physical shock than a traditional HDD?

**Suggested answer:** An SSD uses flash memory and does not contain spinning platters or moving read/write heads. A traditional HDD has mechanical parts that can be affected by physical shock, especially while operating.

### 5. What is a hybrid drive?

**Suggested answer:** A hybrid drive combines a traditional magnetic HDD with a smaller flash-memory cache. The flash cache can speed access to selected or frequently used data, while the HDD provides the main storage capacity.

## Interfaces, Protocols, and Form Factors

### 6. What is ATA?

**Suggested answer:** ATA, or Advanced Technology Attachment, is a family of interfaces used to connect storage devices to computers. SATA is the serial form of ATA and became common in modern storage connections.

### 7. What is SATA?

**Suggested answer:** SATA stands for Serial ATA. It is an interface used by many HDDs and SSDs. In a typical desktop 2.5-inch SATA drive installation, the SATA data cable and power connection are separate.

### 8. What is NVMe?

**Suggested answer:** NVMe stands for Non-Volatile Memory Express. It is a protocol designed for non-volatile storage such as SSDs and commonly communicates over PCIe. It supports high-performance, low-latency storage access.

### 9. What is the difference between SATA and NVMe?

**Suggested answer:** SATA is a storage interface commonly used by HDDs and SATA SSDs. NVMe is a storage protocol commonly used by SSDs over PCIe. They are not interchangeable terms, and the drive and computer must support the same connection type.

### 10. Is every M.2 SSD an NVMe SSD?

**Suggested answer:** No. M.2 describes a physical form factor and connector family. An M.2 SSD may use SATA or PCIe/NVMe, depending on its design and the system's supported slot configuration. I would verify the exact model and OEM documentation.

### 11. What is the difference between a 2.5-inch, 3.5-inch, and M.2 drive?

**Suggested answer:** These names describe physical form factors. A 2.5-inch drive is a compact drive commonly used in laptops; 3.5-inch drives are common in desktops; M.2 is a compact module that connects to a compatible M.2 slot. The form factor alone does not identify the drive's interface or protocol.

## Windows Inspection and Troubleshooting

### 12. How would you identify whether a Windows computer has an HDD or SSD?

**Suggested answer:** I would open Task Manager, select Performance, and inspect the Disk section. Windows may show the drive type and model. I would record the exact model and verify its specifications if I also need to identify the interface.

### 13. How would you confirm whether a drive is SATA or NVMe?

**Suggested answer:** I would first identify the exact drive model through Task Manager, Device Manager, or System Information. Then I would consult the manufacturer's official datasheet and the computer manufacturer's storage documentation. I would not rely only on the M.2 shape or a generic Windows hardware-ID prefix.

### 14. What is the difference between a physical disk, a partition, and a volume?

**Suggested answer:** A physical disk is the actual storage device. A partition is a defined region of that disk. A volume is a formatted storage area that Windows can mount and assign a drive letter to. One physical disk may contain multiple partitions and volumes, such as C: and D:.

### 15. Why should you back up data before replacing a storage drive?

**Suggested answer:** Replacing or migrating a drive can result in data loss if something goes wrong. A verified backup and a known recovery plan help protect user data and allow the system to be restored.

### 16. What checks should you complete before recommending a storage upgrade?

**Suggested answer:** I would confirm the user's actual problem and storage needs, identify the current drive model and capacity, check drive health using an appropriate diagnostic, verify backup and recovery readiness, and confirm the computer supports the proposed drive's interface, form factor, capacity, and physical installation requirements.

### 17. Does a low free-space figure automatically mean the SSD must be replaced?

**Suggested answer:** No. First I would determine what is using the space, how much capacity the user actually needs, and whether the issue can be resolved through approved storage management. A purchase recommendation should not be based on one capacity number alone.

### 18. Does a SCSI prefix in Device Manager's Hardware IDs prove that the installed physical drive is a SCSI drive?

**Suggested answer:** No. A Windows Hardware ID can use SCSI-style naming through the storage driver or device-enumeration layer. I would use the exact drive model and manufacturer specifications to determine the physical interface.

## Scenario-Based Interview Questions

### 19. A user says: "My laptop is slow. Should I buy an NVMe SSD?"

**Suggested answer:** I would not recommend a purchase immediately. I would gather information about the symptoms, inspect CPU, memory, storage activity, free space, and relevant errors, then identify the installed drive model and the laptop's supported storage options. I would also check the user's needs, backup status, and compatibility before preparing a recommendation.

### 20. A user has C: and D: drives in File Explorer. Does that prove the computer has two physical drives?

**Suggested answer:** No. C: and D: may be separate volumes or partitions on one physical disk. I would use Disk Management to inspect the physical-disk layout and determine how the volumes are arranged.

### 21. A drive is M.2-shaped. Can you assume that it supports NVMe?

**Suggested answer:** No. M.2 can support different interfaces. I would identify the exact SSD model and check the drive and motherboard/laptop manufacturer's specifications for SATA or PCIe/NVMe support.

### 22. You identify a 256 GB SanDisk SSD in a user's computer. What would you include in your report?

**Suggested answer:** I would record the exact model, SSD type, capacity reported by Windows, physical disk and partition layout, and the manufacturer-confirmed interface. I would distinguish confirmed facts from unverified items such as SMART health and backup status, and avoid recommending a replacement without evidence of need.

## Practice Checklist

- [ ] I can explain HDD, SSD, and hybrid drives without mixing their technologies.
- [ ] I can explain RPM and when it applies.
- [ ] I can distinguish SATA, PCIe, NVMe, and M.2.
- [ ] I can explain the 2.5-inch, 3.5-inch, and M.2 form factors.
- [ ] I can inspect Disk Management without modifying partitions.
- [ ] I can identify a drive model and verify its interface from manufacturer specifications.
- [ ] I can provide a storage recommendation that includes user requirements, health, backup, and compatibility.

---

*Suggested answers are learning aids. The learner should practise explaining the reasoning in their own words.*
