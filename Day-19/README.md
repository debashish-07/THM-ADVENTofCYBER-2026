# TryHackMe Advent of Cyber 2026 Day 19 Answers: Battle Plan (THM AoC 2026)
- **Date:** December 19, 2026
- **Focus:** Penetration Testing Scoping, Rules of Engagement & Structured Reporting

## 🎯 Key Concepts & Findings
- **Scoping & Stop Conditions:** Only `GRID-TRAIN-01` was in scope; `WAREVILLE-GRID-PROD` remained **out of scope**. A signed **stop condition** defines exactly when testing must end (immediately after pausing and restoring the heartbeat to prove risk).
- **Evidence-Driven Testing:** Turned the brief into a precise question (**define the goal**), gathered intelligence via **reconnaissance**, and let **evidence** guide each step.
- **Finding Structure:** Recorded directly observed proof under **evidence** and untested areas under **limitation**.

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| Which system is in scope for this assessment? | `GRID-TRAIN-01` |
| In The Signed Brief, which two-word term tells the tester when to stop testing? | `stop condition` |
| Halfway through the test, Echo spots a likely way into WAREVILLE-GRID-PROD. Does the brief permit testing it? (yes/no) | `No` |
| Which step of the method turns the brief into one precise question? | `define the goal` |
| What should decide the tester’s next question? | `evidence` |
| Which step of the method is reconnaissance? | `gather information` |
| What do we call gathering information before active testing? | `reconnaissance` |
| Which approved account reaches the training controller? | `test-grid-operator` |
| Which destination receives the three harmless test signals? | `10.10.24.19` |
| What was paused to prove the risk? | `heartbeat` |
| What must the tester do immediately after the interruption is recorded? | `restore the heartbeat` |
| Which part of a finding records what was directly observed? | `evidence` |
| Which part of a finding records what the assessment did not test or prove? | `limitation` |
| Under which scope label does Techo’s production-grid card appear? | `out of scope` |
| Finish the operation on the Operation Board. What is the flag revealed on the operation-closed screen? | `THM{SC0PE_1S_THE_L1NE}` |
