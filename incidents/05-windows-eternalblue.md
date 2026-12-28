# Incident 05: Windows Server 2016 — MS17-010 (EternalBlue)

- **Who:** A Kali Linux VM I control, acting as the attacker (192.168.56.102).
- **What:** Exploitation of the MS17-010 SMB vulnerability (EternalBlue), the flaw behind the 2017 WannaCry outbreak, against an intentionally unpatched Windows Server 2016 target.
- **Where:** A fresh Windows Server 2016 Standard (Desktop Experience) install, built from Microsoft's free evaluation ISO, isolated with Kali on a VirtualBox host-only network (192.168.56.103).
- **When:** December 27, 2026.
- **Why:** To go beyond Linux targets and show understanding of a real, high-impact Windows kernel vulnerability, including the practical friction of getting a vulnerable Windows box into a testable state.

## Setup notes

A default Windows Server 2016 install blocks almost everything via Windows Firewall out of the box — an initial `nmap` scan showed only port 5985 (WinRM) open. Disabling Windows Firewall (`netsh advfirewall set allprofiles state off`, standard practice for an intentionally-vulnerable lab target) exposed SMB (port 445) as expected.

Metasploit's `auxiliary/scanner/smb/smb_ms17_010` check module initially reported "not vulnerable" — but this was a false negative caused by modern Windows blocking anonymous/null-session logins to the IPC$ share, which the scanner needs by default. Re-running the check with valid local Administrator credentials (`SMBUser` / `SMBPass`) confirmed the true result: **"Host is likely VULNERABLE to MS17-010! — Windows Server 2016 Standard Evaluation 14393 x64."**

## Exploitation

Running `exploit/windows/smb/ms17_010_eternalblue` against the confirmed-vulnerable target:

- First attempt crashed the target to a **blue screen** (`PAGE_FAULT_IN_NONPAGED_AREA`, failure in `srv.sys`, the SMB driver) — a textbook sign the exploit successfully corrupted kernel memory, even though it didn't land a clean session that time. This is a common, well-documented outcome of EternalBlue against newer OS builds, since the public module's memory-grooming parameters were tuned for Windows 7/Server 2008 R2.
- After the target rebooted, exploitation was retried using `exploit/windows/smb/ms17_010_psexec` instead — the same underlying MS17-010 vulnerability class (EternalRomance/EternalSynergy/EternalChampion), but using valid credentials to execute code directly rather than relying on exact pool-grooming timing. This produced a full session confirmed running as `NT AUTHORITY\SYSTEM` — the highest privilege level on Windows.

## Result

Confirmed vulnerability, a genuine kernel-level crash from the first exploitation attempt, and full SYSTEM-level remote code execution on retry — a complete chain from unauthenticated network access to the highest level of privilege on the box.

## Evidence

![SMB reachable once Windows Firewall is disabled](../screenshots/09-windows-nmap-smb-open.png)
![MS17-010 confirmed vulnerable, exploit sending final payload](../screenshots/10-ms17-010-vulnerable-confirmed.png)
![Target blue-screens mid-exploit — kernel memory corruption confirmed](../screenshots/11-eternalblue-bsod-crash.png)
