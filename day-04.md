# Day 04 — /home Alone (Linux CLI Fundamentals & System Investigation)

## Overview
Navigated a legacy Linux virtual machine via the command-line interface (CLI) to inspect user context, system uptime, running services, 
and local files, ultimately executing a Bash script to uncover hidden artifacts.

## Learning Objectives
* Navigate the Linux filesystem hierarchy from the terminal.
* Read and inspect file contents directly via command-line utilities.
* Gather baseline host and system health information.
* Investigate active background services and execute Bash scripts.

## Tools & Linux Commands Used
* **Filesystem Navigation & File Inspection:** `pwd`, `ls -la`, `cd`, `cat`
* **User & System Health Checks:** `whoami`, `id`, `uptime`, `uname -a`, `df -h` / `free -h`
* **Service & Process Investigation:** `ps aux`, `systemctl status`
* **Script Execution:** `cat <script>.sh | less`

## Key Takeaways & Methodology
* **Establishing Situational Awareness:** Initial host triage begins by confirming current user privileges (`whoami`, `id`), 
system uptime (`uptime`), and OS architecture before modifying files or inspecting services.
* **Hidden Files & Directory Traversal:** Listing directories with `ls -la` reveals hidden configuration files and dotfiles 
(prefixed with `.`) that standard `ls` commands omit.
* **Service & Script Auditing:** Inspecting running processes (`cat` and `less`) identifies the output of the first command acts as the 
input to the second command, and then the output from that command goes to the next command, and so on
