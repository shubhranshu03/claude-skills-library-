# API Integration Helper

Integrate a frontend with a REST or GraphQL API — with clean fetch logic, typed responses, and handled states.

## What It Does

This skill produces complete API integration code: the service layer, TypeScript types, loading/error/success state handling, and a usage example in a component or hook. It prevents the most common mistakes — unchecked `response.ok`, untyped responses, inline API calls in JSX.

## Tasks It Handles

- Fetching data from REST endpoints in React
- Writing reusable API service files
- Setting up TanStack Query or SWR data fetching
- Adding authentication headers
- Handling pagination, retries, and caching

## Inputs

| Input | Required | Default |
|---|---|---|
| API endpoint and method | Yes | — |
| Request body structure | No | — |
| Response shape | No | — |
| Auth method | No | None |
| Library preference | No | fetch |
| Framework | No | React |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
