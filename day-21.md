# Day 21 — Top of the Stairs (Linux Privilege Escalation)

## Overview
Started from a low-privilege SSH foothold on a target Linux virtual machine and escalated to `root` by following a disciplined 
methodology—enumerating the system, identifying a trusted, privileged component running a vulnerable version, analyzing the root 
cause of the flaw, triggering it safely, and verifying elevated privileges.

## Learning Objectives
* Understand what privilege escalation is and why a low-privilege foothold is not equivalent to full system control.
* Recognize how trusted, privileged Linux components can become pathways to `root`.
* Enumerate a host methodically to discover and confirm a weakness before attempting exploitation.
* Escalate from an ordinary user to `root`, verify the new context, and understand the corresponding defensive controls.

## Tools & Methodology
* **Initial Foothold (SSH):** Connected to the target Linux VM via an unprivileged SSH account.
* **Enumerate -> Understand -> Exploit -> Verify:**
  1. **Enumerate:** Audited local host configuration, installed software versions, and privileged components to surface potential 
  escalation vectors.
  2. **Understand:** Identified a trusted, privileged Linux component running a vulnerable version and verified *why* the flaw 
  grants `root` privileges rather than blindly running scripts.
  3. **Exploit:** Triggered the confirmed weakness to obtain elevated access.
  4. **Verify:** Confirmed `root` privilege status and reviewed remediation steps.

## Key Takeaways & Methodology
* **Process Over Box-Specific Payloads:** While the exact vulnerability changes from system to system, the repeatable workflow—*enumerate, 
understand, exploit, verify*—remains constant.
* **Low-Privilege Footholds Are Starting Points:** Defenders and operators alike must treat ordinary user shells as potential stepping 
stones to full compromise whenever privileged services or binaries are left unpatched.
* **Defensive Prioritization:** Keep privileged OS components and trusted utilities patched promptly, apply the principle of least 
privilege, and monitor for unexpected privilege transitions or anomalous execution under `root`.
