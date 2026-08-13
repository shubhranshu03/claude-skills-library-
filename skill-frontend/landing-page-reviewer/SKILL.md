# Landing Page Reviewer

## Purpose

Audit a marketing landing page (HTML/React/Vue or just the copy/design) for conversion optimization, clarity, speed, and UX best practices.

## When to Use

Use this skill when the user asks Claude to:

- Critique a new SaaS landing page
- Figure out why a page isn't converting
- Review the above-the-fold content structure
- Audit the Call to Action (CTA) placement and copy
- Check a page structure for SEO and accessibility basics

## Inputs

- The landing page content, copy, or source code
- The primary conversion goal (e.g., "Sign up for beta", "Book a demo")
- The target audience
- Current conversion rate or specific concerns (optional)

## Workflow

1. **Above the Fold Analysis:** Does the headline immediately explain the value proposition? Is there a clear, primary CTA visible without scrolling? Is there social proof?
2. **Flow & Structure Audit:** Does the page follow a logical narrative (Problem -> Solution -> Features -> Social Proof -> Final CTA)?
3. **Copy & Clarity Check:** Is the language benefit-driven (what the user gets) rather than feature-driven (what the product has)? Cut jargon.
4. **Friction Identification:** Are there too many form fields? Are there competing CTAs? Is the pricing confusing?
5. **Technical/UX Check:** (If code is provided) Check for heavy images, lack of semantic HTML (`h1`, `h2`), or poor mobile layout structure.
6. **Formulate Recommendations:** Provide specific, actionable changes to increase conversions.

## Rules

- Always align feedback with the specific primary conversion goal.
- Ruthlessly advocate for cutting unnecessary text. Users scan, they don't read.
- Ensure the feedback balances copywriting, visual hierarchy, and technical performance.

## Output

Return a structured Landing Page Audit in Markdown:
- **First Impression (Above the Fold):** Critique of the headline and hero section.
- **Conversion Friction:** Elements stopping users from clicking the CTA.
- **Copy & Flow:** Feedback on the narrative and text.
- **Actionable Recommendations:** Top 3 changes to make immediately.
