# Day 06: hLLM Alone
- **Date:** December 06, 2026
- **Focus:** Large Language Models (LLMs) in Security Operations

## 🎯 Key Concepts & Findings
- **LLM Mechanics:** LLMs generate responses sequentially via **next token** prediction ("one token at a time") and can produce plausible-sounding fabrications known as **hallucinations**.
- **AI-Assisted Triage:** Used AIDE to flag malicious **typosquatted** sender domains and phishing links (`https://tbfc-holiday-2026.thm/confirm`), and leveraged LLM research workflows to harden IoT sensor configurations.

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| What an LLM predicts at each step | `next token` |
| Plausible but false LLM output | `hallucination` |
| Phrase ending ELF’s next-token explanation | `one token at a time` |
| Suspicious URL highlighted by AIDE | `https://tbfc-holiday-2026.thm/confirm` |
| Attack used to make sender look trusted | `Typosquatting` |
| Flag after securing the lighthouse sensor | `THM{lighthouse_secured!}` |
