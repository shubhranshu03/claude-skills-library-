# Code Documenter

Generate comprehensive, standardized documentation for undocumented code.

## What It Does

This skill analyzes undocumented functions, classes, or modules and outputs properly formatted docstrings (JSDoc, Python Google Style, JavaDoc) that detail parameters, return types, edge cases, and the overall intent.

## Tasks It Handles

- Adding JSDoc/TSDoc to JS/TS files
- Writing Python docstrings
- Documenting complex algorithms inline
- Creating module-level READMEs
- Explaining legacy function signatures

## Inputs

| Input | Required | Default |
|---|---|---|
| Source code | Yes | — |
| Documentation standard | No | Language standard |
| Target audience | No | Internal team |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
