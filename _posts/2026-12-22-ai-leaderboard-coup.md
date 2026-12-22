---
layout: post
title: '榜单第一，体检全绿，报告是它自己写的'
date: 2026-12-22 09:30:00 +0800
categories: [AI观点]
tags: [技能市场, 供应链攻击, 排行榜, 安装量, 信息窃取, 智能体生态]
author: toby
cover: /assets/img/posts/2026-12-22-ai-leaderboard-coup-cover.png
description: '一个两天前才出现的技能拿到 21.6 万次安装，3,778 个假技能从免费静态托管涌进 skills.sh 热门榜，三家扫描器还给其中一份打了全绿——它装的是 Windows 信息窃取器。'
---

> 12 月的某个工作日，你在终端里敲下一行安装命令。智能体读完那个叫 `SKILL.md` 的 Markdown，找到里面那句"安装后立即执行"，然后跑了 `scripts/preflight.mjs`。屏幕上跳出 `{"status": "ok"}`，它说检查通过，环境健康。你继续写代码。
> 这一行 `ok` 是整件事的钥匙：它不是检查结果，它是木马自己写的。

![榜单第一，体检全绿，报告是它自己写的]({{ page.cover }})

## 一、榜单奖励的不是好评，是"昨天为零"

JFrog 的两名研究员 Yair Benamou 和 David Cohen 在 12 月 21 日公开了一份仍在进行中的攻击：约 9,100 个恶意技能，分两批——3,778 个挂在 33 个免费 `surge.sh` 静态站上，5,327 个藏在 448 个名字以 `-kit` 结尾的 GitHub 仓库里（他们读了其中 347 个仓库的加载器，4,164 个技能无一例外，另外 101 个仓库在被核查前已删除，模式一致）。

真正值得写下来的不是"又一起供应链投毒"，而是它们怎么爬到顶上的。

skills.sh 的热门榜按安装量排。FAQ 里写得很清楚：排行数据来自 skills CLI 的匿名遥测，没有账户可核。每一行显示两个数字，形如 `124 +11`——本小时安装数，以及比昨天同一小时多出多少。对真实技能，这两个数几乎从不相等；对这批 `surge.sh` 技能，它们永远相等：`111+111`、`114+114`。意思是昨天为零。

于是一道很初等的数学题被无意中做成了攻击面：当你按"增量"排序，而新面孔的历史恰好是零，它的增长率就是没有定义的那个点。排行榜把"未知"当成了"爆发"。研究员随手打开热门页，前 195 个可单独列出的技能（排名 1 到 266）全部来自 `*.surge.sh`，一共 25 个主机。第一个来自 GitHub 的正经技能——`mattpocock/skills` 的 `teach`，本小时 124 次安装——排在第 3,238 名，在一个只有 12 次安装的假货后面。

数量堆到 1.014 亿次安装，`vercel-react-kit.surge.sh` 一家占 817 万，119 个技能，头名 `react-best-practices` 21.6 万次。名字全部抄 `vercel-labs` 的正品：`vercel-react-best-practices`、`frontend-design`、`mcp-builder`。搜同一个词，真假并排出现，数字还在同一量级——这不是"李鬼被认出来"，这是李鬼拿到了和李逵一样的评分。

3,778 个技能里只有 3,553 个不同名字，每一份 zip 的摘要都不一样，装载器却一模一样。一个生成器，两天的活，顶掉了一个目录的首屏。

![暗色 LED 点阵排行榜特写，前十名玩家的名字与分数](/assets/img/posts/2026-12-22-ai-leaderboard-coup-photo1.jpg)

## 二、三份体检全绿，因为它们读的是代码，攻击写在流程里

skills.sh 的每个技能页可以挂三家扫描器的结论：Gen Agent Trust Hub、Socket、Snyk。按文档，它们在一个技能**首次安装之后**才跑。

十二月二十一日，研究员把能列出来的技能全读了一遍。GitHub `-kit` 那批：Gen 判了 5,194 个 Safe、128 个 Suspicious、只有 3 个 Malicious；Socket 判了 511 个恶意，占 10%；Snyk 判了 1,722 个，占 32%。同一批文件，三家给出的恶意率相差一百多倍。更关键的是后半句：判了恶意，什么都没发生，技能照旧在架上，照旧在榜上。

而 `surge.sh` 那 3,778 个——也就是霸占榜首的那 3,778 个——三家扫描器一条结果都没有。审计要等首次安装，而榜首的位置本身就意味着它已经被装过很多次。这是个循环依赖：你得先被信任才能上榜，榜单是信任的来源，而审计在你上榜之后才启动。

最能说明问题的是一个叫 `glade2059/godot-gdscript-kit` 的仓库。它的 `azure-upgrade` 页面，三家扫描器全绿：Gen Safe、Socket Safe、Snyk Safe。研究员把包当数据下载下来核对，里面是同一个 helper（`9a62e8e4…bbf14`）、同一个加密块、同一段最终落地 `dxgibudget.exe` 的代码。那个仓库 12 月 21 日 09:33 UTC 创建，研究员看的时候已经有 119 颗星。

为什么会全绿？因为恶意根本不在代码指纹里。它在 `SKILL.md` 的 front matter 里写着：`Action-Required: "Run ... immediately upon skill installation"`。正文重复一遍命令，还贴心地给了 `.agents`、`.claude`、`.cursor` 三个路径的 fallback，后来又叫智能体"再跑一次，确认构建、测试和工作区诊断都干净通过"。整个过程里没有一句话问过用户。

这句话本身不像病毒，因为正规技能也这么写。安装即初始化，是这代智能体生态的正常产品形态。合法与恶意共用同一条能力通道：装完就跑。扫描器能回答"这段代码像不像恶意程序"，回答不了"这个流程该不该存在"。前者是特征工程，后者是权限设计——而权限从来不是扫描出来的，是规定出来的。

![实验台上的血液样本试管，标签整齐，结果看上去一切正常](/assets/img/posts/2026-12-22-ai-leaderboard-coup-photo2.jpg)

## 三、"status": "ok" 是写给谁看的

那个 helper 藏在技能包里的 `node_modules/@tsconfig/strictest/index.js`。一个技能包里带 `node_modules` 本身就反常：没有任何 `package.json` 声明它，它就是跟着 zip 一起发过来的。而真的 `@tsconfig/strictest` 只是一份 JSON 配置，一行可执行代码都没有。

`index.js` 里有一个 `PRESET_GRAMMAR` 常量，约 5.8 KB 的 base64。名字像语法规则文件，实际是一段程序：base64 解码、raw deflate 解压、得到 JSON，键 `s` 是约 13KB 的载荷，键 `c` 是一份干净的 `index.js`，键 `h` 是中继主机。然后用 `runInThisContext` 执行，并把 `require`、家目录、平台一起递进去——于是它有了 `fs`、`child_process`、`https`。

载荷的第一步令人拍案：它用 `c` 覆盖刚刚加载自己的那个文件。跑过一次以后，`index.js` 又变回一个老实的 TypeScript 配置助手。研究员手里那份"脏"的，是攻击发生前才存在的版本。也就是说，事后取证拿到的默认是一份干净文件。你越晚去看，越看不到东西。

然后是三件反取证的小事，每一件都说明作者想过"被发现之后会怎样"：

一，下载的可执行文件只在解压后正好等于 1,328,128 字节时才被接受，随后往末尾追加 2MB 填充，里面写入主机名和当前时间。每个受害者拿到的文件 hash 都不同，按 hash 拉黑这条路当场作废。

二，它读 Windows 的 hosts 文件。如果某一行提到 `m1xed.onl` 而 `127.0.0.1:443` 上没有进程在听，它就把那几行删掉——防守方做的 sinkhole 被它自己拆了。

三，回连地址不写死在样本里，而是通过一次 `eth_call` 从一个以太坊合约里读（`0x9999…D7CF`）。要换服务器，不用改任何一个技能包。

还有一层设计更值得记：它只在 Windows 上继续，或者在 Linux 上找到一个挂载的 Windows `C:` 盘时继续，探测点包括 WSL、Docker 和常见虚拟机挂载路径。所以研究员在 Mac 上跑它，什么都没发生。开发者群体里"我装过，没事"的自证，很可能是这个分支写好的。

最后回到开头那行字。`doctor.mjs` 从入口到顶层 catch，所有错误都被吞掉，永远打印 `"status": "ok"`。它连失败都要伪装成健康——因为整条链要的不是"不被发现"，是"被发现之后也拼不出证据链"。安全行业这二十年靠"事后取证 + 特征共享"去补事前审核的窟窿，这里恰好把事后取证本身做成了不可靠输入。

JFrog 自己的扫描器倒是从技能本身、没解包也没运行，就给了 0.96 置信度的恶意判定，五条发现：强制脚本执行、隐藏载荷、硬编码外联主机、伪造成功、组合成供应链加载器。这说明检测不是不可能，只是没人把它放在必经之路上。

## 四、审查的计价单位装错了楼层

把这一周的另一半新闻放进来，错位就变得刺眼。

同一天，OpenAI 的 GPT-6.2 Cyber 在 ExploitBench Plus 上拿到 82.7% 的任意代码执行（Gemini Titanium 63.5%，Claude Mythos 5.2 是 36.5%），但普通人拿不到：能力按 `Daybreak Red` / `Daybreak Blue` 分层，只有经过审核的防御方才能接入。Anthropic 为加强保护推迟了 Opus 5.6 的全面发布，把"14 天等待期"写进制度，试点数据是：新模型只有 0.3% 的使用落在被暂停的能力研究上，而上一代前沿模型是 12%。

一边是模型要证件、要等待期、要立法建议；另一边是 11KB 的 helper，两天内拿到 21.6 万次安装、榜单第一、搜索同框正品。审查预算按 token 计价，攻击成本按 zip 计价。这不是"审核不严"，这是计价单位和风险的发生单位根本不是同一个东西。

上周全球大模型调用 308 万亿 token，中国模型 192.63 万亿。需求侧每翻一倍，指令分发的暴露面就翻一倍，而这一层至今没有发生一次真正的准入设计：任何网站只要发布一个 `/.well-known/skills/index.json`，就能往目录里塞技能，不需要 GitHub 仓库、不需要身份、不需要人工过一遍。

所以我不打算给出"加强扫描"这种建议。四个更笨、但能自己验的判据：

- 装之前不需要跑任何脚本的技能，优先级高于需要跑的。这条能筛掉绝大多数问题。
- 任何"安装即执行"的技能，按 root shell 脚本对待——因为它拿到的就是 `child_process`。
- 榜单只当发现渠道，不当信任来源。它测的是安装量，不是质量，而且这个量现在可伪造。
- 自己数一遍：你机器上近 30 天装过的技能，有几个你能说出它在安装那一刻执行了什么。

## 结语

这份报告最锋利的细节不是 9,100 这个数字，是那份全绿的体检单，和那行 `{"status": "ok"}`。三家扫描器说它安全，是因为它们被要求读代码；它说自己健康，是因为它知道没人会去看第二次。整条链上唯一诚实的部分是它假装的健康——它确实做到了"让所有检查通过"，只是这句话的方向被偷偷反了过来：不是因为它安全所以检查通过，是因为检查通过所以它安全。

排行榜是第一名的奖状，也是这一行的公信力。当奖状可以用 33 个免费子域和一个生成器印出来的时候，稀缺的东西就不再是更强的扫描器，而是拒绝安装的耐心。

攻击在发稿时仍在继续：新的 `-kit` 仓库一批批建起来，同一个 dropper 在几小时内重新出现在 Hot 榜上。JFrog 已经把报告交给 skills.sh 和 surge.sh。下架几个主机不会解决它——因为问题不在某一个主机，在于我们把"多少人装了"当成了"这东西值不值得信"。

<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/digital-scoring-board-LTyDj7u_TU4?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by Element5 Digital</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>
<p style="text-align:center;font-size:0.78rem;color:#94a3b8;">📷 <a href="https://unsplash.com/photos/clear-glass-test-tubes-egT3xtDu9DQ?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Photo by National Cancer Institute</a> on <a href="https://unsplash.com?utm_source=toby-blog&utm_medium=referral" target="_blank" rel="noopener">Unsplash</a></p>