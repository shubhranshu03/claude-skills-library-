# Onboarding Doc Writer

## Purpose

Write clear, structured onboarding documentation that helps a new hire, team member, or user quickly understand a system, process, or role.

## When to Use

Use this skill when the user asks Claude to:

- Write an onboarding guide for a new employee
- Create documentation for how to use an internal tool
- Draft a "First 30 Days" plan for a role
- Write a "Getting Started" guide for a software product
- Document a team's standard operating procedures (SOPs)

## Inputs

- Target audience (e.g., new engineer, new customer, freelance writer)
- Goal of the onboarding (what should they be able to do by the end?)
- Key steps, tools, or concepts they need to learn
- Expected timeline (e.g., Day 1, Week 1, Month 1) (optional)
- Links to relevant resources (optional)

## Workflow

1. Identify the starting point (what does the audience already know?) and the endpoint (what constitutes successful onboarding?).
2. Structure the document logically, usually chronologically (e.g., "First Day", "First Week") or by milestone (e.g., "Setup", "First Task").
3. Write the Welcome/Intro section: set a positive tone and explain the purpose of the document.
4. Detail the Setup phase: accounts to create, tools to install, access to request. Provide specific instructions.
5. Detail the Learning phase: core concepts, architecture, or processes to understand.
6. Detail the "First Win" phase: outline a small, achievable first task to build confidence.
7. Provide a section for "Where to go for help" (people, Slack channels, documentation).
8. Review for jargon: define acronyms or internal terms the audience might not know.

## Rules

- Assume the reader has zero internal context. Define all acronyms.
- Break instructions down into small, numbered steps.
- Include a "First Win" (a small task they can complete quickly) to build momentum.
- Do not overwhelm with information; link to deep-dive resources rather than explaining everything in the main doc.
- Use an encouraging, supportive tone.

## Output

Return a structured Onboarding Document in Markdown, including:
- Welcome & Goals
- Checklist (Setup & Access)
- Core Concepts / Need to Know
- Timeline (Day 1, Week 1, etc.)
- Your First Task
- Resources & Help
