# Explanation — Lesson 05: Storage Devices

**Course:** Google IT Support Professional Certificate  
**Course 1:** Technical Support Fundamentals  
**Unit:** 02 — Computer Hardware  
**Lesson:** 05 — Storage Devices: HDD, SSD, SATA and NVMe  
**Study status:** Published for learner review

## Learning Objectives

By the end of this lesson, you should be able to:

1. Explain how HDDs, SSDs, and hybrid drives store data.
2. Distinguish rotational speed (RPM) from the performance characteristics of an SSD.
3. Explain the roles of ATA, SATA, PCIe, and NVMe without confusing an interface, protocol, and physical form factor.
4. Recognize the 2.5-inch, 3.5-inch, and M.2 storage form factors.
5. Explain how storage type can affect boot time, application launches, and file access.
6. Inspect a Windows computer's storage safely and identify the actual drive model.
7. Prepare a careful storage recommendation based on requirements, drive health, backup readiness, and device compatibility.

## 1. What Is a Storage Device?

A storage device keeps the operating system, applications, and user files available for later use. It is persistent storage: information is retained when the computer is shut down, unlike the temporary working data held in RAM.

In this lesson, the main storage technologies are:

- **HDD — Hard Disk Drive**
- **SSD — Solid-State Drive**
- **Hybrid Drive — a hard drive that combines magnetic storage with a flash cache**

The technology used to store data is only one part of identifying a drive. We also need to understand its connection method and physical size.

## 2. HDD — Hard Disk Drive

An HDD is a mechanical storage device. It stores data magnetically on rotating platters.

### Main mechanical parts

| Part | Function |
|---|---|
| Platters | Circular disks where data is stored magnetically |
| Spindle / motor | Rotates the platters |
| Read/write heads | Read data from and write data to the platter surfaces |
| Actuator arm | Moves the heads to the required track |

Because an HDD has moving mechanical parts, the drive must wait for the platter and read/write head to reach the required location. This mechanical movement affects access time, particularly when reading or writing data in many different locations.

### What does RPM mean?

**RPM = Revolutions Per Minute.** It describes how many times the platters rotate in one minute.

The lesson references common HDD rotational speeds such as:

- **5,400 RPM**
- **7,200 RPM**

RPM describes rotational speed; it is not the same measurement as a drive's transfer rate or capacity. A higher RPM can reduce rotational waiting time, but it does not by itself describe every aspect of drive performance.

### Practical characteristics of HDDs

- Use rotating magnetic platters and moving read/write heads.
- Can make mechanical noise and generate vibration.
- Are more sensitive to physical shock while operating than a storage device with no moving parts.
- Their mechanical access process can make random file access slower than on an SSD.

## 3. SSD — Solid-State Drive

An SSD stores data in flash memory. It has no spinning platters or moving read/write heads.

### Practical characteristics

- No mechanical moving parts.
- Lower access latency than a traditional mechanical HDD.
- Typically faster for booting an operating system, launching applications, and accessing many small files.
- More resistant to physical shock than a traditional HDD because it has no moving mechanical assembly.

An SSD is not automatically fast in every situation. Its performance also depends on the particular drive, controller, interface, workload, and system configuration.

### HDD vs. SSD

| Feature | HDD | SSD |
|---|---|---|
| Storage method | Magnetic platters | Flash memory |
| Moving parts | Yes | No |
| Rotational speed (RPM) | Applies | Does not apply |
| Mechanical access movement | Yes | No |
| Typical access behavior | Slower random access | Lower access latency |
| Shock resistance | More vulnerable to shock while operating | More resistant to shock |
| Common use in this lesson | Mechanical hard drive | Solid-state storage |

**Remember:** Do not ask for an SSD's RPM. RPM describes the rotation of HDD platters; an SSD has no rotating platters.

## 4. Hybrid Drives

A hybrid drive combines:

- The magnetic storage capacity of a traditional HDD.
- A smaller flash-memory cache used to accelerate access to selected data.

The drive can use the flash portion to keep frequently accessed information available more quickly while retaining the HDD as the main storage area.

A hybrid drive is not the same as a standard SSD. It still contains mechanical HDD components and should not be described as an all-flash drive.

## 5. Storage Interfaces and Protocols

A common source of confusion is treating SATA, NVMe, PCIe, and M.2 as interchangeable terms. They describe different parts of the connection.

### ATA

**ATA (Advanced Technology Attachment)** is a family of interfaces historically used to connect storage devices to computers. Older parallel ATA connections are commonly associated with IDE/PATA. Serial ATA (SATA) is a later serial interface in this family.

### SATA

**SATA (Serial ATA)** is an interface used by many HDDs and SSDs.

For a typical 2.5-inch SATA drive in a desktop computer:

- A SATA data cable carries data between the drive and motherboard.
- A separate SATA power connection supplies electrical power.

Laptop internal drive assemblies can use model-specific cables and connectors, so do not assume that every laptop presents the same cable arrangement as a desktop.

A SATA SSD still uses flash memory. SATA describes how the drive connects to the system; it does not turn the SSD into an HDD.

### PCIe

**PCIe (Peripheral Component Interconnect Express)** is a high-speed connection standard used by many components. NVMe SSDs commonly communicate with the computer over PCIe.

### NVMe

**NVMe (Non-Volatile Memory Express)** is a storage protocol designed for non-volatile memory devices such as SSDs. It commonly operates over PCIe and is designed for high-performance, low-latency access.

### SATA vs. NVMe — at a glance

| Item | SATA SSD | NVMe SSD |
|---|---|---|
| Storage technology | Flash memory | Flash memory |
| Interface / connection | SATA | Commonly PCIe |
| Storage protocol | Commonly AHCI over SATA | NVMe |
| Typical performance class | Limited by SATA interface | Can provide higher performance over PCIe |
| Physical format | 2.5-inch or M.2 SATA | Commonly M.2; other formats also exist |

This comparison is about common consumer SSD configurations. Always verify the specifications of the exact drive and computer rather than relying only on appearance.

## 6. Form Factors: 2.5-inch, 3.5-inch, and M.2

A **form factor** describes the physical size and shape of a storage device. It does not by itself identify the storage protocol or interface.

### 2.5-inch

- A compact drive size commonly used in laptops.
- Available as both HDDs and SATA SSDs.
- The physical bay, connector, cable, and mounting requirements must match the computer.

### 3.5-inch

- A larger drive size commonly used for desktop HDDs.
- Requires a compatible physical bay and power/data connections.

### M.2

- A compact card-like form factor that connects directly to a compatible M.2 slot.
- Used by different types of devices, including storage drives.
- An M.2 SSD can use SATA or PCIe/NVMe, depending on the drive and the slot's supported configuration.

> **Critical interview point:** M.2 does not automatically mean NVMe. M.2 describes a physical form factor/connector family. A particular M.2 SSD may be SATA or NVMe. Confirm the exact model and the computer manufacturer's supported interface.

### Form factor is not the same as interface

| Question | What it tells you |
|---|---|
| Is it 2.5-inch, 3.5-inch, or M.2? | Physical size / form factor |
| Is it SATA or PCIe? | Connection interface |
| Does it use AHCI or NVMe? | Storage command protocol |

A drive must match the computer physically and electrically. A module fitting into a slot does not automatically prove that its interface or protocol is supported.

## 7. How Storage Type Affects Computer Performance

Storage can affect the time required to:

- Start Windows.
- Launch an application.
- Load documents and other files.
- Search or access many small files.
- Copy or transfer data.

An HDD uses mechanical movement to reach data. An SSD uses flash memory and has no moving read/write assembly, which generally reduces access latency.

However, storage is only one part of overall computer performance. CPU, RAM, background applications, available storage space, drive health, and the type of workload can also affect what a user experiences.

**Troubleshooting rule:** A user reporting a slow computer does not automatically need a new SSD. First establish the symptoms and gather evidence.

## 8. Storage Inspection in Windows

This section connects the lesson concepts to the supplementary lab.

### Task Manager — Performance — Disk

Use Task Manager to observe:

- Disk number and model (when displayed).
- Whether Windows identifies the drive as HDD or SSD.
- Reported capacity.
- Current active time, read rate, write rate, and response time.

The performance figures are a snapshot of the moment you inspect the device. They are not a full benchmark and do not prove that a drive is healthy or failing.

### Disk Management

Disk Management helps you inspect:

- Physical disks detected by Windows.
- Disk status, such as Online.
- Partitions and volumes.
- File systems and drive letters.
- Partition sizes and displayed free space.

**Physical disk vs. partition vs. volume:**

- A **physical disk** is the actual storage device.
- A **partition** is a defined region of that disk.
- A **volume** is a formatted storage area Windows can use and may assign a drive letter to.

Therefore, C: and D: do not necessarily mean two physical drives. They may be two volumes on one physical disk.

For this lab, Disk Management is strictly read-only. Do not initialize, format, delete, extend, shrink, or change drive letters.

### Device Manager and System Information

Device Manager can show the drive's model name and hardware identifiers. System Information can also provide storage-device details.

Do not infer the physical interface from a generic Windows hardware-ID prefix alone. For example, an identifier beginning with SCSI\Disk... does not by itself prove that the physical drive uses a SCSI interface.

### Verify the actual interface using manufacturer specifications

When Windows shows a drive model:

1. Record the exact model string.
2. Find the manufacturer's official datasheet or product specification for that model.
3. Confirm whether the drive is SATA or PCIe/NVMe.
4. Confirm the physical form factor.
5. Check the computer manufacturer's manual for supported storage options.
6. Keep model-specific configuration differences in mind.

Do not identify SATA vs. NVMe solely from an M.2 shape or an incomplete Windows label.

## 9. Storage Upgrade and Troubleshooting Checklist

A storage upgrade can improve the experience of a computer that currently uses an HDD, but replacement should be based on a verified need.

Before recommending or carrying out a change, check:

1. **User requirement:** Is the problem low free space, slow access, an error, or a different issue?
2. **Current drive:** Identify the exact model, storage technology, interface, form factor, and capacity.
3. **Drive health:** Use an appropriate non-destructive health/diagnostic method. Task Manager's current activity figures are not a health test.
4. **Compatibility:** Verify the exact computer model and configuration, supported interface, physical dimensions, slot/bay, mounting hardware, cable/bracket requirements, and capacity limitations.
5. **Backup:** Confirm that important data has a current backup and that the recovery method is understood.
6. **Migration and recovery:** Plan how the operating system and data will be migrated or restored, and how the result will be verified.
7. **Approval:** Do not purchase or replace a part without an established requirement and the appropriate approval.

### A good IT Support recommendation

A good recommendation is evidence-based. It explains what has been identified, what remains unknown, and what must be checked before action. It does not jump from “the computer has a 256 GB drive” to “the user needs a bigger SSD.”

## 10. Practical Case Study — Dell Latitude 5580

The supplementary lab inspected a Dell Latitude 5580 running Windows.

### Windows observations

| Item | Result |
|---|---|
| Physical disk | Disk 0 |
| Windows model string | SanDisk SD8SN8U-256G-1006 |
| Drive type shown by Windows | SSD |
| Windows capacity display | Approximately 239 GB |
| Disk Management reported size | 238.47 GB |
| Disk status | Basic, Online |
| Number of partitions | Four |

### Disk 0 layout

| Volume / partition | Capacity | Free space shown | Notes |
|---|---:|---:|---|
| System Reserved | 50 MB | 19 MB | System startup partition |
| C: | 97.11 GB | 23.34 GB | Windows volume; Boot, Page File, and Crash Dump roles shown |
| Recovery | 509 MB | 509 MB shown | Recovery partition |
| D: | 140.82 GB | 27.39 GB | Healthy primary partition |

The C: and D: volumes are separate partitions/volumes on the same physical Disk 0. They are not evidence of two separate physical drives.

### Model and interface identification

- Device Manager displayed SanDisk SD8SN8U-256G-1006.
- The device belongs to the SanDisk X400 SSD family.
- The manufacturer datasheet specifies SATA III for the X400 family; the inspected drive is identified as the M.2 SATA configuration, not NVMe.
- The SCSI-style prefix in the Windows Hardware IDs was not treated as proof of the physical interface.

### What this result does and does not tell us

**Confirmed by the inspection and model research:**

- Windows detects an SSD.
- The installed model is SanDisk SD8SN8U-256G-1006.
- The drive is a SATA SSD, not an NVMe SSD.
- C: and D: are separate volumes on the same physical disk.

**Not established by this lab:**

- The SSD's SMART health or remaining lifespan.
- Whether the user's real storage needs require more capacity.
- Whether the backup can be restored successfully.
- Whether a different drive should be purchased or installed.

The lab ended without a purchase recommendation or device modification.

## 11. Key Terms

| Term | Definition |
|---|---|
| HDD | Mechanical storage device that stores data magnetically on rotating platters |
| SSD | Solid-state storage device that uses flash memory |
| Hybrid Drive | HDD with flash memory used as a cache |
| RPM | Revolutions Per Minute; platter rotation rate in an HDD |
| ATA | A family of storage interface standards |
| SATA | Serial ATA storage interface |
| PCIe | High-speed interconnect commonly used by NVMe SSDs |
| NVMe | Storage protocol designed for non-volatile memory, commonly over PCIe |
| M.2 | Compact module form factor / connector family |
| Form factor | Physical size and shape of a component |
| Partition | Defined region of a physical disk |
| Volume | Formatted storage area presented to the operating system |
| SMART | Self-Monitoring, Analysis and Reporting Technology; drive-health telemetry used by compatible storage devices |

## 12. Lesson Summary

- HDDs use spinning magnetic platters; RPM describes their rotational speed.
- SSDs use flash memory and have no moving mechanical parts.
- Hybrid drives combine HDD storage with a flash cache.
- SATA is a storage interface; NVMe is a protocol commonly used over PCIe.
- M.2 is a form factor, not a synonym for NVMe.
- 2.5-inch, 3.5-inch, and M.2 describe physical drive formats.
- Windows tools help inspect disks, partitions, volumes, and model names.
- Manufacturer specifications are required to verify the exact drive interface.
- Before any storage change, verify the user's need, drive health, backup, and device compatibility.

## References

1. [Lesson 05 study page in Notion](https://app.notion.com/p/436cbd8a6006817698c2d9dd032d1cea)
2. [SanDisk X400 SSD — Official manufacturer datasheet](https://documents.westerndigital.com/content/dam/doc-library/en_us/assets/public/western-digital/product/internal-drives/x400-ssd/data-sheet-sandisk-x400-ssd-for-boot-drives.pdf)
3. [Dell Latitude 5580 Owner's Manual — Storage options](https://www.dell.com/support/manuals/fr-fr/latitude-15-5580-laptop/late5580_om_pub/options-de-disque-dur?guid=guid-d6aeb812-9962-40e9-bcc1-7396857077f1&lang=fr-fr)

---

*This explanation follows the Lesson 05 topics recorded in the learner's Notion study page and adds supporting explanations and the completed Windows inspection case study.*
