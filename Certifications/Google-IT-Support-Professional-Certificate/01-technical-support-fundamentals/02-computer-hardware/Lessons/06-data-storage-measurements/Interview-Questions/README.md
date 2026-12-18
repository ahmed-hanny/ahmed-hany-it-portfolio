# Interview Questions — Lesson 06: Data Storage Measurements

**Course:** Technical Support Fundamentals  
**Unit:** 02 — Computer Hardware  
**Lesson:** 06 — Data Storage Measurements

Use these questions to practise explaining data units and capacity differences in clear IT Support language. The suggested answers are learning aids; try answering aloud before reading them.

## Core Concepts

### 1. What is the difference between the decimal and binary measurement systems?

**Suggested answer:** The decimal system uses multiples of 1,000, while the binary system uses multiples of 1,024. Manufacturers commonly advertise storage capacity using decimal units, while systems and tools may report values based on binary calculations.

### 2. What is the difference between GB and GiB?

**Suggested answer:** GB is a decimal gigabyte: 1 GB equals 1,000,000,000 bytes. GiB is a binary gibibyte: 1 GiB equals 1,073,741,824 bytes. They represent different quantities of bytes, so their numerical values are not identical.

### 3. How many bytes are in one decimal kilobyte (KB)?

**Suggested answer:** 1 KB equals 1,000 bytes.

### 4. How many bytes are in one kibibyte (KiB)?

**Suggested answer:** 1 KiB equals 1,024 bytes.

### 5. What is the difference between MB and MiB?

**Suggested answer:** 1 MB equals 1,000,000 bytes, while 1 MiB equals 1,048,576 bytes. MB is decimal and MiB is binary.

### 6. What is the difference between TB and TiB?

**Suggested answer:** 1 TB equals 1,000 GB in the decimal system. 1 TiB equals 1,024 GiB in the binary system. The units must be identified before comparing values.

## Capacity Calculations

### 7. Why can a drive advertised as 64 GB appear as approximately 59.60 GiB?

**Suggested answer:** The manufacturer uses decimal capacity, where 64 GB equals 64,000,000,000 bytes. Dividing the byte count by 1,024 three times converts it to approximately 59.60 GiB. The byte count is the same; only the measurement unit is different.

### 8. How would you convert bytes to GiB?

**Suggested answer:** Divide the number of bytes by 1,024 three times, or divide once by 1,073,741,824. The result is in GiB.

### 9. What is the binary conversion of 64,000,000,000 bytes?

**Suggested answer:** Approximately 59.6046448 GiB, usually rounded to 59.60 GiB.

### 10. Why does the difference between decimal and binary units become more noticeable at larger capacities?

**Suggested answer:** The 1,000-versus-1,024 difference is applied at every unit level. As the conversion moves from KB/KiB to MB/MiB, GB/GiB, and TB/TiB, the ratio compounds.

### 11. What does 1 GiB equal in bytes?

**Suggested answer:** 1 GiB equals 1,024 MiB, which equals 1,073,741,824 bytes.

## File Sizes and Capacity Interpretation

### 12. Why is it difficult to state one exact file size for an MP3 or video?

**Suggested answer:** File size depends on duration, bit rate, encoding format, quality, and compression. A longer or higher-bit-rate recording usually requires more space, but the exact size depends on the encoding settings and content.

### 13. Why can two photos with the same dimensions have different file sizes?

**Suggested answer:** They may use different file formats, compression levels, color depth, or image content. Resolution is only one factor that affects file size.

### 14. What is the difference between advertised capacity and usable free space?

**Suggested answer:** Advertised capacity is the manufacturer's stated size, usually in decimal units. The converted capacity may be expressed using binary units. Usable free space is what remains available on a particular formatted volume after partitions, file-system metadata, reserved areas, and existing files are considered.

### 15. Does formatting explain the entire difference between a drive's advertised GB and a binary GiB display?

**Suggested answer:** No. The decimal-versus-binary conversion explains the principal unit difference. Formatting and partitioning can have separate effects on usable space, but they should not be confused with the unit conversion.

## Scenario-Based Interview Questions

### 16. A user says: "I bought a 64 GB flash drive, but Windows shows around 59.6. Did the manufacturer give me less storage?"

**Suggested answer:** I would explain that 64 GB is decimal and 59.6 GiB is the approximate binary equivalent of the same 64 billion bytes. This difference does not automatically mean that capacity is missing. If the actual detected byte capacity is still inconsistent, I would inspect the device and its volumes separately.

### 17. A user sees a lower free-space value than the converted capacity. What would you check?

**Suggested answer:** I would distinguish the total physical disk capacity from partition size and free space on a volume. I would review the partition layout, file system, reserved/system partitions, and existing files before explaining the remaining difference.

### 18. How would you explain decimal and binary capacity to a non-technical user?

**Suggested answer:** I would say that the manufacturer counts storage in groups of 1,000, while the computer may calculate it in groups of 1,024. The same amount of data therefore appears as a smaller number when expressed in the larger binary units. It does not automatically mean data is missing.

### 19. What would you do if the actual byte capacity detected by Windows was materially below the manufacturer's expected capacity?

**Suggested answer:** I would not assume that the unit conversion explains everything. I would verify the exact model and expected capacity, inspect the physical disk and partition layout, check for reserved or unallocated areas, and use appropriate diagnostics. If the discrepancy remains, I would follow the vendor's support or warranty process.

### 20. Why should you always include units in a storage calculation?

**Suggested answer:** Because 64 GB and 59.60 GiB are different units. A number without a unit can be misunderstood, and comparing decimal and binary values directly can lead to an incorrect conclusion.

## Practice Checklist

- [ ] I can define KB, MB, GB, and TB using decimal multiples.
- [ ] I can define KiB, MiB, GiB, and TiB using binary multiples.
- [ ] I can convert a byte count to GiB.
- [ ] I can explain why 64 GB equals approximately 59.60 GiB.
- [ ] I can distinguish converted capacity from usable free space.
- [ ] I can explain approximate file sizes without treating them as fixed values.
- [ ] I can explain capacity differences to a user clearly and professionally.

---

*Suggested answers are study aids. Practise explaining both the calculation and the reasoning in your own words.*
