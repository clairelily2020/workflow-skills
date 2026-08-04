# Workflow Skills

![Workflow Skills hero](images/workflow-skills-hero-libtv.png)

Reusable AI workflow skills for people who need agents to do real work, not just answer questions.

This repo collects portable `SKILL.md` workflows for Codex, Claude Code, Cursor-style agents, OpenCode, and other local AI agent environments. Each skill describes when to use it, what inputs it needs, how the agent should work, what it should output, and what quality checks must pass before the result is useful.

> The first version of this repo was too raw. This version is organized around jobs people actually recognize: B2B SaaS marketing, personal media creation, story/drama creation, content operations, and workflow installation decisions.

## Who This Is For

| You are | Start here | What you get |
|---|---|---|
| B2B SaaS marketer or founder | [`b2b-saas-marketing-os`](skills/b2b-saas-marketing-os/SKILL.md) | ICP lists, answer-engine content, reporting, ad briefs, install decisions |
| AI self-media creator | [`self-media-creator-os`](skills/self-media-creator-os/SKILL.md) | GitHub/repo notes into X, LinkedIn, Xiaohongshu, WeChat, Jike, Bluesky drafts |
| Short drama or comic creator | [`story-drama-creator-os`](skills/story-drama-creator-os/SKILL.md) | concept, episode outline, scene cards, production checklist |
| Agent workflow builder | [`workflow-install-gate`](skills/workflow-install-gate/SKILL.md) | decide whether to install, update, create, or skip a new skill/plugin |

## Skill Collections

### 1. B2B SaaS Marketing OS

For founders and lean marketing teams who need an agent to help with lead research, content, reports, and creative work.

Use this when you are doing:

- trade show exhibitor research
- ICP company list building
- GEO citation audits (what AI engines actually cite for your category, right now)
- answer-engine optimization
- weekly and monthly marketing reporting
- short-form B2B ad creative
- tool/plugin evaluation

Collection guide: [`collections/b2b-saas-marketing-os.md`](collections/b2b-saas-marketing-os.md)

Skills:

- [`b2b-saas-marketing-os`](skills/b2b-saas-marketing-os/SKILL.md)
- [`exhibitor-icp-list-builder`](skills/exhibitor-icp-list-builder/SKILL.md)
- [`geo-citation-scout`](skills/geo-citation-scout/SKILL.md)
- [`answer-engine-content`](skills/answer-engine-content/SKILL.md)
- [`marketing-reporting-pack`](skills/marketing-reporting-pack/SKILL.md)
- [`b2b-motion-ad-creative`](skills/b2b-motion-ad-creative/SKILL.md)
- [`workflow-install-gate`](skills/workflow-install-gate/SKILL.md)

### 2. Self-Media Creator OS

For builders who want to turn learning, GitHub activity, AI tool experiments, and workflow changes into regular public writing.

Use this when you want to publish on:

- X
- LinkedIn
- Xiaohongshu / Rednote
- WeChat Official Account
- Jike
- Bluesky

Collection guide: [`collections/self-media-creator-os.md`](collections/self-media-creator-os.md)

Skills:

- [`self-media-creator-os`](skills/self-media-creator-os/SKILL.md)
- [`answer-engine-content`](skills/answer-engine-content/SKILL.md)
- [`reddit-organic-warmup`](skills/reddit-organic-warmup/SKILL.md)
- [`workflow-install-gate`](skills/workflow-install-gate/SKILL.md)

### 3. Story Drama Creator OS

For short drama, comic, video, and serialized story creators who need an agent to turn an idea into a repeatable production plan.

Use this when you need:

- premise and audience fit
- character grid
- episode arc
- scene cards
- visual asset checklist
- platform packaging

Collection guide: [`collections/story-drama-creator-os.md`](collections/story-drama-creator-os.md)

Skill:

- [`story-drama-creator-os`](skills/story-drama-creator-os/SKILL.md)

## Atomic Skills

| Skill | Use it for | Output |
|---|---|---|
| [`workflow-install-gate`](skills/workflow-install-gate/SKILL.md) | Evaluating GitHub skills, plugins, MCP servers, and automation packages | install / update / create / skip decision |
| [`exhibitor-icp-list-builder`](skills/exhibitor-icp-list-builder/SKILL.md) | Turning event files, floorplans, booth maps, logo walls, and OCR into verified company lists | tiered ICP list with verification status |
| [`geo-citation-scout`](skills/geo-citation-scout/SKILL.md) | Querying Perplexity/ChatGPT/Google AI Overview with real buyer questions to see what they actually cite, then turning gaps into a website/social/backlink plan | per-query citation audit + execution package |
| [`answer-engine-content`](skills/answer-engine-content/SKILL.md) | GEO, AI search, LLM citations, comparison pages, factual guides, FAQ pages, when you already know the topic and just want a fast brief | source-backed content brief |
| [`marketing-reporting-pack`](skills/marketing-reporting-pack/SKILL.md) | Weekly/monthly marketing reports and founder updates | compact report with traceable metrics |
| [`b2b-motion-ad-creative`](skills/b2b-motion-ad-creative/SKILL.md) | TikTok, YouTube Shorts, LinkedIn video, Reddit ads, product demo clips | scene-by-scene ad brief |
| [`reddit-organic-warmup`](skills/reddit-organic-warmup/SKILL.md) | Reddit organic posting, karma building, reply banks, low-risk community activity | post/comment pack |

## Example Workflows

### Example 1: turn a GitHub repo into a week of creator posts

```text
Use self-media-creator-os.
Source: https://github.com/{owner}/{repo}
Goal: explain what I learned from installing or rejecting this repo.
Platforms: X, LinkedIn, Xiaohongshu, WeChat.
Output: platform drafts, visual asset plan, publish checklist.
```

### Example 2: find out what AI search actually cites for your category

```text
Use geo-citation-scout.
Product: https://example.com
Goal: find out what Perplexity, ChatGPT, and Google AI Overview cite for the
15-25 real questions our buyers ask before they talk to sales.
Output: per-query citation audit, prioritized content gaps, and an
execution package (website briefs, social calendar, backlink plan).
```

### Example 3: build a verified ICP list from a trade show floorplan

```text
Use b2b-saas-marketing-os.
Input: exhibitor CSV + booth map screenshot.
Target ICP: B2B suppliers that sell through trade shows.
Output: A/B/C/reject company list with verification status and next action.
```

### Example 4: create a B2B ad concept from one product insight

```text
Use b2b-motion-ad-creative.
Audience: B2B founders.
Pain: manual lead qualification from event lists.
Platform: TikTok and LinkedIn video.
Output: 15-second ad brief, hook, scenes, CTA, mobile legibility notes.
```

### Example 5: turn a story idea into a short-drama production plan

```text
Use story-drama-creator-os.
Idea: an AI assistant starts managing a creator's life, then develops taste.
Format: 12 short episodes.
Output: logline, character grid, episode arc, scene cards, visual checklist.
```

## Install

You can copy one skill folder into your agent's skills directory.

```bash
mkdir -p ~/.codex/skills
cp -R skills/workflow-install-gate ~/.codex/skills/
```

For Claude Code:

```bash
mkdir -p ~/.claude/skills
cp -R skills/self-media-creator-os ~/.claude/skills/
```

If your agent supports installing from a GitHub repo, point it to this repository and choose the skill folder you need.

## How To Choose

```text
Need a full role workflow? Use a collection skill:
- b2b-saas-marketing-os
- self-media-creator-os
- story-drama-creator-os

Need one narrow job? Use an atomic skill:
- workflow-install-gate
- exhibitor-icp-list-builder
- geo-citation-scout
- answer-engine-content
- marketing-reporting-pack
- b2b-motion-ad-creative
- reddit-organic-warmup
```

## Privacy Rules

- Do not add API keys, tokens, cookies, or credentials.
- Do not add private account handles, team member names, customer names, or prospect lists.
- Do not add internal CRM schemas or campaign IDs.
- Replace company-specific examples with placeholders.
- Keep workflows reusable, not autobiographical.

## License

MIT.
