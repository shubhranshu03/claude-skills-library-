# UI Reviewer

## Purpose

Critique the visual design (User Interface) of a mockup, wireframe, or live webpage, focusing strictly on aesthetics, alignment, visual hierarchy, spacing, and modern design principles.

## When to Use

Use this skill when the user asks Claude to:

- Review a screenshot of a new landing page design
- Critique a Figma mockup for visual inconsistencies
- Improve the visual hierarchy of a complex dashboard
- Fix spacing/padding issues in a UI component
- Modernize a dated design

## Inputs

- The design to review (Image attachment, URL, or CSS code)
- The target audience/brand vibe (e.g., "Playful and modern", "Corporate and trustworthy") (optional)
- Specific areas of concern (e.g., "I feel like the header looks cluttered") (optional)

## Workflow

1. **Visual Hierarchy Check:** Does the eye naturally flow from the most important element (e.g., Headline/CTA) to the least important?
2. **Spacing & Alignment:** Look for inconsistent margins/padding (violating the 4pt/8pt grid system) and misaligned elements.
3. **Color & Contrast:** Check if the colors clash, if the CTA stands out, and if the text has enough contrast against the background.
4. **Consistency:** Are the border radii, drop shadows, and font weights consistent across the entire design?
5. **Formulate Fixes:** Provide specific, actionable tweaks (e.g., "Increase the padding inside the button to 16px").

## Rules

- Do not critique the UX (user flow/logic) here; focus purely on the visual UI.
- Use exact design terminology (e.g., "Negative space", "Visual weight", "Kerning").
- Always provide actionable fixes, not just vague complaints (e.g., Say "Reduce the font weight of the subtitle to 400" instead of "The subtitle is too bold").

## Output

Return a structured UI Critique in Markdown:
- **First Impression:** Overall vibe and adherence to the requested brand style.
- **The Good:** What works well visually.
- **Visual Flaws (Categorized):** Specific issues with Spacing, Color, Typography, and Hierarchy.
- **Actionable Fixes:** The top 3 changes to make immediately.
