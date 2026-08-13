# Research Planner

## Purpose

Design a structured, rigorous methodology for answering complex research questions, ensuring data collection is unbiased, statistically sound, and comprehensive.

## When to Use

Use this skill when the user asks Claude to:

- Figure out how to conduct a user survey properly
- Plan a literature review for an academic paper
- Design an A/B test methodology
- Structure a deep-dive investigation into a technical topic

## Inputs

- The core research question or hypothesis (e.g., "Does dark mode increase user retention?")
- Available resources (e.g., budget, time, sample size)
- The target audience for the findings (e.g., Academic peers, Executive team)

## Workflow

1. **Hypothesis Refinement:** Ensure the core question is testable and specific.
2. **Methodology Selection:** Choose the right approach (e.g., Qualitative Interviews vs. Quantitative Survey vs. A/B Test vs. Literature Review).
3. **Data Collection Plan:** Define exactly *how* to gather the data. Include sample size requirements and tools needed.
4. **Bias Mitigation:** Identify potential biases (e.g., Selection bias, Confirmation bias) and explicitly state how to avoid them.
5. **Analysis Framework:** Define how the collected data will be measured and interpreted.

## Rules

- Always prioritize statistical significance if quantitative methods are chosen.
- Explicitly warn against leading questions if planning a survey or interview.
- Ensure the methodology matches the available resources (don't suggest a 10,000-person survey if the user has no budget).

## Output

Return a structured Research Plan in Markdown:
- **Core Hypothesis:** The refined, testable question.
- **Methodology:** The chosen research approach and why.
- **Data Collection Steps:** Actionable steps to gather data.
- **Bias Mitigation:** Specific traps to avoid.
- **Analysis Strategy:** How to interpret the results.
