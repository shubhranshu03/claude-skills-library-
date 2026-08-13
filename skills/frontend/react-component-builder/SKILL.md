# React Component Builder

## Purpose

Build a well-structured, reusable React component — with correct props typing, state management, and clean JSX — following modern React patterns.

## When to Use

Use this skill when the user asks Claude to:

- Build a React component from a description or design
- Create a reusable UI component (button, card, modal, form field, etc.)
- Convert static HTML/CSS into a React component
- Add props, state, or event handlers to an existing component
- Structure a component for reusability across a project

## Inputs

- Component name and purpose
- Props the component should accept
- State requirements (optional)
- Event handlers needed (optional)
- Styling approach: CSS Modules, Tailwind, styled-components, plain CSS (optional)
- TypeScript or JavaScript (optional, default: TypeScript)

## Workflow

1. Identify the component's single responsibility — what is the one thing it does?
2. Define all props the component needs, including types (TypeScript) or PropTypes (JS).
3. Identify any internal state the component needs to manage.
4. Identify event handlers and the actions they trigger.
5. Write the component:
   - Start with the interface/type definitions (TypeScript)
   - Write the component function
   - Add state with `useState` where needed
   - Add side effects with `useEffect` only if required
   - Write the JSX — clean, semantic, well-structured
6. Add prop defaults where appropriate.
7. Review the component: Is it doing one thing? Are props minimal and clear?
8. Return the complete component with imports.

## Rules

- Every component must have a single, clear responsibility.
- Define TypeScript interfaces for all props — no `any`.
- Use functional components — never class components.
- Do not add state unless the component genuinely needs it.
- Do not add `useEffect` unless it is actually needed — explain why if used.
- Prefer composition over complexity — if a component is doing too much, suggest splitting it.
- Name props descriptively — avoid single-letter or ambiguous names.
- Export the component as a named export unless there is a reason for default.

## Output

Return the complete component file in a single TypeScript (`.tsx`) or JavaScript (`.jsx`) code block, including:
- All imports
- Type/interface definitions
- The component function
- The export statement
