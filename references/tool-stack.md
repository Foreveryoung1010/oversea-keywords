# 工具栈（免费优先）

调研日期：2026-11-17。

## 核心原则

所有关键词工具只喝三口井：

1. **Google 联想词**（autocomplete / PAA / 相关搜索）→ 真实的"人们打什么"
2. **广告商数据**（量级 / CPC / 竞争）→ Google 卖广告的价格表
3. **你自己的 GSC** → 唯一不带估算的真实数据

挑工具先看它喝哪口井。AI 聊天工具三口井都不喝——**可以用来头脑风暴和分组，绝不能让它报搜索量（会编造）**。

## 免费三步组合（覆盖付费套件约 90%）

| 步 | 对应五步流程 | 工具 | 拿到什么 |
|---|---|---|---|
| 1 找词 | 第 1 步 采集 | **Google 联想词直接采集**（搜索框输入种子读下拉，实测可靠；keywordtool.net 已改版，旧搜索 URL 实测 404，不再依赖）+ **AnswerThePublic**（每天 3 次，问题词轮盘）+ **AlsoAsked**（PAA 分支树，看子话题归属） | 大名单 |
| 2 标数 | 第 2 步 指标过滤 | **Google Keyword Planner**（免费，**需 Google Ads 账号登录**，不用投广告；无投放时量级显示 1K–10K 区间，够分大中小词；**种子可用竞对域名**挖不含种子词的相关词）备选：**Keywords Everywhere 的 Google Keyword Tool**（每天 500 次免账号，带量级+CPC+竞争） | 量级、CPC |
| 3 定夺 | 第 3 步意图 + 第 5 步排序 | **Ahrefs 免费 SERP Checker**（查 TP：top 3 页预估流量 vs 单词量，TP ≪ 量 = 零点击词）+ **Ahrefs Keyword Difficulty Checker**（免费，KD 分 + 前 10 外链拆解，一次一词，只查终选词）+ **Google Search Console**（真实点击/排名；重点挖排名 11–20 且开 "Main positions only"，按点击量差异找下降词，对比用同比周期）+ 真浏览器读 SERP（3C 意图判据） | 做不做、先做谁 |

**Ahrefs 免费工具实测口径（2026-12）**：Keyword Generator 只返回 20 条、量级为档位（>1000/>100）、KD 为 Easy/Medium 标签；且**在浏览器自动化环境（如 ego-browser）下结果区不渲染（反自动化），必须人工浏览器操作**。人工操作不现实时：量级用 Keyword Planner 档位、竞争密度改用 KGR（intitle 结果数，见 metrics-and-intent.md）。

## 浏览器风控节奏（实测教训）

连续多次 Google 搜索（约 10 次以内）即触发 /sorry/ 人机验证，流程中断。规矩：

1. 每次 SERP 读取之间等待 **8–10 秒**；单次任务的 SERP 搜索控制在 **5 组以内**，多余的词留给下个任务
2. 触发 /sorry/ 后**立即停止自动重试**（重试加重风控）——把浏览器 handoff 给用户解验证，用户交还控制权后继续
3. 需要登录的工具（Keyword Planner/Ahrefs）同样走 handoff：报清"要做什么、为什么"，等用户操作完接管浏览器继续

辅助：**Google Trends**（季节性与趋势方向，看 rising queries）、**Keyword Surfer**（Chrome 插件，SERP 内直接显示量级）。

**AI 检查项用 Ahrefs 免费工具，不花钱。** 推荐流程：2 小时跑完 10 个种子词 → 前 200 名补量级 → 30 个终选词查 KD → GSC 交叉验证半排名词。

## 廉价付费（免费额度不够时，按此顺序升级）

| 工具 | 免费额度 | 付费起价 | 何时升级 |
|---|---|---|---|
| Ubersuggest | 永久 3 次/天 + 25 追踪词 | ~$29/月，有终身买断（2020 至今未取消） | **第一顺位**：预算最低的入门付费 |
| KWFinder (Mangools) | 5 次/天，每个词给的数据最全（意图+内容类型+SERP 弱点列） | $61/月 | 要"每词数据全"时 |
| Semrush | 10 报告/天 + 10 追踪词 | $139.95/月 | 吃 SEO 饭的阶段再上 |
| Ahrefs Free（原 AWT） | 免费永久、已验证站不限量，单次抓取 5,000 页硬限 | 标准 $129/月 | 外链/竞对分析刚需时 |

## 开源自建（数据自己拿着、公式可查）

真实搜索量数据在付费 API 后面，开源项目不能合法转售——**开源工具只做生成与聚类，数字要自带 DataForSEO 等 key**。

| 工具 | Star | 许可 | 用途 |
|---|---|---|---|
| **OpenSEO** | 24.1k | MIT | 最接近 Ahrefs 平替：关键词/外链/排名/审计/AI 可见度；带 MCP server（Claude Code 可直接驱动）；Docker Compose 或 Cloudflare Worker 自建。**本技能第 1 步的批量采词走它最省事**（playbook「可选工具层」同款） |
| SerpBear | 2.1k | MIT | 排名追踪为主，接 GSC + Google Ads 测试账号，Fly.io 免费跑 |
| RespectASO | 524 | AGPL | 仅 iOS App Store 词，全本地零遥测 |
| SEO Panel | 155 | GPL | PHP 多站管理面板 |

**规矩不变**：OpenSEO 返回的数字同样要落归档编号，不许把工具返回直接当结论。

## 与五步流程的对应速查

- 第 1 步采集 → Keyword Tool + AnswerThePublic + GSC + 竞对 sitemap + 论坛真人语料（四路径）
- 第 2 步指标 → Keyword Planner 标量级/CPC；TP 查 top 1 页（Site Explorer 免费版可查）；商业潜力 0–3 自己打
- 第 3 步意图 → 真浏览器读前 10 的 3C，Keyword Surfer 顺带看量
- 第 4 步聚类 → SERP 对比（浏览器）或 OpenSEO MCP 批量；边界词比 DR/外链差
- 第 5 步排序 → Ahrefs KD 检查器 + 入场费公式（forecast-model.md）
