# What is a Skill?

## The Short Answer

A **skill** is a reusable set of structured instructions that tells Claude how to perform a specific task — including what inputs to expect, what workflow to follow, what rules to apply, and what output to produce.

A **prompt** is a one-time instruction.

A skill is a reusable workflow.

---

## The Difference in Practice

### Prompt

```
Write me an SEO article about learning React in 2026.
```

Claude will produce something. Maybe it's good. Maybe it isn't.
But if you ask again tomorrow, you'll get something different.
And you'll have to explain your expectations every time.

### Skill

The skill already knows:
- Analyze search intent before writing
- Identify primary topic and related subtopics
- Build an outline first
- Prioritize useful information over keyword density
- Write a meta description
- Check readability

Ask Claude to write an SEO article, and it follows the entire workflow — every time, without re-explanation.

---

## Why Does Consistency Matter?

When Claude follows a consistent workflow:

- Output quality becomes predictable
- You can build processes around it
- Teams can share a common working standard
- Results improve through iteration on the skill itself

When Claude doesn't have a skill:

- Every output depends on how well you phrased the prompt
- Results vary widely between sessions
- You spend time re-explaining instead of reviewing output

---

## What a Skill is NOT

- A skill is **not a system prompt**. A system prompt configures Claude's personality. A skill defines a task workflow.
- A skill is **not a mega-prompt**. A mega-prompt tries to do everything. A skill does one thing well.
- A skill is **not a template**. A template gives Claude a structure to fill in. A skill gives Claude a process to follow.

---

## When to Use a Skill

Use a skill when:

- You find yourself typing the same instructions repeatedly
- You want consistent output quality across multiple sessions
- You're building a Claude-powered tool that performs a specific task
- You want to share a working process with a team or the public

---

## What a Skill Looks Like

Every skill in this library is a `SKILL.md` file with this structure:

```markdown
# Skill Name

## Purpose
What this skill does.

## When to Use
When to activate this skill.

## Inputs
What information is needed.

## Workflow
The repeatable process.

## Rules
Constraints and standards.

## Output
What Claude returns.
```

Read more in [Skill Structure](skill-structure.md).
