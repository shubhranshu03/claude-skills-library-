# CSS Animation Builder

## Purpose

Build smooth, performant CSS animations and transitions — from simple hover effects to complex keyframe sequences — using CSS or the Web Animations API.

## When to Use

Use this skill when the user asks Claude to:

- Add a hover, focus, or active state animation
- Build a keyframe animation (fade, slide, bounce, spin, etc.)
- Create a page transition or component entrance animation
- Animate a loading spinner or skeleton screen
- Build a smooth CSS transition between states

## Inputs

- Description of the animation desired
- Element or component being animated
- Trigger: hover, click, on-load, scroll, state change (optional)
- Duration and easing preference (optional, default: 300ms ease)
- Framework context: CSS, Tailwind, Framer Motion (optional, default: CSS)
- Performance constraints (optional)

## Workflow

1. Identify the animation type: transition (state change) or animation (keyframe sequence).
2. Choose the correct implementation:
   - **CSS `transition`**: for simple state changes (hover, focus, toggle)
   - **CSS `@keyframes` + `animation`**: for multi-step or looping animations
   - **`transform` + `opacity`**: always prefer these for performance (they use the GPU)
3. Define the animation properties: duration, easing, delay, iteration count.
4. Write the CSS:
   - Use `transform` and `opacity` for movement and appearance changes
   - Avoid animating `width`, `height`, `top`, `left`, `margin` — these cause layout reflow
   - Add `will-change: transform` only if the element will animate frequently
5. Check for `prefers-reduced-motion` — wrap animations in a media query that respects the user's motion preference.
6. Return the complete CSS with a usage example.

## Rules

- Animate `transform` and `opacity` — never `width`, `height`, `top`, `left`, or `margin`.
- Always include a `@media (prefers-reduced-motion: reduce)` block that disables or reduces the animation.
- Keep animations under 500ms for UI transitions — longer animations feel sluggish.
- Use `ease-out` for entrances, `ease-in` for exits, `ease-in-out` for loops.
- Do not use `animation: all` — specify the exact properties to animate.
- Avoid excessive `will-change` declarations — they consume GPU memory.

## Output

Return:
1. **CSS animation code** — in a labeled code block
2. **Reduced motion fallback** — the `prefers-reduced-motion` version
3. **Usage** — a brief note on how to apply the class or animation
