# Practical Lab — Inspect RAM on Windows

> **Supplementary read-only practice — not an official Coursera lab.**  
> Do not open the device, remove RAM modules, or change BIOS settings in this exercise.

## Lab Overview

| Item | Details |
|---|---|
| Status | Completed |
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

**All lab steps completed and results verified on December 18, 2026.** Parts A, B, and C were captured from the submitted Windows screenshots.

| Field | Actual result |
|---|---|
| Installed / total memory | 8.0 GB installed; 7.6 GB shown as usable by Windows in Task Manager |
| In use | 5.1 GB (306 MB compressed); overview shows approximately 5.2 / 7.6 GB (68%) |
| Available | 2.5 GB |
| Speed | 2133 MHz |
| Slots used | 1 of 2 |
| Form factor | SO-DIMM |
| Hardware reserved | 365 MB |
| Top memory-consuming processes | Google Chrome (18 processes): 1,306.4 MB; ServiceShell: 68.4 MB; Dell Instrumentation: 58.8 MB; Task Manager: 27.6 MB; Dell.CoreServices.Client: 23.2 MB; Windows Explorer: 22.1 MB; Service Host: Clipboard User Service: 17.2 MB; Service Host: Diagnostic Policy: 17.2 MB; Dell Data Manager: 15.7 MB; DSAService (32 bit): 15.7 MB |
| System Information — Installed Physical Memory | 8.00 GB |
| System Information — Total Physical Memory | 7.64 GB |

### Part B — Top memory consumers observed in Task Manager

The submitted **Processes** screenshot showed approximately **70% Memory usage** at capture time. The Memory column was sorted in descending order. Google Chrome was the largest visible consumer at 1,306.4 MB across a grouped entry showing 18 processes. Chrome uses a multi-process architecture; the grouped count does not mean 18 separate applications are open. The remaining visible processes each used substantially less memory.

This snapshot alone does not establish a fault or prove that the device needs a RAM upgrade. Browser tabs, extensions, and websites can affect Chrome's memory use. No processes were ended and no settings were changed.

### Part C — System Information results

The submitted System Information memory screenshot showed:

| Field | Observed result | Interpretation |
|---|---:|---|
| Installed Physical Memory (RAM) | 8.00 GB | Physical RAM installed in the system. |
| Total Physical Memory | 7.64 GB | Physical memory available to Windows after hardware reservations. |
| Available Physical Memory | 2.20 GB | Free/available physical memory at the time of this screenshot. |
| Total Virtual Memory | 11.9 GB | System commit limit, approximately combining usable physical RAM and page-file capacity. |
| Available Virtual Memory | 5.20 GB | Available commit capacity at the time of this screenshot; not a RAM-only value. |
| Page File Space | 4.25 GB | Size of the page file reported by System Information. |

### Part D — Capacity comparison and interpretation

- Task Manager reported 8.0 GB installed and approximately 7.6 GB usable; System Information reported 8.00 GB installed and 7.64 GB total physical memory. These readings agree after rounding.
- The difference between 8.00 GB installed and 7.64 GB available to Windows is approximately 0.36 GB, consistent with the 365 MB Hardware Reserved value shown in Task Manager.
- Available physical memory changed from 2.5 GB in the Task Manager screenshot to 2.20 GB in the later System Information screenshot. These are time-dependent readings, so a difference is expected as applications use or release memory.
- Total Virtual Memory (11.9 GB) includes the usable physical memory and page-file capacity. The 4.25 GB page file is disk-backed virtual memory and is not equivalent in speed to physical RAM.
- The current snapshots do not prove a persistent RAM bottleneck or justify an upgrade. Memory usage was about 68–70%, and more than 2 GB was available in the captured snapshots. This is sufficient for the lesson's inspection exercise; a longer observation would only be needed in a separate real-world troubleshooting case if a user reported recurring slowdowns.

### Additional values visible in Task Manager

| Field | Observed result | Interpretation |
|---|---|---|
| Committed | 6.5 / 11.9 GB | Current committed memory compared with the commit limit; this is not the same as physical RAM in use. |
| Cached | 1.8 GB | Cached memory that Windows can generally repurpose as needed; it should not be treated as a separate installed RAM capacity. |
| Paged pool | 329 MB | Kernel memory that can be paged out when appropriate. |
| Non-paged pool | 687 MB | Kernel memory that must remain resident in physical memory. |

### Initial interpretation

At the screenshot time, memory use was around 68–70%, with more than 2 GB available. Chrome was the largest visible memory consumer in the submitted Processes screenshot. The screenshots do not establish a RAM shortage. Hardware-reserved memory (365 MB) explains why Windows shows about 7.6 GB usable from 8.0 GB installed.

## Troubleshooting / Interpretation Notes

| Observation | What to check |
|---|---|
| Memory usage is high | Identify high-usage processes and whether memory pressure persists during the slowdown. |
| Computer is slow but memory use is not high | Inspect CPU, Disk, startup applications, and other causes. |
| Installed RAM differs from usable/total memory | Check hardware-reserved memory and system-reported values. |
| Slots used is not displayed | Do not guess; use a manufacturer-supported utility or service documentation only if more detail is required. |

## Verification

- [x] Captured Task Manager → Performance → Memory values.
- [x] Identified the highest visible memory-consuming processes from the Processes tab.
- [x] Recorded System Information memory values.
- [x] Compared installed and system-reported memory.
- [x] Interpreted when a RAM upgrade may be justified and when more troubleshooting is required; no upgrade decision or hardware change was part of this lab.
- [x] Confirmed no physical disassembly or BIOS changes were made.

## Lessons Learned

- Task Manager and System Information both reported 8 GB installed; Windows reported approximately 7.6 GB of usable physical memory.
- The 365 MB hardware-reserved amount explains most of the difference between installed and usable physical memory.
- Google Chrome was the largest visible memory consumer in the captured Processes view, but this alone does not indicate a fault.
- The snapshots showed approximately 68–70% memory use and more than 2 GB available. A single snapshot does not prove a RAM shortage.
- A RAM upgrade is generally considered only when memory pressure is persistent during the user's normal workload and is shown to contribute to the observed slowdown after checking the processes and other system resources.
- If memory use is not persistently high, or the evidence is limited to one screenshot, investigate other possible causes such as CPU, disk, background processes, or application behavior rather than assuming RAM is the cause.
- This lab was an inspection and interpretation exercise only. No hardware upgrade was requested or performed.

## Execution Record

| Field | Result |
|---|---|
| Status | Completed |
| Date | December 18, 2026 |
| Tools used | Task Manager, Resource Monitor, System Information |
| Actual results | Part A: 8.0 GB installed; 7.6 GB usable; 5.1 GB in use; 2.5 GB available; 2133 MHz; 1 of 2 slots; SO-DIMM; 365 MB hardware reserved. Part B: Chrome 1,306.4 MB (18 processes); ServiceShell 68.4 MB; Dell Instrumentation 58.8 MB; Memory usage approximately 70%. Part C: 8.00 GB Installed Physical Memory; 7.64 GB Total Physical Memory; 2.20 GB Available Physical Memory; 11.9 GB Total Virtual Memory; 5.20 GB Available Virtual Memory; 4.25 GB Page File Space. |
| Evidence | Do not upload screenshots containing personal identifiers; record verified technical values instead. |

---

*Supplementary read-only training exercise. No physical RAM modules were removed and no BIOS/UEFI settings were changed.*
