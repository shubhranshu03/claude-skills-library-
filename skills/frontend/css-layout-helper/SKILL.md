# CSS Layout Helper

## Purpose

Design and implement CSS layouts using Flexbox, CSS Grid, or both — choosing the right approach for the component structure and producing clean, maintainable CSS.

## When to Use

Use this skill when the user asks Claude to:

- Build a CSS layout for a component or page
- Choose between Flexbox and Grid for a specific layout problem
- Fix a broken or misaligned layout
- Explain how to center an element, create columns, or build a complex grid
- Convert a layout description into working CSS

## Inputs

- Layout description or goal (e.g., "3-column card grid, responsive")
- Target browsers or environments (optional, default: modern browsers)
- Existing HTML structure (optional)
- Framework context: plain CSS, CSS Modules, Tailwind, styled-components (optional)
- Responsive behavior expected (optional)

## Workflow

1. Understand the layout goal — what is the user trying to build?
2. Identify the appropriate layout method:
   - Use **Flexbox** for one-dimensional layouts (rows or columns)
   - Use **Grid** for two-dimensional layouts (rows and columns simultaneously)
   - Use both when the component calls for it
3. Identify responsive requirements — does this need to collapse on mobile?
4. Write the HTML structure if not provided (semantic, minimal nesting).
5. Write the CSS:
   - Start with the container properties
   - Define child/item behavior
   - Add responsive breakpoints with `@media` queries if needed
6. Verify the layout logic mentally — trace through how each element positions itself.
7. Add comments explaining non-obvious CSS decisions.
8. Return the HTML and CSS in separate labeled code blocks.

## Rules

- Prefer semantic HTML (use `<main>`, `<section>`, `<article>`, `<nav>` appropriately).
- Do not use `float` for layout — use Flexbox or Grid.
- Do not use fixed pixel widths for fluid layouts — use `%`, `fr`, `auto`, or `clamp()`.
- Add `box-sizing: border-box` when needed.
- Always include mobile-first responsive styles when the layout needs to adapt.
- Comment non-obvious layout decisions.
- Do not use `!important` unless fixing a very specific override issue.

## Output

Return two labeled code blocks:
1. `html` — the minimal semantic structure
2. `css` — the complete layout styles

If the user's context is a framework (Tailwind, CSS Modules), adapt the output accordingly.
