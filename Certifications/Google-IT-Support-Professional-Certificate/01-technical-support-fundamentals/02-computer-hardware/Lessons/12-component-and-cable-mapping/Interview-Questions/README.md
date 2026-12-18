# Interview Questions — Component and Cable Mapping

## RAM and Dual Channel

### 1. What is a DIMM slot?
**Suggested answer:** A motherboard connector designed to hold a desktop memory module (RAM).

### 2. What are the two memory channels on the MSI PRO B650-S WIFI?
**Suggested answer:** Channel A contains DIMMA1 and DIMMA2; Channel B contains DIMMB1 and DIMMB2.

### 3. Which slots does MSI recommend when installing two RAM modules on this board?
**Suggested answer:** DIMMA2 and DIMMB2. MSI also recommends installing a module in DIMMA2 first.

### 4. Why should you not choose RAM slots based only on their color?
**Suggested answer:** Slot colors are not a universal standard. The correct population order depends on the motherboard design and must be checked in its manual.

### 5. What is Dual Channel memory?
**Suggested answer:** A memory configuration that uses two memory channels supported by the memory controller and motherboard, increasing available memory bandwidth compared with a single-channel configuration.

## Storage and SATA cabling

### 6. What two connections does a typical 2.5-inch SATA SSD require?
**Suggested answer:** SATA Data to a motherboard SATA port and SATA Power from the PSU.

### 7. What is the purpose of the SATA Data cable?
**Suggested answer:** It carries data between the SSD and the motherboard/storage controller.

### 8. What is the purpose of the SATA Power cable?
**Suggested answer:** It supplies electrical power from the PSU to the SSD.

### 9. How many SATA ports does the MSI PRO B650-S WIFI provide?
**Suggested answer:** Four SATA 6Gb/s ports, SATA_1 through SATA_4. Each port connects one SATA device.

### 10. Is a 2.5-inch SATA SSD connected the same way as an M.2 NVMe SSD?
**Suggested answer:** No. A 2.5-inch SATA SSD uses separate SATA Data and SATA Power connections. An M.2 NVMe SSD installs directly into a compatible M.2 slot.

## Power and fan headers

### 11. What is ATX_PWR1 used for?
**Suggested answer:** It is the motherboard's main 24-pin ATX power connector.

### 12. What are CPU_PWR1 and CPU_PWR2 used for?
**Suggested answer:** They are 8-pin +12V CPU power connectors that supply power to the motherboard's CPU power circuitry.

### 13. Why must you distinguish the 24-pin ATX connector from CPU/EPS power connectors?
**Suggested answer:** They have different electrical roles and pinouts. The correct PSU cable must be connected to the matching motherboard header; never force or interchange cables.

### 14. What is CPU_FAN1 used for?
**Suggested answer:** It is the motherboard header intended for the CPU cooler fan.

### 15. What is PUMP_FAN1 used for?
**Suggested answer:** It is intended for a compatible liquid-cooling pump, following the motherboard and cooler manuals.

### 16. What are SYS_FAN headers used for?
**Suggested answer:** They connect case/system fans used to move air through the chassis.

## Airflow and safety

### 17. What does intake mean in PC case cooling?
**Suggested answer:** Air is drawn into the case, commonly through front or bottom fans.

### 18. What does exhaust mean?
**Suggested answer:** Warm air is moved out of the case, commonly through rear or top fans.

### 19. Why is cable management important for airflow?
**Suggested answer:** It helps prevent cables from obstructing fan blades or blocking the intended airflow path.

### 20. What should you do before installing or removing internal PC components?
**Suggested answer:** Shut down, switch off and unplug AC power, follow ESD precautions, handle components by their edges, and follow the manufacturer's manual. Never open the PSU.

### 21. What should you verify after a real supervised assembly?
**Suggested answer:** Confirm RAM and storage detection in UEFI/BIOS, check fan/pump operation, monitor temperatures, and investigate any hardware warnings before normal use.

### 22. Why is a manual more reliable than guessing from a generic motherboard layout?
**Suggested answer:** Connector names, physical locations, memory population order, and electrical requirements vary by motherboard model.

