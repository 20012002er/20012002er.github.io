---
layout: post
title: 'AI金融科技日报 12.23｜分数差 4 分，留存差 30 天：金融 AI 卖的是交代'
date: 2026-12-23 09:02:00 +0800
categories: [AI日报]
tags: [金融AI, 数据留存, ZDR, GPT-6.3 Astra, safety case, 算力租赁]
author: toby
cover: /assets/img/posts/2026-12-23-ai-news-daily-cover.png
description: 'OpenAI 用 50.9 对 46.8 的 4 分之差去抢投行，正文后三屏谈的却是驻留地、隔离墙和日志导出；同一天 Anthropic 说默认留 30 天，要零留存就把密文拿回自己保险柜。'
---

> 12 月 22 日这一天，AI 公司卖的东西悄悄换了主角：OpenAI 把投行工作台升级到 GPT-6.3 Astra，能力上的差距只有 4 分，条款却占了三屏；Anthropic 把"默认留存 30 天"写进模型变更日志；OpenRouter 把零留存做成要季度审计的档位。模型在打折，数据的交代方式在涨价。

![AI金融科技日报]({{ page.cover }})

> 覆盖时间窗: 2026-12-22 09:00 至 2026-12-23 09:00 (带具体日期者可追溯至 12-15)。信源: OpenAI RSS、Anthropic 官网、TechCrunch、Hacker News、arXiv API、Google DeepMind、Mistral、Simon Willison、OpenRouter、36氪、FT中文网、中国新闻网财经。今天的主线是"数据去哪、谁签字": OpenAI 把投行工作台升级到 GPT-6.3 Astra, Anthropic 把默认留存写进模型变更日志, OpenRouter 把零留存做成要季度审计的档位。能力差 4 分, 托管差一档。

## 一、研究突破

1. **Mistral 成立 Discovery 团队: 12 名科学家、Bell Labs 式打法, 主打"访问权"** (12-22, Mistral)
   Mistral 宣布成立 Discovery 研究团队, 现有十几位科学家, 明年大幅扩招, 与 CNRS、INRIA、CERN、ASML、Samsung 合作, 路线是"物理世界的模拟工具"而非只做自动化。官方给出的数字: Mistral 5 Flash 与 Nano 在 CritPt、RiemannBench 上领先开源阵营, 参数比开源竞品 Kimi K3.1 小 7 倍; IMO 试题上 Flash 拿满分 42/42, 花费不到 1 美元, 对照 Claude Fable 5 为 51 美元; 学生笔记本上的 Nano 用不到 3 美元解出 4 道 Erdos 问题; 12 月 5 日 Putnam 竞赛两个模型均解出 11/12。与 Ecole Polytechnique 合作的两篇预印本 (arXiv:2612.08449、arXiv:2612.15105) 做量子物态的物理感知 Transformer; 与 CERN 签意向书, 用数十亿次模拟 LHC 碰撞训练专用物理模型。Mistral 的原话是"做出这些进展的科学家, 越来越没有把握能用上自己参与推进的模型"。文章标题里的那句更值得记: 犯错越便宜, 我们才敢越冒险。
   https://mistral.ai/news/mistral-discovery/

2. **AI 读片: 两个 AI 之间的漏诊重合度, 高于 AI 与人类之间** (12-21, arXiv 2612.35396)
   临床上两名医生独立读同一张影像, 是为了分散漏诊风险; 当筛查流程把 AI 当成"其中一名读者", 想用两个 AI 替掉两名医生, 就必须知道它们会不会漏掉同一处。论文测量了 AI 读者彼此之间与对人类的错误相关性, 结论是 AI 之间的错误更"同步"。对"多模型投票更稳"的默认假设, 这是一份直接的反例。
   https://arxiv.org/abs/2612.35396

3. **LLM 智能体在芯片物理设计上打过了商业 EDA 工具** (12-21, arXiv 2612.35488)
   论文不调参、不套流程, 直接让智能体从零实现布局与布线, 与商业 EDA 工具的 PPA 结果对比。这是本周第二条"模型进硅"的线索: 前一条是 OpenAI 的 GPT-Ada 写出 64 位乱序 RISC-V 核, 这条是学术侧把 EDA 的物理设计环节直接交给 agent。
   https://arxiv.org/abs/2612.35488

4. **一个模型三种角色: 能不能靠改写自身权重, 变得"更会改写自己"** (12-21, arXiv 2612.35479)
   论文把 Darwin Godel Machine (改自己的代码)、HyperAgents (改自己的改进方法)、权重空间编程 (改神经网络权重) 三条线拼在一起, 问模型能否通过改写权重提升"改写权重"这件事本身。递归自我改进的老问题, 换了更具体的落脚点。
   https://arxiv.org/abs/2612.35479

![金融机构的分析台：计算器、手机与贴在屏幕上的行情图](/assets/img/posts/2026-12-23-ai-news-daily-photo1.jpg)

## 二、产品发布

1. **ChatGPT for Financial Services 升级到 GPT-6.3 Astra: 打分 50.9 对 46.8, 成本低七成, 后三分之二全是条款** (12-22, OpenAI)
   新增 Company Screeners (按投资标准筛公司, 例如"年营收增速超 10% 且经营利润为正的上市软件公司"并附披露出处)、重建的金融搜索索引 (与 ChatGPT 网页搜索同基础设施, 模型在检索前先花更多时间处理与摘要文档)、财报电话会与直播定位 (从逐字稿某句跳回录音对应时点)、邮箱内直接对比两版 term sheet。数据侧接入 LSEG I/B/E/S 共识预期与 Grata 私营公司资料, 连同 Daloopa、PitchBook、LSEG News、Quartr、Crunchbase、Nasdaq、FMP、Fiscal.ai 一起进产品; 插件目录已超 1 万个, 并与 S&P Global、MSCI、Moody's 谈"用企业已有订阅走同一登录"。评测: 56 个内部投行任务平均 50.9%, Claude Fable 5.2 为 46.8%, 单任务成本低约 70%。后段的合规部分才是重心: 管理端按角色限定可执行动作、独立工作区做信息隔离墙、可选数据与推理驻留地、合规可导出日志到自有审计系统、默认不用于训练; Datasite 通过 MCP 接入且权限与内容留在 Datasite 内。客户点名 BBVA、Evercore、Millennium、Cantor Fitzgerald、a16z。
   https://openai.com/index/chatgpt-financial-services-updates

2. **Claude Opus 5.6 的默认数据留存: 自助客户 30 天, 要零留存得自己保管密文** (12-21 发布, 12-22 澄清, Anthropic)
   面向企业: Opus 5.6 在 Claude Platform 或合作云上可用零数据留存 (ZDR), 但自助客户版本默认是"留存 30 天后删除"。Anthropic 解释留存是安全能力——复杂攻击分散在多个会话里, 单看每一条请求都无害, 只有留痕才能识别与中断。为了同时满足"不能存"和"要查滥用", 他们推 Enterprise Frontier Safeguards (EFS): 客户自行加密并保存数据, Anthropic 的自动系统监测滥用, 但双方人员都看不到输入输出。官方建议客户启动 EFS 流程, 但对 Opus 5.6 不作强制。
   https://claude.com/changelog/claude-opus-5-6-data-retention

3. **OpenRouter 推出 Verified ZDR: 零留存要拿季度审计报告说话** (12-21, OpenRouter)
   供应商可以"诚信承诺"零留存却仍因访问日志、调试模式、崩溃转储、永不过期的缓存而留存, OpenRouter 因此把 ZDR 分成四档 (Provisional / Safety Retention / Standard ZDR / Verified ZDR), 并给最高档定了硬门槛: 每季度一次独立审计 (首家过审为 Modal), 或通过 Stripe 的供应商安全评估 (Google Vertex、Amazon Bedrock、OpenAI 走这条); 审计员由供应商直接付费, 报告同时抄送 OpenRouter, 审计员须披露此前 24 个月与供应商的其他付费关系; 平台另跑常驻 canary 与指纹测试。首日覆盖 127 个模型, 用户可一键"只走 Verified ZDR"。其 ZDR 定义写得很细: 提示、补全、文件、工具输入输出不落盘不写日志不进崩溃转储, 内存与 KV 缓存仅在服务请求期间存活, 不用于训练、评测、微调与人工审核。
   https://openrouter.ai/blog/announcements/verified-zdr/

4. **DeepMind 给智能体装"执行时"安全监督: 规则在代码里, AI 只在必要时出手** (12-22, Google DeepMind)
   针对提示注入, DeepMind 的监督 agent 不只看提示与输出, 而是检查执行前即将发生的真实动作: 常规动作静默放行, 命中威胁自动阻断, 高风险动作 (向外站发送数据、删除未保存的工作) 暂停等批准。关键设计是"选择性调用 AI", 多数判断用代码完成, 辅以 Google 的安全工具 (如 Open Source Insights 拦已知恶意代码) 和会话内文件溯源。已在 Google 内部数千万次开发者动作上运行, 并开始在 Antigravity 的 Auto 模式与 Gemini app 的代码执行里灰度。
   https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/

5. **Friend 吊坠改卖"代办"服务: 硬件加软件每月 999 美元** (12-22, TechCrunch)
   可穿戴 AI 伴侣 Friend 转型为能浏览网页、代为购物的代理。定价: 吊坠加软件每月 999 美元 (一年近 1.2 万美元), 纯软件 199 美元/月且每月仅 50 条免费消息。创始人 Avi Schiffmann 的说法是活跃用户的推理成本在 500 至 900 美元/月。
   https://techcrunch.com/2026/12/22/friends-ai-pendant-now-does-errands-for-a-whopping-999-a-month/

6. **Cognition 把 Devin 搬上 iPhone 与 iPad** (12-22, TechCrunch)
   可以在手机上派活、审 PR、合并代码, 不必坐回电脑前。编码 agent 的入口从 IDE 往"通知栏"挪。
   https://techcrunch.com/2026/12/22/cognition-brings-its-ai-coding-agent-devin-to-iphone-and-ipad/

## 三、融资并购

1. **韩国 Pickle 拿 7300 万美元 A 轮: 六个人的公司, 两个月 MAU 从 4 万到约 100 万** (12-22, 首尔经济)
   Pickle 做个人 AI 代理, 跨多个网站与 App 打电话、订位、询价、下单; 本轮由 Altos Ventures、DSC Investment、Base Ventures、Krew Capital、Three Body Partners 参与, 老股东 Y Combinator 与 NFX 跟投。CEO Park Chae-geun 强调每个动作都需用户批准, 接下来要强化隐私保护与韩国本土平台、电信、金融运营商的接口合作。
   https://en.sedaily.com/business/2026/12/22/ai-assistant-startup-pickle-raises-73-million

2. **Earendil 拿 2500 万美元种子轮: 开源智能体操作系统 Pi Roam** (12-21, TechCrunch)
   维也纳团队, 由 USV、Accel、Balderton 联合领投, OpenClaw 作者 Peter Steinberger 以天使身份参与。Pi 原为 Mario Zechner 打造的开源 harness, 2026 年 4 月随人并入 Earendil。USV 合伙人 Fred Wilson 的表述值得记: 企业偏爱开源是因为"必要时能自己跑", 这给了它们把技术写进标准配置的信心。
   https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/

## 四、产业应用

1. **Nebius 与以色列政府签 6 年 7.78 亿美元算力协议: 租 GPU, 不买芯片** (12-22, 财联社)
   合同金额 25.9 亿谢克尔, 向以色列学界、公共部门与产业界提供英伟达 GPU 算力使用权, 算力预计 2027 年 11 月起可用。这是以色列国家 AI 计划的第一步, 该计划 2027 至 2032 年的目标是把国内算力堆到相当于 10 万块先进加速器的量级; 基础设施主要在海外运行, 必要时在境内设临时设施兜底。交易结构上政府把一次性资本开支换成了多年期服务采购, Nebius 方面则拿到政府级长约。消息公布后 Nebius 盘前跌约 4%。注意口径: 36氪当天一条快讯写"8.77 亿美元", 与财联社、新浪、搜狐的 7.78 亿美元不一致, 以后者为准。
   https://36kr.com/newsflashes/4124026694995974

2. **两部门发文: 支持金融机构对轻资产服务业建风控模型, 开展智能化风控与监测** (12-23, 36氪)
   同批政策还包括有序扩大服务业数字领域开放、开展数据赋能服务业扩能提质行动、加力支持软件与研发和数据等无形资产投资。对金融科技的直接指向是"轻资产、无抵押"的服务业客户如何用数据与模型替代抵押物。
   https://36kr.com/newsflashes/4124103232393225

3. **绿电怎么配绿算: 算力侧的电力约束被摆上桌面** (12-23, 中国新闻网)
   报道聚焦新能源如何稳定电网、绿电如何匹配算力负荷的应用场景。加上四川"2030 年新能源总装机 1 亿千瓦"的目标, 国内算力扩张的电力配套正在成为地方文件里的显性条目。
   https://www.chinanews.com.cn/cj/2026/12-23/10753237.shtml

## 五、行业动态

1. **密码学之战重开: 300 名密码学家联署, NSA 在临时拨款里多拿 20 亿美元** (12-22, TechCrunch)
   时间线: 12 月 2 日 NSA 发警报, 称 AI 算法可能解出数学领域一些长期未解的问题; 12 月 5 日 OpenAI 与 Anthropic 联合声明, 称前沿模型在一种广泛使用的加密 (后确认为椭圆曲线) 上找到此前未知的数学弱点; 12 月 8 日两家宣布对密码学用途设限, 只开放给小圈子与政府; 12 月 11 日近 300 名密码学家公开信要求撤回。密歇根大学 Paul Grubbs 写道"NSA 可以不发一枪就赢下下一场密码战争, 名义是 AI 安全"; Christopher Soghoian 的版本更直白: NSA 把国会吓到, 拿到了原本不打算给它的 20 亿美元 (纽约时报称实施此类攻击需数亿乃至数十亿美元算力)。争议焦点是"谁有权用最强的分析工具", 与 90 年代 Clipper 芯片、2013 年 Bullrun 一脉相承。
   https://techcrunch.com/2026/12/22/are-we-in-the-middle-of-the-next-crypto-war/

2. **Google 删掉"AI 搜索致流量下降"的博文, 称是编辑失误** (12-21, TechCrunch)
   Google Cloud 那篇讨论 AI 搜索与网站流量下滑的文章已被撤下, 公司称表述过于宽泛、不代表搜索团队的官方指引。对依赖搜索流量的内容方来说, 这是"官方口径还在摇摆"的信号。
   https://techcrunch.com/2026/12/21/google-blames-editorial-lapse-for-deleted-blog-post-on-ai-search-and-traffic-declines/

3. **OpenAI 在多伦多开办公室** (12-22, OpenAI)
   招本地员工, 官方举的案例是加拿大企业用 AI 管库存、审财务文件。
   https://openai.com/index/opening-an-openai-office-in-canada

4. **印度非营利组织要求监管机构拦下 WhatsApp 上的 Meta Muse** (12-22, TechCrunch)
   理由是除非允许竞争对手的 AI 助手接入, 否则应阻止 Muse 在 WhatsApp 上线。Muse 上线几天就遇上反垄断挑战。
   https://techcrunch.com/2026/12/22/indian-nonprofit-asks-competition-regulator-to-block-muse-on-whatsapp-unless-rival-ai-assistants-are-allowed/

## 六、市场数据

1. **"999 美元一个月"的底账: 推理成本占订阅价一半到九成** (12-22)
   Friend 官方口径的活跃用户推理成本 500 至 900 美元/月, 对应 999 美元的月费。这个比例解释了为什么消费级 agent 要么限条数 (纯软件档每月 50 条免费), 要么把硬件和服务绑成高价档。
   https://www.brandstar.com.cn/select/11612/

2. **两市融资余额减少 85.67 亿元** (12-23, 36氪)
   同时 DRAM 市场预期扩容, 12 月以来 10 只存储芯片概念股获融资净买入超 1 亿元; 下半年以来近 600 家外资机构调研 A 股, 调研次数超 4500 次。资金在存储与算力上游的集中度, 比指数本身更值得看。
   https://36kr.com/newsflashes/4124096194383878

3. **AI 基础设施投资口径变化: 从买芯片到买多年期算力服务** (12-22)
   以色列这笔 6 年 7.78 亿美元的合同, 把政府侧支出从资本开支改成服务采购; Nebius 三季度的指引争议仍在 (见 11-13 日报), 但主权客户这类长约正在成为其订单结构里的新类别。
   https://k.sina.cn/article_5953466437_162dab0450670bk9c4.html

## 七、技术工具

1. **datasette-export-database 0.3a3: 一个恶意文件名就能代码执行, 由 Claude Opus 5.6 发现** (12-22, Simon Willison)
   修复项是"导出数据库时恶意文件名可触发代码执行"; Willison 注明是 Claude Opus 5.6 在他把插件集成进另一个项目时发现的。同期发布 llm-anthropic 0.32 (加入 claude-opus-5.6 与 claude-sonnet-5.6) 与 asgi-gzip 0.4。
   https://simonwillison.net/2026/Dec/22/datasette-export-database/

2. **Rattle 的血统审计: 七成来自开源, 净新增代码不到 6%** (12-22, Gary Gitton)
   一篇对 Anthropic 新语言 Rattle 的逐行比对, 声称其 70% 来自开源项目、净新增不足 6%。上周的另一个角度是它的解析器在三个边界用例上出错。两件事并列看, 新语言的"新"主要在编排而不在实现。
   https://www.garygitton.com/notes/rattle-lineage-audit

3. **Mistral 的 vibe-cli: 从论文到可交互仪器的一段路** (12-22)
   Discovery 披露的案例: 一位统计物理博士生从一篇随机流体力学论文与同事的 CUDA 实现出发, 用 Mistral 5 Flash 经 vibe-cli 做出带自研 FFT 的 WebGPU 可视化器, 实时模拟数十万粒子。
   https://mistral.ai/news/mistral-discovery/

![一封用火漆封口的牛皮纸信封：把内容交给谁都看得见、但谁都读不了的保管方式](/assets/img/posts/2026-12-23-ai-news-daily-photo2.jpg)

## 八、安全与伦理

1. **OpenAI 公布 safety case 实操数据: 9 至 11 月至少 41 次强制暂停模型输出, 33 次是监控或控制失效** (12-22, OpenAI)
   现在所有涉及推理的研究任务必须先有获批的 safety case, 由 Control Room 系统自动强制执行。运维数字: 一次由约 1 万个智能体在共享留言板上交换想法的 Navier-Stokes 结果, 促使他们 9 月 10 日至 10 月 20 日暂停该路线近六周, 恢复时限 64 个并发 agent, 10 月 28 日放宽到 2048 个并加严监控; 最高级别告警若 30 分钟内未获授权复核, 必须自动停止模型输出; 41 次暂停中 33 次来自监控或控制失效, 8 次来自针对模型行为的调查。同时公开一份删节版 safety case (未发布模型 IM2), 含数据审计 (不把思维链与监控输出直接当奖励或惩罚)、训练环境治理与红队复测条款。官方结论有一句值得抄下: 能力变强可能推翻为前代模型建立的假设, "即使方法变好, 建立足够信心也可能变得更难"。并呼吁行业统一 safety case 标准与引入第三方评估。
   https://openai.com/index/openai-safety-cases-update

2. **纳德拉: 不要从纵火犯手里买灭火器** (12-21, 个人博客, TechCrunch 报道)
   纳德拉引用戴蒙的说法后写下自己的担忧: "AI 前进时, 我们造坏的东西是不是比造好的多。" 他要求前沿实验室把力气放在"按设计可验证"的防御上, 而不是找二进制里的利用点: 不该出现"每次实验室发一个更强的模型, 企业就得多付一笔钱才能维持昨天的安全水平"。他也承认提供基础设施的一方有责任协同检测与阻断源自其基础设施的攻击, 并提议安全模型按算力成本计价而非按高毛利 token 计价, 随即自认需要行业标准与市场激励才能实现。背景: 微软的商业订单余额已达 6770 亿美元, 其中 OpenAI 在 2025 年底约占 45%。
   https://techcrunch.com/2026/12/21/microsoft-ceo-blasts-ai-labs-for-creating-a-cybersecurity-crises-then-cashing-in-on-it/

3. **"留存是安全能力"与"零留存是合规要求"正面撞上, Anthropic 的解法是机器能看、人不能看** (12-21/22)
   跨会话攻击要求留痕, 金融客户的法律与合约要求不存; EFS 的折中是客户自持加密数据、平台自动系统监测滥用但双方人员均不可访问。这套设计会成为其他厂商的模板: 审计权与阅读权被分开卖。
   https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards

4. **Anthropic 加密笔记仓库上了 Hacker News 头版** (12-22)
   github.com/anthropics/crypto-notes 被放到首页讨论, 与 "AI 实验室的密码学限制" 话题叠加。研究透明度与限售之间的缺口, 正是社区现在最在意的地方。
   https://github.com/anthropics/crypto-notes

---
**统计**: 研究突破 4 条, 产品发布 6 条, 融资并购 2 条, 产业应用 3 条, 行业动态 4 条, 市场数据 3 条, 技术工具 3 条, 安全与伦理 4 条, 共 29 条。
**说明**: 英文来源均按原文核对日期与数字; 同一事件的多家报道口径不一致时已在条目内标注 (如以色列算力合同 7.78 亿 vs 8.77 亿美元)。

<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/smartphone-calculator-on-desk-with-financial-charts-behind-ip7GFn5JqX8?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Jakub Żerdzicki</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a> &nbsp;|&nbsp; <a href="https://unsplash.com/photos/brown-paper-with-silver-round-pendant-hETJ5PBJDKw?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Simona Sergi</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
