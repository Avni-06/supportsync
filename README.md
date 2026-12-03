# SupportSync

**One student. One case. Every support team in sync.**

SupportSync is an AI-assisted, joined-up case management platform for university student support. A student describes their concern once; SupportSync identifies every department involved, opens a single shared case with a linked task for each team, and coordinates them through explainable urgency scoring, consent-based information sharing, SLA-driven escalation and a closed feedback loop.

Built for the ServiceNow Co-Innovation Day hackathon (Track 03: Joined-Up Case Management, theme: Student Wellbeing & Campus Services).

**Live demo:** https://YOUR-USERNAME.github.io/supportsync/

---

## The problem

- Mental health referrals have risen sharply, while support is spread across many separate departments.
- Each office (counselling, academics, finance, hostel, placements, safety) sees only one piece of the student.
- Students repeat their story at every office, handoffs are untracked, no one owns the case, and help can take weeks.

SupportSync connects the help that already exists around one shared view of the student.

---

## Key features

| Feature | What it does |
|---|---|
| Tell us once | One free-text request (English or Hinglish). No forms, no department to pick. |
| Multi-label AI triage | Maps one request to every relevant department with a confidence score. Auto-route at 70% or more, human review at 50–69%. |
| Explainable AI | Highlights the exact words behind each decision, shows "Matched: …" per department and "Detected signals" chips. |
| One case, many teams | A single case with linked department tasks and one case owner, instead of separate tickets. |
| Explainable urgency | A 0–100 score from five weighted signals (severity, risk, time, impact, unresolved history), shown with reasons. |
| Crisis pathway | Self-harm or safety language sets CRITICAL priority and routes to a counsellor or the Safety Cell for human review within one hour. The AI flags risk; it never diagnoses. |
| Two-level priority | Case urgency and department priority are separate and recalculate as tasks are resolved. |
| Role-aware AI summary | Each team sees relevant history and need-to-know records, with the sources used and anything withheld listed. |
| Detailed consent | Per-team message sharing with preview, record-level permissions, an anonymity option, a safety exception, editable at any time. |
| Access log | Every staff view of a case is logged and visible to the student. |
| Warm handoff | Teams pass work to another team with context, so the student never repeats their story. |
| SLA and auto-escalation | First-response and resolution targets per level; missed targets raise priority and notify the Dean of Students. |
| Closed loop | Mid-journey check-ins and post-resolution feedback; an unsatisfied student reopens the same case with automatic re-triage. |
| Operations dashboard | Workload, response and resolution times, SLA breaches, reassignments, top themes and evidence-based insights per department. |

---

## Screenshots

| Student portal | AI triage |
|---|---|
| ![Student home](docs/screenshots/01-student-home.png) | ![AI triage](docs/screenshots/02-ai-triage.png) |

| Student case journey | Staff queue |
|---|---|
| ![Student case](docs/screenshots/03-student-case.png) | ![Staff queue](docs/screenshots/04-staff-queue.png) |

| Staff case view | Admin dashboard |
|---|---|
| ![Staff case](docs/screenshots/05-staff-case.png) | ![Admin dashboard](docs/screenshots/06-admin-dashboard.png) |

---

## How it works

### Personas

- **Student**: raises a request, reviews the AI triage, sets privacy choices, tracks the case, checks in and gives feedback.
- **Staff workspace**: six support teams plus the Dean of Students, each with a prioritised queue and a case view.
- **Admin**: operations dashboard, SLA settings and a ServiceNow platform mapping.

### Triage and urgency logic

```
confidence(dept) = 100 × (1 − e^(−raw / 2.5))          capped at 97%
urgency          = 0.35·severity + 0.20·risk + 0.20·time + 0.15·impact + 0.10·history
deptPriority     = urgency × (0.65 + dept share) (+12 if a deadline relates to that dept)
caseUrgency      = highest priority among open tasks
```

| Level | Score | First response | Resolution target |
|---|---|---|---|
| CRITICAL | 80–100 | 1 hour | 1 day |
| HIGH | 50–79 | 4 hours | 1 week |
| MEDIUM | 28–49 | 1 day | 1.5 weeks |
| LOW | 0–27 | 2 days | about 2.5 weeks |

All thresholds are editable in Admin → SLA & thresholds.

### Built-in demo data

Ten students with academic, fee and hostel records, and about 27 past cases across all six departments, so queues and dashboards are populated from the first click. A simulated clock (+4 h / +1 day) demonstrates SLA breaches and auto-escalation live. **Reset** restores the starting data.

---

## Tech stack

| Layer | Choice | Reason |
|---|---|---|
| Frontend | HTML5, CSS3, vanilla JavaScript (single file) | No build step or install; runs offline by opening one file. |
| Rendering | Small state-to-view render functions with event delegation | Framework-like behaviour without setup overhead. |
| AI / NLP | Deterministic, explainable rule-based engine (`analyze()`) | Instant, offline, consistent for demos and fully explainable. Designed to be swapped for an LLM or Now Assist. |
| Data | In-file seed data with mock API functions (`createCase`, `addTask`, `reassess`) | Mirrors a real backend's operations for easy migration. |
| Storage | Browser localStorage | Persists state across refreshes without a database. |
| Styling | CSS design tokens, light and dark themes, responsive layout | Clean, enterprise-style workspace on laptop, projector or phone. |

---

## ServiceNow mapping

| SupportSync feature | ServiceNow concept |
|---|---|
| Student request | Case (HR Service Delivery / CSM) |
| Support teams | Assignment groups |
| Department work | Case tasks |
| AI triage | Predictive Intelligence / Now Assist |
| Routing and handoff | Flow Designer + assignment rules |
| Urgency → priority | Priority lookup (impact × urgency) |
| Response and resolution targets | SLA definitions |
| Student portal | Service Portal / Employee Center |
| Staff screen | Agent Workspace |
| Confidential notes and consent | ACLs and roles |
| AI case summary | Now Assist summarisation |
| Dashboard | Performance Analytics |

---

## Run locally

No installation is required.

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR-USERNAME/supportsync.git
   ```
2. Open `index.html` in any modern browser.

---

## Project structure

```
supportsync/
├── index.html                      # Complete application (HTML, CSS, JS)
├── README.md
└── docs/
    ├── SupportSync_Team_Guide.pdf  # Detailed solution and prototype guide
    └── screenshots/                # README screenshots
```

---

## Limitations and future scope

- The NLP engine is keyword-based; production would use an LLM or Now Assist with the same confidence thresholds and human review.
- No authentication; personas are switched from the header for demonstration.
- Data lives in the browser; notifications appear in the case timeline only.
- Planned: rebuild on the Now Platform, multilingual LLM triage, self-service answers for low-priority requests, bulk incident grouping, capacity-based assignment and SMS or WhatsApp updates.

---

## Team

Built by Team SupportSync for the ServiceNow Co-Innovation Day hackathon, 2026.
