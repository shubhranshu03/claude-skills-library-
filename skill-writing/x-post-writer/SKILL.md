# X Post Writer

## Purpose

Write concise, high-impact posts for X (formerly Twitter) that communicate one clear idea and drive engagement.

## When to Use

Use this skill when the user asks Claude to:

- Write a post or thread for X
- Turn an idea, insight, or opinion into an X post
- Rewrite a longer piece of content as a shareable post
- Create a series of posts on a topic
- Write a hook or opening line for a thread

## Inputs

- Core idea or message to communicate
- Tone (optional, default: direct and conversational)
- Post type: single post or thread (optional, default: single post)
- Target audience (optional)
- Any must-include phrases or keywords (optional)

## Workflow

1. Identify the single most important idea in the user's input. Strip everything else.
2. Decide the format: single post or thread.
3. For a single post:
   a. Write the opening line — the hook. It must create curiosity, tension, or immediate value.
   b. Write the body (if needed) — one or two sentences that deliver the idea.
   c. Write a closing line or call to action (optional but high-impact).
   d. Count characters — stay under 280 (or note thread break points).
4. For a thread:
   a. Write the hook post — the first post must compel a reader to click "read more."
   b. Write each subsequent post as a standalone point, with logical progression.
   c. End the thread with a summary or call to action post.
5. Review for clarity: remove any word that does not add meaning.
6. Remove filler, hedging, and anything that weakens the message.
7. Return the post or thread in plain text, with thread posts numbered.

## Rules

- Every post must open with a strong, specific hook — not a generic opener.
- Do not use vague openers like "Here's a thought..." or "I've been thinking..."
- Avoid bullet points in single posts — write in sentences.
- Never exceed 280 characters per post without a thread break.
- Prefer short sentences. Cut everything that does not add value.
- Do not add hashtags unless the user specifically requests them.
- Write in active voice.
- One idea per post. Do not try to say two things at once.

## Output

Return the post(s) in plain text.
- For a single post: one block of text, under 280 characters.
- For a thread: each post numbered (1/, 2/, 3/ etc.), separated by a blank line.
