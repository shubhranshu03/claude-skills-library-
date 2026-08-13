# JavaScript Refactor

Refactor JavaScript or TypeScript code to be cleaner, more readable, and free of anti-patterns — without changing behavior.

## What It Does

This skill identifies specific structural problems in code (long functions, duplication, outdated patterns, poor naming) and refactors them systematically — one change at a time, with an explanation of every decision.

## Tasks It Handles

- Extracting long functions into focused, named helpers
- Removing duplicated logic
- Modernizing syntax (var → const/let, callbacks → async/await, loops → array methods)
- Simplifying deep nesting and complex conditionals
- Improving naming throughout a module

## Inputs

| Input | Required | Default |
|---|---|---|
| Code to refactor | Yes | — |
| Specific goals | No | General improvement |
| Language version | No | ES2020+ / TypeScript |
| Framework context | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
