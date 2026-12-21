# TryHackMe Advent of Cyber 2026 Day 21 Answers: Top of the Stairs (THM AoC 2026)
- **Date:** December 21, 2026
- **Focus:** Port Knocking & Linux Privilege Escalation (`CVE-2025-32463` / `sudo`)

## 🎯 Key Concepts & Findings
- **Port Knocking:** Knocking the UDP sequence `24,12,2026` broadcast on `UDP 40311` opened TCP port `1225`.
- **Vertical Privilege Escalation (`sudo`):** Escalating from an unprivileged user to `root` (UID 0). Exploited **CVE-2025-32463** on `sudo 1.9.15p5` via the `--chroot` option and a malicious `nsswitch.conf` inside a fake root directory (patched in `1.9.17p1`).

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| What is the port-knock sequence broadcast by the Techo-relay on UDP 40311? | `24,12,2026` |
| Which TCP port opens after a successful knock? | `1225` |
| What is the final flag from the uncovered service? | `THM{f0und_th3_w4y_1n}` |
| What is the name of the all-powerful Linux account with user ID 0? | `root` |
| The Baron Samedit flaw abused which administrative command? | `sudo` |
| When the SUID bit is set on a program, it runs with the privileges of the file’s ___? | `owner` |
| Moving straight up from an ordinary account to the admin account is called ___ privilege escalation. | `vertical` |
| What sudo version is installed on Techo’s box? | `1.9.15p5` |
| Which sudo command-line option does CVE-2025-32463 abuse to escalate to root? | `--chroot` |
| What is the filename of the malicious configuration file inside the fake root directory? | `nsswitch.conf` |
| Which sudo release fixed CVE-2025-32463? | `1.9.17p1` |
