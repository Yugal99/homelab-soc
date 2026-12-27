# Incident 02: TCP SYN port scan (simulated)

- **Who:** A Kali Linux VM I control.
- **What:** Nmap SYN scan (`nmap -sS`).
- **Where:** Ubuntu VM.
- **When:** December 27, 2026.
- **Why:** To test network-level detection of reconnaissance.

## Detection
My earlier scans produced only a generic "ICMPv4 unknown code" alert. I added a Suricata threshold rule (20 SYNs from one source in 10 seconds). The next scan raised "LOCAL Possible TCP SYN port scan" in Wazuh.

## Response
None automated. This is detection only.

## Evidence
Earlier reconnaissance scan (`nmap -sS -A`) showing the open SSH port:

![Nmap result](../screenshots/03-nmap-recon.png)

Custom rule alert in Wazuh:

![Port scan alert](../screenshots/04-suricata-port-scan-alert.png)
