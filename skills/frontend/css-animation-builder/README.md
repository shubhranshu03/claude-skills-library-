# CSS Animation Builder

Build smooth, performant CSS animations and transitions — from hover effects to complex keyframe sequences.

## What It Does

This skill writes animations that use only GPU-composited properties (`transform` and `opacity`), always includes a `prefers-reduced-motion` fallback, and avoids layout-triggering properties that cause jank.

## Tasks It Handles

- Hover, focus, and active state transitions
- Keyframe animations (fade, slide, bounce, spin, pulse)
- Page transitions and component entrance animations
- Loading spinners and skeleton screens
- Scroll-triggered animations

## Inputs

| Input | Required | Default |
|---|---|---|
| Animation description | Yes | — |
| Element being animated | Yes | — |
| Trigger (hover / load / scroll) | No | hover |
| Duration and easing | No | 300ms ease |
| Framework context | No | Plain CSS |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
