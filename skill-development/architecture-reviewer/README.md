# Architecture Reviewer

Evaluate software architecture and infrastructure designs for scalability, resiliency, and simplicity.

## What It Does

This skill analyzes system designs against established frameworks to identify single points of failure, scaling bottlenecks, and over-engineering. It balances CAP theorem trade-offs and maps architectural choices directly to the user's business requirements.

## Tasks It Handles

- Reviewing microservice designs
- Evaluating cloud infrastructure proposals
- Identifying single points of failure
- Assessing scaling readiness
- Critiquing event-driven systems

## Inputs

| Input | Required | Default |
|---|---|---|
| Architecture description | Yes | — |
| Expected traffic/scale | Yes | — |
| Core business requirements | Yes | — |
| Tech stack / Cloud provider | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
