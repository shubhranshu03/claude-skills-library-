# Responsive Design Helper

## Purpose

Make a component or layout fully responsive — adapting correctly across mobile, tablet, and desktop breakpoints without breaking the design.

## When to Use

Use this skill when the user asks Claude to:

- Make an existing layout responsive
- Add mobile breakpoints to a component or page
- Fix a layout that breaks on small screens
- Design a mobile-first CSS structure
- Implement fluid typography or spacing

## Inputs

- Existing HTML/CSS or component code
- Target breakpoints (optional, default: mobile 375px, tablet 768px, desktop 1280px)
- Problem description if fixing a broken layout (optional)
- Framework: plain CSS, Tailwind, CSS Modules (optional)

## Workflow

1. Understand the current layout and identify which elements break on smaller screens.
2. Identify the correct responsive strategy:
   - **Mobile-first**: write base styles for mobile, use `min-width` breakpoints to scale up
   - **Desktop-first**: write base styles for desktop, use `max-width` breakpoints to scale down
   - Default to mobile-first unless the existing code is desktop-first
3. Identify all elements that need to change across breakpoints (layout, font sizes, spacing, visibility).
4. Define or use the standard breakpoints.
5. Apply responsive changes:
   - Layout shifts (e.g., columns → stacked on mobile)
   - Font size adjustments using `clamp()` or breakpoints
   - Spacing adjustments
   - Hidden/visible elements per breakpoint
6. Test the logic mentally at each breakpoint.
7. Return the updated CSS with clear breakpoint comments.

## Rules

- Always use mobile-first approach (`min-width` media queries) unless overriding existing desktop-first CSS.
- Never use fixed pixel widths for fluid containers — use `%`, `fr`, `max-width`, or `clamp()`.
- Use `clamp()` for fluid typography where appropriate.
- Do not use `!important` to fix responsive issues — restructure the CSS.
- Add a comment above each media query stating what it targets.
- Do not hide content on mobile without a good reason — adapt, don't hide.

## Output

Return the updated CSS (or component) with:
- Base (mobile) styles clearly separated
- Each breakpoint in a labeled `@media` block
- A brief comment at the top explaining the responsive strategy used
