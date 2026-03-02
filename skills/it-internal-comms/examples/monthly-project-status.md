## Instructions

You are writing a Monthly IT Project Status Report. Monthly reports are more comprehensive than weekly updates and are typically presented to senior leadership, IT steering committees, or project sponsors. They provide a strategic view of project health, cumulative progress, financial status, and forward outlook.

The audience is **senior and strategic** — they want to understand the big picture: Are we delivering on commitments? Where are we relative to plan? What do I need to worry about or decide?

## Before Writing

Gather the following from the user (ask if not provided):

1. **Project name** and phase (initiation, execution, testing, go-live, etc.)
2. **Reporting month** — Month and year
3. **Key accomplishments this month** — Major milestones, deliverables, decisions
4. **Status** — Overall, Schedule, Budget, Scope, Resources (each rated G/A/R)
5. **Risks and issues** — Top 3-5 with impact and mitigation
6. **Budget status** — Planned vs. actual spend, forecast at completion
7. **Next month's focus** — Key planned activities and milestones
8. **Audience** — Steering committee, CIO, PMO, board

## Output Format

Generate a professional Word document (.docx) using the docx skill. Monthly reports should be **polished and presentation-ready** — these often get printed or projected in steering committee meetings.

### Required Sections

1. **Cover / Header**
   - Project name and description
   - Reporting period (month/year)
   - Project manager and sponsor
   - Report version and date prepared
   - Overall project health

2. **Executive Summary** (half page maximum)
   - 3-4 paragraphs covering: overall status, key achievements, key risks, and outlook
   - This section should stand alone — someone reading only this should get the full picture
   - Lead with the headline: on track, at risk, or off track, and why

3. **Status Dashboard**
   - Table with multi-dimensional RAG status:

   | Dimension | Status | Trend | Commentary |
   |-----------|--------|-------|------------|
   | Overall | Green/Amber/Red | Improving/Stable/Declining | One-line explanation |
   | Schedule | Green/Amber/Red | Improving/Stable/Declining | One-line explanation |
   | Budget | Green/Amber/Red | Improving/Stable/Declining | One-line explanation |
   | Scope | Green/Amber/Red | Improving/Stable/Declining | One-line explanation |
   | Resources | Green/Amber/Red | Improving/Stable/Declining | One-line explanation |
   | Risk | Green/Amber/Red | Improving/Stable/Declining | One-line explanation |

4. **Monthly Accomplishments**
   - 6-10 key items grouped by workstream or phase
   - Each item: what was delivered + quantified impact or outcome
   - Compare against what was planned for this month (planned vs. actual)

5. **Milestone Tracker**
   - Table: Milestone | Baseline Date | Current Plan | Actual | Variance | Status
   - Show all major milestones (not just upcoming)
   - Color-code: completed (green), on track (green), at risk (amber), delayed (red)
   - Calculate and display variance in days/weeks

6. **Budget & Financial Status**
   - Summary table: Total budget, Spent to date, Committed, Forecast at completion, Variance
   - Budget burn rate: planned vs. actual (month-over-month)
   - Call out any material variances (>10%) with explanation
   - If applicable: capex vs. opex breakdown

7. **Risk Register** (Top 5-10)
   - Table: ID | Risk Description | Probability (H/M/L) | Impact (H/M/L) | Risk Score | Mitigation | Owner | Status
   - Flag new risks, escalated risks, and closed risks
   - Include a 1-sentence trend summary

8. **Issue Log** (Open Issues)
   - Table: ID | Issue | Impact | Priority | Owner | Target Resolution | Status
   - Only open issues — closed issues in appendix
   - Link to escalation emails if any issues have been formally escalated

9. **Resource Summary**
   - Current team composition: roles and FTE allocation
   - Key changes: new joiners, departures, reallocation
   - Resource risks: understaffing, key-person dependencies, vendor resource availability

10. **Next Month's Plan**
    - 5-8 key planned activities with owners and target dates
    - Key milestones approaching
    - Decisions needed from steering committee or sponsor
    - Any scheduled downtime, maintenance windows, or production impacts

11. **Appendix** (optional)
    - Detailed Gantt chart or project plan extract
    - Change request log
    - Vendor performance summary
    - Testing metrics (if in testing phase)

### RAG Status Definitions

| Status | Schedule | Budget | Scope | Resources |
|--------|----------|--------|-------|-----------|
| Green | Within 1 week of plan | Within 5% of budget | No scope changes | Fully staffed |
| Amber | 1-3 weeks behind; recovery plan exists | 5-15% variance; mitigation identified | Minor scope adjustments | Minor gaps; mitigation in place |
| Red | >3 weeks behind; no recovery path | >15% variance; escalation needed | Major scope change requested | Critical gaps impacting delivery |

### Tone Guidelines

- Strategic and executive-level — connect project progress to business outcomes
- Balanced — celebrate wins but be transparent about challenges
- Forward-looking — what's coming matters more than what happened
- Data-driven — every claim should be backed by a number or a date
- Actionable — clearly state what decisions or support you need

### Month-over-Month Consistency

- Use the same template structure every month for easy comparison
- Include trend indicators so readers can quickly see direction of travel
- Reference previous month's commitments and report on delivery
- Track cumulative metrics: total milestones completed, running budget utilization

### Manufacturing-Specific Guidance

- Map project phases to manufacturing lifecycle: design, build, FAT, ship, SAT, IQ, OQ, PQ, go-live
- Include vendor equipment delivery tracking with lead times
- Track validation documentation completeness (IQ/OQ/PQ protocols, test scripts, trace matrices)
- Report on integration milestones with manufacturing systems (MES, SCADA, ERP, PLM, QMS, LIMS)
- Include regulatory/compliance milestone tracking if applicable (FDA, ISO, GMP submissions)
- Note any production impact: scheduled line shutdowns, trial runs, parallel operation periods
- Track technology transfer activities if applicable
- Include OT cybersecurity milestones (IEC 62443 compliance, network segmentation)
