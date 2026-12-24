# TryHackMe — Advent of Cyber 2026 🎄🔐

A structured, methodology-first documentation of my 24-day journey through **TryHackMe's Advent of Cyber 2026**. Rather than simply 
listing flags, each write-up focuses on **attack flows, investigation methodology, tools used, and defensive takeaways**.

> **Status:** Completed (24/24 Days) · **Date:** December 2026

---

## 🎯 Repository Focus
* **Offensive & Defensive Balance:** Connecting how vulnerabilities are exploited with how to detect, contain, and remediate them.
* **Key Domains Covered:**
  * **Network & Log Analysis:** Wireshark packet inspection, display filtering, SSH brute-force detection (`/var/log/auth.log`), 
  Sysmon telemetry (Living Off the Land), and SIEM alert triage.
  * **Web, Host & Cloud Security:** SQL injection (authentication bypass), race conditions (TOCTOU), Linux privilege escalation, 
  and AWS IAM enumeration & role chaining.
  * **AI / LLM Security:** Direct and indirect prompt injection testing against AI agents and guardrail design.
  * **Digital Forensics & Recon:** `nmap` (TCP/UDP, `-sV`, `-p-`), `netcat` banner grabbing, port knocking, `hexedit` file header 
  repair, metadata inspection, and embedded archive extraction.
  * **Engagement Discipline:** Scoping, rules of engagement, evidence-based attack paths, minimal reversible PoCs, and structured escalation reporting.

