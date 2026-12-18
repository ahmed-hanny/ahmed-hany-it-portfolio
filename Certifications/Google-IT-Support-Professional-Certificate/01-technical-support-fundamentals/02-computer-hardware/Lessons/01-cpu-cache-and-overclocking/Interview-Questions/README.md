# Interview Questions — CPU Cache and Overclocking

**Study status:** Reviewed and understood on December 18, 2026.  
Try to answer each question without reading the suggested answer first. These are study prompts, not a record of a scored interview assessment.

## Q1. What is CPU Cache, and why is it used?

**Suggested answer:** CPU Cache is a small, very fast memory that keeps copies of data and instructions the processor may need soon. It reduces the need to fetch the same data from RAM repeatedly, which can reduce waiting time.

**What to include:** small capacity, high speed, copies of data/instructions, reduced memory-access latency.

## Q2. What is the difference between L1, L2, and L3 Cache?

**Suggested answer:** They are levels in the cache hierarchy. L1 is usually the smallest and fastest, L2 is larger and generally slower than L1, and L3 is usually larger still and generally slower. Exact sizes and organization vary by CPU model.

**What to include:** capacity, relative speed, proximity to cores, model-dependent design.

## Q3. What is the difference between Clock Speed and CPU Cache?

**Suggested answer:** Clock Speed describes the rate of CPU clock cycles and is measured in MHz or GHz. Cache is a small, fast memory that stores selected copies of data and instructions for quicker access. They influence performance in different ways.

## Q4. What is Base Clock (BCLK)?

**Suggested answer:** BCLK is a reference clock used with clock ratios or multipliers to derive processor operating frequencies. It is not the same as the processor's advertised Base Frequency.

## Q5. What is Processor Base Frequency (Base Speed)?

**Suggested answer:** It is the base operating frequency published for the processor under the manufacturer's specified conditions. It should not be confused with BCLK, which is a reference clock used in frequency calculations.

## Q6. What is the difference between Turbo Boost and Overclocking?

**Suggested answer:** Turbo Boost is an automatic feature that can increase CPU frequency above base frequency when power, temperature, workload, and processor limits allow. Overclocking is deliberate manual tuning to operate above default manufacturer settings.

## Q7. What are the risks of Overclocking?

**Suggested answer:** It may increase temperature and power consumption, require stronger cooling, cause instability or crashes, and potentially contribute to hardware degradation or affect warranty coverage depending on manufacturer terms.

## Q8. Why is Overclocking usually avoided on business workstations?

**Suggested answer:** Business systems need predictable performance and reliability. An instability or thermal shutdown may interrupt employees' work, so supported settings and stability are usually more important than a possible performance increase.

## Q9. A CPU has a 100 MHz reference clock and a multiplier of 40. What is the illustrative resulting frequency?

**Suggested answer:** 100 MHz × 40 = 4,000 MHz, which is 4.0 GHz.

**Note:** This is a simplified calculation example, not a measurement of a specific laptop CPU.

## Q10. Task Manager shows Current Speed higher than Base speed. Does this prove Overclocking?

**Suggested answer:** No. The CPU may be increasing its frequency automatically through a feature such as Turbo Boost. A single Current Speed reading does not prove that a user manually changed CPU settings.

## Practice Record

- Review status: **Completed — reviewed and understood.**
- Date: December 18, 2026.
- Numeric score: Not recorded.
- Follow-up focus: Keep Base Clock, Processor Base Frequency, Turbo Boost, and manual Overclocking clearly distinct.
