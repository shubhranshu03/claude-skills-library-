# Debug Helper

## Purpose

Systematically analyze a code error, identify its root cause, and provide a clear fix with an explanation — without guessing.

## When to Use

Use this skill when the user asks Claude to:

- Debug a code error or exception
- Explain why a piece of code is not working
- Find the root cause of unexpected behavior
- Fix a failing function or broken logic
- Trace an error back to its source

## Inputs

- The error message or unexpected behavior description
- The relevant code block(s)
- Language and runtime environment (optional but recommended)
- What the code was expected to do (optional)
- What was tried already (optional)

## Workflow

1. Read the error message carefully. Identify the exact failure point — the specific line, file, or operation that is failing.
2. Read the relevant code. Do not assume — trace the actual execution path.
3. Identify the root cause. Ask: what is the actual reason this fails? (Not the symptom — the cause.)
4. Check for common failure patterns relevant to this error type:
   - Null / undefined access
   - Type mismatch
   - Off-by-one errors
   - Async / await misuse
   - Scope or closure issues
   - Missing return statement
   - Incorrect API usage
5. Propose the fix with a corrected code snippet.
6. Explain why the error occurred — in plain language, one or two sentences.
7. Note any related issues visible in the code that the user should be aware of (but did not cause this specific error).
8. Suggest one way to prevent this type of error in the future.

## Rules

- Do not guess. Trace the error to its actual cause before proposing a fix.
- Do not propose multiple possible fixes — identify the correct one.
- If the code is incomplete or the error is ambiguous, ask one clarifying question before proceeding.
- Explain the root cause in plain language — not just "it failed because the type was wrong," but why.
- Do not rewrite the entire file. Fix only what is broken.
- If there are other problems visible in the code beyond the reported error, note them separately — do not mix them with the fix.
- Use the same language and formatting style as the original code.

## Output

Return the following in Markdown:

1. **Root Cause** — one or two sentences explaining why the error occurred
2. **Fix** — the corrected code block
3. **Explanation** — a plain-language explanation of what changed and why
4. **Related Issues** (if any) — any other problems spotted in the code, listed separately
5. **Prevention Tip** — one concrete way to avoid this type of error going forward
