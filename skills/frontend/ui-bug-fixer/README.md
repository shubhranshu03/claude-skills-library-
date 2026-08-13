# UI Bug Fixer

Diagnose and fix visual UI bugs — broken layouts, misalignment, overflow, positioning, and z-index issues.

## What It Does

This skill traces a UI bug to its root cause (not a symptom), applies the minimal fix, and explains both why the bug occurred and how to prevent it in future. No `!important` hacks.

## Tasks It Handles

- Fixing broken Flexbox or Grid layouts
- Resolving overflow and clipping issues
- Fixing z-index and stacking context bugs
- Diagnosing unexpected spacing (margin collapse, etc.)
- Fixing content that escapes its container

## Inputs

| Input | Required | Default |
|---|---|---|
| Broken HTML/CSS or component | Yes | — |
| Description of the visual bug | Yes | — |
| Browser/environment | No | — |
| Reproduction steps | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
