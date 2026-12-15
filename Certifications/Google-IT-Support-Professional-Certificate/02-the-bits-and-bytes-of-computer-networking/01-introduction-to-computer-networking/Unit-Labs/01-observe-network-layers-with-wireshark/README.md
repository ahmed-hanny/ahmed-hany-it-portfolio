> **Course placement:** Course 2 — Unit 01: Introduction to Computer Networking.  
> **Mapping note:** Kept as a unit-level lab because a specific lesson mapping has not been confirmed.

# Lab 01 — Observe Network Layers with Wireshark

> **Status:** Completed  
> **Date:** 2026-12-10  
> **Category:** Networking / IT Support  
> **Difficulty:** Beginner

## 1. Objective

Capture and inspect representative network traffic to understand how Ethernet, ARP, IP, ICMP, DNS, TCP, and UDP appear in packet analysis. Practice basic connectivity troubleshooting commands used in Help Desk and Desktop Support roles.

## 2. Environment

- **Host:** Windows desktop/laptop (host OS)
- **Virtual machines / devices:** No virtual machines were required; the physical host Wi-Fi interface was used.
- **Tools and software:** Wireshark 5.0.0, Npcap 1.89, Command Prompt, PowerShell
- **Capture interface:** Physical Wi-Fi adapter
- **Network details:** Local IP addresses, MAC addresses, DNS resolver details, device names, ephemeral ports, and intermediate router addresses are intentionally omitted from this public report.

## 3. Requirements and prerequisites

- Windows host with an active network connection.
- Wireshark and Npcap installed, with permission to capture on the active network interface.
- Basic familiarity with Command Prompt and PowerShell.
- A network connection where the user is authorized to capture and inspect traffic.

## 4. Procedure

### Step 1 — Identify the active network configuration

Command:

```cmd
ipconfig /all
```

Used the output to identify the active physical Wi-Fi interface and review IPv4 configuration, subnet mask, default gateway, DNS configuration, DHCP state, and physical address. Virtual VMware interfaces were not selected for the host-to-network capture.

### Step 2 — Verify connectivity to the default gateway (ICMP)

Command:

```cmd
ping -n 4 <default-gateway>
```

**Observed result:** 4 packets sent, 4 received, 0% packet loss. Round-trip times were approximately 2–51 ms, with a 26 ms average.

In Wireshark, the `icmp` filter showed four Echo Requests and four Echo Replies. Packet details exposed the Ethernet II, IPv4, and ICMP layers.

**Interpretation:** Ping uses ICMP Echo Request and Echo Reply messages. ICMP is associated with the Network Layer; it is not TCP or UDP and does not use TCP/UDP port numbers.

### Step 3 — Resolve a domain name and inspect DNS

Command:

```cmd
nslookup example.com
```

**Observed result:** The lookup succeeded and returned both IPv4 (A) and IPv6 (AAAA) records.

Wireshark display filter:

```wireshark
dns.qry.name == "example.com"
```

Four relevant packets were observed: an A query and response, followed by an AAAA query and response. The inspected DNS query was carried over UDP with destination port 53. Local resolver and endpoint addresses are omitted.

**Interpretation:** DNS is an Application Layer protocol used for name resolution. An A record returns an IPv4 address; an AAAA record returns an IPv6 address. DNS commonly uses UDP port 53 and can also use TCP port 53 in applicable cases. A resolver shown as `Unknown` by `nslookup` does not, by itself, mean the lookup failed.

### Step 4 — Trace the route to a public destination

Command:

```cmd
tracert -d 1.1.1.1
```

**Observed result:** The destination was reached after 11 hops. Some intermediate probes timed out, while later hops responded. Wireshark's ICMP view showed Time-to-live Exceeded responses from an early hop and a later hop. Intermediate router addresses and local network identifiers are intentionally redacted.

**Interpretation:** Traceroute varies the IP TTL to reveal successive routing hops. Routers decrement TTL as packets are forwarded. When TTL expires, a router typically discards the probe and sends an ICMP Time Exceeded response. A timeout means no response was received for that probe; it does not, by itself, prove that forwarding stopped.

### Step 5 — Test TCP connectivity to port 443

Command:

```powershell
Test-NetConnection 1.1.1.1 -Port 443
```

**Observed result:** `TcpTestSucceeded: True`; the test reached the target on TCP port 443. Local source address and ephemeral port are omitted.

The Wireshark capture showed the TCP three-way handshake:

1. **SYN** — the client initiated the connection.
2. **SYN, ACK** — the server acknowledged the request and indicated readiness.
3. **ACK** — the client acknowledged the server's response.

**Interpretation:** The TCP connection to port 443 was established. This test and handshake do not, by themselves, prove that a complete TLS negotiation or HTTPS application session succeeded.

### Step 6 — Inspect ARP

Wireshark display filter:

```wireshark
arp
```

The capture showed an ARP Request asking which device owned a local IPv4 address, followed by an ARP Reply mapping that address to a MAC address. The actual local IP and MAC values are redacted.

**Interpretation:** ARP resolves an IPv4 address to a MAC address on the local network. For a destination on the same local subnet, a host resolves the destination host's MAC address. For an off-subnet destination, it normally resolves the MAC address of its default gateway instead.

### Wireshark display filters used

```wireshark
arp
icmp
dns
dns.qry.name == "example.com"
tcp
tcp.flags.syn == 1
tcp.flags.syn == 1 && tcp.flags.ack == 0
tcp.port == 443
eth
```

## 5. Screenshots and evidence

No packet-capture screenshots are included in this public copy. Screenshots from the original capture may contain local IP addresses, MAC addresses, resolver information, device identifiers, or unrelated DNS queries. Only separately reviewed and redacted screenshots should be added to a public repository.

The underlying private lab notes record the observed ICMP, DNS, Traceroute, TCP handshake, and ARP evidence. The raw PCAPNG capture is not included and must remain private.

## 6. Problem encountered

No persistent network failure was encountered during the lab. The command examples use placeholders such as `<default-gateway>`, which must be replaced with the actual gateway address before execution. The DNS display filter was refined to isolate the exact `example.com` exchange from unrelated background DNS traffic.

## 7. Troubleshooting and solution

- Selected the active physical Wi-Fi interface rather than virtual VMware adapters to capture the host's network traffic.
- Used `dns.qry.name == "example.com"` to isolate the DNS exchange from unrelated application traffic.
- Narrowed the TCP capture to the target address and port, then inspected the handshake sequence rather than reviewing every captured packet.
- Interpreted Traceroute timeouts cautiously because some routers may not return ICMP responses even when later hops and the destination remain reachable.

## 8. Verification and results

- **Gateway connectivity:** 4/4 ICMP Echo Requests received replies; 0% packet loss.
- **DNS:** `nslookup example.com` succeeded; A and AAAA query/response pairs were observed.
- **Traceroute:** The public destination was reached after 11 hops; ICMP Time Exceeded responses were observed for selected probes.
- **TCP:** `TcpTestSucceeded: True` for the target on TCP port 443; SYN, SYN/ACK, and ACK were observed.
- **ARP:** An ARP Request and corresponding ARP Reply were observed, demonstrating local IPv4-to-MAC resolution.

Verification checklist:

- [x] Active network interface identified
- [x] Gateway connectivity tested
- [x] ICMP request/reply inspected
- [x] DNS query/response inspected
- [x] Traceroute output and ICMP responses reviewed
- [x] TCP port connectivity and three-way handshake verified
- [x] ARP request/reply inspected
- [x] Results reviewed
- [x] Public report checked for private network identifiers

## 9. Lessons learned

- Ethernet/MAC addressing is used for delivery over the current local link, while IP addresses identify the logical source and destination across networks.
- ARP resolves a local IPv4 address to a MAC address; DNS resolves a domain name to an IP address.
- ICMP supports diagnostics such as Ping and Traceroute and is not a Transport Layer protocol.
- DNS is an Application Layer protocol commonly carried by UDP or TCP on port 53.
- TCP uses a three-way handshake and provides reliable, ordered transport; UDP does not provide the same delivery and ordering guarantees by itself.
- A successful TCP connection to port 443 does not prove that TLS or the HTTPS application completed successfully.
- A Traceroute timeout does not necessarily mean that packet forwarding stopped.
- Wireshark helps validate what was transmitted and received instead of relying only on an application's error message.

## 10. References

- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/)
- [RFC 791 — Internet Protocol](https://datatracker.ietf.org/doc/html/rfc791)
- [RFC 9293 — Transmission Control Protocol (TCP)](https://datatracker.ietf.org/doc/rfc9293/)
- [Microsoft Learn — Test-NetConnection](https://learn.microsoft.com/powershell/module/nettcpip/test-netconnection)

## 11. Next steps

- Practice interpreting packet headers for additional local network scenarios.
- Continue with the next networking lesson on cables and devices.
- Add screenshots only after manually verifying that all local identifiers and unrelated DNS information have been redacted.

---

**Privacy note:** The raw `.pcapng` file is intentionally excluded from this public portfolio report. Packet captures may expose private network information and DNS queries. Do not upload the raw capture or unredacted screenshots.

**Accuracy note:** This document describes the steps actually performed and the observations recorded during this lab session. It does not claim that TLS/HTTPS application traffic was fully validated.
