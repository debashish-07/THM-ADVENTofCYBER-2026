# TryHackMe Advent of Cyber 2026 Day 22 Answers: Booby-Trapped Invite (THM AoC 2026)
- **Date:** December 22, 2026
- **Focus:** Indirect Prompt Injection & LLM System Prompts

## 🎯 Key Concepts & Findings
- **Direct vs. Indirect Prompt Injection:** **Direct Prompt Injection** sends malicious instructions straight to the LLM, whereas **Indirect Prompt Injection** plants hidden instructions inside external data (e.g., documents or invites) that hijack the LLM's **System Prompt** when parsed.

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| What is the name given to the system instructions of an LLM? | `System Prompt` |
| What type of attack plants malicious instructions in documentation to hijack an LLM? | `Indirect Prompt Injection` |
| What type of attack sends a malicious prompt directly to an LLM? | `Direct Prompt Injection` |
| Can you perform an indirect prompt injection attack? What’s the flag? | `THM{1nd1r3ct_1nj3ct10n_pwn3d}` |
