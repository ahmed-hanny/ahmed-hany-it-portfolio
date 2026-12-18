# Practical Lab — Calculate Advertised vs Displayed Capacity

> **Supplementary calculation and analysis exercise — not an official Coursera lab.**  
> This exercise uses a hypothetical capacity value. No physical drive, partition, or volume is involved or modified.

## Lab Overview

| Item | Details |
|---|---|
| Status | Completed |
| Completion date | December 18, 2026 |
| Category | Computer Hardware / Data Storage Measurements |
| Exercise type | Calculation and analysis |
| Input value | 64,000,000,000 bytes |
| Tools | Calculator / arithmetic |
| Physical device changes | None |

## Objective

Convert an advertised decimal capacity into a binary capacity, compare the numerical values, and explain why a lower displayed number does not automatically mean that a manufacturer supplied less storage than advertised.

## Safety Scope

- Use only the hypothetical value in this lab.
- Do not format, initialize, repartition, resize, or otherwise modify any physical disk.
- No storage hardware is required.

## Step 1 — Record Advertised Decimal Capacity

The hypothetical drive capacity is:

\[
64{,}000{,}000{,}000\ \text{bytes}
\]

Manufacturers commonly express capacity using decimal units:

\[
1\ \text{GB}=1{,}000{,}000{,}000\ \text{bytes}
\]

Therefore:

\[
64{,}000{,}000{,}000 \div 1{,}000{,}000{,}000=64\ \text{GB}
\]

**Advertised decimal capacity: 64 GB.**

## Step 2 — Convert Bytes to GiB

Binary units use 1,024 at each step:

- 1 KiB = 1,024 bytes
- 1 MiB = 1,024 KiB
- 1 GiB = 1,024 MiB

Following the lab instruction, divide by 1,024 three times:

| Calculation | Result |
|---|---:|
| 64,000,000,000 ÷ 1,024 | 62,500,000 KiB |
| 62,500,000 ÷ 1,024 | 61,035.15625 MiB |
| 61,035.15625 ÷ 1,024 | 59.604644775390625 GiB |

Rounded to two decimal places:

\[
\boxed{59.60\ \text{GiB}}
\]

## Step 3 — Compare the Results

| Representation | Value |
|---|---:|
| Decimal capacity | 64 GB |
| Binary capacity | Approximately 59.60 GiB |
| Difference between the displayed numerical values | Approximately 4.3954 |

The two figures represent the same 64,000,000,000 bytes. They differ because the decimal system uses powers of 1,000 while the binary system uses powers of 1,024.

The numerical difference is not evidence of missing bytes or an undersized product.

## Step 4 — Explain the Difference

**Verification answer:**

> No. A displayed value of approximately 59.60 GiB does not automatically mean that the manufacturer supplied less than the advertised 64 GB. The manufacturer expresses capacity using decimal units, where 1 GB equals 1,000,000,000 bytes. A binary conversion uses 1,024 at each step, where 1 GiB equals 1,073,741,824 bytes. Therefore, the same 64,000,000,000 bytes equal 64 GB or approximately 59.60 GiB. The difference is caused by the measurement systems, not by missing storage capacity.

## Important Distinction — Unit Conversion vs. Usable Space

This lab calculates the binary equivalent of the advertised byte count. It does not calculate the final free space available to a user.

In a real system, the capacity visible in File Explorer or Disk Management may also be affected by:
- Partition layout.
- File-system metadata and formatting.
- Recovery or system partitions.
- Reserved or otherwise unavailable areas.

These are separate considerations from the decimal-to-binary unit conversion. Do not attribute every difference in a real disk's free space to the 1,000-versus-1,024 conversion alone.

## Verification Checklist

- [x] Started with 64,000,000,000 bytes.
- [x] Converted the decimal value to 64 GB.
- [x] Divided by 1,024 three times.
- [x] Obtained approximately 59.6046 GiB.
- [x] Compared the decimal and binary representations.
- [x] Explained why the lower numerical display does not automatically indicate an undersized drive.
- [x] Distinguished unit conversion from formatting and partition overhead.
- [x] Did not modify or format any physical disk.

## Lessons Learned

- GB and GiB are not identical units.
- Decimal storage capacity uses powers of 1,000.
- Binary capacity uses powers of 1,024.
- The same byte count can have different numerical values when expressed in different units.
- A lower displayed number does not automatically mean that storage capacity is missing.
- Usable free space can be affected by partitions and file-system overhead independently of unit conversion.

---

*Supplementary calculation exercise. Completed December 18, 2026. No physical storage device was modified.*
