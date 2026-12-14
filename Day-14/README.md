# TryHackMe Advent of Cyber 2026 Day 14 Answers: The Pickpocket (THM AoC 2026)
- **Date:** December 14, 2026
- **Focus:** Malware Basics, Info Stealers & Password Security

## 🎯 Key Concepts & Findings
- **Malware Types:** **Malware** is short for **Malicious Software**. A **Trojan** disguises itself as legitimate software, while **Spyware** quietly monitors and exfiltrates user data.
- **Credential Protection:** Browser-saved passwords are vulnerable to info stealers because the decryption key is stored on the same **computer**. Using a dedicated **Password Manager** paired with **Multi-Factor Authentication (MFA)** stops credential theft.

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| What two words is “malware” short for? | `Malicious Software` |
| Which type of malware pretends to be something safe so that you’ll open it? | `Trojan` |
| Which type of malware quietly watches and steals your data? (One word) | `Spyware` |
| According to this task, what should you use instead of your browser to store your passwords? (Two words) | `Password Manager` |
| What is the name of the security habit, often called “two-step verification,” that requires a second thing besides your password to log in? | `Multi-Factor Authentication` |
| The info stealer can read your scrambled browser passwords because the key that unlocks them is kept on the same [ ? ] as the passwords. | `Computer` |
| Is a cracked copy of expensive software a safe way to save money? (Yea/Nay) | `Nay` |
| What is the flag hidden among the stolen logins? | `THM{y0ur_br0ws3r_sp1lls_secr3ts}` |
| When you pointed the tool at the password manager vault, what did it manage to steal? (One word) | `Nothing` |
