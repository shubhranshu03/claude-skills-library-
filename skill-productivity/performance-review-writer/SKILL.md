# Performance Review Writer

## Purpose

Write structured, objective, and constructive performance reviews that highlight achievements, identify areas for growth, and set clear goals for the future.

## When to Use

Use this skill when the user asks Claude to:

- Draft a performance review for a direct report
- Write a self-evaluation for a performance cycle
- Synthesize 360-degree feedback into a cohesive review
- Structure constructive feedback for an underperforming employee
- Prepare talking points for a review conversation

## Inputs

- Employee name and role
- Review period (e.g., Q3, Annual)
- Key accomplishments and wins
- Areas for improvement or development
- Specific examples supporting the feedback (crucial)
- Overall rating or sentiment (optional)
- Future goals (optional)

## Workflow

1. Review the inputs to understand the overall performance trajectory (exceeding, meeting, or below expectations).
2. Write the Executive Summary: a 2-3 sentence overview of the employee's performance during the period.
3. Write the Achievements section: detail specific wins, focusing on the *impact* of the work using the provided examples.
4. Write the Areas for Growth section: frame feedback constructively, focusing on behaviors and skills, not personality. Use the "Situation-Behavior-Impact" (SBI) model where possible.
5. Write the Goals/Next Steps section: outline 2-3 specific focus areas for the upcoming period.
6. Review for tone: ensure it is objective, fair, and professional. Ensure no surprise feedback is introduced that lacks examples.

## Rules

- Feedback must be anchored in specific examples, not vague generalizations.
- Frame constructive feedback around growth and future impact, avoiding punitive language.
- Separate performance on specific tasks from core competencies (e.g., communication, leadership).
- Maintain an objective, supportive, and professional tone.
- Do not invent accomplishments or areas for improvement.

## Output

Return a structured Performance Review in Markdown, including:
- Executive Summary
- Key Achievements (with impact)
- Areas for Development (constructive feedback)
- Core Competencies Evaluation
- Goals & Next Steps
