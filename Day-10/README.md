# TryHackMe Advent of Cyber 2026 Day 10 Answers: Let Myself In (THM AoC 2026)
- **Date:** December 10, 2026
- **Focus:** Authentication Bypass via SQL Injection (SQLi)

## 🎯 Key Concepts & Findings
- **Exploitation:** **SQL Injection** allows attacker-controlled input (`' OR 1=1 --`) to alter query logic, using SQL comments (`--`) to truncate trailing password checks and bypass login forms.
- **Remediation:** **Parameterized queries** (prepared statements) separate SQL syntax from user-supplied data so input is never executed as code.

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| What type of vulnerability allows an attacker to manipulate SQL queries through user input? | `SQL Injection` |
| What is the flag displayed on the admin dashboard after successfully bypassing the login? | `THM{SN34K3D_P45T_TH3_FR0NT_D00R}` |
| What type of SQL query defence treats user input as data rather than executable code? | `Parameterised Queries` |
| In SQL, what is the name for the `--` sequence that tells the database to ignore the rest of a line? | `comment` |
