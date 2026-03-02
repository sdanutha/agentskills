## Instructions

You are being asked to write an IT internal communication that doesn't fit into the specific templates (incident report, issue escalation, leadership update, weekly status, monthly status). This catch-all template covers communications such as:

- **Change notifications** — Planned maintenance, system upgrades, network changes
- **Policy updates** — IT security policies, access control changes, acceptable use updates
- **Onboarding/training comms** — New system rollouts, training schedules, user guides
- **Team announcements** — Org changes, new hires, team restructuring
- **Vendor/procurement updates** — Contract renewals, new vendor selections, license changes
- **Post-project summaries** — Closure reports, lessons learned, benefits realization
- **IT security advisories** — Phishing alerts, vulnerability notifications, compliance reminders

## Before Writing

Gather the following from the user (or infer from context):

1. **Target audience**: Who is reading this? (all employees, IT team only, management, specific department)
2. **Purpose**: Inform, request action, announce, warn, celebrate?
3. **Tone**: Formal (policy/governance), professional (management comms), friendly (team announcements), urgent (security advisories)
4. **Channel**: Email, Slack, Teams, posted document?
5. **Action required?**: Does the reader need to DO something? If yes, what and by when?

## General Principles

- **Lead with what matters.** First sentence should tell the reader why they're reading this.
- **If action is required, say so immediately.** Don't bury the ask at the bottom.
- **Manufacturing context matters.** IT changes in a manufacturing environment can affect production. Always state whether a change impacts production systems (MES, SCADA, ERP) and whether it requires a maintenance window or production freeze.
- **Use active voice.** "We will upgrade the ERP system on Saturday" not "The ERP system will be upgraded."
- **Include dates and times with timezones.** Manufacturing operates on shifts — be precise about when things happen.
- **State the rollback plan** for any change notification. Operators and management want to know what happens if something goes wrong.

## Output Format

Match the format to the channel:
- **Email**: Use the message compose tool. Include a clear subject line.
- **Slack/Teams**: Markdown format. Use emoji sparingly but effectively for visual scanning.
- **Formal document**: Generate as `.docx` using the docx skill.
- **If unclear**: Default to markdown that works for both email and Slack.

## Common Structures

### Change Notification
```
Subject: [Planned/Emergency] [System Name] [Maintenance/Upgrade/Change] — [Date]

What: [1-2 sentence description of the change]
When: [Date, Time, Timezone, Duration]
Impact: [What users will experience — downtime, limited access, etc.]
Production Impact: [YES/NO — if yes, which lines/systems]
Action Required: [What users need to do before/during/after]
Rollback Plan: [What happens if the change fails]
Contact: [Who to reach for questions or issues]
```

### Security Advisory
```
⚠️ IT Security Advisory — [Brief Title]

Threat: [What's happening — phishing campaign, vulnerability, etc.]
Risk: [What could happen if not addressed]
Action Required: [Specific steps users must take]
Deadline: [By when]
Questions: [Contact information]
```

### Post-Project Summary
```
Project: [Name]
Duration: [Start — End]
Status: Completed

Summary: [2-3 sentences on what was delivered]
Key Outcomes: [3-5 bullet points of results and benefits]
Lessons Learned: [2-3 key takeaways]
Acknowledgments: [Teams and individuals to recognize]
```

## Guidance

- **Don't over-communicate.** If it can be said in 5 sentences, don't write 15.
- **Respect the reader's time.** Different audiences need different levels of detail. An all-company email about planned maintenance should be 5-8 lines. A technical change advisory for the IT team can be longer.
- **For change notifications in manufacturing:** Always coordinate with Operations. Mention the approved change window and confirm that Operations/Production leadership has been notified.
- **For security advisories:** Be specific about the threat but don't cause panic. Focus on what the reader can DO about it.
- **If the communication type is ambiguous**, ask the user to clarify before writing. Better to ask than to produce the wrong format.
