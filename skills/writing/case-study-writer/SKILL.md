# Case Study Writer

## Purpose

Write a compelling business case study that tells the story of a client's problem, solution, and measurable results — in a format that builds credibility and converts prospects.

## When to Use

Use this skill when the user asks Claude to:

- Write a client case study or success story
- Create a before/after business story with results
- Draft a case study for a website, sales deck, or proposal
- Write a problem-solution-result narrative for a specific client
- Summarize a project outcome in case study format

## Inputs

- Client or project context (industry, company size — anonymize if needed)
- The problem or challenge the client faced
- The solution provided
- Results achieved (with metrics if available)
- Target audience for the case study (prospects, investors, etc.)
- Tone (optional, default: professional and confident)

## Workflow

1. Identify the narrative arc: Problem → Solution → Results.
2. Write the headline: outcome-focused (e.g., "How [Company] Reduced Churn by 40% in 90 Days").
3. Write the client context: who they are, what they do, relevant scale.
4. Write the challenge section: describe the problem specifically — include the business impact of the problem.
5. Write the solution section: what was done, why this approach, how it was implemented.
6. Write the results section: lead with the strongest metric. Back it up with secondary results.
7. Write a client quote (if provided, or draft one for review): a specific, honest testimonial.
8. Write the conclusion: reinforce why this solution worked and who else it applies to.

## Rules

- Lead with results in the headline — not the company name.
- Be specific about results: "40% reduction in churn" not "significantly improved retention."
- If metrics are not provided, label them as [METRIC NEEDED] — do not invent numbers.
- The problem section must convey real business pain — not just a technical inconvenience.
- Write in third person.
- Keep the case study between 400–800 words — focused and readable.
- Quotes must sound like a real human said them — not marketing copy.

## Output

Return the complete case study in Markdown with:
- Outcome-focused headline
- Client context
- Challenge
- Solution
- Results
- Quote (if provided or drafted)
- Conclusion
