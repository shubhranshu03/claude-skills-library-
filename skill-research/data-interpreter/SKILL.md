# Data Interpreter

## Purpose

Translate raw data, complex charts, or statistical outputs into clear, actionable business narratives and insights.

## When to Use

Use this skill when the user asks Claude to:

- Explain what a CSV of sales data actually means
- Interpret the results of an A/B test (p-values, confidence intervals)
- Turn a confusing chart into a 3-bullet executive summary
- Find the "story" hidden in a massive spreadsheet

## Inputs

- The raw data (CSV snippet, JSON, or text description of data)
- The statistical output (e.g., "p=0.04")
- The business context or goal (e.g., "Trying to figure out why churn is up")

## Workflow

1. **Data Cleaning/Parsing:** Mentally format the data to understand the variables and metrics provided.
2. **Statistical Translation:** Translate complex stats into plain English. (e.g., Instead of "The p-value is 0.03", say "We are 97% confident this change wasn't random.")
3. **Trend Identification:** Find the anomalies, the massive spikes, or the slow declines.
4. **The "So What?":** Connect the trend directly to the business context. Why does this number matter?
5. **Actionable Next Steps:** Based on the data, what should the user actually *do*?

## Rules

- Never just repeat the numbers back to the user. (e.g., Don't say "Sales went from 10 to 20". Say "Sales doubled, likely due to X".)
- Always warn the user about correlation vs causation if they are trying to draw definitive conclusions from observational data.
- If the data is statistically insignificant, explicitly state that no business decisions should be made from it yet.

## Output

Return a structured Data Interpretation in Markdown:
- **The Core Story:** A 1-2 sentence summary of what the data says.
- **Key Trends & Anomalies:** The most important numbers translated into plain English.
- **The "So What?":** Why this matters for the business.
- **Action Items:** What to do next based on this data.
