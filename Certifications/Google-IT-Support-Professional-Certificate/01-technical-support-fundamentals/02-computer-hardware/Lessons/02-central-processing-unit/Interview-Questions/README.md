# Interview Questions — Central Processing Unit (CPU)

**Study status:** Reviewed on December 18, 2026.  
Try to answer each question in your own words before reading the suggested answer.

## Q1. What does the CPU do?

**Suggested answer:** The CPU executes program instructions and performs arithmetic, logical, comparison, and data-movement operations. It works with RAM, cache, storage, and other motherboard components to run programs.

**What to include:** instruction execution, processing, interaction with system components.

## Q2. What is an Instruction Set?

**Suggested answer:** It is the collection of basic instructions a processor can execute, such as addition, comparison, moving data, and controlling program flow. The system software and applications must support the relevant processor architecture and features.

## Q3. What is the difference between LGA, PGA, and BGA?

**Suggested answer:**
- LGA: contact pins are in the motherboard socket; the CPU has flat contact pads.
- PGA: pins are on the processor and fit into holes in the motherboard socket.
- BGA: solder balls under the processor connect it directly to the motherboard, so it is not a conventional removable socketed CPU.

## Q4. Why is matching the CPU socket or package to the motherboard important?

**Suggested answer:** The physical and electrical interface must match. However, matching the interface alone is not enough; chipset, BIOS/UEFI, CPU generation/model, power delivery, cooling, and the manufacturer's supported configuration must also be checked.

## Q5. What is Thermal Throttling?

**Suggested answer:** It is a protective behavior where the processor automatically reduces frequency and/or power when temperatures approach limits, helping reduce heat. Performance may drop temporarily.

## Q6. What is the difference between a 32-bit and 64-bit system?

**Suggested answer:** They use different architecture widths and address capabilities. A 64-bit system can support a much larger address space and more memory than a typical 32-bit system. System Information can show whether Windows is running on an x64-based PC.

## Q7. What does BGA mean for laptop CPU replacement?

**Suggested answer:** BGA means the processor is soldered directly to the motherboard using solder balls. It is not a normal removable socketed CPU. A replacement requires specialist board-level rework or, more commonly in regular service, replacement of the compatible system board.

## Q8. A user wants to buy a faster Core i7 CPU for a laptop. What do you check first?

**Suggested answer:** Identify the exact laptop model and configuration, exact CPU model, motherboard/system-board part number and revision, CPU package/socket, official supported CPU list, chipset, BIOS support, power requirements, and cooling capability. Do not approve a purchase based only on brand or generation.

## Q9. The Dell Latitude 5580 manual lists several CPU configurations. Does that mean any listed processor can be installed on the user's existing board?

**Suggested answer:** No. The list may describe different factory configurations or system-board variants. The exact motherboard part number/revision and OEM support information must be checked before deciding whether a replacement board or processor is compatible.

## Q10. What is the safer practical approach when a laptop CPU is BGA-mounted?

**Suggested answer:** Do not attempt a normal CPU swap. Confirm the exact system-board part number and compatible board options. Have a qualified repair specialist assess board-level repair or compare the cost of replacing the complete system board with replacing the laptop.

## Scenario Practice — Learner's Answer

**Question:** An employee wants to purchase a 6th-generation Core i7 to upgrade a Dell Latitude 5580. Is matching the generation enough?

**Learner's answer summary — reviewed and accepted:**
- Check the exact CPU model.
- Check the motherboard/system-board model and part number.
- Check whether the CPU is socketed or BGA soldered.
- Check the manufacturer's supported processor list for the exact board/configuration.
- Check BIOS compatibility.
- Check power consumption and cooling requirements.

**Feedback:** Correct and complete. Important wording refinement: for BGA, refer to the **package / soldered attachment method**, rather than treating it as a removable socket. The exact board part number and official configuration support are essential.

## Practice Record

- Status: **Reviewed and understood.**
- Date: December 18, 2026.
- Numeric score: Not applicable / not recorded.
