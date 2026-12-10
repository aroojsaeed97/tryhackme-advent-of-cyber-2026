# Day 03 — Gone Phishing (Phishing Detection & Email Triage)

## Overview
Analyzed social engineering lures inside a simulated inbox to distinguish legitimate communications from phishing attempts, 
identifying psychological triggers, sender spoofing, and malicious links before they lead to credential harvesting or compromise.

## Learning Objectives
* Understand what phishing is and why social engineering lures succeed at scale.
* Identify visual and contextual phishing indicators without relying solely on automated filters.
* Triage an active inbox to accurately classify suspicious emails versus legitimate messages.

## Lab Activity & Tools
* **Simulated Inbox Triage Exercise:** Inspected incoming emails targeting Wareville residents, evaluated sender metadata, urgency cues, 
and link destinations, and cleared the classification threshold to isolate the phishing campaign.

## Key Takeaways & Methodology
* **Psychological Triggers:** Attackers exploit emotional levers—such as unexpected rewards ("paid time off"), artificial urgency, 
authority, or fear—to bypass critical thinking before the recipient inspects technical details.
* **Sender & Domain Verification:** Spoofed display names often mask lookalike domains (typosquatting), mismatched `Reply-To` addresses, 
or subtle character substitutions designed to mimic trusted internal senders.
* **Link & Attachment Inspection:** Hovering over hyperlinks exposes mismatched anchor text versus actual destination URLs, 
while unexpected attachments or urgent external login prompts serve as primary delivery vectors.
* **Defensive Posture:** Effective email defense combines user-level verification habits (out-of-band confirmation for unusual requests) 
with technical controls such as SPF, DKIM, and DMARC enforcement to block spoofed domains.
