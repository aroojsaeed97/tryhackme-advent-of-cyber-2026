# Day 14 — The Pickpocket (Info Stealers, Browser Credential Theft & Password Vault Defense)

## Overview
Analyzed how information-stealing malware silently harvests saved credentials from web browsers inside an isolated Linux VM, 
then tested a stand-in info stealer (`peek-passwords`) against both browser-stored logins and a locked KeePass password vault
to demonstrate why dedicated password managers block automated credential extraction.

## Learning Objectives
* Understand what malware is and debunk common security myths that allow infections to go unnoticed.
* Differentiate major malware categories (Trojans, Ransomware, Spyware/Info Stealers, and Adware).
* Observe how an info stealer decrypts and extracts saved browser passwords using the local user's permissions.
* Apply core defensive habits—a dedicated password manager, multi-factor authentication (MFA), and verified software 
downloads—to stop credential theft.
* Compare info stealer behavior against unprotected browser storage versus an encrypted password manager vault.

## Tools & Lab Workflow
* **Simulated Info Stealer (`peek-passwords.sh` / `peek-passwords.py`):** Inspected the recovered tool scripts before 
execution inside the target VM, then ran the demonstration against a browser profile to extract plaintext saved logins.
* **Vault Comparison Test (KeePass `.kdbx`):** Tested the same extraction workflow against a locked KeePass database file, 
verifying that while the stealer can read or copy the vault file on disk, it cannot decrypt the contents without the master 
password.

## Key Takeaways & Methodology
* **Why Browser Password Storage Is Vulnerable:** Browsers encrypt saved logins on disk, but because they must autofill 
credentials automatically, the decryption key is stored locally and accessible to any process running under the same user 
context—meaning an info stealer does not need to crack or guess passwords to read them.
* **Stealth Over Destruction:** Unlike ransomware or adware that announce their presence, info stealers operate quietly in the 
background (often delivered via cracked software, malvertising, or trojanized installers) to harvest credentials and session 
cookies without disrupting normal system behavior.
* **Defense-in-Depth Against Credential Theft:**
  * **Password Managers:** Store credentials in an encrypted vault derived from a strong master password kept in memory rather 
  than unlocked on disk, and purge legacy saved passwords from browsers.
  * **Multi-Factor Authentication (MFA):** Require a second verification factor (authenticator app, passkey, or hardware 
  security key) so compromised credentials alone cannot grant account access.
  * **Download Hygiene:** Obtain software strictly from official vendor repositories or verified app stores, avoiding 
  pirated/cracked binaries and sponsored search-ad installers.
