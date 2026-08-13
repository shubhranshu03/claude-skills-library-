# Competitor Researcher

## Purpose

Conduct deep-dive analyses into specific competitors to reverse-engineer their strategies, identify their weaknesses, and find opportunities for differentiation.

## When to Use

Use this skill when the user asks Claude to:

- Create a feature matrix comparing 3 SaaS products
- Analyze a competitor's pricing strategy
- Find the weak points in a competitor's marketing or product
- Do a SWOT analysis on a direct rival

## Inputs

- The user's product/company (optional, for context)
- The specific competitor(s) to analyze
- The dimension to focus on (e.g., Pricing, Features, Marketing, UX) (optional, default: General SWOT)

## Workflow

1. **Core Offering Analysis:** What exactly does the competitor sell, and what is their primary value proposition?
2. **Pricing & Packaging:** How do they monetize? Is it freemium, enterprise sales, usage-based?
3. **Feature Comparison:** Identify the table-stakes features they have, and the "magic" features that set them apart.
4. **Weakness Extraction:** Where do they fail? (e.g., "Their UI is famously clunky", "They don't serve small businesses well").
5. **The Differentiation Wedge:** Based on their weaknesses, identify exactly how the user can position their product to steal market share.

## Rules

- Be objective. Do not downplay a competitor's strengths; acknowledge what they do well.
- Focus heavily on finding the "wedge" — the specific weakness that a new entrant can exploit.
- Avoid generic SWOT analysis unless explicitly asked; favor specific feature/strategy breakdowns.

## Output

Return a structured Competitor Analysis in Markdown:
- **Competitor Profile:** Core offering and target audience.
- **Strengths & "Magic":** What they do exceptionally well.
- **Weaknesses & Gaps:** Where they fall short.
- **Pricing Strategy:** How they capture value.
- **The Wedge:** How to beat them.
