# Home SOC Lab with Wazuh

A small home lab where I built a SIEM (Wazuh), connected a Windows 11 endpoint, simulated a few attacker behaviours from a Kali Linux machine and from the endpoint itself, and checked what the SIEM detected, what it missed, and how the alerts map to MITRE ATT&CK.

All activity stayed inside an isolated virtual network on my own machine. Nothing was run against real systems.

## What I did

- Deployed a Wazuh server (all-in-one OVA) and connected a Windows 11 agent.
- Simulated four behaviours: a port scan, repeated failed logons, account creation, and an administrator group change.
- Confirmed which ones raised alerts with the default Wazuh rules, and mapped them to MITRE ATT&CK.
- Investigated one detection gap (the port scan) and wrote it up instead of hiding it.
- Wrote two short incident reports.

## Lab architecture

```mermaid
flowchart LR
    subgraph Host["MacBook Pro (VirtualBox)"]
        subgraph NET["NAT Network 'solab' 10.0.2.0/24 (isolated)"]
            W["Wazuh server<br/>10.0.2.3<br/>manager + indexer + dashboard"]
            WIN["Windows 11 (win11-lab)<br/>10.0.2.5<br/>Wazuh agent"]
            K["Kali Linux<br/>10.0.2.15<br/>attacker"]
        end
        B["Browser on the Mac<br/>https://localhost:8443"]
    end
    WIN -- "agent logs" --> W
    K -- "nmap scan" --> WIN
    B -- "port forward 8443 to 443" --> W
```

| Component | Details |
|---|---|
| Host | MacBook Pro 2018, 16 GB RAM, VirtualBox |
| SIEM | Wazuh 4.14.11 (OVA, 4 GB RAM, 2 CPU) |
| Endpoint | Windows 11 Home, agent `win11-lab` |
| Attacker | Kali Linux |
| Network | VirtualBox NAT Network `solab`, 10.0.2.0/24, isolated from other devices |

## Results

| Simulation | ATT&CK technique | Detected? | Wazuh rule |
|---|---|---|---|
| nmap SYN scan, ports 1-1000 | T1046 Network Service Discovery | **No** (detection gap) | none fired |
| 10 failed logons for a non-existent account | T1110 Brute Force | Yes | 60204, level 10 |
| Local account created | T1136.001 (Wazuh tagged T1098) | Yes | 60109, level 8 |
| Account added to Administrators | T1098 / T1484 | Yes | 60154 (level 12), 60170 (level 5) |
| Account deleted (cleanup) | T1531 | Yes (benign cleanup also alerts) | tagged T1098 / T1531 |

Full mapping and caveats: [`detection-rules/mitre-attack-mapping.md`](detection-rules/mitre-attack-mapping.md)

Notes on honesty:
- The failed logons, account creation and group change were generated **on the Windows VM itself**, not over the network from Kali. A network-based brute force is future work.
- Wazuh tagged account creation as T1098 (Account Manipulation). T1136.001 (Create Account) describes it better, so I list both.
- T1484 (Domain Policy Modification) is a loose fit for a standalone PC. I kept it because it is what Wazuh reports.

## Incident reports

| Report | Summary |
|---|---|
| [IR-001](reports/IR-001-failed-logons-to-admin-account.md) | Failed logons, then a new account added to Administrators. Timeline, detection details, containment, recommendations. |
| [IR-002](reports/IR-002-port-scan-detection-gap.md) | Port scan that raised no alert. What I confirmed, what I could not, and how to close the gap. |

## Evidence

**Agent connected**

![Agent active](screenshots/02-agent-active.png)

**Brute force detected (rule 60204, T1110)**

![Rule 60204](screenshots/05-bruteforce-rule60204.png)

![MITRE info for the brute force alert](screenshots/07-bruteforce-mitre.png)

**Account creation and administrator group change**

![Account created, rule 60109](screenshots/08-account-created-60109.png)

![Administrators group changed, rule 60154](screenshots/09-admin-group-60154.png)

**Port scan not detected**

![nmap scans](screenshots/04-no-detection-nmap.png)

![Rule 4101 search, no results](screenshots/04b-rule4101-no-results.png)

**MITRE ATT&CK view in Wazuh**

![MITRE overview](screenshots/10-mitre-overview.png)

All screenshots are in [`screenshots/`](screenshots/).

## Key findings

1. Default Wazuh rules detected the Windows-side activity well: failed logons, new accounts and privilege changes all alerted, with MITRE tags.
2. The port scan was **not** detected. The Windows Firewall only logged drops for ports 135, 139 and 445, so a firewall-log rule has very little to work with. Detecting scans needs network-level visibility (Suricata or Zeek), which is the next project.
3. Cleanup actions (deleting my own test account) also alert, which is a reminder to tune rules and to document test activity.
4. A correlation rule linking failed logons (60204) to a later account creation or admin change would be the most valuable custom rule. I did not write it yet.

## Troubleshooting notes

Details are in [`docs/troubleshooting.md`](docs/troubleshooting.md). Highlights:
- The Windows agent service is named `Wazuh` (not `WazuhSvc`).
- After reinstalling the agent its ID changed from 001 to 002.
- A VM clock that is behind makes "last N minutes" searches miss events.
- Live snapshots of a running VM hung for me; snapshots are taken with the VM powered off.

## Repository layout

```
detection-rules/   ATT&CK mapping table
reports/           incident reports (IR-001, IR-002)
screenshots/       evidence images
docs/              troubleshooting notes
```

## Limitations and next steps

- Single endpoint, simulated activity only; this is a learning lab, not a production design.
- Firewall-log delivery to the manager was not fully verified, so IR-002 lists it as an open item.
- Next: network detection with Suricata/Zeek (see the next project), a correlation rule for 60204 followed by 60109/60154, and Sysmon network events on the endpoint.
