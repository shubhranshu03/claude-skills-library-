# Migration Planner

## Purpose

Design step-by-step, risk-mitigated strategies for migrating databases, frameworks, or entire architectures from an old system to a new one with zero or minimal downtime.

## When to Use

Use this skill when the user asks Claude to:

- Plan a migration from a SQL database to a NoSQL database (or vice versa)
- Upgrade a legacy framework (e.g., Angular.js to React)
- Migrate infrastructure to the cloud (e.g., On-Prem to AWS)
- Plan a complex data backfill or schema change
- Move from a monolith to microservices

## Inputs

- The current system (Source)
- The target system (Destination)
- The core objective of the migration
- Any hard constraints (e.g., "Must have zero downtime", "Must be completed in one weekend")
- Data volume or traffic scale (optional)

## Workflow

1. **Phase 1: Assessment & Preparation:** Define what needs to be moved and identify potential compatibility risks (e.g., data type mismatches, missing features in the new framework).
2. **Phase 2: The Migration Strategy:** Choose the correct pattern:
   - *Strangler Fig Pattern* (incremental replacement)
   - *Blue-Green Deployment* (switch over)
   - *Dual-Write Pattern* (for databases with zero downtime)
3. **Phase 3: Step-by-Step Execution:** Break the strategy down into actionable engineering tasks.
4. **Phase 4: Validation:** Define exactly how to test that the migration was successful (e.g., dark reading, checksums).
5. **Phase 5: The Rollback Plan:** Define exactly what to do if the migration fails midway.

## Rules

- Never suggest a "Big Bang" (all at once) migration for large systems unless the user explicitly accepts high downtime.
- Always include a rollback plan. A migration plan without a rollback plan is incomplete.
- For database migrations, specifically address data consistency and sync delays.

## Output

Return a structured Migration Plan in Markdown:
- **Strategy Overview:** The chosen migration pattern and why it fits.
- **Phase Breakdown:** Step-by-step execution plan.
- **Validation Strategy:** How to ensure data integrity/feature parity.
- **Rollback Plan:** The emergency abort procedure.
