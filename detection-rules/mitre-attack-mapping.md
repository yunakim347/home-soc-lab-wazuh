# MITRE ATT&CK Mapping

Mapping of the attack simulations run in this lab to the techniques that **Wazuh actually tagged** (taken from the Wazuh MITRE ATT&CK module and the alert documents, not assumed).

- Lab: Wazuh 4.14.11 (server) · Windows 11 Home endpoint `win11-lab` (agent 002) · Kali Linux attacker, on an isolated VirtualBox NAT network (`solab`, 10.0.2.0/24)
- Time zone: Australia/Sydney (UTC+11)

## Summary table

| # | Simulated activity | Windows evidence | Wazuh rule(s) | Level | ATT&CK technique(s) as tagged by Wazuh | Detected out of the box? |
|---|---|---|---|---|---|---|
| 1 | TCP SYN port scan from Kali (`nmap -sS -p 1-1000`) | Windows Firewall log: DROP entries for TCP 135 / 139 / 445 only | none fired (rule 4101 "Firewall drop event" matches the log line in Ruleset Test, but produced 0 alerts) | – | *(expected: T1046 Network Service Discovery — not tagged)* | **No (detection gap)** |
| 2 | 10 failed network logons for a non-existent account | Security event 4625, logon type 3, NTLM | **60204** Multiple Windows Logon Failures (fires after 8 failures) | 10 | **T1110** Brute Force (Credential Access) | **Yes** |
| 3 | New local account created | Security event 4720 | **60109** User account enabled or created | 8 | **T1098** Account Manipulation (Persistence) | **Yes** |
| 4 | New account added to local Administrators | Security event 4732 | **60154** Administrators Group Changed · 60170 Users Group Changed | 12 · 5 | **T1098** Account Manipulation (Persistence); **T1484** Domain Policy Modification (Defense Evasion, Privilege Escalation) | **Yes** |
| 5 | Account deleted (clean-up) | Security event 4726 | alert fired (rule ID not recorded) | – | **T1098**; **T1531** Account Access Removal (Impact) | **Yes** (benign admin action also alerts) |

## Tactic coverage observed (MITRE module, agent `win11-lab`, last 24 h)

Credential Access · Persistence · Defense Evasion · Privilege Escalation · Impact

No Discovery-tactic alert was produced (see row 1).

## Notes and caveats

- **Behaviour vs. tag.** Row 3 is, behaviourally, *T1136.001 Create Account: Local Account*, but Wazuh tags the creation event as **T1098**. I report the tag Wazuh produced and note the closer technique here.
- **T1484 is a loose fit.** *Domain Policy Modification* is tagged on local group-change events. For a standalone workstation this over-states the activity; worth reviewing before using these tags for reporting or tuning.
- **T1531 on clean-up.** Deleting my own test account raised an *Account Access Removal (Impact)* tag. In a real SOC this is a reminder to correlate with change records so legitimate admin actions are not escalated.
- **Source address.** The failed logons in row 2 originate from 127.0.0.1 (a local simulation on the endpoint), not from Kali over the network.
- Related write-ups: [`IR-001`](../reports/IR-001-failed-logons-to-admin-account.md) · [`IR-002`](../reports/IR-002-port-scan-detection-gap.md)
