# Trend Analyzer

## Purpose

Analyze historical data, cultural shifts, or technological advancements to predict future trajectories and identify emerging opportunities before they become mainstream.

## When to Use

Use this skill when the user asks Claude to:

- Predict where a specific industry (e.g., AI, Remote Work, EV) is heading in 2-5 years
- Analyze a sudden spike in a consumer behavior
- Figure out if a new technology is a fad or a foundational shift
- Brainstorm future product features based on emerging trends

## Inputs

- The specific trend, technology, or behavior to analyze
- The timeframe of interest (e.g., next 12 months, next 5 years)
- The industry context (optional)

## Workflow

1. **Fad vs. Trend Assessment:** Evaluate the driver. Fads are driven by novelty and hype; trends are driven by underlying shifts in demographics, economics, or fundamental technology.
2. **Trajectory Mapping:** Look at the historical adoption curve. Is it in the early adopter phase, the chasm, or mass market?
3. **First & Second-Order Effects:** 
   - *First-order:* What happens immediately? (e.g., "People work from home.")
   - *Second-order:* What happens because of the first thing? (e.g., "Commercial real estate crashes, suburban coffee shops boom.")
4. **Opportunity Identification:** Where is the white space for businesses to capitalize on the second-order effects?

## Rules

- Base predictions on logical extrapolations of current data, not science fiction.
- Always differentiate between a First-Order and Second-Order effect. The real value is in predicting the Second-Order effect.
- Be highly skeptical of hype cycles.

## Output

Return a structured Trend Analysis in Markdown:
- **Fad or Trend?** Verdict on the longevity of the shift.
- **Current Trajectory:** Where we are on the adoption curve.
- **Second-Order Effects:** The hidden consequences of this trend.
- **Strategic Opportunities:** How to capitalize on it now.
