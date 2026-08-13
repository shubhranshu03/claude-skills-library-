# Component Documenter

Write complete documentation for React components — props reference, Storybook stories, usage examples, and JSDoc annotations.

## What It Does

This skill reads a component and produces documentation that covers every prop, shows real usage examples for each major variant, and formats output for the requested destination (Markdown, Storybook, or JSDoc).

## Tasks It Handles

- Writing a Markdown README for a shared component
- Creating Storybook stories (meta + named stories)
- Adding TSDoc/JSDoc comments to components and interfaces
- Documenting props tables with types, defaults, and descriptions
- Writing usage examples for multiple scenarios

## Inputs

| Input | Required | Default |
|---|---|---|
| Component code | Yes | — |
| Documentation format | No | Markdown |
| Audience | No | Internal developers |
| Usage scenarios to demonstrate | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
