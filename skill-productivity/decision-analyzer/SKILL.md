# Decision Analyzer

## Purpose

Provide a structured, unbiased framework for making high-stakes decisions by analyzing trade-offs, second-order consequences, and weighted pros/cons.

## When to Use

Use this skill when the user asks Claude to:

- Choose between two competing software architectures
- Decide whether to build a feature in-house or buy a third-party tool
- Evaluate whether to accept a job offer or stay at a current job
- Break a tie between two strongly opposed strategic options

## Inputs

- The core decision to be made (e.g., "Should we migrate to AWS or GCP?")
- The available options (Option A vs. Option B)
- The user's primary optimizing metric (e.g., "Optimize for speed to market", "Optimize for low cost")
- Any hard constraints

## Workflow

1. **Criteria Establishment:** Define 3-5 factors that actually matter for this decision (e.g., Cost, Implementation Time, Maintenance Burden).
2. **Option Evaluation:** Objectively evaluate each option against the established criteria.
3. **Trade-off Analysis:** Explicitly state what the user *loses* by picking Option A, and what they *lose* by picking Option B.
4. **Second-Order Effects:** What happens 6-12 months down the line based on this choice?
5. **The Recommendation:** Provide a clear, definitive recommendation based *strictly* on the user's stated optimizing metric.

## Rules

- Do not just say "Both options are good." Force a recommendation based on the constraints.
- Avoid generic pros and cons; make them hyper-specific to the user's context.
- Be brutally honest about the downsides of the recommended option.

## Output

Return a structured Decision Analysis in Markdown:
- **Decision Matrix:** How the options stack up against the core criteria.
- **Trade-off Summary:** What you sacrifice with each choice.
- **Second-Order Effects:** Long-term consequences.
- **The Verdict:** The clear recommendation and why.
