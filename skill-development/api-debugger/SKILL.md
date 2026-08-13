# API Debugger

## Purpose

Systematically diagnose, explain, and provide actionable fixes for failing API requests or unexpected API responses.

## When to Use

Use this skill when the user asks Claude to:

- Debug a 4xx or 5xx HTTP error
- Figure out why an API is returning unexpected JSON
- Resolve CORS (Cross-Origin Resource Sharing) issues
- Fix authentication or token-related API failures
- Troubleshoot timeout or connection refused errors

## Inputs

- The API endpoint (URL and Method)
- The request being sent (Headers, Body, Params)
- The exact error message or unexpected response received
- Any relevant client or server code (optional)
- The expected behavior (optional)

## Workflow

1. **Analyze the Request:** Check the method, URL, headers (especially `Content-Type` and `Authorization`), and payload structure.
2. **Analyze the Response/Error:** Identify the HTTP status code and standard meaning (e.g., 401 = Missing/Invalid Auth, 403 = Forbidden, 415 = Unsupported Media Type).
3. **Formulate Hypotheses:** List 2-3 most likely reasons for this specific failure.
4. **Provide the Fix:** Give the exact code change, header adjustment, or configuration needed to resolve the issue.
5. **Verify:** Explain how the user can test to confirm the fix worked (e.g., a specific cURL command).

## Rules

- Never just say "it's a server error" for a 500. Always provide specific things the developer should check on their backend.
- Pay special attention to hidden characters, trailing slashes, or missing stringification in JSON payloads.
- If it's a CORS issue, explicitly explain that the fix usually requires backend configuration, not just frontend code changes.

## Output

Return a structured debugging report in Markdown:
- **Root Cause Analysis:** A concise explanation of why the error occurred.
- **Actionable Fix:** The exact code or configuration change needed.
- **cURL Test:** A ready-to-run cURL command to verify the fix independently of their app code.
