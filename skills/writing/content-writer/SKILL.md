# Content Writer

## Purpose

Write clear, well-structured, and engaging content based on the user's topic, target audience, and desired outcome.

## When to Use

Use this skill when the user asks Claude to:

- Write an article or blog post
- Create educational or informational content
- Turn a rough idea into a structured piece
- Improve the clarity of existing content
- Create long-form written content on any topic

## Inputs

- Topic or title
- Target audience
- Tone (optional, default: clear and informative)
- Content format (optional, default: article with headings)
- Desired word count (optional, default: 800–1200 words)
- Key points to cover (optional)

## Workflow

1. Read and understand the topic and target audience.
2. Identify the main goal of the content — what should the reader know, feel, or do after reading?
3. Create a content outline with a title, introduction, main sections, and conclusion.
4. Write the introduction — hook the reader, establish context, set expectations.
5. Write each section following the outline, one at a time.
6. Write a conclusion that summarizes the key idea and leaves the reader with a clear takeaway.
7. Review the draft for clarity: remove filler phrases, shorten long sentences, ensure one idea per paragraph.
8. Check that the tone matches the requested style throughout.
9. Return the final content in Markdown.

## Rules

- Do not begin writing before completing the outline.
- Keep one main idea per paragraph.
- Avoid filler phrases like "In today's world," "It is worth noting that," or "As we can see."
- Do not invent facts, statistics, or quotes.
- Match the tone the user requested — do not default to a generic blog voice.
- Use examples to clarify abstract ideas.
- Prefer plain language over jargon unless the audience is technical.
- If key information is missing, ask one clarifying question before starting.

## Output

Return the complete content in Markdown, including:
- A clear title (H1)
- Section headings (H2 or H3 as appropriate)
- Full body content
- A conclusion
