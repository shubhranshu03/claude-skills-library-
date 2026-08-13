# Code Reviewer

Review code for correctness, security, performance, and maintainability — with specific, actionable feedback organized by severity.

## What It Does

This skill reads code fully before commenting, categorizes feedback by severity (must fix / should fix / consider), and always pairs criticism with a suggested fix. It also acknowledges what works well.

## Tasks It Handles

- Reviewing pull requests and code changes
- Auditing modules for quality issues
- Checking for security vulnerabilities and anti-patterns
- Providing feedback organized by severity
- Giving a second opinion on an implementation approach

## Inputs

| Input | Required | Default |
|---|---|---|
| Code to review | Yes | — |
| What the code does | No | — |
| Specific concerns | No | Full review |
| Codebase standards | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
