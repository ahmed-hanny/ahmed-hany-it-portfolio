# Practical Lab — Assembly Planning and Component Inspection

**Status:** Completed as a virtual planning and video-review exercise.  
**Physical assembly:** Not performed.  
**Lab type:** Manufacturer-manual review, compatibility check, guided troubleshooting, and video demonstration review.

## 1. Objective

Prepare a safe desktop PC assembly plan by identifying motherboard mounting and fan-header locations, checking case/motherboard form-factor compatibility, reviewing CPU/cooler installation concepts, and recording ESD and power-disconnection precautions.

## 2. Educational Build Configuration

This is the virtual/example desktop build used for learning. It does not mean the learner owns or physically assembled these parts.

| Component | Example model |
|---|---|
| Motherboard | MSI PRO B650-S WIFI |
| CPU | AMD Ryzen 5 7600 |
| Case | Corsair 4000D Airflow |
| PSU | Corsair RM750e |
| GPU | NVIDIA GeForce RTX 4060 Ti |

## 3. Step 1 — Motherboard Manual and Layout

Reviewed the official MSI PRO B650-S WIFI manual and identified the purpose of:

- **Standoffs:** spacers between the motherboard and case tray; they must align with motherboard mounting holes.
- **CPU Socket:** AM5 socket for the compatible Ryzen 5 7600.
- **CPU_FAN1:** intended header for the CPU cooler fan.
- **SYS_FAN:** intended headers for case/system fans.

Official references:
- [MSI PRO B650-S WIFI — Official Manual (PDF)](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf)
- [MSI PRO B650-S WIFI — Official Specifications](https://www.msi.com/Motherboard/PRO-B650-S-WIFI/Specification)

### Guided troubleshooting completed

**Misplaced standoff:** An extra metal standoff under the motherboard can contact exposed electrical points and cause a short circuit. The correct action is to remove any standoff that does not align with a mounting hole.

**CPU fan connected to SYS_FAN:** The fan may still physically fit and operate, but the firmware may report CPU_FAN1 as disconnected and CPU-specific monitoring/control may not behave as expected. The CPU cooler fan should normally use CPU_FAN1 unless the exact manual specifies another arrangement.

**CPU fan not spinning:** Check the fan cable and correct header connection, inspect the fan/cable for obstruction or damage, and review firmware RPM/fan-control readings. Do not immediately conclude that the CPU is defective.

**High temperature with zero RPM:** A BIOS reading of 85°C with CPU Fan Speed = 0 RPM should be treated as a serious cooling fault. Shut down, disconnect AC power, and inspect the fan, cooler/pump, mounting, wiring, and header before attempting another start.

## 4. Step 2 — Case and Motherboard Compatibility

Selected case: **Corsair 4000D Airflow**.

- MSI PRO B650-S WIFI motherboard form factor: **ATX**.
- Corsair 4000D Airflow supports **ATX** motherboards.
- Result: **Compatible by motherboard form factor**.

Official references:
- [Corsair 4000D Airflow — Official Product Page](https://www.corsair.com/us/en/p/pc-cases/cc-9011200-ww/4000d-airflow-tempered-glass-mid-tower-atx-case-black-cc-9011200-ww)
- [MSI PRO B650-S WIFI — Official Specifications](https://www.msi.com/Motherboard/PRO-B650-S-WIFI/Specification)

**Important limitation:** Form-factor compatibility alone does not confirm all clearances. A real build must also verify CPU cooler height, GPU length, radiator/fan positions, PSU dimensions, storage mounts, and cable routing against the exact product specifications.

## 5. Step 3 — CPU and Cooler Installation Plan

Reviewed the manufacturer-guided installation concepts:
1. Confirm CPU socket and motherboard CPU support.
2. Disconnect all power before installation.
3. Open the socket mechanism according to the motherboard manual.
4. Align the CPU using the orientation markers.
5. Place it gently; never force it.
6. Install the cooler using the exact cooler manufacturer's mounting instructions.
7. Apply thermal compound only as directed; do not add extra paste if the cooler has pre-applied compound.
8. Connect the CPU cooler fan to CPU_FAN1. For liquid cooling, follow the cooler and motherboard manuals for pump and radiator-fan connections.
9. Verify fan/pump operation and CPU temperature at first boot.

**Cooler model limitation:** No exact CPU cooler model was specified for this virtual build, so no model-specific mounting hardware or installation sequence is claimed.

## 6. Step 4 — ESD and Power Safety

- Work on a clean, dry, non-carpeted surface.
- Use an appropriate grounded ESD wrist strap or mat according to its instructions.
- Handle boards and components by their edges.
- Avoid touching CPU socket contacts, memory contacts, and exposed circuitry.
- Shut down the PC and unplug AC power before working inside it.
- Never open the PSU enclosure; dangerous electrical energy may remain stored inside.
- Stop if connector orientation, mounting hardware, or a component's condition is uncertain.

## 7. Step 5 — First-Boot Verification Plan

After a real supervised build, verify:
- CPU is detected in UEFI/BIOS.
- CPU cooler fan/pump is operating.
- CPU fan RPM is detected where expected.
- CPU temperature is stable and not rising abnormally.
- No CPU-fan or thermal warning is displayed.
- Case fans and other components operate as specified.

**Not performed in this lab:** physical assembly, powering on this example desktop, UEFI/BIOS inspection on the example build, and real temperature monitoring. These remain future hands-on tasks if suitable hardware and supervision become available.

## 8. Video Resources Reviewed

The learner watched these demonstrations to visualize the installation process. They are learning references, not evidence of physical assembly.

1. **Installing the Motherboard & Front I/O — How To Build A PC For Beginners, Part 4 (Shannon Morse)**  
   https://www.youtube.com/watch?v=lQBHW8Hr9EM  
   Relevant chapters: 01:17 case overview; 03:03 standoff check; 06:27 motherboard installation; 10:03 front-panel connectors.

2. **PC Build Guide — Installing CPU, Cooling, RAM (Kingston Technology)**  
   https://www.youtube.com/watch?v=JvRaaFRUc8o  
   Relevant chapters: 02:46 CPU; 03:26 RAM; 04:12 cooling; 05:44 conclusion.

## 9. Lab Completion Record

| Activity | Result |
|---|---|
| Reviewed motherboard manual | Completed |
| Identified standoffs, CPU socket, CPU_FAN1 | Reviewed conceptually from manual |
| Answered misplaced-standoff scenario | Corrected and understood |
| Reviewed CPU_FAN1 vs SYS_FAN | Reviewed and understood |
| Answered CPU fan troubleshooting scenarios | Completed with feedback |
| Selected a compatible example case | Completed — Corsair 4000D Airflow |
| Checked ATX form-factor compatibility | Compatible |
| Reviewed CPU/cooler installation concepts | Completed through documentation/video |
| Recorded ESD and power precautions | Completed |
| Watched motherboard installation video | Completed |
| Watched CPU/cooling video | Completed |
| Physical assembly and first boot | Not performed |

## 10. Verification and Limitations

This lab is complete for its intended **planning and simulation** scope. It is not a physical PC assembly certification or a real hardware test. No parts were installed, no electrical connections were made, and no real fan RPM or CPU temperature was measured.

## References

- [MSI PRO B650-S WIFI Manual](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf)
- [MSI PRO B650-S WIFI Specifications](https://www.msi.com/Motherboard/PRO-B650-S-WIFI/Specification)
- [Corsair 4000D Airflow Specifications](https://www.corsair.com/us/en/p/pc-cases/cc-9011200-ww/4000d-airflow-tempered-glass-mid-tower-atx-case-black-cc-9011200-ww)
- [Shannon Morse — Motherboard Installation](https://www.youtube.com/watch?v=lQBHW8Hr9EM)
- [Kingston Technology — CPU and Cooling Installation](https://www.youtube.com/watch?v=JvRaaFRUc8o)
