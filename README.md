# Home SOC Lab: Wazuh + Suricata

A small security monitoring lab where I attack my own machines, detect the activity and write it up.

## Architecture

```
 Kali Linux VM (attacker)
        |
        +--> Raspberry Pi 4   [Wazuh agent, Fail2ban] ----+
        |                                                 |
        +--> Ubuntu VM        [Wazuh agent, Suricata] ----+--> Wazuh server VM (dashboard)
```

| Component | Role |
|---|---|
| Wazuh server (VM) | SIEM: collects logs, matches rules, shows alerts |
| Raspberry Pi 4 | Monitored host and SSH target |
| Ubuntu VM | Monitored host running Suricata (network IDS) |
| Kali Linux VM | Attack simulation with Hydra and Nmap |

## Scenarios

| Scenario | Detection | Report |
|---|---|---|
| SSH brute force | Wazuh authentication rules, mapped to MITRE ATT&CK; Fail2ban blocked the attacker | [Report](incidents/01-ssh-brute-force.md) |
| TCP SYN port scan | Custom Suricata rule, shown in Wazuh | [Report](incidents/02-port-scan.md) |
| SIEM outage (full disk) | Alerts missing from the dashboard | [Report](incidents/03-siem-disk-full.md) |

## Custom detection

[`rules/local.rules`](rules/local.rules) alerts when one source sends 20 or more TCP SYN packets within 10 seconds.

![Port scan alert in Wazuh](screenshots/04-suricata-port-scan-alert.png)

## Limitations and next steps

- The port scan rule can fire on a busy legitimate client, and a slow scan can stay under the threshold.
- Suricata is started by hand with the custom rule; it should be made persistent across reboots.
- Vulnerability Detection is turned off because of the server's 25 GB disk. Next: resize the disk and re-enable it.
