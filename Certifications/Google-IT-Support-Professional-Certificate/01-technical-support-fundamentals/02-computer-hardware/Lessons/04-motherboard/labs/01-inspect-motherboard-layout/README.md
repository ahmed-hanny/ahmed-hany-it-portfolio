# Practical Lab — Inspect the Motherboard Layout

> **Supplementary safe inspection exercise — not an official Coursera lab.**  
> The Dell Latitude 5580 was inspected using its official documentation and system information already supplied by the learner. No laptop was opened and no components were removed.

## Lab Overview

| Item | Details |
|---|---|
| Status | Completed |
| Completion date | December 18, 2026 |
| Category | Computer Hardware / Motherboard Layout |
| Device reference | Dell Latitude 5580 |
| Tools | Dell Owner's Manual, Dell 3D System Board Guide, Windows System Information results already captured |
| Method | Documentation-based visual inspection; no disassembly |
| Verification | Schematic created with five labeled components and their functions |

## Objective

Identify five motherboard components or connectors from a manufacturer-supported laptop layout, explain their functions, distinguish laptop connectors from desktop motherboard slots/ports, and record the board form factor and device model.

## Safety Scope

- Read-only documentation inspection.
- No opening the laptop.
- No ESD-sensitive handling or component removal.
- No BIOS changes or power modifications.
- No personal device screenshots were uploaded to the public repository.

## Device and Board Identification

| Field | Details |
|---|---|
| Computer model | Dell Latitude 5580 |
| Computer form factor | Laptop |
| Motherboard form factor | Proprietary / model-specific laptop system board; not ATX, Micro-ATX, or Mini-ITX |
| BaseBoard manufacturer (Windows) | Dell Inc. |
| BaseBoard product (Windows SMBIOS field) | 00C002 |
| BaseBoard version (Windows SMBIOS field) | A00 |
| Processor | Intel Core i5-6300U |
| CPU package | FCBGA1356 — soldered BGA package |
| RAM module type | DDR4 SO-DIMM |
| RAM connectors | Two SO-DIMM slots |
| RAM currently reported | 8 GB installed; Task Manager showed 1 of 2 slots used |
| RAM speed reported | 2133 MHz |

**Identifier note:** 00C002 and A00 are the BaseBoard Product and Version strings shown by Windows System Information. They are recorded as SMBIOS-reported identifiers and are not assumed to be the complete Dell orderable spare-part number.

## Labeled Layout Diagram

![Illustrative Dell Latitude 5580 motherboard component map showing the CPU package under the heatsink, two SO-DIMM slots, M.2 SSD connector, 2.5-inch HDD cable connector, and DC-in power connector. It also indicates that there is no full-size PCIe x16 desktop expansion slot.](../Assets/latitude-5580-motherboard-layout-schematic.svg)

> **Diagram note:** This is an illustrative study schematic, not a photograph, official board-view, or exact-to-scale placement map. The component identities and supported options are based on Dell's documentation; consult the OEM 3D guide/manual for exact physical positions and configuration-specific differences.

## Five Components and Their Functions

| Label | Component | Function | Latitude 5580 interpretation |
|---|---|---|---|
| 1 | **CPU package / processor location** | Executes instructions and performs processing. | The i5-6300U is a BGA-mounted processor under the heatsink; it is not a removable CPU socket. |
| 2 | **RAM SO-DIMM slots** | Hold system memory used by Windows and applications. | Two DDR4 SO-DIMM slots; the learner's Task Manager showed 1 of 2 slots used. |
| 3 | **M.2 SSD connector** | Connects a compact solid-state drive to the system board. | Dell documents optional M.2 SATA / PCIe SSD configurations. The exact drive/interface depends on the installed configuration. |
| 4 | **2.5-inch HDD cable connector** | Connects a 2.5-inch SATA drive assembly to the system board through a cable. | This is a laptop drive-cable connection, not a row of desktop SATA expansion ports. |
| 5 | **DC-in power connector / cable** | Brings power from the laptop's external AC adapter into the system board. | Uses a dedicated laptop power connector and cable, not a desktop ATX 24-pin motherboard connector. |

## Requested Desktop Components — What Exists or Does Not Exist Here?

### CPU Socket

The processor is not installed in a conventional user-removable socket. Intel lists the i5-6300U package as **FCBGA1356**, meaning the CPU is soldered to the board. The heatsink covers the processor location in the assembled laptop.

### RAM DIMM Slots

The laptop uses **SO-DIMM**, not full-size desktop DIMM modules. Dell documents two DDR4 SO-DIMM connectors and a maximum memory capacity of 32 GB. For the learner's dual-core i5-6300U configuration, Dell specifies 2133 MHz operation.

### PCIe Expansion Slots

The Latitude 5580 does **not** provide a full-size desktop PCIe x16 add-in slot for a conventional internal desktop GPU. An M.2 connector may use the PCIe protocol for an SSD, but it is not a full-size GPU expansion slot and cannot accept a desktop graphics card directly.

### SATA Ports

Do not expect the usual desktop motherboard bank of SATA data connectors. The 2.5-inch drive option is connected using a drive assembly/cable that attaches to a connector on the system board. The laptop also supports optional M.2 SATA / PCIe SSD configurations.

### Power Connectors

The laptop receives external power through its DC-in connector port and associated cable. This differs from the 24-pin ATX and CPU 4/8-pin power connectors found on many desktop motherboards.

## Form Factor and Model

- **Model:** Dell Latitude 5580.
- **Board type:** Dell proprietary, laptop-specific system board.
- **Not a standard desktop form factor:** do not classify it as ATX, Micro-ATX, or Mini-ITX.
- **Windows BaseBoard fields:** Dell Inc. / 00C002 / A00.

A laptop system board is designed around its chassis, cooling assembly, ports, battery, display, and cable locations. Its dimensions and mounting points are specific to the product family.

## Compatibility Checks Before Adding Components

### Before adding or replacing RAM

1. Confirm DDR generation: DDR4.
2. Confirm module form factor: SO-DIMM.
3. Check maximum supported total memory and module capacities.
4. Check number of slots and current occupancy.
5. Confirm speed support for the exact CPU configuration.
6. Check the OEM manual and memory compatibility guidance.
7. Do not assume a DDR4 desktop DIMM or another DDR generation will fit.

Dell's documentation lists two SO-DIMM slots and up to 32 GB DDR4. The dual-core configuration supports 2133 MHz; other CPU configurations may have different supported speed specifications.

### Before adding a GPU

1. Confirm the presence of a physical expansion connector designed for the GPU.
2. Confirm interface, lane width, electrical support, BIOS support, and manufacturer validation.
3. Verify power delivery, adapter/PSU capability, cooling, and physical clearance.
4. Do not mistake an M.2 PCIe SSD connector for a full-size PCIe x16 GPU slot.

For this Latitude 5580 layout, no full-size PCIe x16 desktop GPU slot is provided. A desktop graphics card cannot be installed directly into this laptop system board.

## Troubleshooting / Interpretation Notes

| Desktop-oriented term in the lab | Laptop-specific interpretation |
|---|---|
| CPU Socket | CPU package is BGA-soldered under the heatsink; no normal removable socket. |
| RAM DIMM Slots | Two smaller DDR4 SO-DIMM slots. |
| PCIe Slots | No full-size PCIe x16 desktop expansion slot. M.2 may use PCIe for SSD storage. |
| SATA Ports | 2.5-inch SATA HDD uses a cable/board connector; M.2 SATA is another possible storage configuration. |
| Power Connectors | Dedicated DC-in port/cable; not an ATX motherboard power connector. |

## Verification

- [x] Used manufacturer documentation for the device layout.
- [x] Identified the computer model and laptop-specific board type.
- [x] Labeled five motherboard components/connectors in a schematic.
- [x] Explained the function of all five labeled components.
- [x] Distinguished BGA CPU package from a removable CPU socket.
- [x] Distinguished SO-DIMM laptop memory from desktop DIMM.
- [x] Recorded that a full-size PCIe x16 GPU slot is not present.
- [x] Distinguished the 2.5-inch drive cable connector from desktop SATA port banks.
- [x] Distinguished laptop DC-in power connection from desktop ATX power connectors.
- [x] Listed RAM and GPU compatibility checks.
- [x] Confirmed no physical disassembly or BIOS changes were performed.

## Lessons Learned

- A motherboard layout must be interpreted in the context of the device form factor; laptop boards do not expose the same standard connectors as desktop ATX boards.
- A CPU location can be present without a removable CPU socket; BGA packages are soldered to the system board.
- SO-DIMM and DIMM are different module form factors.
- A storage connector using PCIe is not automatically a GPU expansion slot.
- Laptop SATA drive assemblies can connect via a proprietary cable/header rather than a desktop SATA port bank.
- The power connector architecture differs between laptops and desktop systems.
- Manufacturer manuals and model-specific service guides are more reliable than assuming that all motherboard diagrams share the same layout.

## Execution Record

| Field | Result |
|---|---|
| Status | Completed |
| Date | December 18, 2026 |
| Tools | Dell Latitude 5580 Owner's Manual, Dell 3D System Board Guide, Windows System Information data |
| Evidence | Custom illustrative SVG diagram committed to the repository; no personal screenshots uploaded |
| Outcome | Five components labeled and explained; absent desktop PCIe x16 slot documented |

## References

- [Dell Latitude 5580 Owner's Manual — System Board](https://www.dell.com/support/manuals/en-in/latitude-15-5580-laptop/late5580_om_pub/removing-the-system-board?guid=guid-34d15bad-8ef1-417a-92fd-6ba6303bef47&lang=en-us)
- [Dell Latitude 5580 — 3D System Board Replacement Guide](https://www.dell.com/support/resources/en-us/3dviewer/cb050005580001208a/how-to-replace-the-system-board-on-a-latitutde-5580)
- [Dell Latitude 5580 Owner's Manual — Memory Specifications](https://dl.dell.com/topicspdf/latitude-15-5580-laptop_owners-manual_en-us.pdf#page=83)
- [Dell Latitude Memory Compatibility Guide](https://www.dell.com/support/kbdoc/en-us/000132025/dell-latitude-memory-compatibility-guide)

---

*Supplementary, documentation-based lab. No physical device was opened or modified.*
