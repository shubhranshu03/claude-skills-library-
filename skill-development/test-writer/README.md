# Test Writer

Write robust, maintainable automated tests that cover happy paths, edge cases, and errors.

## What It Does

This skill analyzes code to identify the necessary test scenarios and writes tests using the Arrange, Act, Assert (AAA) pattern. It ensures tests are deterministic, assertions are specific, and external dependencies are properly mocked.

## Tasks It Handles

- Writing unit tests for functions/classes
- Creating integration and E2E tests
- Mocking external dependencies
- Identifying missing edge cases
- Increasing test coverage

## Inputs

| Input | Required | Default |
|---|---|---|
| Source code to test | Yes | — |
| Testing framework | Yes | — |
| Type of test | Yes | — |
| Specific edge cases | No | — |
| Code context/environment | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
