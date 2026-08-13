# Build Your First Skill

This tutorial walks you through creating a Claude Skill from scratch — in nine steps.

By the end, you will have a complete, working `SKILL.md` file.

---

## Before You Start

Read these two documents first:
- [What is a Skill?](what-is-a-skill.md)
- [Skill Structure](skill-structure.md)

Have [templates/SKILL.md](../templates/SKILL.md) open as you work.

---

## Step 01 — Understand What a Skill Is

A skill is not a prompt. A skill is a reusable workflow.

Before writing a single line, ask yourself:

> "What task do I keep explaining to Claude over and over again?"

That repeated explanation is your skill.

---

## Step 02 — Pick One Task

Choose a single, specific task.

Not "help with marketing."

Something like:

- "Write a cold email for a SaaS product"
- "Review a pull request for code quality issues"
- "Summarize a research paper into key takeaways"

**Rule:** If you cannot describe the task in one sentence, it is too broad. Narrow it.

Write your task description here:

```
This skill will: _______________________________________________
```

---

## Step 03 — Define the Inputs

What information does Claude need to perform this task?

List everything. Be specific. If something is optional, label it.

For example, if your skill is "Write a Cold Email":

```
- Product or service name
- Target audience (job title / industry)
- Main pain point being solved
- Call to action (what should the reader do?)
- Tone (optional, default: professional and direct)
- Desired length (optional, default: under 120 words)
```

**Why this matters:** If Claude starts without the right inputs, it makes assumptions. Assumptions produce weak output.

---

## Step 04 — Define the Workflow

This is the most important step.

List every action Claude should take, in order, to complete the task.

Think about how an expert would approach this task. What would they do first? What would they check? What would they never skip?

**Structure your workflow like this:**

```
1. Read and understand [input].
2. Identify [key element].
3. [Action] before [next action].
4. Write [specific thing].
5. Review for [specific quality].
6. Return [defined output].
```

**Test your workflow** by imagining Claude following each step. If a step is vague, a junior employee could misinterpret it — and so will Claude.

---

## Step 05 — Add Rules

Rules prevent the most common failures.

Ask yourself:

- What does Claude typically get wrong when doing this task without guidance?
- What should Claude never do in this context?
- What quality standard must every output meet?

Write a rule for each answer.

**Examples:**
- "Do not start writing before completing the outline."
- "Do not use jargon the audience would not recognize."
- "If the input is missing required information, ask before starting."
- "Keep the output under [X] words."

---

## Step 06 — Define the Output

Tell Claude exactly what to return.

Be specific about:
- Format (Markdown, plain text, JSON, etc.)
- Structure (what sections or elements to include)
- Length constraints if relevant

**Weak output definition:**
> Return the finished email.

**Strong output definition:**
> Return the finished email in plain text. Include:
> - Subject line
> - Email body (under 120 words)
> - One-sentence follow-up message

---

## Step 07 — Test with Real Examples

Write at least one real test case.

```
Input:
  Product: Notion alternative for developers
  Audience: Senior software engineers
  Pain point: Notion is too slow and not code-friendly
  CTA: Book a 15-minute demo

Expected output:
  A cold email that is direct, specific, and under 120 words,
  with a clear subject line.
```

Run it with Claude. Evaluate the result:

- Did Claude follow every workflow step?
- Did Claude respect the rules?
- Is the output clearly better than without the skill?

---

## Step 08 — Improve

After your first test, you will notice gaps.

Common issues:
- A workflow step that Claude skipped because it was too vague
- A missing rule that would have prevented a mistake
- An input that was not listed but was needed
- An output that was not specific enough

Revise and test again. One round of improvement is usually enough.

---

## Step 09 — Publish

Once your skill produces consistently good output:

1. Create your skill folder: `skills/<category>/<skill-name>/`
2. Save your skill as `SKILL.md`
3. Write a `README.md` explaining what the skill does
4. Add your test cases as `examples/` files
5. Submit a pull request following [CONTRIBUTING.md](../CONTRIBUTING.md)

---

## Quick Reference

```
01 — Understand What a Skill Is
02 — Pick One Task
03 — Define Inputs
04 — Define Workflow
05 — Add Rules
06 — Define Output
07 — Test with Real Examples
08 — Improve
09 — Publish
```

---

## Need an Example?

Look at any existing skill in this library:

- [Content Writer](../skills/writing/content-writer/SKILL.md)
- [Debug Helper](../skills/development/debug-helper/SKILL.md)
- [SEO Blog Builder](../skills/seo/seo-blog-builder/SKILL.md)

Then compare it to the [template](../templates/SKILL.md) to see how the structure works.
