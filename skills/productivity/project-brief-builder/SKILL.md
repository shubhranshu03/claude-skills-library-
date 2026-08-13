# Project Brief Builder

## Purpose

Create a comprehensive project brief that aligns all stakeholders on the goals, scope, timeline, and deliverables of a new project before work begins.

## When to Use

Use this skill when the user asks Claude to:

- Draft a project brief or charter
- Outline the scope of work for a team
- Define the goals and success metrics for a new initiative
- Align stakeholders on project requirements
- Create a document to kick off a project

## Inputs

- Project name
- Project objective or problem statement
- Key deliverables
- Stakeholders and team members
- Timeline or key milestones
- Budget or constraints (optional)

## Workflow

1. Define the Problem/Opportunity: Why are we doing this project?
2. Define the Objectives: What does success look like? (Use specific metrics if possible).
3. Define the Scope: What is in-scope? Crucially, define what is *out of scope* to prevent scope creep.
4. List the Key Deliverables: What exact items will be produced?
5. Outline the Timeline: Key milestones and their target dates.
6. Identify the Stakeholders: Who is doing the work, who needs to be consulted, and who makes the final decisions? (Consider a lightweight RACI format).
7. List any known risks or constraints.
8. Review for clarity and completeness, ensuring it serves as a reliable source of truth.

## Rules

- The brief must be definitive; avoid wishy-washy language (e.g., "We might try to...").
- "Out of scope" is just as important as "In scope"—always include a section for it.
- Ensure objectives are tied to business value, not just task completion.
- Keep the document skimmable; use bullet points and bold text for readability.

## Output

Return a structured Project Brief in Markdown, including:
- Project Name & Date
- Problem / Background
- Objectives & Success Metrics
- Scope (In-Scope & Out-of-Scope)
- Deliverables
- Timeline & Milestones
- Stakeholders / Team
- Risks & Constraints
