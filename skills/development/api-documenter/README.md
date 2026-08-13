# API Documenter

Write clear, structured, and developer-friendly documentation for APIs.

## What It Does

This skill formats API endpoints into highly readable, table-based documentation. It strictly requires both success and error responses, enforces data type declarations, and creates formatted JSON examples.

## Tasks It Handles

- Documenting new REST/GraphQL endpoints
- Writing public API READMEs
- Standardizing messy existing API docs
- Creating Postman-style reference materials
- Documenting webhook payloads

## Inputs

| Input | Required | Default |
|---|---|---|
| Endpoint URL & method | Yes | — |
| Description | Yes | — |
| Authentication | Yes | — |
| Request parameters | Yes | — |
| Expected responses | Yes | — |
| Examples (JSON/code) | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
