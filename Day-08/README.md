# Day 08: Behind Every Door
- **Date:** December 08, 2026
- **Focus:** Web Content Discovery & Exposed Configuration Files

## 🎯 Key Concepts & Findings
- **Directory Brute-Forcing:** Automated wordlist fuzzing (`gobuster`) uncovers unlinked endpoints such as `/admin`.
- **Sensitive File Exposure:** Exposed environment files (`config.env`) leaked plaintext administrative credentials (`Gazette2026!`).

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| Automated probing for unlinked files/folders | `directory brute-forcing` |
| Hidden admin panel path discovered by Gobuster | `/admin` |
| Admin password disclosed in `config.env` | `Gazette2026!` |
| Flag on admin panel dashboard | `THM{WEBSITE_HACKED001}` |
