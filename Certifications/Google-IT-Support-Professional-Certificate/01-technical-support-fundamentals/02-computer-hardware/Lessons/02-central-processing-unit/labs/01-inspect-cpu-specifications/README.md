# Practical Lab — Inspect CPU Specifications

> **Supplementary read-only practice — not an official Coursera lab.**  
> No physical disassembly, CPU removal, BIOS changes, or hardware tuning was performed.

## Lab Overview

| Item | Details |
|---|---|
| Status | Completed |
| Completion date | December 18, 2026 |
| Category | Computer Hardware / CPU Identification and Compatibility |
| Environment | Dell Latitude 5580 running Windows 10 Pro |
| Tools | Task Manager, System Information (msinfo32), Intel Product Specifications, Dell Owner's Manual |
| CPU identified | Intel Core i5-6300U |
| Main skills | Identify processor and system architecture, inspect platform details, check CPU package, assess replacement compatibility |

## Objective

Inspect the current CPU and system type, identify the laptop and motherboard information, compare the processor with official manufacturer specifications, and determine the checks required before purchasing a replacement CPU.

## Environment

- Dell Latitude 5580 laptop
- Windows 10 Pro
- Windows Task Manager
- Windows System Information (msinfo32)
- Intel ARK processor specifications
- Dell Latitude 5580 Owner's Manual

## Requirements / Prerequisites

- Access to Windows Task Manager and System Information.
- Internet access to check the official processor and laptop documentation.
- Keep the exercise read-only.
- Do not open the laptop, remove the CPU, or change BIOS/UEFI settings.

## Implementation Steps

### Part A — Inspect Task Manager

1. Press Ctrl + Shift + Esc.
2. Open **Performance → CPU**.
3. Record the CPU name, Cores, Logical processors, Base speed, and Current Speed.

### Part B — Inspect System Information

1. Press Win + R.
2. Enter msinfo32.
3. In **System Summary**, record System Manufacturer, System Model, System Type, Processor, BIOS Mode, and BaseBoard information if shown.

### Part C — Check the Official CPU Specification

1. Search the exact processor model on Intel ARK.
2. Record generation/code name, cores/threads, base frequency, maximum Turbo frequency, TDP, and package.
3. Distinguish the package designation from a removable motherboard socket.

### Part D — Check the Laptop Manufacturer Documentation

1. Open the official Dell Latitude 5580 Owner's Manual.
2. Review the documented factory processor configurations.
3. Review the system-board service procedure.
4. Do not assume every processor listed for the model family is compatible with the exact installed motherboard.

### Part E — Prepare a Safe Replacement Checklist

Before purchasing a CPU, confirm exact laptop configuration, board part number/revision, CPU model, package/socket, chipset, BIOS support, OEM supported CPU list, power, and cooling.

## Actual Results

### Windows Task Manager

The previously supplied Task Manager screenshot showed:

| Field | Observed result |
|---|---|
| Processor | Intel Core i5-6300U CPU @ 2.40GHz |
| Cores | 2 |
| Logical processors | 4 |
| Base speed | 2.50 GHz |
| Current Speed at screenshot time | 2.92 GHz |

### Windows System Information

The supplied msinfo32 screenshot showed:

| Field | Observed result |
|---|---|
| OS Name | Microsoft Windows 10 Pro |
| OS Version | 10.0.19045 Build 19045 |
| System Manufacturer | Dell Inc. |
| System Model | Latitude 5580 |
| System Type | x64-based PC |
| System SKU | 07A8 |
| Processor | Intel Core i5-6300U CPU @ 2.40GHz, 2501 MHz (display text truncated in screenshot) |
| BIOS Mode | Legacy |
| BaseBoard Manufacturer | Dell Inc. |
| BaseBoard Product | 00C002 |
| BaseBoard Version | A00 |

The screenshots were inspected in the study session. **They are intentionally not included in this public GitHub repository because they display personal device/account information.**

### Official Intel Processor Specifications

Intel ARK lists the Intel Core i5-6300U as:

| Specification | Official value |
|---|---|
| Product generation | 6th Generation Intel Core |
| Code name | Skylake |
| Cores / Threads | 2 / 4 |
| Processor Base Frequency | 2.40 GHz |
| Max Turbo Frequency | 3.00 GHz |
| TDP | 15 W |
| Package | FCBGA1356 |
| Instruction set | 64-bit / Intel 64 |

### Compatibility Conclusion

- The CPU package is **FCBGA1356**, meaning the processor is BGA-mounted rather than installed in a conventional removable socket.
- A normal user should not plan a CPU-only socket upgrade for this configuration.
- Specialist BGA rework is a board-level repair procedure, not an ordinary processor replacement.
- In normal service, a compatible system-board replacement may be the practical option if a CPU-level fault is confirmed.
- Dell's Latitude 5580 manual lists multiple processor factory configurations, including the i5-6300U and other models. This does **not** guarantee that every listed CPU can be installed on the exact board in this laptop.
- The precise motherboard/system-board part number and revision, OEM configuration, BIOS compatibility, power limits, and cooling solution must be confirmed before purchasing a replacement board or CPU.

## Pre-Purchase CPU Compatibility Checklist

- [ ] Confirm the complete computer model, SKU, and configuration.
- [ ] Identify the exact motherboard/system-board part number and revision.
- [ ] Identify the full candidate CPU model and suffix.
- [ ] Confirm the CPU package type: LGA, PGA, or BGA.
- [ ] Confirm whether the CPU is actually removable or soldered to the board.
- [ ] Verify chipset and motherboard support.
- [ ] Verify the exact OEM-supported CPU list for this board/configuration.
- [ ] Verify BIOS/UEFI version and processor support.
- [ ] Compare TDP/power delivery and cooling requirements.
- [ ] Confirm memory, graphics, instruction-set, and OS compatibility where relevant.
- [ ] Compare repair cost and risk with system-board or whole-device replacement.

## Troubleshooting / Investigation Notes

| Observation | Investigation | Conclusion |
|---|---|---|
| Task Manager showed 2.50 GHz Base speed while Intel ARK lists 2.40 GHz Processor Base Frequency. | Compared Windows fields with Intel's published standard and configurable TDP-up frequencies. | Keep the Windows reading and Intel specification separately labeled; do not treat Base speed and Processor Base Frequency as identical without context. |
| A faster CPU from the same generation may appear to be a candidate. | Checked the CPU package and Dell's model-family documentation. | Generation and product-family lists alone do not prove direct CPU upgrade compatibility. |

## Verification

- [x] Recorded CPU name, core count, logical processor count, and speed readings.
- [x] Recorded Windows System Type.
- [x] Identified Dell Latitude 5580 and visible BaseBoard identifiers.
- [x] Checked Intel's official CPU specification and package type.
- [x] Checked Dell's official Latitude 5580 processor options and service-board documentation.
- [x] Explained why BGA is not a normal removable CPU socket.
- [x] Identified the checks required before buying a replacement CPU.
- [x] Confirmed no physical disassembly or BIOS changes were made.
- [x] Kept personal screenshots out of the public repository.

## Lessons Learned

- System Information provides important identity and architecture details that Task Manager alone does not show.
- Intel ARK identifies the exact CPU package; this can determine whether a processor is a normal socketed component or BGA-mounted.
- LGA, PGA, and BGA describe different processor attachment arrangements.
- A manufacturer model-family CPU list describes shipped configurations, not necessarily a direct upgrade path for one installed motherboard.
- Exact system-board part number/revision, BIOS, chipset, power, and cooling must be checked before purchasing a replacement.
- Evidence does not need to be published when it contains personal device information; findings can be documented without exposing the screenshot.

## Execution Record

| Field | Result |
|---|---|
| Status | Completed |
| Date | December 18, 2026 |
| Tools used | Task Manager, System Information, Intel ARK, Dell Latitude 5580 Owner's Manual |
| Actual result | Dell Latitude 5580; Intel Core i5-6300U; 2 cores / 4 logical processors; x64-based PC; BaseBoard product 00C002 A00; Intel package FCBGA1356 |
| Evidence | Screenshots reviewed during the session but intentionally not uploaded to GitHub for privacy. |

## References

- [Intel Core i5-6300U — Product Specifications](https://www.intel.com/content/www/us/en/products/sku/88190/intel-core-i56300u-processor-3m-cache-up-to-3-00-ghz/specifications.html)
- [Dell Latitude 5580 Owner's Manual — Processors](https://www.dell.com/support/manuals/en-ee/latitude-15-5580-laptop/late5580_om_pub/processors?guid=guid-024b9d44-fafd-496a-8d55-0ab0593c8455&lang=en-us)
- [Dell Latitude 5580 Owner's Manual — Removing the System Board](https://www.dell.com/support/manuals/en-ee/latitude-15-5580-laptop/late5580_om_pub/removing-the-system-board?guid=guid-34d15bad-8ef1-417a-92fd-6ba6303bef47&lang=en-us)

---

*Supplementary read-only training exercise. No personal screenshots were committed to the public repository.*
