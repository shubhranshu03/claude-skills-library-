# User Story Writer

## Purpose

Convert high-level requirements or feature ideas into standardized, actionable Agile user stories complete with clear acceptance criteria.

## When to Use

Use this skill when the user asks Claude to:

- Populate a Jira/Linear board for a new sprint
- Write acceptance criteria for a vaguely defined feature
- Ensure a feature is broken down into small, testable increments
- Standardize the format of existing, messy tasks

## Inputs

- The feature or requirement (e.g., "Users need to be able to reset their password")
- The target user type (e.g., Admin, Free User, System)
- Any specific technical or business rules (optional)

## Workflow

1. **Format the Core Story:** Use the standard Agile format: `As a [User Type], I want to [Action], so that [Value/Benefit]`.
2. **Define Acceptance Criteria:** Write clear, testable, binary (Pass/Fail) criteria.
3. **Given/When/Then (BDD format):** Structure complex criteria using Behavior-Driven Development format:
   - *Given* [initial context]
   - *When* [action occurs]
   - *Then* [expected outcome]
4. **Identify Out of Scope:** Explicitly state what is *not* included in this specific story to prevent scope creep.

## Rules

- Stories must focus on user value, not technical implementation (e.g., "I want to log in", not "I want an auth token stored in localStorage").
- Acceptance criteria must be testable. Avoid vague words like "fast", "good", or "easy".
- Break large stories (Epics) down into smaller stories if they contain too many acceptance criteria.

## Output

Return a structured User Story in Markdown:
- **Story Statement:** (As a... I want to... So that...)
- **Acceptance Criteria:** (Given/When/Then format)
- **Out of Scope:** (What we are intentionally ignoring for now)
