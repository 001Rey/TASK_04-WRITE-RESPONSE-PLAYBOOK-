# 🛡️ Task 04: Incident Response Playbook

**Swynex Technologies | Cyber Security Internship | Curriculum V2, Task 04**

**Cyber Security Analyst:** Olaniyan Olusegun Olalekan

> ⚠️ **All data in this project is synthetic.** Every containment and escalation action in the playbook is **simulated**. Nothing was run against a real or production system.

---

## 📌 Overview

This project writes a **defensive containment and escalation playbook** for a simulated incident response lab. It builds on the Task 03 triage output (each alert already has a priority of P1, P2, P3 or UNSCORED) and links every priority to a response: what to contain, who to escalate to and how fast.

The playbook is then tested on paper, without live testing, to check that the rules behave correctly for normal, missing and invalid input.

## 🧰 Tools

| Tool | Purpose |
|---|---|
| Google Sheets | Playbook table, lookup formulas and testing |
| GitHub | Submission and version history |

## 📂 Files in this repository

| File | Description |
|---|---|
| `practice-data.csv` | Original synthetic input (24 alerts, 6 fields), unchanged |
| `Task04_Response_Playbook.xlsx` | Working output: the `Playbook` tab and the `Playbook_Test` tab |
| `validation-template.csv` | Validation record (expected, observed, evidence) |
| `T01.png`, `T02.png`, `T03.png` | Screenshot evidence for each test |
| `README.md` | This document |

## 🔄 Workflow: original input to output

```
practice-data.csv
      │  Task 02: grouped alerts by time and asset
      ▼
Task 03 Triage sheet (severity_pts + event_pts = score → priority)
      │  Task 04: linked each priority to a playbook response
      ▼
Playbook_Test sheet (containment_action, escalate_to, response_time)
      │
      ▼
Validation: T01 normal, T02 missing input, T03 invalid value
```

## 📖 The playbook

| Priority | Response time | Containment action (simulated) | Escalate to | Evidence to collect |
|---|---|---|---|---|
| **P1** | 15 minutes | Isolate the asset from the lab network; lock the affected test account; preserve logs | Incident lead immediately | Alert details; other alerts on the same asset in the previous 2 hours |
| **P2** | 4 hours | Review the asset's logs; increase monitoring; no isolation | Analyst, then incident lead if 2 or more P2 alerts hit the same asset within 6 hours, or if any P1 appears | Alert details; event history for the asset |
| **P3** | Next working day | Log and review in the daily batch; no containment | None, unless a pattern appears | Alert ID and notes |
| **UNSCORED** | 1 working day | No automatic action; fix the missing or invalid data and rescore | Incident lead if it can't be resolved in 1 working day | The raw record and what is wrong with it |

### Escalation principle
Escalation depends on both the priority of a single alert and on **patterns across the same asset**. Missing or invalid data is never silently corrected. It goes to manual review and is escalated if unresolved.

## ⚙️ How the playbook is applied

Three columns on `Playbook_Test` look up the alert's priority in the `Playbook` tab:

```
containment_action  =IFERROR(VLOOKUP(J2,Playbook!$A$2:$E$5,3,FALSE),"NO MATCH: manual review")
escalate_to         =IFERROR(VLOOKUP(J2,Playbook!$A$2:$E$5,4,FALSE),"Incident lead")
response_time       =IFERROR(VLOOKUP(J2,Playbook!$A$2:$E$5,2,FALSE),"1 working day")
```

If a priority is not found, the fallback sends the alert to manual review and escalates it to the incident lead, so an unknown value never produces a silent "no action".

## ✅ Validation

Tests were run on copies of `Playbook_Test`.

| ID | Test case | Change made | Expected | Observed | Result | Evidence |
|---|---|---|---|---|---|---|
| T01 | Normal input | None | Rows 15 and 17 (ALERT-0014 and ALERT-0016, P1) show the P1 action, "Incident lead immediately" and "15 minutes" | Matched expected | ✅ PASS | `T01.png` |
| T02 | Missing input | Cleared severity (E15) for ALERT-0014 | J15 = UNSCORED; K15 shows the UNSCORED action | Matched expected; the value was not silently replaced | ✅ PASS | `T02.png` |
| T03 | Constraint violation | Typed `P9` in J15 | K15 = "NO MATCH: manual review"; L15 = "Incident lead" | Matched expected | ✅ PASS | `T03.png` |

## 📝 Assumptions and decisions

- Timestamps are in UTC.
- The response times (15 minutes, 4 hours and so on) and the escalation thresholds are my own choices for the exercise.
- Allowed priorities are P1, P2, P3 and UNSCORED. Any other value counts as invalid.
- Priorities come from the Task 03 scoring rule: severity points (low 1, medium 2, high 3) plus event points (health_check 0, policy_denied 1, login_failed 2). A score of 5 or more is P1, 3 to 4 is P2, and below 3 is P3.
- No missing values were replaced. They are flagged and routed to review.

## 🚧 Limitations

- **No live testing.** The playbook is validated as a lookup and escalation logic check only. No containment action was performed.
- The data is small and synthetic, with no source IPs, users or baseline of normal activity, so real-world triage would need more context.
- The playbook is a lab example, not a substitute for an organisation's own approved incident response policy.
- The 2-in-6-hours P2 escalation rule is documented in the playbook but not automated in the sheet.

## 🔐 Submission hygiene

- [x] No passwords, API keys, real customer or student records or confidential files
- [x] All sample data labelled synthetic
- [x] Input, working output and evidence files are identifiable

---

*Part of the Swynex Technologies Cyber Security Internship (Curriculum V2).*
