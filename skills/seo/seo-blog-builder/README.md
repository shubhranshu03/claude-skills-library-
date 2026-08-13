# SEO Blog Builder

Build structured, search-optimized blog articles that serve readers first — and rank as a result.

## What It Does

This skill gives Claude a repeatable workflow for creating SEO content that goes beyond keyword insertion. It starts with search intent analysis, builds a proper outline, and produces a complete article with metadata — every time.

## Tasks It Handles

- Writing long-form blog posts for a target keyword
- Building SEO content outlines
- Creating articles that satisfy reader intent, not just keyword match
- Writing meta titles and descriptions
- Identifying internal link opportunities

## Inputs

| Input | Required | Default |
|---|---|---|
| Target keyword or query | Yes | — |
| Target audience | Yes | — |
| Word count | No | 1400–1800 words |
| Tone | No | Informative and professional |
| Competing angles to consider | No | — |
| Internal links to include | No | — |

## Example

**Input:**

```
Keyword: best project management tools for remote teams
Audience: Small business owners and startup founders
Word count: 1500 words
```

**Output includes:**
- Meta title: `7 Best Project Management Tools for Remote Teams (2026)`
- Meta description: `Looking for the best project management tools for remote teams? Compare the top 7 options — with pros, cons, and pricing — to find the right fit.`
- Complete 1500-word article structured with H2 comparisons, a feature table, and a conclusion with a recommendation
- Three internal link opportunities labeled for the user

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
