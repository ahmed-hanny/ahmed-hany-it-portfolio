# Explanation — PC Assembly Planning and Component Inspection

## 1. Why planning comes before assembly

A desktop PC build should begin with compatibility checks, manuals, a clean work area, and a safe installation plan. Never assume that two components fit together simply because their connectors look similar.

Before assembly:
1. Confirm CPU socket and motherboard support.
2. Confirm motherboard and case form factors.
3. Check CPU cooler mounting support and case clearance.
4. Check RAM, storage, GPU, PSU, and connector requirements.
5. Read the exact manuals for the motherboard, case, CPU, cooler, and PSU.
6. Disconnect power and prepare ESD precautions.

## 2. Motherboard standoffs

Standoffs are small spacers installed between the motherboard tray and the motherboard. They hold the board above the metal case and align with the motherboard's mounting holes.

**Correct installation**
- Identify the motherboard's actual screw holes.
- Install standoffs only in the matching case positions.
- Remove any extra standoff that does not align with a motherboard mounting hole.
- Do not place the motherboard on an incorrectly positioned standoff.

**Why an extra standoff is dangerous:** an incorrectly positioned metal standoff may touch exposed solder points or electrical traces on the underside of the motherboard and cause a short circuit. The primary concern is an electrical short, not simply static electricity.

The standoffs themselves are metal by design. Their purpose is to provide the correct spacing and mounting support.

## 3. CPU socket and alignment

The MSI PRO B650-S WIFI uses an **AM5 socket** and supports the AMD Ryzen 5 7600. The CPU must be aligned according to the socket and processor's orientation indicators (including the small alignment triangle/notches where applicable).

Important precautions:
- Disconnect power before installing or removing a CPU.
- Keep the socket protective cover and protect the socket contacts.
- Never touch or bend socket contacts.
- Never force a CPU into the socket. If it does not sit correctly, stop and re-check orientation and compatibility.
- Follow the CPU and motherboard manufacturer's exact installation instructions.

## 4. CPU_FAN1 versus SYS_FAN

Motherboards provide different fan headers for different roles:

| Header | Intended use |
|---|---|
| CPU_FAN1 | CPU heatsink/cooler fan |
| SYS_FAN | Case/system fan |
| PUMP_FAN (if provided) | Liquid-cooling pump, according to the board and cooler manuals |

On the MSI PRO B650-S WIFI, the CPU_FAN1 and SYS_FAN headers use compatible fan-header connector styles. A case fan may physically connect to a CPU fan header, and a CPU cooler fan may physically fit a SYS_FAN header. Physical fit does not mean the connection is the best choice.

The CPU cooler fan should normally connect to CPU_FAN1 so firmware can monitor its RPM through the expected CPU-fan channel and apply the intended CPU cooling control behavior. If it is connected to SYS_FAN, it may still spin and cool, but firmware may report CPU_FAN1 as missing or show a CPU fan warning. Fan curves and monitoring may also behave differently.

**Important:** connecting a fan to SYS_FAN does not automatically prevent cooling or destroy the CPU. The actual risk depends on whether the cooler fan/pump operates correctly and whether CPU temperature is controlled.

## 5. CPU cooling and temperature monitoring

The CPU cooler transfers heat away from the processor. Its fan moves air through the heatsink or radiator. Liquid coolers may also require a pump connection and radiator fans; follow the exact cooler manufacturer's instructions.

At first boot, verify:
- The CPU is detected in UEFI/BIOS.
- The CPU cooler fan or pump is operating as specified.
- Firmware reports a plausible CPU fan RPM when the fan is expected to spin.
- CPU temperature is stable and not rising abnormally.
- No CPU-fan or thermal warning appears.

A reading such as **85°C in BIOS with CPU Fan Speed = 0 RPM** should be treated as a serious cooling fault until proven otherwise. Stop the system rather than leaving it running, disconnect power before inspecting connections, and investigate the fan, cable, header, cooler mounting, pump (if applicable), and firmware monitoring. Do not assume the CPU itself is defective.

Some systems support zero-RPM fan behavior under low temperatures, but a high temperature combined with 0 RPM is not a condition to ignore.

## 6. Case and motherboard form-factor compatibility

The motherboard form factor defines its physical dimensions and mounting-hole layout. The case must support that form factor.

Common motherboard form factors include:
- ATX
- Micro-ATX (mATX)
- Mini-ITX

For this educational example:
- **Motherboard:** MSI PRO B650-S WIFI — ATX.
- **Case:** Corsair 4000D Airflow — supports ATX motherboards.

Therefore, these two products are compatible in terms of motherboard form factor. This does not automatically confirm every other clearance or component requirement. Before a real build, check CPU cooler height, GPU length, radiator/fan placement, PSU dimensions, storage mounts, and cable routing against the exact case and component specifications.

## 7. ESD and power-disconnection precautions

Electrostatic discharge (ESD) can damage sensitive electronic components. Use a clean, dry, non-carpeted work area; handle components by their edges; avoid touching contacts and exposed circuitry; and use an appropriate grounded ESD wrist strap or mat according to its instructions.

Before working inside a PC:
- Shut down the computer.
- Switch off and unplug the PSU from AC power.
- Disconnect external power and peripherals as appropriate.
- Follow the component manufacturer's instructions for residual-power precautions.
- Never open the PSU enclosure. A PSU can retain dangerous electrical energy even after being unplugged.

## 8. First-boot verification

After a real supervised build, verify the system methodically:
1. Confirm all power and data connections against the manuals.
2. Confirm the CPU cooler fan/pump and case fans are connected to the correct headers.
3. Connect a monitor to the correct graphics output.
4. Power on and observe POST/diagnostic indicators.
5. Enter UEFI/BIOS and confirm CPU and memory detection.
6. Check fan RPM and CPU temperature.
7. If temperatures rise abnormally or the cooler is not operating, shut down and troubleshoot before continuing.

This lesson's exercise was a planning and video-review simulation. No physical first boot was performed.

---

## Guided Questions from the Lab Discussion

These are the questions asked during the guided exercise, with the corrected technical answers for later revision.

### Q1. An extra metal standoff is installed under the motherboard, but it does not line up with a screw hole. What is the risk, and what should you do?

**Answer:** It may touch exposed electrical points on the underside of the motherboard and cause a short circuit. Remove the extra standoff and install only the standoffs that align with the motherboard's mounting holes.

### Q2. What may happen if the CPU cooler fan is connected to SYS_FAN instead of CPU_FAN1?

**Answer:** The fan may still physically fit, spin, and cool the CPU. However, the firmware may report CPU_FAN1 as disconnected or show a CPU fan warning, and CPU-specific fan monitoring/control may not work as expected. Connect the CPU cooler fan to CPU_FAN1 unless the motherboard/cooler manual specifies another arrangement.

### Q3. The CPU fan does not spin at startup. What are the first things to check before suspecting a failed CPU?

**Answer:**
1. Confirm the cooler fan cable is fully connected to the correct CPU_FAN header and correctly oriented.
2. Check the fan cable and blades for visible damage or obstruction; confirm the cooler/pump wiring if it is a liquid cooler.
3. Check firmware fan RPM readings and fan-control settings, then consult the fan/cooler and motherboard manuals.
Do not conclude that the CPU is defective based only on a fan problem.

### Q4. UEFI/BIOS shows CPU Temperature = 85°C and CPU Fan Speed = 0 RPM. What is the likely conclusion and safe response?

**Answer:** Treat this as a possible serious CPU-cooling failure. Shut the system down; do not leave it running to continue testing. Disconnect AC power before checking the fan connection, fan, cooler mounting, pump (if applicable), and header. Re-test only after the cooling system is confirmed operational.

### Q5. What should you verify before choosing a case for a motherboard?

**Answer:** Compare the motherboard's form factor and dimensions with the case's supported motherboard form factors. Then check additional clearances such as CPU cooler height, GPU length, radiator/fan support, PSU size, storage mounts, and cable space.

## Key Takeaways

- Standoffs must align with the motherboard mounting holes; an extra standoff can cause a short circuit.
- The CPU cooler fan normally belongs on CPU_FAN1, not a general SYS_FAN header.
- A fan can physically fit a header without that header being the intended connection.
- High CPU temperature plus 0 RPM requires stopping and checking the cooling system.
- Case/motherboard form-factor compatibility is necessary but not the only clearance check.
- Manufacturer manuals and ESD/power precautions are part of professional hardware support.
