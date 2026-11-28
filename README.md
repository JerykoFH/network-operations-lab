# Enterprise Network Operations, Monitoring & Security Lab

![Wireshark](https://img.shields.io/badge/Packet%20Analysis-Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![PRTG](https://img.shields.io/badge/NMS%20Monitoring-PRTG%20Network%20Monitor-00A0DF?style=flat-square)
![Cisco](https://img.shields.io/badge/Security%20%26%20Routing-Cisco%20Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Excel](https://img.shields.io/badge/Documentation-IPAM%20%26%20SOP%20Excel-217346?style=flat-square&logo=microsoft-excel&logoColor=white)

## Overview

This repository documents an end-to-end **Network Operations & L1 Troubleshooting Lab** designed to simulate daily operational responsibilities of a **Network Engineer**. It covers live packet-level troubleshooting, proactive NMS monitoring with threshold-based alerting, edge router security hardening via IP Access Control Lists (ACLs), and standardized network documentation (Device Inventory, IPAM, VLAN/Policy Matrix, and Incident Escalation SOP).

### Core Competencies Demonstrated
* **L1 Troubleshooting & Packet Analysis:** Live capture and inspection of `ICMP`, `DNS`, and path routing (`tracert`) to isolate connectivity, latency, and name-resolution issues.
* **Proactive Network Monitoring (NMS):** Availability (`Uptime %`), latency tracking, bandwidth utilization monitoring, and SLA threshold alerting (`Warning` / `Error`) using **PRTG Network Monitor**.
* **Edge Security & Traffic Filtering:** Implementation and verification of Standard and Extended IP ACLs on Cisco routers to enforce management plane security, service filtering, and anti-spoofing policies.
* **Technical Documentation:** Structured network asset inventory, IP Address Management (IPAM), policy tables, and L1-to-L2 incident escalation guidelines.

---

## Repository Structure

```text
network-operations-lab/
├── README.md
├── Network_Documentation.xlsx      # 4-sheet documentation (Device Inventory, IPAM, VLAN/ACL, Monitoring Report)
├── captures/
│   └── network_capture_lab.pcapng  # Raw Wireshark packet capture (ICMP, DNS, traceroute)
└── screenshots/
    ├── wireshark_icmp.png          # ICMP Echo Request/Reply & RTT analysis
    ├── wireshark_dns.png           # DNS A-record query/response time analysis
    ├── prtg_dashboard.png          # PRTG Network Infrastructure overview (7/7 sensors UP)
    ├── prtg_ping_uptime.png        # PRTG Ping uptime, 50/100ms alert limits & latency spike log
    ├── prtg_bandwidth.png          # PRTG Packet Sniffer live traffic utilization (Peak 61.2 Mbps)
    ├── topology.png                # Cisco Packet Tracer multi-router ACL topology
    └── acl_verification.png        # PDU verification confirming ACL enforcement
```

---

## 1. Packet-Level Troubleshooting & Path Analysis (Wireshark + CLI)

To establish a baseline of local gateway and WAN health from host `192.168.1.101` (`Ethernet 2`), live packet captures were performed alongside CLI diagnostics (`ping`, `nslookup`, and `tracert -d 8.8.8.8`).

### Key Findings

| Test Type | Target / Resolver | Measured Result | Technical Verification |
| :--- | :--- | :--- | :--- |
| **ICMP Ping** | `8.8.8.8` (Google DNS) | **17.64 ms** sample RTT (`0%` loss) | 10/10 Echo Replies received, `TTL: 111`, `Checksum: Good`, `0.0%` dropped frames |
| **DNS Resolution** | `192.168.1.1` (UDP/53) → `google.com` | **6.52 ms** response time | `No error`, 6 `A` records returned (`142.251.x.x`) |
| **Route Path (`tracert`)** | `192.168.1.101` → `8.8.8.8` | **14 hops**, `17 ms` final hop | `0` timeouts; Hops 1–3 local LAN (`≤1 ms`), Hop 4 ISP CGNAT (`2–3 ms`), Hops 5–10 ISP backbone, Hops 11–14 Google peering |

### Packet Capture Evidence

**ICMP Echo Reply & Response Time Inspection (`wireshark_icmp.png`)**
![Wireshark ICMP Analysis](screenshots/wireshark_icmp.png)

**DNS Query & Response Time Inspection (`wireshark_dns.png`)**
![Wireshark DNS Analysis](screenshots/wireshark_dns.png)

> Raw packet capture is available in [`captures/network_capture_lab.pcapng`](captures/network_capture_lab.pcapng).

---

## 2. Proactive Network Monitoring & Threshold Alerting (PRTG)

**PRTG Network Monitor** was deployed on a local Windows probe (`127.0.0.1`) to continuously monitor local gateway availability, dual WAN DNS targets, DNS service health, and real-time interface bandwidth utilization.

### Monitoring Summary

| Monitored Device | Target IP / Interface | Sensor Type | Availability | Measured Latency / Peak Traffic | Status & Alert Policy |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **TL-MR3420 (Gateway)** | `192.168.1.1` | Ping v2, DNS v2 | `100.00%` | `<1 ms` (Ping) / `6.52 ms` (DNS) | **OK** — Local LAN gateway healthy |
| **Google-DNS-WAN** | `8.8.8.8` | Ping, DNS v2 | `100.00%` | `16–17 ms` avg (`387 ms` transient spike) | **OK** — Limits set: `>50 ms` Warning, `>100 ms` Error |
| **Cloudflare-DNS-WAN** | `1.1.1.1` | Ping | `100.00%` | `7 ms` avg | **OK** — Secondary WAN baseline |
| **Internet HTTP** | External Web | HTTP | `100.00%` | `128 ms` | **OK** — Application-layer reachability |
| **Probe Host NIC** | `ASIX USB Gigabit (Ethernet 2)` | Packet Sniffer | `100.00%` | **61.2 Mbit/s** (`61,200 Kbps`) peak | **OK** — Load-tested via live throughput test |

### Incident Observation (Transient Latency Spike)
During continuous monitoring on `Google-DNS-WAN (8.8.8.8)`, PRTG captured a transient latency spike reaching **`387 ms`** (crossing the `100 ms` Upper Error threshold) with **`0%` packet loss**, followed by automatic recovery to the **`16–17 ms`** baseline. Under the L1 SOP, sustained breaches (`>3` consecutive polling intervals) trigger immediate traceroute isolation and escalation to L2/ISP.

### Monitoring Dashboard & Graphs

**PRTG Network Infrastructure Group — 7/7 Sensors Operational (`prtg_dashboard.png`)**
![PRTG Dashboard](screenshots/prtg_dashboard.png)

**WAN Ping Uptime, 50/100ms Alert Limits & Latency Spike Capture (`prtg_ping_uptime.png`)**
![PRTG Ping Uptime](screenshots/prtg_ping_uptime.png)

**Interface Bandwidth Utilization — 61.2 Mbit/s Peak Load (`prtg_bandwidth.png`)**
![PRTG Bandwidth](screenshots/prtg_bandwidth.png)

---

## 3. Edge Security & IP ACL Mitigation (Cisco Packet Tracer)

A multi-router enterprise edge topology (`R1`, `R2`, `R3`, `S1`, `S3`, `PC-A` server, and `PC-C` management station) was hardened using Standard and Extended IP ACLs to restrict administrative access, filter public-facing server protocols, and mitigate IP spoofing attacks.

### Topology Diagram (`topology.png`)
![Cisco Topology](screenshots/topology.png)

### Implemented ACL Security Matrix

| ACL ID | Router & Interface | Direction | Policy Objective |
| :---: | :--- | :---: | :--- |
| **ACL 10** | `R1`, `R2`, `R3` (`line vty`) | Inbound | Restrict remote SSH management exclusively to Management Station `PC-C` (`192.168.3.3`). |
| **ACL 120** | `R1` (`S0/0/0`) | Inbound | Permit external `DNS`, `SMTP`, and `FTP` to `PC-A` (`192.168.1.3`); deny external `HTTPS`; permit `SSH` from `PC-C` to `R1`; allow only `ICMP echo-reply` and `unreachable`. |
| **ACL 110** | `R3` (`G0/1`) | Inbound | Anti-spoofing egress filter permitting only outbound packets sourced from internal LAN `192.168.3.0/24`. |
| **ACL 100** | `R3` (`S0/0/1`) | Inbound | Block inbound bogon/spoofed sources (RFC 1918 private space, `127.0.0.0/8`, multicast) while permitting return `SSH` sessions from `10.0.0.0/8` to `PC-C`. |

### ACL Verification (`acl_verification.png`)
Post-configuration PDU testing confirmed that `PC-A` (`192.168.1.3`) reaches `R1` and `R2` (`Successful`), while ICMP traffic crossing `R3`'s `S0/0/1` interface toward `R3` and `PC-C` is blocked (`Failed`) by **ACL 100** due to RFC 1918 source filtering.

![ACL Verification](screenshots/acl_verification.png)

---

## 4. Network Documentation & L1 Escalation SOP

All asset details, subnet allocations, ACL rules, and monitoring baselines are consolidated in [`Network_Documentation.xlsx`](Network_Documentation.xlsx), structured into four operational worksheets:
1. **`Device_Inventory`:** Hostname, role, hardware/OS model, management IP, and operational status for all 9 lab devices.
2. **`IPAM`:** Subnet CIDR, network ID, default gateway, usable host range, and total capacity across 7 LAN/WAN subnets.
3. **`VLAN_Table`:** L2/L3 segmentation mapped directly to active ACL enforcement policies and verification results.
4. **`Monitoring_Report`:** Live PRTG & Wireshark metrics with automated health formulas (`Healthy / Warning / Escalate`), latency chart, and L1 Escalation Matrix.

### L1 Incident Escalation Matrix

| Severity | Trigger Condition | L1 First-Response Action | Escalation Path |
| :--- | :--- | :--- | :--- |
| **Warning** | WAN Latency `>50 ms` or Bandwidth `>75%` | Verify active traffic (`Packet Sniffer` / `Top Talkers`) & run `ping` check | Monitor for 10 mins; log incident |
| **Critical** | WAN Latency `>100 ms` (sustained) or Packet Loss `>2%` | Run `tracert -d` & capture `.pcapng` in Wireshark to isolate LAN vs. ISP hop | Escalate to L2 Network Engineer / ISP with `.pcapng` evidence |
| **Emergency** | Gateway/Core Device `Down` (`0%` availability) | Verify physical link, local gateway (`192.168.1.1`), and DHCP/DNS service | Immediate escalation to Senior Network Engineer |