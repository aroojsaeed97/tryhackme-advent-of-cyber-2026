# Day 07 — Home (Page) Alone (Web Fundamentals, Source Code & DNS/HTTP Analysis)

## Overview
Investigated the suspicious link and web page tied to the Wareville phishing campaign by examining how browsers render web content 
(HTML, CSS, and JavaScript), inspecting underlying page source code for credential-harvesting traps, analyzing the URL structure, 
and tracing DNS resolution and HTTP requests.

## Learning Objectives
* Understand the core building blocks of a web page: HTML, CSS, and JavaScript.
* Explore how the World Wide Web and browser-to-server communication work behind the scenes.
* Analyze a suspicious URL, inspect source code, and trace DNS lookups and HTTP traffic to advance the investigation.

## Investigation & Analysis Areas
* **Suspicious Link & URL Analysis:** Broke down the target URL into scheme, domain/host, and path components to evaluate legitimacy, 
domain reputation, and potential deception before interacting with the page.
* **Rendered Page vs. Source Code (HTML, CSS & JS):**
  * **HTML:** Reviewed structural elements, headings, text blocks, and form/input fields to spot suspicious credential prompts 
  disguised behind benign-looking lures.
  * **CSS:** Examined styling rules (colors, layout, and visual presentation) that shape how the page appears to a victim.
  * **JavaScript:** Evaluated client-side behavior, interactivity, and event handling that can drive dynamic actions or data submission.
* **DNS Lookup & HTTP Exchange:** Traced how a human-readable domain name resolves to an IP address via DNS and how HTTP methods 
(`GET` vs. `POST`), headers, and status codes appear during page retrieval and form submission.

## Key Takeaways & Methodology
* **Never Trust Visual Polish Alone:** Phishing pages can look clean and convincing on screen while containing credential-harvesting 
inputs or deceptive form actions in the underlying HTML.
* **Source Inspection Reveals Intent:** Checking page source and form fields quickly exposes what data a page asks users to 
submit and where client-side logic runs.
* **DNS & HTTP Logs Create Forensic Trails:** Domain resolution, request methods (`GET` for fetching resources vs. 
`POST` for sending submitted data), headers, and status codes provide concrete indicators that analysts can trace and monitor 
in network or proxy logs.
