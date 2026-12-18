# Quiz & Knowledge Check — Lesson 06: Data Storage Measurements

**Course:** Technical Support Fundamentals  
**Unit:** 02 — Computer Hardware  
**Lesson:** 06 — Data Storage Measurements

Answer each question before opening its answer explanation. No score is recorded until the learner submits answers for checking.

## Multiple-Choice Questions

### Q1. How many bytes are in one decimal kilobyte (KB)?

A. 512 bytes  
B. 1,000 bytes  
C. 1,024 bytes  
D. 8,000 bytes

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — 1,000 bytes.**

The decimal kilobyte uses a factor of 1,000.
</details>

### Q2. How many bytes are in one binary kibibyte (KiB)?

A. 1,000 bytes  
B. 1,024 bytes  
C. 10,000 bytes  
D. 1,000,000 bytes

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — 1,024 bytes.**

The binary kibibyte uses a factor of 1,024.
</details>

### Q3. Which unit is decimal?

A. GiB  
B. MiB  
C. GB  
D. KiB

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C — GB.**

GB is a decimal gigabyte. GiB, MiB, and KiB are binary units.
</details>

### Q4. Which unit is binary?

A. MB  
B. TB  
C. GB  
D. GiB

<details>
<summary>Show answer and explanation</summary>

**Correct answer: D — GiB.**

GiB is a binary gibibyte, equal to 1,024 MiB.
</details>

### Q5. What does 1 GB equal in decimal bytes?

A. 1,000 bytes  
B. 1,000,000 bytes  
C. 1,000,000,000 bytes  
D. 1,073,741,824 bytes

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C — 1,000,000,000 bytes.**

A decimal GB is 1,000 MB, with each MB equal to 1,000,000 bytes.
</details>

### Q6. What does 1 GiB equal in bytes?

A. 1,000,000,000 bytes  
B. 1,024 bytes  
C. 1,073,741,824 bytes  
D. 1,000,000 bytes

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C — 1,073,741,824 bytes.**

1 GiB = 1,024 MiB = 1,073,741,824 bytes.
</details>

### Q7. Which conversion correctly represents 64 GB in bytes?

A. 64 × 1,024 bytes  
B. 64 × 1,000,000 bytes  
C. 64 × 1,000,000,000 bytes  
D. 64 ÷ 1,000,000,000 bytes

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C — 64 × 1,000,000,000 bytes.**

Decimal GB uses 1,000,000,000 bytes for each GB.
</details>

### Q8. Approximately how many GiB are represented by 64,000,000,000 bytes?

A. 64 GiB  
B. 62.5 GiB  
C. 59.60 GiB  
D. 54 GiB

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C — 59.60 GiB.**

Divide by 1,024 three times, or divide by 1,073,741,824:
64,000,000,000 ÷ 1,073,741,824 ≈ 59.6046 GiB.
</details>

### Q9. Why can a 64 GB drive appear as approximately 59.60 GiB?

A. The manufacturer removed some bytes.  
B. The drive is necessarily defective.  
C. Decimal and binary units use different conversion factors.  
D. Windows always deletes unused capacity.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C — Decimal and binary units use different conversion factors.**

The same byte count is being represented using different unit systems.
</details>

### Q10. Which sequence correctly lists decimal storage units from smaller to larger?

A. KB, MB, GB, TB  
B. KiB, KB, TiB, MB  
C. GB, MB, KB, TB  
D. MB, KB, TB, GB

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A — KB, MB, GB, TB.**

The decimal units progress from kilobyte to megabyte, gigabyte, and terabyte.
</details>

### Q11. Which sequence correctly lists binary storage units?

A. KB, MB, GB, TB  
B. KiB, MiB, GiB, TiB  
C. KB, MiB, GB, TiB  
D. GiB, MiB, KiB, TiB

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — KiB, MiB, GiB, TiB.**

These are the binary-prefix units, each using a factor of 1,024.
</details>

### Q12. Why can the file size of two videos of the same duration be different?

A. Video duration is the only factor.  
B. File size depends on resolution, bit rate, codec, frame rate, and compression.  
C. Every video has a fixed size.  
D. All video files use the same amount of storage.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — File size depends on encoding and content factors.**

Duration matters, but bit rate, codec, resolution, frame rate, and compression can make file sizes very different.
</details>

### Q13. Which statement correctly distinguishes converted capacity from usable free space?

A. They are always identical.  
B. Converted capacity is the same byte count expressed in another unit; usable free space is what remains available on a volume.  
C. Usable free space is always larger.  
D. Converted capacity includes only files.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — They describe different things.**

Unit conversion changes how the byte count is expressed. Usable free space is affected by the file system, partition layout, reserved areas, and existing data.
</details>

### Q14. Does formatting explain the entire difference between advertised 64 GB and approximately 59.60 GiB?

A. Yes, formatting always removes exactly that difference.  
B. No, decimal-to-binary conversion explains the unit difference; formatting and partitioning are separate factors.  
C. Yes, the disk must be faulty.  
D. No, because GB and GiB are identical.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — Unit conversion and formatting are separate factors.**

The decimal-versus-binary conversion is the main explanation for these two values. Formatting and partitions can separately affect available space.
</details>

### Q15. A user claims that a 64 GB USB drive is defective because it shows a lower binary capacity. What should IT Support explain first?

A. The device must be formatted immediately.  
B. The manufacturer supplied less storage.  
C. Decimal GB and binary GiB use different conversion factors.  
D. All files should be deleted.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C — Decimal GB and binary GiB use different conversion factors.**

Explain that the same byte count can appear numerically smaller when expressed in binary units. If the actual detected byte count remains suspicious, investigate separately.
</details>

## Practical Calculation Checks

### Calculation 1 — Decimal GB to Bytes

Convert 128 GB to bytes using decimal units.

<details>
<summary>Show answer</summary>

\[
128\times1{,}000{,}000{,}000
=128{,}000{,}000{,}000\ \text{bytes}
\]

**Answer:** 128,000,000,000 bytes.
</details>

### Calculation 2 — Bytes to GiB

Convert 32,000,000,000 bytes to GiB.

<details>
<summary>Show answer</summary>

\[
32{,}000{,}000{,}000 \div 1024^3
\approx29.8023\ \text{GiB}
\]

**Answer:** Approximately 29.80 GiB.
</details>

### Calculation 3 — Understand the Unit Difference

A drive is advertised as 1 TB. Does that mean it must show exactly 1 TiB?

<details>
<summary>Show answer</summary>

No. 1 TB is 1,000,000,000,000 bytes. Dividing by 1,024 four times gives approximately 0.9095 TiB. The byte count is the same; the units are different.
</details>

### Calculation 4 — Explain to a User

A 64 GB device is converted to approximately 59.60 GiB. Explain why this does not automatically mean the manufacturer supplied less storage.

<details>
<summary>Show answer</summary>

The manufacturer uses decimal units, where 1 GB equals 1,000,000,000 bytes. Binary units use 1,024 at each step, where 1 GiB equals 1,073,741,824 bytes. Therefore, the same 64,000,000,000 bytes equal 64 GB or approximately 59.60 GiB.
</details>

## Mastery Criteria

You are ready to move on when you can:

- [ ] Explain decimal and binary measurement systems.
- [ ] Define KB, MB, GB, TB, and larger decimal units.
- [ ] Define KiB, MiB, GiB, TiB, and larger binary units.
- [ ] Convert bytes to GiB accurately.
- [ ] Explain why 64 GB is approximately 59.60 GiB.
- [ ] Distinguish unit conversion from formatting and partition effects.
- [ ] Explain why file sizes vary based on content and encoding.
- [ ] Communicate a capacity difference to a non-technical user.

---

**Scoring note:** No score is recorded in this file. Submit your answers during the lesson review to receive a checked result.
