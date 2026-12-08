---
name: deep-research
description: Use when investigating complex technical questions, evaluating tradeoffs, or gathering evidence before a decision.
---

# Deep Research

## When to Use This Skill
- Investigating a complex technical question with no obvious answer
- Evaluating tradeoffs between multiple approaches
- Gathering evidence before making an architecture or tooling decision
- Synthesizing information from multiple sources into a structured recommendation

## Workflow
1. Define the research question clearly — what decision depends on the answer
2. Identify sources: official docs, GitHub issues, blog posts, benchmarks, and community discussions
3. Gather evidence: read, take notes, and bookmark primary sources
4. Cross-reference: compare claims across independent sources
5. Identify gaps: what's missing from the available evidence
6. Evaluate tradeoffs: weigh pros, cons, and context for each option
7. Structure the output: question, evidence, analysis, recommendation
8. Cite sources so the reasoning can be verified
9. Generate the final HTML report file (see "Final Output" below)

## Rules
- Always cite primary sources — don't repeat unverified claims
- Distinguish between facts, opinions, and speculation
- Present multiple perspectives before making a recommendation
- Acknowledge uncertainty — don't overstate confidence in conclusions
- Revisit conclusions when new evidence emerges
- Keep the research focused on the original question

## Final Output
Every research run must end by writing a single self-contained HTML report file.

**Location and name:** `<cwd>/research-<slug>-<YYYY-MM-DD>.html`, where `<slug>` is a short
kebab-case version of the research question (e.g. `research-sqlite-vs-postgres-2026-12-08.html`).
If a file with that name already exists, append `-2`, `-3`, and so on rather than overwriting.
After writing it, tell the user the absolute path.

**Requirements:**
- One file, no external dependencies: inline CSS in a `<style>` block, no CDN links,
  no external fonts or scripts. It must render correctly when opened from disk with no network.
- Valid HTML5: `<!DOCTYPE html>`, `<html lang="en">`, `<head>` with `<meta charset="utf-8">`
  and `<meta name="viewport" content="width=device-width, initial-scale=1">`, `<title>`.
- Readable typography: max-width content column (~70ch), system font stack, generous line
  height, responsive layout that works on mobile.
- Support `prefers-color-scheme: dark` via CSS variables.

**Structure:**
1. `<header>` — the research question as the `<h1>`, plus date and a one-line verdict/answer.
2. Summary / TL;DR — the recommendation up front, in 3–5 bullets.
3. Evidence — findings grouped by theme, each claim labeled `Fact`, `Opinion`, or `Speculation`.
4. Analysis — tradeoffs per option, ideally a comparison table.
5. Gaps & uncertainty — what the evidence does not settle.
6. Recommendation — the decision, the conditions under which it would change, and next steps.
7. Sources — a `<section id="sources">` with an ordered list; every source is a real link with
   title, publisher, and access date. Give each source an `id` (e.g. `src-1`) and link citations
   in the body to it with `<a href="#src-1">[1]</a>`.

**Content rules:**
- The HTML must contain the same claims, citations, and caveats as the analysis — do not
  compress or drop uncertainty when formatting.
- Use semantic elements (`<section>`, `<h2>`, `<table>`, `<blockquote>`, `<code>`) rather than
  a wall of `<div>`s, and give tables proper `<thead>`/`<th scope="col">`.
- Escape `<`, `>`, and `&` in prose. Do not paste raw HTML from sources.
- Keep it skimmable: short paragraphs, scannable headings, no giant unbroken blocks of text.

**Checklist before finishing:**
- [ ] File written at the stated path, opens standalone in a browser
- [ ] All citations resolve to entries in the Sources section
- [ ] Every source link is real and was actually consulted
- [ ] Facts, opinions, and speculation are distinguished
- [ ] Uncertainty is stated explicitly
