# Day 17 — Unwrap the Evidence (File Header Repair, Metadata & Embedded Archive Extraction)

## Overview
Recovered a corrupted evidence file left behind by the GET Bandits inside the lab VM by repairing its file header with `hexedit`, 
inspecting embedded file metadata (including coordinates), and extracting a hidden ZIP archive to uncover the GET Bandits' IP address.

## Learning Objectives
* Understand how operating systems identify file types beyond extensions and why damaged headers make files appear broken.
* Manually repair a corrupted file header and open the restored artifact.
* Inspect hidden metadata stored inside a file.
* Uncover and extract data concealed inside or appended to a file.

## Tools & Investigation Workflow
* **Header Inspection & Repair (`hexedit`):** Opened the damaged evidence file in a hex editor, identified the broken magic 
bytes/header signature, restored the expected header values, and saved the repaired file so standard tools could parse it.
* **Metadata & Coordinate Review:** Checked the file's embedded attributes and metadata to extract location coordinates tied 
to the evidence.
* **Archive Discovery & Extraction (`unzip` / extraction utilities):** Located and extracted the hidden ZIP payload embedded 
in the evidence, revealing the GET Bandits' IP address as an indicator of compromise (IoC).

## Key Takeaways & Methodology
* **Magic Bytes Matter More Than Extensions:** Renaming a file extension does not change its format—and tampering with the first 
few bytes (file signature/magic header) can cause viewers to reject a valid file.
* **Forensic Value of Compound Artifacts:** Attackers and CTFs frequently hide secondary payloads inside archives or documents;
inspecting headers, strings/metadata, and archive contents systematically prevents overlooking nested evidence.
* **IOC Preservation:** Once the hidden IP address is recovered, record it alongside the file hash and extraction steps so 
blue-team detection rules (firewall blocks, SIEM queries, threat-intel lookups) stay auditable.
