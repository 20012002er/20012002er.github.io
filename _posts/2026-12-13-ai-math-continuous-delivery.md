---
layout: post
title: '数学开始周更了：748篇手稿、42%的覆盖率、3次撤回'
date: 2026-12-13 11:55:00 +0800
categories: [AI观点]
tags: [数学猜想, 黎曼猜想, 形式化验证, 开源仓库, 持续交付, AI科研]
author: toby
cover: /assets/img/posts/2026-12-13-ai-math-continuous-delivery-cover.png
description: 'OpenAI一次往公开仓库塞进12篇手稿，宣称搞定abc猜想与Schanuel猜想，库存748篇、仅42%头条结果过Lean形式化、首批722篇已撤回3篇。当数学按版本号发布、撤回通知比论文先到，五百年的论文制度三周内被改写成了持续交付流水线。'
---

> "这些是原始研究数据，而不是打磨过的学术论文。"——OpenAI在公开仓库openai/math的更新说明里，这样形容12篇宣称证明abc猜想、Schanuel猜想与广义黎曼假设的手稿。数学几百年来没换过的发表制度，正在被人搬进Git。

![数学开始周更了：748篇手稿、42%的覆盖率、3次撤回]({{ page.cover }})

## 一、十一天两次官宣，数学有了"发版节奏"

先把时间线摆出来，因为它本身就是一条产品Roadmap。11月19日，Anthropic挂牌上市；11月20日，公司数学家Levent Alpöge在个人网站贴出四页声明，宣布与Claude合作证明了黎曼猜想及其推广形式GRH，随附一千七百余万行Lean形式化代码。他在声明里罕见地承认：宣布时机"糟糕透顶"，他与CEO Amodei通过电话后，尊重了"一个约束"，把官宣压到了上市之后。11月25日，Anthropic的Luke Sernau等人又放出一版短得多的GRH形式化证明。12月7日，Alpöge二次官宣，这一轮轮到abc猜想、Vojta不等式与扩展黎曼假设。五天后的12月11日夜里，OpenAI往自己的math仓库一口气提交12篇手稿，整段回应只有一句客气到发冷的话："我们想分享我们自己的路线。"

数学史上最重磅的一批进展，第一次以竞品互相出招的形式存在。牛津大学的James Maynard看得更透：Claude那版证明，踩着的正是上个月OpenAI倾倒进仓库的"准黎曼"结果——两家公司互为对手，也互为垫脚石。节奏从以年计压缩到以天计，节奏本身就是武器：谁先占住时间戳，谁就定义了"谁先证明"的历史叙事。学界几百年养成的从容，被两家公司的发布日历碾过去了。

![写满推导的黑板，证明的生产现场](/assets/img/posts/2026-12-13-ai-math-continuous-delivery-photo1.jpg)

## 二、"原始研究数据"：论文死了，仓库万岁

比时间线更值得盯的，是这批手稿的存在形态。openai/math仓库如今库存748篇手稿、379个结果族；最新的12篇分三个族：超越数8篇（Schanuel猜想、p-adic版本、Mumford-Tate）、丢番图问题3篇（abc显式界、有效Vojta不等式、有效Zilber-Pink）、黎曼1篇。其中21页的Schanuel论文摘要只有六个单词的大白话："We prove Schanuel's conjecture."——我们证明了Schanuel猜想。没有背景综述，没有致谢，没有按学科惯例铺垫八十年的研究史。

支撑这套节奏的，是一整套从软件工程搬来的验收基建。以扩展黎曼假设那一族为例：挑战文件1,081个模块、199,784行Lean代码，在192核的AWS实例上沙箱编译210秒零错误；Lean内核把2,008个模块完整重放一遍用时192秒；用Lean自己写的独立检查器lean4lean连同Mathlib全部82万余条声明重放，410秒全部通过；外加五个独立实现的检查器、字节级比对、以及把公理依赖审计到只剩propext、Classical.choice、Quot.sound三条标准公理。这套流程你眼熟吗？挑战文件是测试用例，语句匹配器是断言比对，内核重放是CI流水线，撤回通知是deprecation公告。数学的发表单元，已经从"一篇论文"变成了"一个commit"。

![档案馆里成排的手稿盒，论文时代的遗址](/assets/img/posts/2026-12-13-ai-math-continuous-delivery-photo2.jpg)

## 三、42%的覆盖率，和没人接手的回归测试

但流水线有一处明显的漏点，而且OpenAI自己写在标签上了：全仓库约42%的头条结果有Lean形式化，官方说明里大大方方承认部分未形式化的结果"可能存在问题"（could have issues）。据The Defiant报道，这次更新甚至没在发布前跑一遍自家提供的检查器。首批722篇手稿里已有3篇撤回——在论文时代，撤稿是学术事故；在仓库制度里，它只是版本迭代的一个坏commit。

于是数学第一次有了"已知问题清单"，也有了被转嫁的验收成本。真正把活干完的，是几所大学的志愿者：MIT的Andrew Sutherland在验证页上逐项记录检查结果，滑铁卢大学的Michael Rubinstein在自己的服务器上用Claude Code跑完整复验，还有Elliot Arledge挂在GitHub上的独立验证凭据、Bartosz Naskręcki维护的验证进度面板。所有验证页都重复同一句免责声明：机器确认的是Lean语句本身成立，"至于这些语句是否就是论文所宣称的那个猜想，是另一个问题，不在这些检查的裁决范围内"。换句话说，发布环节已经全自动化，质量部门却还是几个人加几台服务器，而且他们手里的检验工具，恰好也是那两家公司造的AI。用Claude验Claude参与产出的证明，裁判和选手穿的是同一个赞助商的队服。

## 结语

论文制度运转了几百年：投稿、外审、返修、见刊，周期以月计。现在它三周之内被改写成了持续交付：仓库、提交、检查器、撤回，周期以天计。这不是AI又一次"攻克数学"的故事，而是数学这门最古老的学科，第一次被按软件的方法论重新组织生产。可以顺着往下押几个注：未来的"引用"会变成"锁定版本号"，数学家的新日常不是写论文而是维护发布说明，下一个被持续交付化的大概是医学证据体系。而那42%没过形式化的部分，就是这条流水线上还没跑完的回归测试——黎曼猜想在Lean内核里已经"真"了，在人类数学界还"没懂"，理解没法周更，但愿意为"懂"付费的人，将决定这748篇手稿最终成为下一个世纪的教科书，还是一间无人认领的仓库。
<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/a-chalkboard-with-some-writing-on-it-gYrYa37fAKI?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Artturi Jalli</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/a-lot-of-brown-boxes-that-are-open-gthSas4oYC0?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Luke Heibert</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
