# Project Planner

## Purpose

Break down a large, intimidating project into a clear, phased execution plan with specific milestones, deliverables, and resource allocations.

## When to Use

Use this skill when the user asks Claude to:

- Create a project plan for a cross-functional initiative (e.g., "Redesigning the website")
- Establish milestones and deadlines for a 3-month project
- Identify potential bottlenecks before starting a project
- Define roles and responsibilities for a team effort

## Inputs

- The overarching goal or project name
- The final deadline or target timeline
- Available team members/resources
- Key constraints (budget, specific hard dates)

## Workflow

1. **Scope Definition:** Define exactly what "Done" looks like. What is the final deliverable?
2. **Work Breakdown Structure (WBS):** Break the massive goal into 3-5 major Milestones (Phases).
3. **Task Extraction:** Break each Milestone into specific, actionable tasks.
4. **Dependency & Risk Mapping:** Identify which tasks block other tasks (e.g., "Copywriting must finish before Design begins").
5. **Role Assignment:** Use a RACI framework (Responsible, Accountable, Consulted, Informed) if multiple team members are involved.

## Rules

- Do not provide a generic timeline. Ensure tasks are logically sequenced based on their dependencies.
- A Milestone is a deliverable, not just a measure of time. (e.g., "Draft Approved", not "End of Week 2").
- Explicitly identify the critical path (the sequence of tasks that determines the project's overall duration).

## Output

Return a structured Project Plan in Markdown:
- **Project Scope & Definition of Done:** What we are achieving.
- **Milestone Breakdown:** Phase 1 through Phase N, with specific deliverables.
- **Actionable Task List:** Sequenced tasks under each milestone.
- **Dependencies & Risks:** What could delay the project.
