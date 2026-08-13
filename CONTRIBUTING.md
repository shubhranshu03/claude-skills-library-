# Contributing to Claude Skills Library

Thank you for contributing. This library grows through community skills.

---

## Before You Start

Read these first:
- [What is a Skill?](docs/what-is-a-skill.md)
- [Skill Structure](docs/skill-structure.md)
- [Writing Good Skills](docs/writing-good-skills.md)

Use the template as your starting point:
- [templates/SKILL.md](templates/SKILL.md)

---

## Contribution Workflow

```
Fork the repo
     ↓
Create a new branch
     ↓
Pick a category (or propose a new one)
     ↓
Create your skill folder
     ↓
Write SKILL.md using the template
     ↓
Write README.md for your skill
     ↓
Add at least one example
     ↓
Test with Claude
     ↓
Submit a pull request
```

---

## Skill Folder Structure

Every skill submission must follow this structure:

```
skills/<category>/<skill-name>/
├── SKILL.md        ← Required
├── README.md       ← Required
└── examples/
    └── example-1.md   ← At least one required
```

**Folder naming:** Use lowercase with hyphens. For example: `debug-helper`, `seo-blog-builder`.

---

## SKILL.md Requirements

Your `SKILL.md` must include all of the following sections:

- `# Skill Name`
- `## Purpose`
- `## When to Use`
- `## Inputs`
- `## Workflow`
- `## Rules`
- `## Output`

Do not add extra sections or rename existing ones. Consistency is what makes this library useful.

---

## README.md Requirements

Your `README.md` should include:

- What the skill does (2–3 sentences)
- A short list of tasks the skill handles
- At least one example showing input → output

---

## Example File Requirements

Each example in `examples/` should show:

```
## Input

[what the user provided]

## Output

[what Claude produced using the skill]
```

Keep examples realistic. Use real use cases, not dummy data.

---

## Quality Checklist

Before submitting, confirm:

- [ ] Skill has a single, clear purpose
- [ ] `SKILL.md` follows the standard structure exactly
- [ ] `README.md` is written and clear
- [ ] At least one real example is included
- [ ] Skill has been tested with Claude
- [ ] Folder is placed in the correct category
- [ ] Folder name uses lowercase with hyphens
- [ ] No duplicate skill already exists in the library

---

## Categories

Place your skill in one of the existing categories:

| Category | Path |
|---|---|
| Writing | `skills/writing/` |
| SEO | `skills/seo/` |
| Development | `skills/development/` |
| Business | `skills/business/` |
| Research | `skills/research/` |

To propose a new category, explain why it doesn't fit an existing one in your PR description.

---

## Pull Request Guidelines

- Title: `Add skill: <skill-name>`
- Description: Briefly explain what the skill does and why it's useful
- Keep each PR to a single skill

---

## Review Process

All submissions are reviewed for:

1. Structural compliance (correct sections, correct folder layout)
2. Clarity (is the skill easy to understand?)
3. Usefulness (does it do something meaningful?)
4. Consistency (does it follow the library's standards?)
5. Examples (are examples real and useful?)

---

## Questions?

Open an issue with the label `question`.
