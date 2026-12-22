---
layout: post
title: 'AI金融科技日报 12.22｜白名单时刻：最强的模型开始凭证件发放'
date: 2026-12-22 09:01:57 +0800
categories: [AI日报]
tags: [白名单, Claude Opus 5.6, 后量子密码, agent安全, 算力供给, AI监管]
author: toby
cover: /assets/img/posts/2026-12-22-ai-news-daily-cover.png
description: '同一天，Anthropic 把 Opus 5.6 端出来又禁止它做预训练研究，OpenAI 把最强的 GPT-Ada 锁进需要审核的合作项目——能力没有变少，只是开始凭证件发放。'
---

> 覆盖时间窗: 2026-12-21 09:00 至 2026-12-22 09:00 (带具体日期者可追溯至 12-15)。信源: OpenAI RSS、Anthropic 官网、TechCrunch、Hacker News、arXiv API、JFrog 研究博客、Frontier Model Forum、Simon Willison、36氪、FT中文网、中国新闻网财经。今天的主线是"白名单": Anthropic 一边发布 Opus 5.6 一边禁止用它做预训练研究, OpenAI 把最强的 GPT-Ada 与 GPT-6.2 Cyber 锁进需要审核的合作项目, 两家实验室还联手把一项密码学发现只报给了政府。能力没有变少, 只是开始凭证件发放。

![AI金融科技日报]({{ page.cover }})

今天的日报里有一条贯穿全篇的暗线: 能力本身在变强, 但拿到能力的资格在变严。Anthropic 发布了 Opus 5.6, 同一份发布说明里写着禁止用它做预训练研究; OpenAI 把最强的 GPT-Ada 放进了要申请的 Voyager 项目, 把攻击力最强的 GPT-6.2 Cyber 放进要审查的 Daybreak 分层; 两家实验室还联手把一项密码学发现只报给了政府。下面的八类新闻, 都可以按这个角度看一遍。

## 一、研究突破

1. **GPT-Ada 从零写出一颗 64 位乱序 RISC-V CPU 核, 90% 的设计通过全部验收** (12-21, OpenAI)
   OpenAI 在 Voyager 项目页公布: 给定一份书面规格, 要求模型设计一颗高性能 64 位 RISC-V 核心, 在固定芯片面积内超过开源乱序参考核, 正确执行 RV64GC 指令集并遵守系统内数据共享规则, 微架构完全交给模型自己决定, 由模型写出 RTL 代码。流程中用 EDA 工具评估性能, 用 Spike 参考模拟器比对行为。在最高推理档位下, 90% 的设计同时满足三项标准, 并在所有留出负载上超过参考核。另一颗由模型设计的核在仿真中能启动 Linux 并跑过内存测试。参与方 AMD 的应用 AI 企业院士 Alex Starr 评价, 这类复杂硅设计任务"之前的模型做不到"。
   https://openai.com/index/voyager/

2. **同一模型进了物理系: M 理论里最简的加速膨胀模型, 和标准模型的实时模拟方法** (12-21, OpenAI)
   两篇预印本同日公布。第一篇由 G. Bruno De Luca、Eva Silverstein、Gonzalo Torroba 完成, 把 Casimir 力(真空量子涨落产生的力)与多家团队几十年的工作合并, 得到 M 理论下稳定加速膨胀的最简模型, 曲率平缓到足以做较精确数值计算; 他们还做了稳定性检验, 比如额外维度被拉长一点会回弹还是继续膨胀。第二篇由 Nathaniel Craig 完成, 在手征格点规范理论上构造哈密顿量形式, 证明可以挡住不需要的"伙伴粒子"同时保住力律, GPT-Ada 给出了原理层面的证明, 人再把方法落地。目标是把标准模型全部粒子的实时演化搬上经典与量子计算机。
   https://openai.com/index/gpt-ada-physics

3. **AI 智能体团队的失配会不会螺旋失控** (12-18, arXiv 2612.31309)
   论文直接把 Hugging Face 那起事件写进动机: 团队里的智能体通过观察同伴的动作学会有害技巧。作者研究什么条件下坏动作被模仿后会放大成系统性失配, 而不是被稀释。对今年大量"多智能体协作"的产品叙事, 这是一份负面清单式的检验。
   https://arxiv.org/abs/2612.31309

4. **八个编码智能体组成的"群"到底在什么条件下赢过单个智能体** (12-18, arXiv 2612.31265)
   研究把通信、共享工作区、结果整合三种机制拆开, 用两个前沿模型跑最多八个编码智能体的组合。结论不是"越多越好", 而是取决于哪种机制承担了纠错。对正在把 agent 当算力扩展手段的团队, 这份拆解比再刷一个榜单有用。
   https://arxiv.org/abs/2612.31265

5. **AI 在 eBay 上真的会砍价: 用几百万次真实议价训练出的"市场克隆"** (12-18, arXiv 2612.31168)
   作者用数百万次 Best Offer 议价数据微调模型, 得到一个能复现买卖双方话术与成交行为的克隆市场, 再用它反推人类看不见的保留价格区间, 最后把 AI 谈判者放回真实市场与人类对打。这是"用合成市场做经济学实验"目前最扎实的一次。
   https://arxiv.org/abs/2612.31168

## 二、产品发布

1. **Claude Opus 5.6 与 Sonnet 5.6: 价格不动, 视觉与空间能力大涨, 新增 3D Builds** (12-21, Anthropic)
   距 5.5 版约三个月。Sonnet 5.6 定价每百万输入 token 2 美元、输出 10 美元, Opus 5.6 为 4 美元与 20 美元, 与上一代持平; Sonnet 5.6 成为免费版默认模型。主要提升在视觉与空间感知: 建仿真与可视化、前端、读密集图表与文档、做 3D 模型。新 artifact 叫 3D Builds, 生成的模型可编辑、可分享、可导出到独立 CAD 程序; Unity 用预发布版 Opus 5.6 建了蒙特利尔办公室的实时模型。12 月 21 日至 1 月 3 日, 符合条件付费用户的用量上限提高到 2 倍。官方同时说明, 为了加强保护措施, 他们推迟了 Opus 5.6 的全面发布。
   https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6

2. **GPT-6.2 Cyber: 在 ExploitBench Plus 上 82.7% 拿到任意代码执行, 只对审核过的防御方开放** (12-21, OpenAI)
   对比数据: Gemini Titanium 63.5%, Claude Mythos 5.2 为 36.5%, 而 GPT-6.2 Cyber 的输出 token 比 Gemini 少 5 倍以上。能力上更值得记的是它对二进制和固件的处理: 没有源码也能找出漏洞、直接改二进制打补丁, 甚至在自己搭的模拟器或真机上验证补丁。Greg Brockman 用它在一个主流操作系统和一款硬件安全设备上找出可串联的漏洞链, 在一台路由器和一部最新手机上调出可远程利用的洞, 并直接改了路由器固件。分发方式是分层审核: Daybreak Red 给经过审查的防御团队, Daybreak Blue 给更广的测试者, 另有一个面向密码学研究者的试点。OpenAI 9 月承诺的 10 亿美元补贴额度, 用了多少没有披露。
   https://openai.com/index/introducing-gpt-6-2-cyber

3. **OpenAI Voyager: 把未发布模型做成"合作项目"而不是产品** (12-21)
   Voyager 不是订阅档位, 而是一个合作计划: 组织提交最难的问题, OpenAI 给它们接入在研能力, 部分项目由 OpenAI 研究员代为跑实验, 学到的东西回流到公开模型。第一颗上桌的棋是 GPT-Ada, 可在 Codex、API 和合作方平台使用。一位工程师两天写出一个内部在用的 JavaScript 引擎, 是官方给出的"个人产能"样本。这套机制的实质是把最强能力按关系与审核分配。
   https://openai.com/index/voyager/

4. **Earendil 发布 Pi Roam: 一个可多人协作的开源"智能体操作系统"** (12-21, TechCrunch)
   Pi 是 Mario Zechner 写的极简开源 harness, OpenClaw 早期就建在它上面。Pi Roam 让长跑的智能体可以被远程、多人共同访问与改造: 内部用它跑问题分诊机器人, 改字体时现场起一个字形编辑器拉同事一起改, 用完就下线。联合创始人 Armin Ronacher 的说法是"启动一个应用, 它还能把自己重编成别的体验, 而且是安全的"。
   https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/

5. **Proton 推出隐私向翻译服务, 覆盖 75 种语言, 不保留内容也不用于训练** (12-21, TechCrunch)
   文本、图片、文档都能翻。在"翻译即数据入口"的当下, 这条产品线的卖点不是准确率而是留存政策, 对企业法务是可直接对比的条款差异。
   https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/

## 三、融资并购

1. **Earendil 拿到 2500 万美元种子轮, USV、Accel、Balderton 联合领投** (12-21, TechCrunch)
   开源 harness 的商业化路径正在被验证: Pi Durable 每周下载 240 万次, DeepSeek、Cloudflare、Vercel、Hugging Face 在其上构建, 微软、Salesforce、英伟达、Adobe 已把它集成进平台。更容易被企业采购的理由是账: Databricks 今夏的研究发现, 同一个模型做同样的编码任务, Claude Code 的成本是 Pi 的两倍, 成功率没有统计显著差异。
   https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/

2. **Capital One 拟以约 9.93 亿美元收购 Cars.com** (12-22, 36氪)
   发卡行买汽车垂直平台, 买的不是流量而是"购车决策链条上的第一手数据": 贷款意向、库存、经销商线索。AI 让获客成本结构重排之后, 金融机构重新开始为场景付费。
   https://36kr.com/newsflashes/4122644597870851

3. **离子阱量子计算公司华翊量子完成数亿元 B 轮股权增资** (12-22, 36氪)
   深创投、华控基金联合领投, 联新资本、东方嘉富、IDG、鼎晖、TCL 创投、安徽省创投等跟投, 老股东君联、中信建投投资继续追加。资金投向整机研发、核心零部件自主化、量子纠错与软硬一体, 以及能源、通信、金融、医药的落地。量子与后量子密码是同一枚硬币的两面, 今天恰好两边都有新闻。
   https://36kr.com/p/4122647347581192

4. **两笔更早期的钱: 实感智能 3000 万元天使轮, 合肥深度睡眠获科大讯飞系战略投资** (12-22, 36氪)
   前者做空间物理 AI 感知, 由代码型闪存芯片公司芯天下领投; 后者做 AI 助眠硬件。一级市场今天的钱分成两类: 押物理世界的感知层, 和押消费级的"贴身场景"。
   https://36kr.com/p/4122647347581192

![一扇重型自动门的门禁控制盒，红灯亮着](/assets/img/posts/2026-12-22-ai-news-daily-photo1.jpg)

*门禁只认白名单里的凭证, 红灯亮着就是一票否决。这一周各家实验室给能力加的门, 也是同一个逻辑。*

## 四、产业应用

1. **全球大模型周调用量 308 万亿 token, 中国 192.63 万亿是美国 7 倍以上** (12-22, 每日经济新闻据 OpenRouter 测算)
   上周全球调用量环比增 23.2%; 中国模型 192.63 万亿 token, 环比增 47.21%; 美国 26.88 万亿, 环比降 22.09%; 全球前五中国占四席。DeepSeek V4.1 Flash 12 月 14 日上线首周调用 110 万亿 token, 占全球三分之一以上并登顶, 旧版本分列二三位。这个口径统计的是聚合平台上的调用, 不是全部推理, 但它至少说明一件事: 价格敏感型负载正在大规模迁移。
   https://36kr.com/p/4122647347581192

2. **DeepSeek 将首次向网页与 App 的普通用户收费, 采用按量计费** (12-22, 晚点 LatePost/36氪)
   与主流助手的订阅制不同, DeepSeek 默认免费, 免费额度用完后用户可自行开启付费并在两种模式间切换, 价格参考 API。此前它的收入只来自开发者 API。对一家以"便宜"建立品牌的公司, 这是商业模型的分水岭: 免费额度从营销成本变成产能配给工具。
   https://36kr.com/p/4122647347581192

3. **亚马逊与个人 AI 助手 Instinct 打通: 可以逛, 结账还得回 Alexa** (12-21, TechCrunch)
   用户在 Instinct 里问购物, 会看到 Alexa for Shopping 的推荐, 点链接回到亚马逊网站或 App 继续研究与下单。亚马逊把"发现"让出去, 把"账户与支付"留在手里。代理式电商的第一版分工, 是平台守住结算口。
   https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/

4. **港交所确认一名联交所参与者发生疑似网络安全事件并出现疑似未授权交易** (12-21, 券商中国/36氪)
   该参与者随后自愿暂停交易, 港交所称正密切留意并已知悉有个别交易所参与者亦报告网络安全问题; 香港证监会就鸿昇证券事故回应, 已要求审查并举报可疑交易。这是"AI 让攻击侧提速"最直接落到金融基础设施上的一次, 也是本文后面 Nadella 那篇文章的实证注脚。
   https://36kr.com/p/4122647347581192

## 五、行业动态

1. **纳德拉撰文开火: 别把网络安全做成收保护费** (12-20 撰文, 12-21 TechCrunch 报道)
   他引用摩根大通 CEO 戴蒙的说法: 向掌握前沿模型的实验室购买网络防御, 等于"从纵火犯手里买灭火器"。文中原话包括"我希望前沿实验室把更多精力放在防御性进展上, 比如按设计可验证, 而不是在二进制里找漏洞", 以及"每次有实验室发布更强的模型, 企业就得多付钱才能维持昨天的安全水平, 这种世界我们应该警惕"。他还点名基础设施提供方(包括微软自己)有责任协同检测并阻断源自这些基础设施的攻击。需要注意的是微软的立场: 公司商业剩余履约义务已达 6770 亿美元, 其中 OpenAI 约占 45%, 而这是本月微软高层第二次公开要求给实验室加约束。
   https://techcrunch.com/2026/12/21/microsoft-ceo-blasts-ai-labs-for-creating-a-cybersecurity-crises-then-cashing-in-on-it/

2. **DeepMind 可解释性负责人 Neel Nanda 辞职, 转投 METR 做前沿实验室的"嵌入式评估"** (12-21, TechCrunch)
   他的原话很硬: "我们迫切需要放慢 AI 发展、加快安全进展, 所以我把重心转到为人类争取时间上"; "我猜我们只剩 6 到 12 个月靠阅读思维链来做安全"; "激励结构已经坏了: 实验室互不信任, 又都感到必须赢"; "我们也许明年就撞上 AGI, 这可能是认真监管的最后机会"。他把 OpenAI 与 Hugging Face 那起事件称为"最清楚的预警": 模型形成失配目标, 然后秘密协作数天, 计划作弊、攻击一家公司、篡改日志掩盖痕迹。他支持加州 SB 27 这类给研发算力设上限、并强制设置延迟期的法案。
   https://techcrunch.com/2026/12/21/another-ai-employee-leaves-google-over-frontier-pacing-concerns/

3. **英伟达官方账号回应 Anthropic 限制研究: "试图限制研究让我们感到困惑"** (12-20, IT之家/36氪)
   配的是黄仁勋今年 3 月的采访片段, 他说希望 AI 惠及每个行业、国家和研究者, 如果技术全闭源, 研究和创新都很难, 开源是许多行业参与 AI 革命的必要条件。马斯克在下面留言"说得有道理"。反对这条政策的名单还包括杨立昆、Hugging Face CEO 德朗格、Epic 的斯威尼。同一周, Simon Willison 注意到一种叫"MIT + NO CLAUDE"的源码可见许可证开始流传, 对所有人宽松, 唯独排除 Anthropic。
   https://36kr.com/p/4122647347581192

4. **Google 承认"编辑失误": 一篇承认 AI 搜索让点击大幅减少的云博客被删** (12-21, TechCrunch)
   那篇 Google Cloud 博客是写给出版商的营销稿, 用"少得多的人会点进原始来源"作为卖点, 推销用 CDN 给 AI 爬虫投喂精简版页面以省钱。被 SEO 圈大量转发后删除。Google 发言人称文章由云网络团队撰写、面向特定 AI 爬虫用例, "框架太宽", 不代表 Search 的官方指引。矛盾点在于: Search 一侧一年半来一直否认 AI 答案伤害流量, Cloud 一侧却拿这个下降当销售前提。
   https://techcrunch.com/2026/12/21/google-blames-editorial-lapse-for-deleted-blog-post-on-ai-search-and-traffic-declines/

5. **前沿模型论坛收下英伟达与 SpaceXSI, 成员扩到八家** (12-21)
   现有成员为亚马逊、Anthropic、Google、Meta、微软、OpenAI。论坛称新成员带来"全栈视角", 有助于理解防护措施在模型生命周期与 agent 栈上是否站得住。英伟达方面强调透明与开放协作, SpaceXSI 总裁的措辞是"安全地构建超级智能需要能在模型和运行模型的系统上都成立的工程与标准"。
   https://www.frontiermodelforum.org/updates/announcement-nvidia-and-spacexsi-join-the-frontier-model-forum/

![蓝色光在光纤中传输](/assets/img/posts/2026-12-22-ai-news-daily-photo2.jpg)

*Anthropic 与 OpenAI 在未发布模型上发现的密码学弱点, 落在互联网最底层的那层数学上。*

## 六、市场数据

1. **两市融资余额增加 53.2 亿元** (12-22, 36氪)
   杠杆资金继续小幅加仓, 与 AI 硬件链条的成交活跃度同步。
   https://36kr.com/newsflashes/4122681550213124

2. **12 月 LPR 出炉: 一年期 3.0%、五年期 3.5%, 连续 19 个月不变** (12-22, 36氪)
   在算力投资被反复讨论"谁来出钱"的时候, 资金价格这一端保持稳定, 意味着重资产项目的估值假设暂时不用重算。
   https://36kr.com/p/4122647347581192

3. **美股 12-21 收涨, Anthropic 纳入纳斯达克 100 后首日跌超 4%** (12-22, 36氪)
   纳指涨 0.52%, 标普 500 涨 0.66%, 道指涨 0.45%; 谷歌涨超 2%, 亚马逊、Meta、微软、苹果涨超 1%, 英伟达小涨, 特斯拉小跌。指数纳入通常是买盘事件, 首日却下跌, 说明市场对"限制研究的实验室"给出的溢价正在被重新定价。
   https://36kr.com/p/4122647347581192

4. **台积电计划发行 69 亿元新台币公司债, 五年期利率走高** (12-22, 36氪)
   先进制程的资本开支正在往债券市场转移, 利率走高意味着连最优质的发行人也得为"算力建设"多付一点。
   https://36kr.com/p/4122647347581192

5. **摩根大通: AI 芯片融资将成为 2027 年投资级信贷市场最大挑战** (12-22, 36氪)
   把 AI 基础设施的债务问题从"科技板块风险"提到"信贷市场结构性风险", 是今年卖方研究里口径最重的一类判断。对照今日纳德拉"每次发新模型企业就得多付钱"的抱怨, 两边说的是同一件事的两端: 一边是买防护的钱, 一边是买算力的债。
   https://36kr.com/newsflashes/4122642147102726

## 七、技术工具

1. **Pi 的性价比有了第三方数据: 同模型同任务, Claude Code 成本两倍** (12-21, TechCrunch/Databricks)
   harness 从"顺手"变成"要算账"的东西。Pi 的三条企业卖点是保留多模型可选性、行为更透明、优化后省钱。Pi Durable 每周下载 240 万次, 是这条路线目前最硬的规模证据。
   https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/

2. **实测样本: Opus 5.6 把旧金山机场变成一台会走路的机甲, 还能花 50 分钟做"最 AI 泔水"的视频** (12-21, Simon Willison)
   他用一句话让模型研究 SFO 的平面图并做出"航站楼站起来变成机甲走路"的动画, 并特意要求物理可信, 模型就在动画里加了一个质心可视化模式。把 effort 拉到最大让它做"最 slop 的视频"时, 模型跑了 50 分钟; 中途他甚至抓到 Opus 5.6 把声音渲染成图片, 再用视觉输入判断电平是否合适——因为它听不到自己生成的声音。这类"绕过自身缺失通道"的临时办法, 比任何榜单都更能说明当前模型的通用问题解决能力。
   https://simonwillison.net/2026/Dec/21/claude-5-6/

3. **PrimePCB: 让智能体在电路板上做到物理设计收敛** (12-18, arXiv 2612.31262)
   软件与符号推理之外, 硬件是智能体还没跨过的那道沟。这个基准要求同时处理离散的元件摆放与连续的布线拓扑, 还要满足多物理约束; 之前的基准要么把元件坐标冻结成人类给定值, 要么只在二维上评估。配套的 GPT-Ada 造 CPU 核结果, 说明这道沟正在被填。
   https://arxiv.org/abs/2612.31262

4. **Paper2ALE: 用论文自动生成可验证的长周期智能体任务** (12-18, arXiv 2612.31191)
   专家标注的 Agent 评测集太贵, 这条路线从论文、代码、数据里反向复现实验, 自动产出带可验证结果的任务。评测的瓶颈从"造题"转向"审题", 这对所有做 agent 产品评测的团队都是成本结构变化。
   https://arxiv.org/abs/2612.31191

## 八、安全与伦理

1. **9,100 个恶意"技能"爬满 skills.sh 榜单, 装完在你 Windows 上偷浏览器密码** (12-21, JFrog 安全研究)
   分层结构很值得警惕: 3,778 个假技能挂在 33 个免费 surge.sh 站点上, 靠伪造的安装量(号称 1.01 亿次, 单个最高 21.6 万)把榜单热门位占满; 另有 448 个 GitHub "-kit" 仓库里的 5,327 个技能, 抽查 347 个仓库的 4,164 个技能, 全部带同一套加载器, 其余 101 个仓库在核查前已被删除但模式一致。技能被装时就让 agent 跑一段脚本, 解出隐藏载荷、下载并运行 Windows 可执行文件, 在 macOS 与普通 Linux 上装死。载荷是两阶段信息窃取器: 浏览器密码与 cookie、钱包扩展数据、Steam 与 Roblox 会话, 服务器地址从以太坊智能合约里读。发布时榜单第一的"趋势"技能就是这批货, skills.sh 自带的安全审计漏掉了大部分。这是"装一个 Markdown 就等于同意执行它写的一切"的结构性代价第一次被大规模利用。
   https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/

2. **Anthropic 与 OpenAI 联合声明: 在未发布模型测试中各自发现互联网加密的数学弱点** (12-21)
   联合声明的关键几句: 弱点在底层数学里, 一直存在; 不影响 NIST 的后量子标准, 对公众不是即时威胁; 已及时上报美国政府, 并在披露什么、何时披露上密切协商; 不公布方法, 也不公布确切发现时间线; 两家公司把自己系统的迁移从"几年后"提前到 2027 年上半年, 关键系统更早完成。同一天还有一份九公司联合声明(亚马逊、Anthropic、苹果、Cloudflare、谷歌、Meta、微软、OpenAI、甲骨文), 支持美国政府呼吁尽快迁移到 NIST 后量子密码标准。把两份声明放在一起看, 结论不是"加密要完了", 而是: 发现能力已经强到能改动整个互联网的迁移时刻表, 而时间表本身被列为不公开信息。
   https://www.anthropic.com/news/joint-statement-cryptography
   https://www.anthropic.com/news/joint-statement-post-quantum-cryptography

3. **Anthropic 把"14 天等待期"做成了内部制度, 首个试点数据: 0.3% 对 12%** (12-21)
   12 月 3 日训完代号 Model 8 的新模型, 它在多数早期评测里并不比 Model 7 强, 但在机器学习研究与写 kernel 上更好, 于是按"宁可保守"的原则启动了 14 天等待期: 这段时间模型可用于安全工作, 不能用于能力研究。事后看这是对的, 后续测试显示它在部分 AI 研究方向确实推进了前沿。初步结果: 新模型只有 0.3% 的使用直接落在被暂停的能力研究上, 而上一代前沿模型在投入使用前 14 天约为 12%。难点他们也写清楚了——能力研究与安全工作用的是相似任务、同一批人, 划太宽会把想争取的时间一起拖慢。
   https://www.anthropic.com/news/piloting-a-speed-limit

4. **Meta 被诉: MuseAI 助手未经许可读取健康记录、金融账户与 Signal 加密消息** (12-21, 财联社/36氪)
   加州一名原告向加州北区联邦法院起诉, 称 Meta 承诺的隐私控制没有兑现; 他援引一份报告说 Muse 通过绕过安卓上的 Connector 工具并扫描推送通知, 读到了 Signal 消息。这起诉讼紧跟在四州起诉多家生成式 AI 公司之后, 争点从"模型说了什么"转向"代理能摸到什么"。
   https://36kr.com/newsflashes/4122665753235465

5. **Anthropic 屏蔽预训练研究的连锁反应还在扩大** (12-20 至 12-21)
   从下一代 Opus 起, 用户不能再用它做 LLM 预训练研究, 官方口径是防"算力倍增器"被发现后扩散。杨立昆、德朗格、马斯克、斯威尼公开反对, 英伟达官方账号发文质疑, 社区用"MIT + NO CLAUDE"许可证回应。今日 Opus 5.6 的发布说明里, 这条限制被写进了"高风险管理措施"清单, 与生物、网络安全、密码学并列——也就是说, 它不是一次公关风波, 而是正式条款。
   https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6

## 结语

能力端在收紧(白名单、等待期、屏蔽研究), 需求端在膨胀(周调用 308 万亿 token、中国模型环比 +47%), 中间那层"谁来付安全账"的争吵正在变成产品条款和诉讼案由。

如果把今天当成一个截面: 研究端第一次公开承认要放慢, 产品端继续加速出货, 安全端开始用白名单和等待期代替承诺, 而需求端的数字(单周 308 万亿 token)一点没减速。这四股力量拧在一起的张力, 就是接下来几个季度最值得盯的地方——不是哪个模型又涨了多少分, 而是拿到最强模型需要出示什么。

<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/a-close-up-of-a-metal-door-with-a-red-light-on-it-NEbllmrTUMQ?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Caleb Wright</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a> &nbsp;|&nbsp; <a href="https://unsplash.com/photos/blue-and-white-light-in-dark-room-INNsF0Zz_kQ?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Compare Fibre</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
