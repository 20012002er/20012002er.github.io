---
layout: post
title: 'AI金融科技日报 12.14｜智能体token超人类，Copilot Fusion登顶，密码学界反击AI限制'
date: 2026-12-14 09:00:00 +0800
categories: [AI日报]
tags: [智能体, OpenRouter, CopilotFusion, 图像生成, 密码学, ETF资金]
author: toby
cover: /assets/img/posts/2026-12-14-ai-news-daily-cover.png
description: 'OpenRouter年度报告：智能体token量2月超越人类、11月占比79%，全年token增25倍而单价降84%。'
---

周一早上的AI圈没有喘息。OpenRouter用3.13千万亿token给2026年盖了章：智能体正式成为算力的主要消费者；GitHub和Google则用Copilot Fusion与Nano Banana 3证明，竞争的焦点已经从"谁的模型最强"转向"谁的编排更聪明、谁的编辑更精准"。而在安全侧，密码学界开始公开反击AI实验室的自我设限，Knuth暂停悬赏的故事则为"AI产出暴增、审查资源稀缺"提供了最生动的一帧。

![AI金融科技日报]({{ page.cover }})

## 研究突破

1. **FM-Pochi-32B：完全开放的IMO奖牌水平数学模型发布**
   arXiv新论文（2612.17241，120页）发布全开放权重的FM-Pochi-32B，模型达到IMO奖牌水平，目的是研究数学推理的涌现机制——开源社区第一次可以把"竞赛级数学大脑"拆开研究。
   https://arxiv.org/abs/2612.17241

2. **StackEvolve：用编码智能体自动优化整个AI系统栈**
   arXiv论文（2612.16914）展示编码智能体可以自主优化AI系统的技术栈组合，从"AI写代码"走向"AI调架构"。
   https://arxiv.org/abs/2612.16914

## 产品发布

1. **Nano Banana 3冲上HN榜首：图像编辑进入图层时代**
   Google DeepMind的Nano Banana 3今日以804分登顶HN热榜。新模型可一键隔离任意物体、把平面图拆成可编辑图层并自动补全被遮挡背景、支持精确色号换色、透明背景导出、SVG实时可编辑文字，多轮编辑保持角色一致，还可放大至8K。已在Gemini应用、AI Studio及Adobe、Figma生态上线。
   https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/

2. **Niantic Spatial发布Vega：物理AI基础模型**
   Niantic Spatial推出面向物理AI的基础模型Vega（HN 255分），可从手机视频、360度影像和无人机航拍重建公制尺度的真实场景并精确定位设备：25英亩无人机测绘不到2分钟，大型水下遗址单GPU仅2分47秒。已开放早期接入。
   https://www.nianticspatial.com/en/blog/vega

3. **GitHub Copilot Fusion登顶编码智能体榜单，成本只有头部模型三分之一**
   Copilot Fusion Max在Artificial Analysis编码智能体指数排名第一：Terminal-Bench 4.1解决率71.2%，领先Opus 5.5和Fable 5.2达5.4个百分点，成本却比Fable 5.2低88%、比Opus 5.5低57%。核心思路是不让用户选模型，由系统每轮自动编排多模型协作。
   https://github.blog/2026-12-07-copilot-fusion-1-among-coding-agents-at-one-third-the-cost

![数据中心机房：智能体时代的算力底座](/assets/img/posts/2026-12-14-ai-news-daily-photo1.jpg)

## 融资并购

1. **摩根大通：AI芯片担保融资规模已达2320亿美元**
   AI芯片抵押担保融资已达2320亿美元，小摩预计到2031年此类需求将达数据中心融资规模的四倍——算力金融化正在成为新的系统性风险点。
   https://36kr.com/newsflashes/4111332023682818

2. **FFAI计划整体出售整车业务及相关资产**
   法拉第未来拟整体出售整车业务及资产。
   https://36kr.com/newsflashes/4111352844043777

## 产业应用

1. **断联环境下自主决策：四足机器人亮相中国航展**
   可在通信中断环境下自主决策的四足机器人亮相中国航展，展示国产机器人极端环境作业能力。
   https://www.chinanews.com.cn/cj/2026/12-13/10747898.shtml

2. **浙江金华产研协同，机器人产业加速跑**
   金华以聚才强链、产研协同模式培育机器人产业集群。
   https://www.chinanews.com.cn/cj/2026/12-13/10747974.shtml

## 行业动态

1. **OpenRouter年度报告：3.13千万亿token里的2026，智能体之年**
   全年token量同比增25倍至3.13千万亿，支出增9倍，单价降84%。2月6日成为历史性一天——智能体token量首次超过人类；11月agentic密钥占token量79%，平均单请求86200 token是人类请求的24倍，输入缓存命中率达91%。开源权重模型承接了73%-78%的token，但闭源模型仍拿走近3/4的钱。57%企业账户token用量增长，其中近三分之一支出不增反降。
   https://openrouter.ai/state-of-ai/2026

2. **Knuth圣诞讲座《Claude与计算机程序设计艺术》持续发酵，HN今日628分**
   高德纳第30次圣诞讲座全程围绕Claude展开：Claude对图论开放问题的31次引导式探索产出可用构造，Knuth亲自证明了全部奇数尺寸情形并完成Lean形式化检查；同时他因LLM辅助的勘误报告暴增暂停了执行数十年的每条错误2.56美元悬赏。一代AI怀疑论者的转身，成为HN今日628分的讨论焦点。
   https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end

3. **中信建投：美国数据中心审批政策边际回暖，燃机订单有望超预期**
   https://36kr.com/newsflashes/4111355820099330

![四足机器人：物理AI从实验室走向航展](/assets/img/posts/2026-12-14-ai-news-daily-photo2.jpg)

## 市场数据

1. **GameStop出售比特币持仓，亏损超3亿美元**——上市公司炒币潮的首批买单开始出现。
2. **上周ETF资金整体净流入762.16亿元**。
3. **两市融资余额减少89.88亿元**。
4. **"卖出美国"风潮退去，全球资金争相涌入美元**。

## 技术工具

1. **Cloudflare CLI 1.0正式GA**：基础设施自动化再多一件趁手兵器。
2. **HN热议：本地LLM开发已经就绪？（231分）**：与开源权重模型承接全平台近八成token的大背景互为印证。

## 安全与伦理

1. **密码学界反击：研究者发文批评限制LLM用于密码学研究（HN 172分）**
   《Un cri de Coeur chiffre》一文认为，限制LLM用于密码学研究会让所有人更不安全；背景是Anthropic上周禁止用Claude破解主流密码学，以及OpenAI与Anthropic的密码学联合声明。HN评论区激辩：限制软件管不住，下一步会不会是硬件管制。
   https://news.ycombinator.com/item?id=50813672

2. **欧盟"聊天监控"法案被指从后门强推（HN 631分）**：隐私与监控边界之争再升温。

---

OpenRouter的数字最值得细品：智能体拿走了79%的token，开源模型拿走了近八成流量，但钱依然七成五流向闭源模型。流量与收入的错位，就是2027年AI商业模式的全部悬念。
