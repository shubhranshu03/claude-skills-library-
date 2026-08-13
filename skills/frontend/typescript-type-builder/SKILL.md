# TypeScript Type Builder

## Purpose

Design and write TypeScript types, interfaces, and utility types for a given data structure, API response, or codebase need — with clear, accurate, and reusable type definitions.

## When to Use

Use this skill when the user asks Claude to:

- Write TypeScript types or interfaces for a data structure
- Type an API response or request body
- Replace `any` with proper types
- Create utility types for a specific use case
- Audit and improve existing type definitions

## Inputs

- Data structure, JSON sample, or description of what needs typing
- Context: API response, component props, function signature, database model (optional)
- Existing types to extend or build on (optional)
- Strict mode requirements (optional, default: assume strict)

## Workflow

1. Understand the data structure being typed — map every field.
2. Identify the appropriate TypeScript construct:
   - `interface` for object shapes that may be extended
   - `type` for unions, intersections, or aliases
   - `enum` for fixed sets of named constants (use sparingly)
   - Utility types (`Partial`, `Pick`, `Omit`, `Record`, etc.) where they simplify
3. Type every field with the most specific type possible — avoid `any`, `object`, `{}`.
4. Handle optional fields explicitly with `?`.
5. Handle nullable fields with `| null` (not `| undefined` unless appropriate).
6. Create reusable base types and extend them rather than duplicating.
7. Write JSDoc comments for non-obvious fields.
8. Return the complete type definitions.

## Rules

- Never use `any` — use `unknown` if the type is genuinely unknown, then narrow it.
- Never use `object` as a type — define the shape explicitly.
- Prefer `interface` for object shapes; use `type` for unions and intersections.
- Mark optional fields with `?`, not by typing them as `T | undefined`.
- Do not create overly nested types — extract named types for nested objects.
- Add JSDoc comments to fields that have non-obvious business rules.
- Export all types that will be used outside the file.

## Output

Return a TypeScript code block with all type definitions, organized from base types to composed types.
