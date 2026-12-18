# Explanation — Lesson 06: Data Storage Measurements

**Course:** Google IT Support Professional Certificate  
**Course 1:** Technical Support Fundamentals  
**Unit:** 02 — Computer Hardware  
**Lesson:** 06 — Data Storage Measurements  
**Study status:** Published for learner review

## Learning Objectives

By the end of this lesson, you should be able to:

1. Explain the difference between decimal and binary measurement systems.
2. Convert between bytes and decimal units such as KB, MB, GB, and TB.
3. Convert between bytes and binary units such as KiB, MiB, GiB, and TiB.
4. Explain why a drive advertised as 64 GB can appear as approximately 59.60 GiB when converted using binary units.
5. Understand why the difference between decimal and binary numbers grows at larger unit sizes.
6. Recognize that file-size examples are approximate and vary by content, quality, duration, and compression.
7. Explain capacity differences clearly to a user without incorrectly claiming that storage has been lost.

## 1. Why Do We Need Data Storage Measurements?

Computers store information as bits and bytes. Files, applications, photos, videos, and storage devices can contain very large quantities of data, so measurement units help us describe their sizes.

A **byte (B)** is a basic unit used to measure data. Larger units are used when the number of bytes becomes too large to read conveniently.

The key concept in this lesson is that two measurement systems are commonly encountered:

- **Decimal (base 10):** uses multiples of 1,000.
- **Binary (base 2):** uses multiples of 1,024 for the IEC binary-prefix units.

Because the multiplication factors differ, the numerical value displayed for the same number of bytes also differs.

## 2. Decimal Measurement System

Storage manufacturers commonly advertise capacities using decimal units.

Each larger unit is 1,000 times the previous unit:

| Unit | Symbol | Decimal relationship |
|---|---|---:|
| Kilobyte | KB | 1 KB = 1,000 bytes |
| Megabyte | MB | 1 MB = 1,000 KB |
| Gigabyte | GB | 1 GB = 1,000 MB |
| Terabyte | TB | 1 TB = 1,000 GB |
| Petabyte | PB | 1 PB = 1,000 TB |
| Exabyte | EB | 1 EB = 1,000 PB |
| Zettabyte | ZB | 1 ZB = 1,000 EB |

### Example: 64 GB

\[
64\ \text{GB}=64\times1{,}000{,}000{,}000\ \text{bytes}
\]

\[
=64{,}000{,}000{,}000\ \text{bytes}
\]

This is the decimal capacity represented by the advertised value 64 GB.

## 3. Binary Measurement System

Binary units use multiples of 1,024:

| Unit | Symbol | Binary relationship |
|---|---|---:|
| Kibibyte | KiB | 1 KiB = 1,024 bytes |
| Mebibyte | MiB | 1 MiB = 1,024 KiB |
| Gibibyte | GiB | 1 GiB = 1,024 MiB |
| Tebibyte | TiB | 1 TiB = 1,024 GiB |
| Pebibyte | PiB | 1 PiB = 1,024 TiB |
| Exbibyte | EiB | 1 EiB = 1,024 PiB |
| Zebibyte | ZiB | 1 ZiB = 1,024 EiB |

The binary prefixes are written differently from decimal prefixes. For example:

- GB means gigabyte, using decimal powers of 1,000.
- GiB means gibibyte, using binary powers of 1,024.

### Why use the names KiB, MiB, and GiB?

They help distinguish the binary units from decimal KB, MB, and GB. This is especially important when comparing advertised capacity with values calculated or displayed using binary units.

## 4. Why Does a 64 GB Drive Appear as Approximately 59.60 GiB?

This is the central example in this lesson.

### Step A — Start with the advertised decimal capacity

\[
64\ \text{GB}=64{,}000{,}000{,}000\ \text{bytes}
\]

### Step B — Convert bytes to binary units

Divide by 1,024 three times:

\[
64{,}000{,}000{,}000 \div 1024
=62{,}500{,}000\ \text{KiB}
\]

\[
62{,}500{,}000 \div 1024
=61{,}035.15625\ \text{MiB}
\]

\[
61{,}035.15625 \div 1024
=59.604644775390625\ \text{GiB}
\]

Therefore:

\[
\boxed{64\ \text{GB}\approx59.60\ \text{GiB}}
\]

### Comparison

| Representation | Value |
|---|---:|
| Decimal | 64 GB |
| Binary equivalent | 59.6046 GiB |
| Rounded binary value | 59.60 GiB |

The number looks smaller, but the byte count has not changed.

### A simple way to explain it

The manufacturer counts in groups of 1,000. The binary conversion counts in groups of 1,024. Since 1,024 is larger than 1,000, the resulting number of larger binary units is numerically smaller.

**The same bytes are being measured in two different ways.**

## 5. Why Does the Difference Grow with Larger Units?

The conversion difference accumulates at each level.

For example:
- A kilobyte and kibibyte differ because one uses 1,000 bytes and the other uses 1,024.
- At megabyte and mebibyte level, the factor is applied again.
- At gigabyte and gibibyte level, it is applied a third time.
- At terabyte and tebibyte level, the difference becomes larger still.

This is why comparing a decimal TB value directly with a binary TiB value without identifying the units can be misleading.

### Quick reference

| Advertised decimal unit | Binary unit used for conversion |
|---|---|
| KB | KiB |
| MB | MiB |
| GB | GiB |
| TB | TiB |
| PB | PiB |
| EB | EiB |
| ZB | ZiB |

## 6. Advertised Capacity vs. Usable Capacity

It is important to distinguish three concepts:

### 1. Advertised capacity

This is the manufacturer's stated capacity, commonly expressed in decimal units such as GB or TB.

### 2. Converted capacity

This is the same byte count expressed using binary units such as GiB or TiB.

### 3. Usable or free space

This is the storage space available to the operating system or user after considering the disk's layout and file system.

In a real computer, the space available to a user can also be affected by:
- System and recovery partitions.
- File-system metadata and formatting.
- Reserved areas.
- Existing files and applications.

**Important:** Decimal-to-binary conversion explains a difference in unit representation. It does not, by itself, explain every reduction between a manufacturer's advertised capacity and the free space shown for a particular volume.

## 7. Approximate File Sizes

The lesson also introduces examples of how much space different types of data may use.

These are illustrative ranges, not fixed sizes. Actual sizes depend on content, quality, duration, format, bit rate, resolution, and compression.

| Data type | Illustrative size |
|---|---|
| Short text document | Often a few KB |
| MP3 audio track | Often a few MB |
| Digital photo | Often a few MB; high-resolution or RAW files can be much larger |
| Compressed photo / image | Varies with resolution and compression |
| Video clip | Can range from tens or hundreds of MB to many GB |
| Large backup or media archive | Can reach hundreds of GB or multiple TB |

### Why do file sizes vary?

- A longer MP3 file generally requires more storage than a shorter one at the same bit rate.
- A higher bit rate can increase audio file size.
- Image resolution and image format affect photo size.
- Video resolution, frame rate, codec, bit rate, and duration can dramatically affect video size.
- Compression can reduce file size, but the amount varies by file type and content.

Do not memorize an example file size as an exact rule. Understand why the size changes.

## 8. How to Calculate Storage Capacity

### Convert decimal GB to bytes

\[
\text{Bytes}=\text{GB}\times1{,}000{,}000{,}000
\]

Example:

\[
64\times1{,}000{,}000{,}000
=64{,}000{,}000{,}000\ \text{bytes}
\]

### Convert bytes to GiB

\[
\text{GiB}=\frac{\text{Bytes}}{1024^3}
\]

Since:

\[
1024^3=1{,}073{,}741{,}824
\]

Then:

\[
\frac{64{,}000{,}000{,}000}{1{,}073{,}741{,}824}
\approx59.6046\ \text{GiB}
\]

### Convert binary GiB to bytes

\[
\text{Bytes}=\text{GiB}\times1{,}073{,}741{,}824
\]

Always label the units in your answer. A number without its unit can be misleading.

## 9. IT Support Scenario — User Reports a Missing Capacity

A user buys a storage device advertised as 64 GB. In Windows, the displayed capacity is approximately 59.6 when expressed in binary units.

A good IT Support response should:

1. Explain the difference between decimal GB and binary GiB.
2. Show that both values represent the same byte count.
3. Avoid immediately accusing the manufacturer of supplying a defective or undersized drive.
4. Distinguish the unit-conversion difference from partitions, formatting, and available free space.
5. Investigate separately if the actual detected byte capacity is materially below the expected capacity or if there are other symptoms.

### Sample professional response

"The drive is advertised as 64 GB using decimal units. When the same 64 billion bytes are converted using binary units, the result is approximately 59.60 GiB. This is a difference in measurement systems, not automatically a loss of capacity. I would separately check the detected disk size and volume layout if the available space still appears inconsistent."

## 10. Key Terms

| Term | Definition |
|---|---|
| Bit | A binary digit, either 0 or 1 |
| Byte (B) | A unit of data consisting of 8 bits |
| KB | Decimal kilobyte; 1,000 bytes |
| MB | Decimal megabyte; 1,000 KB |
| GB | Decimal gigabyte; 1,000 MB |
| TB | Decimal terabyte; 1,000 GB |
| KiB | Binary kibibyte; 1,024 bytes |
| MiB | Binary mebibyte; 1,024 KiB |
| GiB | Binary gibibyte; 1,024 MiB |
| TiB | Binary tebibyte; 1,024 GiB |
| PB | Petabyte; 1,000 TB in the decimal system |
| EB | Exabyte; 1,000 PB in the decimal system |
| ZB | Zettabyte; 1,000 EB in the decimal system |

## 11. Lesson Summary

- Manufacturers commonly advertise storage using decimal units based on 1,000.
- Binary units use 1,024 and have distinct names: KiB, MiB, GiB, and TiB.
- 64,000,000,000 bytes equals 64 GB or approximately 59.60 GiB.
- The lower numerical value does not mean that bytes have disappeared.
- The difference between decimal and binary values grows with larger units.
- File sizes vary depending on content, quality, duration, and compression.
- Advertised capacity, converted capacity, and usable free space are different concepts.
- Explain the units before deciding that a storage device is defective or undersized.

## References

1. [Lesson 06 study page in Notion](https://app.notion.com/p/436cbd8a60068145a151ee0d12d5d00c)
2. [NIST — Prefixes for binary multiples](https://physics.nist.gov/cuu/Units/binary.html)

---

*This explanation follows the Lesson 06 topics recorded in the learner's Notion study page and includes the completed capacity-conversion exercise.*
