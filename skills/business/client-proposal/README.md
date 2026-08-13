# Client Proposal

Write a professional, persuasive client proposal that converts.

## What It Does

This skill gives Claude a structured framework for writing client proposals that lead with the client's problem — not the seller's credentials — and present scope, deliverables, timeline, and price with complete clarity.

## Tasks It Handles

- Writing freelance project proposals
- Creating service proposals or statements of work
- Drafting consulting engagement letters
- Building proposals for creative, technical, or business projects

## Inputs

| Input | Required | Default |
|---|---|---|
| Service or project type | Yes | — |
| Client's problem or goal | Yes | — |
| Proposed solution / services | Yes | — |
| Deliverables | Yes | — |
| Timeline | Yes | — |
| Price or budget range | Yes | — |
| Client name or company | No | — |
| User's name or company | No | — |
| Tone | No | Professional and confident |

## Example

**Input:**

```
Service: Website redesign
Client: A boutique law firm — they said their current site looks "outdated and cheap"
Solution: Full redesign — new design, copy, CMS setup
Deliverables: 5-page website, mobile-responsive, CMS, 3 rounds of revisions
Timeline: 6 weeks
Price: $4,200
My name: Jordan Lee, Freelance Web Designer
```

**Output:**

A complete 6-section proposal in Markdown — opening with the client's "outdated" problem, a solution explanation, a specific deliverables list, a 3-phase timeline, a clearly stated $4,200 investment, and a single next-step action for the client.

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
