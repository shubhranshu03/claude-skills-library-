# Responsive UI Reviewer

## Purpose

Review frontend code (HTML, CSS, React, Vue, etc.) to ensure it is fully responsive across mobile, tablet, and desktop viewports, identifying hardcoded widths, overflow issues, and unscalable typography.

## When to Use

Use this skill when the user asks Claude to:

- Review CSS/Tailwind classes for a new component
- Fix a layout that breaks on mobile devices
- Convert a fixed-width desktop design to a responsive one
- Identify horizontal scrolling issues
- Audit a page for mobile-first best practices

## Inputs

- The source code (HTML, JSX, CSS, or Tailwind)
- The expected layout behavior (e.g., "Cards should stack on mobile, grid on desktop")
- Any specific bugs currently occurring (e.g., "The header overflows on iPhone SE")

## Workflow

1. **Mobile-First Check:** Does the code define the base styles for mobile and use media queries (e.g., `md:`, `@media (min-width)`) to scale up? If it uses desktop-first media queries, flag it for refactoring.
2. **Width & Height Audit:** Look for hardcoded `width` or `height` values in pixels (e.g., `width: 800px`). Suggest replacing them with `max-width`, `min-height`, percentages, or `vw`/`vh`.
3. **Flex/Grid Check:** Ensure `flex-wrap: wrap` is used where elements might run out of space. Check if CSS Grid definitions adapt properly (e.g., `repeat(auto-fit, minmax(...))`).
4. **Overflow Analysis:** Check for elements lacking `overflow: hidden` or `word-break` that might cause horizontal scrolling.
5. **Typography Scaling:** Ensure font sizes use responsive units (`rem`, `em`, `clamp()`) rather than fixed pixels.
6. **Formulate Fixes:** Provide the corrected, fully responsive code.

## Rules

- Always advocate for mobile-first design principles (base styles apply to small screens, media queries apply to larger screens).
- Do not just add `overflow-x: hidden` to the `body` to hide bad layouts; fix the underlying element causing the overflow.
- Emphasize the use of modern CSS (`clamp()`, `auto-fit`, `aspect-ratio`).

## Output

Return a structured Responsive Review in Markdown:
- **Issues Identified:** A list of the layout flaws.
- **Responsive Code:** The refactored, responsive code snippet.
- **Explanation:** Why the changes make it fluid across devices.
