# TryHackMe Advent of Cyber 2026 Day 12 Answers: Last Cookie Standing (THM AoC 2026)
- **Date:** December 12, 2026
- **Focus:** Race Conditions (TOCTOU) & Concurrent Request Exploitation

## 🎯 Key Concepts & Findings
- **Race Condition Mechanics:** Concurrent `POST` requests hit the token-issuing endpoint before the backend updates state, exploiting **timing** windows to issue multiple investigation tokens for a single report instead of **one**.
- **Root Cause Isolation:** The flaw stems from missing concurrency locks/atomic database transactions on the backend endpoint rather than the AI classifier.

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| What type of vulnerability can happen when multiple requests interact with the same resource at nearly the same time? | `Race condition` |
| What makes a race condition possible when several requests reach the same resource before the backend updates its state? | `Timing` |
| How many investigation tokens should one report generate? | `One` |
| What HTTP method is used to issue the token? | `POST` |
| Is the AI classifier the root cause of this vulnerability (yea/nay)? | `Nay` |
| What flag is revealed after you generate multiple investigation tokens for the same report? | `THM{one_token_too_many}` |
