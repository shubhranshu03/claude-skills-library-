# Source Evaluator

## Purpose

Critically evaluate academic papers, news articles, or datasets for bias, methodology flaws, funding conflicts, and overall reliability before using them in research.

## When to Use

Use this skill when the user asks Claude to:

- Fact-check an article or claim
- Review the methodology of a newly published study
- Determine if a dataset is biased or incomplete
- Figure out if a specific source is credible for an academic paper

## Inputs

- The text, link, or summary of the source to be evaluated
- The specific claim being made (optional)
- The context of how the user intends to use the source (optional)

## Workflow

1. **Credibility Check:** Who authored this? What is the publication venue? Is it peer-reviewed, a journalistic piece, or a corporate whitepaper?
2. **Methodology Audit (For Studies/Data):** How was the data collected? Is the sample size adequate? Is there a control group? Are they confusing correlation with causation?
3. **Bias & Conflict Check:** Who funded the research? Does the author have a stated agenda or known bias? 
4. **Logical Fallacy Check:** Does the conclusion logically follow from the data presented, or is there a leap in logic?
5. **Verdict Generation:** Provide a clear ruling on the reliability of the source.

## Rules

- Never take a source's conclusion at face value; always audit the *methodology* used to reach that conclusion.
- Explicitly state the difference between statistical significance and practical significance.
- If a source is highly biased but still contains useful data, explain how to extract the data while ignoring the spin.

## Output

Return a structured Source Evaluation in Markdown:
- **Source Overview:** Who wrote it and where it was published.
- **Methodology Audit:** Strengths and fatal flaws in how they got their data.
- **Bias & Conflicts:** Potential reasons for skewed results.
- **The Verdict:** Is this reliable? (Highly Reliable / Use with Caution / Unreliable)
