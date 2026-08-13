# Component Architect

## Purpose

Design the structural architecture, state flow, and prop interface for a complex frontend component (or set of components) before writing the implementation code.

## When to Use

Use this skill when the user asks Claude to:

- Plan a complex UI feature (e.g., a Data Table with sorting/filtering)
- Break down a monolithic component into smaller, reusable pieces
- Define the state structure for a multi-step form
- Plan the component hierarchy for a dashboard
- Decide where state should live (lifted state vs local state)

## Inputs

- A description of the feature or UI mock
- The frontend framework being used (React, Vue, Svelte, Angular)
- Requirements for state (e.g., "Must persist to URL", "Needs complex validation")
- Expected reusability (Is this a one-off feature or a core design system component?)

## Workflow

1. **Component Hierarchy Extraction:** Break the feature down into a tree of parent and child components (e.g., `DataTable` -> `TableHeader`, `TableRow`, `Pagination`).
2. **State Location Analysis:** Determine what state is needed and exactly which component should own it (following the "Lift State Up" principle).
3. **Prop Interface Design:** Define the exact props (and their types) that each child component will receive from its parent.
4. **Side Effects & Data Fetching:** Identify where API calls, event listeners, or URL reading/writing will happen.
5. **Formulate the Architecture:** Present the architecture clearly as a tree and interface definitions, *without* writing the full implementation code.

## Rules

- Do not write the full component logic. This skill is for *architecting*, not coding.
- Keep components small and focused on a single responsibility.
- Distinguish clearly between Presentational components (dumb, props only) and Container components (smart, stateful).
- Strongly type the prop interfaces (e.g., using TypeScript interfaces).

## Output

Return a structured Component Architecture Plan in Markdown:
- **Component Tree:** A visual hierarchy of the components.
- **State Definition:** Where state lives and what it looks like.
- **Prop Interfaces:** The specific typed props for each component.
- **Implementation Notes:** Any specific patterns to use (e.g., Context API, Custom Hooks).
