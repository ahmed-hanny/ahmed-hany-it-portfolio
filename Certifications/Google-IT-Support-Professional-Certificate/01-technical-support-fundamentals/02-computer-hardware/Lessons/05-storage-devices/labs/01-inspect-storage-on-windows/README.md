# Practical Lab — Inspect Storage on Windows

> **Supplementary safe inspection exercise — not an official Coursera lab.**  
> This lab records a read-only inspection of the learner's Dell Latitude 5580 using Windows tools and manufacturer documentation. No storage configuration was changed and no hardware was removed.

## Lab Overview

| Item | Details |
|---|---|
| Status | Completed |
| Completion date | December 18, 2026 |
| Category | Computer Hardware / Storage Devices |
| Device | Dell Latitude 5580 |
| Operating system | Windows 10 |
| Physical disk inspected | Disk 0 |
| Tools | Task Manager, Disk Management, Device Manager, manufacturer specifications |
| Method | Read-only inspection and model verification |
| Verification | Identified SSD type, partitions, model identifier, and SATA interface |

## Objective

Inspect the installed storage device in Windows, record the drive type and capacity, distinguish a physical disk from its partitions and volumes, identify the device model, and use manufacturer specifications to determine whether the drive uses SATA or NVMe.

The final step is to write a support recommendation that explains what must be verified before any storage change is considered. The exercise does not require an upgrade or purchase decision.

## Safety Scope

- Read-only inspection only.
- Do not initialize, format, delete, extend, or shrink any partition.
- Do not change drive letters or volume settings.
- Do not run destructive disk utilities or benchmarks.
- Do not open the laptop or remove the SSD.
- Do not alter BIOS/UEFI storage settings.
- No personal screenshots, serial numbers, or account identifiers are published in this lab.

## Step 1 — Task Manager: Identify the Disk

**Navigation:** Task Manager → Performance → Disk 0.

### Observed Results

| Field | Observed value |
|---|---|
| Disk label | Disk 0 (C: D:) |
| Model shown | SanDisk SD8SN8U-256G-1006 |
| Drive type | SSD |
| Capacity shown by Windows | 239 GB |
| Formatted capacity shown | 239 GB |
| System disk | Yes |
| Page file | Yes |
| Active time at the moment of capture | 1% |
| Average response time at the moment of capture | 4.6 ms |
| Read speed at the moment of capture | 0 KB/s |
| Write speed at the moment of capture | 65.6 KB/s |

### Interpretation

- Windows identifies Disk 0 as a solid-state drive (SSD), not a mechanical hard disk drive (HDD).
- The disk contains both C: and D: volumes, so these drive letters do not represent two separate physical drives.
- The active-time, response-time, read-rate, and write-rate values are a momentary snapshot. They are not a full performance benchmark and do not establish the SSD's health or remaining lifespan.
- Task Manager's drive type and performance page do not by themselves establish whether the interface is SATA or NVMe. The exact device model must be checked against manufacturer specifications.

## Step 2 — Disk Management: Inspect Partitions and Volumes

**Navigation:** Win + X → Disk Management.

### Physical Disk

| Field | Observed value |
|---|---|
| Disk number | Disk 0 |
| Disk type | Basic |
| Reported size | 238.47 GB |
| Status | Online |
| Number of visible partitions | 4 |

### Volumes and Partitions

| Volume / partition | Type / file system shown | Capacity | Free space | Observed status / role |
|---|---|---:|---:|---|
| C: | Simple / Basic / NTFS | 97.11 GB | 23.34 GB | Healthy; Windows boot, page file, and crash-dump roles were visible |
| D: | Simple / Basic / NTFS | 140.82 GB | 27.39 GB | Healthy (Primary Partition) |
| Disk 0 partition 3 | Simple / Basic; file system not shown in the supplied text | 509 MB | 509 MB shown | Healthy (Recovery) |
| System Reserved | Simple / Basic / NTFS | 50 MB | 19 MB | Healthy; System Reserved partition |

> The text transcribed from Disk Management truncated some status labels, so this record preserves only the status and role text that was visible in the supplied description.

### Interpretation: Physical Disk vs. Partition vs. Volume

- **Physical disk:** Disk 0 is the one physical storage device detected in this inspection.
- **Partition:** Disk 0 is divided into four partition areas: System Reserved, C:, Recovery, and D:.
- **Volume / drive letter:** C: and D: are mounted Windows volumes with separate drive letters. They remain on the same physical SSD.
- **System Reserved:** A small system partition associated with Windows startup. It is not ordinary user-data storage.
- **Recovery:** A partition reserved for recovery tools. Its free-space figure should not be treated as ordinary space available for files or repurposing.
- **C:** The Windows system volume; the supplied Disk Management description showed Boot, Page File, and Crash Dump roles.
- **D:** A separate primary partition on the same physical disk.

### Capacity Note

The drive is marketed as a 256 GB device, while Windows and Disk Management report approximately 238.47–239 GB. This is consistent with the difference between decimal drive-manufacturer capacity units and the binary-sized capacity commonly displayed by operating systems. The manufacturer's datasheet also notes that actual user-available storage is lower than the nominal capacity.

No partition changes were made.

## Step 3 — Device Manager: Identify the Model

**Navigation:** Device Manager → Disk drives → SanDisk SD8SN8U-256G-1006 → Properties → Details → Hardware Ids.

### Device Name

SanDisk SD8SN8U-256G-1006

### Hardware IDs Observed

- SCSI\DiskSanDisk_SD8SN8U-256G-100X412
- SCSI\DiskSanDisk_SD8SN8U-256G-100
- SCSI\DiskSanDisk_
- SCSI\SanDisk_SD8SN8U-256G-100X
- SanDisk_SD8SN8U-256G-100X
- GenDisk

### Interpretation

The hardware identifiers corroborate the SanDisk model string. The SCSI prefix in a Windows hardware identifier is not, by itself, proof that the physical drive uses a SCSI interface. Windows storage drivers and device-enumeration layers can expose identifiers using SCSI-style naming. The physical storage interface was therefore verified from the device model and manufacturer product specifications instead of guessing from this prefix.

## Step 4 — Determine SATA or NVMe from Manufacturer Specifications

The installed model belongs to the SanDisk X400 SSD product family.

The [SanDisk X400 manufacturer datasheet](https://documents.westerndigital.com/content/dam/doc-library/en_us/assets/public/western-digital/product/internal-drives/x400-ssd/data-sheet-sandisk-x400-ssd-for-boot-drives.pdf) specifies:

| Property | Manufacturer specification |
|---|---|
| Product family | SanDisk X400 SSD |
| Form factors offered by the family | 2.5-inch / 7 mm and M.2 2280 |
| Interface | SATA III |
| Interface link rate | 6 Gb/s |
| 256 GB sequential read, maximum | Up to 540 MB/s |
| 256 GB sequential write, maximum | Up to 520 MB/s |

The inspected SD8SN8U-256G-1006 is identified as the SanDisk X400 256 GB model. The X400 datasheet identifies the family interface as SATA III. Therefore, the installed drive is a **SATA SSD, not an NVMe SSD**.

### Important Terminology

| Term | Meaning |
|---|---|
| SSD | Storage technology using flash memory; not a mechanical HDD |
| M.2 | A physical module form factor / connector family |
| 2280 | M.2 module dimensions: 22 mm wide and 80 mm long |
| SATA III | Storage interface with a 6 Gb/s link rate |
| NVMe | Storage protocol designed for PCIe-based SSDs |

**Key lesson:** M.2 describes a form factor and does not automatically mean NVMe. M.2 drives can use different interfaces and protocols. Always verify the exact model and the system manufacturer's supported configuration.

### Device Compatibility Context

The [Dell Latitude 5580 Owner's Manual](https://www.dell.com/support/manuals/fr-fr/latitude-15-5580-laptop/late5580_om_pub/options-de-disque-dur?guid=guid-d6aeb812-9962-40e9-bcc1-7396857077f1&lang=fr-fr) documents HDD, M.2 SATA SSD, and M.2 PCIe NVMe storage options for the Latitude 5580 family. This describes platform options; it does not prove that every storage configuration or mounting component is present in this specific laptop.

Before considering a replacement or additional drive, verify the exact laptop configuration, physical bay/slot, connector, mounting hardware, cable or bracket requirements, supported drive length and interface, capacity support, and applicable BIOS/platform requirements against Dell's documentation for the exact device.

## Step 5 — Verification and Support Recommendation

### Technical Recommendation

> The system currently uses a 256 GB SanDisk X400 SSD, model SD8SN8U-256G-1006, identified as a SATA III drive. Windows reports approximately 238.47–239 GB of capacity, divided into four partitions, including the C: and D: volumes. The inspection alone does not establish that an upgrade is necessary or confirm the SSD's health. Before recommending any storage change, assess the user's actual capacity and performance requirements, check the drive's health using SMART data or an appropriate manufacturer diagnostic, confirm that a verified backup and recovery plan exists, and validate the exact device configuration and replacement compatibility using Dell's documentation. No purchase or hardware change should be proposed solely from the capacity figure.

### Checks Required Before Any Storage Change

1. **User requirement:** Determine whether the issue is insufficient free space, slow performance, a storage error, or a different need.
2. **Capacity:** Review actual usage and required future capacity; do not rely only on the advertised disk size.
3. **Drive health:** Check SMART attributes and run an appropriate non-destructive diagnostic. Task Manager's active time and response time are not health tests.
4. **Backup and recovery:** Confirm that important data is backed up, the backup is accessible, and a restore/recovery path is understood before any replacement or migration.
5. **Compatibility:** Verify the exact Latitude 5580 configuration, interface (SATA or PCIe/NVMe), form factor/length, available slot or bay, mounting hardware, cable/bracket needs, capacity support, and BIOS/platform requirements.
6. **Change planning:** If a change is later approved, document the migration/restore plan, downtime, validation, and rollback approach before performing work.

## Verification Checklist

- [x] Identified Disk 0 in Task Manager.
- [x] Recorded model, drive type, nominal capacity shown by Windows, and momentary activity values.
- [x] Inspected Disk Management without changing partitions or volumes.
- [x] Distinguished one physical disk from its four partitions and the C: / D: volumes.
- [x] Recorded the model and Hardware IDs from Device Manager.
- [x] Avoided treating the SCSI prefix in a Windows Hardware ID as the physical drive interface.
- [x] Used manufacturer specifications to identify the SanDisk X400 family interface as SATA III.
- [x] Distinguished M.2 form factor from SATA / NVMe interface and protocol.
- [x] Wrote a recommendation that requires needs assessment, health verification, backup confirmation, and compatibility checks before any change.
- [x] Made no changes to disk layout, volumes, BIOS settings, or hardware.

## Limitations of This Lab

- SMART attributes and the SSD's health status were not collected.
- No benchmark was performed; Task Manager values are a snapshot only.
- Backup status and restore capability were not tested.
- The laptop was not opened, so the physical installation and any unused drive bay/slot or mounting accessories were not inspected.
- No upgrade decision was made.

## Lessons Learned

- One physical disk can contain multiple partitions and drive-letter volumes.
- C: and D: can be separate volumes on the same physical disk.
- Windows' displayed capacity can be lower than the manufacturer's nominal decimal capacity.
- Task Manager helps identify SSD vs. HDD and observe current activity, but not SATA vs. NVMe or SSD health.
- Device Manager Hardware IDs are useful for identifying a device, but a SCSI-style prefix should not be mistaken for the physical storage interface.
- M.2 is a form factor; SATA and PCIe/NVMe describe different interface / protocol technologies.
- A storage recommendation must be based on user need, drive health, backup readiness, and exact device compatibility — not capacity alone.

## References

1. [SanDisk X400 SSD — Official manufacturer datasheet (Western Digital / SanDisk)](https://documents.westerndigital.com/content/dam/doc-library/en_us/assets/public/western-digital/product/internal-drives/x400-ssd/data-sheet-sandisk-x400-ssd-for-boot-drives.pdf)
2. [Dell Latitude 5580 Owner's Manual — Hard drive options](https://www.dell.com/support/manuals/fr-fr/latitude-15-5580-laptop/late5580_om_pub/options-de-disque-dur?guid=guid-d6aeb812-9962-40e9-bcc1-7396857077f1&lang=fr-fr)
3. [Dell Latitude 5580 Owner's Manual — Storage specifications](https://www.dell.com/support/manuals/de-de/latitude-15-5580-laptop/late5580_om_pub/caract%C3%A9ristiques-du-stockage?guid=guid-171ef93f-653f-44bc-a758-7559c96a7c88&lang=fr-fr)

---

*Supplementary read-only lab. Completed December 18, 2026. No physical device, disk partition, volume, or BIOS configuration was modified.*
