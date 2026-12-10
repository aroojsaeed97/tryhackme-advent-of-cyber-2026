# Day 01 — Who's Home? (Windows Account Auditing)

## Overview
Audited local Windows user accounts, group memberships, and authentication logs to identify unauthorized persistence 
and disable a rogue account.

## Learning Objectives
* Understand how operating systems track user identities and enforce access control.
* Differentiate between standard users, administrators, built-in system accounts, and security groups.
* Inspect local account configurations and security event logs to trace account creation and logon activity.
* Identify and remediate unauthorized or suspicious local user accounts.

## Tools & Windows Utilities Used
* **Local Users and Groups:** Reviewed active/disabled accounts and inspected local `Administrators` group membership.
* **Event Viewer:** Filtered **Windows Logs > Security** for account management and authentication events.

## Key Takeaways & Methodology
* **Account Enumeration:** Baseline checks start by auditing privileged groups (`Administrators`, `Remote Desktop Users`) for unexpected additions 
and verifying whether built-in accounts (like `Guest`) remain disabled.
* **Log Correlation:** Account lifecycle events in the Windows Security log reveal when and by whom an account was provisioned or modified:
  * **Event ID `4720`:** A user account was created.
  * **Event ID `4732`:** A member was added to a security-enabled local group.
  * **Event ID `4624` / `4625`:** Successful and failed logon attempts.
* **Containment:** Rather than immediately deleting a suspicious account—which can destroy Unique alphanumeric value Windows uses internally to track an account 
and its permissions. Review history  for forensic investigation—disable the account immediately, revokes access while preserving audit trails.
