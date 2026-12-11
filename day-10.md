# Day 10 — Let Myself In (SQL Injection & Authentication Bypass)

## Overview
Exploited a classic SQL Injection (SQLi) vulnerability on the target web application's login form to bypass authentication without 
valid credentials, gaining unauthorized access to the administrative portal and demonstrating why parameterized queries are essential 
for database security.

## Learning Objectives
* Understand what an authentication bypass is and why login endpoints are high-value targets.
* Explain how SQL injection occurs when untrusted user input is concatenated directly into database queries.
* Bypass a vulnerable login form using a tautology-based SQL injection payload.
* Understand how parameterized queries (prepared statements) prevent SQL injection.

## Tools & Attack Flow
* **Web Browser & Login Form Inspection:** Analyzed how the authentication endpoint processes username and password inputs against a 
backend SQL database.
* **Authentication Bypass Payload (`' OR 1=1 --`):** Injected a single quote to break out of the string literal, added an always-true 
boolean condition (`OR 1=1`), and used a SQL comment (`--`) to ignore the remainder of the query (including the password verification check),
logging directly into the admin portal.

## Key Takeaways & Methodology
* **How SQLi Breaks Login Logic:** When backend code builds queries via string concatenation 
(e.g., `SELECT * FROM users WHERE username = '$user' AND password = '$pass'`), user-supplied characters like `'` alter the structure of 
the SQL command itself rather than being treated strictly as data.
* **Impact Beyond Login Bypass:** While `OR 1=1 --` grants immediate unauthorized access (typically returning the first user record 
in the table, often an administrator), SQL injection can also allow attackers to dump entire databases (`UNION` attacks), modify records, 
or execute OS commands depending on database privileges.
* **Primary Remediation — Parameterized Queries:** Always use prepared statements with bound parameters so the database engine compiles 
the SQL structure first and treats user input strictly as literal values, regardless of special characters. Pair this with least-privilege 
database accounts and generic authentication error messages.
