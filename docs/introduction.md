# Introduction

## What is the Claude Skills Library?

The Claude Skills Library is an open-source collection of **reusable SKILL.md files** for Claude — along with the documentation and tools to build your own.

It exists because most people use Claude the same way they use a search engine: type a question, get an answer, move on.

But Claude is capable of something more powerful: following a structured, repeatable workflow every time it performs a task.

That's what a **skill** is.

---

## What Problem Does This Solve?

When you ask Claude to write an SEO article, you usually get something generic.

When you give Claude a skill that says:

> Analyze search intent first. Identify the primary topic and 3–5 related subtopics. Build an outline before writing. Prioritize useful information over keyword repetition. Write a meta description. Check for readability after drafting.

— you get a structured, repeatable result every time, without re-explaining the process.

Skills replace repeated instructions with a single, reusable file.

---

## Who is This For?

- **Developers** building Claude-powered tools or workflows
- **Writers and creators** who use Claude regularly and want consistent results
- **Teams** who want Claude to follow a shared, agreed-upon process
- **Anyone** who has caught themselves typing the same instructions to Claude more than once

---

## How to Use This Library

**If you want to use a skill:**
1. Browse the [skill directory](../README.md#skill-directory)
2. Open a skill folder
3. Copy `SKILL.md` into your Claude project

**If you want to build a skill:**
1. Read [What is a Skill?](what-is-a-skill.md)
2. Read [Skill Structure](skill-structure.md)
3. Start with [templates/SKILL.md](../templates/SKILL.md)
4. Follow the [Build Your First Skill](build-your-first-skill.md) tutorial

**If you want to contribute a skill:**
1. Read [CONTRIBUTING.md](../CONTRIBUTING.md)
2. Build your skill following the structure
3. Submit a pull request

---

## How This Library is Organized

```
Learn    →  docs/
Use      →  skills/
Build    →  templates/ + docs/build-your-first-skill.md
Contribute → CONTRIBUTING.md
```

The goal is simple: make Claude more useful, more consistently, for everyone.
