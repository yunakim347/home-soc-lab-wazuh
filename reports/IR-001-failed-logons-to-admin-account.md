# IR-001 — Repeated Failed Logons Followed by Local Admin Account Creation

| | |
|---|---|
| **Type** | Simulated incident (home SOC lab) |
| **Date** | 2026-12-23 (Australia/Sydney, UTC+11) |
| **Affected host** | `win11-lab` (Windows 11 Home, Wazuh agent 002, 10.0.2.5) |
| **Detected by** | Wazuh 4.14.11, built-in rules 60204, 60109, 60154, 60170 |
| **ATT&CK** | T1110 Brute Force · T1098 Account Manipulation · T1484 (as tagged by Wazuh) |
| **Severity (if real)** | High — a new local administrator appeared right after repeated authentication failures |

## 1. Summary

Ten failed network logons against a non-existent account were followed, about nine minutes later, by the creation of a new local account that was immediately added to the Administrators group. Wazuh raised four alerts (levels 10, 8, 12 and 5) using only its default ruleset. The test account was removed afterwards and the removal was verified.

This was a controlled simulation run by the author inside an isolated lab. The failed logons were generated on the endpoint itself (source 127.0.0.1), so they stand in for — but are not identical to — a remote brute-force attempt.

## 2. Timeline

| Time | Event | Source |
|---|---|---|
| ~21:40 | 10 failed logons for user `labtest` (does not exist) via `net use \\127.0.0.1\IPC$` | Windows Security 4625 |
| 21:41:16 | Alert **60204** "Multiple Windows Logon Failures", level 10, T1110 | Wazuh |
| 21:50:55 | Local account `labbackdoor` created | Windows Security 4720 |
| 21:50:55 | Alert **60109** "User account enabled or created", level 8 | Wazuh |
| 21:50:55 | `labbackdoor` added to local Administrators | Windows Security 4732 |
| 21:50:55 | Alerts **60154** "Administrators Group Changed" (level 12) and **60170** "Users Group Changed" (level 5) | Wazuh |
| ~21:56 | Account `labbackdoor` deleted; alerts tagged T1098 / T1531 | Windows Security 4726 |
| 21:56 | `net user` confirms the account no longer exists | manual check |

Times are Wazuh manager timestamps.

## 3. Detection details

Failed-logon alert (rule 60204):

- `rule.frequency`: 8 — the rule fires once eight failures accumulate
- `rule.mitre`: T1110, tactic Credential Access, technique Brute Force
- `rule.groups`: windows, windows_security, authentication_failures

Underlying 4625 event data:

| Field | Value | Meaning |
|---|---|---|
| `targetUserName` | `labtest` | account attempted |
| `logonType` | 3 | network logon |
| `authenticationPackageName` | NTLM | authentication method |
| `status` / `subStatus` | `0xc000006d` / `0xc0000064` | logon failure / user name does not exist |
| `ipAddress` | 127.0.0.1 | source (local simulation) |

Privilege-change alerts: rule 60154 reached **level 12**, the highest of the sequence, which matches the risk of a new account gaining administrator rights.

## 4. Analysis

Individually, each event can be routine (a mistyped name, an admin creating a user). The signal is the **sequence on the same host within minutes**: authentication failures → new account → privilege grant. Wazuh scored each step separately; it did not correlate them into one incident.

## 5. Containment and remediation

1. Deleted the test account (`net user labbackdoor /delete`).
2. Verified with `net user` that only the expected accounts remain (Administrator, DefaultAccount, Guest, WDAGUtilityAccount, and the lab user).
3. In a real incident, additionally: review all logons by the new account, check for persistence created after 21:50, reset credentials of any account that was targeted, and review who held rights to create local users.

## 6. Observations and recommendations

- **Correlation gap.** A custom rule that raises severity when 60109 / 60154 occur within ~30 minutes of 60204 on the same agent would turn three separate alerts into one high-confidence incident. *(Not implemented here — listed as future work.)*
- **Tagging.** Account creation was tagged T1098; the closer technique is T1136.001. The T1484 tag on local group changes looks over-broad for a standalone workstation.
- **Benign actions alert too.** Deleting the test account raised T1098 / T1531 (Account Access Removal). Alerts need correlating with change records.
- **Hardening.** Enforce an account-lockout policy, restrict who can modify the local Administrators group, and alert on any group change outside maintenance windows.

## 7. Limitations

- Simulation by the author on a single endpoint; no real attacker behaviour, no lateral movement.
- Failed logons came from 127.0.0.1, not from a remote host such as the Kali VM.
- Only default Wazuh rules were evaluated; no tuning or false-positive testing.

## 8. Evidence

Screenshots are in [`../screenshots/`](../screenshots/): failed-logon alert (rule 60204), event details, MITRE fields, account-creation alert (60109), administrator-group alert (60154), MITRE ATT&CK overview. See also [`mitre-attack-mapping.md`](../detection-rules/mitre-attack-mapping.md).
