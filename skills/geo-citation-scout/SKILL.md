---
name: geo-citation-scout
description: >
  Reverse-engineers GEO (Generative Engine Optimization) by querying AI answer
  engines (Perplexity, ChatGPT, Google AI Overview) with a product's high-intent
  buyer questions and analyzing what they currently cite. Takes a product URL,
  extracts positioning/ICP/competitors, generates a prioritized query list,
  checks each engine's citations (domain, content type, structure, freshness),
  flags answer gaps, and routes findings into a concrete content/community
  strategy. Can also turn findings into an executable package: website/FAQ
  briefs, a social content calendar with drafted posts per platform, and a
  backlink/directory plan grounded in the citation data. Use when the user
  wants to reverse-engineer AI search citations, audit GEO visibility, find
  content gaps, or turn a GEO audit into a website/social/backlink execution
  plan. Works for any product, not tied to one brand.
metadata:
  output: geo-citation-audit
---

# GEO Citation Scout

不猜 AI 引擎喜欢什么内容,直接查它现在实际引用什么,按结果分流出具体动作。

## 核心逻辑

给定一个产品,先搞清楚买家会问什么高意图问题,再看 Perplexity / ChatGPT / Google AI Overview 现在对这些问题给谁面子(引用谁),然后按"谁赢了、赢在哪、有没有空位"分流成可执行的 GEO 策略,而不是笼统建议"多写内容"。

## 工作流

### 第 1 步:分析产品,生成 query 清单

从用户给的产品链接(用 WebFetch 抓取)提取:核心卖点/定位、ICP、已知竞品(看有没有 "vs" / "alternatives" 页)、定价档位。链接内容不够时,直接问用户要这几项。

用这些生成 15-25 条买家高意图 query,覆盖多种类型(信息型、对比型、竞品替代型、评估型),排除纯品牌词查询(买家不会先搜品牌名)。

**查询生成的判定标准、类型清单、优先级打分,读 [references/query-generation.md](references/query-generation.md)。**

### 第 2 步:逐条查询三个引擎

每条 query 都要在三个引擎里都查一遍——不同引擎的引用偏好经常不一样,只测一个会得出片面结论。三个引擎能力差异很大:Perplexity 有官方 API 能拿到结构化 citation,ChatGPT 和 Google AI Overview 大概率需要浏览器交互,且各有明确局限。

**动手前先读 [references/engine-querying.md](references/engine-querying.md)**,里面写清楚了每个引擎具体怎么查、什么时候用脚本、什么时候用浏览器工具、查不到的情况怎么如实标注(不要编数据)。

每条记录:命中的 URL、域名、内容类型(Reddit / G2 / 竞品官网 / 对比页 / 博客 / 论坛等)。

### 第 3 步:分析引用内容的结构和新鲜度

对命中的每个 URL 用 WebFetch 抓取,判断:
- 内容结构(对比表格型 / 问答型 / 叙事型 / 列表型)
- 新鲜度(能看出发布/更新时间的,标注是否超过 18 个月未更新)

分类标准和边界情况处理见 [references/content-classification.md](references/content-classification.md)。

### 第 4 步:判断答案缺口

每条 query 归入以下几类之一:
- **来源强**:引用具体、新、直接命中意图 → 记录赢家是谁,别硬打这条
- **来源弱**:引用存在但泛、过时、或没精准命中 → 高优先级抢占
- **完全无引用**:引擎给不出直接答案 → 最高优先级抢占
- **来源是 UGC**(Reddit/论坛/评测站,不是任何单一品牌官网) → 走社区路径,不是硬做落地页

### 第 5 步:路由成具体策略,产出报告

每条 query 的判定结果对应一条具体动作,不是笼统的"该做内容"。分流规则和报告模板见 [references/strategy-routing.md](references/strategy-routing.md)。

### 第 6 步(用户要落地执行方案时才做):生成官网/社媒/外链执行方案

第 1-5 步只产出"发现"。如果用户明确要一份能直接执行的方案(不只是"哪里有缺口"),再往下做这一步,产出三类交付物:官网/FAQ 内容清单、社媒选题日历(含起草内容)、外链获取计划。

**这一步之前必须先问用户要真实差异化信息**(最近的真实客户反馈、产品具体差异化机制),没有这层输入,产出会退化成通用建议,等于前 5 步白做。方法和交付物格式见 [references/execution-package.md](references/execution-package.md)。

## 边界

- 全程只读查询和内容分析,不涉及发帖、账号操作、自动化批量爬取
- 查询频率保持合理,不对单一引擎做高频请求(参考 engine-querying.md 里的节流建议)
- 查不到的数据如实标注"未获取",不编造 citation 或伪造数据支撑结论
