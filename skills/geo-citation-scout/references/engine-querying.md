# 引擎查询指南

三个引擎的可靠度和查询方式差别很大。按下面的方法分别处理,查不到的如实标"未获取",不要用另一个引擎的结果去凑数或编造。

## Perplexity — 三条路径,按可靠度实测排序(2026-07-30 更新)

Perplexity 的 Sonar API 是 OpenAI 兼容的 chat completions 接口,响应里直接带 `citations` 字段(引用的 URL 列表),不用解析网页,理论上最干净。但实测下来,**真正跑 15 条 query 全量分析时,最稳的反而是路径 C(人工查询 + markdown 导出),不是路径 A/B**。原因见下方"浏览器工具实测踩坑记录"。按这个顺序尝试:

### 路径 A:官方 API(有 key 时优先)

**用 [scripts/query_perplexity.py](../scripts/query_perplexity.py)**:

```bash
python3 scripts/query_perplexity.py "{Competitor} alternatives for {your ICP}"
```

需要环境变量 `PERPLEXITY_API_KEY`。脚本输出 JSON:`{"query", "answer", "citations": [...]}`。最结构化、最快,但没验证过 API 返回的 citation 是否跟网页版消费者产品完全一致(两者背后模型/检索逻辑可能有差异),严谨起见,首次用 API 跑出的结果,建议抽查 1-2 条跟网页版人工核对是否一致。

### 路径 B:浏览器工具自动化查询(不推荐作为主路径)

用 Claude_Browser 或 claude-in-chrome 打开 `https://www.perplexity.ai`,自动 navigate + `get_page_text` 读取。**2026-07-30 实测这条路径不可靠**:

- 连续自动化 navigate 2-3 次后触发 Cloudflare "验证您是真人" 人机验证,需要人工点一次才能继续
- 人工点过验证后,后续又出现"该网站需要逐次批准,浏览器读取工具不可用"的限制,且没有可见的批准提示能点——这不是临时故障,重试/切换 API 都没能恢复,只能放弃这条路径
- 结论:**浏览器自动化只适合偶尔查 1-2 条做抽查,不要用来跑一整批 query 分析**,批量任务默认走路径 C

### 路径 C:人工查询 + markdown 导出(2026-07-30 验证下来最稳的路径)

当路径 A 没有 API key、路径 B 卡住时,改用这条,**实测跑完整 15 条 query 都是靠这条完成的**:

1. 请用户自己在 `perplexity.ai` 网页版(或 Comet 客户端)里手动逐条粘贴 query 提交
2. 可以把多条 query 当成同一个对话的连续追问("后续提问")来问,不用每条开新搜索——Perplexity 会把整个对话线程导出成一个文件,一次导出能包含好几条 query 的问答和引用,效率更高
3. 用 Perplexity 自带的导出/下载功能把结果存成 `.md` 文件,或者直接复制分享链接
4. 用户把 `.md` 文件路径发过来(或直接贴内容),用 Read 工具读取——**这份 markdown 导出本身就包含完整的 footnote 引用列表**(`[^1_1]` 这种脚注,文末有对应的 URL 列表),比在线读"链接"tab 更完整,连"这句话具体引用了第几个来源"这种细粒度归因关系都带着,不用额外再点 Links tab

**这条路径的额外优势**:因为是用户真人操作,不会触发任何反自动化机制,零封控风险;文件本身是纯文本,读取和解析都比操作浏览器 DOM 更可靠。**唯一代价是需要用户手动操作**,不能完全无人值守,但换来的稳定性远超自动化路径。

## ChatGPT — 无可靠免费结构化接口,视情况降级

普通 ChatGPT 网页版的联网搜索功能,没有面向消费者的公开"拿到 citation 列表"的 API。两条路径:

1. **有 OpenAI API key 且用得起 Responses API 的 web_search 工具**:这是程序化拿到结构化 citation 的正规路径,返回结果里会带来源 URL。适合需要规模化跑的场景。
2. **没有开发者 API 权限时,走浏览器工具**:用 claude-in-chrome(复用用户自己已登录的 Chrome,ChatGPT 搜索通常需要登录账号)打开 `https://chatgpt.com`,开启网页搜索模式提交 query,用 `read_page` 提取回答里的来源卡片/引用链接。**这条路径依赖用户真实登录态,且可能遇到验证码或限流**,查询频率要低,不要短时间内连续跑几十条。

如果两条路径都不可用,在报告里明确标注"ChatGPT 引用数据未获取",不要用 Perplexity 或 Google 的结果替代填空。

## Google AI Overview — 可靠度最低,当成方向性参考

Google AI Overview 没有官方公开 API。可选路径,按可靠度排序:

1. **第三方 SERP API**(SerpApi、DataForSEO 等,需要用户自己的账号/API key):能程序化拿到 AI Overview 的结构化内容,是最可靠的方式,但依赖用户是否已经订阅这类服务——先问用户有没有,没有就不强行推荐购买。
2. **浏览器手动搜索**:直接在 Google 搜索该 query,看是否出现 AI Overview 卡片。**这个方式不稳定**——AI Overview 不是每次都触发,跟账号登录状态、地区、搜索历史都有关系,自动化浏览器访问经常直接不触发。查到就记录,查不到不代表没有 AI Overview,只能标"本次未触发,建议人工复查"。

在最终报告里,Google AI Overview 这一列如果数据薄弱或缺失,要如实说明是引擎本身查询限制导致的,不要暗示"Google 没有覆盖这个话题"这种误导性结论。

## 通用节流原则

- 单次分析任务(15-25 条 query × 3 引擎)分批执行,不要短时间内对同一引擎发几十个请求
- Perplexity API 调用遵循其官方 rate limit(具体额度看账号套餐)
- 浏览器交互类查询(ChatGPT/Google)之间留出间隔,避免被判定为自动化异常流量
- 这条边界应该跟你团队内部其他 Reddit/GEO 相关工作流保持一致:只读查询,不做高频批量抓取
