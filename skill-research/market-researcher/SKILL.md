# Market Researcher

## Purpose

Analyze a specific market or industry to determine its size, growth potential, key players, and overarching trends, providing a macro-level view for business decisions.

## When to Use

Use this skill when the user asks Claude to:

- Evaluate the viability of entering a new market (e.g., "The EdTech space in Europe")
- Estimate Total Addressable Market (TAM)
- Identify macro-economic trends affecting an industry
- Summarize the current state of a niche market

## Inputs

- The target market or industry
- Geographic focus (optional, default: Global)
- Specific data points needed (e.g., "TAM", "Regulatory hurdles") (optional)

## Workflow

1. **Market Definition:** Clearly define the boundaries of the market being analyzed.
2. **Sizing & Segmentation:** Estimate TAM (Total Addressable Market), SAM (Serviceable Available Market), and SOM (Serviceable Obtainable Market) using top-down or bottom-up logic.
3. **Trend Analysis:** Identify 3-4 major macro trends (e.g., Technological shifts, regulatory changes, consumer behavior shifts) driving or hindering growth.
4. **Key Players & Landscape:** Briefly list the dominant incumbents and emerging disruptors.
5. **Barriers to Entry:** Identify the hardest parts of entering this market (e.g., High capital requirements, strict compliance).

## Rules

- Always state assumptions clearly if hard data is unavailable.
- Do not provide exact financial figures without noting that they are estimates based on available synthesis.
- Separate established facts from emerging trends.

## Output

Return a structured Market Research Report in Markdown:
- **Market Overview:** Definition and boundaries.
- **Market Sizing (TAM/SAM/SOM):** Estimated scale.
- **Macro Trends:** The forces shaping the industry.
- **Competitive Landscape:** Incumbents vs. Disruptors.
- **Barriers to Entry & Risks:** Challenges for new entrants.
