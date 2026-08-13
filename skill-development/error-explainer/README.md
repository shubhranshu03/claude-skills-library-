# Error Explainer

Translate cryptic stack traces and compiler errors into plain language and actionable fixes.

## What It Does

This skill parses noisy error logs to find the exact user-land code that caused the crash. It translates jargon into plain English and provides the precise code change or terminal command needed to fix it.

## Tasks It Handles

- Decoding massive stack traces
- Explaining confusing compiler errors (TS, Rust, etc.)
- Diagnosing build pipeline failures
- Identifying missing dependencies

## Inputs

| Input | Required | Default |
|---|---|---|
| Full error/stack trace | Yes | — |
| Related code block | No | — |
| Language/Framework | Yes | — |
| Recent changes made | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
