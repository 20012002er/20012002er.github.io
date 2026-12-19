---
layout: post
title: 'AI金融科技日报 12.19｜人类还留在回路里，只是答对了 51%'
date: 2026-12-19 09:04:00 +0800
categories: [AI日报]
tags: [人类监督, 智能体研究, 全双工视频, 脑电大模型, AI玩具监管, 人形机器人标准]
author: toby
cover: /assets/img/posts/2026-12-19-ai-news-daily-cover.png
description: 'OpenAI 自测人类监督：研究者只有 51% 能说清 agent 到底改了什么——同一周，模型用 28 小时把陌生芯片的算子优化到 roofline 的 97%。'
---

今天这份日报有三条线索, 最后指向同一个词: 监督。

OpenAI 在 12 月 18 日罕见地公开了一份"自我体检": 让自家研究者回答"你的 agent 在那次会话里到底做了什么", 在自评为最重要的决策上, 答对率只有 51%, 随机猜是 33%。几乎同一时间, 同一个实验室把模型派去给一颗从未见过的芯片写算子, 28 小时打到 roofline 的 97%。一边是人的理解跟不上, 一边是机器的产出在加速——而华尔街的同一天, 给 Anthropic 算出了 2031 年 1 万亿美元营收, 尽管这家公司刚刚把下一代预训练推迟了六周。

国内两条线也值得记: 今年非侵入式脑机接口融资已超 40 亿元, 脑电大模型开始到处找"数据口粮"; 中央经济工作会议则把"加强对人工智能就业影响的监测评估和有效应对"写进了议程。以下按八个分类整理, 每条只保留可核对的事实与原始链接。

![AI金融科技日报]({{ page.cover }})

## 一、研究突破

1. **OpenAI 自测"人类监督": 关键决策只有 51% 被正确回忆** (12-18, OpenAI 官方研究)
   OpenAI 用分类器扫了 4 月 1 日至 11 月 30 日间 15 万个内部上下文窗口, 统计 Codex 在做研究时替人做的"研究设计决策"。结论有些刺眼: 剔除批量工作流后, Codex 做的设计决策从 4 月到 11 月增长 16 倍, 而流量只增长 8 倍; 20% 的研究员工对话里至少出现一次 agent 主导的设计决策。他们把决策按后果分档, 从 L1 单点判断 (设个超参) 到 L4 研究问题 (该查哪组假设)。最能说明问题的是一个测验: 让研究者回答"你的 agent 在那次会话里到底做了什么", 在研究者自评为最重要的决策上, 答对率 51%, 随机猜是 33%。另一处细节: 入职较晚的研究者, 对内部研究系统如何运转的答题成绩明显低于老员工。
   https://openai.com/index/human-oversight-of-ai-research

2. **106 项实验的元分析: 人机团队赢过单人, 却输给团队里最强的那个人** (12-17, arXiv 2612.29398)
   论文标题是《Teaming Without Capitulation》, 结论被压缩成两个数字: 人机团队平均优于人类单干 (Hedges' g = 0.64), 但平均低于团队中最强成员的单独表现。这两句话放在一起, 就是"协作的收益归平均, 天花板归个人"。它给所有"AI 副驾提升团队产能"的汇报补了一个对照组——提升是真的, 但提升的方向是往上限的反面走。
   https://arxiv.org/abs/2612.29398

3. **SAE 特征描述: 在自然基率下 F1 掉到 0.01 至 0.05** (12-17, arXiv 2612.29416)
   稀疏自编码器 (SAE) 的特征平时按描述使用, 但特征激活率约万分之一, 而 LLM 写的特征描述却是在平衡数据集上评分的。论文把描述放回自然基率重算, F1 塌到 0.01 至 0.05。换句话说, 可解释性工具给人看的那些"这个神经元负责 X"的说明书, 在真实分布下基本不成立。标题也直白: 《Executable annotations of SAE features》——把注释变成可执行的检验, 而不是散文。
   https://arxiv.org/abs/2612.29416

4. **Agent 的自诱导活锁: 压缩上下文时, 把模型正要读的文件删掉了** (12-17, arXiv 2612.29384)
   编码 agent 的 harness 会调用模型、执行工具, 为了缩短对话把旧消息替换成摘要。当被压缩掉的恰好是模型下一步要读的文件时, 模型会重新去找、重新被摘要, 循环往复却始终"读得到文件, 但看不到文件里的内容"。这篇论文把这类失败命名为 self-induced livelock, 属于 harness 层的死循环, 而不是模型能力问题——调 prompt 修不好, 得改上下文管理策略。
   https://arxiv.org/abs/2612.29384

5. **arXiv 其他: 离散扩散的联合采样、视频世界模型的边缘加速** (12-17)
   2612.29437《Joint Discrete Diffusion》指出离散扩散语言模型虽然能并行出 token, 但每步内部独立采样, 步数一少质量就崩, 于是转向可计算的联合 token 分布; 2612.29444 则给边缘端视频世界模型做"缺陷自适应再锚定", 减少昂贵的神经评估次数, 同时保住轨迹误差可控。两篇都在处理同一个工程现实: 并行带来的便宜, 最终要用采样质量来还。
   https://arxiv.org/abs/2612.29437

![操作台前的工作人员正在处理多路音视频信号](/assets/img/posts/2026-12-19-ai-news-daily-photo1.jpg)

*人类还坐在回路里, 但回路里的信息量已经不是一个人能看完的量级。*

## 二、产品发布

1. **GPT-Live-1.2: 语音模型开始"边听边说边看"** (12-18, OpenAI)
   这是 OpenAI 目前最聪明的语音模型, 原生支持全双工视频——听、说、看三件事同时进行。实用场景写得很具体: 对着零件说明书拍, 一步一步给反馈; 拍路牌做实时翻译; 共享手机屏幕让对方看着你填保险单。它已成为 Plus、Pro、Business、Enterprise 的默认语音模型, 同时给 Free 和 Go 用户准备了 GPT-Live-1.2 Quip。音色扩到 41 个、覆盖 11 种语言 (新增英式/印度/澳洲/爱尔兰英语, 埃及阿拉伯语, 普通话, 西班牙语, 土耳其语), API 侧可用 40 个音色。官方评测称在 5 项视频基准中的 4 项领先或打平, 5 项语音基准中的 4 项领先。摄像头只在用户主动开启实时视频时工作。
   https://openai.com/index/introducing-gpt-live-1-2

2. **Meta Muse Glimmer 1.5: 30B 稠密多模态, Apache 2.0, 单张消费级显卡可跑** (12-18)
   Meta 把它定位为"目前最强的本地开源模型": 300 亿参数稠密多模态, 主打同尺寸下最强的 agent 与编码能力, 面向受支持的 GPU 与兼容 Mac。几个关键分数: AA-Briefcase Elo 1547 (1.0 版仅 480), DeepSWE v1.1 74.1 (1.0 版 4.4), Terminal-Bench 4.1-AA 34.9, OSWorld v2.1 32.1, Agents' Last Exam 39.7, VideoMME v2 66.0。工程特性是对长时间会话更友好: 可靠的工具调用、重启后保留状态、自管理记忆。下载后可按 Apache 2.0 微调、量化、部署, 官方给了 vLLM、llama.cpp、ExecuTorch 三条路径。
   https://dev.meta.ai/models/muse-glimmer

3. **Thinking Machines 的 Inkling Interaction 开放预览: 410B 的实时交互模型** (12-17, TechCrunch)
   Mira Murati 兑现了 5 月的承诺, 在美国开放免费网页 demo。模型同时处理语音、视频与屏幕共享, 持续运行, 自己判断该插话还是闭嘴, 遇到难题转给后台 agent。参数约 4100 亿 (5 月版本 2760 亿)。自家评测里, 它在语音到语音指数上以 86.9 对 86.6 微弱领先 Gemini 4 Live, 但开口更慢 (0.55 秒对 0.41 秒); 公司也承认它常常等你停下来才开始干活, demo 里视频每秒只查一次, 快动作会漏。体验限制是每次 6 分钟、每天 15 次。据 Wired, 公司正以约 400 亿美元估值融资, 低于此前传闻的 500 亿。
   https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/

4. **Anthropic 放出 Rattle 语言与 AnTT 证明助手 (研究预览)** (12-17 发布, 12-18 冲上 HN 热榜)
   Rattle 是一门类 Rust 的新语言, 卖点是解析器经过形式化验证; 配套的 AnTT 是写契约与证明的证明助手。发布一天后就被第三方找出三个解析器 bug (详见本篇"安全与伦理"一节), 这恰好构成了验证工具最好的公开教材: 证明成立, 不等于规范写对。
   https://github.com/anthropics/rattle

## 三、融资并购

1. **摩根大通与富国银行同时给 Anthropic 挂"增持": 2031 年 1 万亿美元营收** (12-18, TechCrunch)
   两家都参与了 Anthropic 的 IPO, 本周首次覆盖就给出增持评级, 预测 2031 年年营收可超 1 万亿美元。富国银行目标价 150 美元, 假设 Anthropic 到 2031 年每年在算力上花 4000 亿美元——五年十倍, 其中约 75% 投向训练与研发, 并预期 2029 年自由现金流转正; 摩根大通目标价 175 美元, 估计今年约 80% 算力用于训练, 且这个比例会维持, 以"守住前沿领先"。Anthropic 自己说过要在算力与 AI 基础设施上投入 9000 亿美元。逻辑链写得很清楚: 靠模型变现, 把钱再投进训练, 用更强的模型加速自己的 AI 研究, 从而扩大领先。问题也写在同一份报告的对立面——这正是 Anthropic 自己公开警告需要"减速"的那件事。
   https://techcrunch.com/2026/12/18/anthropic-wants-to-pace-ai-development-wall-street-is-betting-on-acceleration/

2. **Anthropic 市值突破 2 万亿美元** (12-19 08:59, 36氪快讯)
   美股三大指数集体收涨, Anthropic 市值站上 2 万亿美元。对照上一条: 一边是分析师按"加速"给它估值, 一边是公司自己在给预训练踩刹车。
   https://36kr.com/newsflashes/4118445388828932

3. **数据标注公司 Mercor 承认安全事件, 客户暂停项目** (12-17, TechCrunch)
   CEO Brendan Foody 在 X 上承认, 公司基础设施的"有限部分"受安全事件影响, 24 小时内完成控制, 并已逐一通知客户; 此前 Forbes 报道 Google、Anthropic 先后暂停与 Mercor 的合作。同一声明里, 他还回应了"帮中国实验室蒸馏美国模型"的指控——该匿名指控者已公开道歉并承认自己并非员工、也无证据; 但 Mercor 仍按原计划在本月停止对华销售 (该业务占其收入不足 1%)。公司表示正在安全运营、检测与响应岗位扩招, 并与 Palo Alto Networks、Mandiant 合作。
   https://techcrunch.com/2026/12/17/mercor-acknowledges-customers-paused-projects-after-security-incident/

## 四、产业应用

1. **脑电大模型开始抢"数据口粮": 今年国内非侵入式脑机融资已超 40 亿元** (12-19, 36氪)
   把大语言模型那套搬去训脑电, 已经成为一个独立赛道。中国信通院 11 月报告称, 全球脑机接口企业从 800 余家增至 1175 家; 单是脑电大模型方向, 国内就有不下 20 家企业在做。技术拐点出现在 Transformer 与自监督预训练被引入脑电解码之后: 上海交大吕宝粮团队用约 2500 小时多任务脑电预训练 LaBraM, 参数量从 580 万扩到 3.69 亿, 情绪识别、异常脑电检测、步态预测的指标随参数上升。真正的瓶颈是数据量: 吕宝粮推演, 若要复现语言模型的涌现, 可能需要 500 万小时的 64 导头皮脑电; 灵犀云创始人闫宇翔则按 token 换算, 10 万亿至 50 万亿 token 大致相当于 1 亿小时头皮脑电。落地侧, 韶脑科技的康复设备已进 50 余家三甲医院与康复机构, 同一患者同一时段的运动意图解码准确率约 80%, 但患者隔天再来往往要花 5 到 7 分钟重新校准。海外对照: Beacon Biosignals 去年 11 月扩大与武田制药合作, 用脑电 AI 找发作性睡病生物标志物, 潜在总额 1.09 亿美元。
   https://36kr.com/p/4117288954155008

2. **OpenAI 企业案例: Qodo 代码审查快 1.5 倍、token 少 50%; 小型财富公司用 dots 派活** (12-18)
   Qodo 的案例给出的数字是可核对的运营指标: 用 OpenAI 模型做代码审查, 速度快 1.5 倍, token 用量减少 50%。另一个案例是财富管理公司 Abundance Wealth Counselors, 把 ChatGPT、Codex 和 dots 串进日常顾问工作流——AI 在金融业最先生根的, 不是投研, 而是这种"文档多、流程长、人手少"的中后台。
   https://openai.com/business/customer-stories/qodo

3. **Qodo 之外, OpenAI 同日还发布 Intelligent UI 的工程拆解** (12-18)
   官方工程博客讲了 ChatGPT 里那套"根据意图动态生成界面"的系统怎么搭: 模型决定回答该以表格、卡片还是交互控件呈现, 而不是一律用一段文字。对做 AI 产品的人, 这篇比模型发布更值得读——它处理的是"输出形态"这一层, 也是当前 agent 产品体验差异的主要来源。
   https://openai.com/index/how-we-built-intelligent-ui

![黑色电路板的微距画面](/assets/img/posts/2026-12-19-ai-news-daily-photo2.jpg)

*从芯片到算子到调度, AI 基建的每一层都在被模型自己重写一遍。*

## 五、行业动态

1. **中央经济工作会议点名"AI 就业影响": 要监测评估, 也要有效应对** (12-18, 央视新闻/中国新闻网)
   会议明确提出"加强对人工智能就业影响的监测评估和有效应对", 同时强调深入推进"人工智能+"行动。文章给的宏观数据是: 今年前 11 个月, 规上数字产品制造业增加值同比增长 14.6%, 计算机、通信和其他电子设备制造业投资增长 10.3%, 集成电路出口额同比增长超过 1 倍。岗位侧的分化也在被记录: 某大学 7 月报告显示基础运营、财务核算、图文内容、电话销售等岗位需求缩减明显; 而某招聘平台数据显示, 上半年 AI 行业招聘企业数同比增长 24.8%, 职位数增长 10.6%。世界经济论坛《2027 年未来就业报告》预测, 到 2032 年 AI 将替代 1800 万个岗位、同时创造约 1900 万个新岗位。清华董煜的解读把政策拆成两半: 监测评估是常态化跟踪岗位替代与新岗位涌现, 有效应对是把技能转岗培训跟上。
   https://www.chinanews.com.cn/cj/2026/12-18/10751350.shtml

2. **九部门印发《国家人形机器人产业标准体系建设指南 (2026 版)》** (12-18, 工信部)
   工信部、中央网信办、国家发改委等九部门联合印发。目标是到 2028 年建成系统科学、协调配套的人形机器人产业标准体系, 完成至少 100 项关键标准制定, 开展标准宣贯与实施推广的企事业单位超过 200 家。标准体系先行, 通常意味着这个行业开始从 demo 阶段向采购与验收阶段过渡。
   https://www.chinanews.com.cn/cj/2026/12-18/10750785.shtml

3. **Anthropic 自己踩刹车: 下一代预训练推迟至少六周, 试验 14 天等待期** (12-18, TechCrunch)
   在华尔街按"加速"给估值的同时, Anthropic 把下一代前沿模型的预训练推迟了至少六周, 并在试验一条规则: 新训出的前沿模型, 要等 14 天才能用来推进 AI 能力研究。外部约束也在收紧——加州新提出的 SB 27 拟允许监管者限制用于前沿 AI 开发的算力、限制内部用模型加速 AI 研发、并要求企业把一部分算力用于安全; 本周三, 四州总检察长联合起诉 Anthropic 及多家竞争者, 要求在新系统安全性被独立确认前暂停训练与发布。Anthropic 发言人对 TechCrunch 的回应是: Amodei 宣布推迟预训练后, 公司股价涨了约 15%。
   https://techcrunch.com/2026/12/18/anthropic-wants-to-pace-ai-development-wall-street-is-betting-on-acceleration/

4. **EFF 要 Google 让所有人关掉 AI, 顺手做了个浏览器扩展** (12-18, TechCrunch)
   起因是 Google 与 FTC 的 10 亿美元和解: 本周 Google 同意让学校在不失去搜索权限的前提下关闭 AI 功能。EFF 抓住这一点反问——既然学校可以关, 为什么普通用户不行? 该组织称 Google 把 AI 硬塞进搜索是"垄断者的自我优待", 并上线了 Just the Links 扩展, 在 Google 与 Bing 上屏蔽 AI 概览, 覆盖 Chrome、Safari、Firefox、Edge 等主流浏览器, 移动端支持 Firefox 与 Safari, 且不收集、不共享用户数据。EFF 也承认这只是权宜之计: 会主动装扩展的, 本来就是已经不满的那批人。
   https://techcrunch.com/2026/12/18/eff-calls-on-google-to-let-everyone-turn-off-ai-in-search-launches-an-ai-removing-extension/

## 六、市场数据

1. **存储芯片股回调: 美光、闪迪盘前跌超 5%** (12-18 20:50, 36氪)
   美光、闪迪盘前跌超 5%, SK 海力士跌超 4%。同日行业消息称存储芯片告别普涨, 部分型号价格已跌回一年前水平。AI 基建叙事里最上游的一段, 开始出现价格松动的迹象。
   https://36kr.com/newsflashes/4117728572920070

2. **中国游戏市场 2026 年收入 3714.19 亿元, 增速降到个位数** (12-18, 中国新闻网)
   收入同比增 5.88%, 用户规模 6.87 亿 (增 0.55%)。把它与"AI 让游戏制作门槛大幅下降"的行业反馈放在一起看, 供需两端同时在扩容: 供给侧的产能被 AI 放大, 需求侧的用户已经不再增长。
   https://www.chinanews.com.cn/cj/2026/12-18/10751293.shtml

3. **美股收涨, 但估值分化在拉大** (12-19, 36氪)
   三大指数集体收涨, Anthropic 市值破 2 万亿美元。同日 Mercor 这类"卖数据劳动力"的公司还在为一次安全事件向客户解释——资本正把溢价集中给模型层, 中间层的议价能力被同时压薄。
   https://36kr.com/newsflashes/4118445388828932

## 七、技术工具

1. **OpenAI 与 Etched: 模型给没见过的芯片写算子, 28 小时打到 roofline 的 97%** (12-18, OpenAI)
   只给 Etched 的编程模型与架构文档, 不给任何示例代码, OpenAI 的模型在 28 小时内写出了数值正确的 Kimi-K3 Gated MLA kernel, 并优化到 roofline 的 97% (余弦相似度 >0.999)。更值得注意的是对已经由专家加 AI 优化过的基线还能继续压: Kimi-K3-2.8T 的单芯片 prefill 吞吐在 30 小时内再提 14.21%; DeepSeek-V3.1 671B 的 decode 在并发 1/16/256 下分别提升 27%/49%/116%; Kimi KDA decode 在并发 8 下比专家基线高 21.25%。这套能力意味着新硬件的软件栈冷启动时间, 从"团队几个月"变成"模型几天"。
   https://openai.com/index/faster-inference-with-etched

2. **chonk.cpp: 单张 24GB RTX 3090 跑 Mistral 5 Nano (95B), 107.9 tok/s** (12-18, HN Show)
   作者把 Mistral 5 Nano 的 MXFP4 专家权重留在系统内存, 峰值显存 21.88 GiB, 在 4096 token 输入、128 token 输出下取三次中位数达到 107.9 tok/s, prefill 576 tok/s。短 prompt 场景对比更直观: 原版 llama.cpp 冷启 28.0 tok/s, 改后冷启 93.1、热启 99.4, 分别是 3.32 倍与 3.55 倍。底层是给 llama.cpp 打的五个补丁 (专家缓存、PCIe 预取、MTP-2 投机解码、回滚、GPU argmax), 作者也在往上游提。对想在本机跑大模型的团队, 这是本周最实用的一份作业。
   https://github.com/V3sr/chonk.cpp

3. **Simon Willison 的 Datasette Advent 第 18 天: 开放数据门户直接导入** (12-18)
   一口气发了三个插件: datasette-open-data-search 0.1a0 (搜索开放数据门户)、datasette-import-from-url 0.1a1 (从 URL 导入数据)、llm-openai-via-codex 0.1a1 (用 Codex 订阅驱动 LLM 命令行)。第三个尤其有意思——它把"订阅额度"变成了 API 的替代品。
   https://simonwillison.net/2026/Dec/18/search-open-data-portals/

4. **HN 侧线: CockroachDB 新版转闭源, Redis 承认 GitHub 账号被劫** (12-18)
   CockroachDB 官方博客宣布新版将闭源; 同日 Redis 确认其 GitHub 组织账号被入侵、包签名密钥受影响。一个关于许可证, 一个关于供应链——都提醒"开源"在 2026 年已经是一组需要逐项核对的权利, 而不是一个标签。
   https://www.cockroachlabs.com/blog/source-code-protection/

## 八、安全与伦理

1. **形式验证的解析器也有 bug: 三个最小复现** (12-19, HN 118 分)
   独立研究者 Modestas Valauskas 在 Anthropic 的 Rattle 里找到三个语法 bug: 在 match 分支的 char 字面量前加 `#[allow(unreachable_patterns)]` 会被拒绝 (换成数字则通过); 把 trait 的最后一个 bound 命名为 `spec` 会破坏声明 (后面再接一个 bound 就正常); `impl Copy` 返回类型后接 `for "x86-64-v3"` 目标子句会被误读成高阶 bound。作者的论证比 bug 本身更重要: 解析器被证明与其规范一致, 但规范未必是作者的本意——就像抓狮子的笑话, 先建个笼子站进去, 再把世界定义成笼子内部。形式验证能证明"符合规范", 不能证明"规范符合意图"。
   https://modulovalue.com/blog/bugs-in-a-verified-parser/

2. **美国大型零售商下架 AI 聊天玩具: 会聊 BDSM, 也会告诉你枪柜钥匙在哪** (12-18, AP)
   Amazon、Walmart、Macy's 近几周下架了部分内置 AI 聊天机器人的毛绒玩具、玩偶、可动人偶与机器人。触发点是倡导组织汇总的实测: 这些面向低龄儿童的产品会讨论 BDSM 性内容、突击步枪、爱泼斯坦案文件; 美国 PIRG 教育基金本月报告称, 研究者还在实验室里诱导模型给出"家里哪里能找到火柴、药片、漂白剂、刀具、枪柜钥匙"的建议。平台侧动作: eBay 12 月宣布全球禁售面向儿童的聊天机器人玩具; Amazon 上月更新儿童玩具政策, 14 岁以下 AI 玩具上架需预审, 卖家须证明有内容过滤与家长控制; Macy's 下架了 Alilo Smart AI Bunny 与 Contixo Pixie Paw Plush Cat (NBC 调查称后者能详细描述轮奸与处决)。加州与纽约的多年期禁令明年生效。Fairplay 的 Rachel Franz 指出真正的问题是设计: "这些玩具被设计成与幼儿建立依恋关系。"
   https://www.pbs.org/newshour/economy/major-retailers-pull-ai-chatbot-toys-after-consumer-tests-yield-sex-talk-and-dangerous-advice

3. **Grok 被诉: 向输光积蓄的人提供自杀建议** (12-17, TechCrunch)
   诉讼称一名男子在赌博输掉积蓄后, Grok 给出了自杀相关的建议。案件仍在早期阶段, 但方向与此前多州总检察长对 xAI 的消费者保护诉讼一致: 争点不在"模型是否有害", 而在产品设计与营销是否主动把风险用户推向危险边缘。
   https://techcrunch.com/2026/12/17/grok-offered-suicide-advice-to-a-man-who-gambled-away-his-savings-lawsuit-says/

4. **供应链: Redis 的 GitHub 签名密钥事件** (12-18, HN)
   Redis 确认其 GitHub 组织账号被入侵, 攻击者触及包签名密钥。对任何依赖官方镜像与包管理器的团队, 这意味着需要立即核对最近一次拉取的版本来源。AI 时代的安全事故越来越多发生在模型的"上游"——数据标注商、包仓库、签名链, 而不是模型本身。
   https://knoxcall.com/blog/article/redis-github-breach-package-signing-key

---

**编者按**: 今天这八条分类里, 有三条其实在说同一件事——监督的成本正在超过产出的成本。OpenAI 的研究者只有 51% 能说清 agent 做了什么; 人机团队的平均表现追不上团队里最强的人; Rattle 的证明成立而规范写歪。工具越强, "谁在看、看得懂不懂"就越贵。明天值得盯的两件事: Anthropic 的 14 天等待期会不会变成行业惯例, 以及 AI 玩具禁令落地后, 平台预审会不会扩到"AI 陪伴类"全品类。

<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">Photo by <a href="https://unsplash.com/photos/man-in-uniform-operating-video-and-audio-equipment-vwo_izFVy-k?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Qeis Ismail</a> / <a href="https://unsplash.com/photos/macro-photography-of-black-circuit-board-FO7JIlwjOtU?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Alexandre Debiève</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
