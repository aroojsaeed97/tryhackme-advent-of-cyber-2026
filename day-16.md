# Day 16 — Footprints in the Snow (SSH Brute-Force & Linux Auth Log Analysis)

## Overview
Investigated an SSH password brute-force attack against a compromised Linux server using the AttackBox and lab VM. 
Analyzed how automated credential-guessing tools like `hydra` operate and parsed Linux authentication logs 
(`/var/log/auth.log.1`) with `grep` to trace the attacker's IP, targeted accounts, and exact timestamps of compromise.

## Learning Objectives
* Understand what SSH (Secure Shell) is and how password-based vs. key-based remote authentication works.
* Learn how attackers automate password brute-force attacks against exposed SSH services.
* Recognize brute-force patterns and successful compromises inside Linux authentication logs.
* Understand how to harden SSH servers against automated password attacks.

## Tools & Investigation Workflow
* **SSH & User Context Verification:** Connected to the target Linux host via SSH (`ssh analyst@MACHINE_IP`) and ran `id` to confirm 
user identity and group permissions (including membership in the `adm` group for log access).
* **Hydra (Attack Context):** Reviewed how attackers automate SSH login guessing against a target IP, username, and password wordlist 
(`hydra -l <username> -P passwords.txt ssh://<server_ip>`).
* **Authentication Log Triage (`grep` on `/var/log/auth.log.1`):** Filtered log entries for key indicators—`Failed password`, 
`invalid user`, and `Accepted password`—to isolate the single source IP generating repeated attempts, enumerate the targeted accounts, 
and pinpoint the exact UTC timestamp when the attacker gained access.

## Key Takeaways & Methodology
* **Spotting Brute-Force Behavior:** A few mistyped logins are normal user noise; hundreds of `Failed password` or `invalid user` 
entries originating from a single IP address in a short window—especially followed by an `Accepted password` entry—is a clear 
brute-force signature.
* **Why SSH Compromises Are Critical:** Unlike a single-app flaw, a successful SSH login grants an interactive remote shell, allowing attackers to inspect files, install tools, and pivot deeper into the network.
* **Hardening SSH Against Password Attacks:**
  * **Disable Password Authentication:** Use cryptographic SSH key pairs instead of memorized passwords.
  * **Enforce Least Privilege & Rate Limiting:** Restrict direct root login, limit SSH access to authorized users/IPs, and deploy intrusion prevention tools (such as `fail2ban`) to block repeated failed attempts automatically.
