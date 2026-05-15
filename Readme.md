# Hardened Dual-Homed Network Perimeter 🛡️

## Overview
This project details the design, implementation, and validation of a secure network boundary using **OPNsense**. The architecture employs a dual-homed firewall setup to strictly isolate internal network segments from external untrusted traffic (WAN), enforcing strict ingress and egress filtering.

## Architecture Highlights
* **Dual-Homed Configuration:** Physical/Logical separation of WAN and LAN interfaces to prevent routing loops and unauthorized traversal.
* **Default-Deny Posture:** Implemented implicit deny rules for all inbound WAN traffic.
* **Granular Access Control:** Custom firewall rulesets tailored to allow only necessary operational traffic while logging dropped packets.

### Interface Configuration
![OPNsense Terminal Configuration](images/terminal_boot.jpg)

### Live Firewall Traffic Logs
![OPNsense Live Logs](images/firewall_logs.jpg)

## Security Validation
To verify the integrity of the perimeter, extensive external scanning was conducted.
* **Tool Used:** `Nmap` / `Zenmap`
* **Methodology:** SYN Stealth scans with aggressive timing (`-T4 -Pn`) against the external interface to bypass host discovery.
* **Results:** Validation confirmed that all non-essential ports are effectively dropping unauthorized probes without leaking internal state information.

### Nmap Scan Results
![Zenmap Scan Results](images/zenmap_scan.jpg)

## Key Skills Demonstrated
Network Engineering, Firewall Configuration (OPNsense), Subnetting, Penetration Testing (Reconnaissance Phase), and Traffic Analysis