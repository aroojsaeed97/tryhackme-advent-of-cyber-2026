# Day 12 — Last Cookie Standing (Race Conditions & Concurrent Request Exploitation)

## Overview
Investigated a race condition vulnerability in a token-issuance workflow using the AttackBox and target lab machine, 
identifying the sensitive token-generation request and sending concurrent requests via Python to trigger duplicate 
investigation tokens before state updates completed.

## Learning Objectives
* Explain how race conditions occur when concurrent requests read and modify shared backend state.
* Identify the sensitive web request responsible for issuing an investigation token.
* Use a Python script to send concurrent requests against an endpoint and verify vulnerable behavior.

## Tools & Attack Flow
* **AttackBox & Target Lab Environment:** Accessed the web application and observed how the backend generates investigation 
tokens and updates report or claim state.
* **Sensitive Request Identification:** Isolated the exact endpoint and request parameters responsible for issuing a token 
when an action is triggered.
* **Concurrent Python Exploit Script:** Ran a Python script from the AttackBox firing ten requests concurrently to hit the 
check-and-update window simultaneously, resulting in multiple tokens generated at once.

## Key Takeaways & Methodology
* **Time-of-Check to Time-of-Use (TOCTOU) Flaws:** Race conditions happen when multiple requests arrive within the same 

narrow execution window—checking whether a token has already been issued before writing the updated state—allowing parallel requests to pass the check before any single request commits the change.
* **Why Sequential Testing Misses Race Bugs:** Clicking through a browser one request at a time often appears normal; 
reproducing race conditions requires synchronized or parallel requests (such as concurrent threads/async requests in Python or HTTP/2 single-packet multiplexing) to overlap execution.
* **Preventing Race Conditions:** Enforce atomic database operations and conditional updates (e.g., unique constraints, 
atomic `UPDATE ... WHERE status = 'eligible'`, or pessimistic/optimistic locking) at the database or state-transition layer 
rather than relying on non-atomic read-then-write application checks.
