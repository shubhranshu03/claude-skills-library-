# Weekly Report Writer

## Purpose

Synthesize a week's worth of tasks, metrics, and updates into a concise, professional weekly status report for managers or stakeholders.

## When to Use

Use this skill when the user asks Claude to:

- Write a weekly status report for their manager
- Summarize a team's weekly progress for stakeholders
- Draft an "end of week" update email
- Compile a list of accomplishments and blockers
- Format messy notes into a professional weekly update

## Inputs

- Raw list of tasks completed this week
- Metrics or key results (optional)
- In-progress tasks for next week
- Blockers or issues requiring attention (optional)
- Audience (e.g., direct manager, executive team, client)
- Tone (optional, default: professional and concise)

## Workflow

1. Review the raw inputs to understand the week's overall trajectory.
2. Group completed tasks by project or strategic objective, rather than a chronological list.
3. Highlight the most significant accomplishment (the "Win of the Week") at the top.
4. Summarize the completed work concisely — focus on the *impact* or *result* of the task, not just the activity.
5. List the priorities for the upcoming week.
6. Clearly state any blockers, specifying exactly what help or decision is needed.
7. Format for skimmability (bullet points, bold text for key terms).
8. Review against the intended audience: remove unnecessary technical jargon if sending to non-technical stakeholders.

## Rules

- Focus on outcomes over activities (e.g., "Shipped new checkout flow, increasing conversion 2%" instead of "Worked on checkout flow").
- Be concise; managers skim weekly reports.
- Blockers must be actionable (e.g., "Blocked on X, need approval from Y").
- Do not invent progress or tasks.

## Output

Return a formatted Weekly Report in Markdown, including:
- Top Highlight / TL;DR
- Completed This Week (grouped by project)
- Priorities for Next Week
- Blockers & Needs
