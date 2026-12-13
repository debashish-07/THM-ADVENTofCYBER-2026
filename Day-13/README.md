# TryHackMe Advent of Cyber 2026 Day 13 Answers: Neighbourhood Watch (THM AoC 2026)
- **Date:** December 13, 2026
- **Focus:** SIEM Alert Triage, Log Analysis & Incident Escalation

## 🎯 Key Concepts & Findings
- **SIEM Fundamentals:** A **SIEM** ingests **host** and network **logs** (stored records of **events**) and applies **detection rules** to surface alerts requiring analyst review.
- **Context & Triage:** Alerts alone do not confirm an incident—operational context (such as a **Maintenance Schedule**) distinguishes expected activity from anomalies.
- **Escalation Discipline:** Unapproved traffic from `GRID-TRAIN-01` to `10.10.24.19` followed by a stopped controller heartbeat represents an active **lead** to escalate for investigation without prematurely attributing blame.

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| Which device started the normal connection? | `SCHOOL-LAPTOP-03` |
| Where was the connection going? | `school.wareville.local` |
| What is the platform that collects logs from across the network and applies detection rules to them? | `SIEM` |
| Logs that come from a device itself, such as a laptop or server, are which kind of log source? | `host` |
| What does a SIEM apply to the collected logs to decide what needs a person’s attention? | `detection rules` |
| What do we call a stored record of one or more events? | `Log` |
| Before any detection rule matches it, what do we call the single generator controller access at 08:05? | `event` |
| Which context showed that the generator alert was expected? | `Maintenance Schedule` |
| Does an alert alone confirm that an incident has happened? | `No` |
| Which destination was not approved for GRID-TRAIN-01? | `10.10.24.19` |
| What happened immediately after the repeated connections? | `The controller heartbeat stopped` |
| What should McSkidy do with the alert? | `Escalate for investigation` |
| At this point, is the grid activity a confirmed incident, or still a lead to investigate? | `lead` |
| Should the hand-off name who caused the activity? | `No` |
| Complete the patrol in Wareville Watch. What is the flag revealed on the case-closed screen? | `THM{EV1DENCE_B4_CL41MS}` |
