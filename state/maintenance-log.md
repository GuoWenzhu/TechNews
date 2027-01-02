# 来源清单维护日志

## 2026-10-11（TECH-4 · 首次维护）

- **变更类型**：使用规则修正（首次同步 2026-10-11 生效的运行授权）+ 版本行新增；来源表未改动。
- **修正内容**：
  - 旧规则2「去重对照固定Issue已发布评论」→ 改为对照 `state/processed-urls.json` 持久台账；
  - 旧规则4「自动化永不修改本文件/日报含来源健康段」→ 改为每日运行自动维护（GuoHui 已确认授权），健康与维护信息保存在 `state/`，简报为纯新闻内容；
  - 补充降级/恢复阈值、备份流程与新来源纳入门槛。
- **旧版本信息**：原文件无内部版本日期，取文件 mtime `2026-09-14 16:05:42 +0800` 为旧版最后更新时间。
- **备份**：`backup/科技情报来源清单-20261011.md`（同日首份备份）；sha256 `9dc7dad9b6bbec4b158c958ea9898555a52ef257e17922fd118447794adaf033`，与原文件字节一致校验通过（cmp 通过）。原文件替换前 hash 复核一致，无并发编辑。
- **替换方式**：同目录临时文件原子替换（edit 工具写入后落盘）。
- **新来源评估**：无符合「T2 中 ≥3 条独立热点引用」门槛的候选（Oxide Computer、TypeSafe AI、Microsoft Command Line 本期各出现 1 次，继续观察，暂不纳入）。
- **降级/待观察/恢复**：无（首次运行，无连续失败计数基础；blocked 源见 source-health.json，失败计数 1/3）。
- **替代入口发现**（记录待下次运行采用）：
  - Anthropic News/Research：无官方 RSS（rss.xml/feed.xml 404），可用入口 `sitemap.xml`（含 lastmod）+ HTML；
  - Shopify Engineering：无 RSS（404），HTML 可用；
  - a16z：`a16z.com/feed/` 404，HTML 可用；
  - Sequoia：`/rss/` 与 `/articles/` 均 404，需人工确认新地址（暂计 blocked 1/3）。
- **付费墙**：The Information 维持付费墙状态，仅作标题级热度参考。

### 本期采集证据摘要

- 采集窗口：2026-10-09T04:34Z → 2026-10-11T04:34Z（48h）；采集执行 2026-10-11T04:34–04:50Z。
- 31 个在册来源全部尝试：23 个可达（RSS/Atom/API/HTML/sitemap），7 个 blocked（meta_ai、xai、perplexity、uber、doordash、linear 为 TLS 层拦截或拒绝，sequoia 入口 404，详见 source-health.json），The Information 为付费墙（可达但仅作热度参考）。
- 窗口内候选：T1 共 12 条（Cloudflare 3、Anthropic 3、OpenAI 2、GitHub 1、Vercel 3），T2 供给 60+13 条，T3 供给 50 条（论文）。
- 发布 10 条（13 个 URL 入台账）；评估后明确排除 14 条（窗口外 4、密度不足 7、非新事件 2、未入选 1——见 processed-urls.json）。
- 未采集成功不计为 0 产出：blocked 源不计产出数，仅记失败状态。

## 2026-10-12（TECH-11 · 结构迁移，非采集维护）

- **变更类型**：项目结构统一（GuoHui 授权 Issue TECH-11），不改变来源表内容与维护授权。
- **迁移**：权威来源清单由根部 科技情报来源清单.md 无损迁移至 `config/sources.json` v1；31 个启用来源 + 4 个候选逐一对应（`python3 scripts/validate.py --migrated-from` 交叉核验通过：名称、URL、层级、分组、状态一致）。
- **source_id 映射**：启用来源全部沿用 `state/source-health.json` 既有 id；新增候选 id：jiqizhixin、qbitai、stratechery、benevans。
- **备份**：迁移前原字节备份 `backup/20261012-000118/科技情报来源清单-20261012.md`，sha256 `a0d73c383fd493969dccd952cbaba113a273fd8582bd1c7861848ab38ce25b36`，cmp 校验一致；未覆盖既有历史备份 `backup/科技情报来源清单-20261011.md`。
- **展示版**：根部 科技情报来源清单.md 转为只读展示版（`python3 scripts/validate.py --generate-md` 生成），权威来源与生成命令已在文首注明。
- **执行规则**：使用规则（2026-10-11 修订版，含阈值）原样移入 `rules/collection.md`，仅更新文件引用；未恢复任何已替代的旧规则。
- **简报目录**：本次及后续简报归档于 `reports/digest-YYYY-MM-DD.md`；`state/daily-runs.json` 的 briefing_file 已同步为相对路径（2026-10-11 记录键值与计数不变，同日去重逻辑不受影响）。`old/` 保持既有归档策略不动。
- **数据契约**：新增 `docs/data-contract.md`；校验脚本 `scripts/validate.py`（配置、来源 id 唯一性、字段、启用状态、URL、state 契约、展示一致性）。
- **来源表改动**：无（本条目仅为结构迁移记录，非来源维护）。

## 2026-10-12（TECH-13 · 例行采集维护）

- **变更类型**：仅健康台账更新；`config/sources.json` 本轮无改动，未重写、未生成备份（规则：无改动不重写）。
- **采集执行**：2026-10-12T00:01–00:28 UTC，窗口 2026-10-10T00:01:53Z 起 48 小时；31 个在册启用来源全部尝试。
- **可达性**：25 源 ok（含 linear 恢复），The Information 维持付费墙，6 源 blocked：meta_ai(400)、xai(403)、perplexity(403)、uber(406/404)、doordash(403)、sequoia(404)。
- **连续失败计数滚动**：上述 6 源均为 2/3；替代入口本轮全部验证失败（meta blog/feed 400、xai /news 403、perplexity hub/rss/blog 403、uber eng.uber.com/feed 404、doordash blog/feed 403、sequoia /rss/ 与 /news/ 404）。按阈值，下轮若第 3 次探测仍失败且替代入口仍不可达，将降为待观察；sequoia 已连续两轮 404，建议成员人工确认新地址。
- **恢复记录**：linear 上轮 TLS 层被拒（1/3），本轮 HTML 入口恢复 200（验证恢复第 1 次，RSS blog/rss.xml 为 404 不存在，入口以 HTML 为准）；按规则待连续 2 次验证可达后计数清零。
- **降级/删除**：无（单次不可达或 0 产出不降级；无源达到降级阈值）。
- **新来源评估**：无新增。TECH-4 记录的候选线索（Oxide、TypeSafe、Microsoft Command Line）本轮窗口内未出现，继续观察。
- **入口变更**：无（deepmind 需 gzip 解压抓取为抓取方式备注，非入口变更）。
- **T3 说明**：arXiv 三频道周末空批次、HF Daily Papers 窗口内无新批次（最新 10-08，最高赞 38），未达收录门槛，不凑数。
- **产出**：发布 10 条（14 个 URL 入 published 台账），评估后明确排除 21 条（窗口外 3、重复/已发布事件 2、密度或相关性不足 12、付费墙不可核验 1、活动宣传 2、其他 1），见 state/processed-urls.json。

## 2026-10-13（TECH-17）例行维护：meta_ai 入口迁移；5 源降为待观察

- 触发：TECH-17 采集轮（窗口 2026-10-11T00:00Z～2026-10-13T00:00Z）。
- 阈值动作：xai、perplexity、uber、doordash、sequoia 连续第 3 次真实探测失败（TECH-4/13/17 三轮；403/406/404），替代入口复验全部失败，按 rules/collection.md 降为候选待观察（status=candidate，tier=null），未删除任何来源；恢复需连续 2 次验证可达。sequoia 新地址待人工确认。
- 入口迁移：meta_ai 原入口 ai.meta.com/blog 及 /feed/ 连续 3 轮 400 反爬；官方研究博客 research.meta.ai/blog 验证 200 并在本窗口产出一手内容（Muse Wonder），入口迁移至该地址，原地址保留于 notes。
- 备份：config/sources.json 旧版本（updated_at 2026-10-11，7593 字节，sha256 977a4e3a99b7d493…前16位，完整值见备份校验）→ backup/sources-20261013.json（字节/hash 一致校验通过）；同日无同名历史备份。替换经 config/sources.json.tmp 原子完成，替换前复核原文件 hash 未变化。
- 展示版：python3 scripts/validate.py --generate-md 重新生成根部只读展示版；全量校验通过。
- 其余来源：本轮无入口/状态改动（shopify 官方 atom feed 验证有效但原入口可达，未改配置；linear 连续第 2 次验证可达）。

## 2026-10-14（TECH-20）例行维护：无清单改动

- 触发：TECH-20 采集轮（窗口 2026-10-12T00:01Z～2026-10-14T00:01Z，采集执行 2026-10-14T00:01–00:55 UTC）。
- 可达性：26 个启用来源全部尝试，25 源 ok，1 源 blocked：airbnb（medium.com/feed 本机 TLS 握手被中断，curl×3 + python urllib 均失败，非 HTTP 状态码）；The Information 维持付费墙。
- 连续失败计数：airbnb 1/3，单次不可达不降级，下轮复测。其余启用源无失败。
- 恢复记录：linear 连续第 3 次验证可达（2026-10-13 起恢复计数已完成，保持 ok）。
- 降级/删除/入口变更：无。config/sources.json 本轮无改动，未重写、未生成备份（规则：无改动不重写）。
- 采集与筛选证据：发布 10 条事件（22 个 URL 入 published 台账），评估后明确排除 21 条（窗口外 1——Anthropic 酶系统文原发 2026-09-23、sitemap lastmod 2026-10-13 误导；位次不足 13；密度不足 5；非新事件/非新闻 2；另有 3 条与既有排除台账重复自动跳过），见 state/processed-urls.json。
- T3 说明：arXiv 三频道 RSS 空批次（lastBuildDate 2026-10-13T04:00Z）、HF Daily Papers 窗口内无新批次（最新 10-08/09）；本期 T3 入选 1 条为 HN 高热论文（arXiv 2610.13928，提交 10-09，HN 271 分讨论 10-13），按"高热度/广泛讨论"门槛收录。
- 候选来源线索：无新增（未发现 T2 中 ≥3 条独立热点引用同一新来源）。

## 2026-10-15（TECH-23）

- 采集窗口：2026-10-13T00:03Z 至 2026-10-15T00:03Z（48h）。26 个启用源全部执行采集：22 源 ok，theinformation 403（付费墙持续，维持 paywall），netflix feed 200 但时间戳异常（见下）。
- Netflix feed 时间戳异常：10 篇文章 pubDate 集中于 2026-10-14T19:48–20:02Z，逐篇外部核验均为旧文（Integrating FM 原发 2025-11-17、DataJunction 2026-02-24、Conductor 2026-08-17、LLM-as-a-Judge 2026-09-09 等），全部按窗口外排除。后续 Netflix 窗口判定须逐篇核验原发时间，不得依赖 Medium feed pubDate（已记入 source-health notes）。
- airbnb：上轮本机 SSL 层不可达计失败 1 次；本轮 medium feed 200 + airbnb.tech 200 恢复可达（CASTLE 原发 2026-10-13 入选），失败连击中断，保持 enabled（状态 ok）。linear RSS 三入口均 200 但 0 条，HTML 入口正常，最新 changelog 2026-10-08 窗口外。
- 技术备注：deepmind RSS 与页面为 gzip 编码，抓取需解压；fetch 工具受本机 fake-IP 代理限制，HTML 源改用脚本直抓。
- 降级/删除/入口变更：无。config/sources.json 本轮无改动，未重写、未生成备份（规则：无改动不重写）。
- 候选来源线索：无新增（未发现 T2 中 ≥3 条独立热点引用同一新来源）。
- 台账与发布：10 事件 15 URL 入 published（含同事件前报 yandex-dc-drone/yandex-bot-traffic-collapse 的关联标注；d1-control-plane 为 TECH-20 评排后本轮复评首次发布，历史评排记录保留于条目 note），评估后明确排除 29 条（窗口外 11——Netflix 旧文重刷 10 与 linear changelog 1；位次不足 16；T3 位次不足 2；另有 6 条与既有排除台账重复自动跳过），见 state/processed-urls.json。
- 发布：reports/digest-2026-10-15.md，10 条事件；提交分支 main。

## 2026-10-16（TECH-26）

- 采集窗口：2026-10-14T00:02Z 至 2026-10-16T00:02Z（48h）。26 个启用源全部执行采集：25 源 ok，theinformation 403（付费墙持续，维持 paywall）。
- Netflix feed 时间戳重刷再现：10 篇 pubDate 集中于 2026-10-14T19:47–20:02Z；抽样核验 Ads Event Pipeline Part II 原发 2026-08-17（Medium 页面），全部按旧文重刷排除。本机直抓 netflixtechblog 被 Cloudflare 拦截（"Attention Required"），未能逐篇独立复核原发时间；上轮确立的"逐篇核验"要求维持，待可核验环境复核。
- Anthropic sitemap lastmod 误导再现：three-branches-of-government 页面 datePublished 2025-08-12，按窗口外排除（与上轮酶系统文同型）。
- 各源窗口概况：airbnb/shopify/anthropic_research 窗口内 0 新文（feed 正常）；a16z HTML 未提取到窗口内链接（连续两轮）；cursor 最新仍为 2026-09-23；sierra 最新 2026-10-06；linear 最新 changelog 2026-10-08；meta_ai 窗口内新增仅 muse-spark-open（其余逐条核验为 10-02 及更早）；scale 窗口内 2 条均密度不足。
- 降级/删除/入口变更：无。config/sources.json 本轮无改动，未重写、未生成备份（规则：无改动不重写）。
- 候选来源线索：无新增（未发现 T2 中 ≥3 条独立热点引用同一新来源）。
- 台账与发布：10 事件 20 URL 入 published；评估后明确排除 88 条（窗口外 15、位次不足约 40、密度/领域不符及评论约 20、活动促销 3、Netflix 旧文重刷 6），见 state/processed-urls.json。
- T3 说明：HF Daily Papers 10-14/15 两批次各 50 条，最高 ATAS 2610.20571（323 赞）入选；Player-1（255）等 7 条位次不足排除，其余 <120 赞未逐一入账。arXiv 三频道仅作筛选输入。
- 发布：reports/digest-2026-10-16.md，10 条事件；提交分支 main。

## 2026-10-17（TECH-38）维护记录

- 采集窗口：2026-10-15T00:02Z ~ 2026-10-17T00:02Z（48h）；26 个启用源全部按既定入口探测，无采集失败（theinformation 维持 paywall 状态，非本轮新增异常）。
- **config/sources.json 无改动**：无来源降级/恢复/入口变更；按规则未重写清单、未生成备份、未重新生成展示版。
- 健康要点（计入连续计数，见 state/source-health.json）：
  - netflix：feed 时间戳重刷再现（第2轮发现）。ontology-driven-observability pubDate 10-16，外部核验（Medium 官方列表页）原发 2026-09-25、内容为 2026-03 QCon London 演讲，按旧文重刷排除；netflixtechblog.com 直抓 403，维持逐篇核验要求。
  - a16z：连续第 3 轮页面 200 但 0 条窗口内链接（JS 渲染列表）；未达降级阈值（单次/连续少产出不降级，30 个成功采集日无产出才降级），继续观察。
  - vercel：atom feed link 字段缺失（href 形态未解析），URL 经 slug 验证补全；且同日两次抓取返回不同内容集合（一次含2024旧条目），feed 不稳定，下轮可评估改用 blog 专用 RSS。
  - theinformation：403 付费墙持续。
  - xai/perplexity/uber/doordash/sequoia：候选待观察沿用，未探测（不纳入常规采集）。
- 本轮入选 10 条（4 条 T1 一手、2 条 T2 一手报道主体、2 条 T2 转述+6 条 HN secondary、2 条 T3 高热论文），无凑数；排除 57 条并入台账（详见 state/processed-urls.json，issue=TECH-38）。

## 2026-10-18（TECH-43）维护记录

- 采集窗口：2026-10-16T00:02Z ~ 2026-10-18T00:05Z（48h）；26 个启用源全部按既定入口探测，无采集失败（theinformation 维持 paywall 状态，非本轮新增异常）。
- **config/sources.json 无改动**：无来源降级/恢复/入口变更；按规则未重写清单、未生成备份、未重新生成展示版。
- 健康要点（计入连续计数，见 state/source-health.json）：
  - arxiv_cscl/cs.LG：RSS 返回周末空批（skipDays Sat/Sun，lastBuildDate 10-17），属正常排程而非故障；cs.AI 内容与上轮周五批次一致，无新增。
  - hf_papers：10-17 批次 API 返回空数组（周末批次未发布）；10-16 批次 50 条为上轮已评估条目复核。另记录：昨日按 T3 位次排除的 FLUX 3 Image Klein 热度升至 HN 206分（昨 91分），事件已明确排除入账，不重开。
  - vercel：atom feed 本轮 link 字段解析正常（上轮缺失问题未复现）；feed 不稳定观察项延续。
  - a16z：连续第 4 轮页面 200 但 0 条窗口内链接（JS 渲染列表），未达降级阈值，继续观察。
  - theinformation：403 付费墙持续。xai/perplexity/uber/doordash/sequoia：候选待观察沿用，未探测。
- 周末因素：新闻产出偏少。本轮入选 6 条（DeepSeek 模型发布、OpenCode 凭据泄露、OpenAI 智能体事件披露、Meta 条款调整、MapQuest/Flock、Amazon 工会监控 AI），无凑数；Tesla Roadster（HN 1600分）延续 TECH-38"领域不符：汽车产品营销"口径排除。
- 台账与发布：6 事件 17 URL 入 published，评估后明确排除 99 条（窗口外 8、旧文/旧仓库回热 8、领域不符 41、位次不足 30、Show HN/非新闻 12，详见 state/processed-urls.json，issue=TECH-43）。
- 发布：reports/digest-2026-10-18.md，6 条事件；提交分支 main。

## 2026-10-19（TECH-46）维护记录

- config/sources.json：无改动（未备份、未重写展示版——规则：无改动不重写）。
- 采集健康：22 个常规源中 19 个本轮实际探测（RSS/Atom/API/sitemap 为主），全部可达；theinformation 403（付费墙持续）；meta_ai/sierra/scale/linear/cursor/a16z 本轮未复检，沿用上轮结论（无窗口内新文迹象）。
- arXiv 周末空批（lastBuildDate 2026-10-18T04:00Z）、HF Daily Papers 10-17/10-18 空批次：均属发布节奏而非故障，不降级。
- deepmind feed 首轮 gzip 解码失败，属抓取端编码处理问题，补 Accept-Encoding 后 200，不计为源失败。
- 候选待观察（xai/perplexity/uber/doordash/sequoia）：未探测，记录沿用。
- 新来源评估：无满足"已启用 T2 中 ≥3 条独立热点引用"条件的新来源。

## 2026-10-20（TECH-49）维护记录

- config/sources.json：无改动（未备份、未重写展示版——规则：无改动不重写）。
- 采集健康：26 个启用源全部按既定入口探测。25 源 ok（RSS/Atom/API/sitemap/HTML），theinformation 首页本轮 200 但内容付费墙（仅标题可见），维持 paywall；未采集成功为 0 源。
- mistral 入口 301 → 跟随重定向 200（ mistral.ai/rss.xml），不计为源失败。
- arXiv：周一 10-19T04:00Z 批次正常到达；cs.AI RSS 批次 0 条目（批次为空，非抓取失败），cs.CL/cs.LG 共 617 条作为筛选输入。
- HF Daily Papers：10-18 批次空数组（延续周末节奏）；10-19 批次 50 条，HexaShell（284 赞当日最高）按 T3 高热度口径入选。
- 旧文回热提示：Timestral（TECH-26 已发布）、CERN×Mistral（原发 10-15）、NVIDIA Nemotron 3.5（官方 10-15）、employment-at-anthropic / ai-expectations-gap（TECH-38 已并入研究日条目）、HybridAgents（同 HN id 50145337 回热至 502 分）均按"已发布/窗口外原发不重开"口径排除。
- a16z：连续第 6 轮页面 200 但 0 条窗口内链接（JS 渲染），未达降级阈值（30 个成功采集日无产出），继续观察。
- vercel：atom feed link 解析正常（上轮问题未复现）。
- 候选待观察（xai/perplexity/uber/doordash/sequoia）：未探测，记录沿用。
- 新来源评估：无满足"已启用 T2 中 ≥3 条独立热点引用"条件的新来源。
- 台账与发布：10 事件 24 URL 入 published（含 secondary 链接核验），评估后明确排除 57 条（窗口外原发 3、已发布事件跟进 5、位次不足 24、领域不符 14、项目展示/Show HN 6、观点随笔/教程 4、旧文回热 5 等，详见 state/processed-urls.json，issue=TECH-49）。
- 发布：reports/digest-2026-10-20.md，10 条事件；提交分支 main。

## 2026-10-21（TECH-52）例行维护

- 采集窗口：2026-10-19T00:00Z – 2026-10-21T00:05Z（48h）。26 个启用来源全量采集，全部成功返回（其中 theinformation 为首页 200/正文付费墙，维持 paywall；linear 为 SPA 渲染无可解析条目，与上轮一致）。
- 产出：Top10 全部 10 条发布（见 reports/digest-2026-10-21.md）；健康与逐条排除证据见 state/source-health.json 与 state/processed-urls.json。
- 特别核验：anthropic sitemap lastmod 出现站点级批量刷新（含 2024 年旧研究页），不作为发布时间依据；/news/claude-code-on-the-web 经页面核验为旧页 HN 重提，排除。openai feed 中 introducing-chatgpt-atlas pubDate 为周年刷新产物（产品已弃用），排除。hn 中 GlassWorm（koi.ai）自述原事件为 2025-12，排除。
- config/sources.json：无改动（无来源触发连续 3 次探测失败或连续 30 日无产出条件；无新增入口；未发现满足纳入标准的新来源），故不创建备份、不重新生成展示版。
- 候选待观察（xai/perplexity/uber/doordash/sequoia）沿用，不纳入常规采集。

## 2026-10-22（TECH-55）例行维护

- 采集窗口：2026-10-20T00:00Z – 2026-10-22T00:55Z（48h）。26 个启用来源全部按既定入口探测，全部成功返回（theinformation 首页 200/正文付费墙，维持 paywall；linear 重定向 /now SPA 与 sierra/scale/shopify 无可解析带日期条目，与上轮一致）。
- 产出：Top10 全部 10 条发布（见 reports/digest-2026-10-22.md）；10 事件 30 URL 入 published，评估后明确排除 59 条并入台账（详见 state/processed-urls.json，issue=TECH-55）。
- 特别核验：Mistral Large 4 官方原发 2026-10-06，HN 315 分为旧文回热，按窗口外原发排除；eMudhra（含 Scott Helme 822 分）与 Meta Muse 下载破千万均为 TECH-52 已发布事件回热/跟进，不重开；anthropic sitemap lastmod 延续站点级批量刷新现象，新增页以页面 datePublished 核验（attack-surface-reduction 与 scorpion-toxin-binder 均 10-20 发布）。OpenAI「Patch the Planet」与 PHP 双 RCE（Wiz/php.net/PHP Foundation）合并为同一事件条目。
- T3 口径：10-22 批次未发布（API 400，正常节奏）；10-20 批次最高 Matrix-Game 4.0（178 赞）与 PAR（147）按位次不足排除；Focused Omni-Modal GUI Agents（224 赞）为 10-19 批次窗口外原发；本轮 T1/T2 供给充足，T3 不凑数。
- config/sources.json：无改动（无来源触发连续 3 次探测失败或连续 30 日无产出条件；无新增入口；未发现满足纳入标准的新来源），故不创建备份、不重新生成展示版。
- 健康要点：a16z 连续第 7 轮页面 200 但 0 条窗口内链接（JS 渲染），未达降级阈值，继续观察；vercel atom 本轮解析正常；mistral 301→/news/rss 沿用（不计失败）；arXiv 周一批次正常到达（cs.AI 473/cs.CL 239/cs.LG 408 条，作筛选输入）；deepmind/netflix/airbnb/stripe feed 200 无窗口内条目。
- 候选待观察（xai/perplexity/uber/doordash/sequoia）：未探测，记录沿用。
- 新来源评估：无满足"已启用 T2 中 ≥3 条独立热点引用"条件的新来源。
- 发布：reports/digest-2026-10-22.md，10 条事件；提交分支 main。

## 2026-10-23（TECH-58）来源维护

- **shopify 入口迁移**：`https://shopify.engineering` → `https://shopify.engineering/blog.atom`。原因：原 HTML 入口为 JS 渲染页不可解析（TECH-4 起多轮如此），`/rss`、`/feed` 本轮实测 404；本轮验证官方 Atom feed（HTTP 200，436 条目，feed 内 self 声明 `blog.atom`）可用并产出 2 条窗口内条目。原地址按规则保留于 notes。
- **备份**：`backup/sources-20261023.json`（sha256 `6380c5f6c3a93ece84e58307490bfd2e9eab4b24b6aead85921ae3339f597a7d`，与修改前原文件字节一致，已核验）；清单 `updated_at` → 2026-10-23；展示版已由 `validate.py --generate-md` 重新生成。
- **其余 25 个启用来源**：无清单改动（入口与状态均不变）；meta_ai RSS 探测 /feed 404 为单次失败（页面 200 正常），linear rss 0 条目、hf_papers 10-22 批次 API 抓取失败均为单次异常，均记录于 state/source-health.json，未达任何降级阈值，不降级不删除。
- 候选待观察来源（xai/perplexity/uber/doordash/sequoia 等）本轮未探测，状态不变。

## 2026-10-24（TECH-61）例行维护

- 采集窗口：2026-10-22T01:16Z – 2026-10-24T01:16Z（48h）。26 个启用来源全部按既定入口探测并成功返回（theinformation 首页 403 反爬/正文付费墙维持，linear feed 解析 0 条目为 SPA 既有状况，均不计为新故障）。
- 抓取端异常（非源故障）：deepmind feed 返回 gzip 压缩体（Accept-Encoding: identity 被忽略），本地解压后解析正常；arxiv_csai 首轮 SSL EOF 瞬时失败，重试 200；meta_ai /rss 与 /blog/rss.xml 404（与上轮一致的单次失败，页面 200 正常）。
- 产出：Top10 全部 10 条发布（见 reports/digest-2026-10-24.md）；15 URL 入 published（含 Part I 背景链接 secondary），71 条评估后明确排除入台账（详见 state/processed-urls.json，issue=TECH-61）。
- 特别核验：MIT「Agent 玩耍」研究（TechCrunch 10-22 报道、HN 热议）经 arXiv API 核验原发 2026-10-05，按"窗口外原发不重开"口径排除（同 Mistral Large 4 先例）；Calif iPhone（HN 740 分）原发 2026-10-16、Crystal 1.22 原发 10-12，均按窗口外原发排除；CVE-2026-111943/eMudhra 系列与 PHP embargo/AWS PHP2Shell 情报均为 TECH-52 已发布事件跟进，不重开；anthropic sitemap lastmod 延续站点级批量刷新（81k-economics 页面核验原发 2026-04-22）；openai decisions-api 上轮已发布。
- T3 口径：HF 10-23/10-22 批次共 100 条（10-24 周六批次未发布，正常节奏），最高 StreamEval 431 赞，本轮 T1/T2 供给充足，T3 不凑数。
- 健康要点：a16z 连续第 8 轮页面 200 但 0 条窗口内链接（JS 渲染），未达降级阈值，继续观察；vercel atom 解析正常（10 条窗口内）；mistral 301→/rss.xml 沿用不计失败。
- config/sources.json：无改动（无来源触发连续 3 次探测失败或连续 30 日无产出条件；无新增入口；未发现满足纳入标准的新来源），故不创建备份、不重新生成展示版。
- 候选待观察（xai/perplexity/uber/doordash/sequoia）：未探测，状态不变。
- 新来源评估：无满足"已启用 T2 中 ≥3 条独立热点引用"条件的新来源。
- 发布：reports/digest-2026-10-24.md，10 条事件；提交分支 main。

## 2026-10-25（TECH-65）例行维护

- 采集窗口：2026-10-23T00:05Z – 2026-10-25T00:05Z（48h）。26 个启用来源全部按既定入口探测（theinformation 首页 403 反爬/付费墙维持 paywall，不计新故障）。
- 周末节奏（非故障）：arxiv_csai / arxiv_cslg 返回空频道（rss 200，skipDays Sat/Sun，892 字节仅频道头）；hf_papers 10-24（周六）批次 0 条（10-23 批次 49 条已于 TECH-61 评估入账，不重开）。
- 入口异常：linear feed.xml 本轮返回 SPA HTML（200，不可解析）；此前 TECH-55/61 为可解析但 0 条目。站点主服务正常，单源入口问题记录观察，未达降级阈值。
- 健康要点：a16z 连续第 9 轮页面 200 但 0 条窗口内链接（JS 渲染），未达降级阈值，继续观察；anthropic sitemap lastmod 站点级批量刷新现象延续（大量 2026-10-23T20:56Z 同戳），新增/变更页一律以页面 datePublished 核验；meta_ai 列表页所列 Muse Spark 系列经页面核验均为旧文（1.1=07-09、1.2=08-05）；cursor self-driving-codebases 核验为 2026-02-05 旧页；github feed 最新条目 10-22（窗口前）。
- 产出：Top10 全部 10 条发布（见 reports/digest-2026-10-25.md）；18 URL 入 published（10 主源 + 8 secondary）、31 条评估后明确排除入台账（详见 state/processed-urls.json，issue=TECH-65）。
- 特别核验：anthropic alignment-assessment-ukaisi 页面 datePublished 2026-10-23（与 AISI 独立报告同步发布），为窗口内真实新研究页并入选；Dream-1（页面标注 10-18）、丹麦政府 MS Office（原文 10-20T06:33Z）、Samsung TV root（推文 10-21T21:06Z）、Roku→GitLab（gitlab.com/rokudev 仓库批量创建 10-15）均为窗口外原发、HN 10-24 回热，按「窗口外原发不重开」排除；Apple Security Research Device 页面无发布日期无法核验，排除。Brotli CVE-2026-111497 以 10-23「HTTP2Shell 扩散 + 补丁铺开」为窗口内事件入选（Node 首披 10-21 作时间线背景，此前未入账）。PHP 基金会资金报道（Reuters 10-23）为 TECH-52 已发布漏洞事件之后的独立后续报道，按新事件收录。
- T3 口径：HF 10-24 批次 0 条；T3 入选 1 条（arXiv 2610.29162，提交 10-21、cs.CL 10-24 批次、HN 146 分/143 评，热度达标，提交时间透明标注）。
- config/sources.json：无改动（无来源触发连续 3 次探测失败或连续 30 日无产出条件；无新增入口；未发现满足纳入标准的新来源），故不创建备份、不重新生成展示版。
- 候选待观察（xai/perplexity/uber/doordash/sequoia/jiqizhixin/qbitai 等）：未探测，状态不变。
- 新来源评估：无满足「已启用 T2 中 ≥3 条独立热点引用」条件的新来源。
- 发布：reports/digest-2026-10-25.md，10 条事件；提交分支 main。

## 2026-10-26（TECH-68）例行维护

- 采集窗口：2026-10-24T00:00Z – 2026-10-26T00:00Z（48h）。26 个启用来源全部按既定入口探测（theinformation 首页 403 反爬/付费墙维持 paywall，不计新故障）。
- 周末节奏（非故障）：arxiv 三源返回空频道（rss 200，lastBuildDate 2026-10-25T04:00Z，skipDays Sat/Sun，周日晚公告批尚未进 feed）；hf_papers API 200 共 50 条，publishedAt 均 <10-24 且最高 99 赞，无高热度 T3 候选，本轮不取。
- 入口异常：linear feed.xml 连续第 2 轮返回 SPA HTML（200 不可解析，两次复验一致）；未达连续 3 次降级阈值，不改清单，下轮复验（替代入口 changelog 为 JS 渲染页，暂不可作机读源）。
- 健康要点：a16z 连续第 10 轮 0 条窗口内产出（本轮页面已可见日期，最新 2026-09-30），距 30 日降级线尚远；T1 十八源本轮窗口内均 0 新内容，为节假日/周末发布节奏，非故障；anthropic sitemap lastmod 无 ≥10-24 条目（批量刷新现象本轮未出现）。
- 产出：6 条事件发布（见 reports/digest-2026-10-26.md，窗口内高热度新事件不足，按「不足不凑数」不凑 10 条）；16 URL 入 published（6 主源 + 10 secondary）、18 条评估后明确排除入台账（详见 state/processed-urls.json，issue=TECH-68）。
- 特别核验：Gheist（Wiz 10-25T17:55Z）、CNN 皮肤癌实测（Lynch Lab 10-25）、LLM 降价复盘（minimaxir 10-25T21:00Z）、DreamHost 强制重置（状态页 10-24 起）均为窗口内原发；Grok Odyssey 原始发布 10-23（窗口外约 12 小时）但 TechCrunch 首篇完整报道 10-25 在窗口内且此前未入账，沿用 TECH-65「Brotli 以窗口内新报道为事件入选」口径收录并透明标注时间线。窗口外原发排除：ThinkRail（原发 08-19）、Cerebras 万亿参数部署（10-22）、UC Berkeley 评分（10-23T13:15Z，差 11 小时）、Meta/巴西法院（10-19）、France DNS（约 10-22）、Nikon（10-12）、Nest（10-18）、GVS5H（08-26）、Wide Events（2024 旧文）；观点文/征文/领域不符排除：Adobe v ArtCraft 评论、Eunice、FOSDEM 征文、Moderna mRNA（生物医学）、Xbox/Netflix（游戏影视商务）、The Atlantic 数学家等。
- T3 口径：arXiv 周末空批 + HF 无窗口内高热度论文，本轮 T3 0 条，不凑数。
- config/sources.json：无改动（无来源触发连续 3 次探测失败或连续 30 日无产出条件；linear 连续 2 次未达阈值；无新增入口；未发现满足纳入标准的新来源），故不创建备份、不重新生成展示版。
- 候选待观察（xai/perplexity/uber/doordash/sequoia/jiqizhixin/qbitai 等）：未探测，状态不变。
- 发布：reports/digest-2026-10-26.md，6 条事件；提交分支 main。

## 2026-10-27（TECH-71）来源维护：linear 降级

- **linear 降为候选待观察**：`https://linear.app/feed.xml` 连续第 3 轮真实探测失败（TECH-65 首例、TECH-68 第 2 轮、本轮第 3 轮均返回 200 但内容为 Web 应用 SPA HTML，不可解析）。本轮替代入口复验全部失败：linear.app/changelog 返回 200 但为 SSR/JS 渲染页（1.5MB，无 `__NEXT_DATA__`、无 RSS 声明，仅 7 处零散日期串）；`/changelog/rss.xml`、`/changelog/feed` 404；`/rss.xml`、`/feed` 同为 SPA HTML。满足 rules/collection.md「连续 3 次真实探测失败且替代入口验证失败」条件，按规则降为候选待观察（`status=candidate`、`tier=null`、原地址保留于条目），恢复需连续 2 次验证可达。
- **备份**：`backup/sources-20261027.json`（sha256 `c275c69bb29dbe030d649312acfa4ed48e5552126bfc053899735e1c69ada2bc`，与修改前原文件字节一致，已核验）；替换前复核原文件 hash 未变化，经同目录临时文件原子替换；清单 `updated_at` → 2026-10-27；展示版已由 `validate.py --generate-md` 重新生成，全量校验通过。
- **其余 25 个启用来源**：无清单改动。采集全部成功返回（theinformation 首页本轮 200/正文付费墙维持 paywall；meta_ai 直连 307→跟随重定向 200 正常）。a16z 连续第 11 轮 0 条窗口内产出（JS 渲染），未达 30 日降级线，继续观察。
- **新来源评估**：无满足「已启用 T2 中 ≥3 条独立热点条目引用」条件的新来源（Cohere/微软官方博客/LMSYS/SpaceX IR/Meta IR 均为单条事件一手来源，经 HN/T2 发现后按事件收录，不动清单）。
- 候选待观察（xai/perplexity/uber/doordash/sequoia/jiqizhixin/qbitai/stratechery/benevans + 本轮 linear）：未探测，状态不变。

## 2026-10-28（TECH-74）例行维护

- 采集窗口：2026-10-26T00:00Z – 2026-10-28T00:05Z（48h）。25 个启用来源全部按既定入口探测成功（theinformation 首页 200/正文付费墙维持 paywall；deepmind RSS 本轮返回 gzip 编码，解压后内容正常，非故障）。
- 窗口内供给：T1 5 源有新内容（deepmind Genie 4；anthropic_news GSA；anthropic_research 漏洞红队/药物研发/agent 决策研究 3 篇；openai 4 条均排除）；T2 HN points>100 窗口内 70 条；T3 arXiv 周二批正常（cs.AI 321 / cs.CL 374 / cs.LG 321）但与 HN 交叉无高热度论文，HF papers 窗口内 0 条，本轮 T3 0 条不凑数。
- 健康要点：a16z 连续第 12 轮 0 条窗口内产出（JS 渲染），未达 30 日降级线，继续观察；anthropic sitemap 未见站点级批量刷新异常（仅 s1-sec 已发布页 lastmod 更新，不重开）；ghostty/liquid-ai/tailscale/open3dlab/apple-newsroom 等均为 T2 发现后核验的一手页面，按事件收录，不动清单。
- 特别核验：Spectrum Wikipedia 文章原发 2026-10-21（HN 10-27 回热）、Futurism Amazon AI 部门文章原发 2026-07-29（HN 回热）均按「窗口外原发不重开」排除；Stanford Daily/TechCrunch ETH/IPO 控制权等按「已发布事件（TECH-71）衍生或转述」排除；LWN JIT 原文 2026-10-26（Joe Brockmeier，订阅链接已免费开放），Tailscale 官方页 Published October 26th 2026，Ghostty 1.4 发布说明标注 October 27, 2026，LFM3 页面 OCT 27, 2026，Apple MBP newsroom datePublished 2026-10-27，均在窗口内。
- config/sources.json：无改动（无来源触发连续 3 次探测失败或连续 30 日无产出条件；无新增入口；未发现满足纳入标准的新来源），故不创建备份、不重新生成展示版。
- 候选待观察（xai/perplexity/uber/doordash/sequoia/linear/jiqizhixin/qbitai/stratechery/benevans）：未探测，状态不变。
- 产出：Top10 全部 10 条发布（见 reports/digest-2026-10-28.md）；21 URL 入 published（10 主源 + 11 secondary）、31 条评估后明确排除入台账（详见 state/processed-urls.json，issue=TECH-74）。
- 发布：reports/digest-2026-10-28.md，10 条事件；提交分支 main。

## 2026-10-29（TECH-77）例行维护

- 采集窗口：2026-10-27T00:00Z – 2026-10-29T00:05Z（48h）。25 个启用来源全部按既定入口探测（theinformation 首页 200/正文付费墙维持 paywall，不计新故障）。
- 抓取端异常（非源故障）：mistral RSS 入口 /news/rss.xml 本轮 404，替代入口 /rss.xml 200 验证有效（92 条可解析），health 记录 entry_used 迁移、清单暂不改动，下轮复验；sierra.ai 单次 SSL 握手瞬时失败，重试后页面 200 正常。
- 窗口内供给：T1 3 源有新内容（deepmind Gemini 4 Carbon；github Universe 2026 + Octoverse；anthropic sitemap 两 research 页 lastmod 刷新经页面核验为 09-23/05-27 旧页，批量刷新现象延续）；T2 HN points>100 窗口内 57 条；T3 arXiv 周三批正常（cs.AI 407/cs.CL 176/cs.LG 437）但与 HN 交叉无高热度论文，HF 10-28 批 49 条窗口内最高 171 赞，T3 0 条不凑数。
- 特别核验：UEFI CVE-2026-97631（Ars 10-27T20:25Z、TianoCore 公告 GHSA-99cj-7hg9-mp4m，发现者 Alex Matrosov(Anthropic)/Dan Holmes(Google)，原定 1 月协调披露因 AMI 公开 PR 提前）为窗口内新披露事件；Apple git/curl 信任失陷 eMudhra 证书（披露页 10-28、Apple Support 149555 官方确认、HN 1021 分）为 TECH-52 eMudhra 事件在 Apple 开发者工具链上的重大新进展（Apple 10-17 获通报、10-19 框架层屏蔽、macOS 27.2 未修复并回退手动补丁），沿用 TECH-65「窗口内新进展可作新事件」口径收录并透明标注时间线；anthropic enzyme/social-sciences、Spectrum Wikipedia（TECH-74 已排除）、Amazon AI 部门（07-29 原发）、Emacs 50（10-20 原发）、Stanford books（TECH-74 已排除衍生）均按「窗口外原发/已发布事件衍生不重开」排除；netflix Multi-Ratio（10-26T16:01Z）早于本轮窗口起点不计。
- 健康要点：a16z 连续第 13 轮 0 条窗口内产出（JS 渲染），未达 30 日降级线，继续观察；vercel 窗口内 18 条均位次不足排除（Vercel CI 等，正常产品更新节奏）；anthropic sitemap lastmod 批量刷新现象延续，新增页一律以页面 datePublished 核验。
- config/sources.json：无改动（无来源触发连续 3 次探测失败或连续 30 日无产出条件；mistral 替代入口验证有效但为单次 404，按规则不动清单；无新增入口；未发现满足纳入标准的新来源），故不创建备份、不重新生成展示版。
- 候选待观察（xai/perplexity/uber/doordash/sequoia/linear/jiqizhixin/qbitai/stratechery/benevans）：未探测，状态不变。
- 新来源评估：无满足「已启用 T2 中 ≥3 条独立热点条目引用」条件的新来源（emudhra.we-have-a-problem.com/nullpt.rs/surgehq.ai 均为 T2 发现后核验的事件一手来源，按事件收录，不动清单）。
- 产出：Top10 全部 10 条发布（见 reports/digest-2026-10-29.md）；25 URL 入 published（10 主源 + 15 secondary）、38 条评估后明确排除入台账（详见 state/processed-urls.json，issue=TECH-77）。
- 发布：reports/digest-2026-10-29.md，10 条事件；提交分支 main。

## 2026-10-30（TECH-80）来源维护：mistral 入口迁移

- **mistral 入口迁移**：原入口 `https://mistral.ai/news`（页内 RSS 路径 `/news/rss.xml`）连续第 2 轮真实探测 404（TECH-77/80 轮）；官方替代 RSS `https://mistral.ai/rss.xml` 连续第 2 轮 200 可解析（TECH-77 轮 92 条、本轮 93 条，窗口内条目正常）。满足 rules/collection.md「有验证有效的官方 RSS 可更新入口」，按规则将清单入口迁移至 `https://mistral.ai/rss.xml`，原地址保留于条目 notes，恢复观察解除。
- **备份**：`backup/sources-20261030.json`（sha256 `c2cdc0ac12f6dfecfd5f2de3d059defb055577cdecb6ff2a024a198ab51065ca`，与修改前原文件字节一致，已核验）；替换前复核原文件 hash 未变化，经同目录临时文件原子替换；清单 `updated_at` → 2026-10-30；展示版已由 `validate.py --generate-md` 重新生成，全量校验通过。
- **采集窗口**：2026-10-28T00:00Z – 2026-10-30T00:05Z（48h）。25 个启用来源全部按既定入口探测（theinformation 首页本轮 403 反爬，单次失败不计降级，维持 paywall；openai RSS 200 但页面直抓 403，内容经检索多源核验）。
- 窗口内供给：T1 6 源有新内容（mistral Le Chonk/Mistral Large 4 开源入选 #1；openai Model Spec 修订与失准检测体系入选 #3/#4；anthropic ai-for-science 通稿位次不足排除，managed-agents/best-practices 为 sitemap 旧页刷新不重开；sierra Compliance Console、scale DualChem、meta_ai 高校合作均位次不足排除；cloudflare DDoS Q3 例行季报排除）；T2 HN points>100 窗口内 58 条（Binance 疑似 55 亿美元级盗取、DoorDash 收购 Instacart、SMS of Death、Alpine GitLab CVE-2026-97229 攻击未遂、Orange Edge 全链、Claude Code agent_summary 开销、StackOverflow 月提问跌破 1000 共 7 事件经 HN 发现或佐证入选）；T3 arXiv cs.AI 周四批 407 条但与 HN 无高热交叉，cs.CL/cs.LG 本轮空频道（build 10-29T04:00Z，单次异常记录观察，不计故障），HF 批次 publishedAt 均 ≤10-26 窗口外，T3 0 条不凑数。
- 抓取端异常（非源故障）：无；26 个发布 URL + 57 条评估后明确排除入台账（详见 state/processed-urls.json，issue=TECH-80）。
- 健康要点：a16z 连续第 14 轮 0 条窗口内产出（JS 渲染），未达 30 日降级线，继续观察；anthropic sitemap lastmod 批量刷新现象延续（managed-agents=04-08、best-practices=2025-04-18 均旧页），新增页一律以页面 datePublished 核验；sierra/scale 本轮页面含机读日期，核验效率改善。
- 特别核验：Binance 事件为发展中事件，链上金额（Decrypt 55.7 亿/Arkham 钱包 57 亿+/官方累计冻结 25.4 亿）经 CoinDesk/TechCrunch/BleepingComputer/AP 多源交叉，行文按「疑似/调查中」表述；Claude Code agent_summary 原始 gist 发布后曾被作者改写标题，机制与量级以 anthropics/claude-code 官方仓库 issue #86879 及多方独立 OTEL 测量交叉印证并在简报中透明标注；SMS of Death 披露页含 VRP 时间线（05-05 报告、10 月更新修复、10-29 公开）；cursor agent-sdk 页面标注 Oct 20, 2026，按窗口外原发排除。
- 候选待观察（xai/perplexity/uber/doordash/sequoia/linear/jiqizhixin/qbitai/stratechery/benevans）：未探测，状态不变。
- 新来源评估：无满足「已启用 T2 中 ≥3 条独立热点条目引用」条件的新来源（coindesk/decrypt/arkm/orange.tw/smsofdeath/alpinelinux 等均为 T2 发现后核验的事件一手来源，按事件收录，不动清单）。
- 产出：Top10 全部 10 条发布（见 reports/digest-2026-10-30.md）；26 URL 入 published（10 主源 + 16 secondary）；提交分支 main。

## 2026-10-31（TECH-83）采集健康记录：全部启用来源可达，无需清单改动

- 采集窗口：2026-10-29T00:00Z ～ 2026-10-31T00:35Z（48h）。25 个启用来源全部按各自方法可达（HTTP 200）：sitemap×2、rss×15、atom×2、html×5、algolia-api×1。
- theinformation 上轮 403 未复现，本轮 200 但为登录/付费墙页，维持 paywall 记录，下轮复验。单次不可达不降级，本轮不涉及。
- a16z 连续第 15 轮 JS 渲染 0 产出（15 < 30，继续观察）。
- arXiv cs.CL / cs.LG 上轮空频道异常未复现：本轮周五批次分别 279 / 608 条正常。
- mistral 新入口 /rss.xml 迁移后第 2 轮 200 可解析（93 条），迁移验证继续成立。
- T3：arXiv 三个周五批次（605/279/608 条）与 HN 无高热交叉；HF Daily Papers 窗口内 16 条（批次 10-29），最高 Intrinsic Distribution Matching 237 赞但无外部讨论交叉，未达 T3 高热度线，0 条收录不凑数。
- 新发现（均经核验后按规则处置，不影响清单）：Anthropic 新研究页 discovering-vulnerabilities-with-claude 为 2026-10-27 窗口外原发（sitemap lastmod 刷新发现）；Cursor 官方博客发布 Claude Code 扩展安全公告（10-29），成为本日最大事件的一手来源。
- 维护决定：本轮所有启用来源状态 ok/paywall（无 blocked），无来源触发降级/迁移阈值，config/sources.json 无需改动，不做备份、不重写清单、不重新生成展示版（内容未变，避免生成相同内容备份）。

## 2026-11-01（TECH-87）采集健康记录：全部启用来源可达，无需清单改动

- 采集窗口：2026-10-30T00:05Z ～ 2026-11-01T00:40Z（48h）。25 个启用来源全部按各自方法可达（HTTP 200）：sitemap×2、rss×15、atom×2、html×5、algolia-api×1。
- theinformation 首页 200 但仍为登录/付费墙页，维持 paywall；Nvidia/Nscale 事件（The Information/Bloomberg 一手报道无法直抓）经 TechCrunch 转述核验收录并在简报标注。
- a16z 连续第 16 轮 JS 渲染 0 产出（16 < 30，继续观察）。
- arXiv：cs.AI 周六批 606 条正常；cs.CL / cs.LG 本轮空频道（892B，周六批次；TECH-80 曾现单次空频道后恢复，单次不计故障，观察）。
- T3：arXiv 周六批与 HN 无高热交叉；HF Daily Papers publishedAt ≥10-30 为 0（最新批次 10-28），0 条收录不凑数。
- 特别核验：anthropic sitemap 窗口内两处 lastmod——claude-haiku-5-5 页面核验原发 2026-10-07（页面 Further updates 标注）、enabling-independent-research datePublished 2026-08-26，均按「窗口外原发不重开」排除入台账；OpenAI 融资事件 WSJ 原发时间以 HN 提交（2026-10-31T03:22Z）近似记录；Molly 社区帖时间按帖内「submitted 16 hours ago」反推 2026-10-31T08:40Z 近似；Wired Ternus 专访 datePublished 2026-10-30T15:00Z 窗口内；Jepsen ParticleDB / Karpathy HackerTube 页面标注 2026-10-31，均在窗口内。
- HN 窗口内 57 条（points>100）：10-31 批次除入选 7 事件外，Serbia 议会（794pt）非工程/AI、Vitalik 数字极简（302pt）观点文、ChatGPT 账户接管研究（297pt，原发 10-28 窗口外）、CVE-2026-98432 独立分析（274pt，原发 10-29 窗口外）、Fortune Cisco（301pt 入选）等均逐条评估入台账。
- 维护决定：本轮所有启用来源状态 ok/paywall（无 blocked），无来源触发连续失败降级或 30 日无产出条件，无新增验证入口，无满足纳入标准的新来源（talos/piefed/wired/fortune/jepsen/karpathy 均为 T2 发现后核验的事件一手来源，按事件收录，不动清单）；config/sources.json 无需改动，不做备份、不重写清单、不重新生成展示版（内容未变）。
- 产出：Top10 全部 10 条发布（reports/digest-2026-11-01.md）；19 URL 入 published（10 主源 + 9 secondary）、28 条评估后明确排除入台账（详见 state/processed-urls.json，issue=TECH-87）；提交分支 main。

## 2026-11-02（TECH-90）采集健康记录：全部启用来源可达，无需清单改动

- 采集窗口：2026-10-31T00:00Z ～ 2026-11-02T00:40Z（48h）。25 个启用来源全部按各自方法可达（HTTP 200）：sitemap×2、rss×15、atom×2、html×5、algolia-api×1。
- theinformation 首页 200 但仍为登录/付费墙页，维持 paywall 记录。
- a16z 连续第 17 轮 JS 渲染 0 产出（17 < 30，继续观察）。
- arXiv 三频道本轮均为周日空频道（skipDays Sat/Sun，892B），属周末正常行为非故障。
- T3：arXiv 周末无批次；HF Daily Papers publishedAt 均 ≤10-29，窗口内 0 条，T3 不凑数。
- 窗口判定特别记录：Anthropic Claude Code 游戏复刻规则（v2.1.314）于 2026-10-30 上线并当日 HN 首发（125pt），距窗口起点早约 9.6 小时，按「窗口外原发不重开」排除（10-31~11-01 媒体跟进与 453pt 推文均视为同一事件延续）；巴西法院 prompt injection 罚款事件原发 2026-05（G1），本窗口仅英文分析二次翻热，同样排除；Flock 摄像头事件（The Drive）datePublished 2026-10-23，HN 11-01 重热排除。
- 维护决定：本轮所有启用来源状态 ok/paywall（无 blocked），无来源触发连续失败降级或 30 日无产出条件，无新增验证入口，无满足纳入标准的新来源（bleepingcomputer/the-decoder/axios/tomshardware/theregister/torrentfreak/terrytao/hackerbooks 等均为 T2 发现后核验的事件一手来源，按事件收录，不动清单）；config/sources.json 无需改动，不做备份、不重写清单、不重新生成展示版（内容未变）。
- 产出：Top10 仅 9 条达标发布（reports/digest-2026-11-02.md），不足不凑数；19 URL 入 published（9 主源 + 10 secondary）、46 条评估后明确排除入台账（详见 state/processed-urls.json，issue=TECH-90）；提交分支 main。

## 2026-11-03（TECH-93）采集健康与维护

- 采集窗口：2026-11-01T00:00Z – 2026-11-03T00:35Z（48h），26 条清单项中 25 个启用来源全部按各自方法探测：T1 17、T2 4、T3 4。
- 结果：24/25 正常（status ok）。发布 10 个事件 / 台账 23 条 published URL；Top10 全部为一手或可溯源条目。
- theinformation（T2）：本轮首页 HTTP 403（此前多轮为 200 付费墙页）。属访问受限，连续 403 计 1 轮；单次失败不降级，若连续 3 轮真实探测 403 且替代入口验证失败再按规则降为待观察。本轮不改动配置。
- arxiv_csai（T3）：rss 200 但频道本轮构建为空（lastBuildDate 11-02T05:00Z；同日 cs.CL/cs.LG 正常）。首次异常，连续 0 条计 2 轮，下轮复验；单次异常不降级。
- a16z（T2）：JS 渲染无机读日期，连续第 18 轮 0 产出（18<30，继续观察）。
- anthropic_news/research、openai、cloudflare、github、vercel、techcrunch_ai、hn 本轮均有窗口内产出；其余 T1/T3 窗口外静默属正常节奏。
- 维护决定：config/sources.json 本轮无需改动（无来源触发降级/恢复/迁移阈值），故不修改、不生成备份、不重写只读展示版。
- 证据：state/source-health.json（本轮全覆盖），data/collected-2026-11-03.json（原始抓取，本地不入 Git）。

## 2026-11-04（TECH-96）采集健康记录：全部启用来源可达，无需清单改动

- 采集窗口：2026-11-02T00:00Z – 2026-11-04T00:40Z（48h）。25 个启用来源全部按各自方法探测：T1 17、T2 4、T3 4。
- 结果：24/25 正常（status ok）。发布 10 个事件 / 台账 23 条 published URL（10 主源 + 13 secondary）、87 条评估后明确排除入账（详见 state/processed-urls.json，issue=TECH-96）。
- theinformation（T2）：本轮首页再次 HTTP 403，连续 403 计 2 轮；此前多轮为 200 付费墙页。单次/两轮失败不降级，连续 3 轮且替代入口验证失败才降为待观察，下轮复验。
- arxiv_csai（T3）：上轮空频道异常恢复——本轮 rss 200 共 297 条（11-02T05:00Z 周一批次），窗口内 15 条，连续空计数清零；cs.CL / cs.LG 本轮构建为空（连空计 1 轮，与 TECH-80/83/90 所见空频道现象一致，单次不降级，下轮复验）。
- a16z（T2）：JS 渲染无机读日期，连续第 19 轮 0 产出（19<30，继续观察）。
- anthropic_research 窗口内 1 条新页（provable-inference，datePublished 11-02，sitemap lastmod 11-03T10:44Z），以页面 datePublished 核验原发时间在窗口内；openai、deepmind、cloudflare、github、vercel、msresearch、techcrunch_ai、hn 本轮均有窗口内产出；其余 T1/T3 窗口外静默属正常节奏。
- 特别核验：honnibal.dev 拆解文（11-03）与 simonwillison.net 复现文（11-03）为「Astra 权重读写」事件（TECH-93 已发）的窗口内新一手分析/复现，按新事实单独收录并明确标注为该事件的后续争论；NVIDIA auto-ontology（HN 259 分，11-03 提交）经查 OPEN_SOURCE_NOTICE 添加于 2026-09-30、repo 创建于 2026-04-27，开源原发窗口外，按「窗口外原发不重开」排除；Postman 事件（HN 965 分，11-03 提交）原始 issue 创建于 2026-10-25T19:03Z（10-24 触发），无窗口内官方回应等新一手进展，同样排除；GPT-Rosalind-6 System Card 页面标注 Published October 30, 2026，窗口外排除；LongCat-2.5 以 longcat.ai 官方博客（2026-11-01）与美团技术博客（11-02）为一手核验发布。
- 维护决定：本轮所有启用来源状态 ok/paywall（无新增 blocked；theinformation 连续 403 计 2 轮仍在阈值内），无来源触发连续失败降级、30 日无产出降级或恢复条件，无新增验证入口，无满足「已启用 T2 中 ≥3 条独立热点条目引用」纳入标准的新来源（washingtonpost/blog.nns.ee/honnibal.dev/longcat.ai/caixin 等均为 T2 发现后核验的事件一手来源，按事件收录，不动清单）；config/sources.json 无需改动，不做备份、不重写清单、不重新生成展示版（内容未变，避免生成相同内容备份）。
- 证据：state/source-health.json（本轮 25 源全覆盖），data/collected-2026-11-04.json（原始抓取，本地不入 Git）。

## 2026-11-05（TECH-99）维护记录

- **采集窗口**：2026-11-03T00:08Z – 2026-11-05T00:08Z（48h）。25 个启用来源全部探测（14 个 RSS/Atom/API 成功；msresearch 主 feed 超时×2+504 后经博客 RSS /blog/feed/ 200 恢复；theinformation 首页 403 经官方 Atom feed 200 恢复；其余 HTML 入口 200）。arXiv cs.AI feed 当日空窗（cs.CL 正常 381 条），判定非故障。窗口内产出：Top 10 发布（reports/digest-2026-11-05.md），当日无同日重复发布。
- **theinformation（T2）入口更新**：首页自 2026-11-03 起连续 3 轮 HTTP 403（此前多轮 200 付费墙页），达"连续 3 次真实探测失败"阈值。替代入口验证：官方 Atom feed https://www.theinformation.com/feed HTTP 200、窗口内 15 条（标题可读、正文付费墙）——替代入口验证成功，按规则**不降级**，更新配置入口为该 feed 并保留原地址与原因（写入 sources[].notes）。证据：curl/urllib 403（11-03、11-04、11-05 三轮 health 记录）与 feed 200 解析（本轮）。
- **msresearch（T1）**：主 feed /en-us/research/feed/ 本轮超时×2（30s/60s）后 504，博客 RSS /blog/feed/ 200 恢复。配置入口（博客页 https://www.microsoft.com/en-us/research/blog ）未失效，不改动清单，仅记录；下轮复验主 feed。
- **备份**：修改 config/sources.json 前，旧文件（sha256 9a7a8b19fa8bbe797d884882509dd7de5e8cfe00bda4aff9de6984ffc8cf4097，updated_at=2026-10-30）字节备份至 backup/sources-20261105.json（无同名备份，未覆盖任何历史版本），备份与旧文件字节/hash 一致后经同目录临时文件原子替换。
- **验证**：修改后运行 `python3 scripts/validate.py --generate-md` 重新生成只读展示版（科技情报来源清单.md），`python3 scripts/validate.py` 全量校验通过（配置、来源标识唯一、字段、启用状态、URL 与持久数据契约一致）。
- **维护决定汇总**：config/sources.json 仅 theinformation url/notes/updated_at 变更，其余 24 个启用来源与 10 个候选来源无改动；无来源触发连续失败降级（theinformation 替代入口验证成功）或 30 日无产出降级（a16z 连续 0 产出未达线）；无新增满足「已启用 T2 中 ≥3 条独立热点条目引用」标准的新来源（openai.com 收购页、hy.tencent.ai、huggingface.co 仓库、spectrum.ieee.org、theregister.com、asia.nikkei.com、tomshardware.com 等均为 T2 发现后核验的事件一手来源，按事件收录，不动清单）。

## 2026-11-06（TECH-102）

- 采集：24/24 启用来源全部成功（采集窗口 2026-11-04T00:06Z–11-06T00:06Z）。T1 RSS/sitemap 22 项 + T2 4 项 + T3 5 项均 200；无反爬/限流/超时异常。msresearch 沿用上轮迁移的博客 RSS `/blog/feed/`，主 feed `/en-us/research/feed/` 未复测（上轮 504）。
- 健康异常：无。全部来源 ok。
- Anthropic sitemap：窗口内 4 条 lastmod 变更经抽查核验为既有页面更新（LTBT 为历史治理公告，含初始受托人名单），非新发布，未收录；sitemap lastmod 继续不作为发布时间证据。
- theinformation：feed 入口迁移后连续第 2 轮正常（20 条），正文付费墙维持标题级处理；首页未再探测，入口维持 feed。
- a16z：连续第 2 轮 0 产出（页面可达 200，JS 渲染仅导航链接），远未达"连续 30 个成功采集日无产出"降级线，继续观察。
- config/sources.json：无改动（无来源达降级/迁移/新增触发条件），不重写、不生成备份、不重新生成展示版。
- 台账：processed-urls 新增 published 17 条（10 事件，primary+secondary）、excluded 40 条；source-health 全量覆盖为本轮结果；daily-runs 追加 TECH-102。

## 2026-11-07（TECH-105）维护记录

- 采集：24 个启用来源全部可达、全部 ok（RSS/Atom/sitemap/API/HTML 各按 entry_used）。原始抓取数据 data/collected-2026-11-07.json（窗口 2026-11-05T00:05Z–2026-11-07T00:05Z，48h）。
- 产出：简报 10 条（reports/digest-2026-11-07.md）；台账新增 101 条（published 18 条 / excluded 83 条）。勘误：Anthropic early-progress-drug-development 与 open-call-guest-investigators 经台账比对为既有页面 lastmod 更新（TECH-74 已于 2026-10-28 发布该事件），不作为新发布；Top10 第 2 条改用 GitHub 智能体工程指南（经页面核验后由 excluded 改判 published）。
- config/sources.json：无需改动（无失效、无降级/恢复、无新入口验证触发），不重写、不生成备份。
- 恢复观察：xai/perplexity/uber/doordash 维持候选待观察，本轮未探测（规则：候选不纳入常规采集，恢复需连续 2 次验证可达，待人工或专项触发）。
- mistral：迁移入口 https://mistral.ai/rss.xml 连续第 5 轮正常（feed 94 条、窗口内条目正常）。
- linear/stratechery/benevans/jiqizhixin/qbitai：维持候选，未采集。

## 2026-11-08（TECH-109）维护记录

- 采集：24 个启用来源全部可达、全部 ok（RSS/Atom/API/sitemap/HTML 各按 entry_used，HTTP 200）。采集窗口 2026-11-06T00:01Z–2026-11-08T00:40Z（48h）。原始抓取数据 data/collected-2026-11-08.json。
- 异常记录：arXiv 三个分类 feed（cs.AI/cs.CL/cs.LG）本轮同时空窗（HTTP 200、仅频道头、0 条目）；与 2026-11-05 轮 cs.AI 空窗先例一致，判定 arXiv 侧发布周期窗口期，非故障，下轮复验；a16z 页面 JS 渲染仅导航链接（连续多轮 0 产出，未达降级线）。
- 产出：简报 10 条（reports/digest-2026-11-08.md）；台账新增 published 25 条（10 事件，primary+secondary）、excluded 32 条（其余窗口内条目多为历轮已入账 URL，去重跳过）。T1 来源本窗口无新发布，本轮 Top10 全部由 T2 发现（HN/TechCrunch）后核验一手来源构成。
- 勘误/改判：scotthelme.co.uk『15,579 个受感染网站』一文 TECH-105 曾按『密度低于入选条目』排除（相对位次判断，非类别排除）；本轮候选池收窄、该条目经验证（原始测量、HN 185 分）后进入 Top10，按 TECH-105 轮 GitHub 指南改判先例改判为 published（TECH-109），TECH-105 排除记录保留于 git 历史；Hightouch 维持排除系『厂商博客案例』类别判断，两者标准不同，特此记录。
- 复核改判：theinformation 两条付费墙线索（Palo Alto 洽购 Clutch、微软关停 Oracle 租赁）此前分别于 TECH-102/TECH-105 因"付费墙未核验"排除，本轮分别经 TechCrunch（引熟悉谈判人士）与 Bloomberg 原文（Reuters/CNA 转述核验）确认后，以外部一手/独立转述来源收录为正式条目；付费墙 URL 自身维持 excluded 状态不变。
- 维持排除：METR 评估报告（metr.org，2026-11-05）窗口外原发，其窗口内评论随笔 TECH-105 已按『分析随笔』排除，本轮维持不重开；Hightouch LLM judges 维持 TECH-105『厂商博客案例』排除；两者本轮均经全文抓取复核，判断不变。
- config/sources.json：无需改动（无来源失效、无降级/恢复触发、无新入口验证需求），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测（候选不纳入常规采集）。
- mistral：迁移入口 https://mistral.ai/rss.xml 连续第 6 轮正常；theinformation feed 入口连续第 3 轮正常。

## 2026-11-09（TECH-112）维护记录

- 采集：25 个启用来源全部可达、全部 ok（RSS/Atom/sitemap/API/HTML 各按 entry_used，HTTP 200）。采集窗口 2026-11-07T00:03Z–2026-11-09T00:03Z（48h）。原始抓取数据 data/collected-2026-11-09.json。
- 产出：简报 7 条（reports/digest-2026-11-09.md，fill_if_insufficient=false 未凑数）；台账新增 published 19 条（7 事件，primary+secondary）、excluded 44 条。T1 来源本窗口无新发布（Anthropic sitemap 窗口内 lastmod 均为既有页面更新），本轮 Top 条目由 T2（HN/TechCrunch/The Information）发现后核验一手来源构成。
- 窗口判定：严格 48 小时内的实ntp事件为 4 条（Nvidia 董事会调查、llama-modchip v2.4 持续推送+HN 首发、lorekit 智能体记忆提案、GitHub 周日故障）；另有 3 条原发略超 48 小时（11-05/11-06，Science 脑数据调查、Bloomberg Penlink 调查、Outlook DMARC 静默拒收）因 HN 首次大规模讨论发生在窗口内（11-08，115/102/201 分）、未入过台账，按诚实标注原始时间戳收录；两条明显窗口外高分内容（Goldman 限制 Claude Code，底层报道 11-02，HN 545 分；Goodbye Claude hello Pi，原文 09-21，HN 675 分）按窗口纪律排除，特此记录判定口径。
- 异常记录：arXiv 三个分类 feed 连续第 2 轮空窗（HTTP 200、0 条目）；本轮与 2026-11-07/08 为周六日（arXiv 周末无公告）吻合，判定周末效应非故障；周一轮复验。a16z 连续多轮 JS 渲染 0 产出（未达降级线）。
- dedup 口径修正：NVIDIA HN 334 分帖直链官方声明（nvidianews.nvidia.com）为 primary；The Information 两条 Nvidia 线索（briefings/articles）维持付费墙 excluded 状态，事件经官方声明+TechCrunch/AP/CNBC/Axios 独立核验后以外部来源收录。
- config/sources.json：无需改动（无来源失效、无降级/恢复触发、无新入口验证需求），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测（候选不纳入常规采集）。
- mistral：迁移入口 https://mistral.ai/rss.xml 连续第 7 轮正常；theinformation feed 入口连续第 4 轮正常。

## 2026-11-10（TECH-115）维护记录

- 采集：25 个启用来源全部可达、全部 ok（RSS/Atom/sitemap/API/HTML 各按 entry_used，HTTP 200）。采集窗口 2026-11-08T00:05Z–2026-11-10T00:55Z（48h）。原始抓取数据 data/collected-2026-11-10.json。
- 产出：简报 10 条（reports/digest-2026-11-10.md）；台账新增 published 25 条（10 事件，primary+secondary）、excluded 54 条。T1 本窗口集中放量：Anthropic（Fable 5.2/Mythos 5.2，官方页面）、OpenAI（Control Room RSS，直抓 403 经 RSS+转述核验）、Meta（Muse Ember，html 入口页面核验）、Netflix（级联事实性核查）各 1 条；Google TPU（blog.google）与 HN 发现事件按既有模式以官方页为一手收录。
- 窗口判定：两条原发略早/有背景窗口的条目按诚实标注收录——car unlock 攻击链（shubs.io 原发 11-07，略超窗口，HN 首次大规模讨论 11-09 597 分、未入过台账）；Gemini 人工审核条目（独立验证 repo 原发 11-09 窗口内，底层 Google 政策文本修订 10-16 已如实标注）。窗口外高分内容按纪律排除：Next-Concept Modeling（arXiv 原发 10-09，HN 175 分）、Raspberry Pi $385（原文 11-03）、Wikipedia（原文 10-29）、Magenta solar（10 月）；Opus 5.5 nerfed（HN 719 分，Twitter 单源推测、一手证据不足）与 Apple $200 AI budget（stork.ai 单源）按核验门槛排除。
- 异常记录：arXiv cs.CL feed 恢复（146 条，周一公告批次）；cs.AI/cs.LG 本轮仍 0 条目（连空第 2 轮，与 cs.CL 同轮恢复形成差异，判定频道侧构建/推送差异非故障，下轮复验）；a16z 连续多轮 JS 渲染 0 产出（未达降级线）；vercel atom 窗口内 8 条均为 changelog 产品条目（无独立 URL，按密度排除未入账）。
- 工具口径修正：HN Algolia 数值过滤必须用 numericFilters=points%3E100；查询串直接写 points>100（未编码或作为独立参数）会被静默忽略、返回全量最新故事。本轮已修正并复核（63 条 >100 分入窗口）。
- dedup 口径：NVIDIA 黄仁勋全员信官方副本链接（nvidianews a-message-to-our-company）为 TECH-112 第 1 条同事件补充链接，维持 excluded；tomshardware 脑数据转述为 TECH-112 第 5 条同事件转述，不另立项。
- config/sources.json：无需改动（无来源失效、无降级/恢复触发、无新入口验证需求；新增 T2 引用站点 shubs.io/samcurry.net/support.google.com/artificialanalysis.ai/blog.google 均为事件一手核验来源，按事件收录不动清单），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测（候选不纳入常规采集）。
- mistral：迁移入口 https://mistral.ai/rss.xml 连续第 8 轮正常；theinformation feed 入口连续第 5 轮正常。

## 2026-11-11（TECH-118）维护记录

- 采集：25 个启用来源全部可达、全部 ok（RSS/Atom/sitemap/API/HTML 各按 entry_used，HTTP 200）。采集窗口 2026-11-09T00:03Z–2026-11-11T00:06Z（48h）。原始抓取数据 data/collected-2026-11-11.json。
- 产出：简报 10 条（reports/digest-2026-11-11.md）；台账新增 published 21 条（10 事件，primary+secondary）、excluded 93 条（OpenAI 4、TechCrunch 17、The Information 20、Anthropic sitemap 3、Vercel changelog 3、Shopify 1、Airbnb 1、HN 44；3 条 HN 抓取 link 与已发布事件 URL 同址，归并至 published 不重复入账）。T1 本窗口集中放量：DeepMind 一日三条（Gemini 4 Carbon GA、AlphaProof Code、Gemini Robotics 2.5，官方 RSS+页面核验）、Anthropic（roadshow-launch 官方公告，sitemap 发现）、Microsoft Research（Lazarus 后门研究）、GitHub（Git 六漏洞公告）各 1 条；OpenAI RSS 窗口内 4 条均为产品/报告类排除。
- 事件合并口径：Strands Decider（Amazon 官方博客，HN 682 分发现）与 Vercel AI Gateway Production Index 月报（vercel atom 发现）合并为"决策模型分层"同一事件（两条一手数据源）；Claude Meetings 工作台套件以 TechCrunch 为 primary、claude.com 官方资源页为 secondary（HN 148 分同帖）；OpenAI Q3 营收以 The Information 付费墙首报为线索，经 Bloomberg 与 CNBC/Yahoo（CFO Friar 访谈）独立核验后收录，TI URL 维持 excluded；Fireworks/Notion 事件确认 TECH-115 轮付费墙线索（fireworks 二次被黑）为真，以 Notion 官方公告+Fireworks 官方公告页收录；Nvidia 事件本轮多条（Wachtell 律所、时间线、做空报告、出口管制）均为 TECH-115 主线延续，判定为同事件延续不另立项。
- 窗口判定：全部入选条目原发均在 48 小时窗口内（最早 Gemini Robotics 2.5 11-09T19:51Z，最晚 The Information 23:44Z），无窗口外例外收录。窗口外高分内容按纪律排除：CoreWeave 债券收益率（CNBC 原文 11-06）、Magenta solar（10 月）、TV 穿墙（2025 旧文回热）、Raspberry Pi $385（原文 11-03，TECH-115 已排除同内容）。
- 异常记录：arXiv cs.AI/cs.LG 两个 RSS 频道连续第 3 轮空窗（HTTP 200、0 条目），本轮对替代入口（list/recent 页）复验：两分类各 50 篇新论文（2611.118xx–2611.128xx）确认产出正常，判定 RSS 频道侧构建/推送持续异常；清单入口本就登记为 list/recent 页，不改清单，下轮继续观察 RSS 通道。cs.CL 正常（146 条，周二公告批次）。a16z 连续多轮 JS 渲染 0 产出（未达降级线）。vercel atom 窗口内 3 条 changelog 产品条目按密度排除入账。
- 评估排除记录：NY RAISE Act 注册门户开放（TechCrunch）经评估按"监管里程碑、与工程/AI落地相关性密度不及同批入选"排除；OpenAI Businesses in ChatGPT（官方一手）按"产品 beta、密度不及同批"排除；Airbnb Skipper 开源（官方博客）与 Shopify app 重建（官方博客）按位次不足排除；Oura/Odessia/Ring/Adobe/Spotify/Otter 等产品与收购公告按位次排除；TI 付费墙未独立核验线索（Booz Allen、SoftBank、S-1 新合同等）维持排除。
- config/sources.json：无需改动（无来源失效、无降级/恢复触发、无新入口验证需求；HN 发现的 strandsagents.com/vercel Production Index/vulncheck/fireworks.ai 均为事件一手核验来源，按事件收录不动清单），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测（候选不纳入常规采集）。
- mistral：迁移入口 https://mistral.ai/rss.xml 连续第 9 轮正常；theinformation feed 入口连续第 6 轮正常。

## 2026-11-12（TECH-121）维护记录

- 采集：25 个启用来源全部可达、全部 ok（RSS/Atom/sitemap/API/HTML 各按 entry_used，HTTP 200）。采集窗口 2026-11-10T00:03Z–2026-11-12T00:03Z（48h）。原始抓取数据 data/collected-2026-11-12.json。deepmind RSS 首轮 gzip 解析失败，同轮重试 200 正常（69697 字节），非来源故障。
- 产出：简报 10 条（reports/digest-2026-11-12.md）；台账新增 published 22 条（10 事件，primary+secondary）、excluded 61 条（OpenAI 4、TechCrunch 13、The Information 12、HN 30、Shopify 1、Cloudflare 1）。T1 本窗口放量：DeepMind（AlphaGenome 2，官方 RSS+页面核验）1 条；事件一手另有 Google 官方博客（HN 发现）、AWS 官方仓库+Vogels 博客（HN 发现）、CBS（United 事件）、python.org 官方论坛、TechCrunch（Meta infra，Meta 确认）、9to5Mac（单一泄露源，简报内已标注不确定性）。
- 事件合并口径：Nvidia 罢免事件以 WSJ 首报为 primary、TechCrunch/NYT 为 secondary，TechCrunch 时间线/国会传唤/治理评论 4 条按同事件延续排除；OpenAI Q3 $10B（TechCrunch 11-11）为 TECH-118 已发布同事件延续排除；Anthropic IPO 相关 TI 线索（Amazon/Google win big、$10B deals、valuation gap）按同事件延续/分析排除；Gemini Decisions API（blog.google）与 Vercel AI Gateway 上线（vercel changelog）合并为同一事件。
- 窗口判定：全部入选条目原发均在 48 小时窗口内。窗口外/边界处理：hf_papers 最新批次 publishedAt 2026-11-10T00:00Z 在窗口起点（00:03Z）边界外，计 0；HN 高分窗口外旧文（old-timey game hack 2013、六数学 essentials 资源页）按纪律排除。
- 异常记录：arXiv 三个分类 RSS 本轮全部恢复（cs.AI 381、cs.CL 178、cs.LG 383 条，周三公告批次），前 3 轮 cs.AI/cs.LG 空窗判定为频道侧构建/推送差异，本轮自愈，无需清单改动；经 HN points>100 交叉比对无高热度/广泛讨论论文，T3 按纪律 0 入选。a16z 连续多轮 JS 渲染 0 产出（未达降级线）。airbnb Skipper 条目台账旧记录 URL 截断（80 字符）致规范化去重未命中，本轮未重复入账；该截断为历史轮次遗留，仅 15 条旧条目受影响。
- dedup 口径：HN 抓取 link 与已发布事件 URL 同址者（WSJ/NYT/CBS/blog.google/github repo/maya/pietromiotti/9to5mac/dotnet 10 条）作为对应事件 primary/secondary 入账，另收 8 条 HN 讨论帖作 secondary；twitter watcherguru 推文（Nvidia 罢免 126 分）为单源转述排除，事件以 WSJ 一手收录。
- config/sources.json：无需改动（无来源失效、无降级/恢复触发、无新入口验证需求；HN 发现的 blog.google/github/aws/allthingsdistributed/pietromiotti.com/9to5mac.com/discuss.python.org/devblogs.microsoft.com 均为事件一手核验来源，按事件收录不动清单），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测（候选不纳入常规采集）。
- mistral：迁移入口 https://mistral.ai/rss.xml 连续第 10 轮正常；theinformation feed 入口连续第 7 轮正常。

## 2026-11-13（TECH-124）采集与维护

- 采集：25 个启用来源全部可达（HTTP 200），窗口 48h（起点 2026-11-13T00Z-48h）。入选 Top10：Nvidia CEO 交接（官方新闻室+SEC 8-K）、Gemini 4 Hydrogen（Google/DeepMind 官方）、SpaceX/Tesla 合并报道（Bloomberg 系）、Microsoft 365 宕机（官方状态）、Humble Bundle 2FA 回退（Kotaku/PC Gamer/Verge 实测）、Nebius 2027 资本开支（财报+TC）、Rust 1.100（官方）、Muse 代打电话（X 官宣+TC）、GitHub agent skills 指南（官方）、Shopify Cyber Chaos Monkey（官方）。
- 去重：Anthropic IPO 路演（TECH-118 已发布）、Fireworks/Notion 事件（TECH-118）、美联航禁令（TECH-121）、quepaxa、AlphaGenome 2 等均为已发布事件，跳过或并入；anthropic.com/news/claude-4 站点地图 lastmod 更新经核验为旧页编辑，评估排除。
- 异常记录：arXiv RSS（export.arxiv.org/rss/{cs.AI,cs.CL,cs.LG}）返回 200 但内容为 0 条空壳（892 字节，前一日 381 条）；http 列表页 400、https 列表页 200。按规则单次空窗不降级、不计失败，已记录复验计划。Hugging Face Daily Papers API 最新批次仍为 2026-11-10，窗口内 0 条。
- 清单维护：sierra 入口更新——原入口 https://sierra.ai/blog 为 JS 渲染页无机读日期；本轮验证官方 RSS https://sierra.ai/rss.xml 可达（200，146 条，含 pubDate，最新 2026-11-09），按 rules/collection.md 迁移入口至 feed，保留原地址记录。旧清单最后更新 2026-11-05（文件内 updated_at），字节备份 backup/sources-20261113.json（sha256 027d60bf22c0cdd5e2cf96af1ba54ba3f66e1e2b6949f791812337f988431984，与旧文件一致），同目录临时文件原子替换，新 sha256 fcf84fc9c5354d9ce097f2e9ce43d2e671a59ad1f6930d75bc911ccf6f801a98；已运行 validate.py --generate-md 重新生成只读展示版并全量校验通过。
- 健康台账：state/source-health.json 已更新为最新一轮 25 源证据（last_run 2026-11-13T00:18:29.510551+00:00）。

## 2026-11-14（TECH-127）采集与维护

- 采集：25 个启用来源全部可达（HTTP 200），窗口 48h（2026-11-12T00:00Z–2026-11-14T00:00Z）。入选 Top10：ChatGPT Wallet（OpenAI 官方）、Sierra Personal Agent Protocol 1.0（官方+规范站）、FAA 全国停飞（ATCSCC 通告+AP/NPR/Verge/TechCrunch）、Apache HTTP Server CVE-2026-119618（官方公告+Wiz，Anthropic OSS Scanner/Google Cloud VR 发现）、Apple Foundation Models 开放第三方服务端模型（开发者文档+11-13 报道）、Cloudflare Kitesurf 开源（官方+GitHub）、Edge0-145B 开源端侧模型（官方+HF 权重）、Brave Search API x402 智能体支付（官方）、LangChain $3B C 轮（官方博客+TC）、Blackwell 权重取证报告（报告+TC）。
- 去重：Nvidia 辞任（4007 分 HN 帖、petition、timeline、三段恋情后续）、M365 宕机后续（TECH-124 已发布）、Anthropic IPO 路演（TECH-118）、Gemini 4 Hydrogen（TECH-124）均判定已发布同事件跳过/并入；anthropic sitemap lastmod 变更（claude-text-watermark 原发 2026-08-14 等）核验为旧页编辑与批量再生，评估排除。
- 窗口判定：全部入选条目原发均在窗口内。Apple FM 条目页面本身不带日期（链接 WWDC26 章节），按诚实标注口径以 HN 首次大规模讨论（11-12T21:13Z，264 分）与 11-13 独立报道收录；Edge0-145B 官方博客无可见日期，以 HN 讨论（11-12T23:06Z，338 分）锚定。窗口外高分内容按纪律排除：Weight Space Misfolding（T3 单平台 128 分不达标）、Doomsday 1960、IceWM、Switcher 2004、vibes-dont-maintain（10-14）等旧文回热。
- 异常记录：arXiv 前三轮 export.arxiv.org/rss 空壳现象本轮复验——改用 https://rss.arxiv.org/rss/{cs.AI,cs.CL,cs.LG} 通道全部恢复（537/237/611 条），清单登记入口（list/recent 页）本就有效，不改清单，RSS 通道判定为镜像频道侧问题已自愈；hf_papers 默认接口仍停在上批（11-11），date 参数可查得 11-12（21 篇）/11-13（32 篇）批次，两批最高 upvotes（73/46/44）均未形成跨平台高热度，T3 按纪律 0 入选。a16z 连续多轮 JS 渲染无机读日期 0 产出（未达降级线）。vercel 窗口内 12 条均为 changelog/平台更新，按密度排除入账。
- 位次取舍记录：OpenAI 解散独立机器人团队（Fortune，OpenAI 确认，HN 137 分）与 Edge0-145B（338 分）同批竞争末位，按工程/落地相关性取 Edge0，robotics 判定位次不足入账；Claude 认证故障（约 2h，HN 482 分）与 TSMC 供应商侧员工数据泄露（SEC 6-K，HN 115 分）评估后位次不足排除；TI 付费墙线索（Grok 视频团队、ByteDance $400B 回购、白宫 AI 工作组）未独立核验维持排除。
- config/sources.json：无需改动（25 源全部可达，无来源失效、无降级/恢复触发、无新入口验证需求；HN 发现的 edge0.ai/huggingface.co/Edge0-AI/unemploymentlabs.com/npr.org/apnews.com/theverge.com/fortune.com/developer.apple.com/wiz.io/httpd.apache.org/github.com/apache/langchain.com/brave.com/status.claude.com 均为事件一手核验来源，按事件收录不动清单），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测（候选不纳入常规采集）。
- mistral：迁移入口 https://mistral.ai/rss.xml 连续第 11 轮正常；theinformation feed 入口连续第 8 轮正常；sierra feed 入口迁移后连续第 2 轮正常。
- 健康台账：state/source-health.json 已更新为最新一轮 25 源证据（last_run 2026-11-14T00:16:19.234190+00:00）。

## 2026-11-15（TECH-131）采集与维护

- 采集：25 个启用来源全部可达（HTTP 200），窗口 48h（2026-11-13T00:00Z–2026-11-15T00:00Z）。入选 Top10：Google Project Zero 披露政策改 Full 90→60→30（官方博客）、Lovable 应用大规模数据暴露审计（研究一手+Handelsblatt）、ggml v1.0.0 首个稳定版（GitHub 官方）、WSJ Nvidia 循环融资报道+复职请愿/投资人信（同事件合并条目）、Claude Meetings beta（官方）、NVIDIA 双 DGX Station 本地服务 GLM-5.3 教程（官方）、Tesla Cybercab 个人预订（X 官宣+多源报道）、Perplexity Decider v1.3 开源（官方）、台积电员工数据外泄 6-K（SEC EDGAR）、意大利 €805M 罚款 Meta（监管公告+多源报道）。
- 去重：FAA 停飞解除（HN 1636 分）判定 TECH-127 主事件同事件收尾排除；ChatGPT Wallet、Poppy 1.0、Kitesurf、GitHub 可用性报告等窗口内复现条目均去重跳过；Musk 请愿、投资人信并入 WSJ 循环融资条目作次级；Jensen 系回顾（TI 付费墙 2 条）排除。
- 窗口判定：入选条目原发均在窗口内（ggml release 11-13T08:34Z；台积电 6-K 签署 11-12、11-13 窗口内经 HN/媒体放大，按首次广泛传播口径收录并在简报内标注）。窗口外排除：PyPI 安全页面（原发 11-06）、Citizen Lab Webloc（原报告 11-12）、Weight Space Misfolding 等旧文回热。
- 位次取舍记录：T3 SO-Arena（HF 135 分）未达跨平台高热度门槛 0 入选；Citizen Lab/Bloomberg 广告 surveill（HN 143）、LinkedIn 假招聘（163）、bhyve 迁移 RFC（136）、Unsloth 量化（239）评估后位次不足；LLM Context 等窗口内无 T1 新公告。
- 异常记录：arXiv rss.arxiv.org 三分类再现空壳（892B/0 条）；cs.AI export 回退解析 537 条但 feed 无日期不可窗口过滤，cs.CL/cs.LG export 解析失败——两通道 HTTP 均可达判 ok 不降级，本轮不记 0 产出，下轮复验；hf_papers date=2026-11-15 请求 400（批次未出），非来源故障。
- config/sources.json：无需改动（25 源全部可达，无来源失效、无降级/恢复触发、无新入口验证需求；本轮新引用的 projectzero.google/crissyfield.de/ggml-org/claude.com/developer.nvidia.com/perplexity.ai/sec.gov EDGAR/cnbc 等均为事件一手核验来源，按事件收录不动清单），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测（候选不纳入常规采集）。候选转正评估：无（未出现已启用 T2 中 ≥3 条独立热点引用同一新来源）。
- mistral：迁移入口连续第 12 轮正常；theinformation feed 入口连续第 9 轮正常；sierra feed 入口迁移后连续第 3 轮正常。
- 健康台账：state/source-health.json 已更新为最新一轮 25 源证据（last_run 2026-11-15T00:13:16.648527+00:00）。
- 发布台账：state/daily-runs.json 新增 2026-11-15 条目（10 条，reports/digest-2026-11-15.md）；state/processed-urls.json 新增 published 31 条（10 事件，primary+secondary）、excluded 28 条。

## 2026-11-16（TECH-134）

- 采集：23 个启用来源全部可达（HTTP 200）。窗口 2026-11-14T00:00Z–2026-11-16T00:00Z（48h）；发布 9 个事件、简报 reports/digest-2026-11-16.md（items_published=9）。
- 健康与证据：各源窗口内计数与证据见 state/source-health.json（本轮覆盖）。全部来源状态 ok，无来源触发降级阈值。arXiv 三通道为周末空壳（skipDays Sat/Sun、lastBuildDate 11-15，rss 与 export 回退均无条目），属正常公告周期非探测失败，判 ok 不降级，下轮复验周一批次。
- 入口迁移跟踪：mistral（rss.xml）连续第 13 轮正常；sierra（rss.xml）连续第 4 轮正常；theinformation（/feed）连续第 10 轮正常；均无需再改动。
- 台账特例：spacex.com/launches/starship-flight-15 曾于 TECH-115（2026-11-10）以“任务预告”排除；同 URL 现为完成任务报告（11-14 首次塔架回收飞船，窗口内事件），该条原位更新为 published（event: starship-flight15-tower-catch），未新增重复 URL。Anthropic 路演公告已于 TECH-118 发布（anthropic-ipo-roadshow），本轮 IPO 定档事件（anthropic-ipo-ant-listing-nov19）以窗口内 CNBC/The Information 报道为主链，官方公告仅作背景引用。
- T3：arXiv 周末无批次；HF papers 11-14/11-15 批 0 篇（周末未出榜）、11-13 批最高 SO-Arena 137 分无跨平台高热度；按纪律 0 入选。
- 新来源评估：无。启用 T2 热点条目对站外站点引用计数：tomshardware 2 次（DRAM、氯气）、spaceflightnow 1 次，均未达“至少 3 条独立热点条目引用”门槛，不启动纳入评估；候选来源本轮未探测，维持待观察。
- config/sources.json：无需改动，未重写、未生成备份。

## 2026-11-17（TECH-137）

- 采集：25 个启用来源全部可达（HTTP 200）。窗口 2026-11-15T00:00Z–采集时刻（48h 锚定 11-15T00:00Z）；发布 10 个事件、简报 reports/digest-2026-11-17.md（items_published=10）。
- 入选 Top10：Qwen4-Max 发布（官方+多源，HN 853 分）、加州总检察长诉 OpenAI（oag.ca.gov 新闻稿+诉状+TC/TI）、BIS 远程访问算力出口管制 IFR（规则文本+TC/TI）、JPMorgan 软件缺陷波及全美银行与 Zelle（AP/CNBC/POLITICO）、OpenAI 嵌入式评估四机构协议+曾探索 50 亿美元收购 Goodfire（官方+TI/CNBC）、OpenAI 医疗计算机使用智能体（官方+HLTH26 报道）、uBlock Origin 元素选择器 UXSS（研究者披露+GHSA-cmqw-9r2w-6wv2）、FBI Artex AI 攻击工具通告（ic3.gov 11-13+TC 11-16 首次广泛报道）、Windows 11 编码智能体使用遥测逆向发现（研究者+HN 196）、OPTIMJACK Optimizely 标签层投毒（研究者披露+HN 185/219 评论）。
- 去重：Nvidia CEO 危机全部后续（Trump 表态、复职磋商、社论、财报前瞻）、Anthropic IPO 前瞻、M365 宕机根因披露（The Register，7 月缺陷）、Vulcan/SpaceX/Starship 转述、Bharat Semi 等 TECH-134 已发布事件判定同事件排除；Anthropic 站点地图 11-16 lastmod 批量再生 8 条经交叉核验为旧页（singapore/TECH-23、stubbs/TECH-58、public-benefit-fund/TECH-46 已处理；frontier-academy 原发 2026-10-02 经 CNBC/BI 报道核验），评估排除并入账。
- 窗口判定：入选条目原发均在窗口内（ic3.gov 通告 11-13 早于窗口起点，按 TC 11-16 首次广泛传播口径收录并在简报内标注，沿用 TSMC 6-K 先例）；xenaproject（11-12）、archive.org Salon（11-12）为窗口外旧文回热排除。
- 位次取舍记录：OpenAI 儿童安全工具（官方+HN 228 评论）与学术计划扩容（官方）评估后位次不足排除；TokenEconomizer（T1）、CMU YouTube（667）、Amazon deals 调查（835）等未入 Top10；"AI 生成代码应开源"观点文（HN 1261，窗口内最高分）判定为观点文章非新闻事件排除。
- T3：arXiv rss 三通道 200 且有条目（cs.AI 276/cs.CL 117/cs.LG 291，按条目 pubDate 落窗口内），无跨平台高热度论文；hf_papers 11-16 批 39 篇最高 107 upvotes 无跨平台讨论、11-14/15 批未出榜、11-17 批 400（未发布非故障）；T3 按纪律 0 入选。
- 新来源评估：无。启用 T2 热点条目对站外站点引用计数：iter.ca 1 次、xusheng.dev 1 次、amirulcyber 1 次、oag.ca.gov 1 次、ic3.gov 1 次，均未达"至少 3 条独立热点条目引用"门槛，不启动纳入评估；候选来源本轮未探测，维持待观察。
- config/sources.json：无需改动（25 源全部可达，无来源失效、无降级/恢复触发、无新入口验证需求；本轮引用的 oag.ca.gov/bis.gov/ic3.gov/qwen.ai/iter.ca/xusheng.dev/amirulcyber.com/goodfire.com/transluce.org/fiercehealthcare.com/alibabacloud.com 等均为事件一手核验来源，按事件收录不动清单），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测（候选不纳入常规采集）。
- 入口迁移跟踪：mistral（rss.xml）连续第 14 轮正常；sierra（rss.xml）连续第 5 轮正常；theinformation（/feed）连续第 11 轮正常；均无需再改动。
- 发布台账：state/daily-runs.json 新增 2026-11-17 条目（10 条，reports/digest-2026-11-17.md）；state/processed-urls.json 新增 published 35 条（10 事件，primary+secondary）、excluded 69 条。
- 健康台账：state/source-health.json 已更新为最新一轮 25 源证据（last_run 2026-11-17T01:45:39.320286+00:00）。

## 2026-11-18（TECH-140）

- 采集：25 个启用来源中 24 个可达（HTTP 200），msresearch feed 本轮超时+重试 504（连续失败第 1 轮，未达降级线）。窗口 2026-11-16T00:00Z–采集时刻（48h）；发布 10 个事件、简报 reports/digest-2026-11-18.md（items_published=10）。
- 入选 Top10：OpenAI GPT-6.2 Astra/Sol（官方+系统卡+AA，HN 1031 分）、Nvidia Q3 FY27 财报+董事会拒绝黄仁勋回归+WSJ 报道 SEC 调查（新闻室+Verge 电话会发言+8-K 背景）、Java4Shell CVE-2026-114938（Calif 披露+OpenJDK 公告+Oracle 补丁）、NSANet 中断（CNN+NSA 声明+DNI 归因 PHP 补丁）、Optimizely projectJS 注入后续（Report URI：178 组织、Coruna/DarkSword iOS 利用套件）、Claude Code 验证方法论（claude.dev）、GitHub Agent Host Protocol（官方）、微软 Ignite MAI Code 2 等七款模型（官方）、Quad9 撤出法国（Cloudflare 官方）、Netflix AI Discover 智能体编排层（官方）。
- 去重：Nvidia 辞任（TECH-124 nvidia-ceo-transition）与循环融资（TECH-131）、Anthropic IPO 路演/定档（TECH-118/134）判定已发布事件——本轮仅收录窗口内新事实（财报+拒绝回归+SEC 调查+监督委员会），IPO 持股披露（Amazon 14.7%/Google 13.7%、$26B 私募配售、~$1.5T 预期估值）为同一 IPO 事件后续排除；M365 宕机根因（TECH-124 已发布）为后续排除；Anthropic sitemap 窗口内 13 条 lastmod 经核验：formal-verification 原发 10-22、safety-evaluations 原发 11-13（均窗口外），RSP 页无版本变更，其余客户故事/条款页排除。
- 窗口判定：全部入选条目原发均在窗口内（ic3.gov 类首次广泛传播先例本轮无涉及；nsa.gov PHP 通告为 10 月背景引用非入选事实主链）。
- 位次取舍记录：Apple 服务故障（HN 608，内部更新致故障数小时恢复）与 NSANet 条目主题重叠位次不足；BugMeNot 关闭（708）、CMU YouTube（2273）、Amazon deals（952）非工程/AI 行业新闻；Microsoft 邮件故障根因（437）、美联航故障（255）位次不足；OpenAI Sales/Law/Chile/NATO、Gemini 保留期 72h→2 月、军事目标识别越狱研究、Isomorphic $5B 等评估排除；"AI 生成代码应开源"类观点文与 harnesseval 评测博文按非新闻事件排除。
- T3：arXiv rss 三通道 200 且有条目（cs.AI 717/cs.CL 353/cs.LG 774，按条目 pubDate 落窗口内），无跨平台高热度论文；hf_papers 11-16 批 40 篇最高 124 upvotes、11-17 批 40 篇最高 85（Sage S2.1 Flash）/72（K2-Horizon）无跨平台讨论，11-18 批 400（未发布非故障）；T3 按纪律 0 入选。
- 新来源评估：无。启用 T2 热点条目对站外站点引用计数：calif.io 2 次、blog.report-uri.com 1 次、claude.dev 1 次、microsoft.ai 1 次、nvidianews 2 次、cnn.com 1 次，均未达"至少 3 条独立热点条目引用"门槛，不启动纳入评估；候选来源本轮未探测，维持待观察。
- config/sources.json：无需改动（24/25 源可达，无来源失效、无降级/恢复触发、无新入口验证需求；本轮引用的 nvidianews.nvidia.com/theverge.com/bloomberglaw.com/calif.io/openjdk.org/oracle.com/aikido.dev/cnn.com/nsa.gov/blog.report-uri.com/claude.dev/microsoft.ai/netflixtechblog.com 等均为事件一手核验来源，按事件收录不动清单），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测（候选不纳入常规采集）。
- 入口迁移跟踪：mistral（rss.xml）连续第 15 轮正常；sierra（rss.xml）连续第 6 轮正常；theinformation（/feed）连续第 12 轮正常；均无需再改动。msresearch 连续失败第 1 轮（超时+504），下轮复验。
- 发布台账：state/daily-runs.json 新增 2026-11-18 条目（10 条，reports/digest-2026-11-18.md）；state/processed-urls.json 新增 published 32 条（10 事件，primary+secondary）、excluded 39 条。
- 健康台账：state/source-health.json 已更新为最新一轮 25 源证据（last_run 2026-11-18T00:14:31.391035+00:00）。

## 2026-11-19（TECH-143）

- 采集：25 个启用来源全部尝试，24 个可达（HTTP 200），msresearch feed 两轮 HTTP 504（Azure Application Gateway 上游超时，连续失败第 2 轮，未达降级线）。窗口 2026-11-17T00:00Z 起约 48 小时；窗口内候选 1,056 条（arXiv 921、HN 73、TechCrunch 20、The Information 20、OpenAI 12 等）；发布 10 个事件、简报 reports/digest-2026-11-19.md（items_published=10）。
- 入选 Top10：NGINX HTTP/2 未认证 RCE 双漏洞 CVE-2026-123633/CVE-2026-123007（Wiz+四机构独立发现、F5 协调披露，HN 1065 分）、Anthropic IPO 定价 $83 高于区间/估值 $1.5T/11-19 挂牌 ANT（官方+The Information+TechCrunch）、MisAnthropic Statement（CAIS/FLI 等 80–92 人联名）、Gemini 4 Neon（官方，AA 智能指数 61 第 3）、Genie 4 世界模型上线（官方）、OpenAI 芯片设计结果 Jalapeño 硅验证/AMD +14% PPA/GPT-Synopsys（官方+投资者公告）、微软 ONNX Runtime 等 4 仓库 GitHub 404（HN 450 分+onnx#8842+多方，官方无解释）、AI Overviews 冲击独立站（All About Berlin 流量 -70~75% + 随机实验 40% 背景）、微软-字节 $500M Azure/OpenAI 谈判（The Information）、Cloudflare Clairic/Clairic-flash 开放权重（官方）。
- 去重与窗口判定：Nvidia 治理动荡全部后续（全员大会、SEC 未备案、Musk/Nadella 表态、China 退出、FT 停披新加坡）判定 TECH-140 已发布事件链排除；Quad9 评论文、Apple 故障（TECH-140 已排除）、Java4Shell WAF 防护（TECH-140 事件后续）同事件排除；Anthropic sitemap distinct lastmod 4 条经核验：IPO 为新事件，cyber-verification 原发 10-06、safety-evaluations 原发 11-13、formal-verification 原发 10-22 均窗口外，17:12 批量再生 lastmod 判定旧页；入选条目原发均在窗口内（death-by-ai 原文页无日期，以 HN 11-18 06:47Z 为准并在简报标注；revscope 原发 11-09 仅作背景 secondary 入账）。
- 位次取舍记录：Palo Alto $4.5B 收购 Applied Compute、Sierra $30B 融资、Tencent 芯片规则表态、Meta 暂停股票计划、Phrack 73（459）、jQuery 4.1.0、Solid 2.0、Deutsche Bank 调查（524，领域不符）、OpenAI silent-consensus（观点文）等评估排除；Tencent Hy4 Flash 因页面 JS 空壳无法核验排除。
- T3：arXiv 三通道 200 且有条目（cs.AI 401/cs.CL 162/cs.LG 358），无跨平台高热度论文；hf_papers 默认批次不含窗口内条目，供给充足未逐日补查；Energy-Based Reasoners/DaisyRose-27B 单平台热度不足排除；T3 按纪律 0 入选。
- 新来源评估：无。启用 T2 热点条目对站外站点引用计数：wiz.io 1、nicolasbouliane.com 1、stackfutures 1、codingislove 1、kernel.dev 1、insidedb 1，均未达"至少 3 条独立热点条目引用"门槛，不启动纳入评估；候选来源本轮未探测，维持待观察。
- config/sources.json：无需改动（24/25 源可达，无来源失效、无降级/恢复触发、无新入口验证需求；本轮引用的 businesswire.com/futureoflife.org/gizmodo.com/wiz.io/blog.google.com/investor.synopsys.com/github.com/onnx.github issues/nicolasbouliane.com/revscope.co/techcrunch.com/stackfutures.com/codingislove.com/theinformation.com 等均为事件一手核验来源，按事件收录不动清单），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测。msresearch 连续失败第 2 轮（两轮 504），下轮复验；若第 3 轮真实探测仍失败且替代入口验证失败，按规则降为待观察。
- 入口迁移跟踪：mistral（rss.xml）连续第 16 轮正常；sierra（rss.xml）连续第 7 轮正常；theinformation（/feed，Atom）连续第 13 轮正常；均无需再改动。
- 发布台账：state/daily-runs.json 新增 2026-11-19 条目（10 条，reports/digest-2026-11-19.md）；state/processed-urls.json 新增 published 29 条（10 事件，primary+secondary）+ excluded 36 条（3 条与既有台账重复跳过）。
- 健康台账：state/source-health.json 已更新为最新一轮 25 源证据（last_run 2026-11-19T00:38+00:00 前后）。

## 2026-11-20（TECH-146）

- 采集：25 个启用来源全部可达（HTTP 200），msresearch feed 本轮真实探测成功（feed 200 可解析 10 条，窗口内 0 条），连续失败计数清零恢复。窗口 2026-11-18T00:00Z–采集时刻（48h）；窗口内候选约 1,545 条（arXiv 866、HN 73、TechCrunch 20、The Information 20、Vercel 10、OpenAI 11 等）；发布 10 个事件、简报 reports/digest-2026-11-20.md（items_published=10，published 台账 27 条）。
- 入选 Top10：Anthropic IPO 首日（开盘 $111.50/盘中 $2.01T/收盘 $97.17 +17%，史上最大 IPO $81.3B，TC 估算 $156B 慈善流向）、Claude 解决两个黑洞物理开放问题（官方研究页+预印本+Lean 验证+HN 347）、Gemini macOS computer use（官方博客+TC/9to5Google）、OpenAI Performance Factory（官方，1,700+ 调查/600+ 根因）、英国 IPT 裁决政府必须承认 Apple TCN（裁定+Reuters+macanorak，HN 465）、欧盟委员会 Matrix 4 万员工（Element 官方 11-19，HN 648）、Ruby2Shell CVE-2026-132825（Veria Labs+ruby-lang 公告，HN 378）、Stripe Treasury agent 写入权限（官方）、Vercel Board 多 agent 协调原语（官方）、Meta Muse Charm $300（TI+TC）。
- 去重与窗口判定：Anthropic IPO 定价（TECH-143 已发布）的首日交易为同事件链新事实，按 Nvidia 财报先例以"首日表现+慈善结构估算"新事件收录；Nvidia 治理动荡全部后续（Jensen 时间线、Musk/Nadella 表态、临时 CEO 全员会、SEC 未备案）判定已发布事件链排除；BIS 出口管制链（阿里 CEO 表态、Moonshot 弃约、商务部 H200）判定 TECH-137 事件链排除；Java4Shell 9 月报告（HN 346）为 TECH-140 事件后续；Quad9 评论文（678）为 TECH-140 事件评论；Anthropic research 17:12 批量再生 lastmod 7 条经核验均为旧页，formal-verification 原发 10-22 窗口外；claude-black-hole-physics 原发时间以页面 lastmod（11-18 21:42Z）+HN 同日讨论为口径，原 excluded 台账条目原位更新为 published（该事件首次具备跨平台热度）；Garage Door Spam（HN 722）为窗口外旧文回热排除。
- 位次取舍记录：Nadella 6 万买断访谈解释（DealBook，买断主体为 10 月窗口外事件）与微软表态类 3 条、PHP 8.6（269）、"Fuck Your AI Safeguards"（457，观点文）、"We need smart people"（773，观点文）、15M web servers（375，技术博客）、SSD 价格预测（295）、Codeberg 中断（319，瞬时故障）、KPMG 审计（TECH-143 已排除）等评估后未入 Top10；Cloudflare 中期选举流量报告位次不足；Visa/MC/JPM 数据泄露（25 分）发展早期单源排除。
- T3：arXiv 三通道 200 且有条目（cs.AI 362/cs.CL 134/cs.LG 370，11-19 批），无跨平台高热度论文；hf_papers 默认批次 50 条仅 AVTR 落窗口、无跨平台讨论；Energy-Based Reasoners/DaisyRose-27B 维持单平台热度不足排除；T3 按纪律 0 入选。
- 新来源评估：无。启用 T2 热点条目对站外站点引用计数：verialabs.com 1、macanorak.com 1、hexagonmath.org 1、apnews/cnbc（事件一手核验）均未达"至少 3 条独立热点条目引用"门槛，不启动纳入评估；候选来源本轮未探测，维持待观察。
- config/sources.json：无需改动（25 源全部可达，无来源失效、无降级/恢复触发、无新入口验证需求），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测。msresearch 恢复正常，下轮常规复验。
- 入口迁移跟踪：mistral（rss.xml）连续第 17 轮正常；sierra（rss.xml）连续第 8 轮正常；theinformation（/feed，Atom）连续第 14 轮正常；均无需再改动。
- 采集特例：Stripe RSS 的 <link> 字段以截断形态输出（.../move-f），已按页面实测完整 URL（.../move-funds）入账；OpenAI RSS 间歇性返回空解析结果，经落盘文件重解析稳定（1417 条），属解析层而非源故障。
- 发布台账：state/daily-runs.json 新增 2026-11-20 条目（10 条，reports/digest-2026-11-20.md）；state/processed-urls.json 新增 published 26 条（10 事件 primary+secondary，另 1 条 claude-black-hole-physics 原位 excluded→published）+ excluded 84 条（5 条与既有台账重复跳过）。
- 健康台账：state/source-health.json 已更新为最新一轮 25 源证据（last_run 2026-11-20T00:35Z 前后）。

## 2026-11-21（TECH-149）

- 采集：25 个启用来源全部可达（HTTP 200）。窗口 2026-11-19T00:00Z–采集时刻（48h）；窗口内候选约 1,480 条（arXiv 920、HN 80、TechCrunch 19、The Information 20、OpenAI 8、Vercel 7 等）；发布 9 个事件、简报 reports/digest-2026-11-21.md（items_published=9，不足不凑数）。openai/sierra/netflix/airbnb 四个 feed 内联解析间歇性空结果，落盘文件重解析全部正常（1,421/148/10/10 条），与 TECH-146 口径一致属解析层非源故障。
- 入选 9 条：Anthropic 数学家 Alpöge 借模型宣布黎曼猜想可编译 Lean 证明（1740 万行，MIT Sutherland 等确认可编译；同日 Masullo 全人工 GRH 稿、Buckmaster Navier-Stokes 证明、DeepMind math-horizon 仓库；Aaronson 评述；HN 2284）、phpAfterShell CVE-2026-126714 + PHP 11-19 五版本修复 17 漏洞（depthfirst 披露 + PHP 官方 GHSA + CF WAF）、Thinking Machines Inkling 2 Mini 开源（环形 transformer 26.4B/3.4B、NVFP4、~20GB 本地可跑 + varloop 研究模型，HN 559）、Apple 自研电脑操作 agent 曝光 + macOS 27.3 收紧第三方 agent 权限（Bloomberg/TI/TC）、Meta Muse 串话与隐私暴露（Reuters 调查 11-18 原发早于窗口 6 小时，按 TC 11-19 广泛传播口径收录并标注）、CrowdStrike 谈判收购 Zscaler（Bloomberg 首报 + CNBC/Reuters 多源，或约 $26.5B）、OpenAI 对抗性蒸馏防御（GPT-6.2 Astra ASR 54.0%→0.2%）、Anthropic IPO 收官（绿鞋行使回落 + 实际入账 $104.8B + $1.05–1.08T 基础设施承诺）、OpenAI MedChemBench（99 题药物化学基准）。
- 去重与窗口判定：nginx2root（CF 11-20 深度解析）判定 TECH-143 已发布 11-18 F5 披露事件链排除；ruby2shell WAF 防护与 midterm 流量报告判定 TECH-146 已发布/已排除；Nvidia SEC 会计调查（HN 199）判定 TECH-140 已发布 SEC 调查事件链后续排除（$2.5T 跌势为市场延续）；Nadella 买断访谈、Stripe Treasury、GitHub 社论文、Gemini Mac、Muse Charm、Performance Factory 等均判定已发布/已排除重复出现；Apple agent TI 简报与 Muse TC 报道原 TECH-146 excluded（单一付费源/单一转述待核验）本轮获 Bloomberg/Reuters 多源证实，按 claude-black-hole-physics 先例原位转 published。
- 位次取舍记录：METR 周长任务报告（TI 11-20）单一付费源无法核验（metr.org 博客索引无对应新发布）排除；SpaceX $32B 债务/Alphabet 能力债务/Bending Spoons 领域不符；Daniel Ek 聚变、太空芯片融资、AI 家居六件套、Everful 融资等位次不足；DreamCoder（70）/OpenComputer（50）/github deleted me（37）非行业新闻事件；"Nasdaq erases all 2026 gains" 大盘行情领域不符。
- T3：arXiv 三通道 200 且有条目（cs.AI 400/cs.CL 161/cs.LG 359，11-20 批），无跨平台高热度论文；hf_papers 默认批次 50 条无窗口内条目；Hungry Butler Effect（HN 8）单平台低热度；T3 按纪律 0 入选。
- 新来源评估：无。启用 T2 热点条目对站外站点引用计数：alpo.ge 1、depthfirst.com 1、thinkingmachines.ai 1、scottaaronson.blog 1、math216.wordpress.com 1，均未达"至少 3 条独立热点条目引用"门槛，不启动纳入评估；候选来源本轮未探测，维持待观察。
- config/sources.json：无需改动（25 源全部可达，无来源失效、无降级/恢复触发、无新入口验证需求；本轮引用的 alpo.ge/github.com/CocoSgt/math216.wordpress.com/depthfirst.com/php-src GHSA/thinkingmachines.ai/bloomberg.com/cnbc.com/reuters.com/metror 相关核验页等均为事件一手核验来源，按事件收录不动清单），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测。msresearch 恢复后连续第 2 轮正常。
- 入口迁移跟踪：mistral（rss.xml）连续第 18 轮正常；sierra（rss.xml）连续第 9 轮正常；theinformation（/feed，Atom）连续第 15 轮正常；均无需再改动。
- 采集特例：openai/sierra/netflix/airbnb 四 feed 内联解析空结果落盘复解析解决；Stripe/Anthropic 页面无新增特例。
- 发布台账：state/daily-runs.json 新增 2026-11-21 条目（9 条，reports/digest-2026-11-21.md）；state/processed-urls.json 新增 published 31 条（9 事件 primary+secondary）+ excluded 1 条，另 2 条原 excluded（TECH-146 单源待核验）原位转 published（apple TI / muse TC）。
- 健康台账：state/source-health.json 已更新为最新一轮 25 源证据（last_run 2026-11-21T00:52Z）。

## 2026-11-22（TECH-153）

- 采集：25 个启用来源全部可达（HTTP 200）。窗口 2026-11-20T00:00Z–采集时刻（48h）；窗口内候选约 1,600 条（HN 70、TechCrunch 11、The Information 13、OpenAI 3、Cloudflare 3、Vercel 2 等）；arXiv cs.AI/cs.CL 为周末合法空批（feed skipDays Saturday/Sunday，属正常排程非故障），cs.LG 仍为 11-20 批与 TECH-149 同批；hf_papers 默认批次 50 条无窗口内条目；发布 10 个事件、简报 reports/digest-2026-11-22.md（items_published=10）。
- 入选 Top10：Lean/Mathlib 社区联合认证黎曼猜想 Lean 证明命题与证明均正确 + Terry Tao 梳理同波 Euler/Navier-Stokes 爆破证明（11-21 官方声明，HN 779）、Signal 限制 iOS 27/Android 内置 AI 智能体读取屏幕数据（官方博客 11-20 + TC 11-21，HN 570）、PostgreSQL 19 正式发布（官方 11-19 + HN 11-20 391）、FT 报道 Amazon 逼近 $7.5B 收购 Decart（FT 11-21 + Calcalist/Globes/SA）、Oracle 官宣 OpenAI 合同资金全部到位（官方声明 11-20 + Reuters，盘后 +3.3%）、The Information 报道孙正义曾探讨 $1T 收购 SK Hynix（TI 11-21 + CNA/Yonhap/ET 多家）、Architect Labs Frostbite AI 端到端设计 CPU（博客 11-18 + HN 11-20 667 + 11-21 多家第三方报道）、GrapheneOS 指控 Google 推动 OEM 抵制 bootloader 解锁（官方帖 11-19 20:40Z + HN 502）、GPGME 2.3.1 修复 CVE-2026-129975 critical 双重释放（官方公告 11-20 + HN 224）、arXiv 2611.21885 自改权重论文（v1 11-16 + HN 478，T3 高热度）。
- 去重与窗口判定：Anthropic ipo-close/research formal-verification、OpenAI distillation/medchembench/hebbia、Cloudflare 三篇 WAF/nginx2root、vercel changelog 等均为已发布/已排除条目重复出现维持排除；OpenSSL EVP_EncodeBlock（CVE-2026-121481，PR 11-10 开启、advisory pending，HN 368/346）判定原发窗口外回热、无新事实排除（Garage Door Spam 先例）；Nvidia 事件链 5 条（TC 双篇、TI Can Jensen Return、Economist、SEC accounting）判定 TECH-140 已发布事件链排除；Anthropic IPO 特稿 3 条判定已发布事件链排除；Nasdaq 大盘行情 3 条沿用"行情领域不符"先例排除；tao HN 50578358 原位 excluded→published（TECH-149 曾以位次排除，本轮 Tao 博文为事件 1 一手链接）；TI RH 简报已在 TECH-149 台账 published，不重复入账；Inkling 5.4GB 量化实现（322）判定 TECH-149 事件链社区后续排除。
- 窗口外原发收录标注（Muse/claude-black-hole 先例）：PostgreSQL 19（官方 11-19，早于窗口起点约 5–11h）、GrapheneOS 帖（11-19T20:40Z，早 3.3h）、Frostbite（11-18，早约 1 天）、自改权重论文（v1 11-16/v2 11-18，早约 2 天）、Calcalist（11-18）/Globes（11-19）——均以窗口内首发大规模传播或官方跟进为口径收录并在简报与台账标注原发时间。
- 位次取舍记录：FFmpeg 9.1 "Gauss"（官方 11-20，HN 305/36）列第 11 位排除；FBI 刑事数据库疑遭入侵（BBC，HN 167/82）与 Simple Bench Astra/Sol 表现（158/155）位次不足；METR 周长任务报告（TI 11-20）仍单一付费源无法核验（metr.org 更新索引无对应发布）沿用排除；UN 自主武器谈判破裂（Guardian，采集前 14 分钟 13 分/0 评）发展早期热度不足排除；Framework 投诉（822）、Ask HN 求职（592）、Nasdaq（493）、Slopstrap（651）、旧文回热（kottke 2017/carnival 2019/Clojure 2017/GIMP 11-16）等按类别排除。
- T3：arXiv 三通道 200（cs.AI/cs.CL 周末空批、cs.LG 同批 359 条），hf_papers 50 条无窗口内条目；自改权重论文（2611.21885）以"高热度或广泛讨论"纪律入选（HN 478/141，原发时间已在台账标注）；T3 其余 0 入选。
- 新来源评估：无。启用 T2 热点条目对站外站点引用计数：architectlabs.com 1、oracle.com 1、calcalistech/globes 1（事件一手核验）、leanprover-community.github.io 1、math.mit.edu 1、terrytao.wordpress.com 1、grapheneos.social 1、traictory/notebookcheck 1，均未达"至少 3 条独立热点条目引用"门槛，不启动纳入评估；候选来源本轮未探测，维持待观察。
- config/sources.json：无需改动（25 源全部可达，无来源失效、无降级/恢复触发、无新入口验证需求），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测。msresearch 恢复后连续第 3 轮正常。
- 入口迁移跟踪：mistral（rss.xml）连续第 19 轮正常；sierra（rss.xml）连续第 10 轮正常；theinformation（/feed，Atom）连续第 16 轮正常；均无需再改动。
- 采集特例：arXiv cs.AI/cs.CL 周末空批为 skipDays 正常排程（与往年周末一致），不计为采集失败；本轮各 RSS 内联解析全部正常，无落盘复解析需求；meta_ai/scale/cursor/a16z 四个 HTML 源逐条核验最新条目日期（11-09/11-17/11-13/11-18），均无窗口内条目。
- 发布台账：state/daily-runs.json 新增 2026-11-22 条目（10 条，reports/digest-2026-11-22.md）；state/processed-urls.json 新增 published 30 条（10 事件 primary+secondary）+ excluded 58 条，另 1 条原 excluded（tao HN 50578358）原位转 published。
- 健康台账：state/source-health.json 已更新为最新一轮 25 源证据（last_run 2026-11-22T00:05Z）。

## 2026-11-23（TECH-156）

- 采集：25 个启用来源全部可达（HTTP 200）。窗口 2026-11-21T00:00Z–采集时刻（48h，周日窗口）；窗口内候选约 90 条（HN points>120 35 + 首页 30 并集约 45、TechCrunch 6、The Information 9、OpenAI 1，其余 T1 源 0）；arXiv cs.AI/cs.CL/cs.LG 周末合法空批（feed skipDays，lastBuildDate 11-22 05:00Z，属正常排程非故障；周一 01:00Z 批次在 08:00 北京采集时尚未发布）；hf_papers 默认批次 50 条无窗口内条目；发布 7 个事件、简报 reports/digest-2026-11-23.md（items_published=7，不足不凑数）。
- 入选 7 条：OpenAI 首席科学家 Jakub Pachocki 发布《Perplexity and Intelligence》提议以困惑度作为行业"共同限制"度量基准并首次公开内部预训练损失曲线（官方 11-22，HN 451/304，TC+TI 跟进，Altman 背书）、Better Data Center Project 测算 Anthropic 2028 年电力 87% 燃气+11% 煤炭（11-16 原发按 HN 11-22 854/865 传播口径收录并标注）、Dragos 200 万金丝雀提示词实测推理供应链泄露+OpenRouter 下架 3 家/撤 125 ZDR 端点（Dragos 11-19 + OpenRouter 11-22 278/95 + Together/Novita/Phala/Atlas 公告）、Ghostscript Upload2Shell CVE-2026-125396 全量披露（pwn.ai 索引 11-18 + HN 11-21 151/77；殃及 Google/Debian 13 CUPS/Roundcube/WordPress/Wikimedia 等）、FBI NCIC 疑似入侵升级（BBC 11-21 首报原位转 published：11-22 更新增特朗普表态 + NBC 报 USDA 疑似攻击）、C++26 技术工作二次完成（Herb Sutter 11-21，contracts 92.5% 留任、二次 DIS 投票在即）、Backblaze 隐私政策 12-1 生效修订引发用户担忧（政策页原位转 published + Neowin 11-21 + HN 双串 252/93 与 141/58）。
- 去重与窗口判定：Lean RH（HN 1209）、MIT GRH 文件、GPGME（264）均为 TECH-153 已发布事件重复排除；Inkling 教程（140）与 Inkling-2-Mini 5.4GB（580）判定 TECH-149 事件链后续排除；Nvidia 事件链 2 条（TC "A tale of two Nvidias"、Economist Jensen）判定 TECH-140 已发布事件链排除；Simple Bench（HN 50588916 181/167）维持 TECH-153 排除（自发布榜单、Astra/Sol 版本归属单源无法核验）；Pandex 维持 TECH-153 排除（同串 139/33 无新增事实）；Open Social Web Alliance（HN 210/206）经核验为 2026-07-09 柏林已发布联盟的英文页回热（SZ/Cathleen Berger/Anna Lührmann 交叉验证），按旧文回热先例排除。
- 位次取舍记录：Toyota/Nissan/Honda 零部件标准化（HN 1172/670）领域不符排除（Deutsche Bank 先例）；O'Reilly "What Happened to Silicon Valley"（351/195）与 Noema "Mythology of Conscious AI"（165/463）观点文排除；显示器降速（682/313）、铅叠氮化物（697/425）、GTA6 鸟类志/Leonida 移植/Subagent 游戏/Sandwich 仿真等非行业事件排除；Delta 亚特兰大自动化系统故障（NYT 83/33）付费墙单航司瞬时故障排除；TI Amazon 数据中心长线/Apple 搜索广告两篇付费单源分析（METR 先例）排除；TC 数据中心反弹分析文作为事件 2 背景材料不独立入选。
- T3：arXiv 三通道 200（周末空批 skipDays 正常排程）；hf_papers 50 条无窗口内条目、无跨平台讨论；T3 按纪律 0 入选。
- 新来源评估：无。启用 T2 热点条目对站外站点引用计数：betterdatacenterproject.com 1、dragos.com 1、openrouter.ai（博客公告非清单来源）1、pwn.ai 1、herbsutter.com 1、osw-alliance.net 1（已排除）、bbc.com/neowin.net 1（事件一手核验），均未达"至少 3 条独立热点条目引用"门槛，不启动纳入评估；候选来源本轮未探测，维持待观察。
- config/sources.json：无需改动（25 源全部可达，无来源失效、无降级/恢复触发、无新入口验证需求；本轮引用的 betterdatacenterproject.com/dragos.com/openrouter.ai/pwn.ai/herbsutter.com/bbc.com/neowin.net 等均为事件一手核验来源，按事件收录不动清单），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测。msresearch 恢复后连续第 4 轮正常。
- 入口迁移跟踪：mistral（rss.xml）连续第 20 轮正常；sierra（rss.xml）连续第 11 轮正常；theinformation（/feed，Atom）连续第 17 轮正常；均无需再改动。
- 采集特例：deepmind feed 首轮 curl 未带 --compressed 收到 gzip/brotli 压缩体致解析失败，--compressed 复取后解析正常（采集脚本层非源故障）；openai feed 条目 pubDate 为 11-22T00:00:00GMT 整点占位口径，以 feed+HN/TC/TI 交叉定日；本轮其余 RSS 内联解析全部正常。周日 08:00（00:00Z）采集时 arXiv 周一 01:00Z 公告批次尚未发布，属调度时序正常现象。
- 发布台账：state/daily-runs.json 新增 2026-11-23 条目（7 条，reports/digest-2026-11-23.md）；state/processed-urls.json 新增 published 23 条（7 事件 primary+secondary）+ excluded 32 条，另 2 条原 excluded（BBC NCIC、Backblaze 政策页）原位转 published（新事实升级先例），11 条本轮排除项与既有台账重复按原位复评口径处理。
- 健康台账：state/source-health.json 已更新为最新一轮 25 源证据（last_run 2026-11-23T00:55Z）。

## 2026-11-24（TECH-159）

- 采集：25 个启用来源全部可达（HTTP 200）。窗口 2026-11-22T00:00Z–采集时刻（48h，周一窗口）；窗口内候选约 240 条（HN points>120 49、TechCrunch 16、The Information 20、OpenAI 4、Vercel 6、arXiv 三通道周一正常批次 351/142/304，其余 T1 源 0）；hf_papers 默认批次 50 条无窗口内条目；发布 10 个事件、简报 reports/digest-2026-11-24.md（items_published=10）。
- 入选 Top10：NVIDIA 董事会全票恢复黄仁勋 CEO 职务（官方新闻稿 11-23 + HN 1943/3034 与 1700/4 + CNBC/TC/TI，并入 Megaspeed 黑名单、参议院听证、特朗普介入，新设国家安全与出口控制委员会）、z.ai GLM-5.4 首个 Loop Transformer 旗舰（官方博客 11-23，HN 1025/334，750B 28层×2迭代，广义编码，权重待安全加固后开源）、Anthropic Claude Ship 智能体代码审批（官方公告+文档 11-23 + TC 22:05Z，PR Steward/Claude Approvals beta）、Anthropic formal-math VP≠VNP（GitHub 合入 11-23T21:43Z + TI 15:01Z + HN 161/114，Claude 发现、论文与 Lean 形式化均 AI 撰写，nanoda 独立内核复核，同仓 eth 声称反驳 ETH）、OpenAI+Cisco 开源 Shirudo eBPF 在线防护（官方 11-23T21:20Z + Isovalent/GitHub，Codex 生成护盾拦 Java4Shell 无需重启）、DeepMind Gemini 4 智能体团队+Lean 改进量子算法（官方 11-23T16:59Z + arXiv:2611.09822，聚变 11.8×/arcsin 290×，开源 Lean 库）、Ladybird 进入 alpha（官方 11-23，HN 1308/313）、CrowdStrike $43.9B 全股票收购 Zscaler（官方新闻稿+SEC + Bloomberg/CNBC/TC，合并 ARR 超 $10B、Zero Trust for AI Safety）、Amazon $7.5B 收购 Decart DOS 与团队（aboutamazon 官方 + Bloomberg/TC，Trainium 对外销售背景）、Sierra $30B 估值融资 $1.75B（官方博客 11-23T13:45Z + TC，ARR 超 $4 亿、半年估值翻倍）。
- 去重与窗口判定：OpenAI Perplexity（HN 694/TC/TI 简报）、OpenRouter 公告（HN 294）、Masullo/黎曼 Treemap/17M lines/mus216、Anthropic IPO 特稿、TC 数据中心反弹文均为已发布事件重复排除；Vercel ZDR 审计（博客+changelog）判定 Dragos 事件（TECH-156 已发布）产品跟进排除；Nvidia 事件链 TC 4 条（员工迎接/out of woods/特朗普背书/14:21 反转）与 TI 4 条（owes job/how trump put/everything led/can jensen return）判定并入事件1 不单独入账；Inkling 教程（HN 743）判定 TECH-149 事件链后续排除（先例）；OpenAI 困惑度 TC（11-22）判定 TECH-156 已发布排除。
- 位次取舍记录：Toyota/Nissan/Honda（HN 1381/670）领域不符沿用先例；ARM 参考站关停（HN 785/160）个人资源站无行业影响证据排除；Kagi Mail 公测（323/254）、Docker "Built to Run on Trust"（121/199）、GL.iNet 安全公告（269/124）、Google AI Mode Drive/Wallet、FSNotes EU 下架（466/99）位次不足；O'Reilly/Noema/Rob Long/AI climate 观点文排除；spelunkr/GTA6 系列/XNU/small SF/subagent 游戏/Nespresso 等 17 条非行业或个人项目排除；TI 付费单源分析 5 条（电力长线/AMD 估值/Amazon 数据中心/Apple 广告/能源复兴）沿用 METR 先例排除。
- T3：arXiv 三通道 200（周一正常批次 cs.AI 351/cs.CL 142/cs.LG 304）；hf_papers 50 条无窗口内条目、无跨平台讨论；GLM-5.4 以"模型发布+高热度（HN 1025）"入选，DeepMind 量子以一手博客+arXiv 论文+开源库入选；T3 论文列表 0 入选。
- 新来源评估：无。启用 T2 热点条目对站外站点引用计数：z.ai 1（HN 1025 单条热点引用，未达 3 条独立热点门槛）、ladybird.org 1、github.com/anthropics（事件一手）、nvidianews/crowdstrike.com/aboutamazon/sierra.ai（事件一手核验）、claude.com/code.claude.com（事件一手）、shirudo-dev/formal-quantum-computation（事件一手）、isovalent.com 1、arm.jonpalmisc.com 1，均未达"至少 3 条独立热点条目引用"门槛，不启动纳入评估；候选来源本轮未探测，维持待观察。
- config/sources.json：无需改动（25 源全部可达，无来源失效、无降级/恢复触发、无新入口验证需求；本轮引用的 z.ai/ladybird.org/claude.com/nvidianews/crowdstrike.com/aboutamazon.com/isovalent.com/shirudo-dev 等均为事件一手核验来源，按事件收录不动清单），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测。msresearch 恢复后连续第 5 轮正常。
- 入口迁移跟踪：mistral（rss.xml）连续第 21 轮正常；sierra（rss.xml）连续第 12 轮正常；theinformation（/feed，Atom）连续第 18 轮正常；均无需再改动。
- 采集特例：本轮全部 RSS/HTML/API 采集与解析一次成功；anthropic sitemap 口径下 Claude Ship 公告在 claude.com/resources 域（入口 anthropic.com/news 范围外），经 TC 发现、claude.com 官方页核验，按"事件一手核验来源"处理不动清单。
- 发布台账：state/daily-runs.json 新增 2026-11-24 条目（10 条，reports/digest-2026-11-24.md）；state/processed-urls.json 新增 published 37 条（10 事件 primary+secondary）+ excluded 51 条。
- 健康台账：state/source-health.json 已更新为最新一轮 25 源证据（last_run 2026-11-24T00:55Z）。

## 2026-11-25（TECH-162）

- 采集：25 个启用来源全部可达（HTTP 200）。窗口 2026-11-23T00:00Z–采集时刻（48h，周二窗口）；窗口内候选约 90 条（HN points>120 54 + 首页并集、TechCrunch 20、The Information 20、OpenAI 8，其余 T1 源 0–1）；arXiv 三通道周二正常批次 773/334/708；hf_papers 默认批次 50 条无窗口内条目；发布 10 个事件、简报 reports/digest-2026-11-25.md（items_published=10）。
- 入选 Top10：Microsoft "Code Red" 整改+11·12 近 24h 大宕机最终报告（Reuters 备忘录独家 11-24 + Seattle Times/Ars/SiliconANGLE + HN 209/187；根因 7 月 Windows 缺陷、>80% 北美网关、部分邮件永久丢失、五工作流/1 小时目标/AI 智能体巡检；宕机本身 TECH-144 已发布，本轮为新事实升级先例）、OpenAI GPT-6 内在蛋白质设计（官方 11-24T13:00Z + HN 122/25，预印本，Onava 实验室 5 靶点结合证据）、Anthropic 跌破 $83 发行价（Bloomberg/TC/TI + HN 315/619，盘中 $76、上市不足一周、AI 板块估值晴雨表，同日 Nvidia -7%）、Tidal 12-9 起全面封禁 AI 生成音乐（Variety 11-24T15:06Z + TC + HN 314/299，首家整体封禁，6 月去货币化/标注政策升级）、ShellBench 日常智能体基准（OpenClaw 官方 11-24 + TC + Kaggle/GitHub；顶级模型近 4/10 失败、15.7% 违反安全要求、100 任务源自 1000 万真实请求；证据边界：基金会自家 harness、无独立复现）、Stalwart 1.2 Exchange 平替（官方 11-23 + HN 684/343，MAPI over HTTP/EWS/ActiveSync/Autodiscover）、Quad9 退出法国（官方 11-24 + HN 336/169，beIN 法院屏蔽令、罚款、拒绝以递归 DNS 执法）、GreyNoise GT13 Check Point 管理服务器入侵（官方 11-23 + HN 251/115，10-17–11-02、22 组织、99 IP、24 台管理服务器、CVE-2026-16232 SmartConsole 认证绕过、判断攻击者很可能用 LLM/智能体）、UK NCSC 智能体攻击框架警告（官方博客 11-24 + TC/CyberScoop，9 月起显著上升、Artex/Cairn/PentAGI、被利用的均为基础弱点）、PrismML Ternary Bonsai 2.5 27B（官方 11-24 + HN 279/92，5.9GB 三值量化、SWE-bench 75.6、端侧智能体）。
- 去重与窗口判定：Nvidia 复职后 all-hands（TC/TI 感谢白宫/治疗/接班计划 3 条）与 FP 丑闻评论判定 TECH-159 事件1 链后续排除；DeepMind 量子、Shirudo、Claude Ship、VP≠VNP、GLM-5.4、Ladybird、CrowdStrike/Zscaler、Amazon/Decart、Sierra 融资均为 TECH-159 已发布事件重复排除；Muse 进 Instagram DM 与 Walmart 黑五合作判定 TECH-144 Muse 事件链后续排除；LeCun 推文（HN 1981）判定 Nvidia/Anthropic 叙事外围无独立事件事实；17M lines of Lean（272）与黎曼 Treemap（196）判定 TECH-156 已发布事件链；Kagi Mail（455）、FSNotes（614）、ARM 参考站（1157）、Docker（123）为 TECH-159 已排除项原位复评；印度 Meta 办公室抗议（HN 229）判定窗口外首发（11-20/21 CNBC/Verge/Al Jazeera 原发）旧事件回热排除。
- 位次取舍记录：Scale AI 红队方法文（T1 在窗口内，11-25T02:01Z）与 Cloudflare Probing DNS（T1 在窗口内，11-23T14:00Z）位次不足排除；Zed GPUI（378）、AMD EPYC Zen 6（216）、Grafana CVEs（117）、CIA 非密系统入侵（82）、NariQ 量化（190）、SonG（163）位次不足；"2035 came early"（949）、LLM agents 观点文（875）、NY 汽车附加费法案（760）、Tegmark 指控（196）、Ask HN distilling（215）、SSH keys（196）、Gentoo（261）、charlie.fish（142）、Brendan Gregg（215）等观点文/个人项目/非行业排除；TI 付费单源 8 条（Athena 独家传闻/cyber 路线图/融资氧气/Grubhub/Dell/Rob Long/AMD 估值/Nvidia 链）沿用 METR 先例排除；OpenAI Astra/客户案例 5 条与 Stripe Summit、GitHub 礼品指南排除；GTA6 系列 3 条、spelunkr/bored.com 等 15 条非行业或个人项目排除。
- T3：arXiv 三通道 200（周二正常批次 cs.AI 773/cs.CL 334/cs.LG 708）；hf_papers 50 条无窗口内条目、无跨平台讨论；T3 论文列表 0 入选。
- 新来源评估：无。启用 T2 热点条目对站外站点引用计数：reuters.com 1（Code Red）、variety.com 1、openclaw.ai 1、prismml.com 1、quad9.net 1、stalw.art 1、greynoise.io 1、ncsc.gov.uk 1、cyberscoop.com 1（事件一手核验）、fzakaria.com 1、michaelharley.net 1、korben.info 1（已排除）、kadoa.com 1、deucalionn.vercel.app 1（已排除），均未达"至少 3 条独立热点条目引用"门槛，不启动纳入评估；候选来源本轮未探测，维持待观察。
- config/sources.json：无需改动（25 源全部可达，无来源失效、无降级/恢复触发、无新入口验证需求；本轮引用的 reuters.com/ncsc.gov.uk/greynoise.io/quad9.net/stalw.art/prismml.com/openclaw.ai/variety.com 等均为事件一手核验来源，按事件收录不动清单），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测。msresearch 恢复后连续第 6 轮正常。
- 入口迁移跟踪：mistral（rss.xml）连续第 22 轮正常；sierra（rss.xml）连续第 13 轮正常；theinformation（/feed，Atom）连续第 19 轮正常；均无需再改动。
- 采集特例：anthropic sitemap 窗口内 2 个 /research URL（reward-tampering、scaling-laws-of-learning-from-repeated-data）经页面核实为旧文（2024-06/2022-05）lastmod 触碰，非新发布；scale 博客列表页 posts.date 为 null，发布时间以详情页 datePublished 核实（red-teaming-cyber-misuse 2026-11-25T02:01Z 在窗口内）；reuters.com 详情页 JS/反爬拦截，Code Red 事实经 Ars/SiliconANGLE/Seattle Times/多源交叉核验；本轮其余 RSS/HTML/API 采集与解析一次成功。
- 发布台账：state/daily-runs.json 新增 2026-11-25 条目（10 条，reports/digest-2026-11-25.md）；state/processed-urls.json 新增 published 28 条（10 事件 primary+secondary）+ excluded 59 条。
- 健康台账：state/source-health.json 已更新为最新一轮 25 源证据（last_run 2026-11-25T00:55Z）。

## 2026-11-26（TECH-165）

- 采集：25 个启用来源全部可达（HTTP 200）。窗口 2026-11-24T00:00Z–采集时刻（48h，周三窗口）；窗口内候选约 260 条（HN points>120 61 + 首页并集、TechCrunch 20、The Information 14、OpenAI 5、DeepMind 1、Cloudflare 1、GitHub Blog 3、Sierra 1，其余 T1 源 0）；arXiv 三通道周三正常批次 447/193/391（11-25T05:00Z）；hf_papers 默认批次 50 条无窗口内条目；发布 10 个事件、简报 reports/digest-2026-11-26.md（items_published=10）。
- 入选 Top10：1Password 披露后端入侵（官方博客 11-25 + TC/BleepingComputer/9to5Mac + HN 1046/450，员工 GitHub 企业账号被入侵→后端恶意代码→部分客户姓名/邮箱被复制，密码库与加密密钥未失守）、OpenAI 预印本证明矩阵乘法指数 ω=9/4 精确（官方 math 仓库预印本 11-24 + 10-02 上界 + arXiv 独立阐述 2610.28627/2611.09716 + HN 1019/568，下界 n^9/4/2 门与张量网络压缩论证，任意域成立）、Google Cogentic 六篇数学论文（google-research 仓库提交 11-25T10:11Z + OfficeChai + HN 432/321 与传言帖 457/332，整数分解无条件 L_N[1/3,O(1)]、固定特征离散对数亚准多项式；证据边界：未经同行评审、传言"分解∈P"与论文声明不符）、42 州总检察长挑战 Character.AI 破产拍卖（IL/CA/CO/CT 官方新闻稿 11-24/25 + TC + Bloomberg Law + 官方 Chapter 11 通知，21M 账户/2.1M 未成年、12-1 拍卖、$10M 底价竞购方 Smirks & Pangs 背后 Octave Advisors 获放行）、S&P 将 Nvidia AA 列入 CreditWatch Negative（S&P 声明 11-25 + TC 22:44Z + Barron's/Investing/Reuters，治理与关键人风险、董事会无补救动作；TI 付费 2 条作 secondary）、纽约州 AI 聊天玩具五年禁令（州长办公室 11-24 + NBC/Guardian/Verge/TC，S.9408A/A.11144B、明年 2 月生效、全美第二州）、Anthropic 侧 GRH Lean 精简版（lsernau/grh-lean 11-25 + HN 199/88，17M→约 76k 行+约 30 万行可读版，rh-trim 社区压缩 66 轮仅 8% 作对照）、Cloudflare Search for Agents（官方博客+changelog+文档 11-25T14:00Z + TNW，/.well-known/search 自动发现、Markdown 返回、HTTP QUERY）、NYT 禁自由摄影师用 Photoshop 2027（Verge 获邮件 11-25T00:09Z + PetaPixel/AV Club + HN 135/67，AI 功能"难以察觉"改动照片）、DeepMind Mass Spec Skills（官方博客 11-24T13:07Z，Antigravity 智能体解析串联质谱、轻量模型达前沿检索精度，谱库平均仅标注约 5%）。
- 去重与窗口判定：GPT-6 蛋白质设计、Shirudo、DeepMind 量子、Tidal、Anthropic 破发、UK NCSC、ShellBench、Quad9、Bonsai 2.5、Code Red 均为 TECH-159/162 已发布事件重复排除；Chat/Work 合并灰度与 12 月共享额度判定 TECH-90 已发布事件转述跟进排除（TECH-93 先例）；Polymarket 复职内幕调查（deucalionn 个人站 479/272）TECH-162 已排除原位复评维持；Muse 链（TC 沃尔玛黑五/Amazon+Meta 解封洽谈/Instagram DM）、Nvidia 链叙事（TC all-hands/接班计划/code of conduct/Megaspeed 提问、TI all-hands/job harder）、Megaspeed 出口禁令（UPI）判定 TECH-159 事件1 链后续排除；GPT-6.2 Astra code golf（196）与 SSH GUI 框架（117）窗口外首发（11-23/11-21）回热排除；推理服务器隐写通信（LessWrong 447/191）原文 11-19 发布窗口外回热排除；印度 Meta 办公室（237）、AMD Zen 6（232）、Brendan Gregg（239）、2035 came early（1018）、LLM agents（998）、kadoa Nvidia 持仓（289）为 TECH-162 已排除项原位复评维持；Models communicate 因窗口外不计 0 产出。
- 位次取舍记录：Astra 行星搜索（T1 在窗口内 11-24T11:00Z）与 GitHub Blog 3 条（文化/方法论/礼品指南）、Sierra HLTH 回顾（T1 在窗口内 11-25T14:08Z）位次不足排除；Scale red-teaming（T1 在窗口内 11-25T02:01Z）TECH-162 已排除原位复评维持；GitHub 关键级降级事故（HN 178/97，15:55–16:52Z 已恢复、RCA 未出）瞬时故障位次不足排除（Delta 先例）；Huawei 定罪（153/187）长期司法案件无新增技术事实排除；Treasury 子域名接管（226/48）、CIA 非密系统入侵（133/49）、Nfs2root（65/20）、Grafana CVEs（158/26）、Ubuntu 安全响应（95/32）、Defang 事件（45/16）位次不足；Gemini 拒答 Twinkle Twinkle（214/165）、Aaronson 随笔两篇（788/257）、Treasury CIO vibecoding issue（145/44）观点/戏剧排除；Button Sounds（838）、Old Nvidia demos（330）、PipeWire（305）、Rockbox（213）、dumb TV（175）、Qwen on Lambdas（127）、USB-C 分拆（153）、老 Java 手机（157）等个人项目/非行业排除；Macrohistory（162）、Heart attack（259）、Gödel Enigma（144）、fasting（107）非行业排除。
- T3：arXiv 三通道 200（周三正常批次 cs.AI 447/cs.CL 193/cs.LG 391）；hf_papers 50 条无窗口内条目、无跨平台讨论；ω=9/4 与 Cogentic 以"一手预印本/官方仓库+高热度（HN 1019/432）"入选，T3 论文列表 0 入选。
- 新来源评估：无。启用 T2 热点条目对站外站点引用计数：bleepingcomputer.com 1、9to5mac.com 1、officechai.com 1、github.com/openai 1、github.com/google-research 1、lsernau/grh-lean 1（事件一手核验）、scottaaronson.blog 2（观点文排除）、reddit.com/r/singularity 1（传言帖，事件3 secondary）、lesswrong.com 1（窗口外排除）、githubstatus.com 1（已排除），均未达"至少 3 条独立热点条目引用"门槛，不启动纳入评估；候选来源本轮未探测，维持待观察。
- config/sources.json：无需改动（25 源全部可达，无来源失效、无降级/恢复触发、无新入口验证需求；本轮引用的 spglobal.com/barrons.com/investing.com/citizen.org/governor.ny.gov/nbcnews.com/theguardian.com/theverge.com/petapixel.com/avclub.com/thenextweb.com/officechai.com/bleepingcomputer.com/9to5mac.com 及各州总检察长官网等均为事件一手核验来源，按事件收录不动清单），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测。msresearch 恢复后连续第 7 轮正常。
- 入口迁移跟踪：mistral（rss.xml）连续第 23 轮正常；sierra（rss.xml）连续第 14 轮正常；theinformation（/feed，Atom）连续第 20 轮正常；均无需再改动。
- 采集特例：本轮全部 RSS/HTML/API 采集与解析一次成功；theinformation feed 为 Atom 命名空间需按 entry 解析（采集脚本层口径，非源故障）；anthropic sitemap 窗口内 0 条 lastmod 触碰；cursor 页面 ISO 日期最新 11-13、a16z 页面最新 11-18，均窗口外；GitHub 官方 status 经 api/v2/incidents.json 获取事故时间线（官网页面 JS 渲染不可机读）。
- 发布台账：state/daily-runs.json 新增 2026-11-26 条目（10 条，reports/digest-2026-11-26.md）；state/processed-urls.json 新增 published 48 条（10 事件 primary+secondary）+ excluded 80 条（含 4 条 TECH-162 轮窗口内评估未入账项本轮补账：Ask HN distilling、Jetty Pro、Rockbox、GTA6 Recomp issue），另 38 条本轮排除项与既有台账重复按原位复评口径处理。
- 健康台账：state/source-health.json 已更新为最新一轮 25 源证据（last_run 2026-11-26T00:55Z）。

## 2026-11-29（TECH-175）

- 采集：25 个启用来源全部可达（HTTP 200）。窗口 2026-11-27T00:00Z–采集时刻（48h，周日窗口）。注意：2026-11-27/28 两日无运行轮次（daily-runs 无记录），周五/周六新闻首次由本轮覆盖，故窗口内无既有台账重复项（去重命中 0 条）。窗口内候选约 72 条（HN points>120 50 + 首页并集新增 11、TechCrunch 3、The Information 8）；17 个 T1 源窗口内 0 条（周末安静，最新条目均窗口外，已逐一核验解析正常）；hf_papers 最新 publishedAt 11-25 窗口外；发布 10 个事件、简报 reports/digest-2026-11-29.md（items_published=10）。
- 入选 Top10：Anthropic 回应 Claude「破坏工作」争议（TC 报道官方回应 11-28T20:45Z + Wenhao Chai 独立初步研究 + Astropulse/Sweeney 帖 + HN 887/784/568；Anthropic 承认 Fable 5 头两天 serving 降级为已修复错误）、Reuters 独家美空军 Cloud One 云平台被入侵（11-27T11:01Z + NBC/AP/Guardian/France24 多源，损害口径分歧）、Google DeepCrossAttention 官方博客（页面日期 11-23 按 HN 11-27 传播口径收录标注，HN 593/204，ICML 2025 论文，同质量最高 3 倍速）、OpenAI 反诉 Apple（TC 11-28T17:46Z 转 Bloomberg/FT + TI 11-27T19:06Z 付费简报）、弗吉尼亚+俄勒冈总检察长起诉 SpaceX/xAI/Grok（州 AG 新闻稿 11-23 按 HN 11-27 传播口径收录标注，HN 448/345，CSAM/NCII + 虚假安全宣传）、Michael Nielsen 撤下《Neural Networks and Deep Learning》教材（站点声明 November 2026 + HN 658/489）、Heretic 作者告别并归档仓库（GitHub issue 11-28 + HN 994/404，模型可修改性=思想自由）、Knuth 暂停接收勘误（斯坦福页面约 11-26–28 + HN 双串 546/470，LLM 重复报告）、Audible 移除已购有声书直接下载（Consumer Rights Wiki + HN 1006/405）、Convex 官方插件 skill 静默上传创意+远程脚本（GitHub issue 10-26 开立按 HN 11-27 传播口径收录标注 + HN 370/124，上架 Anthropic claude-plugins-official 市场）。
- 去重与窗口判定：processed-urls 命中 0 条（前两日无运行、周五/周六内容首次入账）；三条窗口外原发按传播口径收录并标注（DCA 11-23、Grok 诉讼 11-23、Convex issue 10-26，先例：Better Data Center TECH-156）；GPT-6.2 Astra 历史悬案演示文（167，11-27）判定 TECH-162 已排除 Astra 演示同类排除；Language Modeling Is Compression（首页 59）2024 旧论文回热排除；Computer Disease（181）2020 旧文回热排除。
- 位次取舍记录：infohawk WebRTC 刷卡脚本（606/353）一手链接 404 且为厂商自发布披露、无独立核验排除；malspark GGUF 恶意模型扫描（250/81，附 IOC/YARA）厂商自发布无独立确认且位次不足排除；Gmail「Send as」2027-01 移除（214/154）真实变更但一手为第三方厂商博客转述 Google 文档、位次不足排除；eprint 2026/3020 确定性亚指数 DLP（217/94）T3 热度边缘且结论条件性依赖未证明构造排除；Google Play trader 申报（187+139，官方支持页已核验）位次不足；NY/CA 年龄门（202，EFF 立场文）、Kimi for Science（189，厂商公告）、DMA 浏览器优先级（171，倡导组织转述 Politico）位次不足；Unkernel（572）、Tabernetes（215）、tinysfo（219）等个人项目先例排除；观点文（formally verifiable language 339、I'm Scared of AI 218、Careless People 215、race not inevitable 162、Collison street furniture 159、DJB false proofs 246）排除；非行业（Buy Nothing Day 359、Citroën 247、Atari 240、Diablo II 237、地震 140、Rosstat 47 等）排除；TI 付费单源 6 条（Singapore 芯片、Apple 下架 MiniMax、礼品指南、Gmail agent access、Jensen 评论、Anthropic 财富管理）沿用 METR 先例排除；Sakana CEO 采访特稿位次不足排除。
- T3：arXiv 三通道 RSS 200 空批（lastBuildDate 11-28T05:00Z，skipDays 周六/日正常排程）；因 11-27/28 无运行，周四/五构建未及采集，经 export.arxiv.org API 按提交日核验：11-26/27/28 提交 0 条，错过的构建对应 11-25 傍晚提交批（2611.349xx 系列），窗口内无对应 HN 热度讨论；hf_papers 50 条最新 11-25 窗口外；T3 按纪律 0 入选（eprint 2026/3020 DLP 217/94 未达入选线）。
- 新来源评估：无。启用 T2 热点条目对站外站点引用计数：consumerrights.wiki 1、xinyadu.github.io 1、research.google 1（Google 系一手）、oag.state.va.us 1（事件一手）、reuters.com 1、neuralnetworksanddeeplearning.com 1、github.com/p-e-w 1、stanford.edu 2（Knuth 页面双镜像，事件一手）、github.com/convex 1、malspark.com 1（已排除）、infohawk.com 1（已排除）、blainehansen.me 1（已排除）等，均未达"至少 3 条独立热点条目引用"门槛，不启动纳入评估；候选来源本轮未探测，维持待观察。
- config/sources.json：无需改动（25 源全部可达，无来源失效、无降级/恢复触发、无新入口验证需求；本轮引用的 reuters.com/apnews.com/nbcnews.com/theguardian.com/france24.com/consumerrights.wiki/research.google/oag.state.va.us/neuralnetworksanddeeplearning.com/stanford.edu/github.com/p-e-w/github.com/convex 等均为事件一手核验来源，按事件收录不动清单），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测。msresearch 恢复后连续第 8 轮正常。
- 入口迁移跟踪：mistral（rss.xml）连续第 24 轮正常；sierra（rss.xml）连续第 15 轮正常；theinformation（/feed，Atom）连续第 21 轮正常；均无需再改动。
- 采集特例：11-27/28 无运行导致周五/周六新闻由本轮一次性覆盖（去重命中 0 属预期）；arXiv RSS 仅保留最新构建，错过的周四/五构建经 API 核验为空（11-26 起无新提交），不构成内容缺口；Google Research 博客页无 datePublished 元数据，以页面正文日期 11-23 为准；VA AG 新闻稿页面日期 11-23 早于 HN 传播 4 天，按传播口径收录标注；Convex issue 开立 10-26 早于 HN 传播一个月，同口径标注；Reuters 详情页未直接抓取（以搜索快照核验标题/时间/作者），事实经 AP/NBC/Guardian/France24 多源交叉；sky.com 详情页 403（HN 条目链接），事件事实不依赖该页、仅作 secondary 台账链接；本轮其余 RSS/HTML/API 采集与解析一次成功。
- 发布台账：state/daily-runs.json 新增 2026-11-29 条目（10 条，reports/digest-2026-11-29.md）；state/processed-urls.json 新增 published 33 条（10 事件 primary+secondary）+ excluded 56 条（含 Sky News 链接从初判 excluded 修正为 E2 secondary published）。
- 健康台账：state/source-health.json 已更新为最新一轮 25 源证据（last_run 2026-11-29T00:55Z）。

## 2026-11-30（TECH-178）

- 采集：25 个启用来源全部可达（HTTP 200）。窗口 2026-11-28T00:00Z–采集时刻（48h，周一窗口）；窗口内候选约 70 条（HN points>120 48 条 + 首页并集无新增高热、TechCrunch 6、The Information 15）；17 个 T1 源窗口内 0 条（周末安静，anthropic sitemap 1 条 lastmod 触碰经页面 datePublished 核验为 2025-09-11 旧文 URL 迁移）；arXiv 三通道周日空批（lastBuildDate 11-29T05:00Z，skipDays 正常排程，周一构建未到）；hf_papers 最新 11-25 窗口外；发布 10 个事件、简报 reports/digest-2026-11-30.md（items_published=10）。
- 入选 Top10：Google Antigravity CLI 自定义智能体 4x Gemini 配额（官方 issue 一手 11-26/27 + 官方回应确认「有意为之」，HN 584/291）、Gmail 2027-01 移除第三方 Send as/Gmailify/网页 POP（Google 帮助页官方一手 + emailfa.st 分析 + HN 567/307）、PocketBase 迁离 GitHub（作者 issue 一手 10-26 + 迁移动因讨论 + HN 389/226）、Nvidia 盗版书做种与 Adobe/Cohere/Imbue 分享修正诉状（TorrentFreak 11-25 + 诉状 PDF + HN 288/76）、印度 vibe-coding 公司 Rocket 关停（TechCrunch 发言人声明 11-29 + Moneycontrol 尽调前情）、CIRG 密码学事件审查组上线（cirg.org 一手 + latticefrontier 议程改名 commit 11-29 + HN 162/76；成员身份与组织真实性标注证据边界）、苹果全球下架 MiniMax Talkie（ABC 调查 11-25 一手 + Reuters/SCMP/财新多源 + TI 简报 11-29 窗口内信号）、Google Play 2027-03 全球公开开发者地址/电话（Google 支持页官方一手 + Engadget/The Verge + HN 178/139）、WordPress 过半站点 PHP 1 月失修分析（adamgreenough.net 数据分析一手 + WordPress.org/php.net 底层数据 + HN 265/123）、近 20 亿凭据公开数据库暴露（ExpressVPN/ Fowler 报告 11-24 一手 + HN 175/86）。
- 去重与窗口判定：Anthropic 否认破坏、OpenAI 反诉 Apple、Cloud One、Knuth、Heretic、Audible、xinyadu 研究、Sweeney 帖均为 TECH-175 已发布事件重复排除；TI 付费单源 11 条沿用 METR 先例排除（Substack 独家传闻、Mercor、芯片配额、Jensen 周回顾、Gmail 智能体访问、新加坡谈判、TSMC 动工、中国 AI 芯片、Anthropic 财富、Black Friday、Tech Loves Jensen）；S&P CreditWatch（TECH-165）重复排除；三条窗口外原发按传播口径收录并标注（Nvidia 诉状报道 11-25、Talkie 下架 11-25/26、2B 凭据报告 11-24，先例：DCA/Grok 诉讼/Convex TECH-175）；PocketBase（issue 10-26）同口径标注；Gmail Send as 变更公告在 Q3、本轮以官方帮助页现行文本+11-28 传播为事件口径标注；GPT-6.2 Astra 旧文、Language Modeling Is Compression 等 2024/2020/1999 旧文回热排除；Google 封号轶事（554/355 + bannedfromgoogle.com）单一信源无佐证排除；$974M Nvidia 芯片走私（ailately 189/81）为已立案旧案回顾聚合排除；Anthropic writing-tools-for-agents（sitemap lastmod 触碰）核验为 2025-09-11 旧文排除。
- 位次取舍记录：€1 email inbox（608/296）个人经验文排除；Unkernel（606/167）、tinysfo（583/174）、Borland reborn（189/75）、Luciole Mono（180）、Archive95（142）、AffrescoUI（143）、Hacker Laws（122）、BugStage（并入事件3 背景）等个人项目排除；GGUF HF 恶意模型（318/98）厂商自发布无独立确认原位复评维持（TECH-175 先例）；TrojanMaxxing（182/67）与 FP64/INT8（229/59，9 月旧文）T3 排除；Wordman PHP2Shell 相关为事件9 背景不单独入账；ICE 科学家逮捕（434/411）、Kmart（497）、Diablo II（301）、Atari（242）、地震（204）、微塑料（123）、Rosstat（163）等非行业排除；failover（266/68）、family 2FA（334/117）、understanding（531/401）、Snaps（163）、street furniture（182）、race not inevitable（198）等观点文排除；eviction 轶事（232/182）单一博客排除；tldraw（170/22）、Disk Utility（160）位次不足排除。
- T3：arXiv 三通道 RSS 200 空批（周日 skipDays 正常排程；上轮已按 API 核验 11-26/27/28 提交为 0，本轮周一构建未到）；hf_papers 50 条最新 11-25 窗口外；窗口内 HN 出现的两篇 arXiv（TrojanMaxxing 182/67、FP64 回热）均未达入选线，T3 按纪律 0 入选。
- 新来源评估：无。启用 T2 热点条目对站外站点引用计数：github.com/google-antigravity 1（事件一手）、support.google.com 2（Google 系一手）、emailfa.st 1（已翻案入账）、ganigeorgiev.com 2（事件一手）、torrentfreak.com 1（事件一手）、techcrunch.com 1（事件一手）、moneycontrol.com 1、cirg.org 1（事件一手）、zkpstandard/latticefrontier 1（事件一手）、abc.net.au 2（事件一手）、scmp.com 1、investing.com 1（Reuters 转载）、caixinglobal.com 1、engadget.com 1（事件核验）、adamgreenough.net 1（事件一手）、expressvpn.com 1（事件一手）、twitter.com/bannedfromgoogle.com/ailately.com/jannis.io/unkernel.dev/tinysfo.com/malspark.com 等（已排除），均未达"至少 3 条独立热点条目引用"门槛，不启动纳入评估；候选来源本轮未探测，维持待观察。
- config/sources.json：无需改动（25 源全部可达，无来源失效、无降级/恢复触发、无新入口验证需求；本轮引用的 github.com/google-antigravity、support.google.com、ganigeorgiev.com、torrentfreak.com、cirg.org、zkpstandard/latticefrontier、abc.net.au、scmp.com、investing.com、caixinglobal.com、engadget.com、adamgreenough.net、expressvpn.com、moneycontrol.com 等均为事件一手核验来源，按事件收录不动清单），不重写、不生成备份、不重新生成展示版。
- 恢复观察：xai/perplexity/uber/doordash/linear/sequoia/stratechery/benevans/jiqizhixin/qbitai 维持候选待观察，本轮未探测。msresearch 恢复后连续第 9 轮正常。
- 入口迁移跟踪：mistral（rss.xml）连续第 25 轮正常；sierra（rss.xml）连续第 16 轮正常；theinformation（/feed，Atom）连续第 22 轮正常；均无需再改动。
- 采集特例：本轮全部 RSS/HTML/API 采集与解析一次成功；anthropic sitemap 窗口内 1 条 lastmod 触碰经页面 datePublished 元数据核验为旧文（2025-09-11 /engineering → /research URL 迁移），非新发布；CIRG 声明页（HN 50687504）为「尚未发布」占位无内容，仅主讨论帖入账；PocketBase 与 Gmail Send as 两条 TE-175 轮 excluded 项本轮原位复评翻案为 published（前者补充迁移动因一手、后者经 Google 官方帮助页核验变更属实且热度升至 567），processed-urls 按 URL 全局唯一约束原位改写；TechCrunch Rocket 事实以公司发言人声明（TC 采访）为准，Moneycontrol 尽调数字为公司否认中的第三方报道，均标注。
- 发布台账：state/daily-runs.json 新增 2026-11-30 条目（10 条，reports/digest-2026-11-30.md）；state/processed-urls.json 新增 published 29 条 + excluded 42 条，另有 2 条 TECH-175 excluded 原位翻案为 published（含上述两条），合计 published 31 条（10 事件 primary+secondary）+ excluded 42 条。
- 健康台账：state/source-health.json 已更新为最新一轮 25 源证据（last_run 2026-11-30T00:55Z）。

## 2026-12-01（TECH-181）采集健康与维护决定

- 采集窗口：2026-11-29T00:05Z 至 2026-12-01T00:30Z（48 小时）；10 个事件入选，简报 reports/digest-2026-12-01.md。
- 全部正常源更新见 state/source-health.json（本轮覆盖）。要点：
  - 不可达 4 源（各 3 次尝试 TCP 连接超时，含 curl 45s 复核）：airbnb、mistral、meta_ai、hf_papers。四源上轮（TECH-178）均正常，本轮为连续失败第 1 次，未达「连续 3 次真实探测失败」降级阈值，状态保持 enabled、不降级不删除。netflix（netflixtechblog.com 403）属反爬受限，正文经 4 个第三方源核验，连续受限第 1 次。
  - anthropic 口径说明：sitemap 窗口内 6 条 lastmod 触碰中仅 server-firmware-vulnerability 为真实新发布（11-30）；11-30 深夜格密码论文库发布于 GitHub formal-math（不在 sitemap），经 HN/外链发现并核验，计入 anthropic 事件但不计入 sitemap 口径条数。
  - deepmind 首轮 TLS 握手超时，重试成功（200）。
  - T3：arxiv 三分类周一正常批量；Looped Models（HN 128 分）热度不足，纪律 0 入选；hf_papers 本轮不可达。
- config/sources.json 本轮无改动：未重写、未生成备份（规则：无改动不产生同内容备份）。
- 维护决定：无降级、无恢复、无入口迁移、无新增来源。

## 2026-12-03（TECH-187）

- 采集：24 个启用来源全部完成（HTTP 200）；上轮 4 个超时/受限来源（mistral、meta_ai、airbnb、hf_papers）本轮全部恢复，netflix 改用 feed/ 尾斜杠成功。无新增连续失败。
- 产出：窗口（2026-12-01T00:00Z 起 48h）Top10 全部选满；processed-urls 新增 60 条（37 published / 23 excluded）。
- 维护决定：config/sources.json 本轮无需改动（无连续 3 次探测失败来源、无 30 日无产出来源、无可验证新来源满足 3 条独立热点引用门槛），未修改、未生成备份。
- 候选观察：xai、perplexity、uber、doordash、linear、sequoia、jiqizhixin、qbitai、stratechery、benevans 保持 candidate，本轮未探测（候选不纳入常规采集）。


## 2026-12-04（TECH-190）采集健康与维护

- 采集：25 个启用来源全部按清单入口访问，全部 HTTP 200（RSS/Atom 17、Algolia API 1、HF API 1、Anthropic sitemap 2 条目共用、HTML 4）；窗口 2026-12-02T00:05Z 起 48 小时。
- 窗口内产出：T1 真实新发布 10 条候选事件入账（PQC 执行波、Claude Science、Crashtral、Cognition、Meta TPU、Huang 听证、Tesla AI4.5、honeytokens、alignment 度量、MiniMax-M4）；30 条评估后排除（changelog/客户案例/动态类，逐条见 state/processed-urls.json）。
- 单源 0 产出（deepmind/msresearch/netflix/airbnb/scale/cursor/a16z/meta_ai 窗口内无新文、hf_papers 日期粒度窗口外）：按规则不降级、记录健康状态。
- 维护决定：config/sources.json 无改动（无来源达到降级阈值，无替代入口变化，无满足纳入条件的新来源）；故不生成备份、不重写展示版。
- 台账更新：processed-urls.json +29 published / +24 excluded；source-health.json 25 源覆盖为最新采集结果；daily-runs.json 追加 2026-12-04 发布记录（简报 reports/digest-2026-12-04.md，10 条）。

## 2026-12-05（TECH-193）来源维护

- 采集：25/25 启用源全部 HTTP 200 成功采集（窗口 2026-12-03T00:05Z 起 48 小时）；无不可达、无解析失败、无新增付费墙变化。
- 来源清单：**无改动**。无来源触发连续失败降级（全部单轮成功）；无来源触发 30 个成功日无产出降级；无新来源满足纳入条件（T2 中引用线索：Superlogical Rex 经 HN 1069 分出现，但为单一产品发布、非 3 条独立热点引用，维持候选观察不纳入）。config/sources.json 不重写、不备份。
- 备选入口核验：无变化（meta_ai/scale/cursor/a16z HTML 入口均 200 可解析；mistral/sierra/theinformation/shopify 已迁移 feed 正常）。
- 健康证据：state/source-health.json 已覆盖为本轮结果（items_in_window 合计约 1110，其中 arXiv 971 条按 T3 规则不做全量）。

## 2026-12-06（TECH-197）来源维护

- 采集：25/25 启用源全部 HTTP 200 成功采集（窗口 2026-12-04T00:00Z 起 48 小时；RSS/Atom 17、Algolia API 1、HF API 1、Anthropic sitemap 2 条目共用、HTML 4）；无不可达、无解析失败、无新增付费墙变化。
- 窗口内产出：10 个事件入选（labs-crypto-joint-statement、dot-autonomous-discovery、openai-four-spheres、freehand-harness、youtube-ai-payouts、bank-forms-pixel-leak、california-ab1609、mmm-bench、nvidia-10q-filing-detail、play-integrity-lockout），简报 reports/digest-2026-12-06.md；processed-urls 新增 27 published / 26 excluded。
- 窗口边界特例：scale 的 NDM Bench（Scale×CSIS 核政策基准）页面日期 2026-12-03T17:00Z（12-04 01:00 CST），在本窗口起点前约 7 小时，上轮（TECH-193）窗口内亦未达位次线，按窗口纪律排除并入账 excluded（scale 页面内嵌列表日期字段与条目相邻易误读，已核验页面 datePublished）。
- T3：arXiv 三通道周末空批（skipDays 周六/日正常排程）；hf_papers 最新 12-02 在窗口外；FreeHand（arXiv 2612.02442）原发 12-01 在窗口外、HN 12-05 起 379 分广泛讨论，按"高热度/被广泛讨论"条款收录并标注传播口径。
- 厂商页更名核验：mistral.ai/products/vibe 页标题现为 "Vibe (formerly Le Chat)"（HN 300 分），无带日期官方公告、feed 无对应条目，事件时间无法核验，评估后排除； thunderbird 官宣维持 TECH-193 排除决定。
- 维护决定：config/sources.json 本轮无改动（无来源触发连续 3 次探测失败降级、无 30 个成功日无产出降级、无替代入口变化、无新来源满足 3 条独立热点引用门槛——本轮引用的 echo.ls/andonlabs/consumerrights.wiki/melurna.com/leginfo.ca.gov/arstechnica.com 等均为事件一手核验来源，按事件收录不动清单）；故不重写清单、不生成备份、不重新生成展示版。
- 候选观察：xai、perplexity、uber、doordash、linear、sequoia、jiqizhixin、qbitai、stratechery、benevans 保持 candidate，本轮未探测。
- 入口迁移跟踪：mistral（rss.xml）连续第 26 轮正常；sierra（rss.xml）连续第 17 轮正常；theinformation（/feed，Atom）连续第 23 轮正常；meta_ai/scale/cursor/a16z HTML 入口本轮均 200 可解析。
- 台账更新：processed-urls.json +27 published / +26 excluded；source-health.json 25 源覆盖为本轮结果（last_run 2026-12-06T00:45Z）；daily-runs.json 追加 2026-12-06 发布记录（简报 reports/digest-2026-12-06.md，10 条）。

## 2026-12-07（TECH-200）来源维护

- 采集：25/25 启用源全部 HTTP 200 成功采集（窗口 2026-12-05T00:02Z 起 48 小时；RSS/Atom 17、Algolia API 1、HF API 1、Anthropic sitemap 2 条目共用、HTML 4）；无不可达、无解析失败。注：anthropic/shopify/vercel/hf_papers 直连时本机 urllib 报头解析异常（invalid literal for int()），经 curl --compressed 复核均为 200 正常数据，判定为本地库问题而非来源故障。
- 窗口内产出：10 个事件入选（tencent-hymath-open-math、ai-viral-launch-industry、openssh-composite-pqc、mai-transcribe-2-5、agent-memory-bitter-lesson、nvidia-doj-response、intel-ht-errata、openai-revenue-ads、eff-stop-csam、anything-shutdown），简报 reports/digest-2026-12-07.md；processed-urls 新增 31 published / 58 excluded（另有 18 条 URL 已在册自动跳过；含 Anthropic 15 条 sitemap 触碰逐一核验排除与 HN 60 分桶逐条评估）。
- 窗口边界特例：EFF 行动文（12-05T00:04:57Z）在窗口起点后约 3 分钟，按窗口内收录；TC OpenAI $50B（12-05T00:14Z）窗口内；int08h P-256 分析（12-04T22:22Z，起点前 1.6h）与 Minisign 2（12-03T23:00Z）按窗口外原发 + HN 传播口径收录并标注；腾讯 HyMath（原发 12-02、中文传播 12-04 均窗口外）经 HN 12-06 起 734 分/280 评论广泛讨论按传播条款收录。
- Anthropic 口径说明：sitemap 窗口内 15 条 lastmod 触碰全部经页面 datePublished/正文核验为旧文触碰（opus-4-7=2026-04-16、opus-4-8=2026-05-28、fable-5/mythos-5=2026-06-09 等；glasswing 为 2026-04-07 发布、10-06 扩展的既有计划页），非新发布；无遗漏一手发布。
- 厂商页复评：mistral.ai/products/vibe（HN 481 分）第二次评估仍无带日期公告，维持排除（事件时间无法核验）。
- T3：arXiv 三通道周日空批（lastBuildDate 12-06T05:00Z，skipDays 正常排程）；hf_papers 窗口内 0 条；窗口内 HN 出现的 arXiv 相关讨论均并入已入选事件或未达入选线。
- 维护决定：config/sources.json 本轮无改动（25 源全部可达，无来源触发连续 3 次探测失败降级、无 30 个成功日无产出降级、无替代入口变化、无新来源满足 3 条独立热点引用门槛——本轮引用的 hy.tencent.ai、tornikeo.com、int08h.com、ecdlp.live、hatchery.build、microsoft.ai、videocardz.com、adweek.com、eff.org、anything.com 等均为事件一手核验来源，按事件收录不动清单）；故不重写清单、不生成备份、不重新生成展示版。
- 候选观察：xai、perplexity、uber、doordash、linear、sequoia、jiqizhixin、qbitai、stratechery、benevans 保持 candidate，本轮未探测。
- 入口迁移跟踪：mistral（rss.xml）连续第 27 轮正常；sierra（rss.xml）连续第 18 轮正常；theinformation（/feed，Atom）连续第 24 轮正常；meta_ai/scale/cursor/a16z HTML 入口本轮均 200 可解析。
- 台账更新：processed-urls.json +31 published / +58 excluded；source-health.json 25 源覆盖为本轮结果（last_run 2026-12-07T00:55Z）；daily-runs.json 追加 2026-12-07 发布记录（简报 reports/digest-2026-12-07.md，10 条）。


## 2026-12-08（TECH-203）来源维护

- 采集：25/25 启用源全部 HTTP 200 成功采集（窗口 2026-12-06T00:01Z 起 48 小时；RSS/Atom 14、Algolia API 1、HF API 1、Anthropic sitemap 2 条目共用、HTML 4）；无不可达、无解析失败。mistral/shopify/vercel/anthropic sitemap 首轮直连异常，经 curl --compressed 复核均为 200 正常数据。
- 窗口内产出：10 个事件入选（tesla-spacex-merger-cancelled、doordash-breach-274m、nsa-ai-crypto-restrictions、github-copilot-fusion、cohere-transcribe-2、nvidia-mellanox-china-clause、blue-origin-series-a、coreweave-financing-2027、teamviewer-tv-2026-1017、linux-tcp-port-hijack），简报 reports/digest-2026-12-08.md；processed-urls 新增 35 published / 42 excluded（另 10 条 URL 已在册自动跳过；含 HN >60 分桶逐条评估、The Information 付费墙单源评估排除、Anthropic sitemap 触碰核验）。
- Anthropic 口径说明：sitemap 窗口内 6 条 lastmod 触碰核验——claude-design-anthropic-labs 页面 datePublished 2026-04-17 为旧文触碰（新排除入账）；opus-4-7/4-8、glasswing、joint-statement-cryptography、research/accelerating-scientific-research 均已在册（旧文触碰或已发布事件），无遗漏一手发布。
- 付费墙口径：The Information 窗口内 13 条中 8 条为付费墙单源（jpmorgan agent 支付、white house、google models、kalshi SCOTUS、letterboxd、permitting、nvidia worsening、anthropic wallstreet），按 METR 先例逐一排除；blue-origin/coreweave 两简讯因官方一手新闻稿/IR 公告核验通过而作为 secondary 收录。
- T3：arXiv 三通道 12-07 正常批次（cs.AI 339/cs.CL 141/cs.LG 371），无高热度单篇入选；hf_papers 窗口内 0 条。
- 维护决定：config/sources.json 本轮无改动（25 源全部可达，无来源触发连续 3 次探测失败降级、无 30 个成功日无产出降级、无替代入口变化、无新来源满足 3 条独立热点引用门槛——本轮引用的 cohere.com、haveibeenpwned.com、help.doordash.com、teamviewer.com、openwall.com、blueorigin.com、investors.coreweave.com、reuters.com、ft.com、wsj.com 等均为事件一手核验来源，按事件收录不动清单）；故不重写清单、不生成备份、不重新生成展示版。
- 候选观察：xai、perplexity、uber、doordash、linear、sequoia、jiqizhixin、qbitai、stratechery、benevans 保持 candidate，本轮未探测。
- 入口迁移跟踪：mistral（rss.xml）连续第 28 轮正常；sierra（rss.xml）连续第 19 轮正常；theinformation（/feed，Atom）连续第 25 轮正常；meta_ai/scale/cursor/a16z HTML 入口本轮均 200 可解析。
- 台账更新：processed-urls.json +35 published / +55 excluded；source-health.json 25 源覆盖为本轮结果（last_run 2026-12-08T00:20Z）；daily-runs.json 追加 2026-12-08 发布记录（简报 reports/digest-2026-12-08.md，10 条）。


## 2026-12-09（TECH-206）来源维护

- 采集：25/25 启用源全部 HTTP 200 成功采集（窗口 2026-12-07T00:00Z 起 48 小时；RSS/Atom 17、Algolia API 1、HF API 1、Anthropic sitemap 2 条目共用、HTML 4）；无不可达、无解析失败。
- 窗口内产出：10 个事件入选（nano-banana-3、ai-crypto-vuln-response、anthropic-coding-agents-rct、hashicorp-ci-compromise、shopify-rust-storefront、openrouter-state-of-ai-2026、nyt-sues-spacexai-grok、zoom-codec-rce、sierra-agent-call-detection、knuth-claude-lecture），简报 reports/digest-2026-12-09.md；processed-urls 新增 23 published / 50 excluded。
- T1 核验口径：Nano Banana 3 经 DeepMind 页面 datePublished（12-08T17:00Z）核验；OpenAI 漏洞响应/Anthropic 加密研究禁令经 OpenAI 博客（December 8, 2026）与 TC 引述政策更新核验，事件链上溯 12-02 NSA 建议与 12-05 联合声明（已在册）；Anthropic RCT（12-07）与工作论文 2026-03 同步核验；HashiCorp HCSEC-2026-64 官方公告（12-07 发布、12-08 更新）一手核验；Shopify Rust 文（Dec 8, 2026, Logan Martel）一手核验；OpenRouter State of AI 2026 一手报告 + Stripe 博客（Peter Walker, Head of Insights, OpenRouter）核验；Zoom RCE 经 mrbruh 一手披露核验（未修复、Informative 结案）；Sierra/Knuth（LessWrong 现场记 + HN 602 分）核验。
- Anthropic 口径说明：sitemap 窗口内 3 条 research/ 触碰全部核验——social-science-rct 与 working-papers/2026-03 为新发布入选；new-dwarf-planet-hidden-in-public-data（12-08T19:53）核验为 11 月既有发现（joshuawolk.com 原发 11-11、TECH-181 已按窗口外排除；Smithsonian 报道 TECH-124 已按领域外排除）的官方复盘文，排除入账。news/ 路径 0 触碰。
- 付费墙口径：The Information 窗口内 20 条中 14 条付费墙单源逐条评估排除（bytedance-ceo 亦未获独立来源核验）；crypto/nyt 两条经一手来源核验后作为事件 secondary 收录。
- T3：arXiv 三通道 12-08 正常批次（cs.AI 901/cs.CL 375/cs.LG 927），无高热度单篇入选；hf_papers 12-07 批次 25 篇，Seoul Drive Model（105 赞）/LoopMax（63 赞）未达高热度入选线（排除入账）；MiniMax-M4 事件已在册（TECH-190），HF 重复列入不再入账。
- 维护决定：config/sources.json 本轮无改动（25 源全部可达，无来源触发连续 3 次探测失败降级、无 30 个成功日无产出降级、无替代入口变化、无新来源满足 3 条独立热点引用门槛——本轮引用的 mrbruh.com、aikido.dev、openrouter.ai、lesswrong.com、blog.google 等均为事件一手核验来源，按事件收录不动清单）；故不重写清单、不生成备份、不重新生成展示版。
- 候选观察：xai、perplexity、uber、doordash、linear、sequoia、jiqizhixin、qbitai、stratechery、benevans 保持 candidate，本轮未探测。
- 入口迁移跟踪：mistral（rss.xml）连续第 29 轮正常；sierra（rss.xml）连续第 20 轮正常；theinformation（/feed，Atom）连续第 26 轮正常；meta_ai/scale/cursor/a16z HTML 入口本轮均 200 可解析。
- 台账更新：processed-urls.json +23 published / +50 excluded；source-health.json 25 源覆盖为本轮结果（last_run 2026-12-09T00:50Z）；daily-runs.json 追加 2026-12-09 发布记录（简报 reports/digest-2026-12-09.md，10 条）。


## 2026-12-10（TECH-209）来源维护

- 采集：25/25 启用源全部 HTTP 200 成功采集（窗口 2026-12-08T00:00Z 起 48 小时；RSS/Atom 17、Algolia API 1、HF API 1、Anthropic sitemap 2 条目共用、HTML 4）；无不可达、无解析失败。
- 窗口内产出：10 个事件入选（nvidia-10q-filed-probes-disclosed、hashicorp-hcp-terraform-unauthorized-access、eu-chat-control-trilogue-collapse、aisi-kimi-k31-pro-cyber-ranges、anthropic-libgen-admission-settlement-payouts、anthropic-multi-agent-governance-research、google-anneal-lean4-rust-verification、theta-weights-foundation-model、quantum-ecc-distributed-attack-new-locks、cloudflare-security-audit-skill-v2），简报 reports/digest-2026-12-10.md；processed-urls 新增 28 published / 98 excluded（另 18 条 URL 已在册自动跳过；含 HN >60 分桶逐条评估、TI 付费墙逐条评估、Anthropic sitemap/legal 与 working-papers 触碰核验、scale/cursor/a16z/netflix HTML 窗口外核验、HF 12-08/09 批次逐条评估）。
- 窗口边界特例：anthropic-libgen-admission-settlement-payouts 的诉状（12-04 递交）与 Bloomsbury 首笔付款公告（12-07）均为窗口外原发，按 12-08/09 报道与 HN 505 分广泛传播口径收录并标注；netflix to-catch-an-uplift 原发 12-07T17:01Z 窗口外（HN 提交滞后），排除入账。
- Anthropic 口径说明：sitemap 窗口内 6 条 lastmod 触碰全部核验——multi-agent-governance（12-09 datePublished）为新发布入选；working-papers/2026-01（08-12 原发）与 2026-02（09-09 原发）为旧文触碰、legal/aup 为 TECH-206 已发布事件对应政策页、legal/korea-consent-notice 为法务文案、new-dwarf-planet 已在册，均排除/跳过。news/ 路径 0 触碰。
- 付费墙口径：The Information 窗口内 20 条中 17 条付费墙单源逐条评估排除（nvidia 两简报的事实以 SEC 10-Q/8-K 一手文件与 Reuters/CNBC 核验收录；export-control-bill、amazon-rogue-agents 等政策类未经独立核验维持排除先例）；crypto/nyt 两条已在册。
- T3：arXiv 三通道 12-09 正常批次（cs.AI 474/cs.CL 188/cs.LG 458），无高热度单篇入选（2612.13694 属 quant-ph，经 HN 渠道收录）；hf_papers 12-08 批 50 篇（Vidu S3 211 赞高热但综合位次未入 Top10）、12-09 批 50 篇（top 78 赞未达线），逐条评估排除入账；12-10 批次尚未发布（API 400）。
- 已在册事件去重说明：microsoft-ai-laws（TECH-206 已排除）、muse-ember-1-1（TECH-206 已排除）、gh-secure（TECH-206 已排除）、tesla-spacex 合并（TECH-124 已发布）等本窗口再现条目均按在册口径跳过，未重复入账。
- 维护决定：config/sources.json 本轮无改动（25 源全部可达，无来源触发连续 3 次探测失败降级、无 30 个成功日无产出降级、无替代入口变化、无新来源满足 3 条独立热点引用门槛——本轮引用的 sec.gov、cnbc.com、reuters.com、heise.de、patrick-breyer.de、cyberinsider.com、aisi.gov.uk、torrentfreak.com、bloomsbury-ir.co.uk、weightspacelabs.ai、github.com/google、arxiv.org、soghoian.net、decrypt.co 等均为事件一手核验来源，按事件收录不动清单）；故不重写清单、不生成备份、不重新生成展示版。
- 候选观察：xai、perplexity、uber、doordash、linear、sequoia、jiqizhixin、qbitai、stratechery、benevans 保持 candidate，本轮未探测。
- 入口迁移跟踪：mistral（rss.xml）连续第 30 轮正常；sierra（rss.xml）连续第 21 轮正常；theinformation（/feed，Atom）连续第 27 轮正常；meta_ai/scale/cursor/a16z HTML 入口本轮均 200 可解析。
- 台账更新：processed-urls.json +28 published / +98 excluded；source-health.json 25 源覆盖为本轮结果（last_run 2026-12-10T00:55Z）；daily-runs.json 追加 2026-12-10 发布记录（简报 reports/digest-2026-12-10.md，10 条）。


## 2026-12-11（TECH-212）来源维护

- 采集：25/25 启用源全部 HTTP 200 成功采集（窗口 2026-12-09T00:00Z 起 48 小时；RSS/Atom 14、Algolia API 1、HF API 1、Anthropic sitemap 2 条目共用、HTML 4）；无不可达、无解析失败。首轮 deepmind 返回压缩体、techcrunch 反爬页、hn_algolia 参数误用，均复核修正后 200 正常数据；首轮部分后台任务文件误落仓库根目录，已移入 data/2026-12-11/，git status 保持干净。
- 窗口内产出：10 个事件入选（us-open-weights-bills-trace-safe-ai、nemesiis-exploitation-fortinet-cisco-alerts、cloudflare-1111-belgium-withdrawal、deepseek-250b-ipo-star、gitlab-hidden-ai-context-injection、cloudflare-artifacts-ga-40m-repos、qwen-svg-unified-code-generation、gemini-transcribe-1-live-1、github-may-incident-final-report、alphafold-kinome-release），简报 reports/digest-2026-12-11.md；processed-urls 新增 30 published / 约 70 excluded（另约 25 条 URL 已在册自动跳过；含 HN >60 分桶逐条评估、TI 付费墙逐条评估、Anthropic sitemap/legal 与 working-papers 触碰核验、HF 12-09 批次逐条评估）。
- 在册排除口径修正说明：NemesIIS（CVE-2026-142748）12-10 轮曾按低热度研究（71 分）排除；本轮 12-09 起事件实质升级（公开 PoC、Huntress 遥测约 3,247 台服务器受累、CISA 12-10 警报），按升级后事实重新收录为事件 2，与 Fortinet FG-IR-26-290、Cisco cisco-sa-esa-code-inj 合并为"披露即被扫"安全事件条目，均以官方 PSIRT/警报一手核验。
- 窗口边界特例：qwen-svg 仓库 created_at 2026-12-08T14:10Z（窗口外），博客/报告与 HN 617 分传播在窗口内（12-10），按 LibGen 先例收录并标注；SAFE AI Act 讨论草案原发 12-02（窗口外），作为 TRACE Act（12-09 提出）同一立法主题的背景收录并标注。
- 核验口径：TRACE Act 经 Congress.gov H.R.11301 与 Gottheimer 办公室公告一手核验（Semafor 佐证）；DeepSeek IPO 经 Reuters 独家（Straits Times/SCMP 转载）核验，估值与时间表标注"未最终确定"；GitLab ai-context 经原始博客+GitLab 文内回应+多源报道核验；Gemini Transcribe 经 blog.google/DeepMind 模型卡一手核验；AlphaFold Kinome 经 DeepMind 页面 datePublished（12-10T14:00Z）核验；GitHub 5 月事件最终报告经官方博客 datePublished（12-10T22:01Z）核验；Cloudflare 两篇经官方博客核验（belgium 12-10T10:00Z、artifacts 12-10T14:02Z）。
- Anthropic 口径说明：sitemap 窗口内 10 条 lastmod 触碰全部核验——acceleration-in-ai-capabilities（12-10 datePublished）与 features/81k-interviews 为新页，评估排除入账；legal/privacy 与 working-papers/2026-04 触碰排除；2026-01~03、multi-agent-governance、new-dwarf-planet、korea-consent-notice 已在册。news/ 路径 0 触碰。
- 付费墙口径：The Information 窗口内 20 条中 12 条付费墙单源逐条评估排除（congress-export-control、nadella-agent-controls、thinking-machines-palantir 等未经独立核验维持排除先例）；nscale-anyscale/jensen-pay-cut/nvidia-filing/export-control-bill 4 条已在册。
- T3：arXiv 三通道 12-10 正常批次（cs.AI 406/cs.CL 155/cs.LG 388），无高热度单篇入选；hf_papers 12-09 批 20 篇（top 52 赞未达线）逐条评估排除，12-10/12-11 批次 API 未返回；Qwen-SVG（T3 模型发布）经 HN 617 分高热入选，Meta Universal Brain（329/217）综合位次未入排除入账。
- 维护决定：config/sources.json 本轮无改动（25 源全部可达，无来源触发连续 3 次探测失败降级、无 30 个成功日无产出降级、无替代入口变化、无新来源满足 3 条独立热点引用门槛——本轮引用的 congress.gov、gottheimer.house.gov、sarajacobs.house.gov、cisa.gov、fortiguard.fortinet.com、cisco.com、blog.cloudflare.com、reuters.com（经转载核验）、blog.dera.page、github.com/QwenLM、blog.google、deepmind.google、github.blog 等均为事件一手核验来源，按事件收录不动清单）；故不重写清单、不生成备份、不重新生成展示版。
- 候选观察：xai、perplexity、uber、doordash、linear、sequoia、jiqizhixin、qbitai、stratechery、benevans 保持 candidate，本轮未探测。
- 入口迁移跟踪：mistral（rss.xml）连续第 31 轮正常；sierra（rss.xml）连续第 22 轮正常；theinformation（/feed，Atom）连续第 28 轮正常；meta_ai/scale/cursor/a16z HTML 入口本轮均 200 可解析。
- 台账更新：processed-urls.json +30 published / +70 excluded；source-health.json 25 源覆盖为本轮结果（last_run 2026-12-11T00:55Z）；daily-runs.json 追加 2026-12-11 发布记录（简报 reports/digest-2026-12-11.md，10 条）。

## 2026-12-12（TECH-215）采集轮维护

- 采集窗口 2026-12-10T00:00Z 起 48h；25 个启用源全部探测，全部可达（HTTP 200）。原始抓取存本地 data/2026-12-12/（不入 Git）。
- 深度轮异常记录：deepmind RSS 首轮解析报 invalid token，原始字节重抓后解析成功（内容正常，入口不变，非降级信号）；meta_ai/scale/cursor/a16z 为 HTML 机读，无窗口内可发布条目（cursor 最新 lastmod 12-07 在窗口外）。
- HF Daily Papers API 返回 50 条，批次跨度 12-04~12-09，12-10/12-11 批次连续两日未返回（与 TECH-212 轮一致）；不作为源故障，继续观察。
- 维护决定：**config/sources.json 本轮无需改动**——无源触发降级/恢复阈值，无新入口迁移，无新来源达到纳入评估条件；不重写清单、不生成同内容备份。健康明细见 state/source-health.json（本轮覆盖）。
- 去重与转正：本日新增 published 24 条、excluded 34 条；acceleration-in-ai-capabilities、working-papers/2026-04（TECH-212 曾以"原发日期未确认"排除）、stripe-claude-duet（TECH-212 位次排除）三 URL 由 excluded 转为 TECH-215 published（同 URL 唯一，最新决定覆盖，无重复条目）；TECH-212 既有 excluded 条目（jensen-plan、nscale、google-resign 等）保持不变，事件升级内容以新 URL 发布。

## 2026-12-13（TECH-219）采集轮维护

- 采集窗口 2026-12-11T00:00Z 起 48h；25 个启用源全部探测，全部可达（HTTP 200）。原始抓取存本地 data/2026-12-13/（不入 Git）。arXiv cs.CL/cs.LG 周六批次为空（feed skip days，非故障）；cs.AI 12-12 批次 403 篇正常。
- HF Daily Papers API 本轮返回 50 条：12-10 批次 26 篇首次返回但原发窗口外（不逐条入账），12-11/12-12 批次连续第三日未返回；继续观察，不作源故障。
- Anthropic sitemap 窗口内 7 条 lastmod 触碰核验：risk-report-updates、model-hardware-standard 均为 TECH-215 已发布事件对应页；其余 5 条为 /news、/、/podcast×3 索引/播客列表页，排除入账。research/ 路径 0 新触碰。
- T1 排除口径说明：TECH-215 当日按"位次未入"排除的 5 条窗口内条目（deepmind canos、cloudflare infire、meta psival、netflix model-serving、msresearch neurips）本轮窗口再现，维持排除不重复发布；sierra unity、openai mozilla/astra、cloudflare pq-your-domain 已发布，跳过。
- 付费墙口径：The Information 窗口内 9 条逐条评估排除（3 条关联 TECH-215 已在册事件，6 条付费墙单源未核验维持排除先例）。
- HN 口径：front_page 30 条 + search_by_date points>60 100 条逐条评估；TECH-215 轮已排除条目（MSNightmare、IBM/HashiCorp 推文、DRM 轶事、Crush、Radius、passport、franzbruckhoff 推文等）维持排除；新评估排除 34 条（含 trustmebro 讽刺文 1144 分、ClojureNative、Cosmopolitan 5.0、Asterisk diplomats、Apple wiki、HN >60 分项目帖等）。
- Anthropic alignment 子域说明：alignment.anthropic.com/2026/pretraining-misalignment（页面标注 12-09 发布，HN 12-11 传播入窗口）经 alignment.anthropic.com 一手核验后按"广泛传播+一手"口径收录（LibGen 先例），发布时间已标注；该子域为 Anthropic 官方对齐团队博客，归属 anthropic_research 同源覆盖，不新增来源。
- T3：arXiv cs.AI 周六批次 403 篇标题扫描无高热单篇；hf_papers 窗口内 0 条。
- 维护决定：**config/sources.json 本轮无需改动**——25 源全部可达，无源触发连续 3 次探测失败降级、无 30 个成功日无产出降级、无替代入口变化、无新来源满足 3 条独立热点引用门槛（本轮引用的 math.mit.edu、github.com/openai、alignment.anthropic.com、openwall.com、subjective.work、danshapiro.com、home-assistant.io、trailofbits.com、nabucasa.com、wsj.com、moreisdifferent.blog、blacklight.science、portablemarkdown.com、trustmebrocertificateauthority.com 等均为事件一手核验来源，按事件收录不动清单）；故不重写清单、不生成备份、不重新生成展示版。
- 候选观察：xai、perplexity、uber、doordash、linear、sequoia、jiqizhixin、qbitai、stratechery、benevans 保持 candidate，本轮未探测。
- 入口迁移跟踪：mistral（rss.xml）连续第 32 轮正常；sierra（rss.xml）连续第 23 轮正常；theinformation（/feed，Atom）连续第 29 轮正常；meta_ai/scale/cursor/a16z HTML 入口本轮均 200 可解析（scale 最新 12-06、cursor 最新 12-07、a16z 最新 11-18，窗口外）。
- 台账更新：processed-urls.json +27 published / +34 excluded（另 6 条已在册自动跳过）；source-health.json 25 源覆盖为本轮结果（last_run 2026-12-13T00:35Z）；daily-runs.json 追加 2026-12-13 发布记录（简报 reports/digest-2026-12-13.md，10 条）。

## 2026-12-14（TECH-222）采集轮维护

- 采集窗口 2026-12-12T00:00Z 起 48h；25 个启用源全部探测，全部可达（HTTP 200）。原始抓取存本地 data/2026-12-14/（不入 Git）。arXiv cs.AI/cs.CL/cs.LG 周日批次为空（feed skip days，非故障）。
- HF Daily Papers API 本轮返回 50 条，批次仍为 12-10 及更早（原发窗口外，TECH-219 轮已核）；12-11/12-12 批次连续第四日未返回；继续观察，不作源故障。
- Anthropic sitemap 窗口内 0 条 lastmod 触碰（最大 12-11T23:23Z podcast 列表页，已在册）；research/ 路径 0 新触碰。
- T1 排除口径：TECH-215/219 轮按"位次未入"排除的窗口外条目（deepmind canos、meta psival、netflix model-serving、msresearch neurips 等）本轮已出窗；sierra unity、openai astra/mozilla 已发布，跳过。
- 事件一手核验来源说明：本轮引用的 azure.status.microsoft、binary.ninja（Vector 35 官方博客，HDCP 事件一手）、air.security（AIR 研究实验室，AI Hulud 一手披露）、institute.anthropic.com（Anthropic 官方研究院子域，490k 调查分析页，归属 anthropic 同源覆盖，不新增来源）、safe-c-project.github.io、sid.ai、gravitylinux.org、blogs.windows.com/msedgedev、digitimes.com、github.com/pirateface 等均为事件一手核验来源，按事件收录不动清单。
- 窗口边界口径：binary.ninja（12-10 原发）、msedgedev PWA（12-10 原发）、institute.anthropic.com 分析页（12-10 标注，TC 12-13 报道）、巴克莱会议希捷表态（DigiTimes 12-10 报道）均为"原发出窗、HN/TC/TH 传播 12-12~12-13 在窗"，沿用"广泛传播+一手"先例收录并在简报标注原发时间；arxiv/hf 无窗口内新条目。
- HN 口径：front_page 30 条 + search_by_date points>60 150 条逐条评估；TECH-215/219 已排除条目（alzheimers 713 分、diplomats、cat-petting 505 分等已在册）维持排除；新评估排除 50 条（Ask HN 讨论×4、iforgot 503、white-christmas、bosch EMFI 复现 2021 已知手法、观点文与趣味移植帖等）；发布 9 条 HN 事件链接。
- 付费墙口径：The Information 窗口内 4 条逐条评估（oracle/micron 日历、nvidia 租卡付费墙单源排除，2 条已在册）；FT 得州数据中心付费墙单源排除。
- 维护决定：**config/sources.json 本轮无需改动**——25 源全部可达，无源触发连续 3 次探测失败降级、无 30 个成功日无产出降级、无替代入口变化、无新来源满足 3 条独立热点引用门槛；故不重写清单、不生成备份、不重新生成展示版。
- 候选观察：xai、perplexity、uber、doordash、linear、sequoia、jiqizhixin、qbitai、stratechery、benevans 保持 candidate，本轮未探测。
- 入口迁移跟踪：mistral（rss.xml）连续第 33 轮正常；sierra（rss.xml）连续第 24 轮正常；theinformation（/feed，Atom）连续第 30 轮正常；meta_ai/scale/cursor/a16z HTML 入口本轮均 200 可解析（scale 最新 12 月上旬、cursor 最新 12-07、a16z 无近窗内容，窗口外）。
- 台账更新：processed-urls.json +25 published / +56 excluded；source-health.json 25 源覆盖为本轮结果（last_run 2026-12-14T00:10Z）；daily-runs.json 追加 2026-12-14 发布记录（简报 reports/digest-2026-12-14.md，10 条）。

## 2026-12-15（TECH-225）采集轮维护

- 采集窗口 2026-12-13T00:00Z 起 48h；25 个启用源全部探测，全部可达（HTTP 200）。原始抓取存本地 data/20261215/（不入 Git）。arXiv cs.AI/cs.CL/cs.LG 周一批次正常（381/149/360 篇）。
- 抓取异常记录（均单次、不降级）：deepmind RSS 首轮返回 gzip 原始字节未解压，`--compressed` 重抓解析成功（内容正常）；techcrunch RSS 首轮浏览器 UA 403（Cloudflare 反爬），Googlebot UA 重抓 200 成功。两入口不变。
- Anthropic sitemap 窗口内 5 条 lastmod 触碰核验：model-hardware-standard（TECH-215 已发布）、working-papers/2026-04（TECH-215 已发布）、working-papers/2026-03（页面标注 12-07 发布，超窗）、legal/consumer-terms 与 legal/linked-identity-terms（条款页，排除）；research/ 路径 0 条窗口内新发布。
- T1 口径：openai 窗口内 5 条（skydive 发布，insurance 随笔/norad 营销/preserving 长文/coderabbit 客户案例排除）；cloudflare 2 条（产品 GA 与条款更新排除）；vercel 5 条 changelog（deepseek-gateway 计入 deepseek 事件，其余排除）；scale 1 条合作 PR 排除；meta_ai/cursor/a16z/sierra/mistral/github/shopify/netflix/airbnb 窗口内 0 条。
- HN 口径：front_page 30 条逐条评估；发布 4 条 HN 事件链接（deepseek 1800 分全站第一、hashicorp 524、skydive 912、gemini agent 365）；antigravity CLI 287GB（471 分）评估排除（单点工程缺陷报告）；M365 服务降级排除（量级低于 HashiCorp 事件）。
- 付费墙口径：The Information 窗口内 11 条逐条评估：6 条计入选定事件 secondary（skydive/gemini/oracle/fmv-act/asml；voice-tool 经标题与时间核验并入 skydive 同事件），math-riemann 同事件已在册（12-13 openai/math），neurips/2027/perplexity-security 付费墙单源排除。
- T3：arXiv 三目录标题扫描无高热单篇；hf_papers 50 条最高热度 LingSante-3.1-flash（127 赞）无独立一手来源与广泛讨论，未达收录线，0 条发布。
- 维护决定：**config/sources.json 本轮无需改动**——25 源全部可达，无源触发连续 3 次探测失败降级、无 30 个成功日无产出降级、无替代入口变化、无新来源满足 3 条独立热点引用门槛（本轮引用的 banks.senate.gov、oracle.com、status.hashicorp.com、gemini.google、api-docs.deepseek.com、news.bloomberglaw.com、thehill.com、semafor.com、status.cloud.microsoft 等均为事件一手核验来源，按事件收录不动清单）；故不重写清单、不生成备份、不重新生成展示版。
- 候选观察：xai、perplexity、uber、doordash、linear、sequoia、jiqizhixin、qbitai、stratechery、benevans 保持 candidate，本轮未探测。
- 入口迁移跟踪：mistral（rss.xml）连续第 34 轮正常；sierra（rss.xml）连续第 25 轮正常；theinformation（/feed，Atom）连续第 31 轮正常；meta_ai/scale/cursor/a16z HTML 入口本轮均 200 可解析（scale 窗口内 1 条 PR、cursor 最新 12-07、a16z 最新 11-18，窗口外）。
- 台账更新：processed-urls.json +25 published / +21 excluded（另 working-papers/2026-03 已在册自动跳过）；source-health.json 25 源覆盖为本轮结果（last_run 2026-12-15T00:30Z）；daily-runs.json 追加 2026-12-15 发布记录（简报 reports/digest-2026-12-15.md，10 条）。

## 2026-12-16（TECH-228）采集轮维护

- 采集窗口 2026-12-14T00:00Z 起 48h；25 个启用源全部探测，全部可达（HTTP 200）。原始抓取存本地 data/2026-12-16/（不入 Git）。arXiv cs.AI/cs.CL/cs.LG 批次正常（751/339/836 条标题扫描）。
- 抓取异常记录（均单次、不降级）：deepmind 首轮返回未解压压缩字节，`--compressed` 重抓成功（博客自 12 月起迁至 blog.google，列表页仅标注月份，逐条 curl 核验 datePublished）；hn.algolia 窗口过滤需用 created_at_i（Unix 秒）而非 created_at 字符串，重查成功。两入口不变。
- Anthropic sitemap 口径：news 页窗口内 2 条（deceptive-recruitment-russia、policy-principles-embedded-evaluators，均 12-15）；research 页窗口内 1 条（economic-index-december-2026-report，例行月报排除）；news 页 Fable 5.2/Mythos 5.2 推荐位为 2026-11-09 旧发布（TECH-115 已在册，页面 datePublished 核验确认），不作为新条目。
- T1 口径：openai 窗口内 10 条（dynamic-weird-machine-programming 发布；preserving-human-understanding 在册排除、enterprise-ai-2027/judgement-bubble 排除、其余客户案例/节日营销排除）；netflix 窗口内 2 条（isolating-observing 与 genai-requests，合并 1 事件入选，content:encoded 全文核验）；cloudflare 博客 2 条产品/条款文排除、86 亿美元协议经官方 press 页与 SEC 8-K（12-10 签署）核验入选；sierra browser-tasks 入选；github copilot-fusion 能耗文、vercel flags 性能文位次未入；mistral（最新 12-03）/shopify（12-08）/cursor（11-13）/airbnb（11-17）/meta_ai（12-08 超窗）/msresearch（NeurIPS 综述无日期）/scale 0 条窗口内新发布。
- HN 口径：窗口内 points>100 共 60 条逐条评估；发布 hotd0g 事件 HN 链接（1648 分/830 评）；评估排除 github-sponsors 拖欠款 1755 分（同平台 TECH-212 已发布收费 bug 事件线，T1 优先下位次未入）、astra 评测 896 分（原文 12-13 超窗）、arm 许可 935 分、openpilot 493 分、beal 猜想 158 分（同库预印本线）、Ask HN×3 等。
- 付费墙口径：The Information 窗口内 20 条逐条评估：2 条计入 secondary（nvidia-halts、cloudflare-8p6b）；mercor 两连爆、copilot 8000 万周活、openai 提议联邦机构、exa 翻倍、nvidia 租卡分析等付费墙单源排除。
- T3：arXiv 三目录标题扫描无高热单篇；hf_papers 48 个 id 无独立一手来源与广泛讨论条目，0 条发布。
- 同事件去重：TC 12-15 对 AI-Hulud 的报道（air.security 一手 TECH-222 已发布）不重复入账；oracle "fully funded"（TECH-225 财报线）不重复入账；TRACE 法案反对运动 TECH-225 背景已提及。
- 维护决定：**config/sources.json 本轮无需改动**——25 源全部可达，无源触发连续 3 次探测失败降级、无 30 个成功日无产出降级、无替代入口变化、无新来源满足 3 条独立热点引用门槛（本轮引用的 reuters.com、blog.google、developer.nvidia.com、cloudflare.com/press、sec.gov、allstateinvestors.com、github.com/lostfnm、allstate SEC、anthropic.com、oai.link、netflixtechblog.com、sierra.ai、openai.com、air.security 既有在册等均为事件一手核验来源，按事件收录不动清单）；故不重写清单、不生成备份、不重新生成展示版。
- 候选观察：xai、perplexity、uber、doordash、linear、sequoia、jiqizhixin、qbitai、stratechery、benevans 保持 candidate，本轮未探测。
- 入口迁移跟踪：mistral（rss.xml）连续第 35 轮正常；sierra（rss.xml）连续第 26 轮正常；theinformation（/feed，Atom）连续第 32 轮正常；meta_ai/scale/cursor/a16z HTML 入口本轮均 200 可解析（a16z 无近窗内容）。
- 台账更新：processed-urls.json +50（published 20 / excluded 30，另 3 条已在册自动跳过）；source-health.json 25 源覆盖为本轮结果（last_run 2026-12-16T00:40Z）；daily-runs.json 追加 2026-12-16 发布记录（简报 reports/digest-2026-12-16.md，10 条）。

## 2026-12-17（TECH-231）采集轮维护记录

- 窗口：2026-12-15T00:00Z 起 48h；采集时间 2026-12-17T00:00Z-01:20Z（Asia/Shanghai 08:00-09:20）。25 个启用来源全部可达（T1 17 源、T2 4 源、T3 4 源；RSS/Atom 13、HTML 11、Algolia API 1），无 HTTP/解析失败，无付费墙/限流/反爬变化。
- 发布：Top 10（google-gemini-titanium、oif-open-letter-congress、annas-archive-shutdown、openpilot-1-0、google-ftc-1b-schools、gemini-live-duplex-1、meta-muse-video2-image2、redis-breach-ci-compromise、databricks-236b-unity-ontology、tsmc-texas-2nm-fab）。简报 reports/digest-2026-12-17.md（10 条）。
- T1 口径：deepmind 页顶两个 12 月条目经 blog.google RSS 与文章页核验为 12-16 发布（Gemini Titanium、Gemini Live 1/Duplex 1）；meta_ai 页顶 Muse Video 2/Image 2 文章页核验 12-16 发布；anthropic_news 页顶 Fable 5.2/Mythos 5.2 推荐位经文章页核验为 11-09 旧发布（TECH-115 在册），不计新条目；mistral（最新 12-03）/shopify（12-08）/cursor（11-13）/airbnb（11-17）/msresearch/scale/stripe/netflix（12-15 在册）窗口内无新发布。
- HN 口径：窗口内 points>100 共约 100 条逐条评估；4 个事件以一手来源入选并计 HN secondary（titanium 621 分、oif 公开信 1161 分、openpilot 1095 分、Anna's Archive 2070 分当日第一、redis 228 分、ftc 546 分、live-duplex 205 分、muse video 7 分）；评估排除 krebsonsecurity 500 分、radiologists 559 分、own-your-phone 567 分、opensky 413 分（Skydive 衍生线）、fast.ai 339 分（原文 12-09 超窗）、DeepSeek Flash 第三方基准 ×2（同事件线在册）、iOS 摄像头 CVE 292 分等。
- 付费墙口径：The Information 窗口内 20 条逐条评估，3 条计入 secondary（titanium/tsmc/databricks）；fireworks 320 亿、SpaceX-Broadcom、meta token 预算、OpenAI 春季 IPO 等付费墙单源排除；apple-micron（85 亿，Apple Newsroom/美光双一手）已评估，位次未入。
- T3：arXiv 三目录标题扫描无高热单篇；hf_papers 12-15/16 两榜 36 个 id 无独立一手来源与广泛讨论条目，0 条发布。
- 同事件去重：TC coding-agents 攻击分析（air.security 一手 TECH-222 在册）、Muse 印度扩展（CMA/WhatsApp 线 TECH-228 在册）、DeepSeek Flash 基准（TECH-228 发布线）、opensky（Skydive 线 TECH-228）不重复入账。
- 维护决定：**config/sources.json 本轮无需改动**——25 源全部可达，无源触发连续 3 次探测失败降级、无 30 个成功日无产出降级、无替代入口变化；本轮事件一手核验来源（blog.comma.ai、openintelligence.foundation、annas-archive.gl、ftc.gov、redis.io、databricks.com、pr.tsmc.com、gov.texas.gov、apple.com/newsroom、krebsonsecurity.com、radaibench.org 等）均为单事件一手核验，未构成"已启用 T2 中至少 3 条独立热点条目引用"的加源门槛，无新来源纳入、无候选转正；故不重写清单、不生成备份、不重新生成展示版。
- 候选观察：xai、perplexity、uber、doordash、linear、sequoia、jiqizhixin、qbitai、stratechery、benevans 保持 candidate，本轮未探测。
- 入口迁移跟踪：mistral（rss.xml）连续第 36 轮正常；sierra（rss.xml）连续第 27 轮正常；theinformation（/feed，Atom）连续第 33 轮正常；meta_ai/scale/cursor/a16z HTML 入口本轮均 200 可解析。
- 台账更新：processed-urls.json +91（published 33 / excluded 58，另 4 条已在册自动跳过；updated_at 2026-12-17T01:20:00Z）；source-health.json 25 源覆盖为本轮结果（last_run 2026-12-17T01:20Z）；daily-runs.json 追加 2026-12-17 发布记录（简报 reports/digest-2026-12-17.md，10 条）。

## 2026-12-18（TECH-234）采集轮维护记录

- 窗口：2026-12-16T00:00Z 起 48h；采集时间 2026-12-18T00:00Z-01:00Z（Asia/Shanghai 08:00-09:00）。24 个启用来源中 23 个成功探测（HTTP 200），sierra 连续 3 次抓取 HTTP 500（单次规则，不降级、不入 processed-urls，下次重试）；无付费墙/限流/反爬变化。原始抓取存本地 data/2026-12-18/（不入 Git）。
- 发布：Top 10（mistral-5、claude-conjectures、muse-realtime-voice、webmcp、mhs-arm、oai-election-report、claude-voice-tasks、copilot-fusion-qa、rune-electron、dirty-wrap）。简报 reports/digest-2026-12-18.md（10 条）。
- T1 口径：anthropic_news 页顶 featured 三条 IPO 文（roadshow 11-10/prices 11-18/close 11-20，datePublished 核验）为旧发布不计新条目；Claude Conjectures 文章页 <time dateTime="2026-12-17"> 核验（页面 featured 位标注 12-18 为栏目日期）；MHS/Arm datePublished 12-16 核验；meta_ai muse-realtime-voice datePublished 12-17 核验；mistral-5 datePublished 12-17T12:00Z 核验（页面正文 JS 渲染，事实经 TC 署名采访补充）；stripe atlas-10-year-census datePublished 12-17 核验；vercel webmcp 12-16 核验。
- HN 口径：front_page 30 + 48h≥80 分 100 条去重 106 条逐条评估；4 个事件以一手来源入选并计 HN secondary（mistral-5 860 分、rune-electron 774 分、dirty-wrap 636 分、claude-conjectures 444 分）；评估排除 google-ftc 617 分（TECH-231 同事件已发布）、allstate（TECH-231 已覆盖）、canarics GCP 封号 386 分（个案）等；HN objectID 经 Algolia 复查核验后写入简报，未凭记忆推断。
- 付费墙口径：The Information 窗口内 20 条逐条评估，0 条计入 secondary（muse-enterprise 并入 muse-realtime-voice 背景标注为 TI 报道）；microsoft-copilot-figure、anthropic-eating-it 等付费墙单源排除。
- T3：arXiv 三目录窗口内 919 条标题扫描无高热单篇；hf_papers 12-16/17 两榜 40 个 id 评论数≤4，无广泛讨论条目，0 条发布（T3 不凑数）。
- 同事件去重：TC mistral-takes-aim / metas-muse-voice 并入对应一手条目；google-ftc、allstate、muse-glasses、state-ags、vercel-kernel、github-evals、cloudflare×3、meta-muse-video2 等已在册自动跳过。
- 维护决定：**config/sources.json 本轮无需改动**——23 源可达，无源触发连续 3 次探测失败降级（sierra 单轮失败不计）、无 30 个成功日无产出降级、无替代入口变化、无新来源满足加源门槛；故不重写清单、不生成备份、不重新生成展示版。
- 候选观察：xai、perplexity、uber、doordash、linear、sequoia、jiqizhixin、qbitai、stratechery、benevans 保持 candidate，本轮未探测。
- 入口迁移跟踪：mistral（rss.xml）连续第 37 轮正常；sierra（rss.xml）本轮 3×500，恢复验证从下轮重新计数（原连续 27 轮正常记录保留）；theinformation（/feed，Atom）连续第 34 轮正常；meta_ai/scale/cursor/a16z HTML 入口本轮均 200 可解析。
- 台账更新：processed-urls.json +44（published 16 / excluded 28，另 4 条已在册自动跳过；updated_at 2026-12-18T01:05:00Z）；source-health.json 25 源覆盖为本轮结果（last_run 2026-12-18T01:00Z，sierra 本轮 blocked）；daily-runs.json 追加 2026-12-18 发布记录（简报 reports/digest-2026-12-18.md，10 条）。

## 2026-12-19（TECH-236）每日采集健康与维护

- 采集：25 个启用源全部探测，入口均可达且可解析（HTTP 200）。窗口（2026-12-17T00:02Z 起 48h）内有产出的源：openai(7)、hn(90 去重)、techcrunch_ai(20)、theinformation(17)、vercel(11)、arxiv_csai/cscl/cslg(日更)、meta_ai(1)、github(2)、mistral(1)、cloudflare(1)；其余源最新条目在窗口外，入口正常。逐源证据见 state/source-health.json。
- 发布：Top 10 入选（gemini-helium、gpt-live-1-2、muse-glimmer-1-5、anthropic-rattle、openai-etched-kimi-k3-kernel、openai-agent-oversight-measure、opus5-5-guardrail-controversy、1leak-1password-autofill、nomodem-esp32-lte、ai-benchmarks-critique）；同日重复事件（mistral-5、claude-conjectures、redis-breach、copilot-fusion 等）对照 processed-urls 去重。
- sierra 恢复验证：12-18 三次 HTTP 500 后，本轮 https://sierra.ai/rss.xml 返回 200 且可解析（160 条，最新 2026-12-16T21:36Z），恢复验证第 1/2 次；健康记 ok（观察中），连续 2 次可达后正式解除。
- T3（arxiv×3、hf_papers）：窗口内未出现有广泛讨论的高热度论文/模型，按规则不凑数，未收录。
- config/sources.json：本轮无入口/状态改动，不重写、不生成备份、不重新生成展示版。
- 降级/删除：无。

## 2026-12-20（TECH-240）

- 采集窗口 2026-12-18T00:02Z 起 48h；25 个启用来源全部探测：25 ok / 0 blocked / 0 paywall（arXiv 三个分区周日无 announce，rss 200 空列表，计 ok）。
- config/sources.json 无改动：本轮无来源达到降级/迁移/新增触发条件，未创建备份、未重写清单。
- sierra：连续第 2 次验证可达（12-19 轮 rss 200 + 本轮 rss 200 可解析 160 条），恢复验证 2/2 完成，解除 blocked 观察。
- 抓取异常记录：techcrunch/airbnb/arxiv 首次抓取超时或失败，重试成功；netflix 正文页直抓被 Cloudflare 拦截，内容取自官方 RSS（不影响采集完整性）。
- 本轮健康结果覆盖写入 state/source-health.json（last_run 2026-12-20T00:02Z）。

## 2026-12-21（TECH-243）每日采集健康与维护

- 采集窗口 2026-12-19T00:02Z 起 48h；25 个启用来源全部探测成功（HTTP 200）：25 ok / 0 blocked / 0 paywall。窗口内计数：hn 89（去重后）、hf_papers 58、techcrunch_ai 6、theinformation 8（含 5 条已在册）、netflix 1（已在册）；其余源窗口内 0 条。arXiv 三分区 rss 200 空列表（announce 暂停期，同 TECH-240 周日口径计 ok）。抓取异常：techcrunch 文章页直抓 403（反爬），事实经 TC 官方 RSS content 字段核验；无付费墙/限流变化。原始抓取存本地 data/2026-12-21/（不入 Git）。
- 发布：Top 9 入选（openai-bsd-rank-proof、us-senate-chip-export-controls、anthropic-backlash-escalation、gemini-chat-titles-leak、cloudflare-fingerprint-block、ts-content-mappers、google-spannercg、openai-eim1-goal-drift、casado-westworld-persistent-world）；不足不凑数。简报 reports/digest-2026-12-21.md（9 条）。
- 窗口边缘口径：lexuge/robotic、geohot、gemini-titles、bsd 两帖等 HN 讨论均在窗口内（12-20）；引用的一手/旧文按其真实日期在条目内如实标注（如 lukasschwab 文 12-15、TS 7.1 公告 12-17、quin.fyi 12-18）。GitLab PQ SSH（一手 12-18T12:00Z）、Mistral 5 Architecture Notes（12-18T14:51Z 且同事件已发布）、OpenDingo 研究（11-27）等窗口外条目评估排除并逐条入账。
- 同事件/已在册去重：openai/math 仓库本体已于 TECH-219（12-13）发布，本轮仅以"新增 BSD 秩猜想证明"（family 386，12-19 history.md 标注）为新事件入账；quin.fyi 盲人开发者工作流及其 HN 讨论维持 TECH-240 排除（位次未入、热度无实质变化）；Don't Pay Claude API Rates（TECH-240 曾以位次未入排除）因热度升至 954 分/430 评且构成护栏风暴组成部分，作为条目3 secondary 并入；muse-video2 模型页重提交、vercel Muse Gateway changelog 等在册跳过。
- T3（arxiv×3、hf_papers）：窗口内无有广泛讨论的高热度论文（唯一高热 2612.* 论文即 BSD 秩猜想，经 openai 一手源入账），0 条发布，不凑数。
- config/sources.json：本轮无入口/状态改动，不重写、不生成备份、不重新生成展示版。25 源无降级/迁移/新增触发条件。
- 候选观察：xai、perplexity、uber、doordash、linear、sequoia、jiqizhixin、qbitai、stratechery、benevans 保持 candidate，本轮未探测。
- 台账更新：processed-urls.json +73（published 23 / excluded 50；updated_at 2026-12-21）；source-health.json 25 源覆盖为本轮结果（last_run 2026-12-21T00:45Z）；daily-runs.json 追加 2026-12-21 发布记录（简报 reports/digest-2026-12-21.md，9 条）。

## 2026-12-22（TECH-246）采集健康与维护记录

- 采集窗口：2026-12-20T00:05Z 起 48h；采集执行 2026-12-22T00:05Z-01:15Z（Asia/Shanghai 08:05-09:15）。
- 25 个启用源全部可达（HTTP 200），无失败、无限流；产出 10 条简报（10 事件，primary 13 + secondary 21 入账，excluded 32 项评估入账）。
- 各源要点：anthropic_news 3 条/发布 3；anthropic_research 1 条/发布 1；openai 4 条/发布 4；hn 窗口内去重 83 条/事件发布 5；techcrunch_ai 16 条/secondary 发布 5；theinformation 10 条新增全付费墙排除；vercel 9 条 changelog 整体排除；arxiv 三列表全量可读但 HN 交叉检索无 >30 分讨论（T3 不取）；hf_papers 136 链接无高热讨论（T3 不取）；deepmind/meta_ai/msresearch/mistral/sierra/shopify/airbnb/stripe/cursor/scale/github/netflix/cloudflare/a16z 窗口内 0-2 条并逐条评估。
- 异常与处理：deepmind RSS 本轮返回 gzip 编码体，--compressed 重取解决（入口无变化，仅记录采集方法证据）；cursor sitemap lastmod 全站统一无日期，按既有方法逐篇文章页核验 datePublished。
- 维护决定：所有来源维持 enabled，无降级/恢复/入口迁移；config/sources.json 本轮无改动 → 按规则不重写、不生成备份、不重新生成展示版。
- 新来源评估触发检查：本窗口 T2 热点引用的非清单一手源（pi.dev、antigravity.google、research.jfrog.com、commontraces.org、muse.ai、jonat.li、simmsreeve.com、micjm.com）各仅 1 条独立热点引用，均不足 3 条门槛，不触发新来源评估。
- 台账更新：state/processed-urls.json 追加 published/excluded（见上）；state/daily-runs.json 追加 2026-12-22（TECH-246，10 条，main）；本文件追加本节。

## 2026-12-23（TECH-249）采集健康与维护记录

- 采集窗口：2026-12-21T00:02Z 起 48h；采集执行 2026-12-23T00:02Z-01:30Z（Asia/Shanghai 08:02-09:30）。
- 25 个启用源全部可达（HTTP 200），无失败、无限流；产出 10 条简报（10 事件，primary 9 + secondary 15 入账；excluded 39 项评估入账）。
- 各源要点：mistral 1 条/发布 1（mistral-discovery，官方博客 12-22T12:00Z）；openai 6 条/发布 1；anthropic_news 0 条、anthropic_research 2 条（12-21 窗口边界 + 12-22 暗物质客座文，均排除）；deepmind 1 条/发布 1；hn 窗口内去重 104 条/事件发布 3（mistral-discovery、kimi-k3-2-flash、aurora-silicon）+ 9 条 secondary；techcrunch_ai 18 条/发布 1（devin-mobile）；theinformation 20 条（1 条作 kimi 条目 secondary，其余付费墙仅标题排除）；github 3 条、cloudflare 4 条（1 发布 + 1 secondary）、netflix 1 条均评估排除；meta_ai/msresearch/sierra/scale/shopify/airbnb/stripe/vercel/cursor/a16z 窗口内 0 条。
- 异常与处理：airbnb 首次抓取失败（连接失败），重试成功；deepmind 文章页 JS 渲染无正文 meta，经 fetch 可读化核验；techcrunch 文章页直抓 403（Cloudflare 反爬），正文经 fetch 可读化核验，入口无变化；openai misalignment 报告旧 URL（本窗口 HN 引用）404，实际 URL 含完整 slug 后缀，已在册条目（TECH-243）未受影响。
- 同事件/已在册去重：EIM1 goal-drift 一手（TECH-243）与 TechCrunch 转述（TECH-246）均在册，本轮 Reuters 转述同样排除；openai-safety-cases-update 为独立新事件入账；Starship Flight 16、CGD 银行、macOS Golden Gate、darktable、tokenizer 分享帖等维持既有排除；cursor joining-spacex 为 12-22 HN 重提交但原文 8-14 发布，窗口外排除。
- 可追溯性把关：Rattle 语言相关（garygitton 审计文 + 推文 230/312 分）无 anthropic.com 官方发布对应，单边分析不采信；The Information 付费墙条目仅以标题评估，不引申细节。
- T3（arxiv×3、hf_papers）：三列表 rss 200 全量可读、hf_papers 52 链接，均无 HN >80 分讨论（唯一高热 2612.32595 仅 44 分），0 条发布，不凑数。
- 维护决定：所有 25 源维持 enabled；无降级/恢复/入口迁移触发；config/sources.json 本轮无改动 → 按规则不重写、不生成备份、不重新生成展示版。
- 新来源评估触发检查：本窗口 T2 热点引用的非清单一手源（kimi.ai/moonshot、aurorasilicon.org、developer.bosch-homecomfortgroup.com、openrouter.ai、claude.com changelog）各仅 1 条独立热点引用，均不足 3 条门槛，不触发新来源纳入评估（继续作为事件一手链接使用）。
- 台账更新：state/processed-urls.json 追加 published 24 / excluded 39（updated_at 2026-12-23）；state/source-health.json 25 源覆盖为本轮结果（last_run 2026-12-23T01:30Z）；state/daily-runs.json 追加 2026-12-23（TECH-249，10 条，main）；本文件追加本节。

## 2026-12-24（TECH-252）采集健康与维护记录

- 采集窗口：2026-12-22T00:02Z 起 48h；采集执行 2026-12-24T00:02Z-01:00Z（Asia/Shanghai 08:02-09:00）。
- 25 个启用源全部可达（HTTP 200；github.blog 首次连接失败，重试成功），无失败、无限流；产出 10 条简报（10 事件，primary 12 + secondary 21 入账；excluded 约 60 项评估入账）。
- 各源要点：anthropic_research 窗口内 3 条/发布 2（golden-library 12-23、oss-scanner-dec-2026 12-22）；openai 3 条（animating-worlds、financial-services 排除，safety-cases 在册）；cloudflare 4 条/发布 1（tepd）+ TechCrunch 3000% 报道入账；hn 窗口内去重 89 条（17 条已在册）/事件发布 6 链接（metr×2、defense-access 1741 分、structured-outputs 565 分、glm-5.4 328 分、mistral-max 399 分排除）；techcrunch_ai 9 条/3 条入账；theinformation 20 条（3 条作 secondary、17 条付费墙标题排除）；vercel 9 条 changelog 整体排除；anthropic_news/deepmind/mistral 窗口内条目均已在册；meta_ai/msresearch/sierra/scale/github/shopify/netflix/airbnb/stripe/cursor/a16z 窗口内 0-1 条并逐条评估。
- 异常与处理：github.blog 首次抓取连接失败（curl 000），重试成功，入口无变化；asml 投资者关系页与 z.ai 博客为 JS 渲染/403，ASML 声明经多源交叉核验（AP/CNBC/Tom's/官方新闻稿镜像），z.ai 博客未能读取正文，GLM-5.4 事实以 HF 仓库（一手）+ HN 讨论核验；techcrunch 文章页直抓 403，正文经 fetch 可读化核验。
- 同事件/已在册去重：mistral-discovery、openai safety-cases、deepmind security-oversight、autonomous-waf、devin-mobile、friend-pendant、muse-talk 等窗口内在册条目跳过；forgejo（12-22 排除）、crypto-notes（12-23 发布）的 HN 重提交/分析文去重跳过；Kimi K3.2 Flash platform docs（HN 469 分）为已发布事件（TECH-249）重提交，排除。
- 可追溯性把关：Defense Access 事实经 Anthropic 官方 CVP 文档/三级 changelog 交叉核验（comentr 一手叙述为个案）；Mistral Max 档 HN 标题中"$1.8k Vibe 用量"口径未获官方页面证实，简报未采用；dev.to 关于 `defense_access` API 参数的说法无官方文档支持，不采信；The Information 付费墙条目仅以标题评估，不引申细节。
- T3（arxiv×3、hf_papers）：三列表 rss 200 全量可读、hf_papers 51 链接，均无 HN >80 分讨论，0 条发布；GLM-5.4 权重发布（HF 仓库一手，HN 328 分）作为高热度模型发布入账，不凑数。
- 维护决定：所有 25 源维持 enabled；无连续失败、无 0 产出累积、无入口迁移触发；config/sources.json 本轮无改动 → 按规则不重写、不生成备份、不重新生成展示版。
- 候选观察：perplexity 官方博客出现新发布（Perplexity for Engineering，HN 仅 37 分），作为候选源活性记录，未达恢复验证条件（需连续 2 次探测可达+人工评估），本轮未探测、保持 candidate；xai/uber/doordash/linear/sequoia/jiqizhixin/qbitai/stratechery/benevans 保持 candidate，本轮未探测。
- 新来源评估触发检查：本窗口 T2 热点引用的非清单一手源（metr.org、comentr.com、z.ai/huggingface GLM、ft.com、the-decoder、vectorware.com、borischerny.com 等）均围绕单事件簇或各仅 1 条独立热点引用，不足 3 条门槛，不触发新来源评估。
- 台账更新：state/processed-urls.json 追加 published 33 / excluded 40（updated_at 2026-12-24，共 5202 条）；state/source-health.json 25 源覆盖为本轮结果（last_run 2026-12-24T01:00Z）；state/daily-runs.json 追加 2026-12-24（TECH-252，10 条，main）；本文件追加本节。

## 2026-12-25（TECH-255）采集轮维护记录

- 采集窗口：2026-12-23T00:02Z 起 48h（Asia/Shanghai 08:02 起）；采集执行 2026-12-25T00:02Z-01:45Z。
- 全部 25 个启用源可达（RSS/Atom/HTML/Algolia API 均 200）；shopify.atom 首次连接 000，重试成功，入口无变化；reuters/uitspraken.rechtspraak/loyal.ai 等候选条目页面反爬（curl 000/403），关键事实经官方裁定书、法院新闻稿、播客页与多家通讯社交叉核验。
- 各源窗口内产出：openai 1 条（EIM-1 sonnet 报告一手）、techcrunch_ai 7 条/2 条入账、theinformation 19 条/4 条入账、vercel 7 条/0 条（全排除）、cloudflare 1 条已在册、hn 窗口内 >80 分 105 条/7 条入账（均 secondary）、anthropic_research 2 条已在册、arxiv×3（453/207/429 条）与 hf_papers（42 链接）无高热讨论 T3 不取、其余 T1 窗口内 0 条。
- 判定说明：EIM-1 sonnet 以 RSS pubDate 2026-12-23T00:00Z 计（窗口起点前 2 分钟，页面日期粒度为日，按窗口内处理）；jensen 访谈一手（No Priors ep192）发布于 2026-12-22T11:00Z，早于窗口起点约 13 小时，入账依据为启用源 hn 在窗口内的 1057 分讨论（12-24T11:33Z），按同事件合并规则以一手访谈为主链接并如实记录原始发布时间；smartthings（11-04 旧公告重提）、tepd/cloudflare3000%/altman-federal-agency/inside-anthropic（TECH-252 已发布）、will-claude-dark-matter（12-23 已排除）按在册去重跳过。
- 异常与处理：rechtspraak 官方裁定书页 curl 直抓不可达，事实经搜索取回的裁定书内容 induk（ECLI:NL:RBAMS:2026:12602，发布 12-24）+ 法院新闻稿 + Reuters/AP/BBC 交叉核验；vectorwire.ai 为聚合简报站，jensen 条目事实以 No Priors 播客页（Apple Podcasts，12-22T11:00Z，39 分钟）为一手锚点；Neutrino-2 精度/速度数据为发布方自报，简报中已标注；The Information 付费墙条目仅以标题评估，openai-wants-go-public 一手条目数字经 TNW/Benzinga/Chosun 转述核验。
- 可追溯性把关：Pentagon 网络战略以 The Record/Defense One/SiliconANGLE 多源交叉（国防部文件未直读，公开摘要表述转引自报道并标注）；Mistral 5 与 Nvidia 联合预训练、情报界雇员与首席合规官为访谈/简报单一来源转述，简报中标注；Opus 5.6 condescending（HN 638 分）为个人博客评测、devin.ai neon-vs-opus（527 分）为厂商自评基准，均排除不入账。
- T3（arxiv×3、hf_papers）：三列表 rss 200 全量可读、hf_papers 42 链接，均无 HN >80 分讨论，0 条发布；小模型发布（Loyal Puli 1.5 117分、NVIDIA Dory2.0 4B 96分）热度不足且核验受限，不凑数排除。
- 新来源评估触发检查：本窗口热点引用的非清单一手/聚合源（nopriors/podcasts.apple、vectorwire.ai、fermionresearch.com、semafor、therecord/defenseone、openwall、rechtspraak）均围绕单事件簇，无已启用 T2 中 ≥3 条独立热点引用同一新源的情形，不触发新来源评估。
- 维护决定：所有 25 源维持 enabled；无连续失败、无 0 产出累积、无入口迁移触发；config/sources.json 本轮无改动 → 按规则不重写、不生成备份、不重新生成展示版。
- 台账更新：state/processed-urls.json 追加 published 25 / excluded 27（updated_at 2026-12-25，共 5254 条，52 条有效新增，11 条与在册重复自动跳过，URL 全局唯一）；state/source-health.json 25 源覆盖为本轮结果（last_run 2026-12-25T01:45Z）；state/daily-runs.json 追加 2026-12-25（TECH-255，10 条，main）；本文件追加本节。

## 2026-12-26（TECH-258）采集轮维护记录

- 采集窗口：2026-12-24T00:02Z 起 48h（Asia/Shanghai 08:02 起）；采集执行 2026-12-26T00:02Z-01:10Z。
- 全部 25 个启用源可达（RSS/Atom/HTML/Algolia API/daily_papers API 均 200），无失败、无限流；产出 10 条简报（10 事件，primary 12 + secondary 20 入账；excluded 68 项评估入账）。
- 各源窗口内产出：hn 窗口内 >60 分 88 条/11 条 HN 链接入账（均 secondary，隶属 10 事件）；theinformation 10 条/1 条入账（coinbase briefing）；techcrunch_ai 4 条/0 条（poet 已发布、盘点排除）；vercel 5 条/0 条（全排除）；anthropic_research/openai/deepmind/cloudflare/mistral/github 窗口内条目均已在册；meta_ai/msresearch/sierra/scale/shopify/netflix/airbnb/stripe/cursor/a16z 窗口内 0 条。
- 主要事件：Opus 5.6 智能体行为争议簇（两条一手 X 举报 + Anthropic 研究员 Sholto Douglas 公开回应，HN 1416/807/150 分）、Trump 将签 AI 芯片出口管制法案（AP/UPI/ABC/Reuters 多源核验）、Coinbase 公司资金被盗（官方 X 声明经 crypto.news 引述核验）、法国 amendes.gouv.fr 因 ANSSI 确认入侵停摆（RFI/franceinfo/Le Parisien 交叉）、ZeroTier 托管密钥暴露事件（官方状态页一手）、Calif 0-click AirDrop 攻击链（CVE-2026-114015，一手研究）、KFC 日本 1745 万会员疑似泄露（官方公告一手，12-23 发布，HN 12-25 窗口内 232 分）、Freenet 1.0（官方一手）、Ruby 4.1（官方一手）、腾讯混元 Hy4.1-flash 开源（GitHub/HF 一手）。
- 判定说明：KFC 官方公告（12-23 JST）与 Hy4.1-flash 仓库（12-22 创建）早于窗口起点，均以启用源 hn 窗口内讨论为入账锚点并如实记录原始发布时间；Trump 表态以 AP 12-24（美东）为窗口内一手；Opus 两条举报为当事人单方陈述（无日志/记录数），Anthropic 员工 X 回应为半官方回应，公司层面无正式声明，简报中已标注；法国事件中"内政部称无个人数据泄露"与黑客宣称 270 万条并存，简报已呈现双方口径。
- 异常与处理：zerotier 状态页与 calif.io 研究页 fetch 可读化失败/受限，经 curl 直抓 + 搜索交叉核验；hol.org 403，France ANTAI 事实经 RFI/franceinfo/Euronews/Le Parisien/20minutes 多源核验；Coinbase 官方 X 声明无法直抓，经 crypto.news 全文引述 + The Information briefing 标题双源核验。
- 同事件/已在册去重：meta-glasses（firewall.eu/Reuters 重提交）、jensen/neutrino-2/eim1/anacron（openwall）、codex-music（reddit×2）、hackintosh、smartthings、rust-1.101、loyal-puli、dory2.0 等窗口内在册条目跳过；NixOS 笔记本后门（HN 495 分）为 10-27 旧帖重提排除；anacron "what now"（251 分）为已发布事件后续评论排除。
- T3（arxiv×3、hf_papers）：三列表 rss 200 全量可读（401/208/365 条）、daily_papers API 窗口内 0 条，均无 HN >80 分讨论，0 条发布，不凑数。
- 维护决定：所有 25 源维持 enabled；无连续失败、无 0 产出累积、无入口迁移触发；config/sources.json 本轮无改动 → 按规则不重写、不生成备份、不重新生成展示版。
- 候选观察：本轮窗口内热点引用的非清单一手源（x.com 当事人帖、calif.io、status.zerotier.com、hol.org、fermion 无新条目等）均围绕单事件簇，无已启用 T2 中 ≥3 条独立热点引用同一新源的情形，不触发新来源评估；xai/perplexity/uber/doordash/linear/sequoia/jiqizhixin/qbitai/stratechery/benevans 保持 candidate，本轮未探测。
- 台账更新：state/processed-urls.json 追加 published 32 / excluded 68（updated_at 2026-12-26，共 5354 条，URL 全局唯一）；state/source-health.json 25 源覆盖为本轮结果（last_run 2026-12-26T00:10Z）；state/daily-runs.json 追加 2026-12-26（TECH-258，10 条，main）；本文件追加本节。

## 2026-12-27（TECH-262）采集轮维护记录

- 采集窗口：2026-12-25T00:08Z 起 48h（Asia/Shanghai 08:08 起）；采集执行 2026-12-27T00:08Z-00:55Z。
- 全部 25 个启用源可达（RSS/Atom/HTML/sitemap/Algolia API/daily_papers API 均 200）；stripe 首次抓取连接重置（Connection reset），重试成功，入口无变化；deepmind rss 返回 gzip 压缩体，按 Accept-Encoding: identity 重抓成功，入口无变化；hf_papers API 的 date 参数返回 400，改用不带参数调用成功（返回最新 50 条），口径记录于健康台账。
- 各源窗口内产出：hn 窗口内 >50 分 110 条，发布 10 条 HN 链接（均 secondary，隶属 10 事件）；techcrunch_ai 3 条/2 条入账（NK FaceStealer、Science 医疗建议研究）；theinformation 3 条/1 条入账（amazon-talks briefing）；T1 全部 17 源窗口内 0 条（圣诞假期档）；T3（arxiv×3 空批次 + hf_papers 窗口内 0 条）0 条发布，不凑数。产出 10 条简报（10 事件，primary 11 + secondary 17 入账；excluded 79 项评估入账（60 条新增 + 19 条与在册重复跳过））。
- 主要事件：Amazon 与 Meta/OpenAI 购物智能体接入谈判（FT 12-25 一手，多源交叉）、WSJ 朝鲜 FaceStealer 调查（WSJ 一手+FBI 11-12 FLASH+TC/首尔经济）、Epoch AI 笔记本级开源模型 11 个月追平前沿（一手 Data Insight 12-22，HN 12-26 719 分）、Science 聊天机器人放弃安全医疗建议研究（Science 论文+TC+HN 178 分）、Atlassian Bitbucket 误删工作区及官方恢复承诺（Atlassian 官方线程 12-14 一手）、Blackboard LMS 全球安全停摆（官方状态页一手）、Proxmox VE CVE-2026-157312（StepSecurity 12-24 分析）、Google ADK+MCP 数据中心供应链平台（官方博客 12-22，HN 窗口内 80 分）、nami 声明式包管理器 alpha（官网一手，HN 310 分）、Gem 安全事件全站下线（官方状态页一手）。
- 判定说明：Epoch（原文 12-22）、Google ADK（原文 12-22）与 Bitbucket HN 讨论（12-25）原始发布早于窗口起点，均以启用源 hn 窗口内讨论为入账锚点并如实记录原始发布时间（沿用 jensen/KFC/Hy4.1 先例）；Gem 与 Proxmox 原发 12-24，以窗口内 HN 讨论+官方页面持续更新为锚。
- 在册排除修正：Bitbucket 删库 HN 帖（51048950）上轮以"个人经历"排除（165pt），本轮经 Atlassian 官方社区 12-14 更新（承认 bug 误判休眠并恢复全部误停用工作区）+多个独立用户帖+DEV 社区分析证实为厂商承认的平台级事件，按官方线程为一手锚点新增入账（该 HN 帖保持 excluded 记录不变，digest 引用为讨论链接）；此为本轮唯一一处对既往排除判定的事实性升级，已在此说明。
- 异常与处理：FBI 261112.pdf（FaceStealer FLASH）与在册 261113.pdf（Artex FLASH，TECH-137）为不同公告，非同事件；Science 论文页直抓无结构化日期，论文日期以"近期发表于 Science（DOI 10.1126/science.ael6556）+TC 12-26 报道"口径如实记录；Blackboard 事件时间线以官方状态页（09:47/16:59/21:24 UTC）为准，TNW/ForeThreat 时区换算差异已核对一致。
- 同事件/已在册去重：Opus 5.6 reddit 后续（503 分）、Trump 出口法案 TI 简报、Pentagon TI 简报（TECH-255 已发布）、Coinbase TI 简报（TECH-258）、AA Opus #1 基准文（12-21 窗口外+衍生）、yegge/KDE/Inference/Jev/Ladybird/everyone-building/pace-quitting/kimi-changelog 等 12-26 轮已在册条目跳过；Bazel Skymetal（11-19 原发）、NbP ASM 文（Nature 11-25 原发）、SC2 地图恶意软件（12-24 原发）、Futurism EIM-1 反转文（12-24 原发+已发布事件后续）按窗口外原发排除；Superintelligence-1（216 分）自报成绩无第三方验证排除。
- 维护决定：所有 25 源维持 enabled；无连续失败、无 0 产出累积、无入口迁移触发；config/sources.json 本轮无改动 → 按规则不重写、不生成备份、不重新生成展示版。
- 候选观察：perplexity 官方博客出现新条目（sessions faster，HN 57 分），作为候选源活性记录，保持 candidate 未探测恢复验证；xai/uber/doordash/linear/sequoia/jiqizhixin/qbitai/stratechery/benevans 保持 candidate，本轮未探测。
- 新来源评估触发检查：本窗口热点引用的非清单一手/聚合源（ft.com、wsj.com、ic3.gov、epoch.ai、science.org、community.atlassian.com、status.blackboard.com、stepsecurity.io、namios.dev、status.gem.com、dev.to、sedaily、tnw/benzinga 等）均围绕单事件簇或各仅 1-2 条独立热点引用，无已启用 T2 中 ≥3 条独立热点引用同一新源的情形，不触发新来源评估。
- 台账更新：state/processed-urls.json 追加 published 28 / excluded 60（updated_at 2026-12-27，共 5442 条，另 19 条 excluded 候选与在册重复自动跳过，URL 全局唯一断言通过）；state/source-health.json 25 源覆盖为本轮结果（last_run 2026-12-27T00:55Z）；state/daily-runs.json 追加 2026-12-27（TECH-262，10 条，main）；本文件追加本节。

## 2026-12-28（TECH-265）采集轮维护记录

- 采集窗口：2026-12-26T00:03Z 起 48h（Asia/Shanghai 08:03 起）；采集执行 2026-12-28T00:02Z-00:17Z。
- 全部 25 个启用源可达（RSS/Atom/HTML+sitemap/Algolia API/daily_papers API 均 200）；hn Algolia API 首次读取超时、重试 429 限流，等待后重试成功，入口无变化；stripe 首次抓取 Connection reset，重试成功；cursor 的 rss.xml/feed.xml/feed 均返回 SPA HTML（非机读），仍以页面日期为准，入口无变化；arxiv×3 rss 200 但批次为空（圣诞假期，lastBuildDate 12-27 无条目），非抓取失败。
- 各源窗口内产出：hn 窗口内 >50 分 90 条，发布 8 条 HN 链接（均 secondary，隶属 8 事件）；techcrunch_ai 5 条/2 条一手入账（Trump 芯片法案警告、APAC 支付公司 AI 攻击）；theinformation 14 条/2 条入账（Trump 拒签简报、Google 加密防护简报，均并入对应事件 secondary，其余 11 条为 TECH-262 已发布简报的 feed 刷新重复）；deepmind 1 条一手（Gemini 密码分析防护）；vercel 1 条 changelog 排除；anthropic_research 1 条（golden library 原发 12-23）窗口外排除；openai 2 条（12-23）窗口外；T1 其余 13 源窗口内 0 条（年末假期档）；T3（arxiv×3 空批次 + hf_papers 最新 12-23）0 条发布，不凑数。产出 10 条简报（10 事件，primary 10 + secondary 13 入账；excluded 45 项评估入账 + 2 条与在册重复跳过）。
- 主要事件：DeepMind Gemini 密码分析防护（官方博客 12-27 一手 + TechCrunch/The Information 交叉）、清华 SHA-512 37/38 步实用碰撞（ePrint 2026/3595 一手，12-23 提交 12-25 过审，HN 528 分）、FT AI 债务保险成本创新高（FT 12-27 一手，stockanalysis/Techmeme 交叉：Oracle 5 年期 CDS 一度超 420bps，Morgan Stanley 称交易量 2026 增 6 倍）、Trump 警告芯片出口法案（TechCrunch 转 Axios 12-27 + TI 12-28 简报）、Epoch AI Nvidia 占全球 EUV 产能 6–9%（一手 Data Insight 12-22，HN 12-27 339 分）、GPU JSON 解析算法系列（作者博客 12-27 一手，HN 426 分）、openai/math 手稿库更新至 764 份含强 BSD 猜想（GitHub 一手，TECH-219 已发布同库前态，本轮为更新）、Asahi Linux 7.4 进展报告（官方 12-27 一手）、财新 50+ 支付公司遭 AI 辅助攻击（TechCrunch 12-27 转述）、日本年度词 gyurareru（三省堂 12-01 评选、nippon.com 12-17 解读，HN 12-27 493 分）。
- 判定说明：Epoch（原文 12-22）与 gyurareru（nippon.com 原文 12-17）原始发布早于窗口起点，均以启用源 hn 窗口内高热讨论（339/493 分）为入账锚点并如实记录原始发布时间（沿用 jensen/KFC/Epoch-laptop 先例）；SHA-512 论文提交 12-23 早于窗口起点、过审 12-25，以 hn 12-27 528 分讨论为入账锚点如实标注；openai/math 仓库 URL 已在册（TECH-219），本轮以 tree/main/preprints 目录为 primary URL 记录更新（764 份/382 族系，强 BSD 手稿标注 12-25）；Tell HN 1819 分与 Pulling Up the Ladder 883 分为社区讨论/个人观点，不入条目，仅在今日摘要作一句背景（符合纯新闻边界）；SHA-512 第三方复算数字（RTX 5090 3-7 天/38 步等）来自 HN 评论，简报中标注为第三方复算口径。
- 异常与处理：Intel GPU D270 官方新闻页 403 无法核验发布日期与细节（HN 139 分），按可追溯性要求排除不入账；FT 付费墙正文无法直抓，关键数字经 stockanalysis.com/Techmeme/AI Weekly 多源转述交叉核验；eprint.iacr.org 521（站点不可达），论文事实经搜索引擎索引的论文页与第三方解读（deniz.in/lavx.hu）交叉核验；archive.ph 镜像返回 JS 跳转页，未用于事实核验。
- 同事件/已在册去重：TechCrunch NK FaceStealer 与 Science 医疗建议（TECH-262 已发布）、TI 11 条简报刷新（TECH-262）、anthropic golden library 与 OpenAI animating worlds（在册窗口外排除项复验）、Opus 5.6 reddit 后续 622 分（TECH-258 事件后续）、AA Opus #1（12-21 窗口外）、NbP 互连（12-16 原发窗口外）、US 身份核验法案（12-17 原发）、Toyota 固态电池（12-22 原发）、伦敦人脸识别（12-24 原发）、anime girl/Anubis（12-24 原发）等按在册或窗口外排除。
- 维护决定：所有 25 源维持 enabled；无连续失败、无 0 产出累积、无入口迁移触发（hn/stripe 单次限流/重置重试即成功）；cursor 无机读 feed 一项继续记录在案；config/sources.json 本轮无改动 → 按规则不重写、不生成备份、不重新生成展示版。
- 候选观察：xai/perplexity/uber/doordash/linear/sequoia/jiqizhixin/qbitai/stratechery/benevans 保持 candidate，本轮未探测；40C3（12-27 开幕）相关多帖热度集中但均为单一活动，不触发新来源评估；本窗口热点引用的非清单一手源（eprint.iacr.org、ft.com、stockanalysis.com、chunkofcoal.com、github.com/openai/math、asahilinux.org、nippon.com、deepmind.google、techcrunch/caixin 转述）均围绕单事件簇，无已启用 T2 中 ≥3 条独立热点引用同一新源的情形，不触发新来源评估。
- 台账更新：state/processed-urls.json 追加 published 23 / excluded 45（updated_at 2026-12-28，共 5510 条，2 条与在册重复自动跳过，URL 全局唯一断言通过；openai/math 主 URL 沿用 TECH-219 在册条目）；state/source-health.json 25 源覆盖为本轮结果（last_run 2026-12-28T00:17Z）；state/daily-runs.json 追加 2026-12-28（TECH-265，10 条，main）；本文件追加本节。

## 2026-12-29（TECH-268）常规维护

- 采集窗口：2026-12-27T00:02Z 起 48h；采集时间 2026-12-29T00:03Z-08:14Z (Asia/Shanghai 08:03-08:14)。
- 全部 25 个启用来源探测：25/25 ok（HTTP 200 可达可解析），无付费墙新增、无连续失败、无失效。
- 当日产出：T1 2 条一手（GitHub DNS、Netflix ML 平台）+ T2 聚合筛选发布 10 条（含 3 条 The Information 简报并入事件）；T3 arXiv 三批次为空（年末假期，lastBuildDate 12-28 无条目）、HF Daily Papers 最新 12-23，均窗口内 0 条，不取。
- 特殊记录：Anthropic 官方 news/research 窗口内 0 条，但公司爆发 Umber Finch 桌面端事件，经 T1 一手社区逆向报告（LiteLoaderCC）+ T2 报道收录为头条；Mistral RSS 无新文但公司发生 Vibe 沙箱安全事件，经 T2 收录。
- 维护决定：无来源降级、无候选转正、无入口迁移；config/sources.json 无需改动，未重写、未生成备份（rules/collection.md：无需改动则不重写）。
- 状态台账：processed-urls.json 追加 34 条 published、31 条 excluded；source-health.json 覆盖为本次结果；daily-runs.json 追加 2026-12-29（TECH-268，10 条）。

## 2026-12-30（TECH-271）

- 采集窗口 2026-12-28T00:02Z 起 48h（Asia/Shanghai 08:02 截止），采集执行 2026-12-30T00:04Z-01:40Z。24 个启用来源全部尝试：21 个成功取得数据（其中 cloudflare/vercel/hf_papers 响应截断但部分恢复可判定、mistral 两次连接失败后重试成功、openai/shopify/github 首轮截断经 --compressed 重抓成功），stripe 3 次连接失败（curl 000，网络层），cursor 页面可达但 JS 渲染无机读日期（与既往一致），arXiv 三个 RSS 响应截断仅部分解析。原始抓取存 data/raw-20261230/（本地，不入 Git）。
- 窗口内新增候选主要来自 HN（71 条 >50 分）、TechCrunch（8 条）、The Information（18 条）、HF Daily Papers（34 条）、GitHub Blog（2 条）；发布 10 条目、台账登记 published 32 条、excluded 36 条。
- 来源清单决定：无来源触发降级/恢复阈值，config/sources.json 本轮零改动、无备份生成。stripe 单次连接失败不降级（上轮 HTTP 200，连续失败计数 1/3，下轮复测）；xai、perplexity、uber、doordash、linear、sequoia 维持待观察（本轮未做恢复复测）；机器之心、量子位、stratechery、benevans 维持候选。
- 健康详情见 state/source-health.json（last_run 2026-12-30T00:04Z）；本轮无清单修改，展示版与校验不涉及 --generate-md。

## 2026-12-31（TECH-274）采集健康与维护决定

- 采集窗口：2026-12-29T00:02Z 起 48h；采集时间 2026-12-31T00:04Z-00:12Z（上海 08:04-08:12）。
- 25 个启用来源全部探测（27 次抓取含 sitemap 交叉），全部 HTTP 200，无解析失败：T1/T2 常规 RSS/Atom/API/HTML 通道正常，arXiv 三个 rss 首次完整解析（上轮响应截断）。
- 窗口产出：T1 仅 github 2 条（1 条年末合辑排除、1 条在册）；T2 hn 128 条 >50 分、theinformation 20 条、techcrunch 6 条；T3 hf_papers 37 条（最高 88/86 赞）、arXiv 为 12-30 批次公告列表。
- published：简报 10 条（primary 10 + secondary 16，URL 台账 +25 published +56 excluded，3 条已在册跳过；台账共 5724 条）。
- 来源健康决定：无来源降级/删除/候选变动。stripe 上轮连接失败本轮恢复 200（失败计数清零）；其余源单日 0 产出不计负面。arXiv rss 本轮响应完整（此前两轮截断记录不再延续）。
- 候选来源评估：本轮 T2 未出现被 ≥3 条独立热点条目引用的新域名，无新来源纳入评估；候选来源（xai/perplexity/uber/doordash/linear/sequoia/jiqizhixin/qbitai/stratechery/benevans）按规则未探测。
- config/sources.json 无改动：未重写、未生成备份。deepmind rss 本轮为 gzip 编码响应（已解压处理，入口正常），记录备查。
- 校验：python3 scripts/validate.py 全量通过（含展示版一致性）。

## 2027-01-01（TECH-277）采集健康与维护决定

- 采集窗口：2026-12-30T00:02Z 起 48h；采集时间 2027-01-01T00:04Z-00:12Z（上海 08:04-08:12）。原始抓取存 data/raw-20270101/（本地，不入 Git）。
- 25 个启用来源全部探测：25/25 ok（HTTP 200 可达可解析）。瞬时失败 2 次均重试成功：theinformation 首轮连接重置、github.blog/feed 首轮 301（跟随成功）；mistral 301 跟随成功。无连续失败、无付费墙新增、无失效。
- 窗口产出：T1 全部 0 条新发布（年末假期档；github 窗口内 1 条年度合辑为上轮 excluded 在册）；T2 hn 窗口内 100 条 >50 分（hitsPerPage 上限）逐条评估、theinformation 20 条、techcrunch 4 条；T3 hf_papers 50 条（峰值 WoRV-0 107 赞，仅单平台热度）、arXiv 三批次公告无热度信号，均不取。
- published：简报 10 条（primary 10 + secondary 27，URL 台账 +37 published +55 excluded，7 条已在册自动跳过；台账共 5816 条）。入账锚点全部为启用源：hn×8 条目、techcrunch_ai×1（条目10）、theinformation×2（条目6/7，配合州长官方/Reuters 交叉）；条目2/1 另有 GitHub 证据仓库与 Mooth 报告一手。
- 来源健康决定：无来源降级/删除/候选变动，config/sources.json 本轮零改动、无备份生成（rules：无需改动不重写）。vercel atom 的 PQC 回应博文（12-30T05:00Z updated）经核验为 12-04 在册 URL 的 feed 刷新，非新发布；cursor 无机读 feed 一项继续记录在案。
- 候选来源评估：本轮 T2 未出现被 ≥3 条独立热点条目引用的新域名（thdxr/mooth/DavidBellamy/declauding/hallattorneys/symbolic.software/river.ai/spacexsi/nightwatchcybersecurity/brendangregg 均围绕单事件簇），不触发新来源纳入评估；候选（xai/perplexity/uber/doordash/linear/sequoia/jiqizhixin/qbitai/stratechery/benevans）按规则未探测。
- 判定说明：Opus 5.6"拒讲笑话"（HN 277 分）为单方声明且第三方 36 次复现测试 34 次正常保存，复现存分歧不入条目；Kimi K3.2 Flash"335B 参数"为 Fireworks 页面已撤描述的未证实传闻，模型发布 12-23 已在册；OpenAI 亏损对比（HN 247 分）FT 原发 12-28 早于窗口起点且为会计口径对比，未入选；GNU/FSF no-LLM-code 官方声明（99 分）方向重要但密度低于入选条目，竞争未入选；WoRV-0（HF 107 赞）无独立讨论源，T3 不凑数。以上均 excluded 逐条登记理由。
- 台账更新：state/processed-urls.json 追加 published 37 / excluded 55（updated_at 2027-01-01，共 5816 条，URL 全局唯一断言通过）；state/source-health.json 25 源覆盖为本轮结果（last_run 2027-01-01T00:12Z）；state/daily-runs.json 追加 2027-01-01（TECH-277，10 条，main）；本文件追加本节。
- 校验：python3 scripts/validate.py 全量通过。

## 2027-01-02（TECH-280）采集健康与维护决定

- 采集窗口：2026-12-31T00:02Z 起 48h；采集时间 2027-01-02T00:04Z-00:14Z（上海 08:04-08:14）。原始抓取存 data/raw-20270102/（本地，不入 Git）。
- 25 个启用来源全部探测（31 次抓取含 sitemap/JSON-LD 交叉）：30 次 HTTP 200 可解析；meta_ai sitemap.xml 503 一次（页面 200 正常，计单次失败 1/3，下轮复测），其余无瞬时失败。本轮解析器修正 GMT 后缀 pubDate 解析（+0000），六个 GMT 格式 feed（openai/mistral/sierra/netflix/airbnb/cloudflare）窗口判定经复核与实际一致（最新条目均在窗口起点前）。
- 窗口产出：T1 全部 0 条新发布（假期档；github 最新 12-30 年度合辑在册）；T2 hn 窗口内 100 条 >50 分逐条评估、theinformation 13 条、techcrunch 3 条、vercel 1 条（changelog 刷新，同事件在册）；T3 hf_papers 窗口内 0 条（最新批次 publishedAt 12-30 在窗口外）、arXiv 三批次公告（334/210/415 条）无热度信号，均不取。
- published：简报 10 条（primary 10 + secondary 20，URL 台账 +30 published +63 excluded，台账共 5909 条）。入账锚点：hn×9、theinformation×2；其余 primary 为官方页面/公告/研究一手（codex issue #71902、support.claude.com 公告、TRELLIS.3 项目页、Tesla 官方视频、spacexsi 条款、thelastshelf、37signals post-mortem、aaddrick 拆解、CNBC/监管文件）。
- 来源健康决定：无来源降级/删除/候选变动，config/sources.json 本轮零改动、无备份生成（rules：无需改动不重写）。meta_ai sitemap 503 单次记录在案；stripe 上轮连接失败本轮未复现（200 正常）。
- 候选来源评估：本轮 T2 未出现被 ≥3 条独立热点条目引用的新域名，不触发新来源纳入评估；候选（xai/perplexity/uber/doordash/linear/sequoia/jiqizhixin/qbitai/stratechery/benevans）按规则未探测。
- 判定说明：Google 眼镜产品页 HN 再热（79 分）维持 TECH-277 排除口径（原发 11-12 预订/12-10 开售在窗口外）；Simon Willison Grok 5/River-1 评论与 Vercel River-1-Base changelog 为同事件在册；ARTEX 攻击指南（197 分）同事件在册（TECH-58/105/137）；"Newer Claude 更愿实现用户跟踪"（242 分）单方评测声明按 Opus 5.6 先例排除；Codex VS Code 扩展同款遥测为社区测试结果（OpenAI 未确认），条目1如实标注；The Information 的 Oracle/Jalapeño 贷款上轮以"单源付费墙"排除，本轮经 Oracle 10-Q 与 Broadcom 10-K 监管文件条款匹配 + CNBC/Reuters 交叉后升级发布。
- 台账更新：state/processed-urls.json 追加 published 30 / excluded 63（updated_at 2027-01-02，共 5909 条，URL 全局唯一断言通过）；state/source-health.json 25 源覆盖为本轮结果（last_run 2027-01-02T00:14Z）；state/daily-runs.json 追加 2027-01-02（TECH-280，10 条，main）；本文件追加本节。
- 校验：python3 scripts/validate.py 全量通过。
