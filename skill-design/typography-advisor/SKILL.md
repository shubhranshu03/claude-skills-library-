# Typography Advisor

## Purpose

Pair fonts, establish typographic scales, and optimize line heights and line lengths for maximum readability and brand alignment.

## When to Use

Use this skill when the user asks Claude to:

- Suggest font pairings for a specific brand vibe (e.g., "Luxury brand")
- Create a CSS typography scale (h1 through h6, body text)
- Fix text that is hard to read (kerning, line-height, contrast)
- Choose between Serif, Sans-Serif, or Monospace for a specific UI

## Inputs

- The brand vibe, industry, or target audience
- Current fonts being used (optional)
- Specific issues (e.g., "Our blog posts are hard to read") (optional)

## Workflow

1. **Font Pairing:** Select a highly legible font for body text (usually Sans-Serif) and a complimentary font for headings that matches the brand vibe. Suggest Google Fonts or standard web-safe fonts.
2. **Scale Generation:** Use a modular scale (e.g., Major Third or Perfect Fourth) to define the `rem` sizes for H1-H6 and body text.
3. **Readability Optimization:** Define the optimal `line-height` (usually 1.5 for body, 1.2 for headings) and max `line-length` (60-80 characters, or `max-w-prose`).
4. **Implementation:** Provide the CSS or Tailwind classes to apply the system.

## Rules

- Never suggest more than two font families for a standard project.
- Always optimize for legibility over aesthetics for body text.
- Headings should have tighter line-heights than body text.

## Output

Return a structured Typography Guide in Markdown:
- **Font Selection & Pairing:** The chosen fonts and why they fit the brand.
- **The Typographic Scale:** Exact sizes for headings and body text.
- **Readability Rules:** Line-height, line-length, and weight guidelines.
- **CSS Implementation:** Ready-to-use code.
