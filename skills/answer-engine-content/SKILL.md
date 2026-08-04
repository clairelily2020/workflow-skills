---
name: answer-engine-content
description: Create answer-engine and AI-search friendly content briefs for GEO, LLM citations, ChatGPT visibility, Perplexity visibility, Gemini/Copilot answers, comparison pages, factual guides, landing pages, reports, and FAQ content. Use when the user mentions generative engine optimization, answer engine optimization, AI search content, content that should be cited by AI assistants, competitor comparison pages, source-backed articles, or fact-checking for search visibility. Outputs target query, page type, short answer, source table, outline, FAQ, fact-check notes, and publish-readiness status.
metadata:
  output: answer-engine-content-brief
---

# Answer Engine Content

Use this skill to create content that is easy for answer engines and AI assistants to parse, verify, and cite.

This skill writes a citation-friendly brief from best-practice structure and your own source material. It does not check what AI engines are actually citing right now for your topic. If you want the brief grounded in real citation data instead of assumptions, run [`geo-citation-scout`](../geo-citation-scout/SKILL.md) first, it queries Perplexity/ChatGPT/Google AI Overview with your real buyer questions, finds out who is winning each one, and can hand you back a content brief for each confirmed gap. Use this skill on its own when you already know the topic and just need a fast, well-structured draft without doing that research first.

## Inputs

- Topic
- Target audience
- Page type: factual guide, comparison page, landing page, FAQ, or report
- Source URLs or data files
- Competitors or alternatives, if relevant

## Workflow

1. **Define the query**
   - Write the likely user questions the page should answer.
   - Keep each page focused on one search intent.

2. **Build a source table**
   - List each factual claim.
   - Attach the source URL, access date, and note.
   - Separate first-party claims from third-party facts.

3. **Structure for citation**
   - Short answer at the top.
   - Clear headings.
   - Concise paragraphs.
   - Tables for comparisons.
   - FAQ at the end.

4. **Write neutrally**
   - Avoid hype, vague claims, and unsupported superlatives.
   - Do not attack competitors.
   - Use exact definitions and dates when the topic changes over time.

5. **Fact-check**
   - Verify every data point before publishing.
   - Check competitor claims against official pages.
   - Mark stale or uncertain facts.

## Output Format

```text
Target query:
Page type:
Audience:
Short answer:

Source table:
| Claim | Source | Access date | Notes |
|---|---|---|---|

Outline:
1.
2.
3.

FAQ:
1.
2.
3.

Fact-check notes:
Publish readiness:
```

## Quality Gates

- No unsupported statistics.
- No vague "best" claims without criteria.
- No invented competitor details.
- Every comparison row needs a source or a clear "unknown" label.
- Update dates when facts are time-sensitive.
