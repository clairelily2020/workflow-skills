# Workflow Skills：给 AI Agent 用的可复用工作流

![Workflow Skills hero](images/workflow-skills-hero-libtv.png)

这不是提示词合集，也不是“让 AI 帮你想想”的泛泛模板。

这个仓库收集的是一组可直接放进 Codex、Claude Code、Cursor、OpenCode 等 Agent 环境里的 `SKILL.md` 工作流。每个 skill 都写清楚：

- 什么时候触发
- 需要什么输入
- Agent 应该怎么做
- 输出什么结果
- 交付前必须检查什么

第一版仓库太粗糙，只有几个零散 skill。现在改成了“角色集合 + 单点能力”的结构。

## 你是谁，就从哪里开始

| 角色 | 从这里开始 | 能解决什么 |
|---|---|---|
| B2B SaaS marketer / founder | [`b2b-saas-marketing-os`](skills/b2b-saas-marketing-os/SKILL.md) | ICP 名单、GEO 内容、周报月报、广告 brief、工具评估 |
| 自媒体作者 | [`self-media-creator-os`](skills/self-media-creator-os/SKILL.md) | 把 GitHub、AI 工具实践、学习记录转成多平台内容 |
| 漫剧 / 短剧创作者 | [`story-drama-creator-os`](skills/story-drama-creator-os/SKILL.md) | 从创意到角色、分集、场景卡、制作清单 |
| Agent workflow builder | [`workflow-install-gate`](skills/workflow-install-gate/SKILL.md) | 判断一个 skill/plugin/MCP 到底该不该装 |

## 三套角色型 OS

### 1. B2B SaaS Marketing OS

适合 founder、增长、市场、SDR 很少的小团队。

它把这些工作串起来：

- 展会展商表、场馆图、Logo 墙、OCR 转 ICP 公司名单
- GEO 引用审计:实测 AI 引擎现在到底在引用谁,不是靠猜
- GEO / AI 搜索内容 brief
- 周报、月报、founder update
- TikTok / LinkedIn / Reddit 等 B2B 短视频广告 brief
- 外部 skill、plugin、MCP 的安装评估

集合说明：[`collections/b2b-saas-marketing-os.md`](collections/b2b-saas-marketing-os.md)

### 2. Self-Media Creator OS

适合想稳定输出的 AI 创作者、独立开发者、产品人。

它把素材变成内容：

- 你自己的 GitHub 仓库
- 你安装或拒绝的 repo
- 新 AI 模型、新功能、新 API
- Codex / Claude / Cursor 的实践
- 配置失败和修复记录
- 学习笔记和截图

输出到：

- X
- LinkedIn
- 小红书
- 微信公众号
- 即刻
- Bluesky

集合说明：[`collections/self-media-creator-os.md`](collections/self-media-creator-os.md)

### 3. Story Drama Creator OS

适合短剧、漫剧、漫画、AI 视频创作者。

它不是帮你“写一个故事”就结束，而是把创意拆成可生产的结构：

- logline
- 目标受众
- 角色关系
- 12 集短剧 arc
- 单集 scene cards
- 视觉资产清单
- 平台包装建议

集合说明：[`collections/story-drama-creator-os.md`](collections/story-drama-creator-os.md)

## 单点 Skills

| Skill | 用途 | 输出 |
|---|---|---|
| [`workflow-install-gate`](skills/workflow-install-gate/SKILL.md) | 判断 GitHub skill、plugin、MCP、workflow package 要不要装 | install / update / create / skip 决策 |
| [`exhibitor-icp-list-builder`](skills/exhibitor-icp-list-builder/SKILL.md) | 展商表、Logo、OCR、场馆图转 ICP 公司名单 | 带验证状态的 A/B/C/reject 公司表 |
| [`geo-citation-scout`](skills/geo-citation-scout/SKILL.md) | 用真实买家问题查 Perplexity/ChatGPT/Google AI Overview,看它们现在实际引用谁,再把缺口转成官网/社媒/外链方案 | 逐条 query 引用审计 + 可执行方案 |
| [`answer-engine-content`](skills/answer-engine-content/SKILL.md) | GEO、AI search、LLM citation、FAQ、对比页,已经知道选题、只想要一份快速草稿时用 | 带 source table 的内容 brief |
| [`marketing-reporting-pack`](skills/marketing-reporting-pack/SKILL.md) | 周报、月报、增长复盘、founder update | 有数据来源的精简报告 |
| [`b2b-motion-ad-creative`](skills/b2b-motion-ad-creative/SKILL.md) | TikTok、YouTube Shorts、LinkedIn video、Reddit Ads | 短视频广告分镜 brief |
| [`reddit-organic-warmup`](skills/reddit-organic-warmup/SKILL.md) | Reddit 自然发帖、评论、养号 | post/comment pack |

## 案例 1：把一个 GitHub repo 变成一周自媒体内容

```text
Use self-media-creator-os.
Source: https://github.com/{owner}/{repo}
Goal: explain what I learned from installing or rejecting this repo.
Platforms: X, LinkedIn, Xiaohongshu, WeChat.
Output: platform drafts, visual asset plan, publish checklist.
```

适合这类内容：

- 我装了这个 repo，真正有用的是哪一层。
- 这个 repo 很火，但我不会直接装，原因是它和现有 workflow 重复。
- 我从这个项目里偷到一个好工作流，但没有复制它的代码。

## 案例 2：查清楚 AI 搜索现在到底在引用谁

```text
Use geo-citation-scout.
Product: https://example.com
Goal: find out what Perplexity, ChatGPT, and Google AI Overview cite for the
15-25 real questions our buyers ask before they talk to sales.
Output: per-query citation audit, prioritized content gaps, and an
execution package (website briefs, social calendar, backlink plan).
```

## 案例 3：展会名单转 ICP 公司表

```text
Use b2b-saas-marketing-os.
Input: exhibitor CSV + booth map screenshot.
Target ICP: B2B suppliers that sell through trade shows.
Output: A/B/C/reject company list with verification status and next action.
```

它不会为了凑数保留假链接、打不开的网站、长期不活跃的公司页。

## 案例 4：一个产品痛点转短视频广告 brief

```text
Use b2b-motion-ad-creative.
Audience: B2B founders.
Pain: manual lead qualification from event lists.
Platform: TikTok and LinkedIn video.
Output: 15-second ad brief, hook, scenes, CTA, mobile legibility notes.
```

## 案例 5：短剧创意转制作结构

```text
Use story-drama-creator-os.
Idea: an AI assistant starts managing a creator's life, then develops taste.
Format: 12 short episodes.
Output: logline, character grid, episode arc, scene cards, visual checklist.
```

## 安装

把需要的 skill 文件夹复制到你的 agent skills 目录。

Codex：

```bash
mkdir -p ~/.codex/skills
cp -R skills/self-media-creator-os ~/.codex/skills/
```

Claude Code：

```bash
mkdir -p ~/.claude/skills
cp -R skills/self-media-creator-os ~/.claude/skills/
```

如果你的 agent 支持从 GitHub 安装 skill，可以直接指向这个仓库，并选择需要的 skill folder。

## 怎么选

```text
如果你要的是完整角色工作流：
- b2b-saas-marketing-os
- self-media-creator-os
- story-drama-creator-os

如果你只要一个具体动作：
- workflow-install-gate
- exhibitor-icp-list-builder
- geo-citation-scout
- answer-engine-content
- marketing-reporting-pack
- b2b-motion-ad-creative
- reddit-organic-warmup
```

## 隐私规则

- 不放 API key、token、cookie、密码。
- 不放真实客户、联系人、私域账号、内部 CRM 字段。
- 不把公司内部策略写成公开模板。
- 不把个人经历原样公开，先改成通用 workflow。

## License

MIT.
