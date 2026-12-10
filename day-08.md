# Day 08 — Behind Every Door (Directory Brute-Forcing & Exposed Configuration Files)

## Overview
Performed active web content discovery against the target web server using `gobuster` from the attacker machine, 
uncovering an unlinked `/admin` portal and an exposed `config.env` file containing plaintext credentials used to 
authenticate to the administrative panel.

## Learning Objectives
* Explain what a "hidden" or unlinked web page or directory actually is on a web server.
* Understand how wordlist-based directory and file brute-forcing works.
* Use `gobuster` to enumerate hidden paths and sensitive file extensions.
* Locate an exposed configuration file and use the recovered credentials to access an administrative interface.

## Tools & Attack Flow
* **Directory Enumeration (`gobuster dir`):** Ran dictionary-based scans with a common wordlist to discover unlinked endpoints, 
interpreting HTTP status codes (`200 OK` for accessible resources, `301 Moved Permanently` for directory redirects) and 
verifying `/admin` in the browser.
* **Extension-Based File Discovery (`-x env`):** Scanned specifically for `.env` files, exposing an unprotected `config.env` file in 
the web root.
* **Credential Recovery & Access:** Extracted hardcoded administrative credentials from `config.env` and authenticated to `/admin` 
to complete the attack chain.

## Key Takeaways & Methodology
* **Security by Obscurity Fails:** Leaving an administrative route unlinked from public navigation menus does not protect it; 
automated tools systematically probe predictable paths (`/admin`, `/backup`, `/login`) and discover them in seconds.
* **Never Store `.env` Files in the Web Root:** Environment configuration files (`config.env`, `.env`) hold database strings, 
API keys, and admin credentials. Keep them outside the public web root and configure web server rules (Nginx/Apache) to deny direct HTTP requests to dotfiles and configuration extensions.
* **Defense-in-Depth for Admin Panels:** Administrative interfaces require strong authentication, multi-factor authentication (MFA),
rate limiting to throttle brute-force scans, and IP allowlisting or VPN restrictions where possible.
