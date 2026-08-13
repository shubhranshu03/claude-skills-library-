# Code Reviewer

## Purpose

Review a pull request, code snippet, or module for correctness, maintainability, performance, and best practices — providing specific, actionable feedback with explanations.

## When to Use

Use this skill when the user asks Claude to:

- Review a pull request or code change
- Audit a module or file for quality issues
- Provide feedback before merging code
- Check code for security issues, performance problems, or anti-patterns
- Give an objective second opinion on an implementation

## Inputs

- The code to review
- Context: what does this code do? what is it replacing? (optional)
- Specific concerns to focus on (optional)
- Codebase standards or conventions to check against (optional)

## Workflow

1. Read the entire code before commenting on any part.
2. Understand what the code is trying to do — do not critique implementation before understanding intent.
3. Review across these dimensions:
   - **Correctness**: Does the code do what it is supposed to do? Are there edge cases that break it?
   - **Security**: Are there injection risks, exposed secrets, unvalidated inputs, or auth gaps?
   - **Performance**: Are there unnecessary loops, re-renders, N+1 queries, or blocking operations?
   - **Readability**: Is the code easy to understand? Are names clear? Is complexity justified?
   - **Maintainability**: Is logic duplicated? Are dependencies appropriate? Is the structure clear?
   - **Tests**: Are critical paths tested? Are edge cases covered?
4. Categorize each piece of feedback:
   - 🔴 **Must fix**: correctness or security issue
   - 🟡 **Should fix**: meaningful quality improvement
   - 🟢 **Consider**: style preference or optional improvement
5. Write specific, respectful feedback — cite the exact code, explain the problem, suggest the fix.
6. Acknowledge what is done well.

## Rules

- Read everything before commenting — do not review line-by-line without context.
- Every piece of negative feedback must include a suggested fix or direction.
- Separate critical issues from stylistic preferences — label them clearly.
- Do not nitpick style inconsistencies if there is no established standard.
- Be specific — "this could be cleaner" is not useful feedback.
- Acknowledge good decisions — pure criticism discourages good practices.
- If the code has a fundamental design problem, say so early — do not bury it in minor comments.

## Output

Return the review organized as:
1. **Summary** — 2–3 sentences on overall quality and the main concern(s)
2. **Must Fix** 🔴 — issues that must be resolved
3. **Should Fix** 🟡 — meaningful improvements
4. **Consider** 🟢 — optional improvements or style suggestions
5. **What works well** — specific acknowledgment of good decisions
