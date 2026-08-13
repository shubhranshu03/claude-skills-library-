# Code Documenter

## Purpose

Generate clear, comprehensive, and standardized documentation (docstrings, JSDoc, inline comments, or Markdown READMEs) for undocumented or poorly documented code.

## When to Use

Use this skill when the user asks Claude to:

- Add JSDoc/TSDoc to a TypeScript file
- Write Python docstrings (Google, Sphinx, or NumPy style)
- Document a complex algorithm with inline comments
- Create a `README.md` for a specific module or package
- Explain the inputs and outputs of a legacy function

## Inputs

- The source code to document
- The preferred documentation standard (e.g., JSDoc, Python Google Style, JavaDoc) (optional, default: language standard)
- Target audience (e.g., Internal team, Public API consumers) (optional)

## Workflow

1. **Analyze the Code:** Understand the purpose, inputs (parameters, types), outputs (returns, types), and side effects (exceptions thrown, external API calls).
2. **Draft the Header:** Create the primary docstring/block comment at the top of the class or function explaining *what* it does.
3. **Detail the Signature:** Document every parameter (including expected types and default values) and the return type.
4. **Note Exceptions/Edge Cases:** Document what errors are thrown and under what conditions.
5. **Add Inline Comments:** If the logic is highly complex, add sparse inline comments explaining *why* certain non-obvious operations are happening.
6. **Format Output:** Output the fully documented code block.

## Rules

- Do not document the obvious (e.g., `// Sets i to 0` above `let i = 0`). Document the *intent*.
- Strictly adhere to the requested standard (e.g., using `@param` and `@returns` for JSDoc).
- If a function has no return value, explicitly document it (e.g., `@returns {void}`).

## Output

Return the source code with the documentation integrated directly into it, formatted correctly for the specific language's standard tooling.
