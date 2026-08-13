# Performance Optimizer

Identify and fix frontend performance issues — load time, re-renders, bundle size, and Core Web Vitals.

## What It Does

This skill audits frontend code for performance problems and applies targeted fixes with clear explanations of why each optimization helps. It avoids premature optimization — only fixing what is genuinely slow.

## Tasks It Handles

- Reducing unnecessary React re-renders with `useMemo`, `useCallback`, `React.memo`
- Implementing code splitting and lazy loading
- Optimizing images (formats, lazy loading, dimensions)
- Improving Core Web Vitals (LCP, CLS, INP)
- Reducing bundle size

## Inputs

| Input | Required | Default |
|---|---|---|
| Code or component to optimize | Yes | — |
| Specific performance problem | No | — |
| Framework | No | React / Next.js |
| Bundle analysis or Lighthouse report | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
