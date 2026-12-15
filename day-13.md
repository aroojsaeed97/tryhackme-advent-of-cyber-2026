# Day 13 — Neighbourhood Watch (SOC Operations, SIEM Triage & Alert Escalation)

## Overview
Operated inside McSkidy's Security Operations Centre (SOC) to triage system and network telemetry inside a SIEM, 
separating routine noise from true threats by investigating an unauthorized outbound IP connection and preparing a 
structured escalation report.

## Learning Objectives
* Explain the core mission and workflows of a Security Operations Centre (SOC).
* Describe how a Security Information and Event Management (SIEM) platform ingests, normalizes, and correlates 
logs into actionable alerts.
* Distinguish between host-based and network-based log sources.
* Differentiate an **event**, a **log**, an **alert**, and a confirmed **incident**.
* Identify source and destination addresses/ports in network telemetry.
* Evaluate alerts against surrounding host and network context to filter false positives from true positives.
* Decide when suspicious activity warrants escalation and write a concise, actionable hand-off summary.

## Tools & Investigation Workflow
* **SIEM Alert Triage Console:** Reviewed incoming alerts across town systems, inspecting timestamps, hostnames, 
source/destination IPs, and connection outcomes.
* **Context Correlation & Escalation:** Cross-referenced an unapproved external IP connection against expected baseline 
traffic, confirmed anomalous behavior, and documented the indicators for Tier 2 incident investigation.

## Key Takeaways & Methodology
* **Telemetry Hierarchy (`Event -> Log -> Alert -> Incident`):** Not every alert is an incident. An *event* is any observable 
action; a *log* records that event; an *alert* fires when a log matches a detection rule; and an *incident* is a verified 
security event requiring containment and response.
* **Context Drives Triage Accuracy:** Raw alerts lack full meaning until correlated with surrounding host logs (process 
execution, user context) and network records (source/destination IP directionality, port, and asset criticality).
* **Effective Escalation Hand-Offs:** When escalating a suspicious IP or host to Tier 2, a strong hand-off clearly states 
*what* triggered the alert, *which* host and IPs are involved, *why* it deviates from baseline activity, and *what* initial 
evidence was verified.
