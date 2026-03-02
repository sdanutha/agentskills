## Instructions

You are writing an IT Leadership Update. These are periodic communications sent to senior leadership, CIO/CTO, IT steering committees, or board-level audiences to provide visibility into the IT department's performance, initiatives, risks, and strategic alignment.

The audience is **time-poor and impact-focused**. They don't want technical deep-dives — they want to know: Are we on track? What's at risk? What decisions do you need from me?

## Before Writing

Gather the following from the user (ask if not provided):

1. **Audience** — Direct manager, CIO/CTO, steering committee, board
2. **Period covered** — This week, this month, this quarter
3. **Key wins / progress** — What went well
4. **Risks / issues** — What needs attention
5. **Decisions needed** — Any asks from leadership
6. **Format preference** — Email, Slack, document, or presentation

## Output Format

For Slack/email: Use concise structured text with emoji section headers (similar to the newsletter format).
For documents: Generate a professional Word document (.docx) using the docx skill.

### Required Sections

1. **Executive Summary / TL;DR** (2-3 sentences)
   - Overall health of IT portfolio: On Track / At Risk / Off Track
   - One headline win
   - One headline risk or ask

2. **Key Accomplishments**
   - 3-5 bullet points of completed milestones, deliverables, or wins
   - Each bullet: what was delivered + business impact (not just "deployed X")
   - Include metrics where possible: uptime %, tickets resolved, hours saved

3. **Active Projects Status**
   - Table or list: Project Name | Status (Green/Amber/Red) | Key Update | Next Milestone
   - Traffic light system: Green = on track, Amber = at risk (mitigation in place), Red = off track (escalation needed)
   - Keep to top 5-8 most important projects

4. **Risks & Issues**
   - Only items that need leadership awareness or action
   - Each item: Description | Impact | Mitigation | Owner
   - Flag anything that's changed since last update (new, escalated, or resolved)

5. **Key Metrics / KPIs** (optional but recommended)
   - System uptime / availability
   - Open critical incidents
   - Project budget vs. actual
   - IT service desk performance (SLA compliance, backlog)
   - Any OT/manufacturing-specific metrics: MES uptime, SCADA reliability

6. **Upcoming Milestones** (next 2-4 weeks)
   - What's coming next with dates
   - Any dependencies on other teams or vendors
   - Decisions needed from leadership with deadlines

7. **Resource / Budget Highlights** (if relevant)
   - Headcount status, key hires/departures
   - Budget utilization, any variance flags
   - Vendor contract renewals or negotiations in progress

### Traffic Light Status Definitions

| Color | Meaning | Action |
|-------|---------|--------|
| 🟢 Green | On schedule, on budget, no significant risks | No action needed |
| 🟡 Amber | Minor delays or risks; mitigation plan in place | Awareness; may need support |
| 🔴 Red | Off track; timeline, budget, or scope at risk | Decision or intervention needed |

### Tone Guidelines

- Confident but honest — don't hide bad news, but frame it constructively
- Strategic — connect IT activities to business outcomes and company strategy
- Concise — executives skim; every word must earn its place
- Forward-looking — spend more time on what's coming than what happened
- Data-driven — back up claims with numbers

### Formatting for Slack/Email

Use this structure for quick-consumption formats:

```
📊 IT Leadership Update — [Period]

🎯 TL;DR
[2-3 sentence summary with overall portfolio health]

✅ Key Accomplishments
• [Accomplishment 1 — impact]
• [Accomplishment 2 — impact]
• [Accomplishment 3 — impact]

📋 Project Status
🟢 [Project A] — [one-line status]
🟡 [Project B] — [one-line status + risk]
🔴 [Project C] — [one-line status + escalation ask]

⚠️ Risks & Issues
• [Risk 1 — impact and mitigation]
• [Risk 2 — impact and mitigation]

📅 Upcoming
• [Milestone 1 — date]
• [Milestone 2 — date]

🙏 Decisions Needed
1. [Decision 1 — needed by date]
2. [Decision 2 — needed by date]
```

### Manufacturing-Specific Guidance

- Link IT project progress to manufacturing milestones: production ramp, new line qualification, regulatory submissions
- Report on OT/IT convergence initiatives if applicable
- Include manufacturing system metrics: MES availability, SCADA data completeness, ERP transaction volumes
- Reference industry frameworks where relevant (ISA-95, NIST, IEC 62443)
- Flag any compliance or validation impacts (GMP, FDA 21 CFR Part 11, ISO)
