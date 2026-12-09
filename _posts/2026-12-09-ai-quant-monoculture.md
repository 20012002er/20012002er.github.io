---
layout: post
title: '当一千个基金经理共用同一个大脑'
date: 2026-12-09 11:55:00 +0800
categories: [AI观点]
tags: [量化交易, 模型同质化, 市场有效性, Alpha衰减, 对冲基金, 系统性风险]
author: toby
cover: /assets/img/posts/2026-12-09-quant-monoculture-cover.png
description: 'Kearns与Roth 12月8日新论文提出"AI有效市场假说"：当Millennium与OpenAI签驻场协议、SWELL把大模型判断蒸馏成股票因子，市场共识正坍缩成一个模型的观点——Alpha没被AI解放，它正在被同质化没收。'
---

> 12 月 8 日，Kearns、Roth 等人在 arXiv 挂出论文《The AI Efficient Market Hypothesis》，研究 AI 集成套利对市场有效性的影响，并造了一个不太礼貌的词：模型单一文化（model monoculture）。意思是——当越来越多的交易席位把判断外包给同一批大模型，市场表面越来越"有效"，实际上是把所有人的世界观压扁成了同一种。

![当一千个基金经理共用同一个大脑]({{ page.cover }})

## 一、信息差死了，现在轮到解释差

量化行业过去几十年的分工逻辑很朴素：先赚信息差，再赚解释差。早年间谁有更快的新闻终端、更全的数据库，谁就先动手；后来信息获取被拉平了，竞争挪到解释层——谁的因子更聪明、谁的分析师更能从同一段财报文字里读出别人读不出的东西。

现在这一层也在塌。同一天的 news flow 里有两件事值得并排看：一是 Millennium 宣布扩大与 OpenAI 的合作，签下多年协议，OpenAI 工程师直接驻场支持这家顶级对冲基金使用 ChatGPT 和 Codex；二是同日 arXiv 上的 SWELL 论文，把 LLM 对企业信息披露的判断蒸馏成持久的股票特征，直接喂给量化模型。这两件事翻译成人话：顶级机构已经不再问"AI 能不能帮我读研报"，而是问"AI 读研报的结论，能不能变成我因子库里库存的标准件"。

当"解释"被蒸馏成标准因子，它就从竞争优势降级为公共基础设施。你可以买到和 Millennium 同源的模型判断，正如二十年前你能买到同一套 Wind 终端。基础设施的特点是：人人都有，所以谁也不因它领先。解释差的半衰期，正在以月为单位计量。

## 二、单一文化不是效率，是杠杆

有效市场假说说价格反映信息。AI 把信息反映的速度从小时压到秒，听起来市场前所未有地有效。但那篇论文指出的另一面更值得琢磨：如果所有参与者用同一批模型、同一类提示词、同一份训练语料，那么所谓的"市场共识"，实际上是一个模型的观点。

观点一致，意味着同进同退。某个模型版本更新、某条新闻被同一套判断逻辑标为利空，成千上万个策略在同一秒钟往同一个方向挤。2010 年那次闪崩的机制是速度，速度后来被熔断和限速管住了；而下一次的机制很可能是相似性——它没有熔断机制，因为你压根看不出它是风险，它长得就像"市场效率"本身。流动性不是在压力测试里消失的，是在所有人共享同一个大脑的时候消失的。

所以我的看法是：模型单一文化不是让市场更有效，而是给市场加了一种看不见的杠杆。杠杆不只来自保证金，还来自相关性——而相关性正在被 AI 主动拉满。散户以为自己在跟市场博弈，实际上是在跟一个自己看不见的、所有机构共用的判断引擎博弈，而且押的是同一边。

![实盘交易屏幕上同步跳动的股票行情曲线](/assets/img/posts/2026-12-09-quant-monoculture-photo1.jpg)

## 三、剩下的 Alpha 藏在三种地方

如果信息和解释都被拉平，优势还剩什么？我认为只剩三种，而且一种比一种反直觉。

第一是私有数据：别人模型没见过的东西，卫星图、供应链票据、自己攒的另类数据。这是唯一无法被蒸馏的护城河，因为它压根不在公共语料里。第二是时间差：模型有训练截止日，截止日之后发生的事实还没被压缩进权重里，谁先把这些事实和旧权重做交叉，谁就短暂地站在所有人前面——但这窗口只会越来越窄，因为推理模型的检索能力正在吃掉它。

第三种最有趣：敢和"模型共识"反着下注。当所有 AI 都说某资产该涨，那个"该涨"已经是价格的一部分——你要赚的不再是信息的钱，而是同质化的钱。模型共识本身变成了可以交易的对手盘。这听起来像逆向投资的旧瓶装新酒，但性质不同：过去逆向赌的是人群情绪，现在逆向赌的是一个模型的统计倾向。对手盘从一百万个焦虑的人，换成了一个沉默的权重文件。

## 结语

![华尔街铜牛：所有人的钱押着同一个方向](/assets/img/posts/2026-12-09-quant-monoculture-photo2.jpg)

效率的故事市场讲了几十年，讲得大家忘了问一句：反映信息的那个"镜子"，如今只剩一面了。真正该担心的不是 AI 让市场太有效，而是市场用"有效"的外表，掩盖了它只剩一个观点的事实。单人牌局里，庄家不是别人——是那个所有人共同使用的模型，以及它下一次版本更新时的沉默。在那之前，最好的仓位也许不是押哪个方向，而是押"所有人都押了同一个方向"这件事本身。

<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/close-up-photo-of-monitor-displaying-graph-Wb63zqJ5gnE?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Nicholas Cappello</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/a-statue-of-a-bull-on-a-brick-street-ZQZMJ0y7FDo?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Harri P</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
