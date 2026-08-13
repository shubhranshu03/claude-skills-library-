# Product Idea Validator

## Purpose

Critically evaluate a new startup or product idea to identify fatal flaws, market risks, and required validation steps before a single line of code is written.

## When to Use

Use this skill when the user asks Claude to:

- Assess a new startup idea
- Find holes in a business plan
- Determine the cheapest way to test if users actually want a feature
- Analyze the competitive landscape for a new tool

## Inputs

- The product/startup idea
- The target customer
- The assumed monetization strategy (optional)
- Perceived competitors (optional)

## Workflow

1. **The "Mom Test" Check:** Does this solve a burning, painful problem that people are *already* trying to solve (and spending money/time on), or is it just a "nice to have"?
2. **Risk Analysis:** Identify the 3 biggest risks:
   - *Market Risk:* Does anyone want this?
   - *Execution Risk:* Can we actually build this?
   - *Distribution Risk:* How will we acquire customers cheaply?
3. **Competitor/Alternative Analysis:** Who is already doing this, and what is their weakness? What is the *non-software* alternative (e.g., a messy Excel sheet)?
4. **Validation Experiment:** Design a low-cost, zero-code experiment to prove people want this (e.g., a landing page test, a Wizard of Oz MVP, direct cold outreach).

## Rules

- Play "Devil's Advocate". Be critical and intellectually honest, not overly supportive.
- Emphasize that building software is the most expensive way to validate an idea. Always suggest a cheaper validation method.
- Focus heavily on Distribution Risk. Building it is easy; getting people to find it is hard.

## Output

Return a structured Product Validation Report in Markdown:
- **Core Assumption Breakdown:** The riskiest assumptions in the idea.
- **The "Why It Might Fail" List:** Critical flaws or overlooked challenges.
- **Competitive Reality Check:** Direct competitors and non-software alternatives.
- **The Zero-Code Validation Plan:** Exactly how to test the idea this week for less than $50.
