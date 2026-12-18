# Practical Lab — Read PSU Specifications Safely

> **Supplementary specification-reading exercise — not an official Coursera lab.**  
> This is a paper-based worked example using published manufacturer specifications. No PSU was opened, powered, installed, or modified.

## Lab Overview

| Item | Details |
|---|---|
| Status | Completed — worked example and verification documented |
| Completion date | December 18, 2026 |
| Category | Computer Hardware / Power Supply Units |
| Exercise type | Read manufacturer specifications only |
| PSU | Corsair RM750e, CP-9020295-NA |
| CPU | AMD Ryzen 5 7600 |
| GPU | NVIDIA GeForce RTX 4060 Ti 8GB Founders Edition |
| Motherboard | MSI PRO B650-S WIFI |
| Storage assumption | One SATA SSD and one SATA HDD |
| Safety | PSU not opened; no internal parts touched |

## Objective

Read the PSU's external/product specifications, record wattage and AC input values, identify its supplied connectors, compare them against the selected CPU, GPU, motherboard, and storage requirements, and explain why wattage alone is not enough to confirm compatibility.

## Safety Scope

- Read the PSU product label, official product page, and manufacturer's documentation only.
- Never open the PSU enclosure.
- Never touch internal PSU components or circuitry.
- Never attempt to discharge capacitors or perform a DIY electrical test.
- Never short PSU pins as part of this exercise.
- Do not connect or energize any hardware for this lab.
- Use only manufacturer-approved cables if a real installation is separately approved and performed.

## Step 1 — Select the Example PSU

The worked example uses the **Corsair RM750e, part number CP-9020295-NA**.

### Recorded PSU Specifications

| Field | Manufacturer specification |
|---|---|
| Product | Corsair RMe Series RM750e |
| Part number / SKU | CP-9020295-NA |
| Continuous output power | 750W |
| AC input voltage | 100–240V |
| Input current | 10A–5A |
| Input frequency | 47–63Hz |
| ATX standard | ATX 3.1 |
| PCIe standard | PCIe 5.1 compatible |
| GPU connector | Native 12V-2x6 cable, rated up to 600W |
| Modular design | Fully modular |
| Efficiency information | Cybenetics Gold |
| Dimensions | 140 × 150 × 86 mm |

**Interpretation:** The PSU accepts an AC input range of 100–240V and provides up to 750W continuous output as specified by Corsair. Input current is an AC-side rating; it should not be confused with current available on the DC output rails.

## Step 2 — Select CPU, GPU, Motherboard, and Storage

### CPU — AMD Ryzen 5 7600

AMD lists:
- 6 CPU cores and 12 threads.
- Default TDP: 65W.
- AM5 socket.

For this exercise, record **65W Default TDP**. Do not interpret TDP as a complete measurement of the entire PC's power consumption.

### GPU — NVIDIA GeForce RTX 4060 Ti 8GB Founders Edition

NVIDIA's reference specifications list:
- RTX 4060 Ti family TGP values of 160W or 165W across its listed memory variants.
- Minimum system power recommendation: 550W.
- Reference GPU auxiliary power options: one PCIe 8-pin cable through the supplied adapter, or a PCIe Gen 5 cable rated at 300W or greater.

For this worked example, the selected RTX 4060 Ti 8GB Founders Edition reference configuration is treated as a 160W TGP model.

**Important:** NVIDIA states that add-in-card specifications can vary by graphics-card manufacturer. The exact partner GPU's own documentation must be checked before installation.

### Motherboard — MSI PRO B650-S WIFI

MSI's official specification/manual lists:
- One 24-pin ATX main power connector.
- Two 8-pin CPU power connectors (CPU_PWR1 and CPU_PWR2).

This gives us a defined requirement for the motherboard connector comparison instead of assuming the board needs only one EPS connector.

### Storage assumption

The example contains:
1. One 2.5-inch SATA SSD.
2. One 3.5-inch SATA HDD.

Each drive requires one SATA power connector from the PSU. SATA data cables are separate and connect to the motherboard.

## Step 3 — Estimate System Power Requirements

| Component | Manufacturer figure |
|---|---:|
| AMD Ryzen 5 7600 | 65W Default TDP |
| NVIDIA RTX 4060 Ti 8GB reference | 160W TGP |
| Simple arithmetic sum | 225W |
| NVIDIA minimum system-power recommendation | 550W |
| Selected PSU continuous output rating | 750W |

### Calculation

\[
65W + 160W = 225W
\]

This 225W value is only the sum of the stated CPU TDP and GPU TGP figures. It is **not** the complete computer power requirement.

It excludes or does not directly represent the motherboard, memory, storage, cooling fans, peripherals, and short-duration load changes. CPU TDP and GPU TGP are not interchangeable with a complete system PSU-sizing measurement.

NVIDIA's reference minimum system power is 550W, based on a system configured with a Ryzen 9 5900X. NVIDIA notes that actual system requirements can vary by configuration.

### Comparison

\[
750W - 550W = 200W
\]

The PSU's rated 750W continuous output is 200W higher than NVIDIA's 550W reference minimum system-power recommendation.

**What this tells us:** The wattage comparison is favorable on paper. It does not by itself prove full compatibility.

## Step 4 — Compare Connectors Required vs. Available

### Corsair RM750e — Official Cable Inventory

| Cable / connector | Supplied quantity |
|---|---:|
| Modular ATX 24-pin | 1 |
| EPS / ATX12V 8-pin (4+4) | 2 |
| Native 12V-2x6 (12+4) | 1 |
| 12V-2x6 to Dual PCIe 8-pin (6+2) | 2 GPU-side 6+2 connectors on one cable |
| PCIe 8-pin (6+2) | 1 |
| SATA power connectors | 6 total |
| PATA connectors | 2 total |

The six SATA power connectors are distributed across two cable assemblies:
- One cable containing four straight SATA power connectors.
- One SATA/PATA cable containing two SATA and two PATA connectors.

The 12V-2x6-to-dual-6+2 cable provides two 6+2 GPU-side connectors. The PSU also lists one separate PCIe 6+2 connector and one native 12V-2x6 lead.

### Connector Comparison

| Connector type | Required by selected example | PSU provides | Result |
|---|---:|---:|---|
| ATX motherboard 24-pin | 1 | 1 | Available |
| CPU EPS 8-pin (4+4) | Motherboard exposes 2 sockets; check manual for the required population | 2 | Both available on paper |
| GPU PCIe 8-pin | 1 if using NVIDIA's adapter method | 3 × 6+2 connectors listed | Available |
| GPU PCIe Gen 5 / 12V-2x6 | Alternative GPU connection | 1 native 12V-2x6 cable rated up to 600W | Available |
| SATA Power | 2 | 6 | Available |

### CPU / Motherboard Connector Check

The MSI PRO B650-S WIFI has two CPU 8-pin power connectors. Corsair lists two separate EPS / ATX12V 8-pin (4+4) cables.

The PSU provides two EPS 4+4 cables, matching the motherboard's two CPU power sockets in connector availability. The exact motherboard manual and CPU configuration determine whether both sockets must be populated; do not assume both are mandatory solely because they are present.

### GPU Connector Check

NVIDIA provides two reference connection options for the RTX 4060 Ti Founders Edition:

**Option A — PCIe 8-pin adapter route**
- Use one PSU PCIe 8-pin (6+2) connector with the NVIDIA-supplied adapter, following the GPU instructions.

**Option B — PCIe Gen 5 cable route**
- Use one 300W-or-greater PCIe Gen 5 cable from the PSU.
- Corsair lists a native 12V-2x6 cable rated up to 600W, which exceeds the NVIDIA reference 300W cable requirement.

The exact partner GPU model must be checked because add-in-card manufacturers may use different connectors and power specifications.

### SATA Storage Connector Check

The example has two SATA-powered devices:
- One SATA SSD.
- One SATA HDD.

Required SATA power connectors = **2**.

The Corsair PSU provides **6** SATA power connectors, distributed across two cable assemblies. Therefore, two connectors are available for the two assumed drives.

**Important distinction:** SATA power comes from the PSU. SATA data goes from the drive to the motherboard. The PSU's SATA connector count does not count motherboard SATA data ports.

An NVMe M.2 SSD receives power through the motherboard's M.2 slot and does not need a separate SATA power connector.

## Step 5 — Why Wattage Alone Is Not Enough

A PSU can have sufficient total wattage but still be unsuitable for the intended system.

A complete compatibility check must include:

1. **Power output and rails:** Confirm the total continuous output and the manufacturer's DC output table, especially the +12V output capability.
2. **CPU connectors:** Confirm the number and type of EPS connectors required by the motherboard.
3. **GPU connectors:** Confirm PCIe 6+2 or 12V-2x6 requirements for the exact GPU model.
4. **SATA connectors:** Count all SATA-powered devices and compare the required connectors with the PSU cable inventory.
5. **Input voltage and frequency:** Confirm the PSU accepts the available AC source.
6. **Form factor and dimensions:** Check the case manual and PSU dimensions.
7. **Cooling and airflow:** Ensure the PSU and case installation allow the manufacturer's required airflow.
8. **Quality and protections:** Review the manufacturer's design, thermal behavior, efficiency information, and protection features.
9. **Load behavior:** Consider the full system and load changes, not only CPU/GPU headline figures.
10. **Cable compatibility:** Use only manufacturer-approved modular cables for the exact PSU model and revision.

A high wattage number cannot compensate for an incompatible connector, incorrect cable pinout, unsupported input voltage, or a PSU that cannot physically fit the case.

## Final Verification — Compatibility Recommendation

> The selected Corsair RM750e (CP-9020295-NA) provides 750W continuous output and accepts 100–240V AC input at 47–63Hz. Its 750W rating is above NVIDIA's 550W minimum system-power recommendation for the RTX 4060 Ti reference configuration. The PSU's documented cable inventory includes two EPS 4+4 CPU connectors for the MSI PRO B650-S WIFI's two CPU 8-pin inputs, a native 600W-capable 12V-2x6 GPU cable and PCIe 6+2 options for the reference RTX 4060 Ti, and six SATA power connectors for the two SATA drives assumed in the example. This is a favorable preliminary specification comparison. A final compatibility approval still requires the exact graphics-card add-in model, PSU revision and supplied cable set, case form factor/dimensions, and all manufacturer manuals to be verified.

### Final Result

**Preliminary paper compatibility check: PASS, subject to exact model and installation verification.**

This result is not a statement that the components have been physically installed or tested together. The case model and exact partner GPU model were not specified, so case clearance and the final GPU cable requirement remain unverified.

## Lessons Learned

- A PSU converts AC input to regulated DC outputs.
- Voltage, current, and power are related but different measurements.
- PSU wattage is only one part of the compatibility check.
- EPS 4+4 and PCIe 6+2 cables serve different purposes and must not be interchanged.
- SATA Power and SATA data are separate connections.
- Connector count must be checked against actual cable inventory.
- GPU requirements can differ between Founders Edition and partner-card models.
- Form factor and dimensions must be checked against the case.
- Modular PSU cables must be approved for the exact PSU model/revision.
- A safe specification-reading lab never requires opening the PSU.

## Verification Checklist

- [x] Selected a PSU using manufacturer product specifications.
- [x] Recorded wattage, AC input voltage, input current, and frequency.
- [x] Recorded CPU and GPU reference specifications.
- [x] Selected a motherboard with documented CPU and ATX power connectors.
- [x] Compared EPS CPU connectors required and supplied.
- [x] Compared GPU power connection options with PSU cable options.
- [x] Counted SATA power connectors required for the two assumed drives.
- [x] Explained why total wattage alone is insufficient.
- [x] Listed outstanding checks before final compatibility approval.
- [x] Did not open, power, install, or modify any PSU or computer hardware.

## References

1. [Corsair RM750e CP-9020295-NA — Official specifications and cable list](https://www.corsair.com/us/en/p/psu/cp-9020295-na/rme-series-rm750e-fully-modular-low-noise-atx-power-supply-cp-9020295-na)
2. [AMD Ryzen 5 7600 — Official specifications](https://www.amd.com/en/products/processors/desktops/ryzen/7000-series/amd-ryzen-5-7600.html)
3. [NVIDIA GeForce RTX 4060 Ti — Official specifications and PSU guidance](https://www.nvidia.com/en-me/geforce/graphics-cards/40-series/rtx-4060-4060ti/)
4. [MSI PRO B650-S WIFI — Official specification page](https://www.msi.com/Motherboard/PRO-B650-S-WIFI/Specification)
5. [MSI PRO B650-S WIFI — Official manual](https://download.msi.com/archive/mnu_exe/mb/PROB650-SWIFI.pdf)

---

*Supplementary read-only specification exercise. Completed December 18, 2026. No PSU was opened or modified.*
