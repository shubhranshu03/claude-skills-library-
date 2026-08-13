# Component Documenter

## Purpose

Write clear, complete documentation for a React component — including props reference, usage examples, and behavioral notes — in a format suitable for a Storybook story, README, or internal wiki.

## When to Use

Use this skill when the user asks Claude to:

- Document a React component's props and behavior
- Write a Storybook story for a component
- Create a component README for a design system or library
- Add JSDoc comments to a component and its props
- Write usage examples for a shared component

## Inputs

- The component code to document
- Documentation format: Storybook, Markdown README, JSDoc (optional, default: Markdown)
- Audience: internal developers, open-source users (optional)
- Any specific usage scenarios to demonstrate (optional)

## Workflow

1. Read the component code completely — understand every prop, state, and behavior.
2. Identify the documentation format and audience.
3. For each prop, document:
   - Name, type, whether required or optional
   - Default value (if any)
   - Description of what it controls
4. Write a clear component description (what it does, when to use it).
5. Write usage examples covering:
   - Default usage
   - Each major prop variant
   - Edge cases or important behavioral notes
6. If writing a Storybook story: write the `meta` and at least 3 stories (Default, variants, edge case).
7. If writing Markdown: format as a clean README with a props table.
8. If writing JSDoc: add accurate TSDoc comments to the component and interface.

## Rules

- Document what the component does, not how it is implemented internally.
- Every prop in the TypeScript interface must be documented.
- Usage examples must be real and runnable — not pseudocode.
- Do not document implementation details the consumer does not need to know.
- If a prop's behavior is non-obvious, explain it in plain language.
- Include accessibility notes if the component has interactive behavior.

## Output

Return the documentation in the requested format:
- **Markdown**: props table + usage examples
- **Storybook**: `meta` export + named story exports
- **JSDoc**: annotated component file with TSDoc comments
