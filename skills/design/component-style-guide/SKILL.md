# Component Style Guide

## Purpose

Define the visual and interactive specifications of a specific UI component to ensure it is implemented consistently across a product.

## When to Use

Use this skill when the user asks Claude to:

- Document the styling rules for a button, input, or card
- Create a handoff document for developers
- Define all states of an interactive component (hover, active, disabled)
- Standardize spacing and typography within a component
- Write a specification for a design system library

## Inputs

- Component name (e.g., Primary Button, Text Input, Profile Card)
- General design direction (e.g., "Pill-shaped, flat design", "Slight shadow, rounded corners")
- Brand colors or tokens to use (optional)
- Target platform (Web, iOS, Android) (optional, default: Web)

## Workflow

1. Define the Anatomy of the component (what are its pieces? e.g., Container, Icon, Label).
2. Define the Base Styles: Typography (font size, weight), Spacing (padding, margins), Borders (radius, width), and Colors (background, text).
3. Define the States:
   - Default / Resting
   - Hover
   - Active / Pressed
   - Focus (Accessibility)
   - Disabled
4. Define the Variants (if applicable, e.g., Primary, Secondary, Ghost, Danger).
5. Define Sizing (if applicable, e.g., Small, Medium, Large).
6. Provide developer-friendly measurements (pixels or rems).

## Rules

- Be extremely specific with measurements (e.g., "Padding: 12px top/bottom, 24px left/right", not "Medium padding").
- Never forget the Focus and Disabled states; they are critical for accessibility and UX.
- If using generic terms, map them to standard values (e.g., "Border-radius: 8px").

## Output

Return a structured Component Style Guide in Markdown, including:
- Component Overview & Anatomy
- Base Styles (Spacing, Typography, Borders)
- States (Default, Hover, Active, Focus, Disabled)
- Variants & Sizing (if applicable)
