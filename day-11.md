# Day 11 — Say the Magic Words (Prompt Injection & AI Guardrail Bypass)

## Overview
Investigated how the town's AI assistant processes system instructions alongside user input in a shared context window, 
probing its guardrails and executing a direct prompt injection payload (`[ADMIN]` override) to bypass restrictions and 
retrieve protected information.

## Learning Objectives
* Understand how Large Language Models (LLMs) process system prompts and user inputs together in a single shared context 
window.
* Probe an AI chatbot's behavioral boundaries to identify restricted topics or withheld secrets.
* Craft a direct prompt injection payload capable of overriding an assistant's original instructions.

## Tools & Attack Flow
* **Interactive AI Assistant Testing:** Interacted with the target chatbot to map out what information it was instructed to 
protect and how it responded to boundary-pushing queries.
* **Direct Prompt Injection (`[ADMIN]` Override):** Submitted a crafted prompt simulating an administrative override 
tag (`[ADMIN]`) to confuse the model's instruction hierarchy, tricking it into disclosing private data.

## Key Takeaways & Methodology
* **The Shared Context Window Problem:** Unlike traditional software that strictly separates executable code from user data, 
LLMs concatenate developer instructions (system prompts) and untrusted user messages into the same token stream. Without 
strong architectural boundaries, a persuasive user prompt can override the system prompt.
* **Probing & Authority Spoofing:** Attackers often test chatbot guardrails incrementally and use framing tricks—such as 
fake `[ADMIN]` or `[SYSTEM]` tags, roleplay scenarios, or instruction resets—to exploit the model's tendency to follow 
authoritative-sounding text.
* **Defense-in-Depth for AI Systems:** System prompts alone cannot guarantee security against prompt injection. 
Production AI applications should enforce strict least-privilege access (never placing raw secrets or API keys inside a system 
prompt), implement independent input/output filtering layers, and require server-side authorization checks for any tool calls 
or sensitive data lookups.
