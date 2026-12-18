# Lesson 09 — Interview Questions and Suggested Answers

## Core Questions

### 1. What is a peripheral device?
A peripheral is a device connected to a computer to provide additional input, output, storage, or communication functionality. Examples include a keyboard, monitor, printer, external drive, and network adapter.

### 2. What is the difference between a port and a connector?
A port is the interface on the computer or peripheral. A connector is the physical end of the cable that plugs into that port.

### 3. Does every USB-C port support video output?
No. USB-C describes the connector shape. Video output depends on the port's supported capabilities, such as DisplayPort Alt Mode or Thunderbolt, and on the cable/adapter and display.

### 4. How would you troubleshoot an unrecognized peripheral?
Confirm compatibility, inspect the cable and port, test a known-good cable or port, check power, review Device Manager and system messages, and verify drivers or device settings.

## Questions Practiced in This Session

### 5. What is the difference between USB-A and USB-C?
Both are connector types used by peripherals and accessories for data and, where supported, power. USB-C is reversible. However, the connector shape does not guarantee specific speed, fast charging, video output, or Thunderbolt support. Check the device and cable specifications.

### 6. What cable connects to an RJ-45 Ethernet port, and how is Ethernet different from Wi-Fi?
An Ethernet cable (commonly Cat5e or Cat6) connects the RJ-45 port to a switch, router, or network outlet. Ethernet is wired; Wi-Fi connects wirelessly using radio waves and normally requires selecting an SSID and authenticating. Both provide network connectivity, but neither alone guarantees Internet service.

### 7. Why might an IT technician prefer Ethernet over Wi-Fi during troubleshooting?
Ethernet often provides a more stable and consistent connection and is less affected by wireless interference. It also avoids Wi-Fi association and password configuration for that wired link. It does not guarantee faster Internet in every situation; actual performance depends on the network, link speed, equipment, and Internet service.

### 8. A user connects an Ethernet cable but sees “No Internet.” Does that prove the RJ-45 port is faulty?
No. Possible causes include a bad cable, a switch/router issue, a disabled adapter or driver, DHCP failure, invalid IP settings, gateway/DNS problems, or an upstream Internet outage. Confirm physical link and configuration before suspecting hardware failure.

### 9. What are the first three checks when Ethernet is connected but there is no Internet?
1. Check that the cable is firmly connected at both ends and inspect link/activity LEDs.
2. Confirm the Ethernet adapter is enabled and reports a physical link.
3. Inspect IP configuration, default gateway, and DNS (for example, with "ipconfig /all" on Windows).

Then test a known-good cable/port and isolate gateway versus DNS reachability.

### 10. Why is Wi-Fi status not necessarily relevant when troubleshooting a wired Ethernet connection?
Ethernet and Wi-Fi are separate network interfaces. If the user is actively using Ethernet, Wi-Fi being disabled does not normally prevent the wired connection from working. Check the interface carrying the traffic.

## Scenario: External Monitor Does Not Work Through USB-C

**Question:** A user connects a monitor through USB-C, but there is no picture. What should you check?

**Suggested answer:** Verify that the specific USB-C port supports video output (DisplayPort Alt Mode or Thunderbolt), then check the cable/adapter, monitor input selection, display settings, and device compatibility. Do not assume every USB-C port supports video or that the port is defective.

## Interview Reminder
Use a structured troubleshooting explanation: identify the active connection, check the simplest physical causes, verify configuration, isolate with known-good components, and document results. Avoid claiming that a connection guarantees Internet speed or availability.
