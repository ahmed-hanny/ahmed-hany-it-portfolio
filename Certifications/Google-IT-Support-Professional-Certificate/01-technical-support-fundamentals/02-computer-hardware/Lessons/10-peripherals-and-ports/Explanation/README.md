# Lesson 10 — Explanation: Peripherals and Ports

## 1. Peripheral Devices
A **peripheral** is a device connected to a computer to provide additional input, output, storage, or communication capability.

| Category | Purpose | Examples |
|---|---|---|
| Input | Sends data or commands to the computer | Keyboard, mouse, microphone, scanner |
| Output | Presents information from the computer | Monitor, printer, speakers, projector |
| Input / Output | Sends and receives data | Touchscreen, external storage, network adapter |

## 2. Port vs. Connector
- **Port:** The physical interface on the computer or peripheral.
- **Connector:** The physical end of a cable that plugs into a port.
- **Interface / protocol:** Rules defining how data, video, audio, or power are transmitted.

The connector's appearance alone may not reveal its full capabilities.

## 3. Common Port Families

| Port | Typical use | Cable / device | Classification |
|---|---|---|---|
| USB-A | Peripherals, storage, data transfer, bus power | USB-A cable, keyboard, mouse, flash drive | Data / Power |
| USB-C | Supported data and, depending on implementation, display or power | USB-C cable, dock, compatible display | Data; possibly Display / Power |
| HDMI | Digital video and audio output | HDMI cable / monitor / TV | Display / Audio |
| DisplayPort | Digital display output | DisplayPort cable / monitor | Display / Audio |
| VGA | Analog video output | VGA cable / older monitor or projector | Display |
| RJ-45 Ethernet | Wired network connectivity | Ethernet twisted-pair cable (e.g. Cat5e/Cat6) | Network / Data |
| 3.5 mm headset combo | Headphone output and microphone input | Compatible headset | Audio |
| SD card reader | Reads/writes memory cards | SD card | Data |
| DC-in | Supplies power to the laptop | Compatible AC adapter | Power |

## 4. USB-A and USB-C: Shape Is Not Capability
- USB-A and USB-C identify connector form factors.
- USB-C is reversible, but that does not automatically mean the port supports high data rates, USB Power Delivery, video output, or Thunderbolt.
- Video may depend on DisplayPort Alt Mode or Thunderbolt support.
- Charging depends on the port, power profile, adapter, cable, and device implementation.
- Always check the computer manufacturer's specifications and the cable's supported capabilities.

**Support example:** If an external monitor does not work through USB-C, first confirm that the specific USB-C port supports video output. Do not immediately conclude that the port is damaged.

## 5. Ethernet vs. Wi-Fi

| Ethernet | Wi-Fi |
|---|---|
| Wired connection using Ethernet cable and RJ-45 | Wireless connection using radio waves |
| Usually stable and less affected by radio interference | Can be affected by distance, walls, congestion, and interference |
| Connects to a switch/router or network outlet | Connects to a wireless access point/router |
| No Wi-Fi SSID/password entry is needed for the wired link itself | Usually requires selecting an SSID and authenticating |

Both are ways to connect a device to a network. Neither creates Internet service by itself. Internet access also depends on the router, upstream connection, configuration, and service availability.

## 6. Troubleshooting a Peripheral
1. Confirm the device is compatible with the port and operating system.
2. Inspect the cable and both ends; check for damage or a loose connection.
3. Try a known-good compatible cable or another known-good port.
4. Check power requirements and indicators.
5. Review operating-system notifications and Device Manager.
6. Check the driver, firmware, and device settings.
7. Record the exact error and each test result.

Never force a connector into a port.

## 7. Ethernet: Connected but No Internet
A **No Internet** status does not automatically mean the RJ-45 port is faulty.

Possible causes:
- Damaged or incorrectly seated Ethernet cable.
- Switch/router port issue or no physical link.
- Disabled adapter or driver issue.
- DHCP failure or invalid IP configuration.
- Incorrect default gateway or DNS configuration.
- Upstream router, firewall, or ISP issue.

Initial checks:
1. Check both cable ends and Ethernet link/activity LEDs.
2. Check whether the adapter is enabled and reports a link.
3. Inspect IP address, subnet mask, default gateway, and DNS (for example, using the Windows command "ipconfig /all").

Then isolate the fault with a known-good cable/port and test gateway reachability and DNS resolution, following network policy.

## 8. Dell Latitude 5580 — Model Reference

![Dell Latitude 5580 rear view — Ethernet, HDMI, USB 3.0 and DC-in](https://supportkb.dell.com/img/ka0Do0000001pjZIAQ/ka0Do0000001pjZIAQ_en_US_4.jpeg)

![Dell Latitude 5580 left-side view — optional Type-C, USB, SD reader and optional Smart Card Reader](https://supportkb.dell.com/img/ka0Do0000001pjZIAQ/ka0Do0000001pjZIAQ_en_US_8.jpeg)

![Dell Latitude 5580 right-side view — headset, optional SIM, USB PowerShare and VGA](https://supportkb.dell.com/img/ka0Do0000001pjZIAQ/ka0Do0000001pjZIAQ_en_US_9.jpeg)

**Configuration note:** The model family may include optional features. The actual device configuration takes precedence over a generic model diagram. Dell specifies three USB 3.0 ports, one with PowerShare; HDMI; VGA; RJ-45; headset/mic combo; SD reader; optional micro-SIM; and an optional USB-C/DisplayPort docking implementation. Thunderbolt 3 availability depends on configuration.

## Key Vocabulary

| Term | Meaning |
|---|---|
| Peripheral | Attached device that extends computer functionality |
| Port | Interface on a device |
| Connector | Cable end that plugs into a port |
| USB PowerShare | Feature allowing a designated USB port to supply power |
| RJ-45 | Common modular connector used for Ethernet |
| SSID | Name identifying a Wi-Fi network |
| DHCP | Protocol commonly used to assign IP configuration automatically |
| Default gateway | Router used to reach destinations outside the local subnet |
| DNS | Resolves host/domain names to IP addresses |
