# API Integration Helper

## Purpose

Integrate a frontend application with a REST or GraphQL API — writing clean fetch logic, handling loading and error states, and structuring API calls for reusability.

## When to Use

Use this skill when the user asks Claude to:

- Fetch data from an API in a React component or service
- Handle loading, error, and success states for API calls
- Set up a reusable API client or service layer
- Add authentication headers to API requests
- Handle API pagination, retries, or caching

## Inputs

- API endpoint URL and method (GET, POST, PUT, DELETE)
- Request body structure (optional)
- Response shape (optional)
- Auth method: Bearer token, API key, cookie (optional)
- Library preference: fetch, axios, TanStack Query, SWR (optional, default: fetch)
- Framework: React, Next.js, plain JS (optional)

## Workflow

1. Identify the API call requirements: endpoint, method, headers, body.
2. Choose the integration approach:
   - Plain `fetch` for simple, one-off calls
   - A service/utility file for reusable API logic
   - TanStack Query or SWR for data fetching with caching and state management
3. Write the API call with:
   - Correct HTTP method and headers
   - Request body serialization (`JSON.stringify`) if needed
   - Auth header if required
4. Handle all response states:
   - Loading state (before response)
   - Success state (data returned)
   - Error state (network error or non-2xx response)
5. Type the request and response with TypeScript interfaces.
6. If using React: return the integration as a custom hook or component-level implementation.
7. Return the complete implementation with usage example.

## Rules

- Always handle loading, success, and error states — never assume the request succeeds.
- Always check `response.ok` when using `fetch` — it does not throw on 4xx/5xx.
- Do not hardcode API base URLs — use environment variables (`process.env` or `import.meta.env`).
- Type all API responses — do not leave them as `any`.
- Do not put API calls directly in JSX — extract them into hooks or service files.
- Handle authentication headers securely — do not log them.

## Output

Return the complete implementation in labeled TypeScript code blocks:
- API service or custom hook
- TypeScript types for the response
- Usage example in a component (if React)
