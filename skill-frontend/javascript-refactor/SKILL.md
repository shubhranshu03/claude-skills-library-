# JavaScript Refactor

## Purpose

Refactor existing JavaScript or TypeScript code to be cleaner, more readable, more maintainable, and free of common anti-patterns — without changing its behavior.

## When to Use

Use this skill when the user asks Claude to:

- Refactor a function or module to be cleaner
- Remove duplicated or redundant code
- Improve readability without changing behavior
- Replace outdated patterns with modern JavaScript
- Break a long function into smaller, focused ones

## Inputs

- The code to refactor
- Specific goals (optional, e.g., "make it more readable," "remove duplication," "modernize syntax")
- Language version context (ES6+, TypeScript) (optional)
- Framework context (optional)

## Workflow

1. Read the code completely before making any changes.
2. Identify what the code does — document this understanding briefly.
3. Identify specific issues:
   - Long functions doing multiple things
   - Repeated logic that should be extracted
   - Imperative patterns that could be declarative
   - Outdated syntax (var, callback hell, manual loops)
   - Poor naming
   - Deep nesting
   - Unnecessary side effects
4. Plan the refactor — what changes will be made and why?
5. Apply refactors one category at a time:
   - Extract functions
   - Improve naming
   - Modernize syntax (arrow functions, destructuring, optional chaining, nullish coalescing)
   - Simplify conditionals
   - Replace loops with array methods where clearer
6. Verify the refactored code is functionally equivalent.
7. List the changes made with a brief reason for each.

## Rules

- Do not change behavior — only the structure and style.
- Do not refactor what does not need refactoring.
- Each extracted function should have a single responsibility and a clear name.
- Prefer readability over cleverness — a refactor that is hard to understand is not an improvement.
- If a refactor changes the API (function signature, exports), flag it explicitly.
- Use modern syntax only if the target environment supports it.
- Do not silently rename public APIs — flag renames and explain why.

## Output

Return:
1. **Refactored code** — in a labeled code block
2. **Changes made** — a concise bullet list of what changed and why
