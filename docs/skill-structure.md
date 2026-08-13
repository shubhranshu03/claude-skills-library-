# Skill Structure

Every skill in this library follows the same structure. Consistency is what makes the library useful — both for Claude and for people reading the skills.

---

## The Standard Structure

```markdown
# Skill Name

## Purpose

## When to Use

## Inputs

## Workflow

## Rules

## Output
```

Each section has a specific role. Here is what each one does.

---

## Section Reference

### `# Skill Name`

The name of the skill. One line. Title case. Clear and specific.

**Good:** `SEO Blog Builder`
**Avoid:** `SEO Writing Thing`, `Content`

---

### `## Purpose`

One or two sentences describing what the skill does.

This is what someone reads to decide whether to use the skill. It must be immediately clear.

**Good:**
> Write structured, search-optimized blog articles based on a given topic and target keyword.

**Avoid:**
> This skill helps with writing articles that are good for SEO and stuff.

---

### `## When to Use`

A bullet list of the situations where this skill should be activated.

This helps Claude recognize when to apply the skill. It also helps users understand whether this is the right skill for their task.

**Example:**
```markdown
## When to Use

Use this skill when the user asks Claude to:

- Write a blog post for a specific keyword
- Create a search-optimized article
- Improve an existing article's SEO structure
- Build a content outline for a search topic
```

---

### `## Inputs`

A list of the information Claude needs before starting.

Be specific. If an input is optional, label it as such.

**Example:**
```markdown
## Inputs

- Target keyword or topic
- Target audience
- Desired word count (optional, default: 1200–1500 words)
- Tone (optional, default: informative and professional)
- Any existing outline or notes (optional)
```

---

### `## Workflow`

A numbered list of the steps Claude follows to complete the task.

This is the most important section. It defines the repeatable process.

Rules:
- Number every step
- Make each step a clear action
- Keep steps in logical order
- Be specific enough that Claude cannot skip or misinterpret a step

**Example:**
```markdown
## Workflow

1. Identify the primary topic and search intent behind the keyword.
2. Research related subtopics and semantic keywords.
3. Build an article outline (H2 and H3 headings).
4. Write the introduction — hook, context, promise.
5. Write each section following the outline.
6. Write the conclusion with a clear takeaway.
7. Write a meta title (under 60 characters) and meta description (under 160 characters).
8. Review for readability: short paragraphs, clear language, no filler.
9. Return the complete article in Markdown.
```

---

### `## Rules`

A bullet list of constraints, standards, and non-negotiables.

Rules prevent common mistakes and keep output quality consistent.

**Example:**
```markdown
## Rules

- Do not write the article before completing the outline.
- Never invent statistics or cite sources you cannot verify.
- Keep paragraphs under 4 sentences.
- Avoid keyword stuffing — write for humans, not search engines.
- Match the requested tone throughout.
- Do not add filler phrases like "In conclusion" or "It is worth noting that."
```

---

### `## Output`

Describe exactly what Claude should return at the end.

**Example:**
```markdown
## Output

Return the complete article in Markdown, including:
- Meta title
- Meta description
- All headings (H1, H2, H3)
- Full body content
- Any requested internal link suggestions labeled as [LINK OPPORTUNITY]
```

---

## Notes on Consistency

- Do not rename sections or add new ones
- Use the exact heading names shown above
- Write in plain, direct language — no markdown inside section content unless it is an example
- Every skill must include all seven sections
