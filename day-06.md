# Day 06 — hLLM Alone (LLM Mechanics, Phishing Triage & Security Research)

## Overview
Explored how transformer-based Large Language Models (LLMs) generate text via next-token prediction and applied specialized AI 
assistants (`ELF` and `AIDE`) to analyze a typosquatted phishing email and conduct structured security research.

## Learning Objectives
* Explain how a Large Language Model generates text under the hood.
* Define next-token prediction and understand why statistical text generation leads to hallucinations.
* Leverage an LLM assistant for phishing email triage and multi-stage defensive security research.

## Tools & Agents Used
* **ELF (Everyday Language Friend):** General-purpose transformer LLM used to examine sequential token generation and 
hallucination behavior.
* **AIDE (AI Investigation and Detection Engine):** Security-focused LLM agent used to inspect suspicious email 
headers/links and guide infrastructure hardening research.

## Key Takeaways & Methodology
* **Next-Token Prediction & Hallucinations:** LLMs do not look up facts or "reason" like a database; they calculate the statistically 
most probable next token given all preceding context and repeat one token at a time. Because they optimize for fluent plausibility 
rather than verified truth, they can confidently fabricate policies, numbers, or technical details (hallucinations).
* **AI-Assisted Phishing Triage:** Feeding suspicious emails into a defensive assistant accelerates indicator extraction—flagging 
lookalike sender domains (typosquatting, such as `warevile.thm` missing an `l`) and mismatched external confirmation links.
* **Multi-Stage Security Research:** Rather than asking a single broad question, progressive prompting—scoping the environment, 
identifying critical assets, mapping attack vectors, and then drilling into specific device configurations—produces actionable 
remediation steps while making it easier to catch model inaccuracies.
