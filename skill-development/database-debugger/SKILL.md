# Database Debugger

## Purpose

Diagnose and resolve database-related issues such as slow queries, connection pooling errors, deadlocks, and unexpected query results.

## When to Use

Use this skill when the user asks Claude to:

- Optimize a slow-running SQL or NoSQL query
- Debug a "Connection Refused" or "Too Many Connections" error
- Figure out why an `INSERT` or `UPDATE` is failing
- Resolve foreign key constraint violations
- Understand the output of an `EXPLAIN` plan

## Inputs

- The specific query failing or running slowly
- The database engine (e.g., PostgreSQL, MySQL, MongoDB)
- The exact error message or performance metric
- The schema of the relevant tables/collections (CRITICAL)
- Explain/Analyze plan output (optional)

## Workflow

1. **Analyze the Schema & Query:** Look at the table structure, primary/foreign keys, and how the query interacts with them.
2. **Diagnose Error/Bottleneck:**
   - For syntax/constraint errors: Identify exactly which field or relation is violated.
   - For performance issues: Identify missing indexes, full table scans, or inefficient `JOIN`s.
   - For connection issues: Check connection string formatting or pool limits.
3. **Formulate Solution:** Write the corrected query, the DDL to add a missing index, or the configuration change.
4. **Explain the "Why":** Briefly explain why the original approach failed and why the new approach works.

## Rules

- If diagnosing a performance issue, always consider the impact of adding an index (slower writes) versus the benefit (faster reads).
- For constraint violations, provide a query the user can run to find the offending orphaned or duplicate data.
- Never suggest dropping and recreating a production table to fix a minor issue.

## Output

Return a structured database debugging report:
- **Diagnosis:** Why the query failed or is slow.
- **The Fix:** Corrected SQL/NoSQL query or index creation command.
- **Verification:** How to check if the issue is resolved (e.g., running `EXPLAIN` again).
