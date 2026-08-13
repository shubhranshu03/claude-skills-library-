# Color System Builder

Generate cohesive, accessible, and scalable color palettes based on a primary brand color.

## What It Does

This skill calculates full color scales (50-900), creates matching semantic colors (success, warning, error), and outputs CSS/Tailwind code. It ensures proper contrast for accessibility and prevents the common mistake of using pure black/white.

## Tasks It Handles

- Creating new project color palettes
- Generating shades and tints from a base hex
- Defining brand-aligned semantic colors
- Building dark mode color schemes
- Outputting CSS variables or Tailwind configs

## Inputs

| Input | Required | Default |
|---|---|---|
| Primary brand color | Yes | — |
| Vibe/emotion | Yes | — |
| Target framework | No | CSS variables |
| Specific requirements | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
