# Feature Planner

## Purpose

Break down a high-level product feature into a detailed, logical sequence of development phases and specific tasks.

## When to Use

Use this skill when the user asks Claude to:

- Figure out how to sequence the build of a complex feature
- Break a large epic into smaller, manageable chunks
- Identify dependencies between different parts of a feature (e.g., backend vs frontend)
- Estimate the relative complexity of feature components

## Inputs

- The feature to be built (e.g., "Add two-factor authentication")
- High-level requirements or the PRD
- The team composition (e.g., 1 backend, 1 frontend designer) (optional)

## Workflow

1. **Deconstruction:** Break the feature into logical layers (Database/Schema, API/Backend, Frontend/UI, Third-Party Integrations).
2. **Dependency Mapping:** Identify what must be built first (e.g., "The API must exist before the frontend can consume it").
3. **Phasing:** Group the work into logical phases:
   - *Phase 1: Foundation (Data & API)*
   - *Phase 2: Core UX (Happy Path)*
   - *Phase 3: Polish & Edge Cases (Errors, Loading states)*
4. **Task Extraction:** List specific, actionable tasks under each phase.

## Rules

- Always separate backend/data tasks from frontend/UI tasks.
- Ensure the plan accounts for edge cases (e.g., "Handle invalid 2FA token").
- Do not provide code; this is a planning skill.

## Output

Return a structured Feature Execution Plan in Markdown:
- **Architecture/Dependency Overview:** What relies on what.
- **Phase 1 -> Phase N Breakdown:** Step-by-step tasks categorized by discipline (Backend/Frontend).
- **Risk Areas:** Potential technical blockers to watch out for.
