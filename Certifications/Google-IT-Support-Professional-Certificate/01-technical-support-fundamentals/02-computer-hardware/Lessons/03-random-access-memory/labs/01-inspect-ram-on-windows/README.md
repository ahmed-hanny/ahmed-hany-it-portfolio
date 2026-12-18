# Practical Lab — Inspect RAM on Windows

> **Supplementary read-only practice — not an official Coursera lab.**  
> Do not open the device, remove RAM modules, or change BIOS settings in this exercise.

## Lab Overview

| Item | Details |
|---|---|
| Status | In Progress — awaiting learner inspection |
| Category | Computer Hardware / Memory |
| Environment | Windows PC or laptop |
| Tools | Task Manager, Resource Monitor, System Information (msinfo32) |
| Main skills | Inspect installed RAM, memory speed, slot usage, memory consumers, and system-reported capacity |

## Objective

Inspect RAM details using Windows tools, identify applications using the most memory, compare the installed capacity with what Windows reports, and determine when a RAM upgrade is justified.

## Environment

- Windows computer
- Task Manager
- Resource Monitor (optional)
- System Information (msinfo32)

## Requirements / Prerequisites

- User access to Windows.
- Keep the exercise read-only.
- Do not open the computer or remove memory modules.
- Do not change BIOS/UEFI settings.

## Implementation Steps

### Part A — Task Manager: Performance → Memory

1. Press \`Ctrl + Shift + Esc\`.
2. Select **Performance**.
3. Select **Memory**.
4. Record:
   - Total / Installed memory shown.
   - Current memory use and available memory.
   - Memory speed.
   - Slots used, if displayed.
   - Form factor or hardware-reserved memory, if displayed.

### Part B — Identify Memory Consumers

1. In Task Manager, open **Processes**.
2. Select the **Memory** column to sort by usage.
3. Record the largest memory-consuming applications/processes.
4. Do not end processes or close applications as part of this read-only lab.

### Part C — System Information

1. Press \`Win + R\`.
2. Enter \`msinfo32\`.
3. Record **Installed Physical Memory (RAM)** and **Total Physical Memory**, if available.

### Part D — Compare and Interpret

1. Compare Task Manager's reported capacity with System Information.
2. Note that installed physical memory and memory available to Windows can differ because some memory may be hardware-reserved.
3. Determine whether the current workload shows meaningful memory pressure.
4. Check CPU and Disk activity before concluding that RAM is the performance bottleneck.

## Actual Results

**Pending learner inspection.** Fill this table after the Windows screenshots/results are reviewed.

| Field | Actual result |
|---|---|
| Installed / total memory | Pending |
| In use | Pending |
| Available | Pending |
| Speed | Pending |
| Slots used | Pending / not displayed |
| Form factor | Pending / not displayed |
| Hardware reserved | Pending / not displayed |
| Top memory-consuming processes | Pending |
| System Information — Installed Physical Memory | Pending |
| System Information — Total Physical Memory | Pending |

## Troubleshooting / Interpretation Notes

| Observation | What to check |
|---|---|
| Memory usage is high | Identify high-usage processes and whether memory pressure persists during the slowdown. |
| Computer is slow but memory use is not high | Inspect CPU, Disk, startup applications, and other causes. |
| Installed RAM differs from usable/total memory | Check hardware-reserved memory and system-reported values. |
| Slots used is not displayed | Do not guess; use a manufacturer-supported utility or service documentation only if more detail is required. |

## Verification

- [ ] Captured Task Manager → Performance → Memory values.
- [ ] Identified the highest memory-consuming processes.
- [ ] Recorded System Information memory values.
- [ ] Compared installed and system-reported memory.
- [ ] Considered CPU and Disk usage before recommending an upgrade.
- [ ] Confirmed no physical disassembly or BIOS changes were made.

## Lessons Learned

**To be completed after the actual inspection and review.**

## Execution Record

| Field | Result |
|---|---|
| Status | In Progress |
| Date | Pending |
| Tools used | Task Manager, Resource Monitor, System Information |
| Actual results | Pending |
| Evidence | Do not upload screenshots containing personal identifiers; record verified technical values instead. |

---

*Supplementary read-only training exercise. No physical RAM modules were removed and no BIOS/UEFI settings were changed.*
