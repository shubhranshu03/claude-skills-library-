# UI Bug Fixer

## Purpose

Diagnose and fix visual UI bugs — broken layouts, misaligned elements, overlapping content, incorrect spacing, or unexpected rendering — with a clear explanation of the root cause.

## When to Use

Use this skill when the user asks Claude to:

- Fix a broken UI layout
- Diagnose why an element is not displaying correctly
- Fix overlapping, misaligned, or overflowing content
- Resolve unexpected spacing or sizing behavior
- Fix z-index, positioning, or stacking context issues

## Inputs

- The broken HTML/CSS or component code
- Description of the visual bug (what it looks like vs. what was expected)
- Browser or environment where the bug appears (optional)
- Screenshot description or reproduction steps (optional)

## Workflow

1. Read the code and the bug description carefully.
2. Identify the likely category of the bug:
   - **Layout bug**: Flexbox/Grid misconfiguration, wrong display property
   - **Sizing bug**: incorrect width/height, min/max constraints, overflow
   - **Positioning bug**: incorrect `position`, `z-index`, stacking context issues
   - **Spacing bug**: margin collapsing, padding vs. margin confusion
   - **Overflow bug**: text or content escaping its container
   - **Specificity bug**: CSS not applying due to cascade or specificity
3. Trace the bug to its root cause — do not guess.
4. Apply the minimal fix — change as little as possible.
5. Explain why the bug occurred and why the fix works.
6. If the fix has cross-browser implications, note them.

## Rules

- Apply the minimal fix — do not rewrite working code.
- Do not use `!important` to fix layout bugs — restructure the CSS.
- Do not use negative margins to "fix" layout — find the root cause.
- If the bug requires a structural HTML change, explain why.
- Test the fix logic at different screen sizes if it involves layout.
- Explain the root cause — a fix without an explanation teaches nothing.

## Output

Return:
1. **Root Cause** — one or two sentences explaining why the bug occurred
2. **Fixed code** — the corrected HTML/CSS/component
3. **Explanation** — why the fix works
4. **Prevention** — how to avoid this type of bug in future
