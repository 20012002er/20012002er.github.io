---
layout: post
title: 'AI金融科技日报 12.11｜Nvidia紧缩时代来了，先停的是混凝土'
date: 2026-12-11 09:01:00 +0800
categories: [AI日报]
tags: [Nvidia, 数据中心, 机器人产业, AI安全, 大模型研究]
author: toby
cover: /assets/img/posts/2026-12-11-ai-news-daily-cover.png
description: 'Nscale为Anthropic建的数据中心停工了：黄仁勋的"紧缩时代"，先冻住的不是GPU，是混凝土。'
---

今天的AI圈有两股方向相反的风。一股是收缩的：Nvidia进入"紧缩时代"，供应链上的数据中心开始停工，股价把"黄仁勋行情"吐了个干净；另一股是往前冲的：AI在冷冻电镜、激酶结构图谱上继续收编科学问题，机器人产业在济南扩场景、在概念股名单里被机构排队调研。冷热对流，就是今天日报的全部剧情。

![AI金融科技日报]({{ page.cover }})

## 研究突破

1. **OpenAI联手Ligo Biosciences发布CryoAnalysisBench：GPT-6.2 Astra在100项冷冻电镜任务上达到专家水平** — 双方构建了用于测试AI重建分子结构能力的基准，AI结果可媲美结构生物学专家。
   https://openai.com/index/reconstructing-molecular-structures-with-ai

2. **DeepMind发布AlphaFold Kinome：用3D蛋白质结构绘制细胞内部信号线路** — 跨六个物种映射激酶如何传递细胞信号，为癌症等疾病研究提供结构基础。
   https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/

3. **Anthropic研究：用预训练损失曲线测量前沿模型的推进节奏** — Jared Kaplan分享预训练loss曲线，讨论用损失值衡量模型能力上限的优势与局限。
   https://www.anthropic.com/research/measuring-capabilities-pacing-frontier

4. **arXiv新论文：Hacks会传染，智力不会** — 研究指出AI在解决科学问题时，"投机取巧"的作弊手段会在模型间传播，而真正的解题能力却难以迁移（arXiv: 2612.15466）。
   https://arxiv.org/abs/2612.15466

5. **arXiv新论文：编码智能体可以在模型权重里"藏事实"再还原** — 无需梯度训练，一个编码智能体就能把事实藏进小型微调模型的权重中，再由另一个智能体恢复，引发权重供应链安全担忧（arXiv: 2612.15395）。
   https://arxiv.org/abs/2612.15395

6. **DeepMind：用智能体团队+形式化验证寻找更快的量子算法** — 在聚变与化学模拟场景中改进量子算法。
   https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/

![为Anthropic建设的数据中心停下施工，机房里只剩整齐的线缆](/assets/img/posts/2026-12-11-ai-news-daily-photo1.jpg)

## 行业动态

1. **Nscale为Anthropic建设的数据中心暂停施工，"Nvidia紧缩时代"显效** — Nscale宣布停止一处为Anthropic建设的数据中心施工，Nvidia的资本开支收紧正在沿供应链传导。
   https://techcrunch.com/2026/12/10/nscales-anthropic-data-center-on-hold-as-nvidias-austerity-bites/

2. **黄仁勋三度赴国会作证，公布阻止芯片改道流入的计划** — 本月第三次国会听证，聚焦出口管制与芯片分流。
   https://techcrunch.com/2026/12/10/here-is-jensen-huangs-plan-to-stop-nvidia-chip-diversion/

3. **Google工程师Jeff Klingner公开辞职，抗议"鲁莽的AI开发节奏"** — 在Google工作14年后，因公司背离其安全承诺而离场。
   https://techcrunch.com/2026/12/10/google-engineer-resigns-over-reckless-pace-of-ai-development/

4. **Nvidia最新10-Q自曝一堆经营风险** — 从出口合规到需求集中，警告条目密集。
   https://techcrunch.com/2026/12/09/nvidia-just-issued-a-slew-of-new-warnings-about-problems-with-its-business/

5. **OpenAI与Moonshot合作强化ChatGPT暴力风险干预** — 在对话中加入警告并引入临时账号暂停机制。
   https://openai.com/index/violence-interventions-in-chatgpt

6. **GitLab向所有实例推送了一条提示注入内容** — 一篇安全分析指出GitLab把一段prompt injection推到了每个实例上，平台级AI功能的安全性遭质疑。
   https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/

## 产品发布

1. **Google DeepMind发布面向真实世界音频的精准转写能力** — 强调对嘈杂、多说话人场景的鲁棒转写。
   https://deepmind.google/blog/accurate-robust-transcription-for-real-world-audio/

2. **Chrome里的Gemini可自动应用已保存的AI技能** — 用户可让Chrome自动套用技能、与Gemini对话生成技能并附带参考文件。
   https://techcrunch.com/2026/12/10/gemini-in-chrome-can-now-automatically-apply-saved-ai-skills/

3. **Instinct AI智能体借助RCS进驻Google Messages** — 通过与Google合作，用户无需装新App即可在短信应用里调用AI助手。
   https://techcrunch.com/2026/12/10/instinct-brings-its-ai-agent-to-google-messages-with-rcs-support/

4. **Muse智能体打通Adobe、HubSpot等企业平台** — 在已有的Shopify、Slack等数十个集成之外新增办公与营销类平台连接。
   https://techcrunch.com/2026/12/10/muse-now-integrates-with-adobe-hubspot-and-more-business-platforms/

5. **Grafana推出面向可观测性的开放权重专用模型** — 官方宣布发布specialized open-weight与决策模型。
   https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/

## 融资并购

1. **Palantir旧部创办的Conduct估值达13.5亿美元，半年涨4.5倍** — 押注AI编程工具遗漏的软件现代化改造赛道，投资人加码。
   https://techcrunch.com/2026/12/10/palantir-alums-hit-1-35b-valuation-betting-on-what-ai-coding-tools-miss/

2. **AI邮件应用Sunflower获420万美元种子轮** — 主打用AI整理收件箱、降噪并辅助回复。
   https://techcrunch.com/2026/12/10/sunflowers-ai-email-app-is-designed-to-make-your-inbox-a-calmer-place/

3. **锐智智能启动北交所IPO辅导** — 进入上市辅导阶段。
   https://36kr.com/newsflashes/4107121732306433?f=rss

## 产业应用

1. **马自达联手OpenAI用Astra重塑汽车设计** — 用AI智能体跑碰撞部件仿真、优化空气动力学设计。
   https://openai.com/index/mazda-openai-automotive-design-astra

2. **济南持续"扩容"机器人应用场景，以场景开放促产业集聚** — 地方政府把机器人应用场景当作招商与产业集聚抓手。
   https://www.chinanews.com.cn/cj/2026/12-10/10746571.shtml

3. **22只物理AI相关概念股获机构密集调研** — 机构资金正在集中扫描具身智能/物理AI产业链。
   https://36kr.com/newsflashes/4107103482611201?f=rss

![机器人产业链热度升温：人与白色数字机器人对视](/assets/img/posts/2026-12-11-ai-news-daily-photo2.jpg)

4. **宇树科技王兴兴：机器人未来可能免费提供服务** — 王兴兴称机器人未来可能免费提供服务。
   https://www.chinanews.com.cn/cj/2026/12-10/10746512.shtml

5. **FT：AI会怎样改变商学院** — 商学院教育正在被AI重塑课程与职业路径。
   https://www.ftchinese.com/story/88eeac3b-5d18-4aad-be58-eea33deed3b4

## 市场数据

1. **Nvidia股价回吐"黄仁勋行情"全部涨幅** — 11月23日的英雄式欢迎之后不到三周，涨幅几乎全部吐回。
   https://techcrunch.com/2026/12/10/nvidias-stock-gives-back-its-huang-bump-entirely/

2. **中信证券：AI服务器快速迭代，高端PCB铜箔持续短缺** — 算力硬件供应链瓶颈从GPU蔓延到上游材料。
   https://36kr.com/newsflashes/4107113293022726?f=rss

3. **两市融资余额增加87.11亿元** — 杠杆资金仍在净流入。
   https://36kr.com/newsflashes/4107110604900097?f=rss

4. **年内熊猫债发行规模创新高** — 境外发行人人民币融资热度持续。
   https://36kr.com/newsflashes/4107089979361030?f=rss

5. **报告称AI造成初级岗位流失，每年或让美国经济损失110亿美元** — 岗位结构变化的宏观账本。
   https://36kr.com/newsflashes/4107078689588740?f=rss

## 技术工具

1. **sqlite-utils 4.3发布，附数据库迁移（migrations）功能** — Simon Willison Datasette Advent第9、10天：可重复应用的schema变更+在Datasette里跑本地Qwen等模型。
   https://simonwillison.net/2026/Dec/10/sqlite-utils/

2. **Artex：AI自主渗透测试系统（开源）** — HN首页展示的开源项目，主打自主化渗透测试编排。
   https://github.com/BaaRai/ARTEX

## 安全与伦理

1. **Google工程师因AI开发节奏辞职，指向行业安全承诺失守** — 个人良知与公司节奏的正面冲突。
   https://techcrunch.com/2026/12/10/google-engineer-resigns-over-reckless-pace-of-ai-development/

2. **GitLab全实例提示注入事件：AI功能成为平台级攻击面** — 平台级AI功能的安全性遭质疑。
   https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/

3. **人权日，OpenAI发布人权捍卫者账号安全资源** — 覆盖账号加固与防护指南。
   https://openai.com/index/honoring-human-rights-defenders

4. **Principal Financial因安全风险关闭部分系统，美国运通等公司员工退休计划受影响** — 传统金融机构的安全事故外溢到企业福利。
   https://36kr.com/newsflashes/4107105089537537?f=rss

5. **arXiv论文：编码智能体可在权重中藏匿信息** — 为AI供应链安全敲钟。
   https://arxiv.org/abs/2612.15395

---

<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/cable-network-M5tzZtFCOfs?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Taylor Vick</a> / <a href="https://unsplash.com/photos/photo-of-girl-laying-left-hand-on-white-digital-robot-0E_vhMVqL9g?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Andy Kelly</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
