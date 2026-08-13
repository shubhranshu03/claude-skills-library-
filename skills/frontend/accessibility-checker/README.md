# Accessibility Checker

Audit a component or page for accessibility issues and provide concrete, code-level fixes.

## What It Does

This skill checks code against WCAG 2.1 AA criteria, categorizes issues by severity, and returns corrected code for every problem — not just a list of things to fix.

## Tasks It Handles

- Auditing HTML/JSX for WCAG 2.1 AA compliance
- Adding correct ARIA roles and attributes to custom components
- Fixing keyboard navigation and focus management
- Adding `alt` text and form labels
- Making modals, dropdowns, and tab panels accessible

## Inputs

| Input | Required | Default |
|---|---|---|
| HTML, JSX, or component code | Yes | — |
| Specific accessibility concern | No | — |
| Compliance level | No | WCAG 2.1 AA |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
