# Action Item Extractor

Scan transcripts and documents to identify specific tasks, assignees, and deadlines.

## What It Does

This skill reads through text looking for commitments and requests, extracting them into a clear, trackable table. It avoids confusing general discussion points with actionable tasks and notes when assignments or deadlines are unclear.

## Tasks It Handles

- Extracting tasks from meeting transcripts
- Pulling action items from long email threads
- Identifying next steps in planning documents
- Creating structured to-do lists from unstructured text

## Inputs

| Input | Required | Default |
|---|---|---|
| Source text (transcript/notes) | Yes | — |
| Specific people involved | No | — |
| Output format | No | Markdown table |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
