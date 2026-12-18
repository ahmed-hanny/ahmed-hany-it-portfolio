# Practical Lab — Component and Cable Mapping

**Status:** Completed — virtual planning and guided-review scope only.  
**Lab type:** Manufacturer-manual study, component identification, cable-path mapping, and conceptual review.  
**Physical assembly:** Not performed.  
**Device safety:** The learner's Dell Latitude 5580 remained closed and in use; no components were installed or removed.

## Objective

Use a motherboard manufacturer's layout diagram and manual to identify memory slots, storage connectors, power connectors, fan headers, SATA cable paths, airflow direction, and the correct memory slot population for a two-DIMM configuration.

## Virtual configuration

- Motherboard: MSI PRO B650-S WIFI
- Board type: ATX desktop motherboard
- RAM: DDR5 DIMM slots
- Storage: illustrative 2.5-inch SATA SSD
- PSU: illustrative ATX power supply

These are reference components for a desktop build exercise, not hardware the learner physically owns or assembled.

## Activity results

| Activity | Result |
|---|---|
| Locate the four DIMM slots | Learner identified the DIMM area on the board diagram |
| Locate SATA_1–SATA_4 | Learner identified the right-side SATA connector group |
| Locate ATX_PWR1 | Learner correctly identified the 24-pin connector on the right edge, below the DIMM area and above the SATA group |
| Locate CPU_PWR1 / CPU_PWR2 | Cross-checked against the official manual; both are on the upper-left edge near the CPU socket |
| Identify fan headers | Reviewed CPU_FAN1, PUMP_FAN1, and SYS_FAN1–SYS_FAN4; distinguished CPU cooler, pump, and case-fan roles |
| Map SATA SSD data connection | Understood: SSD SATA Data → motherboard SATA port |
| Map SATA SSD power connection | Understood: SSD SATA Power → PSU SATA power cable |
| Explain airflow | Understood common intake-front / exhaust-rear-and-top arrangement, subject to case and fan orientation |
| Confirm two-DIMM placement | Reviewed MSI recommendation: DIMMA2 + DIMMB2; install DIMMA2 first |
| Confirm RAM and storage in UEFI/BIOS after assembly | Not performed — no physical build or first boot |

## 1. Motherboard connector identification

The learner independently identified:
- The DIMM slot area.
- The SATA connector group on the right side of the board.
- ATX_PWR1 on the right edge.

The CPU power and fan-header locations were cross-checked using the MSI component map. On this board, CPU_PWR1 and CPU_PWR2 are at the upper-left edge near the CPU socket. CPU_FAN1, PUMP_FAN1, and SYS_FAN1 are along the upper edge. SYS_FAN4 is in the left-side area; SYS_FAN2 and SYS_FAN3 are elsewhere on the right side.

## 2. SATA SSD cable map

A typical 2.5-inch SATA SSD needs both connections:

- **Data:** SSD → SATA Data cable → SATA_1 / SATA_2 / SATA_3 / SATA_4 on the motherboard.
- **Power:** SSD → SATA Power cable → PSU.

The data cable carries drive data; the power cable supplies electricity. One does not replace the other.

## 3. Airflow concept

A common airflow plan uses front intake fans to bring cool air into the case, with rear and top exhaust fans moving warm air out. The exact arrangement depends on the case and fan orientation. The learner understood the purpose of intake, exhaust, and unobstructed airflow.

## 4. Dual Channel memory placement

The MSI manual labels two memory channels:
- Channel A: DIMMA1 and DIMMA2.
- Channel B: DIMMB1 and DIMMB2.

For two memory modules, MSI recommends **DIMMA2 + DIMMB2** and says to populate DIMMA2 first. The recommendation is model-specific; other boards may use different slot names or arrangements.

## 5. Safety and verification

- No opening or modification of the learner's laptop.
- No physical desktop assembly.
- No PSU was opened.
- No real power or data cables were connected.
- No UEFI/BIOS first-boot detection test was performed.
- A future hands-on build must be supervised appropriately, with AC power disconnected before component installation/removal and the manufacturer's safety instructions followed.

## Completion statement

This lab is complete as a **virtual planning and guided-review exercise**. The learner identified key motherboard areas from the MSI diagram and understood SATA data/power routing, airflow, fan-header roles, and the recommended two-DIMM Dual Channel placement. It is not evidence of physical assembly, live operation, or BIOS detection.

## Resources

- [MSI PRO B650-S WIFI — Official User Guide (PDF)](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf)
- [MSI official specifications](https://www.msi.com/Motherboard/PRO-B650-S-WIFI/Specification)
- [MSI manual — component map, page 26](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf#page=26)
- [MSI manual — DIMM installation, page 28](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf#page=28)
- [MSI manual — SATA ports, page 33](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf#page=33)
- [MSI manual — power connectors, page 35](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf#page=35)
- [MSI manual — fan headers, page 39](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf#page=39)
