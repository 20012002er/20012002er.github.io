---
layout: post
title: '最好的Agent框架，是决策最少的那个'
date: 2026-12-03 11:55:00 +0800
categories: [AI观点]
tags: [Agent框架, 苦涩课, 推理模型, 企业AI采用, LLM工程]
author: toby
cover: /assets/img/posts/2026-12-03-minimal-agent-harness-cover.png
description: '极简agent框架Freehand只靠shell、记忆和计量器，在5个领域平均反超Codex、Claude Code、Gemini CLI官方框架5.1分，成本还降49%；同期OpenAI数据显示企业对前沿推理模型的请求量半年涨3.5倍，是整体增速的2.5倍。模型每季度变强，脚手架正从护城河变成枷锁。'
---

> 一个只有 shell、自有记忆和计量器的极简 agent harness，在 5 个领域、3 个前沿模型家族上，平均比 Codex、Claude Code、Gemini CLI 各自的官方框架高出 5.1 分，成本还便宜 49%。这篇题为《苦涩课来到 Agent Harness》的论文，结论只有一句话：模型越强，最好的框架是决策越少的那个。

![最好的Agent框架，是决策最少的那个]({{ page.cover }})

2019 年 Sutton 写下《苦涩课》时，大概没想到它会在六年后第三次开课。第一次开课，碾过的是计算机视觉里精雕细琢的手工特征；第二次，碾过的是强化学习里人类精心设计的奖励塑形；这一次，轮到 agent 框架——那些动辄几千行 prompt 工程、多级 planner、复杂反思循环的"脚手架"。arXiv 上的 Freehand 只给模型三样东西：一个 shell、自己的记忆、一个计量器，然后在 5 个领域、3 个模型家族上把三大厂商的官方 harness 平均打掉 5.1 分，成本砍掉近一半。5.1 分单看不大，但注意两个细节：方向在所有领域和模型家族上一致，且同时伴随成本骤降——工程上，方向一致加成本减半就是碾压，不是噪声。

## 为什么脚手架会从护城河变成枷锁

推理其实不难：harness 的全部价值，来自它替模型做了模型做不了的决策——什么时候检索、什么时候反思、什么时候拆解任务、什么时候终止。这些决策在 2023 年是救命稻草，因为模型确实不会。但模型能力曲线以季度为单位上移，而 harness 里硬编码的启发式规则不会自己更新。昨天防止模型犯错的护栏，今天就是阻止模型发挥的天花板。Freehand 用对照实验把这件事量化了：同一个模型，装上决策更少的 harness 反而更强——说明官方框架里那些精心设计的编排，相当一部分已经在拖后腿。这也解释了为什么"模型越强，最好的 harness 是决策最少的那个"是一个单向箭头：模型每强一分，脚手架的净价值就少一分，这条曲线没有回头路。

![建筑工地上正在搭建的脚手架，类比AI工程中被层层加码的agent框架](/assets/img/posts/2026-12-03-minimal-agent-harness-photo1.jpg)

## 企业正在用钱投票，票都投给了模型层

同一天 OpenAI 经济研究团队发布的数据给这个故事补上了商业注脚：2026 年 4 月到 11 月，活跃企业用户对大型推理模型的周请求量涨了 3.5 倍，而整体请求量只涨 1.4 倍。2.5 倍的差距说明企业不是在"用更多 AI"，而是在"用更强的 AI"——需求在向能力金字塔的塔尖集中。这对框架厂商是个死题：为弱模型设计的护栏、分解和编排，对强模型是负资产；而客户付钱的意愿却跟着模型能力走，不跟着框架复杂度走。钱在向模型层汇聚，中间层的护城河以周为单位变浅。那些去年还在融资、卖"多智能体工作流编排平台"的公司，最好把 Freehand 这篇论文打印出来贴在墙上——它证伪的正是他们的估值故事。

## 拆掉脚手架之后，剩下什么才是真生意

值得琢磨的是 Freehand 留下的三样东西：shell、记忆、计量器。这不是"什么都不需要"，而是回到操作系统的抽象层——执行环境、持久状态、预算约束。换句话说，agent 中间件的未来角色不是"替模型思考的决策者"，而是"给模型记账的账房先生"：权限、审计、成本、合规。这和同日 HN 上热传的《AI 采用是一个组织设计问题》一文形成呼应——当模型能力不再是瓶颈，真正卡住企业落地的是治理结构与流程重构，而不是再多一层 prompt 编排。所以我的判断是：卖复杂工作流 SaaS 的窗口正在关闭，卖可观测性、权限管控、成本核算的窗口正在打开。前者在跟模型抢决策权，必输；后者在替模型管账本，恰好是模型永远不想自己做的那部分。

![屏幕上滚动的代码——agent框架的复杂性最终沉淀为账本与治理问题](/assets/img/posts/2026-12-03-minimal-agent-harness-photo2.jpg)

苦涩课最残酷的地方，在于它总在人们刚刚把东西建好之后开课。你花两年打磨的精细脚手架，可能只是模型下一个版本发布会的注脚。对个人和企业的启示其实很朴素：把押注从"我如何编排模型"挪到"我如何喂养模型、如何为模型的输出负责"——前者在做一件注定被自动化的事，后者在做一件模型做不了、也不该做的事。脚手架的时代红利已经兑现完毕，接下来属于敢于把决策还给模型、把账本留给自己的人。

<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/a-building-under-construction-Ler7ucoR7vc?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Thatselby</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/a-computer-screen-with-a-bunch-of-code-on-it-ieic5Tq8YMk?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Chris Ried</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
