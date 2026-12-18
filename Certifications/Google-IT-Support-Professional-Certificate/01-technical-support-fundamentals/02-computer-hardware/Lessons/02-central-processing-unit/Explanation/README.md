# Explanation — Central Processing Unit (CPU)

**Source:** Google IT Support Professional Certificate — Course 1, Unit 02, Lesson 02.  
**Study status:** Reviewed and understood on December 18, 2026.

## 1. What Does the CPU Do?

The **Central Processing Unit (CPU)** is the processor that executes program instructions and performs arithmetic, logical, comparison, and data-movement operations. Software instructions are ultimately processed by the CPU as machine-level operations.

The CPU works with other components:
- **RAM** holds programs and data currently in use.
- **Cache** keeps selected data and instructions close to the CPU for faster access.
- **Motherboard** connects the processor with memory, storage, chipset, power, and other components.
- **Cooling system** removes heat produced during operation.

## 2. Instruction Set

An **Instruction Set** is the collection of basic operations a processor can understand and execute, such as arithmetic, comparison, moving data, and controlling program flow.

A processor's Instruction Set Architecture (ISA) matters because the operating system and software must support the processor architecture and required instructions. A CPU is not selected by speed or model name alone; platform and software compatibility also matter.

Examples of instruction-set families include x86 and x86-64 (also called x64). The Intel Core i5-6300U supports Intel 64 and a 64-bit instruction set.

## 3. CPU Socket and Package Types

The CPU must connect to the motherboard through a compatible physical and electrical interface. The interface/package design affects whether a processor can be removed and replaced as a conventional component.

### LGA — Land Grid Array

- The motherboard socket contains the delicate contact pins.
- The underside of the processor has flat contact pads (lands).
- The CPU is placed into a matching socket and secured.
- It is common in many desktop processor platforms.

### PGA — Pin Grid Array

- The processor package has pins underneath it.
- The motherboard socket has matching holes.
- The CPU pins must align correctly with the socket.
- Bent pins can prevent installation or damage the processor/socket.

### BGA — Ball Grid Array

- The underside of the processor has an array of tiny solder balls.
- The processor is mounted directly onto matching pads on the motherboard and soldered in place.
- It is not a conventional user-removable CPU socket.
- Replacing a BGA CPU requires specialist board-level rework equipment and expertise. For normal service, replacing the complete motherboard/system board is often the practical route.

**Important terminology:** BGA is a package / attachment method, not a normal removable socket like a desktop LGA or PGA socket. Intel's specification may show a BGA package under the field “Sockets Supported”; that wording does not mean the processor can be removed like a socketed desktop CPU.

### Quick Comparison

| Type | Where the contacts are | Normal replacement method |
|---|---|---|
| **LGA** | Contact pins in the motherboard socket; flat pads on CPU | Remove CPU from a compatible socket |
| **PGA** | Pins on the CPU; holes in motherboard socket | Remove CPU from a compatible socket carefully |
| **BGA** | Solder balls under the CPU, soldered to motherboard | Specialist BGA rework or replace the system board |

Matching the package/socket alone is not enough. The CPU must also be supported by the motherboard, chipset, BIOS/UEFI, power design, cooling solution, and manufacturer configuration.

## 4. CPU Cooling and Thermal Throttling

The CPU generates heat while it operates. The cooling assembly—typically a heat sink, thermal interface material, and fan in a laptop—moves heat away from the processor.

When the CPU temperature approaches its thermal limits, it may use **Thermal Throttling**:
- The processor automatically reduces its operating frequency and/or power.
- This reduces heat generation.
- Performance may decrease temporarily.
- In severe conditions, a system may shut down to protect itself.

Dust, blocked vents, a failing fan, poor thermal contact, and unsuitable cooling can contribute to overheating.

## 5. 32-bit and 64-bit

The terms 32-bit and 64-bit describe processor/system architecture capabilities, including the width of registers and addressing capabilities.

- **32-bit:** has a smaller address space; the theoretical address space with 32-bit addresses is 4 GB, though usable memory can be lower due to hardware reservations and operating-system limits.
- **64-bit:** supports a much larger address space and is the standard for modern desktop operating systems.

The System Information field **System Type** can show whether Windows is running on an x64-based or x86-based PC. This field describes the system architecture, not the processor's socket or package type.

## 6. How to Check CPU Compatibility Before Buying a Replacement

Never buy a CPU just because it has the same brand, a similar model name, or the same generation. Check all of the following:

1. **Exact computer model and configuration:** identify the full laptop/desktop model, SKU, and exact configuration. For a Dell system, use the Service Tag privately on Dell Support to identify the original configuration.
2. **Exact motherboard/system-board part number and revision:** the same laptop family may ship with different system-board configurations. Record the board model, part number, and revision from reliable manufacturer information.
3. **Exact CPU model:** record the full processor number and suffix, not just “Core i5” or “Core i7.”
4. **Package / socket type:** confirm whether the processor is LGA, PGA, or BGA and whether it is physically replaceable in the existing board.
5. **Chipset and platform support:** verify the motherboard/chipset officially supports the candidate CPU.
6. **Manufacturer-supported CPU list:** check the exact board/system configuration in the OEM service manual or support page. A list of factory CPU options for a product family does not prove every option is upgrade-compatible with every board revision.
7. **BIOS/UEFI support:** verify that the installed or supported BIOS version recognizes the candidate processor. Use only manufacturer-approved BIOS updates and procedures.
8. **Power and thermal requirements:** compare CPU TDP/power limits, voltage regulation, heat sink, fan, chassis airflow, and adapter/power design.
9. **Memory and feature compatibility:** verify supported memory type/speed, integrated graphics requirements, instruction-set features, and operating-system support.
10. **Repair practicality and cost:** compare the cost and risk of specialist BGA rework or a compatible system-board replacement with the value of the computer.

### Applying This Checklist to the Inspected Dell Latitude 5580

The user's Windows screenshots showed the following:

| Field | Observed result |
|---|---|
| System manufacturer | Dell Inc. |
| System model | Latitude 5580 |
| System Type | x64-based PC |
| System SKU | 07A8 |
| BaseBoard manufacturer | Dell Inc. |
| BaseBoard product | 00C002 |
| BaseBoard version | A00 |
| Processor | Intel Core i5-6300U |
| Cores / logical processors | 2 / 4 |
| Windows | Windows 10 Pro, build 19045 |
| BIOS mode | Legacy |

Intel's official specification for the **Core i5-6300U** lists:
- 6th Generation Intel Core / Skylake, mobile processor.
- 2 cores / 4 threads.
- Processor Base Frequency: 2.40 GHz.
- Max Turbo Frequency: 3.00 GHz.
- TDP: 15 W.
- Package: **FCBGA1356**.

The FCBGA1356 package indicates a BGA-mounted processor, not a conventional removable laptop CPU socket. For this specific laptop, do not plan a normal CPU-only upgrade. Confirm the exact system-board part number and Dell's configuration information before considering a compatible replacement board.

Dell's Latitude 5580 Owner's Manual lists several processor configurations that the model family was shipped with, including the i5-6300U and other U/H-series CPUs. **This is a list of factory configurations, not proof that all listed processors can be installed on the user's existing motherboard.** The exact board configuration must be checked. Dell's service documentation describes removal/replacement of the system board as an assembly.

## 7. Key Terms

| Term | Meaning |
|---|---|
| CPU | The processor that executes program instructions. |
| Instruction Set | Basic operations that a processor can execute. |
| ISA | Instruction Set Architecture, such as x86 or x86-64. |
| Socket | A physical connector that accepts a removable processor. |
| LGA | Land Grid Array; socket contacts are typically on the motherboard. |
| PGA | Pin Grid Array; pins are on the processor. |
| BGA | Ball Grid Array; processor is soldered to the board through solder balls. |
| Package | The physical form and connection arrangement of the processor. |
| Thermal Throttling | Automatic reduction in CPU performance/power to control temperature. |
| System Type | Windows system architecture indicator such as x64-based PC. |
| System Board | The motherboard assembly in a laptop. |

## Common Misunderstandings

- A matching CPU generation does not guarantee compatibility.
- Matching the socket/package alone does not prove chipset, BIOS, power, and cooling compatibility.
- A BGA processor is not a normal removable socketed CPU.
- A CPU list for a laptop family may describe several factory board configurations, not a guaranteed upgrade path for one exact board.
- System Type x64-based PC does not identify the CPU's package or motherboard socket.
- Thermal throttling is a protective response to heat; it is not the same as a hardware failure by itself.

## Explain It in Your Own Words

Practice explaining:
1. The difference between LGA, PGA, and BGA.
2. Why BGA processors are not normally upgraded like desktop socketed CPUs.
3. The checks required before purchasing a replacement CPU.
4. Why the exact motherboard part number and OEM support list matter.
