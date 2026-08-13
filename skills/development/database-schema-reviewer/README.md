# Database Schema Reviewer

Review and optimize database schemas for performance, scalability, and data integrity.

## What It Does

This skill evaluates schema designs against specific access patterns and queries. It checks for proper normalization in SQL, appropriate embedding/referencing in NoSQL, and suggests indexing strategies and optimal data types.

## Tasks It Handles

- Reviewing SQL table structures
- Optimizing NoSQL document models
- Suggesting indexes based on expected queries
- Checking normalization (1NF, 2NF, 3NF)
- Identifying scalability bottlenecks

## Inputs

| Input | Required | Default |
|---|---|---|
| Proposed schema (DDL, Prisma, etc) | Yes | — |
| Expected queries/access patterns | Yes | — |
| Database type (SQL/NoSQL) | Yes | — |
| Expected scale | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
