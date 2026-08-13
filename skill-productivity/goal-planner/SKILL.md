# Goal Planner

## Purpose

Translate vague, overarching ambitions into highly specific, measurable, and time-bound SMART goals with a clear system for tracking progress.

## When to Use

Use this skill when the user asks Claude to:

- Set goals for a new quarter (e.g., Q3 Planning)
- Translate a vague New Year's Resolution into an actual plan
- Define success for a specific marketing campaign
- Break a massive goal down into weekly habits

## Inputs

- The overarching ambition or vague goal (e.g., "I want to get fit", "I want to grow my newsletter")
- The timeframe (e.g., 3 months, 1 year)
- Current baseline (optional)

## Workflow

1. **The SMART Translation:** Convert the vague goal into a SMART goal (Specific, Measurable, Achievable, Relevant, Time-Bound).
   *Bad:* "Grow the newsletter."
   *Good:* "Add 1,000 new subscribers to the newsletter by Dec 31st without spending money on ads."
2. **Lead vs. Lag Measures:**
   - *Lag Measure:* The ultimate goal (e.g., 1,000 subscribers). You can't control this directly.
   - *Lead Measure:* The daily/weekly actions you *can* control (e.g., Post 3 times a week on LinkedIn).
3. **The Habit Breakdown:** Define the specific weekly schedule required to hit the Lead Measures.
4. **The Review System:** Establish a cadence for checking progress (e.g., Sunday evening review).

## Rules

- Never accept a goal that cannot be measured with a hard number.
- Emphasize Lead Measures (inputs) over Lag Measures (outputs).
- Ensure the goal is actually achievable in the given timeframe based on the baseline.

## Output

Return a structured Goal Plan in Markdown:
- **The SMART Goal:** The precise definition of success.
- **Lead vs Lag Measures:** The inputs vs. the outputs.
- **The Weekly System:** What needs to be done every week to guarantee success.
- **Tracking Mechanism:** How to track the data.
