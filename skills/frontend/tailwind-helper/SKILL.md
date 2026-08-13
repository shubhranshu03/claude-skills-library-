# Tailwind Helper

## Purpose

Write clean, correct Tailwind CSS utility classes for a component or layout — following Tailwind best practices and avoiding common class mistakes.

## When to Use

Use this skill when the user asks Claude to:

- Build a component UI using Tailwind utility classes
- Convert existing CSS to Tailwind
- Fix broken or unexpected Tailwind styling
- Organize or clean up Tailwind class lists
- Implement responsive or dark mode variants with Tailwind

## Inputs

- Component or layout description
- Existing HTML or JSX to style (optional)
- Tailwind version (optional, default: v3)
- Dark mode requirement (optional)
- Responsive breakpoints needed (optional)
- Custom theme values to use (optional)

## Workflow

1. Understand the component layout and visual requirements.
2. Identify the HTML structure needed.
3. Apply Tailwind classes following this order convention:
   - Layout (display, position, flex/grid properties)
   - Sizing (width, height, padding, margin)
   - Typography (font, text, weight, leading)
   - Colors (background, text, border colors)
   - Borders and shadows
   - Interactivity (hover, focus, active states)
   - Responsive variants (sm:, md:, lg:)
   - Dark mode variants (dark:)
4. Use semantic class grouping — keep related classes together.
5. Avoid arbitrary values `[value]` where a Tailwind default exists.
6. For repeated patterns, suggest extracting to a component or using `@apply` in CSS.
7. Return the complete HTML/JSX with Tailwind classes.

## Rules

- Do not mix Tailwind with inline styles.
- Use Tailwind's spacing scale — do not use arbitrary pixel values unless the design requires it.
- Prefix responsive classes correctly: `sm:`, `md:`, `lg:`, `xl:`, `2xl:`.
- Use `dark:` prefix for dark mode, not separate stylesheets.
- Do not write class lists over ~15 classes without recommending component extraction.
- Never use `!important` via `!` prefix unless truly necessary.
- Use `group` and `peer` modifiers for complex interactive states.

## Output

Return the complete HTML or JSX with Tailwind classes applied. If the class list is complex, add a brief inline comment grouping the categories.
