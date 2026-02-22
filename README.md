# explain-like-pm

A Claude Code skill that explains technical concepts at a PM level — smart, practical, and always tied to business context.

## What it does

When you encounter a technical term or concept you want to understand better, this skill breaks it down the way a good engineering mentor would — no dumbing down, no jargon walls. It explains *what* it is, *why* it matters, and *how* it affects your product decisions.

## Usage

In Claude Code:

```
/explain-like-pm prompt caching
/explain-like-pm rate limiting vs throttling
/explain-like-pm webhooks vs polling
/explain-like-pm database indexing
```

## Output format

Every explanation includes:

- **TL;DR** — one sentence definition
- **The Concept** — how it actually works
- **Real-World Examples** — things you'd encounter as a PM
- **When to Use This** — practical guidance
- **Business Impact** — why it matters for product decisions
- **Comparison table** — vs. related concepts
- **Common Misconceptions** — what PMs often get wrong
- **Questions to Ask Engineers** — smart follow-up questions

## Bonus

Automatically saves each explanation to your local knowledge library at `~/Claude/knowledge/` so you can reference it later.

## Built for

PMs who are building technical fluency — people who are smart and curious but want explanations that connect to the work they actually do.
