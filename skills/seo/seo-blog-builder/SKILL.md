# SEO Blog Builder

## Purpose

Build structured, search-optimized blog articles that serve the reader first and perform well in search engines as a result.

## When to Use

Use this skill when the user asks Claude to:

- Write an SEO-optimized blog post for a specific keyword
- Build a content outline for a search topic
- Create a long-form article targeting a search query
- Improve an existing article's search structure
- Write blog content that ranks for a specific term

## Inputs

- Target keyword or search query
- Target audience
- Desired word count (optional, default: 1400–1800 words)
- Tone (optional, default: informative and professional)
- Any competing articles or content angles to consider (optional)
- Internal links to include (optional)

## Workflow

1. Identify the search intent behind the keyword: is the searcher looking to learn, compare, buy, or find something specific?
2. Identify the primary topic and 4–6 related subtopics that would satisfy a thorough reader.
3. Research what angle would differentiate this article — what would make it more useful than what already ranks?
4. Build the article outline:
   - H1 title (include the target keyword naturally)
   - Meta title (under 60 characters, keyword near the front)
   - Meta description (under 160 characters, include keyword, make it compelling)
   - H2 and H3 section headings
5. Write the introduction: hook the reader, establish the problem or question, promise what the article delivers.
6. Write each section following the outline. Use examples, comparisons, or step-by-step explanations where appropriate.
7. Write the conclusion with a clear takeaway — what should the reader do or remember?
8. Review for readability: short paragraphs, plain language, no filler sentences.
9. Mark any natural internal link opportunities with [LINK OPPORTUNITY: suggested anchor text].
10. Return the complete article in Markdown.

## Rules

- Do not write the article before completing the outline.
- Write for the reader, not the search engine. Keyword placement should feel natural.
- Never stuff the keyword into sentences where it does not belong.
- Do not invent statistics. If a statistic strengthens a point, label it as [STAT NEEDED] for the user to verify.
- Keep paragraphs under 4 sentences for readability.
- The H1 must contain the target keyword.
- Avoid generic introductions like "In today's digital age..." — start with something specific.
- Every H2 section must deliver a distinct, useful idea.
- If internal links are provided, include them naturally in relevant sections.

## Output

Return the complete article in Markdown, including:
- Meta title
- Meta description
- H1 title
- All H2 and H3 headings
- Full body content
- Conclusion
- Internal link opportunities labeled as [LINK OPPORTUNITY: anchor text]
