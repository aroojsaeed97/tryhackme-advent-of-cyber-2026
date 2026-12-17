# Day 15 — Who Turned Out the Lights? (Network Traffic Analysis & Wireshark Investigation)

## Overview
Investigated a blackout in Wareville using Wireshark inside the lab VM, analyzing captured network packets, 
applying display filters to isolate relevant traffic, following TCP/HTTP streams to inspect full conversations, 
reading decoded `Authorization` headers, and spotting recurring attacker signatures across traffic.

## Learning Objectives
* Explain what a network packet, an IP address, and a packet capture (`.pcap`/`.pcapng`) represent.
* Open a packet capture in Wireshark and read the packet list, protocol details, and byte/ASCII views.
* Use Wireshark display filters to cut noisy captures down to relevant traffic.
* Follow a stream to reconstruct a complete conversation and inspect decoded authentication (`Authorization`) headers.
* Identify a repeated signature or pattern across multiple packets associated with attacker activity.

## Tools & Investigation Workflow
* **Wireshark (Lab VM):** Opened the capture file and inspected packet timestamps, source/destination IP addresses, ports, 
and protocols.
* **Display Filtering & Stream Reconstruction:** Applied targeted display filters to narrow down suspicious conversations and 
used **Follow Stream** (TCP/HTTP) to read full payloads and decoded `Authorization` credentials in context.
* **Signature & Pattern Correlation:** Compared recurring strings, headers, or request patterns across packets to isolate 
attacker traffic from normal network activity.

## Key Takeaways & Methodology
* **Packets & Captures as Network Ground Truth:** A packet is a discrete unit of data transmitted over a network, 
IP addresses identify logical endpoints across networks, and a packet capture records actual wire traffic—often exposing 
cleartext data or weak authentication schemes even when application logs are incomplete.
* **Display Filters vs. Capture Noise:** Busy captures contain routine background chatter; filtering by protocol, 
IP address, port, or field content quickly narrows focus to actionable sessions without altering the underlying capture file.
* **Following Streams & Reading Decoded Headers:** Reassembling a single conversation with **Follow Stream** makes 
fragmented packets readable as a coherent exchange, and Wireshark automatically decodes certain authentication headers 
(such as HTTP Basic `Authorization`) so analysts can spot exposed credentials immediately.
* **Hunting Repeated Signatures:** Attackers frequently reuse distinctive user agents, payloads, URIs, or command patterns across automated requests—spotting those repeated signatures helps map the full scope of suspicious activity across a capture.
