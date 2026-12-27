# Incident 03: SIEM stopped indexing alerts

- **Who:** Found while I was integrating Suricata.
- **What:** Suricata alerts reached the Wazuh manager but not the dashboard.
- **Where:** Wazuh server VM.
- **When:** December 27, 2026.
- **Why:** The 25 GB disk was 100% full, mostly from vulnerability feed downloads, and Filebeat writes to the indexer were failing.

## Investigation
1. Confirmed Suricata logged the alerts in `eve.json`.
2. Confirmed the Wazuh rule matched with `wazuh-logtest`, and the alerts reached `alerts.json`.
3. Found "bulk send failure" errors in the Filebeat log.
4. Found the full disk with `df` and `du`; `vd_updater` held 11 GB.

## Fix
Cleared `vd_updater`, turned off Vulnerability Detection and restarted the manager. Disk use fell to 57% and the alerts appeared.

## Lesson
Monitor the SIEM's own disk space. A full disk can silently stop alerts from showing.
