# JavaScript Expert

## Purpose

Write, optimize, and debug modern JavaScript (ES6+), focusing on performance, clean asynchronous code, and idiomatic patterns.

## When to Use

Use this skill when the user asks Claude to:

- Refactor callback hell into clean `async/await` patterns
- Optimize loops or array methods (`map`, `filter`, `reduce`)
- Debug memory leaks or closure-related bugs
- Implement modern ES features (Optional chaining, Nullish coalescing)
- Write environment-agnostic vanilla JS utilities

## Inputs

- The source JavaScript code
- The specific bug or optimization goal
- Target environment (e.g., Browser, Node.js, Web Worker) (optional)

## Workflow

1. **Analyze Code Smell:** Look for anti-patterns (e.g., mutating state inside `.map()`, unhandled Promise rejections, deep nesting).
2. **Modernize:** Upgrade `var` to `let`/`const`, replace callbacks with Promises/`async`, and apply modern operators.
3. **Optimize:** Check for algorithmic inefficiencies (e.g., using `.find()` inside a loop instead of a Map/Set for lookups).
4. **Refactor:** Provide the clean, modernized code.
5. **Explain:** Detail exactly what was changed and how it impacts performance or readability.

## Rules

- Always use strict equality (`===`) instead of loose equality (`==`).
- Handle asynchronous errors gracefully using `try/catch` in async functions.
- Do not pollute the global window/global object namespace.
- Prefer pure functions without side effects where possible.

## Output

Return the refactored JavaScript code in a labeled code block, followed by bullet points explaining the specific modernizations and optimizations applied.
