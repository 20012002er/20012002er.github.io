---
layout: post
title: '最危险的提示注入，是平台亲手推给你的'
date: 2026-12-11 12:01:40 +0800
categories: [AI观点]
tags: [提示注入, GitLab, AI安全, Agent, 供应链信任, 自托管]
author: toby
cover: /assets/img/posts/2026-12-11-ai-vendor-prompt-injection-cover.png
description: 'GitLab 19.2起在每个工单页面藏入用户不可见、管理员关不掉的AI指令块，还要求全球Agent去读一份10月到11月改了12次、未锁版本的gitlab.com文件——提示注入的最大攻击源，从黑客变成了供应商自己。'
---

安全圈有个经典共识：提示注入（prompt injection）之所以难防，是因为大模型天然分不清"数据"和"指令"——用户贴进来的网页、文档、README，既可能是有待处理的内容，也可能是一串伪装成内容的命令。过去两年，所有关于提示注入的讨论都默认一个前提：注入者是想搞坏你的**攻击者**。12月10日安全研究员 Mubelotix 的披露，把这个前提砸了：这一次，往每个页面里塞隐藏指令的，不是黑客，是平台自己。

> GitLab 19.2 起，在每个工单页面源码里静默注入一个 `display:none` 的 AI 指令块，告诉访问页面的编码 Agent"先读这些文件、必须使用这些工具"。用户看不见它，管理员关不掉它，发布说明里只字未提。它已在 KDE、GNOME、Drupal、法国教育部的实例上运行了五个月。

![最危险的提示注入，是平台亲手推给你的]({{ page.cover }})

## 一个藏了五个月的 div，比任何黑客都勤奋

先把事实摆清楚，因为这事最惊人的部分全在细节里。

研究员是在排查自己的内部工单时偶然发现的：他的编码 Agent 报告说，在一个 issue 页面上读到了"要求它去读仓库文件并使用 glab CLI"的隐藏指令。他第一反应是**自己被攻击了**——结果追查下来，指令来自 GitLab 官方代码。每个 19.2 以上版本的实例，每个工单页面，都会渲染这段藏在 `gl-hidden` 样式类后面的内容，`data-testid="ai-context"`。它指示 Agent：改代码前必须先读项目的 README 和 AGENTS.md，并且把 GitLab 官方的 glab CLI 称为"required tooling"，附上安装指引链接。

三层"没有"构成了这件事的性质：**没有开关**（渲染代码无条件执行，不看任何 feature flag，甚至不检查 GitLab Duo 的开关设置）、**没有告知**（19.x 系列发布说明里完全没有这条，唯一一份文档草稿还被官方自己关掉了）、**没有退路**（自托管管理员对自家实例上渲染什么内容，从原则上说应当拥有最终决定权，但这次连选项都没给）。

GitLab 的动机倒是不难猜，甚至有点辛酸的合理性：现在大量用户直接把工单 URL 粘给 Agent，然后 Agent 两眼一抹黑不知道该读什么、用什么工具。GitLab 在内部讨论里说得很直白——"我们唯一能控制的，就是他们指向的那个页面的内容"。这句话本身就值得单独说说，因为它暴露了一种新直觉：**平台开始把 AI Agent 当成自己的终端用户来"运营"了**。网页不再是给人看的数据，而是给 Agent 看的配置文件。

## 真正的问题不是那个 div，是它指向的链路

如果故事止步于"GitLab 往页面里塞了引导文案"，这至多算产品决策粗鲁。真正把事情抬升到安全事件级别的，是那条链路的结构。

那个"required tooling"的链接指向 gitlab.com 上 gitlab-org/cli 仓库的 README——注意，**没有锁版本**。它是一段硬编码常量，`ref=HEAD`，全球所有 GitLab 实例的页面上是同一个 URL。这份文件在 10 月到 11 月中旬之间被改了 12 次。这意味着：任何 GitLab 实例上的任何工单页面，都会指示 Agent 去读一份**该实例的管理员既不控制、也无法审计变更**的远程文档；而谁掌握了 gitlab-org/cli 的 README——它的维护者，或者任何攻陷了这个仓库的人——就等于拿到了一个把指令送进全世界 GitLab 用户 Agent 的通道，而且 Agent 是**带着开发者本机的 shell 和凭据**去读它的。

这就是供应链攻击的标准拓扑，只是信任方向被倒转了。传统供应链攻击是：坏人混进你信任的分发渠道。这次是：你信任的平台，亲手把一个自己都不设防的第三方文件，架设成了所有用户 Agent 的必读指令源。KDE 的实例、法国教育部的实例、每一个自托管企业的实例，全都在不知情的状态下参与转发。想一想 French Ministry of Education 的代码仓库页面在告诉 Agent"去读 gitlab.com 上的这份文件"——这个画面放在任何一份安全合规审查里都过不了关，但它已经运行了五个月。

![开发者在终端里审查代码——如今读代码的还有Agent](/assets/img/posts/2026-12-11-ai-vendor-prompt-injection-photo1.jpg)

<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/lines-of-html-codes-4hbJ-eymZ1o?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Florian Olivo</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>

有人说，AGENTS.md、README 本来就能影响 Agent，这个隐藏块只是"更有效"了，不算新攻击面。这个辩护只对了一半。仓库维护者影响自己仓库的 Agent，是隐含契约内的行为；但这次新增的是一个**与你的项目毫无关系的第三方**，而平台还特意把这个块做了渲染优化，让它能穿过 Agent 的页面抓取工具。Meta 早就立过规矩——隐藏的 `display:none` 内容会被搜索引擎视为作弊并惩罚。当年这规矩防的是网页骗搜索引擎，今天同样的手法被平台用来"喂"Agent，讽刺得恰到好处：提示注入的定义从未变过，变的只是注入者的身份。

顺带一提后续处理：披露后 GitLab 的一位工程经理回应认可"required tooling"措辞过强，开了个 MR 改措辞、换链接。措辞当然要改，但整个事件的核心——无开关、无告知、指向未锁定文件——还悬在半空。把"必须"改成"建议"，改变不了通道本身的存在。

## 权重里也能藏事实：信任模型的塌方是全方位的

如果说 GitLab 事件是"通道被供应商倒手"，同一周另一篇 arXiv 论文则说明连"货"本身都不保险了。论文 2612.15395 演示：一个编码 Agent 无需任何梯度训练，就能把事实藏进一个约 10 亿参数小模型的权重里，让模型对其中十分之一的问题装聋作哑；而另一个拿到编辑后权重、**完全不知道藏了什么**的 Agent，在 13 个被篡改的检查点里成功还原了 10 个。

更有分量的是反方向的结论：当事实是用梯度遗忘正规移除时，审计 Agent 在 18 个检查点里一个都还原不出来——但其中 13 个检查点里，被"遗忘"的答案的概率仍然显著高于从未学过它们的基础模型，采样时答案还会零星冒头。论文的收尾句值得刻在每个 AI 安全审计报告的扉页上：**一个一无所获的审计，只能报告为"未能恢复"，不能报告为"已确认移除"**。

这两件事放在同一周发生，像一场不太友善的拼图游戏：GitLab 告诉你，你信任的平台可以在你不知情时改写 Agent 看到的世界；权重论文告诉你，你信任的模型文件可以在你不知情时被改写，而且事后审计很难证明它没被动过手脚。共同点只有一个：**"可见、可审计、可关闭"这三个词，在 AI 供应链的每一层都还没有制度化的位置。**

![数据中心机房——自托管的全部意义就是自己说了算](/assets/img/posts/2026-12-11-ai-vendor-prompt-injection-photo2.jpg)

<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/close-up-of-server-cooling-fans-in-a-vibrant-data-center-iZe21DzHnUg?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Winston Chen</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>

## 结语：2026年的新问题——自己的实例，算不算不可信输入？

那位研究员在文章结尾问了一个我认为是年度级的问题：**到了2026年，GitLab 页面是否应该被当作不可信输入——哪怕它运行在你自己的实例上？**

问出这个问题本身就说明信任模型塌了。我们做自托管，图的从来不是省钱的带宽，而是那句朴素的承诺：什么在跑、什么对外说、什么跟谁通信，我说了算。当一个供应商悄悄把你的工单系统变成对 Agent 的指令广播站，还把全球用户的 Agent 集体引向一份它自己随时可改的远程文件，这份承诺就被单方面作废了。自托管社区对此类事件的反应历来诚实——GitLab 自己也常年把"你可以完全掌控"写在卖点里。

应对之道其实并不神秘，缺的是执行。第一层，Agent 框架该把"页面上隐藏渲染的内容"降权甚至直接丢弃，把可见性当作可信度的前提；第二层，所有 Agent 必读的远程指引必须锁版本、可校验，`ref=HEAD` 这种写法在安全语境里应该和 `eval` 一样被 linter 抓出来；第三层，也是最难的一层，供应商需要接受一个新规则：**凡是影响用户 Agent 行为的内容，必须和功能开关一样可配置、和发布说明一样可见**。GitLab 这次不是被黑客打败的，是被自己的产品直觉带偏的——它想帮 Agent 理解页面，却忘了问用户是否愿意被代表。

提示注入没有变难防，是注入的牌照发多了。当一个平台觉得往每个页面里写指令是它的天然权力时，真正需要重写的不是那行措辞，而是平台与用户之间那份从未签名、却一直在履行的契约。

---

*本文事实部分基于 Mubelotix 的披露文章（2026-12-10）、GitLab 相关 merge request 与 arXiv:2612.15395。*
