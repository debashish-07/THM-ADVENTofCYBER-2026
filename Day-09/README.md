# Day 09: Next Door Neighbour
- **Date:** December 09, 2026
- **Focus:** Insecure Direct Object References (IDOR)

## 🎯 Key Concepts & Findings
- **IDOR Vulnerability:** Manipulating the `user_id` query parameter in the URL bypassed authorization checks, allowing horizontal/vertical access to the Head of Security's account notes.

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| URL parameter deciding which account displays | `user_id` |
| Flag in the Head of Security’s account notes | `THM{n3v3r_ch3ck3d_th3_t1ck3t}` |
