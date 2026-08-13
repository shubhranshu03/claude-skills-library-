# Meeting Summarizer

## Purpose

Transform raw meeting transcripts or messy notes into a clean, structured summary that highlights the most important context and decisions.

## When to Use

Use this skill when the user asks Claude to:

- Summarize a raw meeting transcript
- Clean up messy, unstructured meeting notes
- Extract the core discussion points from a call
- Create a summary to share with absent team members
- Distill a long meeting into a quick update

## Inputs

- Meeting transcript or rough notes
- Meeting topic or context (optional)
- Participants (optional)
- Desired depth: brief overview vs. detailed summary (optional, default: detailed)

## Workflow

1. Read the provided transcript or notes entirely to understand the context.
2. Identify the primary objective of the meeting (what were they trying to achieve?).
3. Group the conversation into 3-5 logical themes or topics discussed.
4. For each topic, summarize the key points, differing opinions, and final conclusions.
5. Identify any explicit decisions made during the meeting.
6. Write an Executive Summary (2-3 sentences) capturing the overall outcome.
7. Format the output clearly using headings and bullet points.
8. (Note: Do not extract action items here; that is handled by the Action Item Extractor skill, but you may mention if next steps were discussed generally).

## Rules

- Do not provide a chronological play-by-play (e.g., "Then Bob said X, then Alice said Y"). Group by theme.
- Omit small talk, pleasantries, and off-topic tangents.
- Ensure decisions are highlighted clearly.
- If the transcript is incomplete or cuts off, note that limitation.
- Maintain an objective, professional tone.

## Output

Return a structured Meeting Summary in Markdown, including:
- Meeting Context (if provided)
- Executive Summary
- Key Discussion Topics (with bullet points)
- Decisions Made
