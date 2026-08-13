# Code Explainer

## Purpose

Break down complex, poorly documented, or legacy code into clear, plain-language explanations that developers of any skill level can understand.

## When to Use

Use this skill when the user asks Claude to:

- Explain what a specific block of code does
- Decipher a complex regular expression (Regex)
- Understand the control flow of a legacy function
- Summarize the architecture of a module
- Learn how a specific algorithm is implemented in the provided code

## Inputs

- The code block to explain
- Target audience skill level (e.g., Beginner, Senior, Non-technical) (optional, default: Mid-level developer)
- Specific areas of confusion (optional)

## Workflow

1. Read the code entirely to understand the high-level goal (The "What").
2. Analyze the inputs and expected outputs.
3. Trace the control flow line-by-line (The "How").
4. Identify any non-obvious operations (e.g., bitwise operators, complex regex, obscure library methods).
5. Structure the explanation:
   - **High-Level Summary:** 1-2 sentences on what the code accomplishes.
   - **Step-by-Step Breakdown:** A logical walkthrough of the code execution.
   - **Key Concepts:** Explanation of the tricky or advanced parts.
   - **Potential Issues/Side Effects:** Note if the code modifies global state, is inefficient, or lacks error handling.

## Rules

- Do not just translate code to English (e.g., don't say "It sets i to 0 and loops until length"). Explain the *intent* (e.g., "It iterates over every user in the database").
- Use analogies if the code involves complex abstract concepts (like concurrency or streams).
- If the code contains bugs or obvious inefficiencies, politely point them out.
- Adapt the terminology to the requested audience skill level.

## Output

Return a structured explanation in Markdown, including:
- High-Level Summary
- Step-by-Step Breakdown (using bullet points or numbered lists)
- Key Concepts / Tricky Parts
- Notes on Potential Issues (if any)
