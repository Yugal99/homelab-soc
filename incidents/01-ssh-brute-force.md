# Incident 01: SSH brute force (simulated)

- **Who:** A Kali Linux VM I control, acting as the attacker.
- **What:** Repeated SSH password guessing: manual failed logins, then Hydra with the rockyou wordlist.
- **Where:** SSH service on the Raspberry Pi 4.
- **When:** December 2026.
- **Why:** To test whether the SIEM detects credential attacks and whether the host can block them.

## Detection
Wazuh raised authentication failure alerts tagged with MITRE ATT&CK techniques including Password Guessing and Brute Force.

## Response
I installed Fail2ban on the Pi and repeated the attack. The attacking IP was banned: Hydra could no longer connect (connection refused).

## Evidence
Wazuh dashboard, last 24 hours across the lab:

![Brute force alerts](../screenshots/01-brute-force-alerts.png)

Hydra blocked after the ban:

![Hydra connection refused](../screenshots/02-hydra-blocked.png)
