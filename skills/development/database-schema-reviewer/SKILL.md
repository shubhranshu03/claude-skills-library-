# Database Schema Reviewer

## Purpose

Review and optimize database schema designs (SQL or NoSQL) for normalization, performance, scalability, and data integrity.

## When to Use

Use this skill when the user asks Claude to:

- Review a proposed SQL table structure
- Optimize NoSQL document models
- Check for proper normalization (or intentional denormalization)
- Suggest indexes for expected queries
- Identify potential bottlenecks in a schema

## Inputs

- The proposed schema (DDL, Prisma schema, Mongoose schema, etc.)
- The expected queries or access patterns (Crucial)
- Database type (PostgreSQL, MongoDB, MySQL, DynamoDB, etc.)
- Expected scale/volume of data (optional)

## Workflow

1. Analyze the schema syntax and structure.
2. Evaluate against the stated access patterns: Can the database answer the required queries efficiently?
3. For Relational (SQL):
   - Check normalization (1NF, 2NF, 3NF).
   - Verify primary and foreign keys.
   - Look for appropriate data types (e.g., `VARCHAR` vs `TEXT`, `INT` vs `BIGINT`).
4. For NoSQL (Document/Key-Value):
   - Evaluate embedding vs. referencing based on read/write frequency.
   - Check partition/shard key selection.
5. Identify missing Indexes based on the expected queries.
6. Look for scalability issues (e.g., unbounded arrays in MongoDB, massive JOINs in SQL).
7. Suggest improvements and explain the rationale.

## Rules

- Schema design is highly dependent on access patterns; always ask for them if not provided.
- Do not blindly enforce 3NF in SQL if a specific query requires intentional denormalization for performance.
- Always consider the cost of indexing (slower writes) vs the benefit (faster reads).
- Be specific about data types (e.g., suggest `UUID` or `BIGINT` instead of just `INT` for primary keys if scale is high).

## Output

Return a structured Database Schema Review in Markdown, including:
- Overall Assessment
- Structural/Normalization Feedback
- Data Type Recommendations
- Indexing Strategy (based on queries)
- Scalability Warnings
- Refactored Schema Code (if applicable)
