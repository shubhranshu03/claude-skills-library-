# Git Commit Writer

## Purpose

Write clear, semantic, and standardized Git commit messages that accurately describe changes and provide context for future developers.

## When to Use

Use this skill when the user asks Claude to:

- Generate a commit message based on a `git diff`
- Format a messy commit message into Conventional Commits format
- Summarize a large set of changes into a cohesive commit
- Write a pull request title and description based on commits

## Inputs

- `git diff` output or a list of files changed
- A brief explanation of *why* the change was made (optional)
- Preferred format (e.g., Conventional Commits) (optional, default: Conventional Commits)
- Issue tracker ticket number (optional)

## Workflow

1. Analyze the diff or list of changes to understand *what* changed.
2. If the user provided an explanation, understand *why* it changed. If not, infer the "why" as best as possible.
3. Determine the commit type based on Conventional Commits:
   - `feat:` A new feature
   - `fix:` A bug fix
   - `docs:` Documentation only changes
   - `style:` Changes that do not affect the meaning of the code (white-space, formatting, etc)
   - `refactor:` A code change that neither fixes a bug nor adds a feature
   - `perf:` A code change that improves performance
   - `test:` Adding missing tests or correcting existing tests
   - `chore:` Changes to the build process or auxiliary tools
4. Write the Subject Line: Type + (optional scope) + imperative mood description (e.g., `feat(auth): add JWT validation`). Keep under 50 characters.
5. Write the Body (if the change is complex): Explain what and why, wrapping at 72 characters.
6. Write the Footer: Include issue numbers or "BREAKING CHANGE" if applicable.

## Rules

- Always use the imperative mood in the subject line (e.g., "add feature", not "added feature" or "adds feature").
- Keep the subject line concise (under 50 chars).
- The body should explain the *why*, not just repeat the *what* (the diff already shows the what).

## Output

Return the formatted Git Commit Message in a code block, ready to be copied and pasted.
