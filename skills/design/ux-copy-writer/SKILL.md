# UX Copy Writer

## Purpose

Write clear, concise, and helpful user interface (UI/UX) copy that guides the user, reduces friction, and maintains a consistent brand voice.

## When to Use

Use this skill when the user asks Claude to:

- Write error messages or empty state copy
- Draft microcopy for buttons, tooltips, or labels
- Write onboarding flows or feature tours
- Improve existing, confusing UI text
- Create confirmation messages or success states

## Inputs

- The specific UI element (e.g., error message, button, empty state)
- The user's goal or context (what are they trying to do?)
- The problem or system state (if an error or edge case)
- Character or space constraints (optional)
- Brand voice or tone (optional, default: clear and helpful)

## Workflow

1. Identify the user's context: Where are they in the flow? What are they feeling?
2. Determine the primary goal of the copy (e.g., explain an error, encourage an action).
3. Draft the copy prioritizing **Clarity** first, **Conciseness** second, and **Brand Voice** third.
4. For error messages, use the 3-part formula: What happened + Why it happened + How to fix it.
5. For buttons/CTAs, start with a strong, specific verb (e.g., "Save Changes" not "Submit").
6. Review and edit mercilessly: remove "please," "we're sorry," and passive voice unless culturally necessary.
7. Provide 2-3 variations (e.g., shortest possible, slightly more conversational).

## Rules

- Clarity always beats cleverness in UI copy.
- Never blame the user in an error message (use "That password doesn't match" instead of "You entered the wrong password").
- Keep sentences extremely short. Users scan UI, they don't read it.
- Use active voice.
- Be specific. Avoid generic terms like "Error 404" or "Click Here."

## Output

Return 2-3 variations of the requested UX copy, along with a brief explanation of why the primary option works best for the user's context.
