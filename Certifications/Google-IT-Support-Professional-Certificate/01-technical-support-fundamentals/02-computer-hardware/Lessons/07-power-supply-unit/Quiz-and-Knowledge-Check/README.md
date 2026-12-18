# Quiz & Knowledge Check — Lesson 07: Power Supply Units (PSU)

**Course:** Technical Support Fundamentals  
**Unit:** 02 — Computer Hardware  
**Lesson:** 07 — Power Supply Units

Answer each question before opening its explanation. No score is recorded until the learner submits answers for checking.

## Multiple-Choice Questions

### Q1. What is the main purpose of a PSU?

A. Convert DC to AC for the wall outlet  
B. Convert AC input into regulated DC power for computer components  
C. Increase the computer's RAM  
D. Store user data

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — Convert AC input into regulated DC power.**

Computer components need DC outputs at specified voltage levels. The PSU converts the AC input into those outputs.
</details>

### Q2. What does AC stand for?

A. Automatic Current  
B. Alternating Current  
C. Active Connector  
D. Applied Capacity

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — Alternating Current.**

AC periodically changes direction and is supplied by household electrical outlets.
</details>

### Q3. What type of power do internal computer components use?

A. AC  
B. DC  
C. RF  
D. Optical power

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — DC.**

The PSU supplies regulated DC outputs to the computer's internal components.
</details>

### Q4. Which unit measures voltage?

A. Watt  
B. Ampere  
C. Volt  
D. Ohm-hour

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C — Volt.**

Voltage is measured in volts (V).
</details>

### Q5. Which unit measures current?

A. Ampere  
B. Watt  
C. Volt  
D. Hertz

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A — Ampere.**

Current is measured in amperes (A).
</details>

### Q6. Which formula represents power in a simple DC circuit?

A. P = V × I  
B. P = V ÷ I  
C. P = V + I  
D. P = V − I

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A — P = V × I.**

Power in watts equals voltage in volts multiplied by current in amperes for a simple DC circuit.
</details>

### Q7. Which set lists common PSU DC output rails?

A. +3.3V, +5V, +12V  
B. 110V, 220V, 440V  
C. +24V, +48V, +96V  
D. 1V, 2V, 3V only

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A — +3.3V, +5V, +12V.**

These are common DC outputs used by computer components and circuits.
</details>

### Q8. What is the purpose of the ATX 24-pin connector?

A. Power the monitor  
B. Supply main power to the motherboard  
C. Connect the GPU to the display  
D. Supply SATA data

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — Supply main power to the motherboard.**

The ATX 24-pin connector is the main motherboard power connection.
</details>

### Q9. Which connector is intended for CPU power on the motherboard?

A. SATA Power  
B. EPS 4+4  
C. PCIe 6+2  
D. USB-C

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — EPS 4+4.**

EPS/CPU 4+4 is used for the motherboard's CPU power input. It is different from PCIe 6+2.
</details>

### Q10. Which connector is commonly used for auxiliary GPU power?

A. EPS 4+4  
B. SATA data  
C. PCIe 6+2  
D. Front-panel audio

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C — PCIe 6+2.**

PCIe 6+2 is a common auxiliary power connector for compatible graphics cards.
</details>

### Q11. What does a SATA Power connector do?

A. Carries video to the monitor  
B. Supplies power to SATA storage devices  
C. Supplies data to the CPU  
D. Replaces the ATX 24-pin connector

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — Supplies power to SATA storage devices.**

The SATA data cable is separate and connects the drive to the motherboard.
</details>

### Q12. What is a fully modular PSU?

A. A PSU with no cables  
B. A PSU with every output cable permanently attached  
C. A PSU with detachable output cables  
D. A PSU that works without a motherboard

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C — A PSU with detachable output cables.**

A fully modular design lets the builder connect only the cables needed by the system.
</details>

### Q13. Can modular PSU cables be mixed between brands because the connectors look similar?

A. Yes, all modular PSU pinouts are identical.  
B. No, cable pinouts may differ; use cables approved for the exact PSU model/revision.  
C. Yes, if the PSU wattage is identical.  
D. Yes, if the computer starts.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — Use cables approved for the exact PSU model/revision.**

The PSU-side pinout may differ even when connectors appear similar. Incorrect cables can damage equipment.
</details>

### Q14. Why is selecting a PSU based only on wattage insufficient?

A. Wattage is not printed on PSUs.  
B. Connector type/count, output capability, input range, form factor, cooling, quality, and system demand also matter.  
C. All PSUs have identical cables.  
D. Wattage is measured in volts.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — Multiple compatibility checks are required.**

A high wattage rating alone does not confirm that a PSU has the right connectors, electrical output, physical fit, or quality for a particular system.
</details>

### Q15. What is the safest action when inspecting a PSU for a lab?

A. Open the metal casing and inspect capacitors.  
B. Touch the internal circuits after unplugging it.  
C. Read the external label and manufacturer documentation only.  
D. Short the pins to test the PSU.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C — Read external specifications only.**

Do not open a PSU. Internal components can retain dangerous electrical charge even after the unit is unplugged.
</details>

## Practical Knowledge Checks

### Check 1 — Voltage and Current

A simple DC circuit operates at 12V and 5A.

**Question:** What is its power?

<details>
<summary>Show answer</summary>

\[
P=V\times I=12\times5=60W
\]

**Answer:** 60 watts.
</details>

### Check 2 — CPU vs. GPU Connector

A motherboard requires an EPS 8-pin CPU connector. The PSU cable set includes EPS 4+4 and PCIe 6+2 cables.

**Question:** Which cable should be used for the CPU power input?

<details>
<summary>Show answer</summary>

Use the EPS 4+4 cable, combined to form an 8-pin EPS connector. Do not use a PCIe 6+2 cable for CPU power.
</details>

### Check 3 — SATA Device Count

A desktop contains two SATA-powered devices: one SATA SSD and one SATA HDD.

**Question:** How many SATA power connectors are required?

<details>
<summary>Show answer</summary>

**Answer:** Two SATA power connectors, one for each device. The SATA data cables are separate.
</details>

### Check 4 — PSU Selection Scenario

A graphics card manufacturer's reference configuration recommends a 550W system PSU. The selected PSU is rated at 750W. Can you immediately confirm full system compatibility?

<details>
<summary>Show answer</summary>

No. The 750W rating exceeds the reference recommendation, but you must still check the PSU's +12V output capability, exact GPU connector requirement, CPU/EPS connectors, motherboard connectors, SATA requirements, case form factor and dimensions, exact add-in-card variant, PSU cable set, and manufacturer's documentation.
</details>

## Mastery Criteria

You are ready to move on when you can:

- [ ] Explain how a PSU converts AC input to DC output.
- [ ] Distinguish voltage, current, and power.
- [ ] Identify common DC output rails.
- [ ] Read PSU wattage, input-voltage range, current, and frequency.
- [ ] Identify ATX 24-pin, EPS 4+4, PCIe 6+2, 12V-2x6, and SATA power.
- [ ] Distinguish SATA power from SATA data.
- [ ] Explain modular cable compatibility risks.
- [ ] Explain why wattage alone does not prove compatibility.
- [ ] Check PSU form factor and physical dimensions.
- [ ] Explain why a PSU must never be opened for a routine lab.

---

**Scoring note:** No score is recorded in this file. Submit your answers during the lesson review to receive a checked result.
