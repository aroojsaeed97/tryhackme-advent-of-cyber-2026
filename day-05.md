# Day 05 — Open House (Open-Source Intelligence & Metadata Analysis)

## Overview
Conducted passive Open-Source Intelligence (OSINT) reconnaissance against the Wareville Gazette web application, uncovering exposed 
staff directories, unindexed archive paths via `robots.txt`, and embedded document metadata to pivot from a leaked username to an employee profile.

## Learning Objectives
* Understand what Open-Source Intelligence (OSINT) is and why attackers use it as the foundation for targeted social engineering.
* Discover unlinked or restricted web directories that site owners did not intend visitors to browse.
* Extract hidden metadata stored inside publicly downloadable files.
* Pivot from an exposed username across web sources to attribute it to a specific individual.

## Tools & Techniques Used
* **Web Reconnaissance & Directory Discovery:** Inspected public site structure ("Our Team" directory) and checked `/robots.txt` for 
`Disallow` entries pointing to sensitive `/archive` paths.
* **Metadata Extraction (`exiftool`):** Analyzed a downloaded PDF file from the exposed archive to inspect author, creator, and 
username fields embedded in the document properties.
* **Cross-Site OSINT Pivoting:** Queried the extracted username back against the target site to correlate document 
authorship with internal personnel records.

## Key Takeaways & Methodology
* **Public Footprint Fuels Phishing:** Exposed staff pages listing full names, job titles, and corporate email formats provide 
attackers with ready-made pretext material for spear-phishing campaigns.
* **`robots.txt` Is Not Access Control:** Adding a path to `robots.txt` only instructs compliant search engine crawlers not to 
index the page—it does not restrict browser access. Sensitive directories must be protected with proper authentication or 
removed from web roots.
* **Sanitize Document Metadata:** Office files and PDFs frequently retain internal usernames, software versions, and local file paths 
in their EXIF/XMP metadata; organizations should strip metadata using tools like `exiftool -all=` before publishing files externally.
