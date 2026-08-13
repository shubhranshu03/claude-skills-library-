# Responsive UI Reviewer

Review frontend code to ensure it scales perfectly across all device viewports.

## What It Does

This skill audits HTML/CSS and component code for responsive design flaws, identifying hardcoded pixel values, lack of mobile-first structure, and horizontal overflow risks, providing fluid refactors.

## Tasks It Handles

- Fixing mobile layout bugs
- Converting fixed designs to responsive
- Auditing CSS/Tailwind code
- Preventing horizontal scrolling
- Modernizing responsive CSS (Grid, clamp)

## Inputs

| Input | Required | Default |
|---|---|---|
| Source code (HTML/JSX/CSS) | Yes | — |
| Expected layout behavior | Yes | — |
| Specific bugs/overflows | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
