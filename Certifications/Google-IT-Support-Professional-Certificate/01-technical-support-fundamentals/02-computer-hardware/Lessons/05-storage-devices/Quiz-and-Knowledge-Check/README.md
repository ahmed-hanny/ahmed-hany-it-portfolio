# Quiz & Knowledge Check — Lesson 05: Storage Devices

**Course:** Technical Support Fundamentals  
**Unit:** 02 — Computer Hardware  
**Lesson:** 05 — Storage Devices

Answer each question before opening its answer explanation. The quiz is for self-review; no score is recorded until the learner submits answers for checking.

## Multiple-Choice Questions

### Q1. Which storage device uses rotating magnetic platters?

A. SSD  
B. HDD  
C. NVMe protocol  
D. M.2 connector

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — HDD.**

An HDD stores data magnetically on rotating platters and uses moving read/write heads.
</details>

### Q2. What does RPM measure in a traditional HDD?

A. Storage capacity  
B. Data encryption strength  
C. Platter revolutions per minute  
D. SSD read latency

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C — Platter revolutions per minute.**

RPM describes the rotational speed of the HDD platters. Examples include 5,400 RPM and 7,200 RPM.
</details>

### Q3. Which statement best describes an SSD?

A. It stores data on spinning platters.  
B. It uses flash memory and has no moving mechanical parts.  
C. It must have an RPM rating.  
D. It can only connect through SATA.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — It uses flash memory and has no moving mechanical parts.**

SSDs use flash memory. They can use different interfaces, including SATA or PCIe/NVMe.
</details>

### Q4. What is a hybrid drive?

A. An HDD combined with a flash-memory cache  
B. Two NVMe SSDs combined into one drive  
C. A removable RAM module  
D. A SATA cable with extra power connectors

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A — An HDD combined with a flash-memory cache.**

A hybrid drive keeps HDD magnetic storage and uses flash memory as a cache for selected data.
</details>

### Q5. What does SATA stand for?

A. Serial Advanced Transfer Access  
B. Solid Access Transfer Architecture  
C. Serial ATA  
D. Storage Array Technology Adapter

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C — Serial ATA.**

SATA is the Serial ATA storage interface.
</details>

### Q6. Which statement about NVMe is correct?

A. It is a 3.5-inch drive size.  
B. It is a storage protocol commonly used over PCIe.  
C. It is the rotational speed of an HDD.  
D. It is another name for every SATA SSD.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — It is a storage protocol commonly used over PCIe.**

NVMe is designed for non-volatile storage devices such as SSDs and commonly uses PCIe.
</details>

### Q7. Is M.2 always NVMe?

A. Yes, every M.2 drive is NVMe.  
B. No, M.2 drives may use SATA or PCIe/NVMe.  
C. Yes, M.2 is another name for SATA III.  
D. No, M.2 is only used by HDDs.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — M.2 drives may use SATA or PCIe/NVMe.**

M.2 describes a physical form factor/connector family, not one specific protocol.
</details>

### Q8. Which item describes a physical form factor?

A. NVMe  
B. AHCI  
C. M.2  
D. SATA protocol

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C — M.2.**

M.2 describes a physical module/connector form factor. SATA and NVMe describe storage connection/protocol technologies.
</details>

### Q9. Which statement about a typical desktop 2.5-inch SATA drive is correct?

A. It uses only a USB cable.  
B. It uses separate SATA data and power connections.  
C. It must use an M.2 slot.  
D. It requires an HDD spindle.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — It uses separate SATA data and power connections.**

A typical desktop SATA drive has a data connection to the motherboard and a separate power connection. Laptop assemblies can use model-specific arrangements.
</details>

### Q10. Which technology contains moving read/write heads?

A. HDD  
B. SSD  
C. NVMe protocol  
D. M.2 connector

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A — HDD.**

An HDD uses an actuator arm and read/write heads to access data on magnetic platters.
</details>

### Q11. Which Windows tool helps you inspect physical disks, partitions, and volumes?

A. Paint  
B. Disk Management  
C. Calculator  
D. Notepad

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — Disk Management.**

Disk Management displays physical disks, partitions, volumes, file systems, and drive letters. For this lab, it must be used in read-only mode.
</details>

### Q12. A computer shows C: and D: in File Explorer. What can you conclude?

A. There must be two physical disks.  
B. The computer has two SSDs.  
C. There are two drive-letter volumes, which may be on one physical disk.  
D. D: must be an external USB drive.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C — There are two drive-letter volumes, which may be on one physical disk.**

A single physical disk can be divided into multiple partitions and volumes. Use Disk Management to inspect the actual layout.
</details>

### Q13. Device Manager shows a Hardware ID beginning with SCSI\Disk. What does this prove?

A. The physical drive is definitely a SCSI device.  
B. The drive is definitely NVMe.  
C. Nothing conclusive about its physical interface; verify the exact model with manufacturer specifications.  
D. The drive is a mechanical HDD.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C — Verify the exact model with manufacturer specifications.**

A SCSI-style Windows Hardware ID does not by itself prove the physical storage interface.
</details>

### Q14. What should be checked before replacing a user's storage drive?

A. Only the drive's color  
B. User requirements, drive model/interface, compatibility, and backup/recovery readiness  
C. Only the Windows wallpaper  
D. Only the current read speed in Task Manager

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — User requirements, drive model/interface, compatibility, and backup/recovery readiness.**

A safe recommendation requires a clear need, verified device compatibility, and a backup/recovery plan. Drive health should also be checked when relevant.
</details>

### Q15. A laptop contains an M.2 SSD. What is the correct next step if you need to know whether it is SATA or NVMe?

A. Assume it is NVMe because it is M.2.  
B. Assume it is SATA because it is in a laptop.  
C. Identify the exact model and check the official manufacturer specifications and laptop documentation.  
D. Format the SSD to reveal the interface.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C — Identify the exact model and check the official manufacturer specifications and laptop documentation.**

The M.2 form factor alone does not identify the interface. Never format or modify a drive just to identify its technology.
</details>

## Practical Knowledge Checks

### Check 1 — Identify the Components

A storage device has magnetic platters, a spindle, an actuator arm, and read/write heads.

**Question:** Is it an HDD or SSD, and what does its RPM describe?

<details>
<summary>Show answer</summary>

It is an HDD. RPM describes how many times its platters rotate per minute.
</details>

### Check 2 — Interpret the Form Factor

A drive is labelled M.2.

**Question:** Can you conclude that it uses NVMe?

<details>
<summary>Show answer</summary>

No. M.2 is a physical form factor/connector family. The drive may use SATA or PCIe/NVMe. Check the exact model and system specifications.
</details>

### Check 3 — Interpret a Windows Disk Layout

Disk Management shows one Disk 0 with C: and D: partitions/volumes.

**Question:** Does this prove that the computer contains two physical disks?

<details>
<summary>Show answer</summary>

No. C: and D: can be separate volumes on the same physical disk. Disk Management shows their relationship to Disk 0.
</details>

### Check 4 — Make a Safe Recommendation

A user asks to replace a 256 GB SSD because the computer feels slow.

**Question:** What should IT Support investigate before recommending a purchase?

<details>
<summary>Show answer</summary>

Identify the actual symptoms and user requirements, inspect system resource usage and storage errors, identify the drive model and interface, check drive health with an appropriate diagnostic, review capacity needs, confirm backup/recovery, and verify exact computer compatibility. Do not recommend a purchase based only on the capacity figure or a general complaint of slowness.
</details>

## Mastery Criteria

You are ready to move on when you can:

- [ ] Explain HDD, SSD, and hybrid drives.
- [ ] Explain RPM and why it applies to HDDs.
- [ ] Distinguish SATA interface, PCIe connection, NVMe protocol, and M.2 form factor.
- [ ] Recognize 2.5-inch, 3.5-inch, and M.2 physical formats.
- [ ] Explain why SSDs generally provide lower access latency than traditional HDDs.
- [ ] Inspect Windows Disk Management without changing anything.
- [ ] Explain the difference between a physical disk, partition, and volume.
- [ ] Identify a drive model and verify the interface from manufacturer specifications.
- [ ] Provide a storage recommendation that includes user needs, drive health, backup, and compatibility.

---

**Scoring note:** No score is recorded in this file. Submit your answers during the lesson review to receive a checked result.
