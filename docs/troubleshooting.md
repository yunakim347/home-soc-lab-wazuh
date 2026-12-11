# Troubleshooting Notes

1. **"Invalid settings detected" after importing the Wazuh OVA**: an empty IDE slot caused a storage validation error. Re-checking the Storage tab (without removing the real .vdi disk) fixed it.
2. **"No NAT network name is currently specified"**: choosing "NAT Network" requires creating and naming the network first.
3. **Dashboard unreachable from the host**: NAT Networks are not reachable from the host by default. Fixed with a port-forwarding rule (127.0.0.1:8443 -> Wazuh:443).
4. **Garbled login input in the VM**: the host's Korean input method was active. Switching to the English input source fixed it.
