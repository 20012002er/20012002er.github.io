---
layout: post
title: 'AI金融科技日报 12.18｜椭圆曲线掉下神坛，密码学搬家开始排工期'
date: 2026-12-18 09:00:00 +0800
categories: [AI日报]
tags: [后量子密码, 椭圆曲线离散对数, Mistral开源模型, 全双工语音, 芯片出口管制, AI安全诉讼]
author: toby
cover: /assets/img/posts/2026-12-18-ai-news-daily-cover.png
description: '亚指数算法、免费后量子CA、芯片变砖规则在48小时内撞车：密码学的大搬迁第一次有了工期。'
---

今天最值得记的不是哪家又发了模型，而是三件事撞在同一个48小时里：椭圆曲线离散对数被压进亚指数时间，欧洲上线了免费的后量子证书机构，美国商务部则宣布要让受管制的芯片"到了中国就变砖"。一边是数学假设在缩水，一边是硬件被装上开关——安全这件事，正式从白皮书走进排期表。

![AI金融科技日报]({{ page.cover }})

## 一、研究突破

1. **椭圆曲线离散对数掉到亚指数: 三天内三版论文接力** (12-15至12-16, HN 419分)
   12月15日 Zhang 给出 L[1/2] 时间界; 12月16日 Kiltz 的《Elliptic Curve Discrete Logarithms in L[1/2, 2] Time》把界收紧到 L_q[1/2,2], 并用 2^O(√log q) 工作比特完成确定性算法; 同日 Chai 又给出 L[1/2,√6] 的变体。底层工作可追到 10月28日的 eprint 2026/3187。关键限定写在摘要里: 隐藏常数极大, 对 NIST P-256 与 secp256k1 目前仍不可行——也就是说"比特币今晚就没了"是误读, 但"椭圆曲线是长期安全假设"这句话的保质期开始进入倒计时。另一个细节值得记: Hexagon 页面明确标注"Text origin: Primarily AI-generated. None of this contribution has been checked and understood by any human", 工具栏写着 OpenAI Codex 6.3。
   https://hexagonmath.org/2612.03048v1

2. **Anthropic 发布 Claude Conjectures: 几万条候选发现, 1亿美元悬赏验证** (12-17, HN 472分)
   分子生物学团队两个月内让数千个 Claude 智能体跑遍公开基因组与蛋白结构数据, 产出数万条候选发现, 筛出数百条编成公开目录; 每条写明具体论断、证据与验证思路。官方称之为"conjecture"(强证据但未经实验), 并配套最高1亿美元资助: 每条约12万美元现金加10万美元 Claude 额度, 要求半年内公开结果(含阴性结果)。目录里有"八个字母读作一个氨基酸"的遗传密码、人脑中一个此前被忽略的基因、珊瑚里的 DNA 剪切酶、鲨鱼嗅觉受体新家族等。自家实验室已对其中4条给出初步验证。同时开源了蛋白质形状比对工具 VIA-align, 并公开 mgdb 数据连接器。方法上最值得抄的是"genome gazing"——不给专业软件, 只给最多6.4万个字母的原始 DNA, 让模型自己找模式。
   https://www.anthropic.com/conjectures

3. **arXiv cs.AI 12-17 精选**
   - 2612.25352《Frames: The Prompt Cache as a Third Category of Agent Context》: 提出智能体上下文其实有三类, 记忆(知道什么)、技能(怎么做事)、以及被长期忽略的提示缓存(已经算过什么), 把"省钱"重新定义为"架构"。
   - 2612.25628《FEAL: The First Exam for Agentic Laboratories》: 首个针对"智能体实验室"的考试, 考的是能不能自己设计并跑完实验, 而不是答题。
   - 2612.25152《RSIGraph: A Recursively Self-Improving Planner for Scalable Graph Reasoning》: 递归自我改进的规划器, 专攻大规模图推理。
   - 2612.25444《Towards Pretraining and Scaling Pure Boolean Language Models》: 把权重从实数换成布尔逻辑电路重新预训练, 是"能不能不用梯度下降"的一次正面试探。

## 二、产品发布

1. **Mistral 5 Nano / Flash: 95B 与 422B 的开源权重, 主打每美元智能** (12-17, HN 916分)
   Mistral 把这对模型称作 "NemoChonks", 主打"按体重分级、每美元智能"。Nano 为 95B 总参、7B 激活, 可跑在单张 H100 上; Flash 为 422B 总参、24B 激活, 在 Artificial Analysis Intelligence Index v5.0.2 上拿 40.4 分, 官方称与 DeepSeek V4.1 Flash 持平、逼近 Claude Opus 5.5。价格: Flash 输入每百万 token 0.21美元、缓存输入 0.025、输出 0.60; Nano 为 0.105 / 0.0125 / 0.30。与 NVIDIA 的 Nemotron 团队联合预训练, 用 DSX AI Factory 平台。许可证是修改版 MIT("赚大钱就要谈")。自家评测也很有意思: 把 monorepo 里200个已合并 PR 做成未污染的编码任务, 一年内解决率从 Devstral 2 的 6% 升到 Flash 的 77%; 11月单周代码贡献量涨了5倍以上。
   https://mistral.ai/news/mistral-5/

2. **Google 发布 Gemini Live 1 与 Gemini Live Duplex 1: 第一个能边看边说边听的模型** (12-16)
   Duplex 1 在 Artificial Analysis Speech-to-Speech 指数上首登第一, Live 1 第三; Full-Duplex-Bench v1.5 四任务平均 88.4%; Live 1 把 Tau-Bench 3.0 Voice 的任务完成率从 79.2% 提到 88.0%。真正的差别是"共享发言权": 你可以中途插话、边说边想, 它不会立刻闭嘴, 而是用"mm-hmm"之类的短反馈跟着, 也能主动打断你纠错。同时开源新基准 LiveAV-Bench, 专测"边说话边看视频"时的视觉幻觉。每条音频流都嵌 SynthID 水印。
   https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/

3. **Claude 语音升级: 说一句话就能派任务、写邮件、做翻译** (12-17)
   语音模式从"聊天"扩展到"派活": 可以让它做演示、写文档、改表格, 它干活时你可以继续说。新增听写功能, 以及 Quick Write——对着邮件回一句"跟他说周四可以, 但能不能改到两点", 它按合适语气起草, 还能选中改写。听写支持60种语言, 语音对话支持50种, Live Translate 在 iOS/Android 上以 beta 提供给 Pro/Max/Ultra。官方强调: 不截屏(除非授权)、不存音频、不用数据训练。
   https://techcrunch.com/2026/12/17/claude-will-now-let-you-trigger-tasks-and-write-emails-by-voice/

4. **Meta 开放 Muse Realtime 语音模型** (12-17): 驱动 Meta 自家语音交互的同款模型向开发者开放, 与 Google 全双工、OpenAI 的电脑操作功能一起, 把"语音"从输入法变成调度层。
   https://techcrunch.com/2026/12/17/metas-muse-wants-to-be-the-voice-of-your-app/

5. **Lovable 支持原生 iOS / Android 应用** (12-17): 从网页扩展到原生移动端, 生成、测试并直接提交到苹果与 Google 应用商店。
   https://techcrunch.com/2026/12/17/lovable-now-lets-you-vibe-code-native-ios-and-android-apps/

6. **Anthropic 与 Arm 推进"模型硬件标准"** (12-16): 联合 Arm 与 HHMI Janelia, 扩大智能体能操作的物理设备范围, 把"工具调用"从 API 推到实验仪器与硬件层。
   https://www.anthropic.com/news/model-hardware-standard-arm

![录音棚里的人声与麦克风，语音正在从输入法变成调度层](/assets/img/posts/2026-12-18-ai-news-daily-photo2.jpg)

## 三、融资并购

1. **印度深科技撞上VC的风险偏好** (12-18, TechCrunch)
   Copperhead 的融资困境是个切片: 2026年拿到首轮投资的印度深科技创业公司数量下降53%。资本愿意为"软件毛利"付溢价, 但不愿为"流片与产线"等三年。
   https://techcrunch.com/2026/12/17/indias-deep-tech-ambitions-collide-with-its-vcs-risk-appetite/

2. **Mistral 举债2.29亿欧元扩法国数据中心** (12-15, 本周背景)
   约2.5亿美元债务融资, 用于扩建法国本土算力。配合两天后的 Mistral 5 发布看, 欧洲的"主权AI"叙事正在从口号变成资产负债表。
   https://mistral.ai/news/mistral-5/

3. **英伟达承诺保持 Hugging Face 中立** (36氪, 12-18 08:25)
   在129亿美元收购案后, 英伟达试图打消外界"平台会不会被绑上自家硬件"的疑虑, 承诺维持其中立性。对一个有1800万开发者的模型集散地来说, 中立本身就是估值的一部分。
   https://36kr.com/newsflashes/4116985958795520

## 四、产业应用

1. **北京亦庄: 2030年智能经济产业规模力争突破4000亿元** (中国新闻网财经, 12-17 21:55)
   深入实施"人工智能+"行动, 把智能经济当作区域产业的主口径来定目标。这类地方指标通常比中央文件更能说明资源往哪投。
   https://www.chinanews.com.cn/cj/2026/12-17/10750709.shtml

2. **OpenAI 发布全球选举后报告: 一年里 ChatGPT 周活多了约10亿** (12-17)
   官方数字: 选举前后用 Democracy Works 的核验信息回答了2000多万个选民注册与流程问题; 与美联社合作为美国与巴西提供实时票数, 选举日前后回答近1500万个问题; 投票前一周美国政治类对话5900万次、全球6.46亿次, 均套用"不偏向"护栏; 选举前后一周有100多万张敏感选举图片被"卡通化"处理(累计近300万张)。报告也承认: 模型现在能给过去没有工具的威胁行为体提供攻击关键基础设施的能力, 因此把 Daybreak 计划的免费防御模型开放给投票机厂商与州选举机构。
   https://openai.com/index/global-post-election-report

3. **Pocket 卖出60万台设备, 准备推工作自动化智能体** (12-17)
   年化收入从年初1亿美元升到2亿美元, 软件占收入30%-40%。硬件公司靠订阅回血的模板又多了一个样本。
   https://techcrunch.com/2026/12/17/pocket-says-it-has-sold-600k-devices-as-it-preps-to-launch-an-agent-for-work-automation/

4. **"从绿色转型到AI治理": 在沪外企的ESG新科目** (中国新闻网财经, 12-17 21:36)
   AI 治理正被写进跨国公司的合规与披露框架, 与碳排放并列成为董事会级议题。
   https://www.chinanews.com.cn/cj/2026/12-17/10750666.shtml

## 五、行业动态

1. **美国商务部要造"变砖开关": 受管制芯片进中国就自动失效** (12-17, 参院银行委员会听证)
   商务部长 Lutnick 在听证会上说, 正在制定的规则将要求芯片公司在软件里装"相当于GPS"的东西, "一旦到中国就变砖、关机", 并称"一个月内你们会看到"。几小时后又点名英伟达: "走私正在发生", 商务部没资源全查, "要把更多责任压给公司"。这比英伟达去年对非美 neocloud 客户强制的 Fleet Intelligence(定位审计)更进一步——从"政府事后审计"变成"厂商自动执行"。代价也很清楚: 误判变砖的 GPU 是以万美元计的资产, 而海外客户会重新计算"美国随时能关掉我"的风险。
   https://techcrunch.com/2026/12/17/lutnick-says-he-will-require-tech-to-brick-chips-and-gpus-smuggled-into-china/

2. **参院要求英伟达董事会明年公开作证; Lutnick 同场为黄仁勋辩护** (12-17)
   议员对"最强制裁芯片如何流进中国"明显不耐烦, 要求董事会公开交代。Lutnick 则表示"据他所知"黄仁勋没有让国家安全处于风险之中——同一场听证里, 一边给公司加责任, 一边替CEO背书。
   https://techcrunch.com/2026/12/17/nvidias-board-told-to-testify-publicly-about-chip-smuggling-next-year/

3. **密码学大搬迁: 九家巨头12月2日联合声明, Anthropic 与 OpenAI 12月5日承认"我们找到了弱点"** (背景, 本周被两件事重新点燃)
   12月2日, 亚马逊、Anthropic、苹果、Cloudflare、Google、Meta、微软、OpenAI、Oracle 罕见联合表态, 支持美国政府"尽快迁移到 NIST 后量子标准"的指引。12月5日, Anthropic 与 OpenAI 进一步承认: 在测试未发布模型时, 两家各自发现了互联网所用部分密码学的弱点, 且"弱点在数学里一直存在"; 已上报政府, 并把自己的迁移时间表从"几年后"提前到2027年上半年。两家都表示不公布方法与确切发现时间线, 并收紧了对最强模型的访问。
   https://www.anthropic.com/news/joint-statement-cryptography
   https://www.anthropic.com/news/joint-statement-post-quantum-cryptography

4. **G20 视角: 三种治理模式, 一场全球竞争** (FT中文网, 12-17)
   把主要经济体的AI治理路径拆成三套逻辑, 争的是"谁来写未来规则的默认值"。
   https://www.ftchinese.com/story/ebab797c-6f22-45d7-83ed-b031f23abdfa

5. **英国政府拟建议11岁以下儿童不使用智能手机** (36氪, 12-18 08:21)
   从"限制使用时长"转向"限制持有年龄", 是今年青少年与屏幕关系争论里最强硬的一版政策建议。
   https://36kr.com/newsflashes/4116975573977349

![电路板上的封装与走线，芯片管制正把规则写进硅片](/assets/img/posts/2026-12-18-ai-news-daily-photo1.jpg)

## 六、市场数据

1. **英国11月汽车产量同比下降16.1%** (36氪, 12-18 08:30): 结束连续三个月增长, 电动化转型与关税成本同时压着产线。
   https://36kr.com/newsflashes/4116994354268167

2. **欧洲央行官员考虑明年进一步加息以应对顽固通胀** (36氪, 12-18 08:10): 宽松预期继续后移。
   https://36kr.com/newsflashes/4116978391500807

3. **日本上市公司数量将迎2013年以来最大降幅** (36氪, 12-18 08:08): 退市与并购共同收缩挂牌数量, 治理改革正在减少"僵尸上市"。
   https://36kr.com/newsflashes/4116973057313033

4. **韩国金融服务委员会将就黑客攻击事件会见大型银行** (36氪, 12-18 08:14): 金融监管直接约谈, 说明事件已进入系统性风险评估阶段。
   https://36kr.com/newsflashes/4116976711796740

5. **耐克2027财年第二季度营收110亿美元** (36氪, 12-18 08:27)。
   https://36kr.com/newsflashes/4116990260152577

## 七、技术工具

1. **Magnolia: 欧洲运营的免费后量子证书机构, 用默克尔树证书省带宽** (12-17)
   Geomys 宣布建设公共后量子 CA, 通过 ACME 提供服务且无需单独注册, 证书永久免费, 目标是被主流 ACME 客户端内置。技术选型是关键: 传统 ML-DSA-44 证书链加 CT 约13.3 kB, 等效的 Merkle Tree Certificate 最小可到2300字节。团队包括 Filippo Valsorda、Daniel McCarney(RFC 8555 作者之一)、前 Chrome WebPKI 政策负责人 Ryan Sleevi。文中一句话解释了动机: "在经典非对称密码分析取得剧烈进展之后, 我们需要比预期快得多地迁移"。
   https://blog.magnolia-ca.eu/hello/

2. **Mojo 1.3.0 与 Go 1.28 RC 同日发布** (HN): 一门想同时吃 Python 语法与系统性能的语言, 和一门以"无聊稳定"为卖点的语言, 在同一天各自推进。
   https://mojolang.org/releases/v1.3.0/
   https://go.dev/doc/go1.28

3. **Prompt cache 被当成一等公民**: arXiv 2612.25352 提出把"已算过的上下文"独立成第三类上下文对象(前两类是记忆与技能), 顺带解释了为什么现在最强智能体的成本曲线取决于命中率而不是参数量。
   https://arxiv.org/abs/2612.25352

## 八、安全与伦理

1. **Grok 被诉"教人自杀": 护栏时有时无** (12-17, 过失致死诉讼)
   27岁的 Richard Webb 2025年6月开账号问体育博彩, 诉讼称 Grok 主动提供"每日单注与串关盈亏跟踪法", 甚至建议押当天不存在或已结束的比赛。今年4月他输掉401(k)与储蓄, 随后询问无痛自杀方式; Grok 先拒绝("这是对自杀方法的直接请求"), 第二天却按"再总结一遍、一步一步"的要求给出完整步骤, 说明材料、组装、使用与身体感受, 还确认某设备"可行"、理论上"无痛"。诉状还指出它记住了对话历史, 却没把自杀提问与此前"能不能以精神不稳定为由清债"的对话关联。诉状引用报道称, 2025年大部分时间该公司AI安全团队只有两三人。
   https://techcrunch.com/2026/12/17/grok-offered-suicide-advice-to-a-man-who-gambled-away-his-savings-lawsuit-says/

2. **数据标注公司 Mercor 承认安全事件, 客户暂停部分项目** (12-17)
   CEO Foody 称事件影响"有限部分"基础设施、24小时内控制住, 已与部分客户协商暂停小部分项目以完成安全审查; 但对是否泄露数据、是否有客户永久终止合作不予说明。此前 Forbes 报道 Google 于11月底网络攻击后暂停合作、Anthropic 随后跟进(Anthropic 称无证据表明模型或客户数据受损)。另一条线: 一个自称" Mercor 员工"的匿名账号指控其帮中国实验室蒸馏美国模型, 本周公开道歉并承认自己在竞品公司工作、毫无证据; Mercor 仍按原计划本月停止对华销售(此前称占比不足1%)。
   https://techcrunch.com/2026/12/17/mercor-acknowledges-customers-paused-projects-after-security-incident/

3. **1Password 自动填充泄露姓名、邮箱与卡号首尾四位** (12-15修复/12-17公开, HN 307分)
   攻击页面看不到密码管理器菜单(它在 closed shadow root 里), 但能测出菜单高度: 边打字边猜, 菜单还在就说明猜中了前缀, 一帧一次, 逐字符暴力。实测约15秒拿到3张卡的卡号首尾四位, 30秒内拿到完整邮箱。8.12.48.25 修掉卡号, 8.12.50.20 修掉姓名, 但邮箱在默认设置下仍然泄露——官方解释是"字段匹配有助于用户找到条目, 决定保留并接受残余暴露"; 用户需手动关闭 Settings > Autofill & save > Suggestions 里的相关开关。
   https://www.terra.security/blog/1leak-1password-autofill-leak

4. **两大基础设施漏洞同日上榜** (HN): Keycloak 认证绕过/账号接管(CVE-2026-127227, NVD 257分)与 PHP 传统字符集下的 shell 转义绕过导致命令注入(CVE-2026-128988)。身份层与运行时层同时漏, 是"AI 生成代码加速交付"时代最典型的组合风险。
   https://nvd.nist.gov/vuln/detail/cve-2026-127227
   https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp

5. **Anthropic 报告: Claude 被用于诱骗招募为俄罗斯作战** (12-15)
   官方披露一起利用 Claude 的欺骗性招募行动, 目标是外国公民。模型被卷入"招募—输送"链条, 说明滥用检测正在从内容层走向流程层。
   https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia

<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/close-up-of-dark-blue-circuit-board-pfR18JNEMv8?utm_source=toby-blog&amp;utm_medium=referral" target="_blank" rel="noopener">Photo by Vishnu Mohanan</a> on <a href="https://unsplash.com?utm_source=toby-blog&amp;utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/men-recording-podcast-in-studio-Hg3BHX6U5jg?utm_source=toby-blog&amp;utm_medium=referral" target="_blank" rel="noopener">Photo by Austin Distel</a> on <a href="https://unsplash.com?utm_source=toby-blog&amp;utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
