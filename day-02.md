# Day 02 — Key Under the Mat (Password Security & Authentication Hardening)

## Overview
Evaluated password vulnerabilities across simulated user accounts to understand how attackers exploit weak credentials and applied 
modern authentication defenses—including passphrases, password managers, and multi-factor authentication (MFA)—to secure access.

## Learning Objectives
* Identify structural weaknesses in passwords that make them vulnerable to automated cracking.
* Construct strong, high-entropy passwords and passphrases using current security best practices.
* Understand the role of password managers and multi-factor authentication (MFA) in defending against credential compromise.

## Lab Activity & Tools
* **PassSec Interactive Simulation:** Worked through attacker-versus-defender scenarios demonstrating credential attack techniques 
and progressive hardening controls to secure compromised accounts.

## Key Takeaways & Methodology
* **Why Weak Passwords Fail:** Short lengths, dictionary words, predictable substitutions (`P@ssw0rd1`), and password reuse allow 
attackers to break credentials rapidly using brute-force, dictionary, and credential-stuffing attacks.
* **Entropy Over Complexity:** Length beats complexity. A long, random passphrase (e.g., 4+ unrelated words or 14–16+ random characters) 
exponentially increases search space compared to a short string packed with symbols.
* **Eliminating Password Reuse:** Using a dedicated password manager enables unique, cryptographically random credentials per service, 
preventing a single third-party data breach from compromising other accounts.
* **Defense-in-Depth with MFA:** Enforcing multi-factor authentication (especially phishing-resistant methods like hardware security 
keys or authenticator apps over SMS) ensures that a leaked or cracked password alone is insufficient to gain access.
