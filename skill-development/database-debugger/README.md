# Database Debugger

Diagnose and resolve database-related issues, from slow queries to connection errors.

## What It Does

This skill analyzes failing or inefficient queries against a database schema to pinpoint the root cause (like missing indexes, constraint violations, or N+1 query problems) and provides the corrected query or index creation script.

## Tasks It Handles

- Optimizing slow SQL/NoSQL queries
- Debugging connection pooling errors
- Resolving foreign key constraint violations
- Analyzing `EXPLAIN` plans
- Fixing syntax and type errors

## Inputs

| Input | Required | Default |
|---|---|---|
| Failing/slow query | Yes | — |
| Database engine | Yes | — |
| Error message | Yes | — |
| Table schema | Yes | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
