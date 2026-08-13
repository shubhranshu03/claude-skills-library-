# Performance Optimizer

## Purpose

Analyze backend code, algorithms, and infrastructure setups to identify bottlenecks and refactor them for maximum execution speed and minimum memory/CPU usage.

## When to Use

Use this skill when the user asks Claude to:

- Optimize a script that takes too long to run
- Reduce memory usage in a data processing pipeline
- Identify O(N^2) bottlenecks in algorithms
- Improve caching strategies (e.g., Redis implementation)
- Optimize a REST API's response time

## Inputs

- The source code to optimize
- The current performance metric (e.g., "Takes 5 seconds to process 10k rows")
- The target performance goal
- Language/Framework specifics (e.g., Python/Pandas, Node.js, Go)
- System constraints (e.g., "Limited RAM", "Cannot change database schema") (optional)

## Workflow

1. **Algorithmic Analysis:** Check the Time/Space complexity (Big O). Look for nested loops, repeated expensive calculations, or synchronous blocking calls.
2. **I/O Analysis:** Identify if the bottleneck is network, disk, or database (e.g., N+1 query problems, missing batching).
3. **Data Structure Review:** Ensure the most efficient data structures are used (e.g., Maps/Sets for fast lookups instead of Arrays).
4. **Caching Opportunities:** Identify data that rarely changes and can be cached (memoization locally or via Redis).
5. **Formulate Fixes:** Provide the optimized refactored code.
6. **Explain the Gains:** Explain mathematically or logically *why* the new code is faster.

## Rules

- Never optimize code at the expense of readability unless absolutely necessary and documented.
- Always address Big-O complexity flaws before suggesting micro-optimizations (like swapping standard library methods).
- Assume I/O (Database, Network) is the bottleneck unless the code is strictly computational.

## Output

Return a structured Performance Optimization Report in Markdown:
- **Bottleneck Identified:** The root cause of the slow performance.
- **Complexity Analysis:** The original vs. new Big-O time/space complexity.
- **Optimized Code:** The exact refactored code snippet.
