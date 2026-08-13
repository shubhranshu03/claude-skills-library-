# Writing Good Skills

This document defines what separates a great skill from a mediocre one.

Use it as a quality check before submitting a skill to the library.

---

## The Core Standard

A good skill should make Claude's output **consistently better** than if Claude had no skill at all.

If you cannot demonstrate that difference with a real example, the skill is not ready.

---

## What Makes a Good Skill

### 1. One Clear Purpose

A skill should do one thing.

**Good:** Debug a JavaScript error and explain the fix
**Bad:** Help with coding (write code, debug it, explain things, review PRs...)

If a skill tries to do multiple things, split it into multiple skills.

---

### 2. A Defined Workflow

The workflow section is the heart of a skill. It must be:

- **Ordered** — steps happen in a specific sequence
- **Specific** — each step is an action, not a vague direction
- **Complete** — no important step is missing

**Weak workflow:**
```
1. Understand the problem.
2. Fix the code.
3. Explain it.
```

**Strong workflow:**
```
1. Read the error message and identify the exact failure point.
2. Locate the relevant code block.
3. Identify the root cause (do not assume — trace back to the source).
4. Propose the fix with a corrected code snippet.
5. Explain why the error occurred in plain language.
6. Mention any related issues the user should be aware of.
7. Suggest how to prevent this error in the future.
```

The strong version produces better output because Claude cannot skip or rush any step.

---

### 3. Explicit Rules

Rules prevent the most common failures.

Think about what Claude typically gets wrong when performing this task without guidance — and write a rule that prevents each mistake.

**Examples of useful rules:**
- "Do not write the conclusion before writing all body sections."
- "Never invent statistics or cite sources you cannot verify."
- "If the input is ambiguous, ask one clarifying question before starting."
- "Use the user's exact phrasing when referencing their topic."

---

### 4. Clear Inputs

If Claude does not know what information it needs, it will start with insufficient context or make assumptions.

List every piece of information the skill requires. Label optional inputs.

---

### 5. A Defined Output

Tell Claude exactly what to return and in what format.

Vague output instructions produce vague output.

**Weak:** Return the result.
**Strong:** Return the corrected code block, a plain-language explanation of the root cause, and one prevention tip — all in Markdown.

---

### 6. Tested with Real Examples

Before submitting a skill, test it with Claude using at least two real use cases.

If the output is not noticeably better than Claude without the skill, revise the workflow and rules.

---

## What Makes a Bad Skill

### Too Generic

```
## Purpose
Write really good content.
```

This tells Claude nothing it does not already know.

### Workflow-Free

A skill without a workflow is just a prompt. It gives Claude direction without process.

### Untestable

If you cannot describe what "good output" looks like for this skill, you cannot evaluate it, and you cannot improve it.

### Overlapping

If the skill covers something another skill already handles, merge them or narrow the focus.

---

## Skill Engineering Mindset

Think of a skill like a professional brief.

When you hire an expert — an editor, a developer, a researcher — you don't just say "do a good job." You describe the process you want them to follow, the constraints they must respect, and exactly what you expect at the end.

A skill is that brief, written for Claude.

---

## Quick Self-Check

Before submitting, ask:

1. Can I describe this skill's purpose in one sentence?
2. Would a stranger understand the workflow steps without asking me questions?
3. Do the rules prevent real mistakes that happen without them?
4. Is the expected output clearly defined?
5. Have I tested this with Claude on a real task?
6. Does Claude's output improve meaningfully when using this skill?

If the answer to any of these is no — revise before submitting.
