# State Management Advisor

## Purpose

Advise on the right state management approach for a React application feature — and implement it correctly, whether that is local state, context, Zustand, Redux Toolkit, or TanStack Query.

## When to Use

Use this skill when the user asks Claude to:

- Choose between state management options for a feature
- Implement global state in a React app
- Set up Zustand, Redux Toolkit, or React Context correctly
- Separate server state from client state
- Refactor prop drilling into a proper state solution

## Inputs

- Description of the state being managed
- Current implementation (if refactoring)
- App size and complexity (optional)
- Preferred library if already in use (optional)

## Workflow

1. Understand what state needs to be managed and why it needs to be shared.
2. Identify the type of state:
   - **Local UI state** (open/closed, focused, hovered) → `useState` / `useReducer`
   - **Shared client state** (user preferences, cart, auth) → Zustand or Context
   - **Server state** (API data, cached responses) → TanStack Query or SWR
   - **Complex client state** (large app, many actors) → Redux Toolkit
3. Recommend the minimal approach that solves the problem.
4. Implement the recommended solution:
   - For Zustand: write the store with correct types and actions
   - For Context: write the context, provider, and custom hook
   - For TanStack Query: write the query and mutation hooks
   - For Redux Toolkit: write the slice with actions and selectors
5. Show how to use the state in a component.
6. Return the complete implementation.

## Rules

- Recommend the simplest solution that solves the problem — do not reach for Redux when Zustand or Context is sufficient.
- Separate server state from client state — do not use Zustand to cache API responses.
- Do not use Context for frequently changing state — it causes full re-renders.
- Type all state, actions, and selectors with TypeScript.
- Do not put everything in global state — keep local UI state local.
- Document why the chosen approach was recommended.

## Output

Return:
1. **Recommendation** — which approach and why, in 2–3 sentences
2. **Implementation** — complete store/context/hooks in TypeScript
3. **Usage example** — how to use it in a component
