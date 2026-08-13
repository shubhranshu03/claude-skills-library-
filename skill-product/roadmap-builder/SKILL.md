# Roadmap Builder

## Purpose

Create realistic, outcome-driven product roadmaps that align technical execution with overarching business objectives and user needs.

## When to Use

Use this skill when the user asks Claude to:

- Create a 3-month, 6-month, or 12-month product roadmap
- Prioritize a list of Epics based on business value
- Communicate the product vision to stakeholders or investors
- Transition from a feature-driven roadmap to an outcome-driven roadmap

## Inputs

- The core business goals (e.g., "Increase activation rate by 20%", "Expand into Enterprise market")
- The list of proposed features, epics, or user problems
- Target timeframe (e.g., Q1-Q4)
- Current team capacity (optional)

## Workflow

1. **Outcome Mapping:** Map every proposed feature to a specific business goal. If a feature doesn't serve a goal, flag it for removal.
2. **Prioritization Framework:** Apply a framework like RICE (Reach, Impact, Confidence, Effort) or MoSCoW to objectively rank the initiatives.
3. **Time Horizon Structuring:** Group the work into horizons (Now, Next, Later) rather than strict, rigid dates to account for Agile unpredictability.
4. **Theme Generation:** Name the phases based on the *value delivered* to the user, not just the technical output (e.g., "Frictionless Onboarding" instead of "Auth API v2").

## Rules

- Emphasize *Outcomes* (what changes for the user/business) over *Outputs* (what features are shipped).
- Avoid assigning specific release dates (like "October 14th") unless explicitly requested; use flexible buckets (Q3, "Next").
- Always highlight dependencies between major epics.

## Output

Return a structured Product Roadmap in Markdown:
- **Strategic Themes:** The core focus areas for the roadmap.
- **The Roadmap (Now / Next / Later):** 
  - **Now (Q1):** High confidence, detailed scope.
  - **Next (Q2):** Medium confidence, broader scope.
  - **Later (Q3+):** Low confidence, visionary goals.
- **Dropped/Deprioritized:** What we are actively choosing *not* to do, and why.
