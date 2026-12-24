# Day 22 — Booby-Trapped Invite (Indirect Prompt Injection & AI Agent Security)

## Overview
Explored indirect prompt injection inside a virtual environment alongside McSkidy and Echo, building a proof of concept 
(PoC) where an AI agent ingested an external calendar invite, misinterpreted the event description as a trusted system 
instruction, and executed it autonomously without any direct user prompt—revealing Techo's location.

## Learning Objectives
* Compare direct prompt injection, indirect prompt injection, and SQL injection in terms of how untrusted data crosses into 
control/instruction context.
* Understand how AI agents execute hidden instructions embedded in external data sources (such as calendar invites, 
emails, or web pages).
* Demonstrate a practical proof of concept (PoC) for indirect prompt injection.
* Identify core architectural defenses to protect AI agents from untrusted external content.

## Tools & Investigation Workflow
* **Virtual Environment & Agent Interaction:** Analyzed how the AI assistant processes ingested external content (calendar 
event descriptions) alongside its internal instructions.
* **Indirect Prompt Injection PoC:** Crafted and delivered a calendar invite containing hidden instructions. When the agent p
arsed the event description, it treated the untrusted text as an authoritative command and executed it autonomously—requiring 
no direct interaction from the attacker at execution time—to retrieve Techo's location.

## Key Takeaways & Methodology
* **Why Indirect Prompt Injection Mirrors SQLi:** Just as SQL injection occurs when untrusted input alters a database query's logic, 
indirect prompt injection happens when an LLM fails to separate *data* (an external calendar description) from *instructions* 
(trusted system prompts).
* **No Direct Prompt Required:** Unlike direct prompt injection where a user actively chats with a bot to override guardrails, 
indirect prompt injection can trigger silently in the background whenever an agent summarizes, reads, or acts on poisoned third-party 
content.
* **Defending Against Indirect Prompt Injection:**
  * **Don't Trust External Content:** Treat ingested emails, calendar invites, documents, and web pages strictly as untrusted data rather 
  than executable instructions.
  * **Limit Agent Capabilities (Least Privilege):** Restrict the tools, data sources, and permissions an AI agent can access so a 
  single compromised prompt cannot trigger high-impact actions.
  * **Require Human Confirmation:** Enforce human-in-the-loop approval before an agent performs sensitive, irreversible, or 
  data-exfiltrating actions.
