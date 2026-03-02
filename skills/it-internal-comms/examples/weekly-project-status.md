## Instructions

You are writing a Weekly IT Project Status Report. These are sent every week to project stakeholders — typically the project sponsor, steering committee, functional leads, and team members — to provide a snapshot of project health, progress, and upcoming activities.

The report should be **scannable in under 2 minutes**. Stakeholders should immediately know: Is the project on track? What happened this week? What's coming next? Are there any blockers?

## Before Writing

Gather the following from the user (ask if not provided):

1. **Project name** and brief description (if first report)
2. **Reporting period** — Week of [date] to [date]
3. **What was accomplished this week?** — Tasks completed, milestones hit, deliverables
4. **What's planned for next week?** — Upcoming tasks and milestones
5. **Any blockers or risks?** — Issues that need attention or decisions
6. **Overall status** — Green / Amber / Red
7. **Audience** — Project team, management, steering committee

## Output Format

For Slack/email: Use structured text format (see template below).
For formal reporting: Generate a Word document (.docx) using the docx skill.

### Required Sections

1. **Project Header**
   - Project name
   - Report date / week number
   - Project manager
   - Overall status: 🟢 / 🟡 / 🔴 with one-line explanation

2. **Status Summary** (3-5 sentences)
   - What was the focus this week
   - Key achievement or progress highlight
   - Any status changes from last week (and why)

3. **This Week's Accomplishments**
   - 4-8 bullet points of completed items
   - Focus on deliverables and outcomes, not activities
   - Include relevant metrics: test cases passed, % complete, hours, etc.

4. **Next Week's Plan**
   - 4-8 bullet points of planned activities
   - Include owners for each item where appropriate
   - Flag any dependencies on other teams or vendors

5. **Risks & Issues**
   - Table: ID | Description | Impact | Severity (H/M/L) | Mitigation | Owner | Status
   - Only include open items (mark resolved items as closed and remove after 1 week)
   - New risks should be flagged as "NEW"
   - Escalated risks should reference the escalation

6. **Key Decisions Made / Needed**
   - Decisions made this week: what, by whom, impact
   - Decisions needed: what, from whom, by when

7. **Milestone Tracker** (compact view)
   - Table: Milestone | Planned Date | Revised Date | Status
   - Only show the next 4-6 milestones, not the full project plan
   - Highlight any date changes with the variance (e.g., "+2 weeks")

8. **Budget Snapshot** (optional, include if relevant)
   - Budget allocated vs. spent to date
   - Forecast at completion
   - Any variance flags

### Slack/Email Template

```
📋 Weekly Status: [Project Name]
📅 Week of [Date] | PM: [Name]
Status: 🟢 On Track / 🟡 At Risk / 🔴 Off Track

📝 Summary
[3-5 sentence overview]

✅ Completed This Week
• [Item 1]
• [Item 2]
• [Item 3]

📌 Planned Next Week
• [Item 1 — Owner]
• [Item 2 — Owner]
• [Item 3 — Owner]

⚠️ Risks & Blockers
• [Risk/Blocker 1 — Severity — Mitigation]
• [Risk/Blocker 2 — Severity — Mitigation]

🎯 Upcoming Milestones
• [Milestone 1] — [Date] — [Status]
• [Milestone 2] — [Date] — [Status]

🔑 Decisions Needed
1. [Decision — From whom — By when]
```

### Tone Guidelines

- Matter-of-fact and objective — this is a progress record
- Concise — each bullet should be 1-2 sentences maximum
- Specific — "Completed UAT for MES module 3 (42/42 test cases passed)" not "Testing progressed well"
- Consistent — use the same structure every week so readers can scan quickly
- Honest about status — if it's amber or red, explain why clearly

### Week-over-Week Consistency

- Use the same section order every week
- If status changed (e.g., green → amber), explicitly state why in the summary
- Track risk/issue IDs consistently across weeks
- Reference previous week's planned items and note what was/wasn't completed

### Manufacturing-Specific Guidance

- Reference manufacturing project phases: design, procurement, FAT, SAT, IQ, OQ, PQ, go-live
- Include vendor delivery tracking for equipment-dependent milestones
- Note any production impact of project activities (e.g., maintenance windows, line shutdowns)
- Track validation documentation status if applicable
- Reference integration points with manufacturing systems (MES, SCADA, ERP)
