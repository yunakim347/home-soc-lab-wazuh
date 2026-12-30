# Troubleshooting Notes

1. **"Invalid settings detected" after importing the Wazuh OVA**: an empty IDE slot caused a storage validation error. Re-checking the Storage tab (without removing the real .vdi disk) fixed it.
2. **"No NAT network name is currently specified"**: choosing "NAT Network" requires creating and naming the network first.
3. **Dashboard unreachable from the host**: NAT Networks are not reachable from the host by default. Fixed with a port-forwarding rule (127.0.0.1:8443 -> Wazuh:443).
4. **Garbled login input in the VM**: the host's Korean input method was active. Switching to the English input source fixed it.

## Additional lessons (Dec 2026)

### The Windows agent service is named `Wazuh`
`NET START WazuhSvc` and `Get-Service WazuhSvc` fail because that service does not exist. The correct name is `Wazuh`. Use `NET START Wazuh`.

### Agent ID changed after reinstalling
When the agent folder disappeared the agent showed as Disconnected. I reinstalled it with the "Deploy new agent" command from the dashboard, and it registered as a new agent (ID 001 became 002). Alerts in the reports use ID 002.

### Windows Firewall logged only a few ports during a port scan
With firewall logging enabled, a SYN scan of ports 1-1000 produced drop entries only for ports 135, 139 and 445. A likely cause is that the other ports are dropped without a log entry (stealth mode), but I did not verify this. See `reports/IR-002-port-scan-detection-gap.md`.

### A behind VM clock hides recent events
The Windows VM clock was about 45 minutes behind my Mac, so "Last 15 minutes" searches in the dashboard inside the VM found nothing. I searched from the Mac browser instead (`https://localhost:8443`). Running `w32tm /resync` in the VM is the fix to try.

### Dashboard "Save" timed out for the manager configuration
Saving the manager `ossec.conf` from the dashboard returned a timeout error, although the value (`logall_json`) was already set. I confirmed the real value from the Wazuh VM terminal instead of retrying the save.
