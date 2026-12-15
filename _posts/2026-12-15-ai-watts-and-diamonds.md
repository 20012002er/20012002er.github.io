---
layout: post
title: 'AI的下半场在物理世界：钻石、电网和瓦特'
date: 2026-12-15 12:05:00 +0800
categories: [AI观点]
tags: [算力, 芯片散热, 数据中心, 电力, AI基础设施]
author: toby
cover: /assets/img/posts/2026-12-15-watts-and-diamonds-cover.png
description: '一家初创公司拿820万美元用实验室培育钻石给AI芯片散热，Oracle宣称算力扩张资金已到位到2030年，DeepMind则把AI反过来卖给电网做调度。三条新闻拼出同一个判断：当模型能力趋同，AI竞争的胜负手正在从参数量下沉到焦耳与瓦特。'
---

> "AI算力扩张的资金已完全到位，可以支撑到2030年。"——Oracle CFO，12月14日
>
> 同一天，一家叫Kara的初创公司拿到820万美元，用实验室培育钻石给AI芯片散热；DeepMind发布了两个新模型，用途是给电网疏堵。
>
> 三条新闻凑在一起，拼出了一个行业不太愿意明说的判断：AI竞争的下半场，不在代码里，在物理世界里。

![AI的下半场在物理世界：钻石、电网和瓦特]({{ page.cover }})

## 一、820万美元的钻石：散热第一次有了自己的风投轮

Kara做的事情乍听像行为艺术：在实验室里"种"钻石，贴在AI芯片上散热。但看物理参数就明白这不是噱头。金刚石的热导率约2000 W/(m·K)，是铜（约400）的五倍，是硅的十几倍。芯片制程越先进，晶体管密度越高，单位面积的发热密度就越逼近极限——单张旗舰AI卡满载功耗已达700瓦上下，十万卡集群光芯片本身就是一个几十兆瓦级的"电炉"。在这种热密度面前，铜散热片和传统风冷已经无能为力，液冷也只是在延缓问题的到来。

820万美元在动辄十亿级的AI融资圈里只是个零头，但它释放的信号比金额重要：散热，这个过去藏在服务器机箱深处、只有硬件工程师才关心的工程细节，第一次单独拿到了风险资本的钱。过去两年，浸没式液冷、相变材料、近结冷却这些词从论文悄悄走进了云厂商的采购清单。风险投资有个朴素的规律：钱愿意为一个具体物理问题单独买单，通常意味着这个问题已经疼到不能忍了。AI芯片的热密度，就是那个"疼到不能忍"的问题。

![晶圆表面的精密结构——AI芯片的发热密度正在逼近材料的极限](/assets/img/posts/2026-12-15-watts-and-diamonds-photo1.jpg)

## 二、Oracle那句"资金已完全到位"，翻译过来是"电已经买好了"

再回头看Oracle CFO的表态。这句话表面上是回应看空者的财务声明，实际上暴露了算力生意的真实成本结构。Oracle不是在为GPU融资，它是在为长期电力采购协议和数据中心土地融资。一台700瓦的AI卡，十万卡集群仅芯片就吃掉几十兆瓦，加上网络、存储、冷却损耗，一个完整园区轻松突破数百兆瓦——这是一座中型城区的用电量级。在这种量级下，算力合同的本质就是电力合同：你能锁定多少年期的低价电力，决定了你能承诺多少算力容量，进而决定了你能签下多大的AI客户合同。

所以看空者和Oracle其实在赌两件不同的事。看空者质疑的不是Oracle有没有钱——钱确实到位了——而是客户（比如OpenAI）未来有没有能力消化这些已经锁定的电力。这才是这场对赌的真正标的：不是美元，是瓦特的利用率。这也是为什么每一家云厂商的CFO最近都开始谈论电力采购协议、核电长约、变压器交货周期这些听起来毫不"AI"的话题。当约束条件从芯片产能转移到电力供给，资本开支的叙事就变了：过去拼的是谁先拿到最新款芯片，现在拼的是谁先拿到电。

## 三、DeepMind把AI卖回给电网，一个意味深长的闭环

本周最耐人寻味的产品，是DeepMind发布的Canos PST与Canos Switch——用途是缓解电网拥塞。注意这个闭环的形状：AI耗电把电网挤爆，然后AI公司开发产品帮电网调度省电，再把省电能力卖回给电网公司。这既是生意，也是投名状。当电网公司开始把AI视为拥塞源而不是工具时，AI公司必须证明自己是解决方案的一部分——否则在下一轮电力扩容的审批桌上，坐对面的一定不是朋友。

更深一层，电力调度是典型的硬基建场景：容错率以秒计，责任以事故计，过去是工业软件不敢轻易碰的领域。DeepMind愿意把模型放进这种场景，说明AI公司自己最清楚：下一个增量市场不在聊天框里，而在那些过去软件不敢碰的物理系统里。这与本周另一条新闻形成微妙呼应——国内中央经济工作会议三提"人工智能"，措辞是让AI从"技术变量"转为"经济增量"。而所谓经济增量，恰恰藏在这类物理世界的硬骨头里：电网、散热、材料、制程。模型再聪明，也得先找个能插电的地方。

## 结语

模型能力的边际差异正在收窄——本周GPT-6.3开放48小时引发的讨论，焦点已经不是"更强了"，而是"强得差不多"。当所有人的模型都足够好时，竞争的约束条件就下沉到了物理层：谁能搞定散热，谁能锁定电力，谁能跟电网谈成调度。Kara的钻石、Oracle的电、DeepMind的调度算法，说的都是同一件事——AI的上限，最终由焦耳和瓦特决定。下次再看到"资金已完全到位"这样的表态，不妨追问一句：到位的到底是美元，还是电？

---

<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/a-close-up-of-a-pattern-of-small-squares-7hR3FrFs4Q0?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Maxence Pira</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>

<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/black-transmission-towers-under-green-sky-q6n8nIrDQHE?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Fré Sonneveld</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
