> **Course placement:** Course 2 — Unit 01: Introduction to Computer Networking.  
> **Mapping note:** Kept as a unit-level lab because a specific lesson mapping has not been confirmed.

# Lab 02 — Identify and Inspect Network Interfaces and Cables

## 1. Lab Overview

This lab focuses on identifying physical and virtual network adapters, inspecting network configuration, reviewing network traffic statistics, and understanding basic Ethernet cable inspection.

The practical exercises were performed on a Windows laptop using PowerShell and VMware Workstation.

## 2. Objectives

- Identify physical and virtual network adapters.
- Understand connected and disconnected interface states.
- Inspect IP configuration and network settings.
- Understand IP addresses, MAC addresses, DNS, DHCP, and the Default Gateway.
- Review network traffic statistics and packet errors.
- Understand Ethernet cable testers and common Ethernet cable categories.

## 3. Lab Environment

| Component | Description |
|---|---|
| Operating System | Windows |
| Command-Line Tool | Windows PowerShell |
| Virtualization Software | VMware Workstation |
| Physical Network Interfaces | Intel Wi-Fi and Intel Ethernet |
| Virtual Network Interfaces | VMware VMnet1 and VMnet8 |
| Active Network Connection | Wi-Fi |

**Privacy and sanitization:** Hostnames, MAC addresses, DUIDs, private IP addresses, and other device-specific network details have been omitted from this public report.

## 4. Practical Exercises

### Step 1 — Identify Network Adapters

**Command:**

```powershell
Get-NetAdapter | Format-Table Name, InterfaceDescription, Status, LinkSpeed -AutoSize
```

**Purpose:** Displays available network interfaces, their descriptions, connection status, and link speed.

**Observations:**

- Wi-Fi — Intel physical wireless adapter, connected.
- Ethernet — Intel physical Ethernet adapter, disconnected.
- VMware Network Adapter VMnet1 — virtual network interface, Up.
- VMware Network Adapter VMnet8 — virtual network interface, Up.
- Bluetooth Network Connection — disconnected.

**Technical notes:**

- A physical network adapter is a hardware component that provides network connectivity.
- A virtual network adapter is a software-based interface created by virtualization software.
- `Up` indicates that the interface is operational; it does not necessarily confirm internet access.
- `Disconnected` does not automatically mean that an adapter is faulty.
- Link speed is the negotiated connection rate, not necessarily the actual internet speed.

### Step 2 — Inspect Network Configuration

**Command:**

```powershell
ipconfig /all
```

**Purpose:** Displays detailed configuration information for network interfaces.

**Important fields:**

| Field | Description |
|---|---|
| IPv4 / IPv6 Address | Identifies the interface on an IP network. |
| Subnet Mask | Defines the network portion of an IPv4 address. |
| Default Gateway | Forwards traffic to destinations outside the local subnet. |
| DHCP Enabled | Indicates whether network configuration is obtained automatically through DHCP. |
| DNS Servers | Resolve domain names into IP addresses. |
| Physical Address | MAC address associated with the network interface. |

**Observations:**

- The Wi-Fi interface had an active IPv4 configuration.
- DHCP was enabled on the Wi-Fi interface.
- A default gateway and DNS server addresses were configured.
- VMware VMnet1 and VMnet8 had separate private IPv4 network configurations.
- The physical Ethernet adapter was disconnected.
- The host-side VMnet1 and VMnet8 interfaces did not display a default gateway.

**Technical notes:**

- DHCP automatically provides network configuration to clients.
- DNS translates domain names into IP addresses.
- The Default Gateway provides a path to other networks.
- VMware VMnet1 is typically used for Host-only networking.
- VMware VMnet8 is typically used for NAT networking.

### Step 3 — Inspect Network Adapter Statistics

**Command:**

```powershell
Get-NetAdapterStatistics | Format-Table Name, ReceivedBytes, SentBytes, ReceivedPacketErrors, OutboundPacketErrors -AutoSize
```

**Purpose:** Displays traffic counters and reported packet errors for network adapters.

**Observations:**

- Wi-Fi had approximately 2.33 GB of received data.
- Wi-Fi had approximately 124.27 MB of sent data.
- The displayed received and outbound packet error counters were zero at the time of inspection.
- Ethernet showed zero traffic, consistent with its disconnected status.

**Technical notes:**

- `ReceivedBytes` is the total data received by the adapter.
- `SentBytes` is the total data transmitted by the adapter.
- `ReceivedPacketErrors` reports receive-side packet errors.
- `OutboundPacketErrors` reports transmit-side packet errors.

These are cumulative adapter counters, not real-time speed measurements. Zero reported errors do not prove that the entire network is fault-free.

### Step 4 — Ethernet Cable Inspection

**Activities performed:**

- Reviewed educational material explaining Ethernet cable testing.
- Watched two complete videos covering cable testers and RJ45 connections.
- Visually inspected the available Ethernet cable without disconnecting it.
- Studied the differences between Cat5e and Cat6 Ethernet cables.

**Technical notes:**

An Ethernet cable tester can help identify continuity problems, incorrect wire mapping, open circuits, and short circuits. Advanced testers may identify additional cable faults.

| Feature | Cat5e | Cat6 |
|---|---|---|
| Typical maximum speed | 1 Gbps | 1 Gbps |
| 10 Gbps support | Not generally specified for standard Cat5e installations | Up to 55 meters under suitable conditions |
| Bandwidth | 100 MHz | 250 MHz |

**Practical limitation:** A dedicated Ethernet cable tester was not available. No physical cable test or wire-mapping verification was performed. The cable inspection was visual only, supported by theoretical learning.

## 5. Troubleshooting and Findings

| Finding | Interpretation |
|---|---|
| Wi-Fi status was Up | The wireless interface was operational. |
| Ethernet status was Disconnected | No active wired network link was detected. |
| VMware VMnet1 was present | A virtual Host-only interface was available. |
| VMware VMnet8 was present | A virtual NAT interface was available. |
| Wi-Fi had an active IP configuration | The interface had network configuration assigned. |
| Wi-Fi traffic counters showed sent and received data | The interface had handled network traffic. |
| No packet errors appeared in the inspected counters | Those counters reported no errors at inspection time. |

No adapter configuration changes or cable disconnections were required during this lab.

## 6. Verification

The following checks were completed:

- Identified network interfaces using `Get-NetAdapter`.
- Reviewed network configuration using `ipconfig /all`.
- Inspected traffic statistics using `Get-NetAdapterStatistics`.
- Identified physical and virtual network interfaces.
- Distinguished connected and disconnected adapters.
- Reviewed the purpose of Ethernet cable testers and common cable categories.

**Verification limitation:** These checks confirmed the displayed adapter and configuration information. They did not constitute a complete end-to-end connectivity test, internet speed test, or physical Ethernet cable certification.

## 7. Real-World IT Support Scenario

**Scenario: An employee reports that their computer cannot access the company network.**

An IT Support Technician can:

1. Run `Get-NetAdapter` to check whether the network adapter is operational and connected.
2. Run `ipconfig /all` to inspect the IP address, subnet mask, default gateway, DHCP, and DNS configuration.
3. Run `Get-NetAdapterStatistics` to review traffic counters and reported packet errors.
4. For a wired connection, inspect the Ethernet cable and connection points.
5. Use an appropriate cable tester when a physical cable fault is suspected.
6. Continue troubleshooting by checking gateway reachability and DNS resolution when appropriate.

This workflow helps narrow down whether the issue may involve the adapter, IP configuration, DNS, or physical connectivity.

## 8. Lessons Learned

- Identifying physical and virtual network adapters in Windows.
- Using PowerShell to inspect network interfaces.
- Reading detailed IP configuration information.
- Understanding IP addresses, MAC addresses, DHCP, DNS, and the Default Gateway.
- Distinguishing VMware Host-only and NAT networking.
- Reviewing network traffic counters and packet error statistics.
- Understanding Ethernet cable categories and cable testing tools.
- Applying basic network inspection commands to IT Support scenarios.

## 9. Commands Reference

```powershell
# Display network adapters and their status
Get-NetAdapter | Format-Table Name, InterfaceDescription, Status, LinkSpeed -AutoSize

# Display detailed IP configuration
ipconfig /all

# Display network adapter traffic statistics
Get-NetAdapterStatistics | Format-Table Name, ReceivedBytes, SentBytes, ReceivedPacketErrors, OutboundPacketErrors -AutoSize
```

---

**Lab Status:** Completed

**Lab Category:** Networking Fundamentals / Windows Network Administration

**Tools Used:** Windows PowerShell, VMware Workstation
