# Interview Questions — PC Assembly Planning and Component Inspection

## 1. What is the purpose of motherboard standoffs?
**Suggested answer:** They raise the motherboard above the metal case tray, provide correct mounting support, and prevent the underside of the board from contacting the case directly.

## 2. Why must you remove a standoff that does not align with a motherboard screw hole?
**Suggested answer:** It may contact exposed electrical points on the motherboard and cause a short circuit.

## 3. What does motherboard form factor mean?
**Suggested answer:** It describes a motherboard's standardized physical dimensions and mounting layout, such as ATX, Micro-ATX, or Mini-ITX.

## 4. How do you check whether a motherboard fits a case?
**Suggested answer:** Check the motherboard form factor and dimensions, then confirm the case manufacturer's supported motherboard form factors and mounting positions.

## 5. Does form-factor compatibility guarantee that every component will fit?
**Suggested answer:** No. Also check CPU cooler height, GPU length, radiator and fan support, PSU dimensions, storage mounts, and cable clearance.

## 6. What is the purpose of the CPU socket?
**Suggested answer:** It provides the mechanical and electrical interface between the CPU and motherboard. The CPU must match the socket and be supported by the motherboard firmware.

## 7. Why should you never force a CPU into its socket?
**Suggested answer:** Incorrect alignment or incompatible parts can damage the CPU or socket contacts. Stop and verify orientation and compatibility.

## 8. What is CPU_FAN1 used for?
**Suggested answer:** It is the motherboard header intended for the CPU heatsink/cooler fan, allowing expected monitoring and fan-control behavior.

## 9. What is SYS_FAN used for?
**Suggested answer:** It is intended for case/system fans that move air through the chassis.

## 10. What may happen if a CPU cooler fan is connected to SYS_FAN?
**Suggested answer:** It may still run, but the firmware may detect CPU_FAN1 as empty and issue a CPU-fan warning. CPU-specific monitoring or control may not behave as expected.

## 11. What should you do if CPU temperature is high and CPU fan RPM is zero?
**Suggested answer:** Shut down rather than continue testing. Disconnect power before checking the fan connection, fan, cooler/pump, mounting, header, and firmware readings.

## 12. What is ESD?
**Suggested answer:** Electrostatic discharge: a sudden transfer of static electrical charge that can damage sensitive electronic components.

## 13. Name three ESD-safe handling practices.
**Suggested answer:** Work on a clean non-carpeted surface, use an appropriate grounded ESD wrist strap/mat, and handle components by their edges while avoiding contacts and exposed circuitry.

## 14. Why must a PSU never be opened by an unqualified person?
**Suggested answer:** Internal capacitors can retain dangerous electrical energy even after the PSU is unplugged.

## 15. What should be checked before the first boot?
**Suggested answer:** CPU and cooler installation, fan/pump connections, motherboard and CPU power connectors, RAM seating, GPU and display connections, storage connections, and cable clearance.

## 16. What should be verified in UEFI/BIOS after a successful first boot?
**Suggested answer:** CPU and memory detection, CPU temperature, CPU fan/pump RPM, and any hardware or thermal warnings.

## 17. Why should you use the exact manufacturer's manual instead of relying only on a generic video?
**Suggested answer:** Connector locations, socket mechanisms, mounting hardware, fan headers, and installation steps vary by model. The manual provides model-specific instructions.

## 18. What is the difference between a planning simulation and a physical assembly lab?
**Suggested answer:** A planning simulation checks compatibility and understanding using specifications, manuals, diagrams, and videos. It does not prove that components were physically installed, powered on, or tested.
