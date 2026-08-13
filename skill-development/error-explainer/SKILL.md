# Error Explainer

## Purpose

Translate cryptic compiler errors, stack traces, and runtime exceptions into plain language, identifying the exact line of failure and how to fix it.

## When to Use

Use this skill when the user asks Claude to:

- Explain a massive Java/Python/Node stack trace
- Understand a confusing TypeScript or Rust compiler error
- Figure out why a build pipeline failed
- Diagnose a silent runtime crash

## Inputs

- The full error message or stack trace
- The specific block of code where the error occurred (if known)
- The language/framework
- Any recent changes made before the error started (optional)

## Workflow

1. **Parse the Trace:** Ignore the noise (framework internal calls) and isolate the topmost user-land code execution that triggered the failure.
2. **Translate the Error:** Convert the technical jargon (e.g., "Cannot read properties of undefined (reading 'map')") into plain English ("You tried to loop over an array, but the array is missing/empty").
3. **Locate the Cause:** Pinpoint the exact line and file mentioned in the trace.
4. **Determine the Fix:** Formulate the exact code change needed to resolve the error (e.g., adding an optional chaining operator, initializing a variable, installing a missing dependency).

## Rules

- Do not just repeat the error message back to the user.
- If the stack trace points to a missing dependency, provide the exact package manager command to install it.
- If the error is generic (e.g., `Segfault`), explicitly list the 3 most common causes in that specific language environment.

## Output

Return a structured Error Explanation in Markdown:
- **Plain English Translation:** What the error actually means.
- **The Culprit:** The specific line of code or missing file causing it.
- **The Fix:** The code snippet or command to resolve the issue.
