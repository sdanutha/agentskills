## Instructions

You are writing an IT Incident Report for a manufacturing IT environment. Incident reports document system failures, outages, security events, or data loss that impacted IT services and/or production operations. The audience is typically senior leadership, IT management, operations management, and quality — people who need to understand what happened, what the impact was, and what's being done to prevent recurrence.

## Before Writing

Gather the following from the user (ask if not provided):

1. **What happened?** — Brief description of the incident
2. **When?** — Date, time, timezone, duration
3. **What was affected?** — Systems, services, production lines, users
4. **Severity** — SEV-1 (production down), SEV-2 (major degradation), SEV-3 (minor impact), SEV-4 (no immediate impact)
5. **Root cause** — If known; if not, state "under investigation"
6. **Current status** — Resolved, mitigated, ongoing
7. **Who needs to see this?** — Distribution list / audience

## Output Format

Generate a professional Word document (.docx) using the docx skill. The report should include:

### Required Sections

1. **Incident Summary Table**
   - Incident ID (format: INC-YYYY-MMDD-NNN)
   - Severity level with description
   - Date, time, timezone
   - Duration
   - Affected systems (list all: MES, ERP, SCADA, email, file shares, etc.)
   - Affected facilities / production lines
   - Report prepared by
   - Distribution list

2. **Executive Summary**
   - 2-3 paragraphs maximum
   - Lead with business impact (production hours lost, units affected)
   - Then explain what happened at a high level
   - State current status

3. **Timeline of Events**
   - Table format: Time (with timezone) | Event
   - Start from first alert through full resolution
   - Include: detection, escalation, diagnosis, repair, validation, restoration milestones
   - Be precise — every entry should have a specific time

4. **Root Cause Analysis**
   - Clear statement of the primary cause
   - Contributing factors as bullet points
   - Distinguish between technical root cause and process/organizational contributing factors

5. **Impact Assessment**
   - Table format covering: Production, IT Services, Data Integrity, Financial, Customer, Safety
   - Quantify wherever possible (hours, units, dollars, users)
   - For financial impact, include: lost production, overtime, vendor emergency costs, potential penalties

6. **IT Services Affected** (if multiple services impacted)
   - Table: Service | Impact Description | Downtime | Time Restored
   - Include all affected services, even those with minor impact

7. **Corrective & Preventive Actions**
   - Table: # | Action Item | Owner | Priority (Critical/High/Medium/Low) | Due Date
   - Separate immediate fixes from long-term preventive measures
   - Every action must have a single owner (person or team) and a specific due date
   - Priority should use color coding: Critical = red, High = orange, Medium = blue

8. **Lessons Learned**
   - 4-6 bullet points
   - Focus on systemic improvements, not blame
   - Connect to broader IT strategy where relevant (e.g., predictive maintenance, redundancy, DR planning)

9. **Sign-Off**
   - Table: Role | Name | Date
   - Include relevant stakeholders: IT Director, VP Operations, Quality Director, Plant Manager

### Formatting Guidelines

- Use a professional navy + accent color scheme
- Include header: "INCIDENT REPORT | CONFIDENTIAL"
- Include footer with document title and page numbers
- Alternate row shading in all tables for readability
- Use section divider lines between major sections
- Severity and priority labels should use color to convey urgency

### Tone

- Factual, precise, and objective — this is a record of events, not a narrative
- No blame language — focus on systems and processes, not individuals
- Use active voice: "The storage array failed" not "A failure was experienced by the storage array"
- Quantify everything: hours, dollars, units, percentages
- Connect IT events to production/business impact throughout

### Manufacturing-Specific Guidance

- Always map IT system failures to production impact (OEE, line downtime, yield, delivery)
- Reference manufacturing systems by name: MES, ERP, SCADA, PLM, QMS, LIMS
- Include safety assessment even if no safety incident occurred
- Note any regulatory or compliance implications (FDA, ISO, GMP if applicable)
- Address data integrity gaps (SCADA historian, batch records, quality data)
