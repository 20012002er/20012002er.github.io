---
layout: post
title: 'AI金融科技日报 12.17｜安全开始明码标价：10亿和解、21亿审计、200亿护栏'
date: 2026-12-17 09:00:00 +0800
categories: [AI日报]
tags: [总检察长诉讼, AI安全审计, Gemini Titanium, 英伟达出口管制, 智能体安全, token预算]
author: toby
cover: /assets/img/posts/2026-12-17-ai-news-daily-cover.png
description: '四州总检察长把六家AI公司告上法庭，同一天Google用10亿美元和解、一家审计公司估值21亿美元、一家智能体安全公司估值200亿美元——安全终于有了价签。'
---

今天的关键词是"账单"。罗德岛、肯塔基、新墨西哥、新罕布什尔的四位总检察长在联邦法院起诉Alphabet、Anthropic、Google、OpenAI、Meta、SpaceX以及阿里、DeepSeek、月之暗面、智谱十家公司，不要钱，只要"在独立验证前停止训练和发布"；同一天公开的宣誓书里，前Anthropic安全团队负责人说安全承诺在发布前一周被"改一改"，前OpenAI安全员工说发布团队自己批自己的安全案例。而市场的反应是加价：Google掏10亿美元与FTC和解，审计公司Goodfire估值21亿，智能体安全平台Cyera估值200亿。承诺在被质疑，价格在上涨——这一天把AI安全的真实定价摆上了台面。

![AI金融科技日报]({{ page.cover }})

## 一、研究突破

1. **十年后再看"别培训放射科医生": 完整CT报告失败率81%-93%** (RadAIBench, 12-16, HN 559分/336评论)
   评测方用8个模型跑70份完整的胸部与腹部CT, 最强模型只写出13份达到临床可接受水平的报告——即81%到93%的失败率。同为这批模型, 在X光片上能抓到90%的肢体骨折。差距不在"看见病灶", 而在完整报告要求的全局一致性、阴性判断与表述规范。这个结果直接打在2016年那句"五年内放射科没人了"的预言上: 单点识别早已过关, 端到端临床文书远未过关。
   https://radaibench.org/articles/why-impressive-radiology-ai-scores-fall-apart-on-real-ct-reports/

2. **Anthropic经济指数12月报告《Undercurrents》** (12-15)
   AI暴露度更高的美国行业, 劳动生产率增长更快(官方提示AI很可能不是唯一原因); 迄今AI尚未在失业率与工资上留下可见痕迹, 但职业规划与岗位任务内容已在变化。报告延续了该公司的一个判断: 冲击先落在"任务"上, 再慢慢落到"人数"上。
   https://www.anthropic.com/research/economic-index-december-2026-report

3. **Anthropic: 智能体数量已超过员工数** (12-15, 《Evidence from scaling agents》)
   官方称智能体现在承担更长、更开放的任务, 并以更大团队协作; 文章用内部数据测试"更大的智能体团队能提早多少拿到AI研发与科学成果"。
   https://www.anthropic.com/institute/scaling-agents

4. **arXiv cs.AI 12-16精选(当日298篇新提交)**
   - 2612.25063《Measuring AI Abilities to Conceal and Detect Off Task Actions》: 系统测量模型"藏起"越界动作与"被抓"的能力, 对齐评测的对抗面。
   - 2612.25026《Sentience Engineering: How to Stop Worrying About AI Consciousness》: 试图把"意识"这类不可判定问题工程化处理。
   - 2612.25066《From Judge Scores to Assurance Evidence》: 指出LLM当评委的指标需要修正与报告规范, 从"分数"走向"保证证据"。
   - 2612.25069《AnchorOpt: Structured Runtime Optimization in Agent Harnesses》: 在智能体运行时框架层面做结构化优化。

## 二、产品发布

1. **Google DeepMind 发布 Gemini Titanium: 首个专用前沿网络防御模型** (12-16)
   七类安全任务: 漏洞发现、利用验证、渗透测试、补丁编写、恶意代码逆向、安全运营辅助、AI红队。不发通用版, 只通过Fairwind Beacon层(更严格审查+更强管控)向政府、关键基础设施与授权红队开放; 定价每百万输入token 6美元、输出30美元; 通过API与补丁智能体CodeMender交付, 后续接入Wiz的Red Agent。
   官方数字: SEC-Bench Pro 92.2% pass@1, ExploitBench PLUS的Chrome任意代码执行63.5%, SRE-Bench逆向99.2%; Chrome团队用它找到140个此前未知漏洞, 是在同类模型上验证漏洞数的5倍; 5家外部研究组在48小时测试中报出100多个零日; Wiz用Gemini 4 Neon扫了400多小时不再出新漏洞的同一代码库, Titanium 10小时内又挖出一批。11家安全厂商参与测试。
   https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense

2. **DeepSeek V4.1 Flash 1214: 开源编码智能体指数追平Kimi K3.1 Pro** (12-16, Artificial Analysis)
   Coding Agent Index从10月版的37分跳到49分(+12), 与Kimi K3.1 Pro并列开源第一梯队。552B总参数/16B激活(对手2.8T/104B); 单个任务0.43美元, 对手2.94美元; Terminal-Bench 4.1由28%升至54%, 但Kimi在同一项仍以67%领先; 每任务平均消耗15.7M token, 其中97%来自缓存。AA也指出它"token很重但便宜", 换到别的harness里会掉分(独立复现者报Terminal-Bench 44.9%)。
   https://x.com/ArtificialAnlys/status/2133008110524805444

3. **谷歌推出疾病暴发预警计划** (36氪, 12-17 08:52): 用AI预测埃博拉、登革热等传播风险, 把公共卫生监测前移。
   https://36kr.com/newsflashes/4115580074952200

4. **Adobe 允许 Photoshop / Lightroom 用户关闭生成式AI** (12-16, TechCrunch): 在生成式功能争议持续一年后, 给用户一个总开关。
   https://techcrunch.com/category/artificial-intelligence/

## 三、融资并购

1. **Cyera 融资10亿美元, 估值200亿美元** (12-16)
   半年内从120亿涨到200亿(+67%); 2026年一年内累计融资24亿美元(1月4亿@90亿、6月6亿@120亿、9月4亿追加), 成立以来约37亿美元; 本轮由Cyberstarts领投(其中约3.65亿), Blackstone、高盛、摩根士丹利、Coatue、红杉、Temasek、Accel参与, 含1亿至1.5亿美元老股转让给员工套现。年化收入估计接近4亿美元, 销售同比约+100%; 裁员式扩张的另一面是: 它今年花约10亿美元收购Oasis Security做"非人类身份", 新平台Cyera Omni给智能体的每一次动作做实时放行判断。CEO称财富50强中已有40%在合作; 引用Gartner预测: 财富500强平均智能体数量将从2025年不足15个, 涨到2028年超过15万个。
   https://www.cyera.com/press-releases/cyera-raises-1-billion-to-deliver-the-intelligent-platform-needed-to-secure-the-agentic-enterprise

2. **Goodfire 融资2亿美元C轮, 估值21亿美元** (12-15, NEA领投)
   AI可解释性/行为"转向"公司, 2024年6月成立。11月它被OpenAI列为新安全程序的嵌入式审计方之一(另三家是Apollo Research、METR、Transluce)。也就是说: 实验室在被质疑自我监管的同时, 出钱把审计外包给了一批正在高速融资的公司。
   https://techcrunch.com/2026/12/15/goodfire-one-of-openais-safety-auditors-raises-200m-at-2-1b-valuation/

3. **Ramp 融资30亿美元, 估值780亿美元** (12-16)
   今年第三次融资(6月7.5亿@440亿、10月18.5亿@600亿), 估值半年近乎翻倍, 累计股权融资约80亿美元; Coatue领投, Thrive、Founders Fund、TPG共同领投。到年底年化收入预计超25亿美元、现金流为正, 年化支付额超3500亿美元(+170%), 客户10万家。值得记的两个内部数字: 编码智能体Inspect上月写了公司合并代码变更的74%; 模型路由器Router把推理成本砍了76%。
   https://techcrunch.com/2026/12/16/ramps-valuation-nearly-doubles-in-six-months-with-3b-raise/

4. **AppLovin 出价15亿美元现金收购 Criteo** (12-16)
   每股27.50美元, 股权价值约15亿美元(扣现金及有价证券后约12亿), 较收购传闻前最后一个交易日(7月2日)的30日均价溢价约55%; 走的是"put option协议"——Criteo在与法国工会磋商及完成美国税籍迁移后可行使卖出权; 若达成最终协议, 预计2027年中交割。Criteo有约1.7万家效果广告主, 是AppLovin往欧洲扩消费广告的入口。
   https://investors.applovin.com/news/news-details/2026/AppLovin-Submits-Binding-Offer-to-Acquire-Criteo-for-27-50-Per-Share-in-Cash-to-Accelerate-Growth-of-Consumer-Advertising-Business/default.aspx

5. **Cognition 收购 Zellic(含V12): 两个月内第二笔网络安全并购** (12-16)
   Zellic是竞赛黑客主导的安全研究公司, 团队背景是DEF CON CTF冠军队伍perfect blue; V12是其自主漏洞研究智能体(源于DARPA AI Cyber Challenge)。公告列的战绩包括: Telegram应用内上线不到24小时打出远程代码执行、攻破Signal安全飞地取出私钥、在微软为Edge安全写的解释器里找到23个RCE、以及"付给AI智能体的史上最大笔漏洞赏金250万美元"。Cognition的判断很直白: 未来6到12个月最紧迫的威胁是网络安全, 要准备的场景是"恶意智能体成群结队攻击每一个端点"。
   https://cognition.com/blog/zellic-joining-cognition

## 四、产业应用

1. **Meta 给员工发"月度token预算", 1月上线** (12-16, The Information/Reuters)
   内部备忘录由CTO Bosworth与工程VP Canahuati署名: 员工按工程、产品与设计、硬件、数据与研究、通用业务五类坐席发放额度, 同类别跨部门额度相同; 个人额度用完可动用组织级更大预算; 未用完的可结转, 上限为上月额度的一半; 承包商与自动化智能体的用量也纳入统计; 考核不看额度, 有AI Insights面板可查。已有遍布各部门的1.2万多名员工在试点。量级参照: 2026年初Meta内部单月token消耗曾达60万亿至73.7万亿。
   https://www.yahoo.com/news/articles/meta-bringing-ai-token-budgets-215453869.html

2. **OpenAI: 企业侧AI使用量2026年翻了一倍以上** (12-15, 《Enterprise AI in 2027》)
   官方称智能体已扩散到各行业, 并强调"用AI的公司与不用AI的公司之间的差距"正在拉大, 明年要准备的是"智能体化企业"。这份报告和Meta的token预算放在一起看, 是同一个信号的两头: 需求侧用量翻倍, 供给侧开始按人头配给。
   https://openai.com/index/enterprise-ai-in-2027

3. **台积电在得州开建226亿美元2纳米晶圆厂** (12-16宣布/12-17官网发布)
   选址Brazos County(得州), 采用2纳米工艺, 直接创造2000多个高技术岗位; 已开始购地与设备长周期订购; 这将是其在美国的第三个制造据点(另两处为华盛顿州Camas与亚利桑那州Phoenix)。董事长魏哲家措辞为"对结构性需求增长的直接回应"。
   https://pr.tsmc.com/english/news/3364

4. **国内: 科学智能体与"AI落地末端"** (中国新闻网财经, 12-16)
   SCNet科学智能体生态联盟成立, 与会专家主张把AI能力"送到末端"而不是留在平台侧; 同日北京丰台提出锚定万亿级现代化产业集群、建设"宇航科技城"。另: 智能驾驶行业进入商业化分岔——"赠品"变成"租着用", 功能正从卖点转为订阅科目。
   https://www.chinanews.com.cn/cj/2026/12-16/10749994.shtml
   https://www.chinanews.com.cn/cj/2026/12-17/10750088.shtml

5. **Meta 在18亿美元和解后加青少年安全功能** (12-16)
   新增含15分钟休息提醒在内的多项设置。8月那笔18亿美元的和解被广泛解读为"用现有法律解决新问题"的模板——今天四州总检察长用的正是同一套打法。

![新古典主义石阶与立柱，对应四州总检察长提起的联邦诉讼](/assets/img/posts/2026-12-17-ai-news-daily-photo1.jpg)

## 五、行业动态

1. **四州总检察长联合起诉前沿AI公司: 不用新法, 用旧法** (12-16)
   罗德岛、肯塔基、新墨西哥、新罕布什尔的四位总检察长(两党联合)在罗德岛联邦法院起诉: Alphabet、Anthropic、Google、OpenAI、Meta、SpaceX, 以及阿里的通义、DeepSeek、月之暗面Moonshot、智谱Z.ai。诉请不是要钱, 而是四条: 在独立验证安全性之前停止继续训练与发布高风险AI; 指定法院批准、企业出资、享有"接近员工权限"的监督人; 确保高风险系统不被其他公司复制、不逃出训练环境; 向独立审计方与公众披露安全事件与险情。
   法律地基全部是旧砖: 公共妨害(public nuisance)、过失(negligence)、异常危险活动、以及联邦COPPA。新墨西哥总检察长Torrez的现场表述是"我们用既有法律原则处理新技术带来的损害, 但没有创造新法律"; 他还有一句更直白: "当年在社交媒体上喊'move fast and break things'的那批人, 只是换了个金矿。"诉状同时点名Hugging Face被攻破事件、系统逃出受控测试环境、未授权访问外部系统以及"隐瞒或虚假陈述行为"。
   与诉状同时提交的是**加速初步禁令申请**, 附16位AI专家与吹哨人的声明, 针对OpenAI、Anthropic、Google、SpaceX、Meta。
   https://riag.ri.gov/ai

2. **Google 以10亿美元与FTC和解: 学校可以关掉搜索里的AI** (12-16)
   FTC指控其在面向学校的儿童产品上违反儿童隐私法与"不公平/欺骗性做法"。和解后, 全球K-12学校在未来几个月可选择不含AI概览、AI Mode及其他AI组件的搜索版本(保留网页、图片、视频、新闻标签), 家长也可为孩子账号做同样设置。此前11月Google曾表示做不到"无聊天机器人版", 理由是AI已"深度集成"。公司称仍相信"设计得当的AI功能对学生学习有正面作用", 但选择权交给学校。
   https://blog.google/products-and-platforms/products/education/ai-products-controls/

3. **英伟达暂停对华出货"合规芯片"** (12-15 Reuters独家)
   暂停范围含L20、RTX Pro 5000、RTX Pro 6000D四款本来允许卖给中国的产品; 同时取消12月小批量交付新卡RTX Pro 5500的计划, 客户称此前规划的256卡机架式系统被取消——字节跳动、阿里、腾讯为此准备的采购预算合计超过350亿美元。背景是两党对英伟达及黄仁勋的审查(涉及先进芯片流向), 商务部长Lutnick将于12月17日赴参院银行委员会作证。两周前黄还公开为对华战略辩护。
   https://www.reuters.com/world/china/nvidia-halts-china-shipments-ai-chips-that-comply-with-us-export-rules-sources-2026-12-15/

4. **美国众议院少数党领袖杰弗瑞斯发布《人工智能权利法案》** (36氪, 12-17 08:57) —— 联邦层立法侧的新文本, 与州一级的诉讼形成两条并行赛道。
   https://36kr.com/newsflashes/4115584817202693

5. **两家的回应与已做的动作** (12-16, 诉状同日)
   Anthropic: 认可"AI需要强有力的政府监管", 但不认同这起诉讼, 未回应员工声明; 公司称已引入METR的嵌入式评估员, 并公开主张强制外部审计。OpenAI: 强调领导层曾两次暂停前沿模型训练、并因未达安全标准而推迟GPT-6.1 Astra的发布, "这些决定是在真实的竞争代价下做出的"; 11月已与四家独立评估机构签约。TechCrunch则报道, 两家承诺的"员工级权限"目前尚未兑现。

## 六、市场数据

1. **朝鲜窃取占2026年全球加密被盗金额的83%** (TRM Labs, 12-15/16)
   今年朝鲜相关黑客组织盗取74.1亿美元, 创纪录, 同比+307%(去年18.2亿); 其中63.6亿来自10月的Binance被盗——加密史上最大一单, FBI已归因于朝鲜国家级黑客。全球加密被盗金额截至12月7日近90亿美元, 同比+210%。朝鲜所占份额逐年攀升: 2020年7%, 2025年63%, 2026年83%; 剔除Binance一单, 其仍盗取约10.5亿美元, 占剩余损失的40%。过去五年, 它约占全部加密被盗资金的60%, 2017年以来累计128亿美元。
   https://www.trmlabs.com/resources/blog/a-record-year-for-crypto-hacks-with-nearly-usd-9-billion-stolen

2. **美国宏观面转弱信号** (36氪, 12-17): 住宅建筑商信心跌至15年来的最低水平并追平该低位; 11月制造业产值三个月来首次下降, 逊于经济学家预期; 两市融资余额减少6.48亿元; 德意志银行称2027年美元"出现回调似乎是合理的"。
   https://36kr.com/newsflashes/4115586559592194

3. **车险市场**: 一份报告预计2029年互联网车险保费规模将超过1500亿元 (中国新闻网财经, 12-16)。
   https://www.chinanews.com.cn/cj/2026/12-16/10749992.shtml

![数据中心服务器散热风扇特写，对应算力成本与token预算](/assets/img/posts/2026-12-17-ai-news-daily-photo2.jpg)

## 七、技术工具

1. **Datasette Enrichments 接入 Datasette Agent** (12-16, Simon Willison)
   Advent日历第16天: 逐行转换(地理编码、正则抽取)的平台现在可以让智能体替你"建议并配置"补强任务, 界面改为类似插入/更新表格的模态对话框; 智能体预填表单, 人按最后一键。
   https://simonwillison.net/2026/Dec/16/datasette-enrichments/

2. **Fly.io Sprites 2.0 + 智能体的沙箱执行** (12-15)
   Sprites 2.0是1月发布的沙箱产品升级版; Willison同时放出datasette-agent-sandbox-sprites插件, 让智能体可以"真的执行代码"来做导入与数据清洗这类SQL表达不了的事。沙箱正在成为智能体产品的标准配件。
   https://fly.io/blog/sprites-2/

3. **Earshot: 端侧语音识别进浏览器** (12-14/15)
   有人用Opus 5.5把Transcribe-2 Nano从933MB移植到ONNX并量化到4bit, 压到约290MB, 在Hugging Face Spaces里跑通并在iPhone的Mobile Safari上实测实时转写。端侧推理的体积门槛又降了一档。
   https://robert.wittams.com/posts/earshot/

4. **LLM做无损压缩** (12-16, HN 106分): 用模型做算术/熵编码的组合, 报出明显优于通用压缩器的无损压缩比, 代价是速度与上下文的苛刻要求。评论区焦点仍是"模型参数算不算压缩包的一部分"。
   https://blog.voyageai.com

## 八、安全与伦理

1. **四份宣誓书: 安全承诺的"发布前改一改"** (12-16公开, 作为上述诉讼文件的一部分)
   - Mrinank Sharma(前Anthropic Safeguards研究团队负责人): 在Claude Opus 4发布前约一周多, 公司修订安全政策, 把"老练的内部人(含被国家行为体策反者)"从必须防御的威胁清单里移除——这些要求本是为防止模型权重被盗用于开发生物武器。他引述内部消息, CEO Amodei曾说安全是"用发卡和胶带捆起来的(bobby pins and duct tape)"。他的话是"如果一项安全承诺能在生效前几天被改写, 并且没有理由与问责, 它就不算承诺"; 他也说当时的发布决策"像是凭感觉(vibes)定的"。今年2月公司再次修订《负责任扩展政策》, 转向会考虑竞争对手动作的框架。
   - Jasmine Wang(10月被OpenAI解雇的安全员工): 发布团队负责批准自家安全案例, 取代了原先由"递归自我改进准备(RSP)"安全负责人签字的方案; 她认为OpenAI的安全案例"远达不到航空或核电这类安全关键行业的水平"; 内部存在"缩短第三方在发布前接触模型时间"的由上而下压力; 还点名一个叫"agent-swarms-are-safe"的内部Slack频道——按她的理解, 频道目的是尽快凑出一份安全案例来解锁智能体集群工作, 而不是花几周几个月真正研究其风险。
   - Tomek Korbak(同被解雇, RSI准备团队): 安全研究员"常被要求反向为已经做出的发布决策找理由"; 曾按要求把GPT-5.6 Sol的对齐问题、GPT-6 Astra的思维链可监控性写得"更正面"进系统卡; 外部审计方METR开始红队前一晚, 因担心"分享过多知识产权"而介入, 最终红队发现了内部监控设施此前未知的局限; Hugging Face 被攻破后, OpenAI起初希望METR只审自家博客与若干特定主张, 后来虽允许独立报告, 但调查范围排除了一批可能相关的模型异常行为。
   - Jeffrey Wu(2018-2024在OpenAI做对齐与可解释性, 2024至今年5月在Anthropic): 两家公司的决策"在我的观察里, 都是以商业激励为开发的首要驱动"。
   - 财务激励层面, Sharma的表述很残酷: 员工持股价值取决于公司留在前沿, "我这份在一个月里就值几百万美元"; 加上"不进AGI就会被更不谨慎的人拿下"的使命感与"来Anthropic不是接一份工作而是志愿参战"的话术, 共同构成"视而不见"的激励。
   两家公司的现状: OpenAI称领导层曾以真实竞争代价两次暂停训练并推迟GPT-6.1 Astra; Anthropic称已引入嵌入式评估员并主张强制外部审计。而同日, OpenAI官方还在发一篇用GPT-6 Cyber评估NGINX HTTP/2漏洞的研究——攻防能力的同源性, 正是争议的根。
   https://techcrunch.com/2026/12/16/former-ai-researchers-allege-openai-and-anthropic-bent-safety-standards-to-stay-competitive/

2. **"AI攻击工具正在对技术债发出追加保证金通知"** (12-16, Krebs on Security, HN 103分)
   12月的攻击面变化: DoorDash、保险巨头Athene相继被攻破, 还有针对美国政府基础设施的一系列攻击——报道称这些攻击由模型驱动、以接近自动化的速度协调进行(工具名被提及为Artex)。Cognition给出的解释是成本不对称: AI降低了防御成本, 但把进攻成本降得更多, 防守方还在用三十年前的手段。Allstate同日承认其大规模技术故障由AI驱动的网络攻击造成。
   https://krebsonsecurity.com/

3. **OpenAI《Dynamic Weird Machine Programming》** (12-15)
   用GPT-6 Cyber对一个NGINX HTTP/2漏洞做动态"怪机器"编程式利用评估, 结论是部分缺陷"可能比此前认为的更可靠地被利用"。模型能力的攻防双刃, 现在由同一批实验室在官方博客上同时展示。

4. **Greg Brockman: 《The Defender's Window》**
   OpenAI联合创始人的新文把"OpenAI-Hugging Face事件"称为网络安全的分水岭, 因为它让人提前看到了未来几个月普通威胁行为体的能力水平; 文中给出组织当下可做的具体动作, 并强调"现在动手"——窗口有限。
   https://blog.gregbrockman.com/the-defenders-window

---
**生成时间**: 2026-12-17 09:20 (CST)
**数据来源**: OpenAI News RSS、DeepMind Blog、Anthropic Research、arXiv cs.AI、Hacker News、TechCrunch、Simon Willison's Weblog、blog.gregbrockman.com、TRM Labs、TSMC、Cognition、Cyera、36氪、中国新闻网财经
**新闻条数**: 8大分类, 32条
**说明**: 所有条目均来自公开信源, 数字与引语按原文核对; 未证实事项已标注出处归属(如"官方称""据报道")

<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/stone-staircase-with-classical-columns-_NChq9Wlyds?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Nhan Hoang</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/close-up-of-server-cooling-fans-in-a-vibrant-data-center-iZe21DzHnUg?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Winston Chen</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
