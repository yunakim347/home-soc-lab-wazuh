# IR-002 — Port Scan Not Detected: Detection-Gap Analysis

| | |
|---|---|
| **Type** | Detection-gap analysis (home SOC lab) |
| **Date** | 2026-12-23 (Australia/Sydney, UTC+11) |
| **Source → target** | Kali Linux 10.0.2.15 → `win11-lab` 10.0.2.5 |
| **Technique tested** | T1046 Network Service Discovery |
| **Result** | **No Wazuh alert produced.** Root cause only partly established. |

## 1. Summary

A TCP SYN scan of ports 1–1000 against the Windows endpoint produced **no alert** with a default Wazuh configuration. I then enabled Windows Firewall logging and made the Wazuh agent read the firewall log. Windows recorded the scan, and Wazuh has a built-in decoder and rule that match the log format — but no alert appeared in the dashboard, and I could not prove whether the events reached the manager. This report documents what was tested, what was ruled out, and what remains open.

## 2. Test

```
nmap -sS -p 1-1000 10.0.2.5        # from Kali, run at 20:36 and again at 21:06
```

Nmap reported the host up and all 1000 ports **filtered (no response)** — the Windows firewall dropped the probes (26.17 s and 23.98 s).

## 3. What was observed

| Check | Result |
|---|---|
| Alerts in Wazuh around the scan (default config) | None |
| Windows Firewall logging (`LogBlocked`) enabled on Domain / Private / Public | Yes |
| `pfirewall.log` contents after the scan | 6 `DROP TCP 10.0.2.15 → 10.0.2.5` entries per scan, **only for ports 135, 139, 445**, flag `S` (SYN) |
| Agent log | `Analyzing file: ...\pfirewall.log` at 20:30:13; no firewall-related error lines |
| Wazuh Ruleset Test with a sample log line | Decoded by built-in `windows-firewall`; **rule 4101 "Firewall drop event", level 5, "Alert to be generated"** |
| Dashboard search `rule.id:4101`, last 24 h, agent `win11-lab` | **0 results** (checked from the host browser with a correct clock) |
| Manager `logall_json` set to yes, manager restarted | `archives.json` not created — could not confirm receipt of raw events |

## 4. Analysis

1. **The attack was visible on the endpoint, but only partly.** Only the three service ports (135 / 139 / 445) appear in the firewall log, although 1000 ports were probed. My working explanation is Windows "stealth mode": packets to ports with no listening service are discarded silently and not logged. I did not verify this directly.
2. **The detection content exists.** A built-in decoder and rule (4101) match the logged format, so a custom decoder was not needed (the one I added is unused; the built-in decoder takes precedence).
3. **The break is between the agent and the alert.** Firewall logging, file collection by the agent and rule matching were each confirmed. The remaining step — the manager receiving those lines — could not be confirmed, because raw-event archiving did not start after the configuration change and restart.
4. **Distraction worth recording.** At one point the endpoint's clock was ~45 minutes behind, which made relative-time dashboard searches from inside the VM miss events. The empty result was reproduced from the host browser with a correct clock, so the clock was not the cause.

## 5. Conclusion

Even in the best case (every logged line becomes a level-5 alert), firewall-log-based detection sees **at most the service ports** and would miss the bulk of a scan. Port scanning is therefore **not reliably detectable from Windows host logs alone** in this setup. Credential-based activity, by contrast, was detected immediately (see [IR-001](IR-001-failed-logons-to-admin-account.md)).

## 6. Open items and next steps

- Confirm whether the manager receives the firewall lines (archiving, or `wazuh-logtest` against live events) and fix delivery.
- If delivery works, add a frequency rule — e.g. several 4101 events from the same source IP within seconds → "possible port scan", tagged T1046.
- **Close the coverage gap at the network layer** with a network IDS (Suricata / Zeek) that sees every probe regardless of host firewall behaviour — this is the plan for the next lab project.
- Consider Sysmon network events (Event ID 3) for host-side visibility of connections.

## 7. Limitations

Single endpoint, one scan tool, default firewall profile. The stealth-mode explanation is a hypothesis, and delivery to the manager was not proven either way.

## 8. Evidence

See [`../screenshots/`](../screenshots/): Kali nmap output, no alerts at scan time, `pfirewall.log` tail, Ruleset Test showing rule 4101.
