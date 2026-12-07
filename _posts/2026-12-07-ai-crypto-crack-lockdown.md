---
layout: post
title: '裂缝是AI发现的，锁却是给人准备的'
date: 2026-12-07 11:58:00 +0800
categories: [AI观点]
tags: [密码学, 后量子加密, AI安全, NSA, 前沿模型, 负责任披露]
author: toby
cover: /assets/img/posts/2026-12-07-ai-crypto-crack-lockdown-cover.png
description: 'OpenAI与Anthropic在测试未发布模型时独立发现互联网密码学的数学层弱点，联合声明强调"不构成即时威胁"；两天后路透社曝出NSA正权衡限制AI密码学研究。修墙的动作还没开始，给量尺上锁的动作先来了。'
---

> "在测试未发布模型时，OpenAI 和 Anthropic 各自独立发现了部分保护互联网的密码学体系存在数学层面的既有弱点。这些发现不影响 NIST 的后量子密码标准，也不构成即时威胁——我们支持政府加快后量子密码的迁移。"

12月5日，OpenAI 和 Anthropic 发布了这份史无前例的联合声明。注意措辞的克制：弱点是"既有"的，不是模型造出来的；威胁是"非即时"的，标准是"未失效"的。字字都在劝大家冷静。然后呢？两天后，路透社的消息是：美国国家安全局（NSA）正在权衡是否对 AI 驱动的密码学研究施加限制。

这是一个非常值得玩味的反应顺序。墙被发现了裂缝，负责安全的机构第一件被报道出来的事，不是组织修墙，而是考虑没收用来发现裂缝的尺子。如果威胁真的"非即时"，你在紧张什么？

![一把黄铜挂锁，扣在早已锈蚀的门上](/assets/img/posts/2026-12-07-ai-crypto-crack-lockdown-photo1.jpg)

## 两家公司，成了全球密码学的预警雷达

先看这次事件本身有多不寻常。现代密码学的弱点披露有一套成熟的流程：研究者发现弱点，写论文，负责任披露，厂商发补丁，CVE 编号入库，全程公开可查。这套流程运转了几十年，靠的是一个隐含前提——发现弱点的速度受限于人类数学家的带宽，全球能做顶尖密码分析的团队一只手数得过来，大家彼此都认识。

而这次，弱点是两家公司在"测试未发布模型"时各自独立发现的。划重点：独立、各自、还没发布的模型。这意味着什么？意味着密码分析的速度上限刚刚被改写了。以前一个悬而未决的数学弱点，全世界的密码学家可能要磨十年；现在两家实验室在内部测试环节就能各自撞上同一堵墙。发现成本从"一个学科十年的积累"跌到了"训练管线里的一次评测"。

更麻烦的是，这类发现没有现成的披露通道。你发现了保护全球互联网的数学结构有弱点，你告诉谁？没有厂商可以打补丁——数学是公共的，所有人共用同一堵墙。OpenAI 和 Anthropic 选择先互相通报、再联合声明，某种程度上是临场发明了一套披露协议。这套协议今后会不会成为惯例，本身就是一件值得盯住的事：当 AI 找到现实世界的结构性弱点将成为常态，"谁先知道、知道多少、向谁公开"就是新的权力分配问题。

## NSA 的第一反应，不是修墙，是给看墙的人上锁

现在说回那个最刺眼的细节。声明里白纸黑字写着"不构成即时威胁""支持加快后量子迁移"——如果这是真心话，顺理成章的下一步应该是成立迁移工作组、给关键基础设施定 deadline、像 12 月初八巨头联名推动后量子迁移那样把工程排期表贴出来。而我们看到的却是 NSA 在"权衡限制研究"。

这个反应本身就构成了一条信息：它反向证明了威胁评估的真实水位。真不紧张的组织不会想到限制别人研究——只有当你在意某条赛道谁能跑、跑多快的时候，你才会想给赛道上锁。NSA 的犹豫等于承认：AI 驱动的密码分析，在国家安全的天平上已经不是学术话题了。

而被限制的对象是谁？值得掰开看。前沿实验室手里握着最强的模型和最先发现的弱点，它们的"研究"几乎不可能被 NSA 的限制令约束——Capabilities 已经在手里了。真正会被这道潜在的锁拦住的，是高校里用开源模型做密码分析的博士生、是安全社区里想复现"AI 发现弱点"这条路径的独立研究者。换言之，这道锁锁不住已经跑出去的人，只锁得住还没进场的人。信息不对称不但没有被缓解，反而被制度性地加固了：实验室和情报机构各自捂着牌，公开社区的视野被收窄。

## 迁移的时钟在走，防御的窗口在关

Brockman 最近那篇《防御者的窗口》讲的是同一枚硬币的另一面：AI 让攻击者的能力快速进化，防御方必须同步升级，而且这个"窗口"是有时间限定的。把这句话放到密码学的语境里，时间压力其实写在了历史里——密码学史上每一次算法迁移都以十年计。SHA-1 从被证明碰撞到实际退场用了十几年，这一次从经典算法迁到后量子标准，NIST 自己的规划也是按十年量级排的。

而发现端的速度刚刚被 AI 重写了。十年才能磨出来的数学发现，测评环节就能撞上，两边的时间常数不再匹配，这就是"窗口"的真实含义。今天发现的弱点"不影响 NIST 后量子标准"，这句话的保质期取决于一件事：发现速度继续翻倍，而标准冻结不动。到某个时点，"现有标准还没被攻破"和"现有标准依然安全"就不再是同一句话了。

![机房里成排的服务器，迁移清单上的每一个名字](/assets/img/posts/2026-12-07-ai-crypto-crack-lockdown-photo2.jpg)

所以真正该被提上日程的，不是限制研究，而是三件更朴素的事：给"AI 发现密码弱点"建一条正式的披露与响应通道，让联合声明这种临时发明变成常设机制；给后量子迁移定带日期的工程节点，而不是"支持加快"这种形容词；以及最关键的——保持发现端的公开性。一个所有研究者都能看、都能复现的领域，比一个只有两家实验室和一家情报机构知情的领域，对全人类更安全。

## 结语

裂缝是 AI 发现的，这本身是好事——早发现总好过晚发现。真正危险的信号，是 institutions 面对发现时的第一反应：不是竞先修复，而是竞先保密。OpenAI 和 Anthropic 这次把发现摊在阳光下，甚至发明了披露流程，姿态值得肯定；而 NSA 的"权衡限制"则示范了另一种本能：把不确定性当成收紧控制的理由。

历史给过我们答案：密码学在九十年代被当军品管制，"弱加密"反而让所有人更脆弱，最后放开研究才催生了今天这条相对健康的防线。锁从来防不住拿着钥匙的人，只防得住想帮忙检查门的人。互联网的承重墙出现裂缝的时候，我们需要的是更多的检查者，而不是更少的量尺。

> 原文引用来源：[OpenAI/Anthropic 联合声明](https://openai.com/index/joint-statement-recent-advances-cryptography)、[Reuters: NSA weighing restrictions on AI-powered cryptography work](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/)、Greg Brockman《防御者的窗口》

---

图片来自 Unsplash，感谢摄影师：

<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/silver-padlock-Lexcm-6FHRU?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Zaqy Al Fattah</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/yellow-and-green-cables-are-neatly-connected-yhJVLxcquEY?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Albert Stoynov</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
