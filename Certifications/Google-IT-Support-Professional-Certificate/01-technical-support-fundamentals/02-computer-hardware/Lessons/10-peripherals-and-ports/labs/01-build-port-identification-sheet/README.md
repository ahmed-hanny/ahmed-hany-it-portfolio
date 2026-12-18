# Practical Lab — Build a Port Identification Sheet

**Status:** Completed  
**Device:** Dell Latitude 5580  
**Lab type:** Supplementary, external/read-only inspection — not an official Coursera lab.

## Objective
Identify the external ports on the laptop, record their typical cable/device, classify their functions, and explain why connector shape alone does not establish capability.

## Safety and Privacy
- Inspect the laptop externally only.
- Do not open the chassis or remove components.
- Do not force any connector into a port.
- Do not publish photos showing a Service Tag, serial number, asset tag, or other identifying information.
- No hardware changes or purchases are part of this lab.

## Official Dell Reference Images
These are Dell's published model diagrams used as visual references. They are not learner-taken photographs and optional features may differ by configuration.

### Rear View
![Latitude 5580 rear view](https://supportkb.dell.com/img/ka0Do0000001pjZIAQ/ka0Do0000001pjZIAQ_en_US_4.jpeg)

### Left Side
![Latitude 5580 left side](https://supportkb.dell.com/img/ka0Do0000001pjZIAQ/ka0Do0000001pjZIAQ_en_US_8.jpeg)

### Right Side
![Latitude 5580 right side](https://supportkb.dell.com/img/ka0Do0000001pjZIAQ/ka0Do0000001pjZIAQ_en_US_9.jpeg)

## Port Identification Sheet

| Port | Typical cable / device | Classification | Notes |
|---|---|---|---|
| USB 3.0 Type-A | USB peripherals, flash drive, external storage | Data / Power | Three USB 3.0 ports in model specification; one supports PowerShare |
| USB Type-C (optional) | Compatible USB-C cable, dock, supported display | Data; possibly Display / Power | Optional; capabilities depend on configuration |
| HDMI | HDMI cable / monitor / TV | Display / Audio | Digital output |
| VGA | VGA cable / legacy monitor/projector | Display | Analog video |
| RJ-45 Ethernet | Cat5e/Cat6 Ethernet cable | Network / Data | Wired network |
| 3.5 mm headset combo | Compatible headset | Audio | Headphone + microphone combo |
| SD card reader | SD card | Data | Up to SD 4.0 per Dell specifications |
| DC-in | Compatible Dell AC adapter | Power | Laptop charging/input power |
| Smart Card Reader (optional) | Smart card | Security / Data | Configuration-dependent |
| Micro-SIM slot (optional) | Micro-SIM | Network / Data | Requires compatible WWAN hardware and service |

## Completion Record
The learner confirmed that the listed port types were present on the inspected device and approved the lab. The work was limited to external identification and classification. No disassembly, cable testing, or hardware modification was reported.

**Verification boundary:** The learner's confirmation establishes completion of the identification task; it does not establish electrical testing, negotiated link speed, video output, or optional protocol support. Those require separate compatible-device tests or configuration documentation.

## USB-C Capability Warning
USB-C describes the connector shape only. It does not guarantee a specific data rate, USB Power Delivery, display output, or Thunderbolt support. Verify the exact laptop specification, port capability, cable, and attached device.

## Troubleshooting Notes Practiced

### Ethernet connected, but Windows reports “No Internet”
Do not immediately replace the RJ-45 port. Check, in order:
1. Cable seating and link/activity indicators at both ends.
2. Ethernet adapter enabled state and physical link.
3. IP address, subnet mask, default gateway, and DNS configuration using ipconfig /all.

Then isolate with a known-good cable/port and test gateway reachability and DNS resolution.

### Ethernet vs. Wi-Fi
Ethernet uses a physical cable between the computer and network equipment. Wi-Fi uses radio communication with a wireless access point. A disabled Wi-Fi adapter does not normally prevent an active Ethernet connection from working.

## Result
**Lab completed and approved by the learner.** The port-identification sheet and supporting reference diagrams are documented here.
