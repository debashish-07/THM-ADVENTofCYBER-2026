# TryHackMe Advent of Cyber 2026 Day 16 Answers: Footprints in the Snow (THM AoC 2026)
- **Date:** December 16, 2026
- **Focus:** Linux Forensics, Brute-Force Detection & Auth Log Analysis

## 🎯 Key Concepts & Findings
- **Brute-Force Investigation:** Analyzed logs on the compromised host (UID `1002`) confirming an active **Hydra** brute-force attack originating from `192.168.130.54`.
- **Target Scope:** The attacker targeted `it-admin`, `it-backup`, and `it-support`, successfully cracking the existing `it-support` account at `2026-07-28 10:27:29`.

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| What UID number do you see after running the id command on the compromised host? | `1002` |
| Which tool do attackers regularly use for brute-force attacks? | `Hydra` |
| Was the server actually under a brute-force attack? (Yea/Nay) | `Yea` |
| Which IP address was used for the brute-force attack? | `192.168.130.54` |
| Which users were targeted by the brute-force attack? (alphabetical order) | `it-admin, it-backup, it-support` |
| Which of the user accounts actually exists on the system? | `it-support` |
| When was the active user’s password first cracked during the brute-force attack? | `2026-07-28 10:27:29` |
