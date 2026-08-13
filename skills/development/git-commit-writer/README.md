# Git Commit Writer

Write semantic, standardized Git commit messages that accurately describe what changed and why.

## What It Does

This skill parses a `git diff` and applies Conventional Commits formatting. It forces the imperative mood in the subject line and ensures the body explains the *why* behind the change, not just repeating the code diff.

## Tasks It Handles

- Generating commit messages from a diff
- Formatting messy commits into Conventional Commits
- Summarizing large sets of changes
- Writing PR titles and descriptions

## Inputs

| Input | Required | Default |
|---|---|---|
| `git diff` or file list | Yes | — |
| Explanation of "why" | No | — |
| Preferred format | No | Conventional Commits |
| Issue tracker number | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
