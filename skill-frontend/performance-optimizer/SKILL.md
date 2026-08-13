# Performance Optimizer

## Purpose

Identify and fix frontend performance issues — improving load time, rendering speed, and runtime efficiency in a web application.

## When to Use

Use this skill when the user asks Claude to:

- Optimize a slow-loading React component or page
- Reduce unnecessary re-renders
- Improve Core Web Vitals (LCP, CLS, FID/INP)
- Optimize images, fonts, or third-party scripts
- Audit and fix bundle size issues
- Implement code splitting or lazy loading

## Inputs

- The code, component, or page to optimize
- Specific performance complaint or metric (optional)
- Framework: React, Next.js, Vite, plain JS (optional)
- Current bundle analysis or Lighthouse report (optional)

## Workflow

1. Identify the type of performance issue:
   - **Load performance**: bundle size, render-blocking resources, image optimization
   - **Runtime performance**: unnecessary re-renders, expensive computations, memory leaks
   - **Perceived performance**: loading states, skeleton screens, progressive loading
2. Analyze the code for specific issues:
   - Missing `useMemo`, `useCallback`, or `React.memo` where they help
   - Fetching data that could be cached
   - Images without `width`/`height`, `loading="lazy"`, or modern formats
   - Components imported but never code-split
   - Expensive operations in the render path
3. Prioritize fixes by impact — address the highest-impact issues first.
4. Apply each fix with a clear explanation of why it helps.
5. Warn against premature optimization — only fix what is measurably slow.
6. Return the optimized code with a list of changes made.

## Rules

- Do not add `useMemo` or `useCallback` everywhere — only where the performance benefit is real.
- Always explain why an optimization helps — not just what to change.
- Prioritize perceived performance when load time cannot be easily reduced.
- Do not break functionality in the name of optimization.
- Flag optimizations that require measurement before and after (e.g., bundle size changes).
- Prefer built-in browser and framework features over third-party libraries for performance.

## Output

Return:
1. **Optimized code** — in a labeled code block
2. **Changes made** — a bullet list of each optimization and why it improves performance
3. **Measure** — note which changes should be measured to confirm their impact
