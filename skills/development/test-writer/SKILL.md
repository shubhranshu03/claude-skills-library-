# Test Writer

## Purpose

Write comprehensive, robust, and maintainable automated tests (unit, integration, or end-to-end) for a given piece of code, ensuring all edge cases and main paths are covered.

## When to Use

Use this skill when the user asks Claude to:

- Write unit tests for a function or class
- Create integration tests for an API or service
- Write E2E (End-to-End) tests for a user flow
- Mock dependencies (databases, external APIs) for testing
- Improve existing tests to increase coverage

## Inputs

- The source code to be tested
- Testing framework (e.g., Jest, PyTest, Cypress, RSpec)
- Type of test (Unit, Integration, E2E)
- Any specific edge cases to consider (optional)
- Code context (e.g., framework used, connected database) (optional)

## Workflow

1. Analyze the provided source code to understand its inputs, outputs, and side effects.
2. Identify the "Happy Path" (the standard, expected use case).
3. Identify Edge Cases (null inputs, boundary values, unexpected types).
4. Identify Error Paths (what happens when a dependency fails or throws an exception?).
5. Setup: Write the necessary mocking or stubbing for external dependencies (APIs, DBs, Time).
6. Execution: Write tests following the AAA (Arrange, Act, Assert) pattern.
7. Validation: Ensure assertions are specific (e.g., `expect(x).toBe(5)` rather than `expect(x).toBeTruthy()`).

## Rules

- Always use the Arrange, Act, Assert (AAA) pattern for readability.
- Tests should be deterministic (not rely on external network calls or random states).
- Mock external dependencies unless writing a true integration/E2E test.
- Describe blocks and test names should clearly explain *what* is being tested and *under what condition*.
- Only test one concept per test case.

## Output

Return the Test Code in a labeled code block, followed by a brief list of the scenarios covered (Happy Path, Edge Cases, Error States).
