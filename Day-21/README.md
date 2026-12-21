# TryHackMe Advent of Cyber 2026 Day 21 Answers: Top of the Stairs (THM AoC 2026)
- **Date:** December 21, 2026
- **Focus:** Linux Privilege Escalation (`sudo` / `CVE-2025-32463`)

## 🎯 Key Concepts & Findings
- **Privilege Escalation Basics:** Escalating directly from an ordinary account to `root` (UID `0`) is **vertical** privilege escalation. Binaries with the SUID bit set execute with the privileges of the file's **owner**.
- **Exploiting `CVE-2025-32463`:** On `sudo 1.9.15p5`, abusing the `--chroot` option with a crafted `nsswitch.conf` inside a fake root directory triggers library loading as `root`. Patched in `sudo 1.9.17p1`.

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| What is the name of the all-powerful Linux account, the one with user ID 0 that can read, write, or run anything on the machine? | `root` |
| The Baron Samedit flaw abused the very command people trust to safely run things as an administrator. What is that command? | `sudo` |
| When the SUID bit is set on a program, it runs with the privileges of the file’s ___, not the person who launched it. | `owner` |
| Moving straight up from an ordinary account to the admin account, rather than sideways into another account at the same permission level, is called ___ privilege escalation. | `vertical` |
| Log in as bandit-hunter over SSH and run sudo --version. What sudo version is installed on Techo’s box? | `1.9.15p5` |
| Which sudo command-line option does CVE-2025-32463 abuse to escalate to root? | `--chroot` |
| The exploit places a malicious configuration file inside the fake root directory so that sudo loads an attacker-supplied library as root. What is the filename of that configuration file? | `nsswitch.conf` |
| Which sudo release fixed CVE-2025-32463, and is therefore the version you would upgrade to in order to defend against it? | `1.9.17p1` |
