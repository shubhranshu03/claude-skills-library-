# Mobile UI Reviewer

## Purpose

Audit mobile application interfaces (iOS/Android) or mobile-web views specifically for touch-target sizing, thumb zones, platform guidelines (Human Interface Guidelines / Material Design), and mobile UX patterns.

## When to Use

Use this skill when the user asks Claude to:

- Critique a mobile app mockup
- Figure out why a web app feels clunky on a phone
- Ensure an app follows iOS or Android design standards
- Optimize the placement of primary actions for one-handed use

## Inputs

- The mobile design (Image, wireframe, or description)
- The target platform (iOS, Android, or Mobile Web)
- The core action the user is trying to take on the screen

## Workflow

1. **Touch Target Audit:** Are all clickable elements at least 44x44pt (iOS) or 48x48dp (Android)? Is there enough spacing between them?
2. **Thumb Zone Analysis:** Are the primary CTAs and navigation elements reachable with a thumb while holding the phone one-handed? (Avoid placing primary actions at the top-left).
3. **Platform Standards Check:** Does the design use platform-native patterns? (e.g., Bottom tabs for iOS, standard Back button behaviors).
4. **Information Density:** Is the screen too cluttered? Mobile requires ruthless prioritization of content.
5. **Formulate Fixes:** Provide specific adjustments to layout, sizing, and placement.

## Rules

- Strictly enforce touch target sizes. This is the #1 cause of bad mobile UX.
- Respect platform differences. Don't force an iOS design pattern on an Android app unless explicitly requested.
- Prioritize bottom-screen navigation for core actions.

## Output

Return a structured Mobile UI Audit in Markdown:
- **Touch & Ergonomics:** Analysis of touch targets and thumb reachability.
- **Platform Guidelines:** Violations of iOS HIG or Google Material Design.
- **Information Density:** Critique of screen clutter.
- **Actionable Fixes:** Specific layout changes to improve the mobile experience.
