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
| [Email Writer](skills/writing/email-writer/) | Writing | Beginner | Write professional emails |
| [Newsletter Writer](skills/writing/newsletter-writer/) | Writing | Intermediate | Write engaging email newsletters |
| [YouTube Script Writer](skills/writing/youtube-script-writer/) | Writing | Intermediate | Write engaging YouTube video scripts |
| [Podcast Script Writer](skills/writing/podcast-script-writer/) | Writing | Intermediate | Write structured podcast episode scripts |
| [Press Release Writer](skills/writing/press-release-writer/) | Writing | Intermediate | Write professional press releases |
| [Product Description Writer](skills/writing/product-description-writer/) | Writing | Beginner | Write compelling product descriptions |
| [Case Study Writer](skills/writing/case-study-writer/) | Writing | Intermediate | Write compelling business case studies |
| [Headline Writer](skills/writing/headline-writer/) | Writing | Beginner | Write high-performing headlines |
| [CSS Layout Helper](skills/frontend/css-layout-helper/) | Frontend | Beginner | Build responsive CSS layouts |
| [React Component Builder](skills/frontend/react-component-builder/) | Frontend | Intermediate | Build robust React components |
| [Responsive Design Helper](skills/frontend/responsive-design-helper/) | Frontend | Beginner | Make any layout fully responsive |
| [JavaScript Refactor](skills/frontend/javascript-refactor/) | Frontend | Intermediate | Refactor existing JavaScript code |
| [TypeScript Type Builder](skills/frontend/typescript-type-builder/) | Frontend | Intermediate | Design and write TypeScript types |
| [API Integration Helper](skills/frontend/api-integration-helper/) | Frontend | Intermediate | Integrate frontend with APIs |
| [Performance Optimizer](skills/frontend/performance-optimizer/) | Frontend | Advanced | Identify and fix frontend performance issues |
| [Accessibility Checker](skills/frontend/accessibility-checker/) | Frontend | Intermediate | Review code for accessibility issues |
| [CSS Animation Builder](skills/frontend/css-animation-builder/) | Frontend | Intermediate | Build CSS animations and transitions |
| [Tailwind Helper](skills/frontend/tailwind-helper/) | Frontend | Beginner | Write Tailwind CSS utility classes |
| [Next.js Page Builder](skills/frontend/nextjs-page-builder/) | Frontend | Intermediate | Build complete Next.js pages |
| [Form Builder](skills/frontend/form-builder/) | Frontend | Intermediate | Build complete HTML/React forms |
| [State Management Advisor](skills/frontend/state-management-advisor/) | Frontend | Advanced | Advise on state management approach |
| [Component Documenter](skills/frontend/component-documenter/) | Frontend | Beginner | Write clear documentation for components |
| [Code Reviewer](skills/frontend/code-reviewer/) | Frontend | Advanced | Review code for correctness and quality |
| [UI Bug Fixer](skills/frontend/ui-bug-fixer/) | Frontend | Intermediate | Diagnose and fix visual UI bugs |
| [Landing Page Copywriter](skills/marketing/landing-page-copywriter/) | Marketing | Intermediate | Write high-converting landing page copy |
| [Ad Copy Writer](skills/marketing/ad-copy-writer/) | Marketing | Beginner | Write persuasive digital ad copy |
| [Email Campaign Writer](skills/marketing/email-campaign-writer/) | Marketing | Intermediate | Write cohesive email sequences |
| [Brand Voice Builder](skills/marketing/brand-voice-builder/) | Marketing | Advanced | Define and document brand voice |
| [Social Media Planner](skills/marketing/social-media-planner/) | Marketing | Intermediate | Create social media content plans |
| [Product Launch Planner](skills/marketing/product-launch-planner/) | Marketing | Advanced | Develop product launch marketing plans |
| [Customer Persona Builder](skills/marketing/customer-persona-builder/) | Marketing | Intermediate | Create actionable customer personas |
| [Marketing Brief Builder](skills/marketing/marketing-brief-builder/) | Marketing | Intermediate | Write comprehensive marketing briefs |
| [Meeting Summarizer](skills/productivity/meeting-summarizer/) | Productivity | Beginner | Transform messy notes into structured summaries |
| [Action Item Extractor](skills/productivity/action-item-extractor/) | Productivity | Beginner | Extract specific tasks and deadlines from text |
| [Weekly Report Writer](skills/productivity/weekly-report-writer/) | Productivity | Beginner | Synthesize weekly tasks into status reports |
| [OKR Builder](skills/productivity/okr-builder/) | Productivity | Intermediate | Develop strong Objectives and Key Results |
| [Job Description Writer](skills/productivity/job-description-writer/) | Productivity | Beginner | Write clear, attractive job descriptions |
| [Project Brief Builder](skills/productivity/project-brief-builder/) | Productivity | Intermediate | Create comprehensive project briefs |
| [Onboarding Doc Writer](skills/productivity/onboarding-doc-writer/) | Productivity | Intermediate | Write clear onboarding documentation |
| [Performance Review Writer](skills/productivity/performance-review-writer/) | Productivity | Intermediate | Write structured performance reviews |
| [UX Copy Writer](skills/design/ux-copy-writer/) | Design | Intermediate | Write clear, helpful UI/UX copy |
| [Design Brief Builder](skills/design/design-brief-builder/) | Design | Intermediate | Create structured design briefs |
| [Wireframe Describer](skills/design/wireframe-describer/) | Design | Intermediate | Translate ideas into text-based wireframes |
| [Design Feedback Giver](skills/design/design-feedback-giver/) | Design | Intermediate | Provide constructive UI/UX design feedback |
| [Color System Builder](skills/design/color-system-builder/) | Design | Intermediate | Generate cohesive color palettes |
| [Component Style Guide](skills/design/component-style-guide/) | Design | Intermediate | Define visual component specifications |
| [API Documenter](skills/development/api-documenter/) | Development | Intermediate | Write clear REST/GraphQL API documentation |
| [Git Commit Writer](skills/development/git-commit-writer/) | Development | Beginner | Write semantic Git commit messages |
| [Test Writer](skills/development/test-writer/) | Development | Intermediate | Write automated tests (unit, integration, E2E) |
| [Code Explainer](skills/development/code-explainer/) | Development | Beginner | Break down complex code into plain language |
| [Database Schema Reviewer](skills/development/database-schema-reviewer/) | Development | Advanced | Review and optimize database schema designs |
| [Error Handler Builder](skills/development/error-handler-builder/) | Development | Intermediate | Implement robust error handling |
| [Debug Helper](skills/development/debug-helper/) | Development | Intermediate | Analyze and fix code errors systematically |
| [SEO Blog Builder](skills/seo/seo-blog-builder/) | SEO | Intermediate | Build search-optimized blog articles |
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
│   ├── writing/ (11 skills)
│   ├── frontend/ (16 skills)
│   ├── marketing/ (8 skills)
│   ├── productivity/ (8 skills)
│   ├── design/ (6 skills)
│   ├── development/ (7 skills)
│   ├── seo/ (1 skill)
│   ├── business/ (1 skill)
│   └── research/ (1 skill)
│
└── templates/
    └── SKILL.md
```

---

## License

MIT — see [LICENSE](LICENSE).
