# Interview Questions — Random Access Memory (RAM)

**Status:** Prepared for review. Attempt each question in your own words before reading the suggested answer.

## Q1. What is RAM?

**Suggested answer:** RAM is volatile working memory that temporarily holds program instructions and data currently needed by the operating system and applications.

## Q2. What is the difference between RAM and an SSD?

**Suggested answer:** RAM is fast, temporary working memory and loses its contents when power is removed. An SSD is non-volatile storage that retains successfully written files and programs without power.

## Q3. What is the difference between RAM and CPU Cache?

**Suggested answer:** Both are temporary memory, but CPU Cache is much smaller and faster and is located in or very close to the processor. RAM holds the broader working set of the OS and applications; cache keeps selected copies of data/instructions close to the CPU.

## Q4. What happens when you launch an application?

**Suggested answer:** The operating system reads the required application components from persistent storage into memory, establishes the application's working state in RAM, and the CPU executes its instructions. CPU Cache may hold frequently/recently needed data and instructions.

## Q5. What happens to RAM contents during a sudden power loss?

**Suggested answer:** RAM is volatile, so its contents are lost when power is removed. Successfully saved files on SSD/HDD remain, while unsaved changes may be lost.

## Q6. If the computer restarts, how can the user open a previously saved document again?

**Suggested answer:** The document remained on persistent storage. After Windows boots, the user opens the application and document; Windows reads the saved file from storage into RAM again.

## Q7. Can AutoRecover always restore unsaved work after power loss?

**Suggested answer:** No. Recovery depends on the application and whether recovery data was successfully written. It may restore some work, but it is not guaranteed.

## Q8. Why can DDR3, DDR4, and DDR5 modules not be treated as interchangeable?

**Suggested answer:** They have different electrical and physical specifications, including module keying/notch and pin layout. The motherboard or device must support the specific DDR generation and form factor.

## Q9. What should you check before buying additional RAM?

**Suggested answer:** Supported DDR generation, module form factor, maximum total capacity, maximum capacity per slot, slot count/availability, supported speeds, and the device/motherboard manufacturer's compatibility guidance.

## Q10. A user's computer slows down when many applications are open. How would you investigate?

**Suggested answer:** Inspect Task Manager's Memory usage and identify the processes using the most RAM. Also inspect CPU and Disk usage, available memory, workload, and whether memory pressure is persistent before recommending a RAM upgrade.

## Q11. Does 16 GB of installed RAM mean one application can use all 16 GB?

**Suggested answer:** No. Windows, drivers, background services, and other applications also use memory. Available memory changes as workloads change.

## Q12. What is the Windows page file?

**Suggested answer:** It is a file on persistent storage that Windows uses as part of virtual memory management, including moving less-active memory pages out of physical RAM under memory pressure. Storage is slower than RAM.

## Scenario Practice

**Scenario:** A user says, “My computer becomes very slow when I open a browser, Teams, and Excel. Should I buy more RAM?”

**Suggested answer framework:**
1. Reproduce or observe the slowdown.
2. Inspect Task Manager → Performance → Memory.
3. Sort Processes by Memory to identify the largest consumers.
4. Check CPU and Disk activity as well.
5. Compare usage with the user's workload and available memory.
6. Verify the device's supported RAM configuration before recommending an upgrade.

## Practice Record

- Explanation review: Pending.
- Interview practice: Pending.
- Date:
- Feedback / corrections:
