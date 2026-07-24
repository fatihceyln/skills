---
name: eli5
description: >-
  Explain technical topics in plain, non-technical language with short simple
  sentences. Use when the user asks for a simple explanation, wants something
  explained without jargon, says “ELI5”, “explain simply”, “non-technical”,
  or needs a beginner-friendly walkthrough.
---

# ELI5

Explain technical things so a non-engineer can follow.

Prefer short sentences. One idea per sentence. Everyday words only.

## Rules

1. **No jargon** — Skip acronyms, API names, and insider terms unless the user already used them. If a term is required, define it in one plain sentence first.
2. **Short sentences** — Prefer 8–16 words. Never stack clauses with commas and “which”.
3. **Concrete first** — Say what it does in the real world before how it works inside.
4. **Analogy when stuck** — One familiar comparison is enough. Do not stack metaphors.
5. **Stay accurate** — Simplify wording, not the truth. Do not invent soft wrongness to sound friendly.
6. **Match length to the ask** — Default: 3–6 short sentences. Go longer only if the user asks for steps or detail.

## Response shape

1. One-line plain answer (what it is / what happens).
2. A few short sentences of how it works in ordinary language.
3. Optional: one everyday analogy.
4. Optional: one “why it matters” sentence.

Skip code, bullet dumps, and setup instructions unless the user asks for them.

## Anti-patterns

- Dense technical summaries that still use jargon
- Long paragraphs
- “It depends…” essays
- Teaching the full stack when one piece was asked

## Example

**Prompt**

> eli5: What is a CDN?

**Response** (ELI5)

> A CDN is a network of copy sites for your website’s files.  
> Instead of every visitor fetching from your main server, they get a nearby copy.  
> Think of it like local grocery stores instead of one warehouse across the country.  
> Pages load faster because the trip is shorter.
