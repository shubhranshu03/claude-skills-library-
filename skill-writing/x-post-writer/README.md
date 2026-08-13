# X Post Writer

Write high-impact posts and threads for X that communicate one clear idea.

## What It Does

This skill gives Claude a structured process for writing X posts that open with a strong hook, deliver one clear message, and say nothing unnecessary.

It produces better results than asking Claude to "write a tweet" because it enforces the discipline that makes X posts actually work: strong opener, one idea, no filler.

## Tasks It Handles

- Writing a single X post from an idea or insight
- Writing a thread on a topic
- Turning a long piece of content into a shareable post
- Writing hook lines for threads
- Rewriting weak posts into sharper ones

## Inputs

| Input | Required | Default |
|---|---|---|
| Core idea or message | Yes | — |
| Tone | No | Direct and conversational |
| Post type (single / thread) | No | Single post |
| Target audience | No | — |
| Must-include phrases | No | — |

## Example

**Input:**

```
Idea: Most developers underestimate how much TypeScript will save them debugging time
Tone: Direct and slightly provocative
Type: Single post
```

**Output:**

```
The most underrated productivity tool for developers isn't a new framework or AI tool.

It's TypeScript.

One hour learning types saves you ten hours hunting undefined errors in production.
```

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
