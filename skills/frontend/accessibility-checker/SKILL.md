# Accessibility Checker

## Purpose

Review a component or page for accessibility issues and provide concrete fixes — making the UI usable by people with disabilities and compliant with WCAG 2.1 AA standards.

## When to Use

Use this skill when the user asks Claude to:

- Audit a component or page for accessibility issues
- Fix a specific accessibility problem (keyboard navigation, screen reader support, color contrast)
- Add ARIA attributes to a component
- Make a custom interactive element (dropdown, modal, tab panel) fully accessible
- Check compliance with WCAG 2.1 AA

## Inputs

- The HTML, JSX, or component code to audit
- Specific accessibility concern (optional)
- Target compliance level: WCAG AA or AAA (optional, default: AA)

## Workflow

1. Read the code and identify all interactive elements, images, forms, and dynamic content.
2. Check against the most critical WCAG 2.1 AA criteria:
   - **Perceivable**: alt text, color contrast, text alternatives, no information conveyed by color alone
   - **Operable**: keyboard navigability, focus management, no keyboard traps, skip links
   - **Understandable**: form labels, error messages, consistent navigation
   - **Robust**: valid HTML, correct ARIA roles and attributes
3. Prioritize issues by severity:
   - Critical: blocks users with disabilities entirely
   - Serious: significantly impairs usability
   - Moderate: creates difficulty but workaround exists
   - Minor: best practice, not a blocker
4. For each issue, provide the corrected code — not just a description of the problem.
5. Explain why each fix matters.

## Rules

- Do not just add ARIA attributes — fix the underlying HTML structure first where possible.
- Never use `aria-label` to patch bad structure — restructure the HTML.
- All interactive elements must be reachable and operable via keyboard.
- All images must have descriptive `alt` text (or `alt=""` if decorative).
- Do not use `tabindex` values greater than 0.
- Form inputs must have associated `<label>` elements (not just `placeholder`).
- Focus must be visible at all times — do not remove `:focus` outlines without a visible replacement.
- Color contrast must meet 4.5:1 for normal text, 3:1 for large text (WCAG AA).

## Output

Return:
1. **Issues found** — organized by severity (Critical → Minor)
2. **Fixed code** — corrected HTML/JSX for each issue
3. **Explanation** — one sentence per fix explaining why it matters
