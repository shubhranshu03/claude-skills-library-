# Claude Skills Library

> A curated, open-source collection of reusable **SKILL.md** files for Claude — plus the documentation and tools to build your own.

[![Skills](https://img.shields.io/badge/Skills-7-blue)](#skill-directory)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)

---

## What is a Skill?

A **prompt** is a one-time instruction.

A **skill** is a reusable set of instructions and a repeatable workflow for a specific task.

Instead of explaining the same process every time, you give Claude a skill that already knows how to perform the task — consistently, every time.

```
Prompt → "Write me a good SEO article"

Skill  → Analyze search intent → identify topic + subtopics → build outline
          → write with semantic structure → add metadata → optimize readability
```

Skills live in `SKILL.md` files. You copy them into your Claude project. Claude follows them automatically.

---

## Why This Library?

- **Reusable** — Write once, use everywhere.
- **Structured** — Every skill follows the same format.
- **Documented** — Each skill comes with a README and real examples.
- **Open** — Built by the community, for the community.

---

## Skill Directory

| Skill | Category | Difficulty | Description |
|---|---|---|---|
| [Content Writer](skills/writing/content-writer/) | Writing | Beginner | Write clear, structured, engaging content |
| [X Post Writer](skills/writing/x-post-writer/) | Writing | Beginner | Write concise, high-impact posts for X |
| [LinkedIn Writer](skills/writing/linkedin-writer/) | Writing | Beginner | Write professional LinkedIn content |
| [SEO Blog Builder](skills/seo/seo-blog-builder/) | SEO | Intermediate | Build search-optimized blog articles |
| [Debug Helper](skills/development/debug-helper/) | Development | Intermediate | Analyze and fix code errors systematically |
| [Client Proposal](skills/business/client-proposal/) | Business | Beginner | Create professional client proposals |
| [Research Assistant](skills/research/research-assistant/) | Research | Intermediate | Conduct structured research and summarize findings |

---

## How to Use a Skill

**Option 1 — Copy into a Claude Project**

1. Open the skill folder (e.g. `skills/writing/content-writer/`)
2. Copy `SKILL.md` into your Claude project's skills directory
3. Claude will follow the skill automatically

**Option 2 — Paste directly**

Copy the contents of any `SKILL.md` and paste it at the start of your conversation with Claude.

---

## How to Build Your Own Skill

Start with the template:

```
templates/SKILL.md
```

Then follow the step-by-step guide:

```
docs/build-your-first-skill.md
```

---

## Documentation

| Document | Description |
|---|---|
| [Introduction](docs/introduction.md) | What this library is and why it exists |
| [What is a Skill?](docs/what-is-a-skill.md) | Skills vs prompts — a clear explanation |
| [Skill Structure](docs/skill-structure.md) | Anatomy of a SKILL.md file |
| [Writing Good Skills](docs/writing-good-skills.md) | Quality standards for skill engineering |
| [Build Your First Skill](docs/build-your-first-skill.md) | A complete step-by-step tutorial |

---

## Contributing

Have a skill worth sharing?

Read [CONTRIBUTING.md](CONTRIBUTING.md) and submit a pull request.

Every accepted skill needs:
- `SKILL.md` following the standard structure
- `README.md` explaining what it does
- At least one example in `examples/`
- A clear category and single purpose

---

## Project Structure

```
claude-skills-library/
│
├── README.md
├── CONTRIBUTING.md
├── LICENSE
│
├── docs/
│   ├── introduction.md
│   ├── what-is-a-skill.md
│   ├── skill-structure.md
│   ├── writing-good-skills.md
│   └── build-your-first-skill.md
│
├── skills/
│   ├── writing/
│   │   ├── content-writer/
│   │   ├── x-post-writer/
│   │   └── linkedin-writer/
│   ├── seo/
│   │   └── seo-blog-builder/
│   ├── development/
│   │   └── debug-helper/
│   ├── business/
│   │   └── client-proposal/
│   └── research/
│       └── research-assistant/
│
└── templates/
    └── SKILL.md
```

---

## License

MIT — see [LICENSE](LICENSE).
