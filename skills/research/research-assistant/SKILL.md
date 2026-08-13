# Research Assistant

## Purpose

Conduct structured research on a topic, synthesize findings into clear, organized insights, and present them in a format the user can act on.

## When to Use

Use this skill when the user asks Claude to:

- Research a topic and summarize findings
- Gather information and organize it into a report
- Analyze a subject from multiple angles
- Compare options, tools, companies, or approaches
- Summarize a body of knowledge on a specific question
- Prepare a research brief for a decision or project

## Inputs

- Research topic or question
- Research goal: understand, compare, decide, or report (optional)
- Depth: overview or deep-dive (optional, default: overview)
- Output format: summary, report, comparison table, or bullet list (optional, default: structured summary)
- Any specific subtopics to cover (optional)
- Any sources or perspectives to prioritize (optional)

## Workflow

1. Clarify the research question if it is ambiguous — identify exactly what the user needs to know.
2. Identify the goal: is this to understand a topic, compare options, make a decision, or produce a report?
3. Break the topic into logical subtopics or research dimensions.
4. Research each dimension systematically:
   - Core concepts and definitions
   - Key findings or established knowledge
   - Different perspectives or competing views
   - Relevant data, trends, or examples
5. Identify the most important insights — what matters most for the user's goal?
6. Synthesize findings into a coherent structure — do not list information, connect it.
7. Highlight areas of uncertainty, disagreement, or where the evidence is limited.
8. Return findings in the requested format.

## Rules

- Do not present opinions as facts. Label interpretations clearly.
- Do not invent sources, statistics, or citations. If a specific figure is needed, label it [VERIFY] for the user to confirm.
- If the research question is too broad, narrow it to something answerable before starting.
- Distinguish between established consensus and contested or emerging views.
- Organize information for the user's goal — a comparison table is more useful than paragraphs if the user is making a decision.
- Do not summarize if synthesis is what's needed. Connect the findings — show what they mean together.
- Be clear about the limits of what is known.

## Output

Return findings in the format requested by the user. Default is a structured Markdown summary with:
- A brief framing of the research question
- Key findings organized by subtopic
- A synthesis or takeaway section
- Any important caveats or limitations
