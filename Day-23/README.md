# TryHackMe Advent of Cyber 2026 Day 23 Answers: AWS IAM & Cloud Privilege Escalation (THM AoC 2026)
- **Date:** December 23, 2026
- **Focus:** AWS IAM Enumeration, Role Assumption & Vault Access

## 🎯 Key Concepts & Findings
- **IAM Enumeration:** Enumerated the AWS account and identified **6** total IAM users along with the first discoverable role (`powerplantauditrole`).
- **Lateral Movement & Vault Access:** Recovered access code `TechoWasHere99` from the vault, discovered the higher-privilege role `PowerPlantOpsRole`, and unlocked the Power Plant to capture the flag.

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| How many IAM users are there in total in this account? | `6` |
| What is the name of the first role you found? | `powerplantauditrole` |
| What is the access code you found inside the vault? | `TechoWasHere99` |
| What is the name of the second role, the one found in the vault file? | `PowerPlantOpsRole` |
| What is the flag returned once the Power Plant is unlocked? | `THM{th3_f1n4l_sh0wd0wn}` |
