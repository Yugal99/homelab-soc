# Segmented Network: pfSense, VLANs, Suricata and Wazuh

A physical lab behind my home router: a pfSense firewall on a 4-port mini PC, a managed switch with three VLANs, Suricata for detection and Wazuh for log collection.

![The lab: ThinkPad T480 showing Wazuh, next to the eero router, the pfSense mini PC and the TP-Link switch](screenshots/00-lab-setup.jpg)

```mermaid
flowchart TD
  A[eero home router<br>192.168.4.0/22] --> B[pfSense CE 2.9.2<br>Suricata, alert only]
  B -->|802.1Q trunk, switch port 1| C[TP-Link TL-SG108E]
  C --> D[TRUSTED, VLAN 10<br>10.10.10.0/24]
  C --> E[SERVERS, VLAN 20<br>10.10.20.0/24<br>ThinkPad T480 with Wazuh]
  C --> F[UNTRUSTED, VLAN 30<br>10.10.30.0/24]
```

## VLANs

| VLAN | Name | Switch ports | Access |
|---|---|---|---|
| 10 | TRUSTED | 2-3 | Any |
| 20 | SERVERS | 4-5 | DNS to the firewall and internet; private ranges blocked |
| 30 | UNTRUSTED | 6-7 | DNS to the firewall and internet; private ranges blocked |

Port 1 is the tagged trunk to pfSense. Port 8 stays untagged on VLAN 1.

![Switch VLAN table](screenshots/01-switch-vlans.png)
![Switch PVID settings](screenshots/02-switch-pvid.png)

## Firewall rules

Rules are read top down: allow DNS to the interface address, block the `RFC1918` alias (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16), then pass the rest.

![SERVERS rules](screenshots/03-rules-servers.png)
![UNTRUSTED rules](screenshots/04-rules-untrusted.png)

## Isolation test

A laptop on an UNTRUSTED port, with Wi-Fi off:

- received 10.10.30.100 by DHCP
- reached the internet
- could not reach the home router at 192.168.4.1

With Wi-Fi on, the ping succeeded because the traffic went around the firewall.

## Detection and logging

Suricata runs on the SERVERS and UNTRUSTED interfaces with the ETOpen rules, blocking disabled. An `nmap -A` scan raised ICMP decode alerts, which are low-value noise. An earlier `-sS` scan raised none.

![Suricata alerts](screenshots/05-suricata-alerts.png)

Logs reach Wazuh like this:

pfSense syslog (UDP 514) → [rsyslog](config/99-pfsense.conf) → log file → [Wazuh agent](config/ossec-localfile.xml) → Wazuh manager and dashboard

![pfSense remote logging](screenshots/06-pfsense-remote-logging.png)

The pfSense logs arriving in Wazuh. This free-text search for `suricata` also matches pfSense web interface logs, so the count is not an alert count.

![pfSense logs in Wazuh Discover](screenshots/07-wazuh-discover.png)

Suricata alerts reach Wazuh too. Searching `process.name: suricata` returns them, for example this one from the T480 to pfSense:

```
[1:2200025:2] SURICATA ICMPv4 unknown code [Classification: Generic Protocol Command Decode] [Priority: 3] {ICMP} 10.10.20.10 -> 10.10.20.1
```

## Problems I solved

| Problem | Cause | Fix |
|---|---|---|
| No DHCP on VLAN 10 | pfSense cable was in switch port 2, not the trunk port | Moved it to port 1 |
| Block rule had no effect | A pass-any rule sat above it | Reordered the rules |
| No syslog input on the Wazuh manager | [Wazuh 5 removed it](https://github.com/wazuh/wazuh/blob/main/docs/guide/migration/syslog-input-4x-to-5x.md) | rsyslog plus a local agent |
| pfSense logs missing from the dashboard | Unclassified events are dropped by default | Turned on "Index unclassified events" |

## Next steps

- Tune noisy Suricata alerts
- Add Suricata on TRUSTED
- Vulnerability scanning with OpenVAS
