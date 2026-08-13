# LinkedIn Writer

Write authentic, engaging LinkedIn posts that read like a real person — not a brand.

## What It Does

This skill gives Claude a structured approach to LinkedIn content that avoids the two most common failures: corporate-speak and generic openers.

It produces posts that feel personal and professional at the same time — the combination that actually earns engagement on LinkedIn.

## Tasks It Handles

- Writing thought leadership posts on industry topics
- Turning a work experience or lesson into a shareable story
- Sharing professional achievements without sounding self-promotional
- Creating content that starts conversations in the comments
- Repurposing articles or insights into LinkedIn format

## Inputs

| Input | Required | Default |
|---|---|---|
| Core message or story | Yes | — |
| Tone | No | Professional but personal |
| Goal (inform / inspire / converse / authority) | No | — |
| Key detail or experience | No | — |
| Target audience | No | — |

## Example

**Input:**

```
Message: I used to think being busy meant being productive. A burnout last year taught me it doesn't.
Goal: Inspire — be honest and relatable
Tone: Vulnerable but grounded
Audience: Managers and team leads
```

**Output:**

```
Last year I was the busiest I had ever been.

I was also the least effective.

I was in back-to-back meetings from 8am to 7pm.
Inbox always open. Slack always pinging.
Constant context switching. Zero deep work.

I called it productivity.
It was actually just noise at high volume.

Then I burned out.

Three weeks to recover. A month to figure out what went wrong.

What I learned:

Busy is a state.
Productive is a result.

They are not the same thing, and confusing them costs you.

Now I protect two hours every morning for deep work.
No meetings. No messages. Nothing but the work that actually matters.

My output is higher. My stress is lower.

The calendar that looked "less full" turned out to be far more effective.

What did it take for you to figure this out?
```

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
