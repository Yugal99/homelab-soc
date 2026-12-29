# Home SOC Lab: Wazuh + Suricata

A small security monitoring lab where I attack my own machines, detect the activity and write it up.

## Architecture

```
 Kali Linux VM (attacker)
        |
        +--> Raspberry Pi 4   [Wazuh agent, Fail2ban] ----+
        |                                                 |
        +--> Ubuntu VM        [Wazuh agent, Suricata] ----+--> Wazuh server VM (dashboard)
        |
        +--> Metasploitable2        [intentionally vulnerable Linux target]
        |
        +--> Windows Server 2016    [intentionally vulnerable Windows target]
```

| Component | Role |
|---|---|
| Wazuh server (VM) | SIEM: collects logs, matches rules, shows alerts |
| Raspberry Pi 4 | Monitored host and SSH target |
| Ubuntu VM | Monitored host running Suricata (network IDS) |
| Kali Linux VM | Attack platform: Hydra, Nmap, Metasploit |
| Metasploitable2 | Deliberately vulnerable Linux target, isolated on a host-only network |
| Windows Server 2016 | Deliberately unpatched Windows target, isolated on a host-only network |

## Network build

[Segmented network with pfSense, VLANs, Suricata and Wazuh](network/README.md): a physical firewall and switch setup with isolation testing.

## Scenarios

### Detection (monitored hosts, via Wazuh/Suricata)

| Scenario | Detection | Report |
|---|---|---|
| SSH brute force | Wazuh authentication rules, mapped to MITRE ATT&CK; Fail2ban blocked the attacker | [Report](incidents/01-ssh-brute-force.md) |
| TCP SYN port scan | Custom Suricata rule, shown in Wazuh | [Report](incidents/02-port-scan.md) |
| SIEM outage (full disk) | Alerts missing from the dashboard | [Report](incidents/03-siem-disk-full.md) |

### Offensive (isolated, unmonitored targets)

| Scenario | Outcome | Report |
|---|---|---|
| Metasploitable2 — three techniques | Root access via vsftpd backdoor, exposed bindshell, and Samba `usermap_script` RCE | [Report](incidents/04-metasploitable2-exploitation.md) |
| Windows Server 2016 — MS17-010 (EternalBlue) | Confirmed vulnerability, kernel crash, then SYSTEM-level access via `ms17_010_psexec` | [Report](incidents/05-windows-eternalblue.md) |

## Custom detection

[`rules/local.rules`](rules/local.rules) alerts when one source sends 20 or more TCP SYN packets within 10 seconds.

![Port scan alert in Wazuh](screenshots/04-suricata-port-scan-alert.png)

## Limitations and next steps

- The port scan rule can fire on a busy legitimate client, and a slow scan can stay under the threshold.
- Suricata is started by hand with the custom rule; it should be made persistent across reboots.
- Vulnerability Detection is turned off because of the server's 25 GB disk. Next: resize the disk and re-enable it.
- The Metasploitable2 and Windows targets are offensive practice only — they are not Wazuh agents and are isolated on host-only networks with no route to the monitored hosts or the home LAN.
- Next: web application testing (DVWA) and packet-level analysis (Wireshark/Burp Suite) against the same lab, to round out network, host, and application-layer coverage.
