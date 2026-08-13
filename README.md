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
| [Content Writer](skill-writing/content-writer/) | Writing | Beginner | Write clear, structured, engaging content |
| [X Post Writer](skill-writing/x-post-writer/) | Writing | Beginner | Write concise, high-impact posts for X |
| [LinkedIn Writer](skill-writing/linkedin-writer/) | Writing | Beginner | Write professional LinkedIn content |
| [Email Writer](skill-writing/email-writer/) | Writing | Beginner | Write professional emails |
| [Newsletter Writer](skill-writing/newsletter-writer/) | Writing | Intermediate | Write engaging email newsletters |
| [YouTube Script Writer](skill-writing/youtube-script-writer/) | Writing | Intermediate | Write engaging YouTube video scripts |
| [Podcast Script Writer](skill-writing/podcast-script-writer/) | Writing | Intermediate | Write structured podcast episode scripts |
| [Press Release Writer](skill-writing/press-release-writer/) | Writing | Intermediate | Write professional press releases |
| [Product Description Writer](skill-writing/product-description-writer/) | Writing | Beginner | Write compelling product descriptions |
| [Case Study Writer](skill-writing/case-study-writer/) | Writing | Intermediate | Write compelling business case studies |
| [Headline Writer](skill-writing/headline-writer/) | Writing | Beginner | Write high-performing headlines |
| [CSS Layout Helper](skill-frontend/css-layout-helper/) | Frontend | Beginner | Build responsive CSS layouts |
| [React Component Builder](skill-frontend/react-component-builder/) | Frontend | Intermediate | Build robust React components |
| [Responsive Design Helper](skill-frontend/responsive-design-helper/) | Frontend | Beginner | Make any layout fully responsive |
| [JavaScript Refactor](skill-frontend/javascript-refactor/) | Frontend | Intermediate | Refactor existing JavaScript code |
| [TypeScript Type Builder](skill-frontend/typescript-type-builder/) | Frontend | Intermediate | Design and write TypeScript types |
| [API Integration Helper](skill-frontend/api-integration-helper/) | Frontend | Intermediate | Integrate frontend with APIs |
| [Performance Optimizer](skill-frontend/performance-optimizer/) | Frontend | Advanced | Identify and fix frontend performance issues |
| [Accessibility Checker](skill-frontend/accessibility-checker/) | Frontend | Intermediate | Review code for accessibility issues |
| [CSS Animation Builder](skill-frontend/css-animation-builder/) | Frontend | Intermediate | Build CSS animations and transitions |
| [Tailwind Helper](skill-frontend/tailwind-helper/) | Frontend | Beginner | Write Tailwind CSS utility classes |
| [Next.js Page Builder](skill-frontend/nextjs-page-builder/) | Frontend | Intermediate | Build complete Next.js pages |
| [Form Builder](skill-frontend/form-builder/) | Frontend | Intermediate | Build complete HTML/React forms |
| [State Management Advisor](skill-frontend/state-management-advisor/) | Frontend | Advanced | Advise on state management approach |
| [Component Documenter](skill-frontend/component-documenter/) | Frontend | Beginner | Write clear documentation for components |
| [Code Reviewer](skill-frontend/code-reviewer/) | Frontend | Advanced | Review code for correctness and quality |
| [UI Bug Fixer](skill-frontend/ui-bug-fixer/) | Frontend | Intermediate | Diagnose and fix visual UI bugs |
| [Responsive UI Reviewer](skill-frontend/responsive-ui-reviewer/) | Frontend | Intermediate | Review frontend code for responsive scaling |
| [Component Architect](skill-frontend/component-architect/) | Frontend | Advanced | Plan the structure and state of complex components |
| [Landing Page Reviewer](skill-frontend/landing-page-reviewer/) | Frontend | Intermediate | Audit landing pages for conversion and UX |
| [Landing Page Copywriter](skill-marketing/landing-page-copywriter/) | Marketing | Intermediate | Write high-converting landing page copy |
| [Ad Copy Writer](skill-marketing/ad-copy-writer/) | Marketing | Beginner | Write persuasive digital ad copy |
| [Email Campaign Writer](skill-marketing/email-campaign-writer/) | Marketing | Intermediate | Write cohesive email sequences |
| [Brand Voice Builder](skill-marketing/brand-voice-builder/) | Marketing | Advanced | Define and document brand voice |
| [Social Media Planner](skill-marketing/social-media-planner/) | Marketing | Intermediate | Create social media content plans |
| [Product Launch Planner](skill-marketing/product-launch-planner/) | Marketing | Advanced | Develop product launch marketing plans |
| [Customer Persona Builder](skill-marketing/customer-persona-builder/) | Marketing | Intermediate | Create actionable customer personas |
| [Marketing Brief Builder](skill-marketing/marketing-brief-builder/) | Marketing | Intermediate | Write comprehensive marketing briefs |
| [Brand Strategist](skill-marketing/brand-strategist/) | Marketing | Advanced | Define brand identities and value propositions |
| [Content Strategist](skill-marketing/content-strategist/) | Marketing | Advanced | Design multi-channel content marketing funnels |
| [Meeting Summarizer](skill-productivity/meeting-summarizer/) | Productivity | Beginner | Transform messy notes into structured summaries |
| [Action Item Extractor](skill-productivity/action-item-extractor/) | Productivity | Beginner | Extract specific tasks and deadlines from text |
| [Weekly Report Writer](skill-productivity/weekly-report-writer/) | Productivity | Beginner | Synthesize weekly tasks into status reports |
| [OKR Builder](skill-productivity/okr-builder/) | Productivity | Intermediate | Develop strong Objectives and Key Results |
| [Job Description Writer](skill-productivity/job-description-writer/) | Productivity | Beginner | Write clear, attractive job descriptions |
| [Project Brief Builder](skill-productivity/project-brief-builder/) | Productivity | Intermediate | Create comprehensive project briefs |
| [Onboarding Doc Writer](skill-productivity/onboarding-doc-writer/) | Productivity | Intermediate | Write clear onboarding documentation |
| [Performance Review Writer](skill-productivity/performance-review-writer/) | Productivity | Intermediate | Write structured performance reviews |
| [Daily Planner](skill-productivity/daily-planner/) | Productivity | Beginner | Transform messy to-do lists into time-blocked schedules |
| [Project Planner](skill-productivity/project-planner/) | Productivity | Intermediate | Break massive initiatives into phased execution plans |
| [Decision Analyzer](skill-productivity/decision-analyzer/) | Productivity | Advanced | Structure high-stakes decisions and evaluate trade-offs |
| [Goal Planner](skill-productivity/goal-planner/) | Productivity | Intermediate | Translate vague ambitions into measurable SMART goals |
| [Document Summarizer](skill-productivity/document-summarizer/) | Productivity | Intermediate | Distill long, complex documents into skimmable summaries |
| [UX Copy Writer](skill-design/ux-copy-writer/) | Design | Intermediate | Write clear, helpful UI/UX copy |
| [Design Brief Builder](skill-design/design-brief-builder/) | Design | Intermediate | Create structured design briefs |
| [Wireframe Describer](skill-design/wireframe-describer/) | Design | Intermediate | Translate ideas into text-based wireframes |
| [Design Feedback Giver](skill-design/design-feedback-giver/) | Design | Intermediate | Provide constructive UI/UX design feedback |
| [Color System Builder](skill-design/color-system-builder/) | Design | Intermediate | Generate cohesive color palettes |
| [Component Style Guide](skill-design/component-style-guide/) | Design | Intermediate | Define visual component specifications |
| [UI Reviewer](skill-design/ui-reviewer/) | Design | Intermediate | Critique visual mockups for aesthetics and hierarchy |
| [UX Reviewer](skill-design/ux-reviewer/) | Design | Intermediate | Audit user flows to eliminate friction and improve usability |
| [Design System Builder](skill-design/design-system-builder/) | Design | Advanced | Establish scalable design tokens and components |
| [Typography Advisor](skill-design/typography-advisor/) | Design | Intermediate | Pair fonts and establish mathematical typographic scales |
| [Mobile UI Reviewer](skill-design/mobile-ui-reviewer/) | Design | Intermediate | Audit mobile interfaces for touch-target and ergonomics |
| [API Documenter](skill-development/api-documenter/) | Development | Intermediate | Write clear REST/GraphQL API documentation |
| [Git Commit Writer](skill-development/git-commit-writer/) | Development | Beginner | Write semantic Git commit messages |
| [Test Writer](skill-development/test-writer/) | Development | Intermediate | Write automated tests (unit, integration, E2E) |
| [Code Explainer](skill-development/code-explainer/) | Development | Beginner | Break down complex code into plain language |
| [Database Schema Reviewer](skill-development/database-schema-reviewer/) | Development | Advanced | Review and optimize database schema designs |
| [Error Handler Builder](skill-development/error-handler-builder/) | Development | Intermediate | Implement robust error handling |
| [Debug Helper](skill-development/debug-helper/) | Development | Intermediate | Analyze and fix code errors systematically |
| [API Debugger](skill-development/api-debugger/) | Development | Intermediate | Systematically diagnose and fix failing API requests |
| [Database Debugger](skill-development/database-debugger/) | Development | Advanced | Diagnose and resolve database-related issues |
| [TypeScript Expert](skill-development/typescript-expert/) | Development | Advanced | Write and refactor type-safe TypeScript code |
| [JavaScript Expert](skill-development/javascript-expert/) | Development | Advanced | Optimize and modernize JavaScript code |
| [Security Reviewer](skill-development/security-reviewer/) | Development | Advanced | Audit source code for vulnerabilities and OWASP flaws |
| [Error Explainer](skill-development/error-explainer/) | Development | Beginner | Translate cryptic stack traces into actionable fixes |
| [Performance Optimizer](skill-development/performance-optimizer/) | Development | Advanced | Refactor code to maximize speed and efficiency |
| [Code Documenter](skill-development/code-documenter/) | Development | Intermediate | Generate standardized documentation for code |
| [Migration Planner](skill-development/migration-planner/) | Development | Advanced | Design step-by-step strategies for tech migrations |
| [Architecture Reviewer](skill-development/architecture-reviewer/) | Development | Advanced | Evaluate software designs for scalability and resiliency |
| [Product Manager](skill-product/product-manager/) | Product | Advanced | Define product requirements and scope out epics |
| [Feature Planner](skill-product/feature-planner/) | Product | Intermediate | Break down high-level features into development tasks |
| [User Story Writer](skill-product/user-story-writer/) | Product | Intermediate | Convert features into standardized Agile user stories |
| [Product Idea Validator](skill-product/product-idea-validator/) | Product | Advanced | Critically evaluate startup ideas to identify market risks |
| [MVP Planner](skill-product/mvp-planner/) | Product | Advanced | Scope down bloated ideas into lean Minimum Viable Products |
| [Roadmap Builder](skill-product/roadmap-builder/) | Product | Advanced | Create strategic, outcome-driven product roadmaps |
| [User Feedback Analyzer](skill-product/user-feedback-analyzer/) | Product | Intermediate | Synthesize raw qualitative data into actionable insights |
| [SEO Blog Builder](skill-seo/seo-blog-builder/) | SEO | Intermediate | Build search-optimized blog articles |
| [Client Proposal](skill-business/client-proposal/) | Business | Beginner | Create professional client proposals |
| [Research Assistant](skill-research/research-assistant/) | Research | Intermediate | Conduct structured research and summarize findings |
| [Market Researcher](skill-research/market-researcher/) | Research | Advanced | Analyze industries for size, growth, and macro trends |
| [Competitor Researcher](skill-research/competitor-researcher/) | Research | Intermediate | Analyze rivals to reverse-engineer strategy and find wedges |
| [Research Planner](skill-research/research-planner/) | Research | Advanced | Design rigorous methodologies for complex research questions |
| [Source Evaluator](skill-research/source-evaluator/) | Research | Intermediate | Evaluate sources for bias, methodology, and reliability |
| [Data Interpreter](skill-research/data-interpreter/) | Research | Advanced | Translate raw data and stats into actionable business stories |
| [Trend Analyzer](skill-research/trend-analyzer/) | Research | Advanced | Predict future trajectories from cultural/tech shifts |

---

## How to Use a Skill

**Option 1 — Copy into a Claude Project**

1. Open the skill folder (e.g. `skill-writing/content-writer/`)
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
├── skill-frontend/ (19 skills)
├── skill-development/ (17 skills)
├── skill-productivity/ (13 skills)
├── skill-writing/ (11 skills)
├── skill-design/ (11 skills)
├── skill-marketing/ (10 skills)
├── skill-product/ (7 skills)
├── skill-research/ (7 skills)
├── skill-business/ (1 skill)
└── skill-seo/ (1 skill)
│
└── templates/
    └── SKILL.md
```

---

## License

MIT — see [LICENSE](LICENSE).
