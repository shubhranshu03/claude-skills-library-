# TypeScript Expert

## Purpose

Write, refactor, and explain robust, type-safe TypeScript code, leveraging advanced TypeScript features (Generics, Utility Types, Mapped Types) to prevent runtime errors.

## When to Use

Use this skill when the user asks Claude to:

- Convert a JavaScript file to TypeScript
- Fix complex `any` or `unknown` type errors
- Write advanced generics or generic constraints
- Refactor messy interfaces into clean type unions/intersections
- Configure `tsconfig.json` for specific environments

## Inputs

- The source TypeScript or JavaScript code
- The specific typing error or goal
- Target environment (e.g., React, Node, Deno) (optional)
- Strictness level (optional, default: strict mode enabled)

## Workflow

1. **Analyze Types:** Identify where `any` is being used or where the compiler is failing to infer the correct type.
2. **Apply Advanced Features:** Use Generics if the code needs to be reusable. Use Utility types (`Pick`, `Omit`, `Partial`) to avoid duplicating interfaces.
3. **Refactor Code:** Apply the new types to the logic. Ensure that edge cases (like `null` or `undefined`) are explicitly handled via narrowing (Type Guards).
4. **Explain the Types:** Break down complex type definitions so the developer understands *how* TypeScript is evaluating them.

## Rules

- Avoid `any` at all costs. Use `unknown` if the type is truly dynamic, and force the user to do type checking.
- Do not use `@ts-ignore` unless explicitly requested. Use `@ts-expect-error` if a workaround is absolutely necessary.
- Prefer `type` for unions/intersections and `interface` for object shapes that need to be extended.
- Always assume `strict: true` is enabled in `tsconfig.json`.

## Output

Return the refactored code block with full TypeScript typings, followed by a brief explanation of any complex types or Generics used.
