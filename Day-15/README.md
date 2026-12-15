# TryHackMe Advent of Cyber 2026 Day 15 Answers: Who Turned Out the Lights? (THM AoC 2026)
- **Date:** December 15, 2026
- **Focus:** Network Traffic Analysis, Wireshark & PCAP Forensics

## 🎯 Key Concepts & Findings
- **Packet Analysis Basics:** Network data travels in **packets** routed by **IP address** and captured in `.pcap` files. Using the `http` display filter in Wireshark isolates web traffic and reveals the `Destination` host and full HTTP streams.
- **Attack Reconstruction:** Identified attacker requests using `User-Agent: GET-Bandits/1.0`, valid login credentials (`townhall:gingerbread`, `gridops:black0ut`), and the blackout trigger endpoint (`/admin/blackout`).

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| What do we call a single “envelope” of data sent across a network? | `packet` |
| What piece of information acts like the “from” and “to” address on that envelope? | `IP address` |
| What is the name for a saved recording of network traffic? (Four-letter term) | `pcap` |
| Which display filter shows only web (website) traffic? | `http` |
| In the packet list, which column tells us which computer a packet was sent to? | `Destination` |
| Using Follow HTTP Stream on the training file, what single word appears in the page title? | `welcome` |
| What credentials does the accepted request use to log in? | `townhall:gingerbread` |
| What User-Agent is the attacker using on their requests? | `GET-Bandits/1.0` |
| What page did the attacker request to cut the power? | `/admin/blackout` |
| What credentials did the attacker use to log into the Wareville Power Grid admin page? | `gridops:black0ut` |
| Following the streams, what flag did you find? | `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}` |
