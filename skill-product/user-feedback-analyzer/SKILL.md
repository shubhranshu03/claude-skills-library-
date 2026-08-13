# User Feedback Analyzer

## Purpose

Synthesize qualitative user feedback (interviews, surveys, app reviews, support tickets) into actionable product insights, bug reports, and feature requests.

## When to Use

Use this skill when the user asks Claude to:

- Analyze a transcript from a 45-minute user interview
- Extract common themes from 100 App Store reviews
- Summarize a dump of Zendesk/Intercom support tickets
- Find the "signal in the noise" of an NPS survey

## Inputs

- The raw feedback data (transcripts, CSV exports, text dumps)
- The source of the feedback (e.g., App Store, B2B User Interview, NPS Survey)
- The primary goal of the analysis (e.g., "Find the biggest UX pain points", "Identify why people are churning")

## Workflow

1. **Categorization:** Group the raw data into buckets:
   - *Bugs/Defects* (Things that are broken)
   - *UX Friction* (Things that are confusing or difficult)
   - *Feature Requests* (Things users want added)
   - *Positive Sentiment* (What users love)
2. **Root Cause Extraction:** Look past what the user *says* they want (e.g., "I want a faster export button") to find the *root problem* (e.g., "The user is forced to export data frequently because the dashboard lacks a specific visualization").
3. **Frequency & Severity Scoring:** Identify which issues were mentioned most often, and which issues cause the most severe pain (e.g., blocking a core workflow).
4. **Actionable Summarization:** Translate the insights into specific recommendations for the Product and Engineering teams.

## Rules

- Never invent feedback. Only summarize what is explicitly stated in the provided data.
- Include direct quotes from the raw data to back up major claims.
- Differentiate between loud minority complaints and systemic issues.

## Output

Return a structured Feedback Analysis in Markdown:
- **Executive Summary:** The top 3 takeaways.
- **Key Pain Points (Ranked):** The biggest issues, categorized by severity, with direct user quotes.
- **Feature Requests (Root Cause Analysis):** What users asked for vs. the actual problem they are trying to solve.
- **Action Items:** Recommendations for the roadmap or sprint backlog.
