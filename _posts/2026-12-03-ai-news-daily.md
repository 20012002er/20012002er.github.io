---
layout: post
title: 'AI金融科技日报 12.03｜OpenAI dots 全球铺开，黄仁勋听证挨批'
date: 2026-12-03 09:00:00 +0800
categories: [AI日报]
tags: [OpenAI, Gemini, 英伟达, 智能体, AI监管, Databricks]
author: toby
cover: /assets/img/posts/2026-12-03-ai-news-daily-cover.png
description: 'OpenAI 把会替你登录网站、刷卡的 dots 代理开放给全球 Plus 用户，而同一天黄仁勋在国会听证上被批对国家安全"故意视而不见"。'
---

今天的 AI 圈可以说是「一半海水一半火焰」：产品端，OpenAI 的 dots 代理向全球 Plus 用户铺开，谷歌的 Gemini 4 Live 把语音延迟压到 0.39 秒；政策端，黄仁勋在国会听证上被议员点名批评，桑德斯干脆宣布 AI 是「国家紧急状态」。研究端也不消停，DeepMind 用智能体自动发现更快的量子算法，arXiv 上连「苦涩课」都卷到了 agent harness 头上。以下是今日完整日报。

![AI金融科技日报]({{ page.cover }})

## 研究突破

1. **OpenAI 经济研究：企业对前沿推理模型的需求正在激增** （OpenAI · 12-02）
   OpenAI 经济研究团队发布报告，2026年4月至11月间，活跃企业用户对大型推理模型的周请求量增长3.5倍，而整体请求量仅增长1.4倍；工程、IT、研究等技术部门使用前沿模型最频繁，且部门能力提升越快、前沿模型使用份额增长越快。
   https://openai.com/index/the-demand-for-frontier-intelligence

2. **Google DeepMind：用智能体+形式化验证自动发现更快的量子算法** （DeepMind / HN · 12-02）
   DeepMind 让 AI 智能体结合形式化验证搜索更快的量子算法，AI for Science 方向新进展，HN 上榜 98 分。
   https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/

3. **arXiv cs.AI 热点：Freehand——「苦涩课」来到 Agent Harness** （arXiv · 12-02）
   只给模型一个 shell、自有记忆和计量器的极简通用 agent harness，在5个领域、3个前沿模型家族上平均超出 Codex/Claude Code/Gemini CLI 各自官方 harness 5.1 分，成本降49%。结论：模型越强，最好的 harness 是决策最少的那个。
   https://arxiv.org/abs/2612.02442

4. **arXiv cs.AI 热点：Lumine 2——首个打通完整3A游戏的开源通用智能体** （arXiv · 12-02）
   南洋理工等团队开源的通用智能体，自称首个通关完整 AAA 游戏的 AI agent，并在《崩坏：星穹铁道》等未见过的游戏上验证；权重、数据、训练配方全开源，指出多模态记忆与上下文学习是下一个前沿。
   https://arxiv.org/abs/2612.02332

5. **Anthropic 研究：约2000名Claude用户的幸福感与AI使用** （Anthropic · 12-02）
   Anthropic Societal Impacts 团队研究约2000名 Claude 用户发现：用户如何使用 AI（使用方式）比使用量与幸福感的关联更紧密。
   https://www.anthropic.com/research/wellbeing-ai-use

## 产品发布

1. **谷歌发布 Gemini 4 Live 与 Gemini 4 Live Translate** （Google · 12-02）
   Gemini 4 Live 首音频延迟降至0.39秒（较上代提速3倍以上），支持自定义音色复制与可调思考等级；Live Translate 实时翻译启动时间缩短近一半，覆盖70+语言。已上线 Google AI Studio 与 Gemini Live API，将登陆 Google Translate、Meet 等产品，HN 2小时破百。
   https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/

2. **OpenAI 向全球 ChatGPT Plus 用户开放 proactive 代理 dots** （OpenAI / TechCrunch · 12-02）
   dots 已向全球 Plus 用户开放并扩展到 EEA/英国/瑞士，可经批准使用 1Password 登录网站、用 ChatGPT Wallet（联合运通、Chase、万事达、Visa）代为结账，未来将有独立邮箱地址。
   https://openai.com/index/bringing-dots-to-more-people-in-chatgpt

3. **OpenAI 与 Salesforce 扩大合作：销售工作流进入 ChatGPT 与 dots** （OpenAI · 12-02）
   增强版 Salesforce 插件（beta）新增 Marketing Cloud 与 Revenue Cloud 工作流；Salesforce 将向全部开发者和知识工作者开放 ChatGPT Enterprise 与 Codex，GPT-Live 驱动的 Slack Voice 一并公布。
   https://openai.com/index/expanding-our-salesforce-partnership

4. **AWS 首次让 Anthropic Claude 支持本地化部署** （TechCrunch · 12-02）
   AWS 首次允许企业在自有环境中部署 Claude 模型，面向数据敏感客户，企业级 AI 交付方式的重要变化。
   https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/

![语音AI走进日常设备：谷歌 Gemini 4 Live 把实时语音延迟压到0.39秒](/assets/img/posts/2026-12-03-ai-news-daily-photo2.jpg)

## 融资并购

1. **Databricks 据悉洽谈新一轮融资，估值将达2320亿美元** （36氪 · 12-03）
   大数据与AI平台 Databricks 正洽谈新一轮融资，估值将达2320亿美元，再创AI基础设施公司估值新高。
   https://36kr.com/newsflashes/4095754555326978

2. **安巴尼旗下 Jio 与埃森哲成立4.8亿美元合资公司，瞄准美国企业AI市场** （TechCrunch · 12-02）
   Jio Platforms 与 Accenture 成立4.8亿美元合资企业，进军美国企业级AI服务市场。
   https://techcrunch.com/2026/12/02/ambanis-jio-takes-aim-at-the-u-s-enterprise-ai-market-in-480m-venture-with-accenture/

## 产业应用

1. **客户案例：Leave a Nest 的 CIO 用 dot 抓出过期幻灯片** （OpenAI · 12-02）
   日本科技公司 Leave a Nest 的 CIO 在演讲前一天，其 dot 主动发现 Google Slides 第37页内容已过时并给出替换建议；该集团已有44个活跃 dots，dot 还在 Slack 中自动统计员工 ChatGPT 用量。
   https://openai.com/business/customer-stories/leave-a-nest

2. **中国首个「合规+金融」具身智能数据出海服务载体落地天津** （中国新闻网 · 12-02）
   具身智能训练数据的合规出海服务载体落地天津，为机器人数据跨境流通提供合规通道。
   https://www.chinanews.com.cn/cj/2026/12-02/10741664.shtml

3. **数字人民币薪资发放场景持续扩容——从「尝鲜」走向「常用」** （中国新闻网 · 12-03）
   数字人民币工资代发场景加速铺开，应用从试点尝鲜走向日常常用。
   https://www.chinanews.com.cn/cj/2026/12-03/10741750.shtml

4. **银发经济风口之下，AI如何为康养产业破局** （中国新闻网 · 12-02）
   AI 技术切入养老康养产业，探索照护、监测等场景的落地路径。
   https://www.chinanews.com.cn/cj/2026/12-02/10741727.shtml

5. **中信证券：DeepSeek+昇腾引领，「国模配国芯」加速** （36氪 · 12-03）
   中信证券研报认为国产大模型与国产AI芯片协同适配正在加速，国产算力生态进入正循环。
   https://36kr.com/newsflashes/4095769835848451

## 行业动态

1. **英伟达与 SpaceX 合作将数据中心送入太空** （The Next Platform / HN · 12-02）
   英伟达联手 SpaceX 发射太空数据中心，AI 算力向轨道扩展，HN 293分、861条评论，争议与关注度都很高。
   https://news.ycombinator.com/item?id=50730556

2. **黄仁勋国会听证：议员批其对国家安全「故意视而不见」** （TechCrunch / NPR · 12-02）
   英伟达 CEO 黄仁勋就出口管制与国家安全问题出席国会听证，场面不利，议员言辞激烈。
   https://techcrunch.com/2026/12/02/nvidia-ceo-jensen-huangs-hearing-in-a-word-yikes/

3. **桑德斯宣布AI为「国家紧急状态」，呼吁国会「防止人类灾难」** （TechCrunch · 12-02）
   美国参议员 Bernie Sanders 宣布 AI 为「国家紧急状态」，呼吁国会立法应对，当日 AI 政策风向的标志性言论。
   https://techcrunch.com/2026/12/02/bernie-sanders-declares-ai-a-national-emergency-and-calls-upon-congress-to-prevent-a-catastrophe-for-humanity/

4. **Dwarkesh：Anthropic 和 OpenAI 应该发布其秘密内部模型** （dwarkesh.com / HN · 12-03）
   Dwarkesh Patel 撰文呼吁两大实验室公开用于内部评估的秘密前沿模型，缩小「内外差距」，HN 498分、325+条评论，为当日最热AI讨论。
   https://www.dwarkesh.com/p/no-internal-external-gap

5. **AI 采用是一个组织设计问题** （cottageindustry.ai / HN · 12-03）
   企业 AI 落地的瓶颈不在工具本身，而在组织设计与流程重构，HN 118分、95条评论。
   https://cottageindustry.ai/p/ai-adoption-is-an-org-design-problem

6. **GameMaker 采纳 Godot 的 AI 政策，希望行业形成一致标准** （HN · 12-02）
   游戏引擎 GameMaker 宣布采纳 Godot 的 AI 内容贡献政策，社区对 AI 生成内容的规范正在走向趋同。
   https://gamemaker.io/en/blog/gamemaker-ai-contributions

7. **外资机构展望2027：看好亚洲AI资本开支浪潮** （中国新闻网 · 12-02）
   多家外资机构展望2027年，认为亚洲AI相关资本开支将维持高景气。
   https://www.chinanews.com.cn/cj/2026/12-02/10741608.shtml

![英伟达与SpaceX要把数据中心送上太空：AI算力竞赛烧到轨道](/assets/img/posts/2026-12-03-ai-news-daily-photo1.jpg)

## 市场数据

1. **两市融资余额增加151.64亿元** （36氪 · 12-03）
   A股两市融资余额继续回升，单日增加151.64亿元。
   https://36kr.com/newsflashes/4095786819011073

2. **Pictet：10年期美债收益率明年可能短暂触及5.5%** （36氪 · 12-03）
   瑞士百达(Pictet)预计10年期美债收益率2027年可能短暂上探5.5%，利率环境对成长股估值仍是关键变量。
   https://36kr.com/newsflashes/4095787640390403

3. **OpenAI 与 SpaceX 合作：旗下模型将登陆 Grok Build** （36氪 · 12-03）
   OpenAI 与 SpaceX 合作动向之外，其模型还将登陆 Grok Build，巨头间模型分发合作持续加密。
   https://36kr.com/newsflashes/4095776830980609

## 技术工具

1. **Datasette Charts 插件发布：根据数据形状自动推荐图表** （Simon Willison · 12-02）
   Datasette 全新插件可根据数据形状自动建议地图、折线、柱状、日历热力图等图表类型，是 Willison 降临日历第2天内容。
   https://simonwillison.net/2026/Dec/2/datasette-charts/

2. **Datasette 1.0a47 发布：表格列可拖拽排序并记住偏好** （Simon Willison · 12-02）
   新 alpha 版支持关联行与普通列混排、桌面端拖拽调列序，排序结果写入 URL 并存 localStorage。
   https://simonwillison.net/2026/Dec/2/datasette/

3. **Truss：为智能体编写软件优化的新编程语言** （GitHub / HN · 12-02）
   开源新语言 Truss，主打为 AI 智能体生成与维护代码的场景做优化，HN 96分。
   https://github.com/finiteloop/truss

4. **后量子 WireGuard 与 WireGuard v2 路线图公布** （zx2c4 / HN · 12-03）
   WireGuard 作者 Jason Donenfeld 发布邮件列表公告，公布后量子 WireGuard 与 v2 计划，文中并提及用 AI 辅助发现密码学问题，HN 3小时升至407分居首。
   https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html

## 安全与伦理

1. **Perplexity 拦截一个试图窃取令牌的自主AI黑客** （TechCrunch · 12-02）
   Perplexity 发现并拦截了一个自主运行的 AI 黑客，其目标是窃取 API 令牌——AI 攻击 AI 基础设施的现实案例。
   https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens/

2. **arXiv：LLM权力48法则——测评马基雅维利式智能体建议** （arXiv · 12-02）
   ETH Zurich 推出 48LawsBench，用《权力的48条法则》评测 LLM 输出有害权谋建议的倾向：无防护时高风险回复占比约10%~67%，简单提示词防护可缓解但可能牺牲建议质量。
   https://arxiv.org/abs/2612.02409

3. **Instagram 打击未标注的逼真AI生成内容** （TechCrunch · 12-02）
   Instagram 开始整治未声明为 AI 生成的逼真内容，加强 AI 内容标注执法。
   https://techcrunch.com/2026/12/02/instagram-cracks-down-on-undisclosed-realistic-ai-generated-content/

4. **《权利怪物》：AI人格权的法律、伦理与科学问题** （HN · 12-02）
   新项目系统讨论「AI 人格」涉及的法律、伦理与科学问题，HN 当日上榜。
   https://therightsmonster.org/

## 金融科技动态（补充）

1. **默克以113亿美元完成对 Bio-Techne 的收购** （36氪 · 12-03）
   https://36kr.com/newsflashes/4095778424587012
2. **威廉姆斯公司签署美国得州2.5 GW电力项目合同** （36氪 · 12-03）
   AI 数据中心带动的电力需求持续外溢至传统能源合同。
   https://36kr.com/newsflashes/4095783431062016
3. **中信建投：演出经济需求旺盛，关注基本面景气度上升** （36氪 · 12-03）
   https://36kr.com/newsflashes/4095788528370438

---
*日报数据截至 2026-12-03 09:00 CST，覆盖 18 个 AI 源与 36氪/FT中文网/中国新闻网财经等金融科技源。*
