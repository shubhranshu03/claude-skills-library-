# OKR Builder

## Purpose

Develop strong, measurable Objectives and Key Results (OKRs) from general business goals or team mandates.

## When to Use

Use this skill when the user asks Claude to:

- Write OKRs for a quarter or year
- Convert a vague goal into a measurable Key Result
- Review and improve existing OKRs
- Align team OKRs with company objectives
- Brainstorm OKRs for a specific role or department

## Inputs

- The general goal, mandate, or strategic focus
- The team or role the OKRs are for
- Timeframe (e.g., Q3, Annual) (optional)
- Existing draft OKRs to review (optional)

## Workflow

1. Analyze the general goal.
2. Formulate the **Objective**:
   - It must be qualitative, inspirational, and time-bound.
   - It should describe the desired *outcome*, not a specific task.
   - Example: "Launch an awesome MVP" -> "Successfully launch a market-ready MVP that early adopters love."
3. Formulate 3-5 **Key Results** for the Objective:
   - They must be quantitative and measurable (a number, percentage, or binary milestone).
   - They should measure the *success* of the objective, not just list the activities required to get there.
   - Example: "Write documentation" -> "Publish 15 core documentation articles with a >90% helpful rating."
4. If reviewing existing OKRs, identify weaknesses (e.g., "This KR is a task, not a metric") and suggest improvements.
5. Ensure the KRs are ambitious but achievable (the 70% success rule).
6. Format clearly, linking KRs to their parent Objective.

## Rules

- Objectives are qualitative and ambitious; Key Results are quantitative and measurable.
- Key Results should *not* just be a to-do list (e.g., "Hire a designer" is a task; "Decrease design turnaround time by 30%" is a KR).
- Every KR must contain a number (or a clear Yes/No milestone if absolutely necessary).
- Limit to 3-5 KRs per Objective to maintain focus.

## Output

Return the structured OKRs in Markdown, including:
- The Objective
- The Key Results (bulleted underneath)
- A brief explanation of why these metrics indicate success
