# TryHackMe Advent of Cyber 2026 Day 20 Answers: Casing the Joint (THM AoC 2026)
- **Date:** December 20, 2026
- **Focus:** Network Scanning (`nmap`), Service Enumeration & Banner Grabbing

## 🎯 Key Concepts & Findings
- **Port Scanning:** Initial `nmap` scan identified **4** open TCP ports.
- **Service Enumeration:** Port `8080` reported version `1.6.1`, and banner grabbing the Techo-relay service on port `3000` leaked the flag.

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| How many TCP ports were open on the initial nmap scan? | `4` |
| What version string does the service on port 8080 report? | `1.6.1` |
| What flag does the Techo-relay service on port 3000 reveal in its banner? | `THM{b4nd1t_c0mms_l3ak3d}` |
