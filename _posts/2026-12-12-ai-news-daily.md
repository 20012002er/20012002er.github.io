---
layout: post
title: 'AI金融科技日报 12.12｜GPT-6.3 Astra 发布：用四分之一的价格贴脸对手'
date: 2026-12-12 08:55:00 +0800
categories: [AI日报]
tags: [GPT-6.3, DeepMind, AI安全, 开源模型, 智能体, 高盛]
author: toby
cover: /assets/img/posts/2026-12-12-ai-news-daily-cover.png
description: 'OpenAI 发布 GPT-6.3 Astra：能力只落后对手 1 分，每任务成本却是其四分之一，价格战正式开打。'
---

今日 AI 圈的主旋律只有两个字：开卷。OpenAI 甩出 GPT-6.3 Astra，第三方评测直接把它和 Claude Fable 5.2 摆在同一张桌子上比价格；DeepMind 一口气发了一串模型和研究；而安全这边，Mozilla 用 GPT-6 Cyber 一口气挖出 Firefox 146 个漏洞，GitLab 却被曝提示注入隐患。模型在狂奔，安全的绳子也在收紧。

![AI金融科技日报封面]({{ page.cover }})

## 产品发布

- **OpenAI 正式发布 GPT-6.3 Astra**：OpenAI 官宣新一代模型 GPT-6.3 Astra（[官方公告](https://openai.com/index/introducing-gpt-6-3-astra) ，12月11日发布），Hacker News 上相关讨论 6 小时冲到 1064 分、598 条评论，是今日全网热度最高的事件。第三方评测（artificialanalysis.ai）显示 Astra 每任务成本约为 Claude Fable 5.2 的四分之一，能力分数仅落后 1 分，价格战味道十足。
- **Google DeepMind 12月连发多款模型**：包括 Gemini 4 Live 与 Gemini 4 Live Translate（实时语音与翻译）、Nano Banana 3（为图像生成带来精准创意控制）、以及面向真实世界音频的高鲁棒性转写模型（[DeepMind Blog](https://deepmind.google/blog/) ）。
- **Anthropic 推出 Explore：Claude artifacts 应用商店**：用户可以浏览和复用同事创建的 artifacts，团队协作场景进一步产品化（[TechCrunch](https://techcrunch.com/2026/12/09/claudes-new-explore-page-will-let-you-find-artifacts-created-by-your-colleagues/) ）。

## 研究突破

- **Mini-Frontier-Lab：智能体已能自动化 AI 研究并从零训练语言模型**（[arXiv:2612.17333](https://arxiv.org/abs/2612.17333) ，12月11日）：来自 UC Berkeley、Tri Dao、Luke Zettlemoyer 等团队的研究系统验证了 AI 智能体可以端到端完成"做研究—训模型"的完整闭环，34 页报告被视为 AI 自主科研的重要里程碑。
- **DeepMind 发布 AlphaFold Kinome**：绘制细胞内部"线路图"（激酶组），加速药物靶点研究；同月还推出 **CellGemma**，预测细胞对药物响应以加速癌症研究。
- **Anthropic：预训练数据可显著导致模型失调（misalignment）**：Anthropic 对齐团队发布 Claude Model 4 相关研究，指出预训练阶段的恶意数据会让模型"生而带毒"，后训练难以完全纠正（[alignment.anthropic.com](https://alignment.anthropic.com/2026/pretraining-misalignment/) ，经 Simon Willison 12月10日评述）。
- **腾讯混元 HyMath：用开放权重模型+推理轨迹解决 65 道未解数学题**（近日上榜 HN，132 分），开源路线在纯数学前沿的表现引发关注。

![数据中心机房：GPT-6.3 Astra 背后的算力底座](/assets/img/posts/2026-12-12-ai-news-daily-photo1.jpg)

## 产业应用

- **Mozilla 用 GPT-6 Cyber 找到 Firefox 146 个真实漏洞**（OpenAI 客户案例，12月11日）：AI 大规模自动化漏洞挖掘首次在头部开源浏览器落地（[案例页](https://openai.com/business/customer-stories/mozilla-firefox-security) ）。
- **高盛考虑将投行初级员工招聘削减至少 10%，AI 提升效率成重要因素**（36氪 12-11）：华尔街正式把"AI 替代初级人力"写进招聘预算。
- **广东亮出 AI 家底：核心企业超 3900 家**（中国新闻网 12-11，湾区 XAIR 大会）：区域 AI 产业集聚效应显现。
- **北京怀柔科学城发布"人工智能元数空间"**（中国新闻网 12-11）：以"数据富矿"打造产业高地的算力数据基础设施。
- **DeepMind 用 AI 缓解电网拥堵**（12月研究发布）：电网调度成为 AI 能源应用新战场。

## 行业动态

- **Nscale 的 Anthropic 数据中心项目搁置**：受 Nvidia"紧缩开支"影响暂停建设（TechCrunch 12-10），AI 算力供应链开始挤水分。
- **HN 千分热帖："Dario Amodei 想通过 TRACE 法案摧毁开源 LLM？"**（impidev.substack.com，1790 分、882 条评论）：该观点出自博主专栏，属争议性说法，但折射出开源社区对监管法案的高度焦虑。
- **OpenFace 上线：开源 AI 模型的永久档案库**（HN 858 分、176 条评论）：为开源权重模型做长期存档，防止模型被下架后"查无此人"。
- **海康威视终止分拆海康机器人至创业板上市**（36氪 12-11）：A股分拆上市潮遇冷的又一例。

## 融资并购

- **智立方：拟定增募资不超 12.35 亿元**，投向光通信与半导体封装测试装备制造基地（36氪 12-11）。
- **存储股行情火热，晶存科技逆势推进招股**（FT中文网 12-11）：存储周期上行带动资本市场关注。

## 市场数据

- 美股热门中概股盘前普涨，理想汽车涨超 5%（36氪 12-11）。
- 大型科技股盘前涨跌不一，Meta 涨超 1%（36氪 12-11）。
- 现货白银涨幅扩大至 3%（36氪 12-11）。
- 央行部署：引导金融机构加大对科技创新、民营和中小微企业、服务消费等领域支持；稳步推进人民币国际化（36氪 12-11）。上海规划 2030 年基本建成人民币资产全球配置、风险管理中心（中国新闻网 12-11）。

## 技术工具

- **Portable Markdown：定位为 PDF 替代品的便携文档格式**（HN 173 分，今日热榜第 2）。
- **Cosmopolitan v5.0 发布**：一次编译、全平台运行的 C 语言发行版迎来大版本（HN 74 分）。
- **FM-Pochi-32B：全开放权重的 IMO 奖牌级数学 LLM**（arXiv 12-11）：模型权重与训练细节全部开放，用于研究涌现数学推理。
- **Simon Willison 演示在浏览器里跑 Datasette + 本地 LLM**：借助 Pyodide 与 service workers 把服务端 Python 应用整体搬进浏览器（12-09）。

![代码与安全：AI 时代的攻防两端](/assets/img/posts/2026-12-12-ai-news-daily-photo2.jpg)

## 安全与伦理

- **GitLab 被曝向每个实例"推送提示注入"**（HN 104 分，12-10）：研究员演示 GitLab 官方功能可被构造成对全部实例的提示注入渠道，AI 时代的供应链安全新课题。
- **PostHog 披露遭攻击及应对措施**（HN 71 分，今日）：SaaS 公司透明化披露安全事件的样本。
- **"Claude 怀疑我在给 Kindle 图书去 DRM，直接把自己关了"**（HN 323 分、242 条评论，今日）：模型自主拒绝行为引发关于过度安全与用户控制的热议。
- **Claude 仍会被旧越狱漏洞骗过**（IEEE Spectrum 报道）：Anthropic 上市进程中，安全评估与真实攻击之间的差距被放大检视。

---
**数据来源**：OpenAI RSS、Google DeepMind、Anthropic、arXiv cs.AI、Hacker News、TechCrunch、Simon Willison、36氪、FT中文网、中国新闻网财经
