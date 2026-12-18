# Explanation — Lesson 07: Power Supply Units (PSU)

**Course:** Google IT Support Professional Certificate  
**Course 1:** Technical Support Fundamentals  
**Unit:** 02 — Computer Hardware  
**Lesson:** 07 — Power Supply Units (PSU)  
**Study status:** Published for learner review

## Learning Objectives

By the end of this lesson, you should be able to:

1. Explain the purpose of a Power Supply Unit (PSU).
2. Distinguish AC input from the DC power used by internal computer components.
3. Explain voltage, current, and electrical power.
4. Recognize common PSU DC output rails such as +3.3V, +5V, and +12V.
5. Read a PSU label or manufacturer specification safely.
6. Recognize common PSU connectors, including ATX 24-pin, EPS/CPU 4+4, PCIe 6+2, 12V-2x6, and SATA power.
7. Explain why PSU selection requires more than comparing total wattage.
8. Verify power, connector, form-factor, case, and component requirements before judging compatibility.

## 1. What Does a PSU Do?

A **Power Supply Unit (PSU)** provides electrical power to the components inside a computer.

The electricity supplied by a wall outlet is **AC — Alternating Current**. Computer components require **DC — Direct Current** at specific voltage levels.

The PSU performs several important jobs:

- Accepts AC input within its supported voltage and frequency range.
- Converts that input into DC outputs.
- Supplies the voltage levels required by the motherboard, CPU, GPU, storage devices, fans, and other components.
- Regulates its outputs so that components receive power within their specified operating limits.
- Uses cooling and protective circuits to support safe, stable operation.

The PSU is not simply a box that provides a single voltage. It provides several regulated DC outputs through dedicated circuits and connectors.

## 2. AC vs. DC

### AC — Alternating Current

AC periodically changes direction. Household electrical outlets supply AC.

The PSU label identifies the AC input range the unit is designed to accept. For example, a PSU may be labelled 100–240V AC and 50/60Hz or a wider supported frequency range.

### DC — Direct Current

DC flows in one direction through a circuit. The motherboard and internal computer components use DC power supplied by the PSU.

The PSU converts the AC input into the required DC outputs.

**Important safety rule:** Never open a PSU to inspect its internal components. Capacitors and other circuitry may retain dangerous electrical charge even after the PSU has been unplugged. For service, follow the manufacturer's instructions and use qualified repair procedures.

## 3. Voltage, Current, and Power

These three terms are related, but they do not mean the same thing.

### Voltage (V)

Voltage is the electrical potential difference between two points. It is measured in volts.

### Current (A)

Current describes the rate of electric charge flow. It is measured in amperes (amps).

### Power (W)

Electrical power is the rate at which electrical energy is transferred. It is measured in watts.

For a simple DC circuit:

\[
P = V \times I
\]

Where:
- \(P\) = power in watts.
- \(V\) = voltage in volts.
- \(I\) = current in amperes.

Example:

\[
12V \times 5A = 60W
\]

This example illustrates the relationship between voltage, current, and power. A PSU's overall rating and individual output limits must still be read from the manufacturer's power table.

## 4. Common DC Output Rails

Computer PSUs commonly provide output rails such as:

| DC output | Common role |
|---|---|
| +3.3V | Used by specified motherboard and logic circuits |
| +5V | Used by specified motherboard and device circuits |
| +12V | Major power source for CPU voltage-regulator circuitry, GPUs, motors, and other components |

The exact allocation of power depends on the PSU design, motherboard, and component connections.

When evaluating a PSU, do not look only at the large total-wattage number. Review the manufacturer's output table and confirm the available output capability on the relevant rails, especially +12V for modern CPU and GPU systems.

## 5. PSU Wattage and System Requirements

A PSU's wattage rating describes its rated power output under the conditions defined by its manufacturer.

A higher wattage rating does not force the computer to consume that entire amount. The connected components draw the power they require, within the limits of their design and the PSU.

### Why CPU and GPU figures are not the whole system

CPU TDP and GPU TGP are useful component specifications, but they are not a complete measurement of the computer's total power requirement.

A complete system also includes:
- Motherboard and voltage-regulator losses.
- Memory.
- Storage devices.
- Fans and cooling devices.
- USB-powered devices and accessories.
- Other PCIe cards and peripherals.
- Short-duration load changes and power excursions.

Therefore, adding CPU TDP and GPU TGP gives only a simple component reference, not a complete PSU sizing calculation.

### Manufacturer system-power recommendations

Graphics-card manufacturers may publish a recommended or minimum system PSU rating. Read the footnotes: the estimate may be based on a reference CPU and reference GPU design, and actual add-in-card models or system configurations may require different power.

Use manufacturer recommendations as a starting point, not as a substitute for checking the complete system.

## 6. PSU Input Label and Specifications

A PSU specification page or product label may include:

| Label item | Meaning |
|---|---|
| Total Power / Wattage | Rated power output |
| AC Input Voltage | Supported incoming AC voltage range |
| Input Current | Maximum/rated input current under the stated conditions |
| Frequency | Supported AC supply frequency |
| DC Output Table | Output voltage rails and their current/power limits |
| Efficiency Rating | Efficiency classification or test certification |
| Form Factor | Physical PSU size/standard |
| Connector List | Types and counts of supplied cables/connectors |
| Protections | Electrical protection features documented by the manufacturer |

**Do not confuse input current with DC output current.** Input current is measured on the AC side; the output table describes the PSU's DC outputs.

## 7. PSU Connectors

The connector must match the component's required connector type and the PSU's supplied cable configuration.

### ATX 24-pin motherboard connector

- Supplies main power to the motherboard.
- Commonly a 24-pin connector.
- The PSU specification for the selected example lists one modular ATX 24-pin cable.

### EPS / CPU 4+4 connector

- Supplies CPU power through the motherboard's CPU power connector.
- The 4+4 design can be joined to form an 8-pin EPS connector.
- Do not confuse it with a PCIe 6+2 GPU cable; they serve different purposes and have different pinouts.

### PCIe 6+2 connector

- Used to supply auxiliary power to compatible graphics cards.
- The 6-pin and 2-pin sections combine to form an 8-pin PCIe connector.
- The actual GPU may require one or more PCIe connectors, depending on its model.

### 12V-2x6 connector

- A newer high-power GPU connector with a 12+4-pin arrangement.
- Used by compatible graphics cards and PSU cables.
- Confirm the exact GPU requirement and the PSU's rated cable capability.
- Ensure the connector is fully seated and follow the manufacturer's routing and installation guidance.

### SATA Power connector

- Supplies power to SATA storage devices such as 2.5-inch SATA SSDs and 3.5-inch SATA HDDs.
- It is different from the SATA data cable.
- The SATA data cable connects the drive to the motherboard; the PSU's SATA power cable supplies electrical power.

### Important connector rule

A connector's physical shape is not sufficient proof of compatibility. Verify:
- Connector type and pinout.
- Cable purpose (CPU/EPS vs PCIe/GPU).
- Cable count and connector count.
- PSU model and cable revision.
- Component manufacturer's requirements.

Never force a connector into a socket.

## 8. Modular, Semi-Modular, and Non-Modular PSUs

### Non-Modular

The cables are permanently attached to the PSU.

### Semi-Modular

Some essential cables are permanently attached; other cables can be connected as needed.

### Fully Modular

All output cables are detachable from the PSU. Only the cables required for the build need to be connected.

**Critical safety warning:** Modular PSU cables are not universally interchangeable. The PSU-side connector may look similar while its pinout differs between brands or product families. Use only cables explicitly approved for the exact PSU model/revision.

## 9. PSU Form Factor and Case Compatibility

The PSU must physically fit the computer case.

Common form-factor families include:
- **ATX:** common in desktop systems.
- **SFX:** a smaller form factor used in compact systems.
- **Other compact variants:** may be used in specialized cases.

Before installing or selecting a PSU, check:
1. Supported PSU form factor in the case manual.
2. PSU height, width, and depth.
3. Mounting points and orientation.
4. Cable length and cable-routing room.
5. Clearance around the PSU and other components.

Do not assume that any 750W PSU fits any desktop case.

## 10. Cooling, Efficiency, and Protection

### Cooling

PSUs produce heat during operation. A fan and internal thermal design help control operating temperature.

Some models use fan modes that reduce or stop fan rotation at low loads. Follow the manufacturer's description rather than assuming that a stationary fan means a fault.

### Efficiency

A PSU does not deliver all input electrical energy to the computer; some energy is lost as heat.

Efficiency describes the fraction of input power converted into useful output power under specified test conditions. Efficiency certification is useful, but it is not the only measure of PSU quality.

### Protection Features

Depending on the product, protective circuits may include:
- Over-Voltage Protection (OVP).
- Under-Voltage Protection (UVP).
- Over-Current Protection (OCP).
- Over-Power Protection (OPP).
- Short-Circuit Protection (SCP).
- Over-Temperature Protection (OTP).

Check the exact manufacturer's specification for the unit; do not assume every PSU includes identical features.

## 11. Why Wattage Alone Is Not Enough

A PSU can have a high wattage rating and still be unsuitable for a particular system.

A proper assessment must include:

1. **Total system demand:** CPU, GPU, motherboard, storage, fans, and peripherals.
2. **Output capability:** the available power on relevant DC rails, especially +12V.
3. **Connectors:** correct ATX, EPS/CPU, PCIe/12V-2x6, and SATA connections.
4. **Cable configuration:** number of actual cables, number of connectors on each cable, and the PSU-side connection.
5. **Form factor and dimensions:** physical fit in the case.
6. **Input range:** supported AC voltage and frequency.
7. **Quality and protection:** design, cooling, protection features, and reliable manufacturer documentation.
8. **Workload and transients:** short-duration demand changes and the complete system's operating conditions.
9. **Exact part variants:** partner graphics cards may differ from the GPU reference design.

## 12. Worked Example — Corsair RM750e and a Desktop System

The supplementary lab uses:
- Corsair RM750e (CP-9020295-NA), 750W.
- AMD Ryzen 5 7600.
- NVIDIA GeForce RTX 4060 Ti 8GB Founders Edition.
- MSI PRO B650-S WIFI motherboard.
- One SATA SSD and one SATA HDD.

### CPU

AMD lists the Ryzen 5 7600 with a 65W Default TDP. TDP is a processor specification; it is not a complete measurement of total computer power.

### GPU

NVIDIA lists the RTX 4060 Ti reference family with 160W or 165W TGP across the listed variants and a 550W minimum system-power recommendation. The recommendation is based on a reference configuration and can vary by system and add-in-card manufacturer.

For this worked example, use the RTX 4060 Ti 8GB Founders Edition reference configuration, with 160W TGP.

### Motherboard

MSI's PRO B650-S WIFI documentation lists:
- One 24-pin ATX power connector.
- Two 8-pin CPU power connectors.

The selected PSU's official cable list shows one 24-pin ATX cable and two EPS/ATX12V 8-pin (4+4) cables.

### PSU

Corsair specifies for the selected RM750e:
- 750W continuous output.
- 100–240V AC input.
- Input current 10A–5A.
- 47–63Hz frequency.
- ATX 3.1 specification.
- PCIe 5.1 support.
- One native 12V-2x6 cable rated for up to 600W.
- Six SATA power connectors.
- Two EPS 8-pin (4+4) CPU connectors.
- Three PCIe 6+2 output connectors listed across two cable types: two on one 12V-2x6-to-dual-6+2 cable and one on a separate PCIe 6+2 cable.

### GPU power connection

NVIDIA's reference guidance permits:
- One PCIe 8-pin cable from the PSU to the GPU's included power adapter; or
- One 300W-or-greater PCIe Gen 5 power cable.

The selected RM750e includes a native 600W-capable 12V-2x6 cable, so the documented cable capability exceeds the 300W reference requirement. If using the adapter route, follow the exact GPU package instructions and the PSU's supplied cable documentation.

### SATA storage

The example includes two SATA-powered storage devices:
- One 2.5-inch SATA SSD.
- One 3.5-inch SATA HDD.

They require two SATA power connectors. Corsair lists six SATA power connectors, distributed over two cable assemblies. SATA data cables are separate and connect to the motherboard.

### Power comparison

The simple sum of CPU Default TDP and GPU TGP is:

\[
65W + 160W = 225W
\]

This is not the entire system's power consumption and must not be used as a complete PSU sizing result.

NVIDIA's published 550W minimum system-power recommendation is a better reference point for the graphics-card configuration. A 750W PSU is above that recommendation by 200W, but final compatibility still requires all the checks described in the practical lab.

## 13. Key Terms

| Term | Definition |
|---|---|
| PSU | Power Supply Unit |
| AC | Alternating Current |
| DC | Direct Current |
| Voltage (V) | Electrical potential difference |
| Current (A) | Rate of electric charge flow |
| Power (W) | Rate of electrical energy transfer |
| Output rail | A regulated DC voltage output such as +3.3V, +5V, or +12V |
| TDP | Thermal Design Power; a processor specification, not a complete system power measurement |
| TGP | Total Graphics Power; a graphics-card power specification |
| EPS | CPU power connector family, commonly 4+4 |
| PCIe 6+2 | Auxiliary GPU power connector |
| 12V-2x6 | Newer 12+4-pin high-power GPU connector |
| SATA Power | PSU connector supplying power to SATA devices |
| Modular PSU | PSU with detachable output cables |
| Form Factor | Standardized physical dimensions and layout |
| OVP / UVP | Over-Voltage / Under-Voltage Protection |
| OCP / OPP | Over-Current / Over-Power Protection |
| SCP / OTP | Short-Circuit / Over-Temperature Protection |

## 14. Lesson Summary

- A PSU converts AC input into regulated DC outputs for computer components.
- Voltage is measured in volts, current in amperes, and power in watts.
- Common PSU output rails include +3.3V, +5V, and +12V.
- CPU and GPU specifications do not by themselves represent the power requirement of the whole system.
- The ATX 24-pin, EPS 4+4, PCIe 6+2, 12V-2x6, and SATA power connectors serve different purposes.
- PSU cables and modular pinouts must be checked for the exact model.
- Form factor and physical dimensions must match the case.
- Efficiency and protection features matter in addition to wattage.
- Never open a PSU for an inspection exercise.
- A compatibility verdict must be based on PSU documentation, motherboard requirements, GPU requirements, storage connectors, and case specifications.

## References

1. [Lesson 07 study page in Notion](https://app.notion.com/p/436cbd8a6006810fbc54ed0dc9245423)
2. [Corsair RM750e — Official product specifications and cable list](https://www.corsair.com/us/en/p/psu/cp-9020295-na/rme-series-rm750e-fully-modular-low-noise-atx-power-supply-cp-9020295-na)
3. [AMD Ryzen 5 7600 — Official specifications](https://www.amd.com/en/products/processors/desktops/ryzen/7000-series/amd-ryzen-5-7600.html)
4. [NVIDIA GeForce RTX 4060 Ti — Official specifications and power guidance](https://www.nvidia.com/en-me/geforce/graphics-cards/40-series/rtx-4060-4060ti/)
5. [MSI PRO B650-S WIFI — Official specifications](https://www.msi.com/Motherboard/PRO-B650-S-WIFI/Specification)
6. [MSI PRO B650-S WIFI — Official manual](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf)

---

*This explanation follows the Lesson 07 topics recorded in the learner's Notion study page and expands them with the completed PSU specification-reading case study.*
