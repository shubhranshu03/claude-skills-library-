# Code Explainer

Break down complex or legacy code into clear, plain-language explanations.

## What It Does

This skill traces code execution line-by-line and translates the *intent* of the code, rather than just repeating the syntax in English. It structures explanations logically, highlights tricky concepts (like complex regex), and identifies potential bugs.

## Tasks It Handles

- Explaining specific blocks of code
- Deciphering complex regex or bitwise operations
- Summarizing the architecture of a module
- Explaining algorithms in plain English
- Onboarding developers to legacy codebases

## Inputs

| Input | Required | Default |
|---|---|---|
| Code block to explain | Yes | — |
| Target audience skill level | No | Mid-level |
| Specific areas of confusion | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
