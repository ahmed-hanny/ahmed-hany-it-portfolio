# Interview Questions — Motherboard

**Study status:** Prepared for review. These are suggested answer frameworks; the learner should attempt each answer independently.

## Q1. What is the purpose of a motherboard?

**Suggested answer:** It is the main printed circuit board that connects components such as the CPU, RAM, storage, expansion devices, and I/O. It provides physical connectors, electrical pathways, and communication interfaces.

## Q2. What is the difference between a motherboard and a system board?

**Suggested answer:** They are commonly used to describe the main board of a computer. Laptop manufacturers frequently call it a system board; desktop documentation commonly uses motherboard.

## Q3. What is the chipset?

**Suggested answer:** It is platform logic that provides or coordinates supported I/O and connectivity features. Its exact role depends on the CPU/platform generation.

## Q4. What were Northbridge and Southbridge used for?

**Suggested answer:** In older architectures, Northbridge handled high-speed connections such as CPU, RAM, and graphics, while Southbridge handled other I/O functions such as USB and storage. Many Northbridge functions are integrated into modern CPUs.

## Q5. What is a VRM?

**Suggested answer:** A Voltage Regulator Module converts and regulates power into the voltage levels required by the CPU and other components.

## Q6. What is PCIe used for?

**Suggested answer:** PCI Express is a high-speed interconnect used for expansion cards such as GPUs, network adapters, and storage controllers. Its lane count and generation affect bandwidth.

## Q7. What does PCIe x16 mean?

**Suggested answer:** It describes a PCIe link/slot with sixteen lanes. Physical slot length alone does not guarantee that all sixteen lanes are electrically connected.

## Q8. What is the difference between M.2 and PCIe?

**Suggested answer:** M.2 is a physical module/connector form factor, while PCIe is a data interconnect protocol. An M.2 connector may support PCIe/NVMe or SATA depending on the board; it is not automatically a GPU slot.

## Q9. What is the difference between SATA and M.2?

**Suggested answer:** SATA is a storage interface/protocol. M.2 is a physical form factor/connector. M.2 SSDs may use SATA or PCIe/NVMe depending on compatibility.

## Q10. What does a motherboard Form Factor determine?

**Suggested answer:** Board dimensions, mounting points, and general layout standards. The selected motherboard must fit the case and match its mounting points.

## Q11. What is BIOS/UEFI?

**Suggested answer:** It is motherboard firmware that initializes hardware and starts the boot process. UEFI is the modern successor to legacy BIOS interfaces.

## Q12. What should be checked before buying a replacement motherboard?

**Suggested answer:** Exact device model and configuration, exact board part number/revision, CPU/GPU configuration, RAM support, storage interfaces, power connectors, physical dimensions/ports, cooling, firmware, condition, and return policy.

## Q13. Why can two motherboards from the same laptop model family be incompatible?

**Suggested answer:** They may have different CPU/GPU configurations, storage connectors, display ports, wireless features, power circuits, board revisions, or chassis-related connectors. The exact part number and supported configuration must match.

## Q14. A user has a Dell Latitude 5580 and wants to install a desktop GPU. What do you verify?

**Suggested answer:** Check whether the system board has a physical PCIe x16 expansion slot. The Latitude 5580 does not provide a full-size desktop x16 slot; an M.2 storage connector is not a direct GPU slot. Then explain the platform limitation accurately.

## Q15. What precautions should be followed before working inside a computer?

**Suggested answer:** Shut down correctly, disconnect external power, disconnect the battery where the manufacturer instructs, use ESD precautions, work on a safe non-conductive surface, handle boards by the edges, and follow the exact service manual. Avoid opening a device if not trained or equipped.

## Scenario Practice — Motherboard Compatibility

**Scenario:** An employee wants to replace a motherboard with one advertised as “compatible with Dell Latitude 5580.” What would you verify before approving the purchase?

**Suggested answer framework:**
1. Full laptop model and configuration, preferably using the Service Tag privately on Dell Support.
2. Exact system-board part number/DP/N and revision.
3. CPU and graphics configuration (including whether the CPU/GPU are soldered).
4. RAM type, capacity, speed, and slot layout.
5. Storage connectors and required brackets/cables.
6. Power connector and battery compatibility.
7. Chassis dimensions, screw locations, port positions, display connector.
8. Cooling assembly and fan compatibility.
9. BIOS/firmware support.
10. Board condition, testing, warranty, and return policy.

## Practice Record

- Status: Pending learner review.
- Date:
- Feedback / corrections:
