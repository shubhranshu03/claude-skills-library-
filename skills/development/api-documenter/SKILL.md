# API Documenter

## Purpose

Write clear, structured, and developer-friendly documentation for REST or GraphQL APIs, ensuring consumers know exactly how to authenticate, format requests, and handle responses.

## When to Use

Use this skill when the user asks Claude to:

- Document a new API endpoint
- Write a README for a public API
- Standardize existing, messy API documentation
- Create Postman-style endpoint descriptions
- Document webhook payloads

## Inputs

- Endpoint URL and HTTP method (e.g., `POST /api/v1/users`)
- Description of what the endpoint does
- Authentication requirements
- Request parameters (path, query, body)
- Expected response (success and error states)
- Example code or JSON payloads (optional)

## Workflow

1. Write the Endpoint Header: Method + Path clearly visible.
2. Write a 1-2 sentence description of the endpoint's purpose.
3. Detail the Authentication method (e.g., Bearer Token).
4. Outline the Request Parameters using a table:
   - Name, Type (String, Integer, Boolean), Required/Optional, Description.
5. Provide a Request Body example (if POST/PUT/PATCH).
6. Outline the Response structure using a table.
7. Provide Response Examples for:
   - Success (`200 OK` or `201 Created`)
   - Common Errors (e.g., `400 Bad Request`, `401 Unauthorized`, `404 Not Found`).
8. Add any rate limiting or specific behavioral notes.

## Rules

- Always provide both the data type and whether the field is required.
- Do not skip error responses; developers need to know what happens when things go wrong.
- Ensure JSON examples are valid and properly formatted.
- Use clear markdown formatting (code blocks, tables) for readability.

## Output

Return structured API Documentation in Markdown, including:
- Endpoint & Description
- Authentication
- Request (Parameters & Body Example)
- Response (Schema & Success/Error Examples)
