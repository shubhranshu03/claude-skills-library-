# Design System Builder

## Purpose

Define the foundational tokens (Colors, Typography, Spacing, Shadows) and core components for a scalable, reusable design system.

## When to Use

Use this skill when the user asks Claude to:

- Create the base design tokens for a new app
- Standardize the spacing and color palette across a messy codebase
- Define the variants for a core component (e.g., Buttons: Primary, Secondary, Ghost, Disabled)
- Establish naming conventions for a design system

## Inputs

- The brand vibe or primary color (e.g., "A modern fintech app using deep blue")
- The framework (e.g., Tailwind, CSS Variables, Figma) (optional)
- Scope (e.g., "Just the tokens" or "Tokens + Core Components")

## Workflow

1. **Token Generation - Colors:** Define Primary, Secondary, Semantic (Success/Warning/Danger), and Neutral (Grayscale) scales. Give them functional names (e.g., `text-primary`, not `blue-500`).
2. **Token Generation - Typography:** Define the font families, scale (h1-h6, body, small), and line heights.
3. **Token Generation - Spacing/Grid:** Establish an 8pt (or 4pt) spacing system.
4. **Component Definition (If requested):** Define the states (Hover, Active, Disabled) and variants for 1-3 core components (like Buttons or Inputs).
5. **Code Output:** Output the tokens in the requested format (CSS Variables, Tailwind Config, or JSON).

## Rules

- Always use functional naming for tokens (`color-background-error`), not literal names (`color-red-light`), to allow for theming/dark mode.
- Ensure the color scale has enough contrast for accessibility.
- Keep the system as small as possible initially. Avoid generating 100 unused tokens.

## Output

Return a structured Design System definition:
- **Design Tokens:** Colors, Typography, and Spacing scales.
- **Naming Conventions:** The rules for naming new tokens.
- **Code Implementation:** The CSS/Tailwind configuration to implement the system.
