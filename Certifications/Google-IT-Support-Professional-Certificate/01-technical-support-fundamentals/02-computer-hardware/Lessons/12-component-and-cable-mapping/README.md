# Lesson 12 — Component and Cable Mapping: RAM, Storage, Fans and PSU

**Portfolio sequence:** Lesson 12 (continuous GitHub numbering).  
**Original course reference:** Unit 02, Lesson 16 — PC Assembly (2): RAM, Storage, Fans and PSU.  
**Status:** Learning package published; virtual planning and guided-review lab completed. No physical assembly was performed.

## Lesson Overview

This lesson covers RAM slot identification and Dual Channel placement, SATA SSD data/power connections, motherboard power connectors, CPU and system fan headers, and case airflow.

## Learning Materials

- [Explanation and Connector Map](./Explanation/README.md)
- [Interview Questions](./Interview-Questions/README.md)
- [Quiz and Knowledge Check](./Quiz-and-Knowledge-Check/README.md)
- [Practical Lab — Component and Cable Mapping](./labs/01-component-and-cable-mapping/README.md)
- [Simplified MSI connector map (SVG)](./Resources/msi-pro-b650-s-wifi-connector-map.svg)

## Example Motherboard

**MSI PRO B650-S WIFI**

The manufacturer's guide was used as the authoritative reference for the connector map, memory population recommendations, SATA ports, power connectors, and fan headers.

![Simplified MSI PRO B650-S WIFI connector map](./Resources/msi-pro-b650-s-wifi-connector-map.svg)

> The SVG is a simplified educational schematic based on the official manual. It is not to scale and does not replace the manufacturer's layout diagram.

## Lab Result

The learner identified the DIMM area, SATA port group, and ATX_PWR1 from the motherboard diagram. Through guided review, the learner understood:

- SATA Data connects the SSD to a motherboard SATA port.
- SATA Power connects the SSD to PSU power.
- Typical case airflow uses intake to bring air in and exhaust to move warm air out.
- MSI recommends DIMMA2 + DIMMB2 for two memory modules and populating DIMMA2 first.
- CPU_FAN1, PUMP_FAN1, and SYS_FAN headers have different intended roles.

**Lab scope:** Completed as a virtual planning and guided-review exercise only. No components were physically installed, no cable was connected, and no first-boot UEFI/BIOS detection test was performed.

## References and Resources

- [MSI PRO B650-S WIFI — Official User Guide (PDF)](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf)
- [MSI manual — Overview of Components (page 26)](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf#page=26)
- [MSI manual — DIMM slots and memory installation (page 28)](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf#page=28)
- [MSI manual — SATA connectors (page 33)](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf#page=33)
- [MSI manual — Power connectors (page 35)](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf#page=35)
- [MSI manual — Fan connectors (page 39)](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf#page=39)
- [MSI PRO B650-S WIFI — Official Specifications](https://www.msi.com/Motherboard/PRO-B650-S-WIFI/Specification)

## Next Lesson

Lesson 13 — PC Assembly (3): GPU, Peripherals and First Boot (original course Lesson 17).
