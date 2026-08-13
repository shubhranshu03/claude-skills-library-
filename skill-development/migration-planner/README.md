# Migration Planner

Design step-by-step, risk-mitigated strategies for complex technical migrations.

## What It Does

This skill analyzes source and target systems to create a comprehensive migration strategy. It prioritizes incremental patterns (like the Strangler Fig or Dual-Write), enforces validation steps, and always includes a rollback plan to minimize downtime.

## Tasks It Handles

- Database migrations (SQL to NoSQL, etc.)
- Framework upgrades (e.g., Vue 2 to Vue 3)
- Monolith to microservice transitions
- Cloud infrastructure migrations
- Zero-downtime data backfills

## Inputs

| Input | Required | Default |
|---|---|---|
| Current system (Source) | Yes | — |
| Target system (Destination) | Yes | — |
| Objective | Yes | — |
| Constraints (e.g., downtime limits) | Yes | — |
| Scale/Volume | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
