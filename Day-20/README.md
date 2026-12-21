# TryHackMe Advent of Cyber 2026 Day 20 Answers: Casing the Joint (THM AoC 2026)
- **Date:** December 20, 2026
- **Focus:** Network Scanning (`nmap`), Banner Grabbing & Port Knocking

## 🎯 Key Concepts & Findings
- **Port Scanning & Banners:** Initial `nmap` scan found **4** open TCP ports. Port `8080` reported version `1.6.1`, and the Techo-relay service on port `3000` leaked the banner flag.
- **Port Knocking:** Knocking the UDP sequence `24,12,2026` broadcast on `UDP 40311` unlocked TCP port `1225`, revealing the final flag.

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| How many TCP ports were open on the initial nmap scan? | `4` |
| What version string does the service on port 8080 report? | `1.6.1` |
| What flag does the Techo-relay service on port 3000 reveal in its banner? | `THM{b4nd1t_c0mms_l3ak3d}` |
| What is the port-knock sequence broadcast by the Techo-relay on UDP 40311? | `24,12,2026` |
| Which TCP port opens after a successful knock? | `1225` |
| What is the final flag from the uncovered service? | `THM{f0und_th3_w4y_1n}` |
