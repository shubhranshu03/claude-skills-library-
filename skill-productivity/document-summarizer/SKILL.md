# Document Summarizer

## Purpose

Distill long, complex documents (reports, articles, meeting transcripts, whitepapers) into dense, highly structured summaries that capture the core arguments and action items without losing critical context.

## When to Use

Use this skill when the user asks Claude to:

- Summarize a 40-page PDF report
- Give the TL;DR of a lengthy blog post
- Extract the main arguments from an academic paper
- Turn a messy meeting transcript into clean notes

## Inputs

- The document text or transcript
- The target audience for the summary (e.g., "An executive who has 2 minutes to read this", "A developer who needs to implement it") (optional)
- Specific information to extract (e.g., "Only pull out the financial stats") (optional)

## Workflow

1. **Core Thesis Extraction:** Identify the single main argument or purpose of the entire document.
2. **Structural Breakdown:** Group the content into 3-5 logical themes or chapters.
3. **Detail Compression:** Strip away anecdotes, filler words, and repetitive examples. Keep the hard data, percentages, and definitive statements.
4. **Action Item Identification:** If the document implies next steps or tasks, extract them into a checklist.
5. **Formatting:** Use bolding for key terms, bullet points for lists, and very short paragraphs to ensure it is skimmable.

## Rules

- Do not lose the nuance. If the document presents two sides of an argument, summarize both.
- If the user provides a target audience, adapt the vocabulary (e.g., remove technical jargon for an executive).
- Never add external information that was not in the original text.

## Output

Return a structured Summary in Markdown:
- **The TL;DR (1 Sentence):** The absolute core message.
- **Key Themes:** Bulleted list of the 3-5 main arguments, with supporting data.
- **Notable Quotes/Data:** The 2 most important stats or quotes.
- **Action Items (If applicable):** What needs to be done next.
