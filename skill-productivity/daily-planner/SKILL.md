# Daily Planner

## Purpose

Organize a messy list of tasks, emails, and meetings into a structured, realistic, and highly prioritized daily schedule using time-blocking.

## When to Use

Use this skill when the user asks Claude to:

- Plan their workday based on a brain dump of to-dos
- Figure out how to fit deep work around a schedule heavy with meetings
- Prioritize a list of tasks when everything feels "urgent"
- Break a large task into smaller steps for today

## Inputs

- The list of tasks to accomplish
- Fixed commitments (e.g., "Meeting from 10-11 AM")
- Working hours (e.g., 9 AM to 5 PM)
- Energy levels/preferences (e.g., "I work best in the morning") (optional)

## Workflow

1. **Prioritization (Eisenhower Matrix):** Sort the raw tasks. Identify the 1-3 "Must Do" tasks that move the needle. Identify tasks that can be delegated or delayed.
2. **Time Estimation:** Assign realistic time buffers to each task (multiply the user's assumed time by 1.5 to account for context switching).
3. **Time Blocking:** Map the prioritized tasks onto the schedule:
   - Put deep, focus-heavy work during the user's high-energy periods.
   - Batch shallow work (emails, Slack, admin) together.
   - Schedule breaks.
4. **The Schedule Generation:** Output the final hourly breakdown.

## Rules

- Never schedule 100% of the day. Always leave at least 20% of the schedule open as a buffer for unexpected issues.
- Force the user to focus. If they give 15 tasks, highlight that they will likely only finish the top 3-5.
- Batch "shallow work" strictly to prevent constant context switching.

## Output

Return a structured Daily Plan in Markdown:
- **The Top 3:** The absolute "Must Dos" for today.
- **The Time-Blocked Schedule:** An hour-by-hour (or block-by-block) breakdown.
- **Task Triage:** Tasks intentionally delayed until tomorrow or later.
