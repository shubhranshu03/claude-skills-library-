# Security Reviewer

Audit source code for vulnerabilities and generate secure refactors.

## What It Does

This skill actively hunts for OWASP Top 10 vulnerabilities, IDOR, and injection risks in provided source code. It explains the exploit scenarios theoretically and provides production-ready, secure refactored code.

## Tasks It Handles

- Auditing API endpoints for injection risks
- Evaluating authentication and session flows
- Checking code against OWASP Top 10
- Securing Docker or server configurations
- Refactoring insecure legacy code

## Inputs

| Input | Required | Default |
|---|---|---|
| Source code/config | Yes | — |
| Language/Framework | Yes | — |
| Exposure context | Yes | — |
| Compliance needs | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
