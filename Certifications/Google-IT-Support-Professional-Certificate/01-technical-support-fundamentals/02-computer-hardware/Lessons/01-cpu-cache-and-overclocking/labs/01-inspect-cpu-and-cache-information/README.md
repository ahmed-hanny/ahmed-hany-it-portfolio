**Portfolio path:** Google IT Support Professional Certificate → Course 1 → Unit 02 → Lesson 01.  

# Practical Lab — Inspect CPU and Cache Information

> **Supplementary practice — not an official Coursera lab.**  
> This was a read-only inspection of the user's Windows computer. No BIOS/UEFI settings or CPU tuning values were changed.

## Lab Overview

| Item | Details |
|---|---|
| Status | Completed |
| Completion date | December 18, 2026 |
| Category | Computer Hardware / CPU Fundamentals |
| Environment | Windows Task Manager — Performance → CPU |
| Tools | Windows Task Manager; Intel Product Specifications for reference |
| CPU observed | Intel Core i5-6300U |
| Main skills | Inspect CPU details, interpret clock-speed fields, compare cache levels, distinguish Turbo Boost from Overclocking |

## Objective

Inspect the processor model, core and logical processor counts, current and base speed readings, virtualization status, and L1/L2/L3 cache sizes. Explain the difference between CPU Clock Speed and CPU Cache without modifying hardware settings.

## Environment

- Windows computer
- Task Manager
- Internet access for checking the processor's official specifications
- No administrator changes or BIOS/UEFI access required

## Requirements / Prerequisites

- Access to Windows Task Manager.
- No third-party utility was required because Task Manager displayed all three cache levels.
- The inspection must remain read-only. Do not change BIOS/UEFI settings, CPU multipliers, BCLK, or core voltage.

## Implementation Steps

1. Open Task Manager with `Ctrl + Shift + Esc`.
2. Select **Performance**.
3. Select **CPU**.
4. Record the CPU name, current Speed, Base speed, Cores, Logical processors, Virtualization, and L1/L2/L3 cache values.
5. Compare the cache levels by their reported capacity.
6. Cross-check the processor's published specifications with Intel's official product page.
7. Explain the difference between Clock Speed and Cache.

## Actual Results

The following values were read from the submitted Task Manager screenshot:

| Field | Observed result |
|---|---|
| Processor name | Intel(R) Core(TM) i5-6300U CPU @ 2.40GHz |
| Cores | 2 |
| Logical processors | 4 |
| Task Manager Base speed | 2.50 GHz |
| Current Speed at screenshot time | 2.92 GHz |
| L1 cache | 128 KB |
| L2 cache | 512 KB |
| L3 cache | 3.0 MB |
| Virtualization | Enabled |

### Cache comparison

- **L1 — 128 KB:** smallest capacity and typically the fastest cache level.
- **L2 — 512 KB:** larger than L1 and typically slower than L1.
- **L3 — 3.0 MB:** largest of the three levels reported here and typically slower than L1 and L2.

The capacities above are the values shown by Task Manager. The screenshot does not provide cache latency measurements, so no exact latency or speed values were inferred.

### Clock Speed vs. Cache

- **Clock Speed** describes the rate of the processor's clock cycles and is reported in MHz or GHz.
- **CPU Cache** is small, fast memory used to keep data and instructions close to the CPU so it can access frequently needed information more quickly than fetching it from RAM.
- Clock Speed and Cache affect performance in different ways; they are not interchangeable measurements.

### Important specification cross-check

The Task Manager screenshot reported **Base speed = 2.50 GHz**. Intel's official i5-6300U specifications list:

- **Processor Base Frequency:** 2.40 GHz
- **Max Turbo Frequency:** 3.00 GHz
- **Configurable TDP-up Base Frequency:** 2.50 GHz

The screenshot's Task Manager reading is recorded as observed, while Intel's published specifications are recorded separately. The screenshot alone does not establish why Task Manager displays 2.50 GHz or which configurable power profile is active. Do not treat Base Speed as the same term as Base Clock (BCLK).

The observed Current Speed of 2.92 GHz is below the processor's listed 3.00 GHz maximum Turbo frequency and is consistent with dynamic boost behavior. A single screenshot is not enough to prove the exact mechanism active at that moment.

## CPU Frequency Terms

| Term | Meaning |
|---|---|
| **Base Clock (BCLK)** | A reference clock used with the CPU multiplier to calculate core frequency. It is not the same as Processor Base Frequency. |
| **Base Speed / Processor Base Frequency** | The processor's published normal operating frequency without Turbo Boost. |
| **Turbo Boost** | Automatic, temporary frequency increase within supported operating limits, depending on workload, power, and thermal conditions. |
| **Overclocking** | Deliberately changing settings to run the processor above its default operating specifications; this can increase heat, power use, and instability risk. |

A simplified relationship is:

`CPU core frequency ≈ BCLK × multiplier`

Example only: `100 MHz × 25 = 2,500 MHz = 2.5 GHz`. This is an explanatory example, not a measurement of this laptop's actual BCLK or multiplier.

## Screenshots / Evidence

- A Task Manager **Performance → CPU** screenshot was provided during the study session and used to record the actual results above.
- The screenshot has not been committed as a separate image file in this repository.

## Troubleshooting

| Symptom / Observation | Investigation | Resolution / Documentation |
|---|---|---|
| Task Manager showed Base speed of 2.50 GHz while Intel's product page lists Processor Base Frequency of 2.40 GHz. | Compared the Task Manager reading with Intel's official specification, which also lists a 2.50 GHz Configurable TDP-up Base Frequency. | Recorded both values separately. The screenshot alone does not establish the active configurable power profile; no system setting was changed. |

## Verification

- [x] Opened Task Manager → Performance → CPU.
- [x] Recorded the processor name.
- [x] Recorded 2 cores and 4 logical processors.
- [x] Recorded Base speed and Current Speed as displayed at the time of inspection.
- [x] Recorded L1, L2, and L3 cache capacities.
- [x] Confirmed Virtualization was shown as Enabled.
- [x] Cross-checked the processor model against Intel's official specifications.
- [x] Explained the difference between Clock Speed and CPU Cache.
- [x] Confirmed that no BIOS/UEFI or CPU tuning settings were changed.

## Lessons Learned

- Learned how to inspect CPU information from Windows Task Manager without installing an additional utility.
- Distinguished physical CPU cores from logical processors.
- Compared L1, L2, and L3 by their reported capacity and typical hierarchy.
- Distinguished Base Clock (BCLK) from Base Speed / Processor Base Frequency.
- Understood that Turbo Boost is automatic and differs from manually applying an Overclock.
- Learned to record observed system readings separately from manufacturer specifications when the values do not match exactly.

## Execution Record

| Field | Result |
|---|---|
| Status | Completed |
| Date | December 18, 2026 |
| Tools used | Windows Task Manager; Intel Product Specifications |
| Actual results | Intel Core i5-6300U; 2 cores; 4 logical processors; Task Manager Base speed 2.50 GHz; Current Speed 2.92 GHz; L1 128 KB; L2 512 KB; L3 3.0 MB |
| Evidence | Task Manager screenshot supplied during the study session; not committed to the repository as a separate image file |

## References

- [Intel Core i5-6300U — Product Specifications](https://www.intel.com/content/www/us/en/products/sku/88190/intel-core-i56300u-processor-3m-cache-up-to-3-00-ghz/specifications.html)
- [Intel — What Is Clock Speed?](https://www.intel.com/content/www/us/en/gaming/resources/cpu-clock-speed.html)
- [Intel — The Basics of Overclocking](https://www.intel.com/content/www/us/en/gaming/resources/how-to-overclock.html)

---

*Supplementary read-only training exercise. No BIOS/UEFI settings, clock frequencies, multipliers, or voltages were modified.*
