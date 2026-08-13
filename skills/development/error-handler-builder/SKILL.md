# Error Handler Builder

## Purpose

Implement robust, predictable, and secure error handling across an application or specific module, ensuring that failures are caught, logged, and surfaced gracefully to the user.

## When to Use

Use this skill when the user asks Claude to:

- Write a global error handler for an API (e.g., Express, FastAPI)
- Implement `try/catch` blocks with meaningful logging
- Create custom Error classes
- Wrap external API calls with retry logic and fallbacks
- Ensure sensitive data is stripped from error responses

## Inputs

- The code block or framework that needs error handling
- The type of application (API, Frontend, CLI tool)
- Preferred logging mechanism (e.g., Winston, standard console) (optional)
- Required error response format (e.g., JSON API standard) (optional)

## Workflow

1. Identify where errors can occur in the provided code (e.g., network requests, database queries, file I/O, parsing).
2. Create Custom Error Classes (if applicable) to differentiate between error types (e.g., `ValidationError`, `DatabaseError`, `UnauthorizedError`).
3. Implement local handling (`try/catch`) for operations that can fail, ensuring context is preserved when throwing errors up the stack.
4. Implement global handling (e.g., middleware) to catch unhandled exceptions.
5. Format the error response:
   - For APIs: Return standard HTTP status codes (400, 404, 500) and a consistent JSON format.
   - **Crucial:** Strip sensitive information (stack traces, DB connection strings) from client-facing responses in production.
6. Add logging mechanisms to record the full error details internally.

## Rules

- Never swallow errors silently (e.g., an empty `catch` block) unless explicitly required and documented.
- Differentiate between operational errors (expected, e.g., invalid input) and programmer errors (unexpected bugs).
- Production APIs must *never* return stack traces to the client.
- Always map specific errors to appropriate HTTP status codes (don't return 500 for a bad user input).

## Output

Return the refactored code with error handling, clearly separated into:
- Custom Error Classes
- The Error Handling Logic / Middleware
- The Refactored Implementation Code
