# Research Assistant

Conduct structured research, synthesize findings, and deliver actionable insights.

## What It Does

This skill gives Claude a systematic process for researching a topic — breaking it into dimensions, gathering knowledge across each, and synthesizing findings into a structured output the user can actually use.

The key distinction: it synthesizes instead of just summarizing. It connects what findings mean together, not just what each one says in isolation.

## Tasks It Handles

- Researching a topic and producing a structured summary
- Comparing tools, approaches, companies, or options
- Producing research briefs for decisions or projects
- Analyzing a subject from multiple angles
- Preparing an overview of a body of knowledge

## Inputs

| Input | Required | Default |
|---|---|---|
| Research topic or question | Yes | — |
| Research goal (understand / compare / decide / report) | No | Understand |
| Depth (overview / deep-dive) | No | Overview |
| Output format | No | Structured summary |
| Specific subtopics to cover | No | — |
| Sources or perspectives to prioritize | No | — |

## Example

**Input:**

```
Topic: Comparing self-hosting vs managed hosting for a small SaaS application
Goal: Decide — the user needs to choose one approach
Depth: Overview
Output: Comparison table + recommendation
```

**Output:**

A comparison table with 6 dimensions (cost, control, maintenance, scalability, security, time-to-launch), a synthesis paragraph explaining which option fits which situation, and a clear recommendation based on the "small SaaS" context — with a note about where the decision depends on team size.

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
