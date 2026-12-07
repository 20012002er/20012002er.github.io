---
layout: post
title: 'AI金融科技日报 12.07｜OpenAI与Anthropic联手示警：AI摸到了互联网密码学的墙脚'
date: 2026-12-07 09:00:00 +0800
categories: [AI日报]
tags: [密码学, 后量子密码, 腾讯混元, Gemini4, Nvidia调查, 开源模型]
author: toby
cover: /assets/img/posts/2026-12-07-ai-news-daily-cover.png
description: 'OpenAI与Anthropic罕见联名：前沿模型在测试中摸到了互联网密码学底层的既有数学弱点，NSA随即考虑限制AI密码学研究。'
---

今天的AI圈，安全叙事彻底接管了头条：OpenAI与Anthropic发布罕见联合声明，承认在测试未发布模型时发现了保护互联网的密码学底层弱点，NSA当天就被曝在考虑限制AI驱动的密码学研究；另一边，腾讯混元用开源模型解出65道未解数学题，证明开源阵营的科研火力同样能打。市场上，Nvidia调查风波持续发酵，Altman则自曝家中遭燃烧瓶袭击。以下是今日全景。

![AI金融科技日报]({{ page.cover }})

## 研究突破

1. **腾讯HyMath：开源权重模型解决65道未解数学题**（hy.tencent.ai，HN 755分/281评论）
   腾讯混元团队用开放权重模型配合推理轨迹（traces），让开源模型成为数学家的可靠科研助手，一口气攻克65道长期未解的数学问题，是开源模型科研能力的一次标志性展示。
2. **Anthropic公开预训练loss曲线：用loss给前沿AI"定速"**（12-04）
   Jared Kaplan撰文分享Anthropic的预训练损失曲线，讨论用loss预测和pacing前沿模型能力的优势与局限。
3. **DeepMind CellGemma：预测细胞响应，加速癌症研究**（12月）
   Google DeepMind发布CellGemma，用于预测细胞对刺激的响应，为癌症研究提速。
4. **arXiv精选**：FireAnt（高通团队）实现高效端侧手机Agent控制；SpikeRSI把递归自改进（RSI）引入脉冲神经网络设计，自动进化网络结构。

![数学公式写满黑板：腾讯混元开源模型攻克65道未解数学题](/assets/img/posts/2026-12-07-ai-news-daily-photo2.jpg)

## 产品发布

1. **Gemini 4 Live 与 Gemini 4 Live Translate 上线**（DeepMind，12月）
   实时多模态对话+实时翻译双模型发布，同步推出A2A语音包。
2. **Datasette 降临节日历连发两弹**（12-05/06，Simon Willison）
   Day 5发布Datasette Agent——SQLite数据分析的AI助手，可与Datasette Charts联动自动标注图表；Day 6发布Datasette Apps，允许在Datasette沙箱内用HTML+JS构建自定义数据应用。
3. **MiniMax：从M3到M4的自我重构**（36氪，12-07）
   MiniMax模型迭代路线深度复盘，M4如何在架构与训练策略上重构自身。
4. **OpenAI把"dots"推向更多ChatGPT用户**（12-02）
   OpenAI旗下dots能力扩大覆盖面，Salesforce工作流也将接入ChatGPT。

## 融资并购

1. **Vibe-coding创业公司Anything关停AI应用构建器**（TechCrunch，12-06）
   一年前估值冲上1亿美元的AI app builder宣布关停，AI编程赛道"高估值速生速死"再添一例。
2. **AI赛道资金转向**：与Anything关停同期，CrowdStrike以440亿美元收购Zscaler延续安全并购热潮，资金正从纯应用层转向基础设施与安全。

## 产业应用

1. **Sierra用Codex把3个月的工作压缩到2天**（OpenAI客户案例，12-04）
2. **OpenAI向加州公务员扩大AI使用**（12-04）
3. **Intuit与OpenAI共建NightFalcon保障复杂工作流**（12-03）；GoDaddy把Daybreak引入日常安全工作（12-02）
4. **AI气象模型：从"看天"到"算天"**（36氪，12-07）
5. **内生安全技术迈向产业应用：智能网联量产汽车南京发布**（中新网，12-06）
6. **河北定州给绿电装上"蓄水池"，破解新能源消纳难题**（中新网，12-06）

## 行业动态

1. **Sam Altman自曝家中遭燃烧瓶袭击，深夜发文谈AI焦虑**（12-06）
   Altman分享家人照片并透露有人凌晨向其住宅投掷燃烧瓶（未造成伤害），随即长文回应：AI焦虑被煽动性报道放大、回顾OpenAI十年得失、警告"控制AGI"的指环王式执念，主张AI民主化、权力不能过度集中。
2. **Nvidia风波连环剧**（12-06）
   商务部长Lutnick过度干预Nvidia调查，其副手被迫求助FBI（HN 402分）；司法部长Todd Blanche表态认为Nvidia没有犯罪；SNL亦讽刺黄仁勋参议院听证会的"两党夹击"。
3. **OpenAI CFO承认：30亿美元广告年化收入是按一天数据年化的**（HN/Twitter）
   一天数据×365外推成"年化收入"，市场对AI公司收入口径的质疑再升温。
4. **OpenAI发布《对前沿智能的需求》**（12-02）
   论证前沿模型需求缺口与500亿美元营收体量下的扩张逻辑。
5. **Mustafa Suleyman：AI Containment的10个实操步骤**（11-27）
   微软AI CEO提出"可证明验证"应成为AI包容（containment）的工程学科而并非口号。
6. **FT中文网：展望2027，AI还是那条投资主线吗？**（12-06）

## 市场数据

1. **两市融资余额减少146.47亿元**（36氪，12-07）
2. **超1500只公募基金上周启用新业绩比较基准**；基金公司"开门红"打法生变，均衡多元成关键词
3. **深交所调整港股通标的名单，调出微创医疗等**（12-07）
4. **中国中小银行自营理财渐次谢幕**（中新网，12-06）
5. **华泰证券策略：以均衡布局应对震荡整固**（12-07）

## 技术工具

1. **《Local models are good enough now》**（HN 502分/404评论）
   本地开源模型已经"够用"的实践报告，社区热议本地推理拐点。
2. **《LLM UI smells and how to avoid them》**（HN 686分/278评论）
   总结LLM产品界面设计的典型"坏味道"与规避方法。
3. **datasette-llm新增`datasette llm`子命令**：Datasette安装即可直接配置LLM API key，不再依赖独立PATH。

## 安全与伦理

1. **OpenAI与Anthropic发布联合声明：发现密码学底层弱点**（12-05）
   两家实验室在测试未发布模型时独立发现部分保护互联网的密码学存在数学层面的既有弱点；声明强调不影响NIST后量子标准、不构成即时威胁，并支持政府加快后量子密码迁移。
2. **NSA考虑限制AI驱动的密码学研究**（Reuters，12-06）
   联合声明余波：美国国家安全局正在权衡是否对AI+密码学研究施加限制。

![金色挂锁压在键盘上：AI正在逼近互联网加密的底层边界](/assets/img/posts/2026-12-07-ai-news-daily-photo1.jpg)

3. **Greg Brockman：《防御者的窗口》**（近期置顶）
   以OpenAI-Hugging Face事件为分水岭，指出AI正让典型攻击者的能力快速进化，防御方必须同步升级安全实践，并给出组织可立即执行的具体步骤。
4. **Pangram CEO：别假装AI检测器"万无一失"**（TechCrunch，12-06）
   AI内容检测公司掌门人亲自给自家产品的可靠性泼冷水。
5. **Anthropic：2000名Claude用户幸福感研究**（12-02）
   用户"如何使用AI"与幸福感的相关性强于"使用多少"。
6. **Lawrence Lessig：《Against AI-shaming》**
   "如果要用AI羞辱普通人，那也请一致地羞辱用秘书的权贵。"
7. **国家安全部提醒：年底收官把好保密关**（36氪，12-07）

---
*数据窗口：最近24小时（个人博客/研究页取最近一周重要更新）。来源：OpenAI RSS、DeepMind、Anthropic、Simon Willison、Hacker News、TechCrunch、arXiv、36氪、FT中文网、中国新闻网财经等18个源。*
