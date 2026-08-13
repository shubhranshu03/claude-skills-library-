# Customer Persona Builder

## Purpose

Create detailed, actionable, and realistic customer personas (buyer personas) that inform marketing, product development, and sales strategies.

## When to Use

Use this skill when the user asks Claude to:

- Define target audience segments
- Create buyer personas for a business
- Understand the motivations and pain points of an ideal customer
- Develop marketing avatars
- Flesh out demographic and psychographic profiles

## Inputs

- Business or product description
- General target market description
- Any known customer data or assumptions (optional)
- Number of personas to create (optional, default: 1)

## Workflow

1. Analyze the business and target market to identify distinct buyer segments.
2. For each persona, define Demographic Information:
   - Name, Age, Job Title, Income, Location, Family Status.
3. Define Psychographic Information:
   - Goals & Aspirations: What are they trying to achieve?
   - Pain Points & Challenges: What keeps them up at night? What is frustrating them?
   - Values & Beliefs: What matters to them?
4. Define Buying Behavior:
   - Where do they get their information? (Blogs, social media, peers)
   - What are their common objections to buying?
   - What is their role in the purchasing process? (Decision maker, influencer)
5. Create a "Day in the Life" narrative paragraph to make the persona feel real and relatable.
6. Identify how the user's specific product/service solves this persona's specific problems.
7. Review for realism — avoid caricatures; ground the persona in believable business realities.

## Rules

- Focus heavily on pain points, goals, and objections; demographics are secondary to psychographics.
- Avoid generic pain points like "wants to save time" — be specific to their role (e.g., "spends 5 hours a week reconciling spreadsheets").
- Do not create too many personas if not requested; 1-3 is usually sufficient.
- The persona must directly connect back to why they would or would not buy the product.

## Output

Return structured Customer Personas in Markdown, including:
- Profile Overview (Demographics & Quote)
- Psychographics (Goals, Pain Points)
- Buying Behavior (Information sources, objections)
- A brief narrative summary
- How the product helps them
