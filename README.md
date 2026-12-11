# Home SOC Lab: Wazuh SIEM

A hands-on blue-team home lab. I simulate attacks from Kali Linux against a Windows 11 endpoint, detect them with Wazuh, write custom detection rules, and document each incident with MITRE ATT&CK mapping.

## Goals
- Build a working SIEM pipeline (agent -> manager -> dashboard)
- Simulate common attacks and verify what Wazuh detects and what it misses
- Write custom detection rules for the gaps
- Document incidents the way a SOC analyst would

## Lab Architecture
| Machine | Role | Notes |
|---|---|---|
| Wazuh v4.14.11 (OVA) | SIEM server and dashboard | 4 GB RAM, 2 vCPU |
| Windows 11 | Monitored endpoint (Wazuh agent) | 4 GB RAM |
| Kali Linux | Attacker | 2 GB RAM |

All VMs run in VirtualBox on an isolated NAT Network (`solab`, 10.0.2.0/24). The dashboard is reached from the host through a port-forwarding rule (localhost:8443 -> Wazuh:443). All attacks are run only against my own VMs.

> Architecture diagram: `docs/architecture.png` (coming soon)

## Progress
- [x] Wazuh server deployed and dashboard reachable
- [x] Isolated lab network and Kali connectivity verified
- [ ] Windows 11 endpoint with Wazuh agent
- [ ] Attack simulation: port scan (T1046), brute force (T1110), suspicious PowerShell (T1059.001)
- [ ] Custom detection rules
- [ ] MITRE ATT&CK mapping table
- [ ] Incident reports

## Repository Structure
- `docs/`: setup notes and diagrams
- `detection-rules/`: custom Wazuh rules
- `reports/`: incident reports
- `screenshots/`: dashboard evidence

## Troubleshooting Notes
Problems I ran into while building the lab are documented in `docs/troubleshooting.md`.

## Tools
Wazuh, VirtualBox, Kali Linux, Windows 11, Wireshark, Python
