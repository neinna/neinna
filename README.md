# Inna

I build agentic, data-grounded consumer tools.

My current work sits at the intersection of AI product development, retrieval systems, model evaluation, and practical automation: tools that help people make decisions from messy real-world information, plus the agent workflows that help build those tools faster.

## Current Thesis

AI products only become useful when they are grounded, observable, and small enough to trust. The interesting work is not just making a model answer. It is deciding what the model should never decide, what should be deterministic, what should be evaluated, and how the system should improve without becoming a black box.

## Projects

### [AdmitDay](https://github.com/neinna/AdmitDay)

AI-powered NYC public high school admissions navigator for families building school lists from 700+ programs across 400+ schools.

What it shows:

- Product judgment in a high-anxiety consumer workflow.
- Deterministic filters plus RAG, instead of pure chat.
- Grounded school rationales with strict data boundaries.
- Evals, smoke tests, data refresh, observability, and rate limiting.
- A guarded autonomous coding-agent pipeline.

Live: https://www.admitday.com

### [Payment Route Discovery](https://github.com/neinna/pmnt-route-discovery)

Plain-language route intelligence for B2B cross-border payments. The app compares stablecoin, crypto PSP, local PSP, and legacy rails for a specific payment corridor and amount.

What it shows:

- Structured extraction from messy business intent.
- Vendor and rail comparison as a decision-support surface.
- A compact prototype for testing financial-infrastructure product ideas.

Live: https://pmnt-route-discovery.vercel.app

### [Skills Public](https://github.com/neinna/skills-public)

Reusable instruction sets for agent workflows, starting with a dinner-party execution partner skill.

What it shows:

- Agent behavior design.
- Prompt/process packaging.
- Turning tacit workflows into reusable operating systems.

## What I Am Learning Next

- Automated model evals for coding agents and product agents.
- Cost, latency, and quality observability with tools like Langfuse.
- Model routing by task complexity, using structured plan output and written success criteria instead of keyword rules.
- Open-weight model workflows alongside frontier hosted models.
- Product analytics that treat AI behavior as something measurable, not magical.

## Working Style

I like systems where the model has room to reason, but the product has hard rails: tests, evals, provenance, rate limits, review gates, and clear definitions of success before the output exists.
