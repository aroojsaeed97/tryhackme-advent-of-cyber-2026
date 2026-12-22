# Day 20 — Casing the Joint (Port Scanning, Service Enumeration & Port Knocking)

## Overview
Performed active network reconnaissance against the target host using `nmap` and `netcat` (`nc`) to map open TCP and UDP ports, 
identify service versions, grab raw service banners, and execute a port-knocking sequence to unlock a gated administrative/service port.

## Learning Objectives
* Run a default TCP port scan with `nmap` and interpret open/filtered states.
* Expand coverage across all 65,535 TCP ports using `-p-`.
* Fingerprint service names and version strings with `-sV`.
* Retrieve raw service banners using `netcat` (`nc`).
* Execute a UDP scan (`nmap -sU`) and understand why stateless UDP probing differs from TCP handshakes.
* Trigger a port-knocking sequence to open a firewall-gated TCP port.

## Tools & Investigation Workflow
* **TCP & Full-Range Scanning (`nmap`):** Started with a default TCP scan to spot immediate services (such as the Power Grid 
Operations Dashboard on port `80`), then expanded to `-p-` and `-sV` to catch non-standard listeners (including versioned services on 
port `8080`).
* **Banner Grabbing (`nc`):** Connected directly to port `3000` with `netcat` to inspect raw protocol/application banners and gather 
operational clues.
* **UDP Discovery (`nmap -sU`):** Probed UDP services—such as the Grid Relay Beacon on port `40311`—where lack of a response can mean
open, open|filtered, or rate-limited.
* **Port Knocking & Gated Access:** Sent the required sequence of connection probes to knock open port `1225`, then connected to the
newly exposed listener to verify access.

## Key Takeaways & Methodology
* **Default Scans Miss Non-Standard Services:** Top-1000 scans are fast for triage, but full `-p-` sweeps and `-sV` version checks are 
critical for catching alternate ports, staging dashboards, and hidden beacons.
* **UDP Requires Patience & Context:** Because UDP is connectionless, scanners often wait on ICMP port-unreachable messages or timeouts; 
combining UDP scans with application clues prevents missed leads.
* **Port Knocking Is Obfuscation, Not Strong Auth:** Gating a port behind a knock sequence reduces casual automated scans, but it does 
not replace mutual TLS, strong authentication, VPN access, or replay-resistant controls (static knocks can still be captured in packet logs).
