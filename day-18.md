# Day 18 — Homemade (Living Off the Land / LOLBins & Sysmon Log Analysis)

## Overview
Investigated a Living Off the Land (LOTL) attack in which an adversary abused native, trusted Windows binaries (LOLBins) 
to evade traditional antivirus detection. Analyzed Sysmon telemetry to trace and reconstruct a fileless attack chain across execution,
remote payload retrieval, and persistence.

## Learning Objectives
* Understand what Living Off the Land (LOTL) is and why attackers abuse trusted Windows tools (LOLBins) instead of dropping custom malware.
* Explain why LOTL activity blends into routine administrative behavior and bypasses signature-based antivirus.
* Analyze Sysmon logs to reconstruct a fileless attack chain from initial execution to download and persistence.

## Tools & Investigation Workflow
* **Sysmon Event Analysis:** Reviewed Windows Sysmon telemetry (process creation, network connections, and persistence-related events) 
to isolate anomalous command-line arguments and suspicious parent-child process relationships.
* **Attack Chain Reconstruction:** Mapped out how built-in system utilities were chained together—identifying the execution trigger, 
the download mechanism used to pull remote content without writing obvious malware binaries to disk, and the mechanism established for 
persistence.

## Key Takeaways & Methodology
* **Why LOLBins Evade Traditional AV:** Because utilities like PowerShell, `certutil`, `cmd.exe`, or `schtasks` are legitimately signed
by Microsoft and required for everyday IT administration, signature-based antivirus tools do not block them outright.
* **Context Beats Signatures:** Detecting LOTL attacks relies on behavioral telemetry rather than file hashes—specifically inspecting
*who* ran the tool, *which* parent process spawned it, unusual command-line flags (e.g., encoded commands or remote URLs), and unexpected 
outbound network connections.
* **Sysmon Visibility Is Essential:** Standard Windows Event Logs often miss granular command-line arguments and process lineage; 
deploying Sysmon provides the structured host telemetry SOC analysts need to trace fileless execution and persistence techniques 
accurately.
