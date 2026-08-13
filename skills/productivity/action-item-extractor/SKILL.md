# Action Item Extractor

## Purpose

Scan meeting transcripts, emails, or project docs to identify specific tasks, assignees, and deadlines, formatting them into a clear, trackable list.

## When to Use

Use this skill when the user asks Claude to:

- Find all the action items in a meeting transcript
- Extract tasks from a long email thread
- Identify "next steps" from a project planning document
- Assign responsibilities based on a conversation
- Create a to-do list from unstructured text

## Inputs

- The source text (transcript, email, notes)
- Specific people involved (optional)
- Required output format (e.g., Markdown table, task list) (optional, default: Markdown table)

## Workflow

1. Read the source text carefully, looking for commitments, requests, and forward-looking statements (e.g., "I will...", "Can you...", "We need to...").
2. Extract each distinct task.
3. Identify the Assignee for each task. If it's unclear, label it as [Unassigned].
4. Identify the Deadline for each task. If it's unclear, label it as [TBD].
5. Provide context for the task if it's not obvious from the action itself (e.g., instead of "Send email", use "Send email to client X regarding proposal Y").
6. Group tasks by Assignee if requested, or present them as a unified list.
7. Review to ensure no implicit tasks were missed (e.g., "Let's review this next week" implies a task to schedule a review).

## Rules

- Do not include general discussion points or decisions — only actionable tasks.
- If a task is vague, extract the best interpretation and add a note that it requires clarification.
- Be specific about what needs to be done.
- Never invent deadlines or assignees; use only what is in the text.

## Output

Return a structured list of Action Items in a Markdown table with columns:
- Task Description
- Assignee
- Deadline
- Context/Notes
