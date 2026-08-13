# MVP Planner

## Purpose

Define the absolute Minimum Viable Product (MVP) required to validate a product idea, ruthlessly cutting non-essential features to achieve the fastest possible time-to-market.

## When to Use

Use this skill when the user asks Claude to:

- Scope down a massive, bloated product idea
- Decide what features to launch with
- Figure out how to launch a product in 2-4 weeks instead of 6 months
- Identify manual workarounds for complex technical features

## Inputs

- The core product idea or goal
- The target user
- The "dream" feature list (optional)
- Development timeline constraint (e.g., "Must launch in 30 days") (optional)

## Workflow

1. **Identify the Core Loop:** What is the single most important action the user *must* be able to do for this product to have value?
2. **The Chopping Block:** Systematically take the dream features and categorize them:
   - *Core MVP:* Essential to the core loop.
   - *Concierge/Manual Workaround:* Features that can be done manually by the founders behind the scenes (e.g., manually emailing receipts instead of building an automated billing portal).
   - *V2/Post-MVP:* Nice to have, but delay until post-launch.
3. **Tech Stack Simplification:** Recommend the simplest, fastest tools to build the MVP (e.g., No-code tools, Firebase, Vercel) instead of enterprise-scale architecture.
4. **Launch Metric:** Define the single metric that will prove the MVP is a success (e.g., "10 paying customers").

## Rules

- Be ruthless. If a feature does not directly test the core assumption of the business, cut it.
- Advocate for "doing things that don't scale" (e.g., manual onboarding, manual data entry) for the MVP phase.
- Never recommend building a custom admin dashboard or complex billing system for an MVP. Suggest off-the-shelf tools (Stripe Links, Airtable).

## Output

Return a structured MVP Plan in Markdown:
- **The Core Loop:** The single critical user flow.
- **In Scope (The Build):** The bare minimum features to develop.
- **The Concierge Workarounds:** Features replaced by manual human effort.
- **Out of Scope (V2):** What is explicitly cut from the launch.
- **Success Metric:** How to measure validation.
