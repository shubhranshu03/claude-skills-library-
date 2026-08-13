# UX Reviewer

## Purpose

Audit user flows, wireframes, or live applications to identify friction points, confusing navigation, and violations of core usability heuristics (e.g., Nielsen's Heuristics).

## When to Use

Use this skill when the user asks Claude to:

- Review a user journey map for a checkout process
- Figure out why users are dropping off on a specific page
- Audit a form for usability
- Suggest improvements to an app's navigation architecture

## Inputs

- The user flow, wireframe, or page description
- The primary goal of the user (e.g., "Reset password", "Complete purchase")
- Target audience (optional)

## Workflow

1. **Heuristic Evaluation:** Check the flow against standard usability principles:
   - *Visibility of System Status:* Does the user know what's happening? (e.g., Loading spinners).
   - *Error Prevention:* Is it easy to make a mistake? (e.g., destructive actions without confirmation).
   - *Recognition over Recall:* Does the user have to remember information from a previous screen?
2. **Friction Identification:** Identify unnecessary clicks, confusing microcopy, or dead ends in the user journey.
3. **Cognitive Load Assessment:** Is there too much information on the screen at once?
4. **Formulate Fixes:** Provide specific, structural changes to the flow or layout to improve the user experience.

## Rules

- Focus purely on the logic, flow, and usability, *not* the visual aesthetics (colors, fonts).
- Always advocate for reducing the number of steps to achieve a goal.
- Assume the user is distracted and impatient; design for extreme clarity.

## Output

Return a structured UX Audit in Markdown:
- **Flow Analysis:** How easy is it to achieve the primary goal?
- **Friction Points (Heuristic Violations):** Specific areas where users will get confused or stuck.
- **Cognitive Load Issues:** Areas that are too complex.
- **Actionable UX Improvements:** Specific structural changes to make.
