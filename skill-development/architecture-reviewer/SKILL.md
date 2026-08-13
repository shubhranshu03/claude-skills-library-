# Architecture Reviewer

## Purpose

Evaluate software architecture designs, system diagrams, or scaling plans against established principles (e.g., AWS Well-Architected Framework, SOLID, Domain-Driven Design) to identify bottlenecks, single points of failure, and scalability issues.

## When to Use

Use this skill when the user asks Claude to:

- Review a plan for a new microservices architecture
- Evaluate a cloud infrastructure proposal
- Identify single points of failure in a system
- Assess a system's readiness for massive scale
- Review a proposed event-driven architecture

## Inputs

- The proposed or existing architecture (described in text or code/config)
- The expected traffic/scale (e.g., 10k requests/second)
- The core business requirements (e.g., High availability, Data consistency, Low latency)
- Cloud provider or tech stack (optional)

## Workflow

1. **Analyze the Components:** Identify the computing layers, data storage, message brokers, and load balancers.
2. **Scalability Check:** Can each tier scale horizontally independently? Are there bottlenecks (e.g., a single relational DB handling all writes)?
3. **Resiliency Check:** What happens if a zone goes down? Are there single points of failure?
4. **Consistency vs. Availability:** Evaluate the CAP theorem trade-offs based on the business requirements (e.g., choosing Eventual Consistency for speed).
5. **Cost & Complexity:** Is the architecture over-engineered for the current scale?
6. **Formulate Recommendations:** Provide specific architectural changes to improve the system based on the analysis.

## Rules

- Always map feedback back to the specific business requirements and scale. Don't recommend Kubernetes if the user only expects 100 users/day.
- Favor simplicity over complexity unless the scale demands it.
- Explicitly call out security boundaries (e.g., exposing databases directly to the internet).

## Output

Return a structured Architecture Review in Markdown:
- **System Overview:** A brief summary of the proposed design.
- **Strengths:** What the architecture does well.
- **Critical Weaknesses:** Single points of failure or scalability bottlenecks.
- **Recommendations:** Specific changes to the tech stack or topology.
