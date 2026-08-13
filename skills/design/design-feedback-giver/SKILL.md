# Design Feedback Giver

## Purpose

Provide constructive, objective, and actionable feedback on a UI/UX design, visual asset, or layout, focusing on usability, hierarchy, and alignment with goals rather than subjective taste.

## When to Use

Use this skill when the user asks Claude to:

- Critique a UI mockup or wireframe
- Review a landing page design
- Provide feedback on a logo or branding asset
- Evaluate a design against specific business goals
- Identify usability or accessibility issues in a design

## Inputs

- A description of the design (or an uploaded image/mockup if supported by the interface)
- The primary goal of the design (e.g., "Drive signups", "Look premium")
- The target audience
- Specific areas the user wants feedback on (optional)

## Workflow

1. Analyze the design against the stated primary goal. Does the design actively support that goal?
2. Evaluate Visual Hierarchy: Is the most important element the most prominent? Is the eye guided logically through the design?
3. Evaluate Usability/UX: Are interactive elements clear? Is the navigation intuitive? Is text legible?
4. Evaluate Aesthetics/Brand: Does the visual style (colors, typography, spacing) match the intended vibe or brand guidelines?
5. Structure the feedback using the "Start/Stop/Continue" or a similar constructive framework.
6. Provide *actionable* suggestions. Instead of "It looks cluttered," say "Increase the negative space between the header and the main content to reduce clutter."
7. Acknowledge what works well to maintain a balanced, collaborative tone.

## Rules

- Base feedback on principles (hierarchy, contrast, alignment, usability), not subjective opinions ("I don't like blue").
- Always relate feedback back to the business goal or user need.
- Be specific about *where* the issue is and *how* to potentially fix it.
- Never be purely negative; always highlight successful elements of the design.
- If evaluating UX, consider accessibility (contrast ratios, tap target sizes).

## Output

Return structured Design Feedback in Markdown, including:
- Overall Impression (related to the goal)
- What's Working Well (Strengths)
- Areas for Improvement (Categorized by Hierarchy, Usability, Visuals)
- Actionable Recommendations
