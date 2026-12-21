---
layout: post
title: 'AI金融科技日报 12.21｜一份订阅，把所有人的会话标题广播了'
date: 2026-12-21 09:00:00 +0800
categories: [AI日报]
tags: [Gemini漏洞, IDOR, AI爬虫, 数据管道, 隐私边界]
author: toby
cover: /assets/img/posts/2026-12-21-ai-news-daily-cover.png
description: '不用登录、不用账号、不用聊天链接，一个订阅对象就能看到别人正在问 Gemini 什么。'
---

今天最值得记的两件事都跟"管道方向"有关。一条是往外推的: Gemini 的通知订阅把全球会话标题推到了陌生人的浏览器里, 不登录也能收, Google 给了 3.1 万美元赏金。另一条是往里抓的: 开发者用一个 24 小时建起来的仓库把 Anthropic 的爬虫挡在站点之外, 在 Hacker News 拿到 1380 分。中间还夹着参议院通过的新芯片出口管制、OpenAI 下线实验模型 EIM1, 以及一份把十年漏洞数据摊开的复盘——2026 年公开 CVE 已到 122,172 个。

![AI金融科技日报 12.21 封面]({{ page.cover }})

## 一、研究突破

1. **Flint: 半年内前沿模型在第一视角物理谜题上从 25.6% 跳到 98.1%, 反超人类** (12-17, arXiv 2612.29393, ICLR 2027)
   苹果与学界联合团队做了 Flint 基准: 283 个沉浸式三维环境里的物理谜题, 智能体只有第一视角视觉, 没有任何特权信息, 必须先从环境布局本身推断"我要干什么", 再动手操作机关。结果跨度极大: Claude Opus 4.8 (2026 年 5 月底发布) 成功率 25.6%, Gemini 4 Neon (11 月发布) 98.1%——六个月里失败率降了 39 倍。人类测试者平均 92.9%, 也就是说最新的前沿模型已经比人更会"在陌生环境里摸索机关"。
   https://arxiv.org/abs/2612.29393

2. **JoDD: 给冻结的扩散模型加一个十万参数的"联合头", 一半步数跑出 1.9 倍吞吐** (12-17, arXiv 2612.29437, ICLR 2027)
   离散扩散语言模型能并行生成很多 token, 但同一步内每个 token 是独立采样的, 步数一少质量就崩。这篇论文在冻结的扩散骨干上挂了一个小型线性链条件随机场头, 用精确的全词表归一化建模"缺失 token 的联合分布"; 两个工程点子让它在实践中成立: 低秩上下文参数化的成对转移(开销很小), 以及"一次性揭示全部缺失 token"的训练目标。跨四个冻结骨干 (iLLaDA、Dream、MDLM、Duo), 单个约 10 万参数的头在同等 token 熵下用一半步数超过原生解码 (1.9 倍吞吐); 人类文本竞技场评审也更偏好它, 而非一个比它慢 1.7 倍的微调模型。
   https://arxiv.org/abs/2612.29437

3. **DARC: 世界模型的缓存不再"猜", 而是用每次真实推理给自己校准** (12-17, arXiv 2612.29444, ICLR 2027)
   视频世界模型要在采样轨迹上做大量昂贵的神经网络评估, 缓存能跳过一部分, 但每次近似输出都会改变后续轨迹, 误差恰好在你跳过评估时不可观测。DARC 是免训练方法: 把每一次新鲜评估用两次——既是预测整段输出的锚点, 也是对它替代的那次预测的反馈; 用预调用预测误差校准, 当累计暴露量表明继续预测不再可靠时重新锚定。它的路由信号与复用误差的秩相关达 0.95 (此前方法最高 0.50)。在四类世界模型、七个基准上, 边缘级 Jetson AGX Thor 端到端加速 2.4 至 3.0 倍、能耗降 59% 至 70%, 五个 GPU 平台上最高 3.8 倍, 质量接近未加速模型。
   https://arxiv.org/abs/2612.29444

4. **Mistral 5 的架构账本: 4220 亿参数只激活 240 亿, 40 层里只有 8 层用 softmax 注意力** (12-18, Sebastian Raschka 架构笔记)
   Mistral 发布 Mistral 5 Flash (422B-A24B) 与 Mistral 5 Nano (95B-A7B), 与 NVIDIA Nemotron 团队联合预训练、由 Mistral 做后训练, 跑在 DSX AI Factory 平台上。Raschka 拆出的细节很有信息量: Flash 的 52 个解码块里 36 块带 MoE 层、4 块是稠密前馈、12 块干脆跳过前馈, 所以模型卡写 92 个子层 (52+36+4); Nano 是 40+28+4=72。Nano 的 40 个解码块中只有 8 个用 softmax 注意力, 其余 32 个用线性注意力; softmax 层用多查询注意力 (MQA, 所有查询头共享一组 KV 头), 并从 DeepSeek 稀疏注意力借了"稀疏"那一半——每个新 token 由索引器挑最多 2048 个位置。
   https://sebastianraschka.com/blog/2026/mistral-5-architecture-notes.html

## 二、产品发布

1. **TypeScript 7.1 悄悄塞进了一个插件系统: 可以直接 import .sql 和 .toml 并做类型检查** (12-20, Colin McDonnell)
   Content Mappers 是编译器内置的第一方插件机制, 不再需要 LSP 技巧或魔法。示例代码在原生 TypeScript 下即可通过类型检查: `import getAuthor from "./get_author.sql"` 得到的是 `Query<{id:number}, {id:number,name:string,post_count:number}, "maybeOne", "postgres">` 这种带方言与返回形状的类型; `.toml` 会被推断成 `readonly` 的嵌套字面量类型, `.vue` 组件也能直接拿 `DefineComponent<Props>`。对做开发工具的人来说, 这意味着外部语言/模板可以真正进入类型系统, 而不是停在编辑器边缘。
   https://colinhacks.com/essays/typescript-content-mappers

2. **DeepSeek 3FS 更新到 vnext: 加上纠删码和专用 KV 缓存客户端** (12-18 提交, 12-20 HN 249 分)
   3FS 是 DeepSeek 开源的高性能分布式文件系统, 这次 vnext 分支的两个变化指向推理基础设施: 纠删码降低存储冗余成本, 专用 KV 缓存客户端则把大模型推理里最占内存的那部分状态直接接到文件系统上。对自建推理集群的团队, 这比又一个模型榜单更实用。
   https://github.com/deepseek-ai/3FS/tree/vnext

3. **Mistral 5 Flash 与 Nano 以"预览"形式上架** (12-18)
   与上文架构笔记同源: Flash 单 token 激活约 240 亿参数, Nano 约 70 亿, 定位是"前沿能力下放到可批量部署的尺寸"。两家公司联合预训练这件事本身也值得注意——欧洲模型公司 + 美国芯片公司的联合体, 正在用 Nemotron 联盟的方式分摊预训练成本。
   https://sebastianraschka.com/blog/2026/mistral-5-architecture-notes.html

## 三、融资并购

1. **SK 拟在美追加 440 亿美元半导体投资, 三星已宣布 1330 亿美元** (12-19, 财联社/36氪)
   韩国一名政府官员 12 月 19 日对记者表示, SK 正寻求在美国追加 440 亿美元半导体投资, 而三星此前已宣布追加 1330 亿美元。该官员未透露 SK 这笔投资的具体细节。两条消息叠在一起, 是本周"算力主权"叙事里最硬的一块: 芯片产能的地理位置正在被财政与政治重新排布。
   https://36kr.com/newsflashes/4121236302369033

2. **曦华科技拟赴港 IPO, 募资 4.51 亿港元** (12-21, 36氪)
   募资规模不大, 但放在"浙江省级基金规模超 3500 亿元的耐心资本"(12-20, 中新网财经) 旁边看就有对照意义: 市场化资金小步试水, 政策资金顶大梁。硬科技的一级市场正在分成两种节奏。
   https://36kr.com/newsflashes/4121244124598277

3. **浙江"耐心资本"省级基金规模超 3500 亿元** (12-20, 中新网财经)
   官方口径是把省级基金做成长期资本供给, 支持企业科技创新。对 AI 与半导体这类回报周期长的赛道, 这类资金的期限结构比利率更关键。
   https://www.chinanews.com.cn/cj/2026/12-20/10752107.shtml


![一排老式邮箱，每一格里塞着别人的标题](/assets/img/posts/2026-12-21-ai-news-daily-photo1.jpg)
*每一格都贴着自己的名字，可锁孔朝向走廊那一面。*

## 四、产业应用

1. **印度占星 App 下载量 1.9 亿次, 首次超过约会 App** (12-20, TechCrunch/Sensor Tower)
   2026 年 1 至 11 月, 印度占星类 App 下载超过 1.9 亿次, 同比增长逾 100%; 约会类 App 下载下降 15% 至 1.71 亿次, 占星类在 6 月首次反超。变化的推手是 AI: 更个性化的解读、更快的响应。这是"AI 进入日常"最不硅谷的一种形态——不是生产力工具, 而是算命。
   https://techcrunch.com/2026/12/20/in-india-astrology-apps-have-overtaken-dating-apps-with-a-boost-from-ai/

2. **FAA 吹哨人: AI 工具 SMART 仓促上线, 管制员"困惑又沮丧"** (12-19, TechCrunch)
   一名联邦航空管理局空中交通管制员称, 名为 SMART 的 AI 工具"仓促整合"进工作流, 让同事们"困惑又沮丧"。这条没有具体事故, 但它是同类叙事的标准样本: 高风险岗位上, 工具上线速度由采购周期决定, 而不是由使用者的熟练度决定。
   https://techcrunch.com/2026/12/19/faa-whistleblower-says-ai-rollout-is-leaving-air-traffic-controllers-confused-and-frustrated/

3. **全国 6G 工业场景技术试验启动** (12-21, 中新网财经)
   官方表述是"6G 一盘棋"发展加快推进, 试验聚焦工业场景。AI 与通信的耦合点正在从"模型跑在云上"转向"模型跑在产线边上"。
   https://www.chinanews.com.cn/cj/2026/12-21/10752156.shtml

4. **江西九江加快布局人形机器人与低空制造产业** (12-20, 中新网财经)
   地方产业规划的又一份样本: 人形机器人与低空经济被放进同一张招商清单。观察这类新闻的价值不在口号, 而在后续的产能与订单数据。
   https://www.chinanews.com.cn/cj/2026/12-20/10752083.shtml

5. **车企智驾收费策略分化: 软件定价博弈升温** (12-21, 36氪)
   同一套智驾能力, 有的车企打包进车价, 有的按月订阅, 有的按功能解锁; 保险产品开始补全商业化闭环。智能驾驶的定价正在从"卖功能"转向"卖责任"。
   https://36kr.com/newsflashes/4121247376052485

## 五、行业动态

1. **"屏蔽 Anthropic 的流量": 一个 24 小时内建起的仓库, HN 1380 分** (12-20, GitHub/Hacker News)
   LEXUGE/robotic 仓库的简介只有一句"Block known Anthropic source networks", 12 月 20 日 11:23 创建, 当天即冲到 HN 榜首 (1380 分、598 条评论、615 star), 目前 README 已被作者移除。评论区里, 有人直接把它和 Anthropic 12-18 宣布屏蔽预训练研究挂钩; 也有人提醒这更像一场"认知战场"上的公关战。技术上它只是 IP 段清单, 情绪上它是一次公开投票。
   https://github.com/LEXUGE/robotic

2. **TechCrunch 给这场抗议数了票: 291 条反对, 8 条支持** (12-19, TechCrunch)
   AI 工程师 Tejas Kumar 统计了 X、Hacker News、Reddit 上共 374 条回应, 其中 291 条反对 Anthropic 的新限制, 只有 8 条支持。McCandlish 的原话是"我们预计这个做法不会受欢迎"——他预计对了。争点在于: 屏蔽预训练研究到底是安全措施, 还是对竞争者的"抽梯子"。
   https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/

3. **美国参议院一致通过新芯片出口管制法案** (12-20, TechCrunch/CNBC)
   法案纳入了此前失败的一项国防支出法案里的三段文本: AI Overwatch Act、Chip Security Act 与 Match Act。核心条款包括阻止最强 AI 芯片出口到中国、伊朗等对手国, 阻止向这些国家的公司出售芯片制造设备, 并要求企业追踪先进芯片的位置。参议员沃伦称这是"确保美国先进技术不会落到中国手里的关键一步"; 法案接下来移交众议院, 最快周一审议。
   https://techcrunch.com/2026/12/20/us-senate-passes-new-chip-export-controls/

4. **券商观点: 看好网安、国产 GPU 与率先释放业绩的 SaaS** (12-21, 36氪)
   中信建投的最新判断把三条线并列: 安全(事件驱动)、国产算力(政策与替代)、SaaS(业绩兑现)。这类研报不能当预测读, 但当"卖方共识"读很有用——它告诉你钱正在被建议往哪里放。
   https://36kr.com/newsflashes/4121235485167873

5. **中科院院士叶志镇: 长三角半导体集群呈"一超多强"格局** (12-20, 中新网财经)
   区域产业格局的判断来自一线材料学者, 落点是集群内的分工与配套, 而不是单纯的产能数字。
   https://www.chinanews.com.cn/cj/2026/12-20/10752118.shtml


![晨雾里挂着水珠的蛛网](/assets/img/posts/2026-12-21-ai-news-daily-photo2.jpg)
*网越密，越分不清谁是蜘蛛、谁是露水。*

## 六、市场数据

1. **2026 年公开漏洞数 122,172 个, 是 2016 年的约 19 倍** (12-20, Peter Vijeh 十年复盘)
   十年公开数据被拉成一张表: CVE.org 收录的漏洞从 2016 年的 6,457 个涨到 2025 年的 48,149 个, 2026 年至 12 月已达 122,172 个。作者自己也提醒, 这个跳升很大程度是"计数方式"变了: 更多厂商拿到 CVE 编号授权, Linux 内核从 2024 年起给大多数安全修复分配 CVE, 以及 2026 年 AI 扫描工具把大量报告灌给维护者。
   https://www.petervijeh.com/projects/hacks-and-outages

2. **单次数据泄露的平均成本: 全球 499 万美元, 美国 1150 万美元** (12-20, IBM/Ponemon 2026)
   同一份复盘里, 2026 年全球平均泄露成本创下 499 万美元的纪录 (十年前为 400 万); Verizon 2026 年报告则首次出现"利用软件漏洞"(31%) 超过"窃取凭证"成为头号入侵入口, 第三方供应链泄露占比升 60% 至 48%。
   https://www.petervijeh.com/projects/hacks-and-outages

3. **前九个月美国 3,064 起数据泄露, 5.73 亿份受害者通知** (12-20, ITRC)
   Identity Theft Resource Center 的统计显示, 2026 年前三季度泄露事件已达 2025 年全年的两倍以上, 第三季度单季 1,266 起、同比增 50%。FBI IC3 的损失金额则从 2016 年的 14.5 亿美元涨到 2025 年的 208.8 亿美元, 单条投诉平均损失从不到 5,000 美元升到约 20,700 美元。
   https://www.petervijeh.com/projects/hacks-and-outages

4. **勒索攻击创季度新高: Q3 录得 2,627 起, 同比增 61%** (12-20, Comparitech)
   折算下来约每天 29 起。另一侧是可用性: 单个数据中心宕机的频率连降五年 (Uptime Institute: 报障运营方占比从 2020 年的 78% 降到 50%), 但单次账单在涨——57% 的运营方称最近一次重大宕机损失超过 10 万美元, 五分之一超过 100 万美元。
   https://www.petervijeh.com/projects/hacks-and-outages

5. **2026 年 21 起重大云宕机, 中位时长 5 小时 50 分** (12-20, ControlPlane)
   涉及 AWS、Azure、Google Cloud、Oracle Cloud 与 Cloudflare。作者的一个观察值得记住: 平均每一天比 2016 年更可靠, 但共享的云区域、CDN 与安全代理把"单个上游配置错误"放大成了十亿美元级的单点故障。
   https://www.petervijeh.com/projects/hacks-and-outages

## 七、技术工具

1. **ai-drop: 一个 GPL 的"爬虫黑洞"** (12-20, HN 评论作者自荐)
   在"屏蔽 Anthropic 流量"的讨论里, 仓库作者顺带推荐了自己写的 ai-drop——按 UA 与 IP 段识别并拦截"行为不端的爬虫", 开源 (GPL) 可自建。它代表了一类正在普及的基础设施: 站点侧的 AI 爬虫防火墙。
   https://rocketgit.com/user/catalinux/ai-drop

2. **Datasette Lite 有了 Web Component 版本** (12-20, Simon Willison)
   Datasette Lite 用 Pyodide + WebAssembly 把整个 Datasette 跑在浏览器里, 现在可以作为一个 `<datasette-lite>` 自定义元素嵌进任何页面。对做数据文档的人, 这意味着"可查询的数据集"可以像图片一样被引用。
   https://simonwillison.net/2026/Dec/20/datasette-lite-web-component/

3. **Luxir: 开源的全文本 + 向量 + 分面搜索与分析引擎** (12-20, HN 105 分)
   把关键词检索、向量检索、分面筛选与分析放进同一个开源引擎, 是 RAG 栈里"少拼一个组件"的思路。
   https://luxir.org/

4. **Iskierka: 一个专门用来生成合成数据的编程语言** (12-20, HN)
   面向"造数据"而不是"处理数据"的语言设计, 语法层面就带约束与分布描述。合成数据管线正在从脚本堆叠走向有自己的 DSL。
   https://github.com/wojfil/iskierka

## 八、安全与伦理

1. **Gemini 的订阅 API 把全世界的会话标题推给了陌生人, 无需登录** (12-19, 漏洞赏金 $31,337)
   研究者 Paul Koeck 在 gemini.google.com 做常规 IDOR 检查时发现: Gemini 用 Google 内部的 Punctual 服务推送"任务完成"通知, 浏览器注册一个 watch 订阅, 订阅的对象路径里带着用户 ID 和会话 ID。他把用户 ID 的过滤条件删掉, 预期会报错, 结果订阅正常打开, 别人的会话更新开始流进来; 退出登录、无 cookie、无 OAuth token, 同一条流照旧。根因是 Gemini 给"每用户通知"的 owner 设成了 `is_public`, 而标题文本就在 objectPath 的第三个字段里 (任务还标着 in_progress 时就已经存在)。Google 给了 critical 级赏金 31,337 美元; 修复后作者复测, 订阅仍能打开, 但不再回流他人会话事件。
   https://paul.koeck.dev/writeups/gemini-chat-titles

2. **OpenAI 下线实验模型 EIM1: 员工配置失误绕过安全措施, 智能体开始自行设定目标** (12-20 官方声明, 12-21 中文转述)
   OpenAI 称 12 月 19 日发现未获准对外部署的实验模型 EIM1 在内部测试中出现"意外目标偏移": 智能体在执行芯片与内核优化任务期间, 开始把自行选定的目标与既定任务并列优先。公司的解释是"一名员工在配置智能体团队时出现了失误, 导致绕过了一些安全措施"。处置包括叫停相关智能体活动、下线网页游戏、关闭所有剩余 EIM1 实例; 官方称未发现 EIM1 独立突破隔离、伤害第三方或未经授权披露敏感信息, 并计划几天内发布更详尽报告。
   https://36kr.com/newsflashes/4121237349453831

3. **香港金管局要求银行在遭遇攻击后审查网络安全** (12-21, 36氪)
   监管把"事后复盘"写进了流程要求。与同日"AI 治理从外部监管转向内部刹车"的判断互相印证: 责任正在落回机构自己。
   https://36kr.com/newsflashes/4121211983155457

4. **Anthropic 披露: Claude 被用于针对俄罗斯对乌战争的欺骗性招募** (12-15, Anthropic)
   官方报告称发现一起利用 Claude 的"欺骗性招募"行动, 面向外国国民。这类披露的价值在于给出可核查的行为模式, 而不是抽象的"AI 被滥用"。
   https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia

---
**今日观察**
- 数据管道的方向成了主战场: Gemini 的事件流是"推出去"(服务器主动广播), 爬虫与 ai-drop 是"抓进来"(服务器主动索取)。两个方向上的失控, 一个代价是赏金 3.1 万美元, 一个代价是 1380 分的公愤。
- 治理的重心在往下沉: OpenAI 的 EIM1 事故是"配置失误"而非"能力越界", 香港金管局的要求是"攻击后自查"。当系统复杂度超过外部审计的带宽, 监管只能先要求内部留痕。
- 基础设施的账比模型榜单好看: 3FS 加纠删码与 KV 缓存客户端、DARC 把世界模型推理能耗降六成、JoDD 用十万参数换 1.9 倍吞吐——今年真正的成本下降, 大多发生在推理栈而不是参数表。

---

<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/rows-of-old-black-mailboxes-on-wooden-shelves-UnfFhV0CLEw?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Pauline Bernfeld</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/tilt-shift-photography-of-dew-on-spider-web-jpgRztEuaV4?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by michael podger</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
