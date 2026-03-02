---
name: it-internal-comms
description: >
  Write IT internal communications for manufacturing environments. Use whenever asked to draft IT incident
  reports, issue escalation emails, IT leadership updates, weekly or monthly IT project status reports,
  change notifications, or outage postmortems. Trigger on: "IT update", "IT report", "IT escalation",
  "IT status", "IT postmortem", "system outage report", "IT project update", "infra status",
  "IT leadership brief", vendor escalation, or any IT communication for management and leadership.
  Tailored for manufacturing IT where services impact production, MES, ERP, SCADA, and OT systems.
---

## When to use this skill

Use this skill for any IT-focused internal communication, including:

- **Incident Reports** — Post-incident documentation for IT outages, system failures, security events
- **Issue Escalation Emails** — Escalating vendor delays, unresolved tickets, resource constraints, or blockers to management
- **Leadership Updates** — Executive-level IT briefs covering strategy, risk, budget, and key initiatives
- **Weekly Project Status** — Short, recurring updates on IT project progress, risks, and next steps
- **Monthly Project Status** — Comprehensive monthly reviews with metrics, milestones, financials, and strategic outlook

## How to use this skill

1. **Identify the communication type** from the user's request
2. **Load the appropriate guideline file** from the `examples/` directory:
   - `examples/incident-report.md` — For IT outage/failure/security incident reports
   - `examples/issue-escalation.md` — For escalation emails to management on IT issues
   - `examples/leadership-update.md` — For executive-level IT leadership briefs
   - `examples/weekly-project-status.md` — For weekly IT project status updates
   - `examples/monthly-project-status.md` — For monthly IT project status reports
   - `examples/general-it-comms.md` — For anything else that doesn't match the above
3. **Follow the specific instructions** in that file for formatting, tone, content gathering, and output format
4. **Default output format**: Generate a `.docx` file for formal reports (incident reports, monthly status). Use the message compose tool or markdown for emails and short updates (escalations, weekly status).

## General principles for all IT communications

- **Audience-aware**: Always consider whether the reader is technical (IT team), semi-technical (operations/management), or non-technical (senior leadership). Adjust jargon accordingly.
- **Manufacturing context**: IT services in manufacturing directly impact production. Always connect IT issues to business/production impact — downtime hours, units lost, delivery risk.
- **Active voice, clear and concise**: Put the most important information first. Use active voice. Avoid filler.
- **Data-driven**: Include metrics, timestamps, SLAs, KPIs wherever possible.
- **Action-oriented**: Every communication should make clear what happened, what's being done, and what decisions are needed.

## Keywords

IT incident report, IT escalation, IT leadership update, IT weekly status, IT monthly status, IT project update, system outage, IT postmortem, infra update, IT comms, vendor escalation, IT management update, production downtime IT, MES outage, ERP downtime, SCADA failure
