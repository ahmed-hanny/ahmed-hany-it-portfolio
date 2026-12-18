# Interview Questions — Lesson 07: Power Supply Units (PSU)

**Course:** Technical Support Fundamentals  
**Unit:** 02 — Computer Hardware  
**Lesson:** 07 — Power Supply Units

Use these questions to practise explaining PSU concepts in clear IT Support language. The suggested answers are learning aids; try answering aloud before reading them.

## Core Concepts

### 1. What is the role of a Power Supply Unit (PSU)?

**Suggested answer:** A PSU converts AC power from the wall outlet into regulated DC power at the voltage levels required by computer components. It supplies power to the motherboard, CPU, GPU, storage devices, and other components.

### 2. What is the difference between AC and DC?

**Suggested answer:** AC periodically changes direction and is supplied by household electrical outlets. DC flows in one direction and is used by internal computer electronics. The PSU converts AC input into DC outputs.

### 3. What is voltage?

**Suggested answer:** Voltage is the electrical potential difference between two points. It is measured in volts (V).

### 4. What is current?

**Suggested answer:** Current is the rate of electric charge flow. It is measured in amperes (A).

### 5. What is electrical power, and how is it calculated in a simple DC circuit?

**Suggested answer:** Power is the rate of electrical energy transfer and is measured in watts. In a simple DC circuit, power equals voltage multiplied by current: P = V × I.

### 6. What are common PSU output rails?

**Suggested answer:** Common DC outputs include +3.3V, +5V, and +12V. Different components and circuits use the voltage levels specified by their designs.

### 7. Does a 750W PSU force a computer to consume 750W?

**Suggested answer:** No. The wattage rating describes the PSU's rated output capability. The computer's components draw the power they require within the limits of their design and the PSU.

## Reading Specifications and Connectors

### 8. What information should you record from a PSU label?

**Suggested answer:** I would record the exact model, rated output wattage, AC input-voltage range, input current, supported frequency, DC output table, connector/cable list, form factor, and manufacturer-documented efficiency and protection features.

### 9. What is the difference between input current and output current?

**Suggested answer:** Input current is drawn from the AC supply and is stated on the input label. Output current describes the DC current available on the PSU's output rails. They are different sides of the power conversion process.

### 10. What is the purpose of the ATX 24-pin connector?

**Suggested answer:** It supplies the main power connection to the motherboard.

### 11. What is an EPS 4+4 CPU connector?

**Suggested answer:** It is a CPU power connector that can be joined into an 8-pin EPS connector. It supplies power to the motherboard's CPU power input. It must not be confused with a PCIe 6+2 GPU connector.

### 12. What is a PCIe 6+2 connector used for?

**Suggested answer:** It supplies auxiliary power to compatible graphics cards. The 6-pin and 2-pin pieces can be combined to form an 8-pin connector.

### 13. What is the purpose of a 12V-2x6 connector?

**Suggested answer:** It is a newer high-power 12+4-pin connector used by compatible GPUs. The exact cable capability and GPU requirement must be checked in the PSU and GPU documentation.

### 14. What is the difference between SATA power and SATA data?

**Suggested answer:** SATA power comes from the PSU and provides electrical power to a SATA storage device. SATA data connects the drive to the motherboard and carries data. They are separate cables with different purposes.

### 15. What is the difference between modular and non-modular PSUs?

**Suggested answer:** A non-modular PSU has permanently attached cables. A modular PSU allows cables to be detached and connected as needed. A semi-modular PSU combines both designs.

### 16. Can you use a modular cable from another PSU just because the connector fits?

**Suggested answer:** No. Modular cable pinouts can differ between PSU models and manufacturers. I would use only cables approved for the exact PSU model and revision.

## PSU Selection and Troubleshooting

### 17. Why is selecting a PSU based only on wattage insufficient?

**Suggested answer:** Wattage alone does not confirm the +12V output capability, connector type and count, cable configuration, input-voltage range, case fit, cooling, quality, protection features, or the actual needs of the complete system. All of these must be checked.

### 18. Why should CPU TDP and GPU TGP not simply be added and treated as total system power?

**Suggested answer:** These are component specifications and do not represent the entire computer. The motherboard, storage, memory, fans, peripherals, and transient load changes also matter. Manufacturer system-power recommendations and the complete configuration must be considered.

### 19. What should you check before installing a PSU into a desktop case?

**Suggested answer:** I would review the case manual for supported PSU form factor and dimensions, mounting points, depth clearance, cable-routing space, and airflow. I would also verify the PSU model and all required cables.

### 20. Is a higher-wattage PSU automatically harmful to a computer?

**Suggested answer:** No. A compatible PSU with a higher output rating does not force the components to consume the full rated wattage. However, the unit must still meet the system's electrical, connector, physical, and quality requirements.

## Scenario-Based Questions

### 21. A computer has a 750W PSU. Does that prove it can power any graphics card?

**Suggested answer:** No. I would identify the exact PSU model and revision, review its power table and cable list, and check the GPU's power rating and required connectors. I would also confirm the CPU, motherboard, other components, and case requirements.

### 22. A graphics card needs one 8-pin PCIe connector. The PSU has two EPS 4+4 connectors. Can you use an EPS cable?

**Suggested answer:** No. EPS/CPU and PCIe/GPU connectors have different pinouts and purposes. I would use the correct PCIe cable supplied or approved for that PSU.

### 23. A system has two SATA drives and one NVMe M.2 SSD. How many SATA power connectors are needed for those drives?

**Suggested answer:** Two SATA power connectors: one for each SATA drive. The NVMe M.2 SSD receives power through its motherboard slot and does not require a separate SATA power connector.

### 24. A PSU has enough SATA connectors, but the case does not support the PSU's physical dimensions. Is it compatible?

**Suggested answer:** No. Connector count is only one part of compatibility. The PSU must also fit the supported form factor and dimensions of the case.

### 25. A PSU label says 100–240V AC. What does that tell you?

**Suggested answer:** It indicates the AC input-voltage range supported by the PSU. I would also check its supported frequency and current ratings, then verify the local supply and the exact manufacturer documentation.

## Practice Checklist

- [ ] I can explain AC-to-DC conversion.
- [ ] I can distinguish voltage, current, and power.
- [ ] I can identify +3.3V, +5V, and +12V output rails.
- [ ] I can read input voltage, current, frequency, and wattage from a PSU specification.
- [ ] I can distinguish ATX 24-pin, EPS 4+4, PCIe 6+2, 12V-2x6, and SATA power connectors.
- [ ] I can distinguish SATA power from SATA data.
- [ ] I understand modular cable compatibility risks.
- [ ] I can explain why PSU wattage alone is insufficient.
- [ ] I can review case form factor and dimensions.
- [ ] I know never to open a PSU for a routine inspection.

---

*Suggested answers are study aids. Practise explaining the reasoning and manufacturer-verification steps in your own words.*
