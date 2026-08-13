# Color System Builder

## Purpose

Generate a cohesive, accessible, and scalable color palette or design system token structure based on a primary brand color or emotion.

## When to Use

Use this skill when the user asks Claude to:

- Create a color palette for a new project
- Generate shades and tints (e.g., 50-900 scale) for a primary color
- Define semantic colors (Success, Warning, Error, Info) that match a brand
- Build a dark mode color scheme
- Establish CSS variables or Tailwind config for colors

## Inputs

- Primary brand color (Hex code or description) (required)
- Vibe or emotion (e.g., "trustworthy corporate", "playful consumer app")
- Target framework (e.g., plain CSS, Tailwind, SCSS) (optional, default: CSS variables)
- Specific requirements (e.g., "Needs a dark mode", "High contrast required") (optional)

## Workflow

1. Analyze the primary color and requested vibe.
2. Generate the Primary Palette: A scale (usually 50-900) centered around the primary color.
3. Generate the Neutral/Grayscale Palette: Slate, gray, or warm gray depending on the primary color.
4. Generate the Semantic Palette: Success (Green), Warning (Yellow/Orange), Error (Red), Info (Blue), ensuring they harmonize with the primary color.
5. Generate Dark Mode overrides if requested (inverting lightness, adjusting saturation).
6. Verify Accessibility (WCAG AA): Ensure text on primary background has sufficient contrast. Suggest text colors (white or dark) for the primary brand color.
7. Format the output into the requested code format (CSS variables, Tailwind config, etc.).

## Rules

- Semantic colors must be recognizable (e.g., Error must be a shade of red), but should be adjusted in saturation/lightness to fit the primary brand color.
- Always provide a neutral/grayscale palette; pure black (`#000000`) and pure white (`#FFFFFF`) are rarely used for backgrounds/text in modern UI.
- Ensure the base color is clearly marked (usually the `500` or `600` weight).

## Output

Return the Color System in Markdown, including:
- Visual description of the palette
- The code snippet (CSS variables, Tailwind config, or JSON)
- Accessibility notes (which text colors to use on which backgrounds)
