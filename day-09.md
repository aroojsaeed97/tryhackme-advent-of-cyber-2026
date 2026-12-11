# Day 09 — Next Door Neighbour (Insecure Direct Object Reference / IDOR)

## Overview
Exploited an Insecure Direct Object Reference (IDOR) vulnerability in a web application using the AttackBox and target VM, 
modifying predictable `user_id` URL parameters after authenticating with a standard account to enumerate user profiles and 
access the Head of Security's private data without authorization checks.

## Learning Objectives
* Understand what an Insecure Direct Object Reference (IDOR) is and why broken access control allows it to occur.
* Identify manipulable object identifiers (such as sequential numeric IDs) inside a URL or request parameter.
* Access another user's private records by altering an object reference when server-side authorization is missing.
* Explain why hiding, encoding, or obfuscating an identifier does not remediate the underlying vulnerability.

## Tools & Attack Flow
* **Browser & URL Parameter Manipulation (AttackBox):** Authenticated with the provided standard user credentials and observed a 
numeric `user_id` parameter exposed directly in the web address.
* **Horizontal & Vertical Privilege Enumeration:** Incrementally modified the `user_id` value in the URL, confirming the 
application returned profile data for other accounts without verifying ownership, and stepped through IDs until reaching the 
Head of Security's profile to recover the target artifact.

## Key Takeaways & Methodology
* **Root Cause of IDOR:** IDOR occurs when an application uses user-supplied input (such as `user_id=101`) to retrieve database 
objects directly without checking on the server whether the currently authenticated session is authorized to view or modify that 
specific record.
* **Obfuscation Is Not Security:** Simply hiding the ID from the address bar (e.g., moving it to a hidden form field or POST body), 
Base64-encoding it, or switching to non-sequential GUIDs/UUIDs reduces predictability but does not fix broken access control if 
identifiers leak in logs, APIs, or shared links.
* **Proper Remediation:** Enforce server-side authorization checks on every object lookup—verifying that `session.user_id` owns 
the requested resource or holds an explicit administrative role—and map requests to the authenticated session context rather than 
trusting client-controlled IDs.
