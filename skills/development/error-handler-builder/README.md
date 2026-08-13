# Error Handler Builder

Implement robust, predictable error handling across applications.

## What It Does

This skill wraps code in proper try/catch blocks, creates custom Error classes, and implements global error middleware. It maps errors to appropriate HTTP status codes and ensures sensitive data (like stack traces) is stripped from client responses.

## Tasks It Handles

- Writing global API error handlers
- Creating custom Error classes
- Implementing retry logic and fallbacks
- Securing error responses in production
- Adding meaningful logging

## Inputs

| Input | Required | Default |
|---|---|---|
| Code needing error handling | Yes | — |
| Application type (API, frontend) | Yes | — |
| Preferred logging mechanism | No | console |
| Required response format | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
