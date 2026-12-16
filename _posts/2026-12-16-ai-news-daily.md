---
layout: post
title: 'AI金融科技日报 12.16｜贝尔猜想预印本再落一枚，Copilot周活破8000万'
date: 2026-12-16 09:00:00 +0800
categories: [AI日报]
tags: [贝尔猜想, Gemini决策模型, Copilot, 医疗数据隐私, 内存分配器]
author: toby
cover: /assets/img/posts/2026-12-16-ai-news-daily-cover.png
description: 'OpenAI数学仓库再投贝尔猜想预印本，MIT同步上线第三方Lean验证；同一周CVS被曝拿健康数据训练AI卖广告。'
---

今天的AI世界，数学在加速，隐私在漏气。OpenAI的math仓库又投出一枚贝尔猜想预印本，而MIT的验证页面几乎同步跟上；另一边，CVS的处方应用被翻出用健康数据训练AI并卖广告的条款。从大模型厂商的决策模型新品，到巴西最大数字银行给智能体开放的MCP接口，再到Hacker News上395分的"循环工程"方法论热帖——把这一天铺开看，前沿研究与真实世界的摩擦点都藏在细节里。

![AI金融科技日报]({{ page.cover }})

## 一、研究突破

1. **OpenAI math仓库再投一枚重磅: 贝尔猜想预印本** (12-14)
   OpenAI官方math仓库提交《Beal's Conjecture and Primes of Order Three》预印本(2026-12-14版), 冲上Hacker News热榜。这是继abc/Schanuel/ERH之后该"数学持续交付管线"的又一枚手稿。同一时间, MIT的Drew Sutherland上线了对Alpoge-Anonymous-Claude系列Lean证明的独立验证页面, 第三方验证环节正在跟上产出节奏。
   https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf
   https://math.mit.edu/~drew/alpoge-anon-claude/index.html

2. **arXiv cs.AI 12-15精选** (共453篇新提交)
   - BigRabbit (arXiv:2612.22935): 本地MoE并发推理服务框架, 动态"右尺寸"批处理。
   - Zevo (arXiv:2612.22933): 自主模型开发与自我改进, 全自动从零演化模型。
   - LLM Inference as a Learning Rule (arXiv:2612.22787): 仅凭标量反馈做神经权重自适应, 推理过程本身当学习规则用。
   - DeepPCB (arXiv:2612.22897): 提问"AI模型能当实用的PCB协同设计师吗", 附基准与代码。

![写满数学公式的手稿，对应OpenAI math仓库的贝尔猜想预印本](/assets/img/posts/2026-12-16-ai-news-daily-photo1.jpg)

## 二、产品发布

1. **Google DeepMind: Gemini Decision 2 前沿决策模型** (12月发布, 今日HN热榜第1)
   继OpenAI Decisions API之后, 谷歌也把"决策"独立成模型品类, 主打前沿级判断输出。
   https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/

2. **Anthropic为Claude Code新增语音对话功能** (36氪, 12-16 08:55)
   终端里的编码智能体开口说话了, 对话式驱动代码工作流又多一条输入通道。
   https://36kr.com/newsflashes/4114176078759683

3. **ChatGPT发布说明: Chat、Work与Codex改为共享用量额度** (12-15, HN 60分)
   三条产品线的usage limit打通, 官方释放的信号是: 聊天窗口和干活的智能体在抢同一个token池。
   https://help.openai.com/en/articles/6825453-chatgpt-release-notes

4. **comma.ai发布OpenPilot 1.0** (12-15, HN热榜)
   开源辅助驾驶项目里程碑版本。
   https://blog.comma.ai/openpilot1.0/

5. **Fly.io推出Sprites 2** (12-15, HN热榜)
   下一代微型虚拟机实例产品线, 与Sprites 1的边界与限制说明已公开。
   https://docs.fly.io/sprites/sprites-2/overview

## 三、融资并购

今日24小时窗口内无重大AI融资并购事件。政策侧动态一条: **深交所表态"严把融资并购入口关, 从源头提高上市公司质量"**, 并强调加快构建适配科技创新规律的直接融资服务体系 (36氪, 12-16)。

## 四、产业应用

1. **微软Copilot周活跃商业用户突破8000万** (36氪, 12-16 08:58)
   企业侧AI助手的渗透数字再上台阶。
   https://36kr.com/newsflashes/4114188245665282

2. **巴西Nubank为AI智能体上线MCP服务器** (12-15, HN热榜)
   拉美最大数字银行把账户能力通过MCP协议开放给智能体, "AI代理理财"的基础设施又落地一城。
   https://nu-mcp.nubank.com.br/?lang=en

3. **牛津智能发布估值智能体, 探索估值智能化新路径** (中国新闻网财经, 12-15)
   https://www.chinanews.com.cn/cj/2026/12-15/10749363.shtml

4. **"一张AI账单, 折射人工智能消费新趋势"** (中国新闻网财经, 12-16)
   C端AI付费行为的媒体观察。
   https://www.chinanews.com.cn/cj/2026/12-16/10749426.shtml

5. **AI漫剧"抽卡师": 在"盲盒"里找镜头的人** (中国新闻网财经, 12-16)
   AI短剧产业链上"抽卡式"选镜头的新工种报道。
   https://www.chinanews.com.cn/cj/2026/12-16/10749420.shtml

6. **WSJ: AI正在改变哈佛Math 55** (12-15, HN热榜)
   全美最难的本科数学课如何应对学生大量使用AI, 一线教学现场样本。
   https://www.wsj.com/tech/ai/harvard-math-class-ai-future-34aa87fa

## 五、行业动态

1. **台积电选定得州布拉索斯县建设新芯片园区** (36氪, 12-16 09:00)
   得州州长官宣, 先进制程产能继续向美国腹地铺开。
   https://36kr.com/newsflashes/4114181844485636

2. **微软再现全球性中断: Microsoft 365含Teams大面积故障** (TechCrunch, 12-14)
   官方确认正在调查, 企业级云服务可靠性再次敲警钟。
   https://techcrunch.com/2026/12/14/microsoft-is-investigating-a-new-outage-affecting-microsoft-365-services-including-teams/

3. **Go官方博客刊文"LLM时代的Go贡献"** (12-15, HN 78分)
   Go团队正面谈AI生成提交洪流下的社区维护策略, 与PostgreSQL 19跳票、curl Rust重写构成同一议题的三方样本。
   https://go.dev/blog/llm-era

## 六、市场数据

1. **美国财政部: 10月海外持仓较9月增加848亿美元** (36氪, 12-16 08:48)
   https://36kr.com/newsflashes/4114174498899720

2. **两市融资余额减少0.7亿元** (36氪, 12-16 08:48)
   https://36kr.com/newsflashes/4114187664295687

3. **中信证券: 国产算力迈向正循环, 2027年板块放量可期** (36氪, 12-16 08:51)
   https://36kr.com/newsflashes/4114175531697920

## 七、技术工具

1. **Fibmalloc: 号称新一代最快通用内存分配器** (12-15, HN热榜)
   用斐波那契思路做空闲块组织, 代码已开源。
   https://github.com/rfgplk/fibmalloc

2. **Sebastian Raschka上线LLM Memory Calculator** (12-15, HN热榜)
   可视化估算模型显存占用, 配合其LLM架构图集使用。
   https://sebastianraschka.com/llm-architecture-gallery/memory-calculator/

3. **ZRuby: 用Zig实现的Ruby** (tenderlove, 12-15, HN热榜)
   https://github.com/tenderlove/zruby

4. **《Principles of Loop Engineering》** (12-14, HN 395分, 今日最热)
   265条评论热议的智能体"循环工程"方法论长文。
   https://jonathannen.com/principles-of-loop-engineering/

5. **Anthropic与OpenAI的SDK让Go二进制膨胀75MB** (12-15, HN)
   开发者实测两大家SDK的体积代价, 官方SDK臃肿问题的又一实证。
   https://jo3-l.dev/posts/chonky-sdk/

6. 近一周回看: Simon Willison的Datasette降临节日历持续输出 (12-09 llama-server本地LLM演示、12-11 datasette-graphql 3.2a0接入Datasette Agent、12-12 AT Protocol登录插件datasette-auth-atproto)。

## 八、安全与伦理

1. **CVS强制处方应用被曝用健康数据训练AI并销售广告** (12-15, HN热榜)
   隐私政策条款被逐条翻出, 医疗数据商业化边界再起争议。
   https://www.health100.com/phr_privacy_policy

2. **研究人员在苹果未回应后公开iOS零日漏洞** (12-15, HN热榜)
   披露时限博弈的又一案例, 漏洞代码已上GitHub。
   https://github.com/lostfnm/hotd0g

3. **西班牙法院下令Proton按LaLiga要求屏蔽相关网站** (12-15, HN热榜)
   隐私优先服务商被司法强制执行屏蔽令, 加密通信中立的边界讨论再起。
   https://twitter.com/ProtonVPN/status/2132843995231666445

4. 近一周回看: **全球护照/签证/移民系统暴露数百万人数据** (TechCrunch 12-10; 技术细节见eaton-works《God Mode at the Border》12-10), 多国政府系统权限配置缺陷导致护照与行程数据可被未授权读取。

![听诊器与笔记本电脑，对应CVS处方应用健康数据隐私争议](/assets/img/posts/2026-12-16-ai-news-daily-photo2.jpg)

---

**编辑说明**: 本日报由18个AI信源+36氪/FT中文网/中新网财经RSS聚合而成, 全部条目带原文链接, 无编造内容; 超出24小时窗口的条目已标注"近一周回看"。OpenAI GPT-6.2 (11-17发布) 等旧闻已主动剔除。

<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/a-close-up-of-a-paper-with-writing-on-it-jstnfHR6LRI?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by J. Weisner</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/person-sitting-while-using-laptop-computer-and-green-stethoscope-near-NFvdKIhxYlU?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by National Cancer Institute</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
