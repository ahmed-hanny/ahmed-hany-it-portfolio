# Explanation — Component and Cable Mapping

**Original course reference:** Lesson 16 — PC Assembly (2): RAM, Storage, Fans and PSU  
**GitHub portfolio sequence:** Lesson 12  
**Example motherboard:** MSI PRO B650-S WIFI

## 1. RAM slots and Dual Channel

The MSI PRO B650-S WIFI has four DDR5 DIMM slots. The manual labels the two memory channels as Channel A and Channel B:

- Channel A: DIMMA1 and DIMMA2
- Channel B: DIMMB1 and DIMMB2

For a two-module configuration, MSI's memory installation recommendation is **DIMMA2 + DIMMB2**. The manual also says to populate DIMMA2 first. Do not choose slots by color alone: slot colors are not a universal standard, and motherboard layouts differ.

For best stability in Dual Channel, MSI recommends memory modules of the same type, number, and density. Always confirm the exact motherboard manual and memory compatibility information.

**What Dual Channel means:** the memory controller can access two memory channels, increasing the available memory bandwidth compared with a single-channel configuration under supported conditions. It does not mean that two sticks automatically double every application's performance.

## 2. SATA SSD — why it needs two separate connections

A 2.5-inch SATA SSD normally needs two different cables:

1. **SATA Data cable:** connects the SSD's data port to one of the motherboard's SATA ports, such as SATA_1, SATA_2, SATA_3, or SATA_4. It carries data between the drive and the motherboard.
2. **SATA Power cable:** connects the SSD's power port to a SATA power connector from the PSU. It supplies electrical power to the drive.

A simple connection path is:

- SSD SATA Data port → SATA Data cable → motherboard SATA port
- SSD SATA Power port → SATA Power cable → PSU

The data cable does not power the drive, and the power cable does not carry the SATA data connection. Both are required for a typical 2.5-inch SATA SSD.

The MSI board provides four SATA 6Gb/s ports, and the manual states that each port can connect one SATA device. This is different from an M.2 NVMe SSD, which installs directly into an M.2 slot and does not use the two SATA cables described above.

## 3. Case fans and airflow

**Airflow** is the path that air follows through a desktop case to remove heat from the CPU, GPU, motherboard, storage, and other components.

A common case layout is:

- Front fans: intake — bring cooler room air into the case.
- Rear fan: exhaust — move warm air out.
- Top fans: commonly exhaust — help remove rising warm air.

This is a common example, not a rule for every case. Fan orientation, case design, radiator placement, filters, and the manufacturer's instructions determine the final arrangement. Check the arrows on the fan frame or the fan documentation to identify airflow direction.

Good cable management helps keep cables away from fan blades and reduces obstruction to the intended airflow. The goal is a deliberate path for cool air to enter and warm air to leave.

## 4. Fan headers on the MSI PRO B650-S WIFI

The motherboard provides different headers for different cooling devices:

| Header | Intended connection |
|---|---|
| CPU_FAN1 | CPU cooler fan |
| PUMP_FAN1 | Liquid-cooling pump, where applicable |
| SYS_FAN1–SYS_FAN4 | Case/system fans |

The official component map places CPU_FAN1, PUMP_FAN1, and SYS_FAN1 along the upper edge of the board. SYS_FAN4 is on the left-side area; SYS_FAN2 and SYS_FAN3 are on the right-side/lower areas. Do not confuse a nearby SYS_FAN header with CPU_FAN1.

## 5. Power connectors: ATX_PWR1 and CPU_PWR1/2

The MSI PRO B650-S WIFI uses:

- **ATX_PWR1:** the main 24-pin ATX power connector for the motherboard.
- **CPU_PWR1 and CPU_PWR2:** two 8-pin +12V CPU power connectors near the top-left edge of the board, supplying power to the CPU power circuitry.

These connectors serve different purposes. Do not substitute a CPU/EPS cable for the 24-pin motherboard cable or vice versa. Match the PSU cable label and connector shape, and consult both the PSU and motherboard manuals.

## 6. Connector map — MSI PRO B650-S WIFI

![Simplified MSI PRO B650-S WIFI connector map](../Resources/msi-pro-b650-s-wifi-connector-map.svg)

This is a learning schematic based on the official MSI manual, not a scale drawing or replacement for the manufacturer's diagram. The official manual's “Overview of Components” page is the authority for exact connector locations.

## 7. Safe assembly principles

- Shut down, switch off the PSU, and unplug AC power before installing or removing components.
- Handle the motherboard and components by their edges and avoid touching contacts.
- Follow ESD precautions.
- Never open the PSU enclosure.
- Never force a cable or connector. Check its shape, keying, label, and orientation.
- Keep cables clear of fan blades.
- After a real supervised build, verify RAM and storage detection in UEFI/BIOS. This check was not performed in this virtual lab.

## 8. Key distinctions

| Item | Function |
|---|---|
| DIMM slot | Holds a RAM module |
| SATA Data | Transfers data between SATA drive and motherboard |
| SATA Power | Supplies power to SATA drive from PSU |
| ATX_PWR1 | Main 24-pin motherboard power |
| CPU_PWR1/2 | CPU 8-pin power connectors |
| CPU_FAN1 | CPU cooler fan header |
| PUMP_FAN1 | Pump header |
| SYS_FAN | Case/system fan header |
| Intake | Air enters the case |
| Exhaust | Air leaves the case |
| Dual Channel | Uses both supported memory channels; follow the board's slot-population guide |

## References

- [MSI PRO B650-S WIFI — Official User Guide (PDF)](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf)
- [MSI manual — Overview of Components (PDF, page 26)](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf#page=26)
- [MSI manual — DIMM installation recommendations (PDF, page 28)](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf#page=28)
- [MSI manual — SATA connectors (PDF, page 33)](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf#page=33)
- [MSI manual — Power connectors (PDF, page 35)](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf#page=35)
- [MSI manual — Fan connectors (PDF, page 39)](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf#page=39)
- [MSI PRO B650-S WIFI — Official Specifications](https://www.msi.com/Motherboard/PRO-B650-S-WIFI/Specification)
