# Horizon 每日速递 - 2026-12-01

> 从 116 条内容中筛选出 15 条重要资讯。

---

**AI 应用与 Agent**
1. [Antigravity 配额撤回](#item-ai-apps-1) ⭐️ 6.0/10
2. [周进度条对照 Claude 配额](#item-ai-apps-2) ⭐️ 5.0/10
3. [Canva 双模型接入 MCP](#item-ai-apps-3) ⭐️ 5.0/10
4. [Meshy 桌面端生成可动 3D 模型](#item-ai-apps-4) ⭐️ 5.0/10

**科技新闻**
1. [CIRG 发布对 Anthropic 格密码研究结果的初步评估](#item-tech-news-1) ⭐️ 8.0/10
2. [Roc 发布 0.1.0，历时八年开发](#item-tech-news-2) ⭐️ 8.0/10
3. [Linux 内核隐藏的 TCP 限流源于 cgroup 内存回收](#item-tech-news-3) ⭐️ 8.0/10
4. [阿斯麦与台积电拟将 EUV 光掩模扩至 6×12 英寸](#item-tech-news-4) ⭐️ 8.0/10
5. [Nvdriver：洁净室开源 Rust Nvidia 内核驱动](#item-tech-news-5) ⭐️ 7.0/10
6. [Dario Amodei 发文讨论前沿 AI 发展节奏](#item-tech-news-6) ⭐️ 7.0/10
7. [微步在线永久下架 CyberStrikeAI](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic 限制新前沿模型 14 天内用于后续研发，推迟下一代预训练](#item-tech-news-8) ⭐️ 7.0/10
9. [中国管制部分先进腿式机器人出口](#item-tech-news-9) ⭐️ 7.0/10
10. [苹果签约多家新闻机构，Siri AI 可引用报道回答时事](#item-tech-news-10) ⭐️ 7.0/10
11. [Anthropic 格密码论文称新算法不构成实际威胁](#item-tech-news-11) ⭐️ 7.0/10

---

## AI 应用与 Agent

<a id="item-ai-apps-1"></a>
### [Antigravity 配额撤回](https://github.com/google-antigravity/antigravity-cli/issues/1890) ⭐️ 6.0/10

谷歌已撤回 Antigravity CLI 的一项配额改动：从 1.5.17 版起，用 \`agy acp --agent\` 运行自定义智能体时，每个 token 消耗的 Gemini 周配额和 5 小时配额是 1.5.16 版的 4 倍；默认智能体不受影响，版本说明也未提到这一变化。项目协作者 yaoshengzhe 在 GitHub 上说，该改动原本用于打击滥用，内部数据分析显示它对用户能完成的工作影响有限，但团队认为“数据分析不能替代用户反馈”，因此撤回并另寻遏制滥用的办法。用户不需要更新，也不用为这次回滚改配置或回退版本。

telegram · zaihuapd · 11月30日 16:45

**「怎么处理」** 先确认你的用法是否走 \`agy acp --agent\`：只有自定义智能体会受影响，默认智能体不用管。受影响的话保持当前安装即可，不需要为了这次配额变化升级或降级版本，也不需要改配置。

**「成本与上限」** 按照在 GitHub issue 中提交该问题的用户实测，使用默认智能体时，每消耗 1 个「周配额百分点」，约等于 6.00 美元的 API 等价用量；而 1.5.17 版的自定义智能体在同样 token 量下只对应 1.50 美元，两者相差 4.00 倍，并且周配额与 5 小时配额这两个窗口都适用；这是第三方测量，并非官方定价。默认智能体的配额比例不受该改动影响，撤回后自定义智能体恢复为 1.5.16 的计费比例，用户无需更新，也无需回滚。谷歌未说明用什么方案替代原有的滥用防控；后续是否以其他形式恢复倍率，目前没有信息。

**「实际反馈」** 目前只有项目协作者在 issue 里的说明，没有第三方实测或用户评论；团队称内部数据分析显示 4 倍配额对用户实际能完成的工作影响有限，但同时承认数据不能替代用户反馈。

**「关注点」** 这次没有新模型或新能力，只是把 1.5.17 中未写进版本说明的 4 倍配额改动撤回；用自定义智能体的人现在不需要做版本操作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google-antigravity/antigravity-cli/issues/1890">[Bug]: agy acp --agent consumes 4x Gemini...</a></li>
<li><a href="https://aiweekly.co/alerts/google-antigravity-clis-4x-custom-agent-quota-is-intentional">Google: Antigravity CLI&#x27;s 4x custom-agent quota is ...</a></li>
<li><a href="https://dev.to/frankchu/4x-quota-for-custom-agents-google-calls-it-intentional-3804">4x quota for custom agents: Google calls it intentional</a></li>

</ul>
</details>

**标签**: `#成本优化`, `#工具实测`, `#模型发布`

---

<a id="item-ai-apps-2"></a>
### [周进度条对照 Claude 配额](https://simonwillison.net/2026/Nov/30/week-progress/) ⭐️ 5.0/10

Simon Willison 发布了一个网页小工具 Week Progress（tools.simonwillison.net/week-progress），把「本周已过去多少百分比」画成一条进度条，用来和 Claude Code 里显示的订阅配额百分比对照。背景是他的 Anthropic 订阅额度每周三上午 11 点重置，而 Claude Code 只报百分比、不报剩余量：他写这篇时是周一 14:30、额度已用 72%。页面截图显示周进度 73.52%、剩余 1 天 20 小时 29 分，周期为 11 月 25 日（周三）11:00 到 12 月 2 日（周三）11:00。这只是一个纯展示页面，不读取也不校验你的实际用量，任何有订阅的人打开链接就能用。

rss · Simon Willison · 11月30日 19:57

**「怎么上手」** 直接打开 tools.simonwillison.net/week-progress，页面上四条信息（剩余时间、已过时间、周期起点、周期终点）加上一条渐变进度条，然后把进度条百分比和 Claude Code 里显示的额度百分比放在一起看。文章没有给出源码、参数或配置项，从截图看周期是按作者自己的「周三 11:00 重置」固定计算的，页面上看不到改成其他重置时间的入口，所以对你的实际价值主要是这套对照方法本身。

**「成本与天花板」** 这个工具本身是一个公开网页，免费打开，不需要安装，也不需要 API key。成本完全来自 Claude 订阅本身的额度消耗，而这个工具本身并不产生任何费用。它真正要解决的问题在于额度信息很不透明：Claude Code 只显示已用百分比，不告诉你还剩多少 token，也不明确标出重置时刻。作者说自己的 Anthropic 订阅每周三上午 11 点重置，写稿时是周一下午 2:30，已用掉 72% 的额度，对照页面显示的一周已过 73.52%，两者大致齐平。第三方报道提到，Anthropic 在 2025 年 7 月曾未告知用户就收紧 Claude Code 的使用限制，包括部分 Max 订阅用户；额度消耗取决于对话长度与复杂度、使用的功能、所选模型以及 effort 等级。因此，拿“周进度百分比”对照“额度百分比”只能算粗略参照，不能用来预判某一天的重任务会不会提前触发限额。

**「真实反馈」** 目前只有作者本人的使用场景（对照自己的 Anthropic 订阅额度），没有任何第三方实测或评论，也没有数据说明这种时间对照是否能帮他省下额度。

**「为什么现在看」** 这不是新能力，只是把「时间过了多少」和「配额用了多少」两个百分比并排摆出来；值得注意的点在于，按百分比计费的订阅（Claude Code 这类）天然缺少时间基准，用户得自己补上这一层。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.itechguides.com/anthropic-tightens-usage-limits-for-claude-code-without-telling-users/">Anthropic tightens usage limits for Claude Code without telling users</a></li>
<li><a href="https://team-brain.com/blog/what-to-do-when-you-hit-claude-usage-limits">What to do when you hit your Claude usage limit · Team Brain</a></li>

</ul>
</details>

**标签**: `#工具实测`, `#工作流`, `#成本优化`

---

<a id="item-ai-apps-3"></a>
### [Canva 双模型接入 MCP](https://latent.space/p/canva/) ⭐️ 5.0/10

Canva 已发布两个图像相关模型：Craft 负责图像生成与编辑，从零训练，通过 Canva AI 的 Dream Lab 全球可用；Brush 负责设计中的文字、版式与元素编辑，基于未披露的开源权重模型，目前在 Canva AI 的 Pro 档提供，官方称将扩大范围。Canva 同时把 MCP 转为正式可用，并称通过 MCP/API 可调用的功能与面向用户的产品一致；视频生成则通过 MCP 接入字节跳动 Seedance 2.5，而不是自研视频模型。DesignArena 给 Craft 标出的成本是每图 3 美分，低于 OpenAI 领先图像模型的 0.053 美元/图，但 Craft 的排名已从发布时的第 4 降至第 12。

rss · Latent Space · 11月30日 15:00

**「怎么用」** 在 Canva AI 中打开 Dream Lab 即可用 Craft 生成图像；要用 Brush 做文字、版式与元素编辑，需要 Canva Pro 订阅。开发者侧可通过 Canva MCP 或预览版 Image generation API 接入，官方称能力与产品端一致；文中没有给出鉴权、配额和调用示例，接入前需自行确认。

**「成本与限制」** DesignArena 标注 Craft 为 3 美分/图，低于 OpenAI 领先图像模型的 0.053 美元/图和 Microsoft MAI-Image-2.7 的 0.035 美元/图；Brush 目前包含在 Canva Pro 档。Canva 未披露 MCP/API 的速率限制、免费额度或并发上限。

**「真实反馈」** 没有可用的社区评论；本文作者自述今年已把大部分平面设计工作迁到 Claude Design，其余用 GIMP 和 Shottr，较长时间没有打开 Canva。这是单一作者的使用体验，不是第三方实测数据。

**「为什么现在」** 现在值得关注的是 Canva 把自研图像模型 Craft、设计编辑模型 Brush 与正式可用的 MCP 串成产品链路，但 Craft 在 DesignArena 从第 4 滑到第 12，说明这次更新更像补齐入口而非建立模型优势。

**标签**: `#模型发布`, `#成本优化`, `#能力边界`, `#协议标准`

---

<a id="item-ai-apps-4"></a>
### [Meshy 桌面端生成可动 3D 模型](https://thenextweb.com/news/meshy-agent-desktop-app-3d-printing-moving-parts) ⭐️ 5.0/10

Meshy 已在 Mac 上以开放测试（open beta）形式发布桌面应用，其内置 AI agent 接收一句简短描述后，在 Blender 中编写代码生成带齿轮、关节等活动部件的 3D 模型，并把打印任务准备到用户本机的 slicer 中，形成「一句话 → 可动模型 → 切片待打」的完整流程。报道给出的示例是鹈鹕骑车这类带活动结构的玩具模型。该报道是摘要式新闻，未披露应用版本号、生成耗时、订阅或 API 价格、打印成功率，也没有失败案例或可复现的生成记录；「活动部件」这一能力目前只有厂商侧的描述，没有第三方实测佐证。

rss · The Next Web · 11月30日 17:43

**「上手路径」** 入口是 Meshy 的 Mac 桌面应用（开放测试版），不是网页端，需要 macOS 环境。用户输入一句描述后交给 agent，由它在 Blender 里写代码搭出齿轮与关节结构，再调用本机已安装的切片软件完成打印准备。报道没有说明是否需要在机器上预装 Blender、agent 与 slicer 之间如何传递参数，也没有说明是否兼容 Cura、PrusaSlicer、Bambu Studio 等具体切片器，这些要在装好后自行确认。

**「为什么现在看」** 新增的是「活动部件 + 自动切片准备」这一环，而不是又生成一个静态网格模型；但支撑它值得关注的信息目前只有一条媒体摘要，缺耗时、成本和成功率数据，实际可用性需要自己跑一遍才算数。

**标签**: `#工具实测`, `#工作流`, `#能力边界`, `#Agent框架`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [CIRG 发布对 Anthropic 格密码研究结果的初步评估](https://cirg.org/statements/1/?dedupe) ⭐️ 8.0/10

CIRG 发布了针对 Anthropic 格密码研究结果的初步评估，面向后量子密码标准化和部署社区，将其严重性描述为低于早期传言，而非已确认的范式转变。评估引发了对后量子密码方案多样性和 NIST 标准化优先级的讨论；给定材料没有披露该研究的具体算法、参数或受影响系统，因此影响范围仍不明确。

hackernews · nwcs · 11月30日 22:55 · [社区讨论](https://news.ycombinator.com/item?id=50707834)

**「背景」** CIRG（Cryptography Incident Review Group）是 2026 年 11 月 28—29 日上线的新组织，自称由密码学家组成，目标是审查并协助应对密码分析进展；它表示独立于包括 Anthropic 在内的前沿实验室，且尚未宣布任何具体的密码事件。Anthropic 的发现涉及结构化与非结构化两类格，而格问题的困难性是后量子公钥密码的主要安全基础之一，因此这次评估直接牵涉后量子密码方案的设计多样性。

**「影响」** 对后量子密码部署者而言，最直接的影响在标准化路线：评论中提出的“优先标准化更多样化的公钥密码系统”若被 NIST 采纳，会增加可选方案，但在新标准落地前，TLS 等协议的后量子选项仍然有限。

**「社区讨论」** 有评论者认为结果没有最初传闻那么可怕，但也有人质疑为何需要动员 21 位密码学家并成立事件响应小组；另有评论强调 TLS 的后量子选项不足，主张 NIST 优先标准化基于不同设计的更多公钥密码系统。这些是社区观点，评估本身的具体技术结论未在给定材料中展开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cirg.org/statements/1/">Initial Assessment of Anthropic ’s Findings on Lattice ... — CIRG</a></li>
<li><a href="https://www.zerohedge.com/ai/cryptographys-biggest-names-assemble-code-break-response-team-cryptic-anthropic-post-sparks">Cryptography &#x27;s Biggest Names Assemble Code-Break... | ZeroHedge</a></li>
<li><a href="https://www.tradingview.com/news/cryptobriefing:9b554f4e0094b:0-anthropic-engineer-s-cryptography-review-group-rattles-crypto-nerves/">Anthropic engineer&#x27;s cryptography review... — TradingView News</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#post-quantum cryptography`, `#lattice cryptography`, `#security`, `#NIST standards`

---

<a id="item-tech-news-2"></a>
### [Roc 发布 0.1.0，历时八年开发](https://rtfeldman.com/roc-0.1.0) ⭐️ 8.0/10

Roc 发布了 0.1.0 版本，距项目开始开发已有八年。这是一门以函数式编程为核心的语言，社区反馈集中在编译速度、热重载带来的开发体验以及错误处理模型上。由于没有提供发布说明原文，0.1.0 的具体变更、支持平台和稳定性承诺尚不明确。

hackernews · DrDeadCrash · 11月30日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=50698834)

**「背景」** Roc 是一门强调速度、友好性和安全性的编程语言。项目方表示，经过八年开发，0.1.0 是 Roc 的第一个带编号的发布版本；在此之前，该项目一直没有发布过编号版本。

**「影响」** 已有开发者报告将 Roc 用于实际项目：有人基于它构建了全栈 Web 框架 Joy，另有剧本写作软件 Bliss Writer 的开发者称 Roc“考虑周全”，无需刻意调优就能获得较快的运行速度。对考虑采用的团队而言，这些是早期可用性的信号，但公开材料没有给出兼容性或生产环境支持承诺，仍需自行验证。

**「社区讨论」** 多名使用者称赞其编译速度、热重载和错误处理；一位评论者具体指出，Roc 的错误值是被传播错误的联合类型，因此可以只处理想处理的错误、其余向上游传递，而不像其他类型化语言那样必须处理全部错误或把它们映射成单一类型。也有评论者对语言早期阶段持保留态度，表示不确定能否用它编写 Web 服务器或 GUI 应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://rtfeldman.com/roc-0.1.0">Roc version 0.1.0, eight years in the making - rtfeldman.com</a></li>
<li><a href="https://explorineer.com/en/trends/roc-version-0-1-0-eight-years-in-the-making--349205">Roc version 0.1.0, eight years in the making · Explorineer</a></li>

</ul>
</details>

**标签**: `#Roc`, `#programming languages`, `#functional programming`, `#language release`, `#error handling`

---

<a id="item-tech-news-3"></a>
### [Linux 内核隐藏的 TCP 限流源于 cgroup 内存回收](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) ⭐️ 8.0/10

这篇文章追查 Linux 内核中不易察觉的 TCP 限流，定位到 cgroup 内存回收与 socket 记账的交互：回收扫描约 2MB 页面后按释放比例判断内存压力，若释放不足约 40%，该 cgroup 内所有 socket 会被限流一秒。文章结合 nginx 的生产调试背景展开，社区讨论补充了 \`cgroup.memory=nosocket\` 启动参数等规避手段，并提醒该参数会让 socket 内存不再计入 cgroup 限额。由于缺少独立复现和内核版本信息，具体触发条件仍需按实际内核与 cgroup 配置验证。

hackernews · josefinaspidlen · 11月30日 13:15 · [社区讨论](https://news.ycombinator.com/item?id=50699391)

**「背景：cgroup 与 TCP 内存压力」** 这项排查涉及 cgroup v2 的内存控制器：它按 cgroup 记录内存用量并执行回收，而 Linux 的 TCP 内存压力检查会参考套接字所属 cgroup 的回收结果。内核文档同时指出，内存页最终记到哪个 cgroup 并不总是确定，长期看可能落到余量更充足的组，因此判断限速来源要结合具体 cgroup 配置。

**「对运维的实际影响」** 对把 nginx 等服务交给 systemd 或容器运行时托管在独立 memory cgroup 中的团队，这意味着节流会在整机仍有大量空闲内存时发生：只要内核在约 2MB 页面扫描中回收比例低于约 40%，该 cgroup 内所有 socket 就会被限流 1 秒，因此排查时不能只看宿主机 free 内存，而应检查各 cgroup 的 memory.stat 与内存压力指标并做复现压测。评论中提到的规避手段是启动参数 cgroup.memory=nosocket，让 socket 缓冲区内存不再计入 cgroup 限额；这一做法来自社区讨论而非文章结论，其代价是这部分内存随之脱离该 cgroup 的限制。

**「社区讨论」** 有评论者认为，这类把网络概念落到 Linux 实现细节的调试文章很有价值；也有人质疑内存压力判定为何不参考机器空闲内存，并指出当前可用规避方式是启动参数 \`cgroup.memory=nosocket\`，代价是 socket 内存不再计入 cgroup 限额。另有评论提醒，cgroup 内存控制器还会把文件系统缓存和 tmpfs 计入用量，可能让限额在应用真正泄漏前就影响性能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html">Control Group v2 — The Linux Kernel documentation</a></li>
<li><a href="https://daily.dev/posts/uncovering-hidden-tcp-throttling-in-the-linux-kernel-ppabkwjje">Uncovering Hidden TCP Throttling in the Linux Kernel</a></li>
<li><a href="https://kernel-internals.org/mm/memcg/">Memory Cgroups - Linux Kernel Internals</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#TCP`, `#cgroups`, `#network debugging`, `#nginx`

---

<a id="item-tech-news-4"></a>
### [阿斯麦与台积电拟将 EUV 光掩模扩至 6×12 英寸](https://cn.nikkei.com/industry/itelectric-appliance/64910-2026-11-30-11-13-41.html) ⭐️ 8.0/10

阿斯麦与台积电正推动将 EUV 光刻所用的光掩模从 6 英寸见方扩大至 6 英寸×12 英寸，这将是该规格 30 多年来的首次更新，目标用于 2 纳米之后的制程。双方计划在 2031 年前建成大型光掩模试制线，并在 2033 年前实现新型曝光设备的实用化。按尺寸简单推算，曝光工序的生产效率有望达到原来的 2 倍，但这是尚未实现的规划目标，距离量产应用仍有数年时间。

telegram · zaihuapd · 11月30日 06:42

**「背景：High-NA EUV 视场缩小催生大尺寸掩模」** 背景在于下一代高数值孔径（High-NA）EUV 将单次曝光视场缩小至 26×33 毫米，约为现行 0.33-NA 全视场的一半，芯片图形因此需要靠拼接曝光完成。据 VLSI Research 报道，ASML 与台积电已于 2026 年 9 月 7 日、即 SPIE BACUS 会议前发起 12 英寸光掩模倡议，目的正是以更大掩模恢复视场尺寸。

**「影响」** 对掩模版制造商和设备供应商而言，6×12 英寸规格意味着现有面向 6 英寸见方掩模的制造、检测与搬运工具需要重新配套，相关投入要赶在 2031 年前试制线之前到位。对台积电等晶圆厂，曝光效率按尺寸推算翻倍的收益则要等到 2033 年前新曝光设备实用化后才能兑现，过渡期内 6 英寸规格仍是量产基础。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.vlsi.kr/en/high-na-euv-12-inch-photomask-mask-field-stitching-en/">High-NA EUV 12 - Inch Photomask : Field and Stitching Bottleneck</a></li>
<li><a href="https://www.neoteo.com/en/intel-reports-more-than-1-million-high-na-wafers-but-stitching-remains-the-hurdle-2">Intel’s High-NA wafer milestone explained | NeoTeo</a></li>
<li><a href="https://www.vlsi.kr/en/high-na-euv-12-inch-photomask-mask-field-stitching-en/">High - NA EUV 12-Inch Photomask: Field and Stitching Bottleneck</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/semiconductors/intel-surpasses-one-million-high-na-euv-wafers-processed-outpaces-the-rest-of-the-industry-combined-company-also-trailblazing-giant-6-12-photomasks-to-speed-production-and-lower-costs1">Intel surpasses one million High - NA EUV wafers... | Tom&#x27;s Hardware</a></li>

</ul>
</details>

**标签**: `#EUV lithography`, `#semiconductors`, `#ASML`, `#TSMC`, `#photomask`

---

<a id="item-tech-news-5"></a>
### [Nvdriver：洁净室开源 Rust Nvidia 内核驱动](https://github.com/QuixiAI/nvdriver) ⭐️ 7.0/10

GitHub 上的 Nvdriver 项目是一个洁净室（clean-room）、开源的 Rust Linux 内核驱动，面向 Nvidia GPU。现有材料没有说明它支持哪些 GPU 型号、实现了哪些功能、性能如何，或是否已达到生产可用程度。该项目在 Hacker News 上引发讨论并受到关注，但讨论本身不能验证其成熟度。

hackernews · rreyes1979 · 11月30日 12:24 · [社区讨论](https://news.ycombinator.com/item?id=50698903)

**「背景」** Nvdriver 的目标不是另起一套接口，而是以 clean-room 方式用 no\_std Rust 重建 NVIDIA 580.178.04 的 Linux 内核驱动（nvidia\_rs.ko），并声称要与未修改的 libcuda.so.580.178.04、nvidia-smi、PyTorch/cuDNN/NCCL 等用户态栈以及 nvidia-uvm.ko 等配套模块保持行为、寄存器和 ABI 一致。项目还列出 43 块 GPU 的测试矩阵、VFIO 测试路径和 GSP-RM 钩子，但这些属于项目自述，实际成熟度尚待验证。

**「影响」** 对于关注 Nvidia GPU 开源驱动的 Linux 开发者，这个项目目前更像一个待评估的代码库；在缺少受支持硬件列表、功能覆盖和构建说明的情况下，无法判断它能否实际替代 Nvidia 的官方开源内核模块。

**「社区讨论」** 评论中，有曾参与 GPU 驱动开发的用户质疑洁净室方式能否复现大量未公开的底层控制设置；也有用户直接询问该项目与 Nvidia 的 open-gpu-kernel-modules 有何区别。另有用户以多卡 GV100 的使用限制为例表达兴趣，并有人认为大模型适合这类可度量的一致性攻坚任务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/QuixiAI/nvdriver/tree/master">GitHub - QuixiAI/nvdriver</a></li>
<li><a href="https://explainx.ai/blog/quixiai-nvdriver-clean-room-rust-nvidia-linux-kernel-driver-2026">Nvdriver: QuixiAI&#x27;s Clean-Room Rust Nvidia Linux GPU Driver ...</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#Rust`, `#Linux kernel`, `#open-source drivers`, `#GPU drivers`

---

<a id="item-tech-news-6"></a>
### [Dario Amodei 发文讨论前沿 AI 发展节奏](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 7.0/10

Dario Amodei 于 2026 年 11 月 30 日在个人网站发表《We Must Pace the Frontier, Part 2》，围绕前沿 AI 开发是否应主动放慢、以及实验室在竞争压力下能否维持这种节奏展开讨论。所给条目没有文章正文，因此目前只能确认这是一篇政策与行业评论，而非新模型、新工具或已生效的行业承诺；具体主张和适用对象无法核实。Hacker News 上的讨论随即集中在竞争是否会迫使实验室继续加速，以及非头部公司是否会接受任何形式的“定速”。

hackernews · denysvitali · 11月30日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=50699609)

**「背景：此前的「放慢前沿」主张」** 这篇《We Must Pace the Frontier, Part 2》是 Dario Amodei 同名文章的续篇。LessWrong 上的转载页面显示，他在前一篇中主张「必须放慢提升 AI 模型能力的速度」，并称进展仍会显得很快，关键是要善用由此争取到的时间。据《卫报》报道，这位 Anthropic 首席执行官在 9 月公开呼吁为 AI 发展减速，警告若放任不管，AI「可能超出我们理解和控制它的能力」；第二篇即在这一立场上继续展开。

**「社区讨论」** 评论中的主要分歧是其他实验室是否有动机跟随头部公司放缓：tensor 认为非 Anthropic/OpenAI 的实验室不会同意，并希望美国以外的实验室继续加速；kylecazar 则称过去“暂停/定速”宣布后很快又出现新模型，显示竞争使自愿放缓难以可信。CoolestBeans 质疑究竟是谁在设定前沿节奏，losvedir 对生存风险叙事表示怀疑，nickandbro 则担心若相关说法成立，自训模型的小型 AI 创业公司会受重创。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/sep/12/we-must-slow-the-pace-ceo-of-anthropic-calls-for-an-ai-slowdown">‘ We must slow the pace ’: CEO of Anthropic calls for an AI slowdown</a></li>
<li><a href="https://www.greaterwrong.com/posts/iWPDPWAPCGiSMiFA2/we-must-pace-the-frontier">We Must Pace The Frontier - LessWrong 2 .0 viewer</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#frontier AI`, `#Anthropic`, `#AI safety`, `#industry competition`

---

<a id="item-tech-news-7"></a>
### [微步在线永久下架 CyberStrikeAI](https://thehackernews.com/2026/11/threatbook-kills-open-source-version-of.html) ⭐️ 7.0/10

微步在线（ThreatBook）已永久下架其开源 AI 渗透测试平台 CyberStrikeAI，相关项目也从 GitHub 等开源社区移除。该公司今年 9 月底刚完成对该平台的收购，称下架原因是威胁行为者滥用该工具实施自动化攻击，并警告用户不要轻信外部分支版本的安全性与可靠性。下架前，项目在 GitHub 上有超过 1300 个分支和 7400 个星标，目前仍有独立分支可以访问。Infrawatch 报告称，CyberStrikeAI 占其追踪的 AI 攻击框架检测量的 19.7%，仅次于 ARTEX 的 51.4%；Shadowserver 基金会统计，截至 11 月 29 日全球暴露的 AI 攻击框架实例为 3805 个，低于 11 月 23 日的 4262 个。

telegram · zaihuapd · 11月30日 13:44

**「背景」** CyberStrikeAI 并非首个因滥用而被撤下的开源 AI 攻击框架。Horizon 11 月 27 日的日报曾报道，另一款开源 AI 工具 Artex 被用于包括针对美国情报机构在内的攻击，开发者随后将其从 GitHub 删除；在 Infrawatch 的统计中，Artex 也是检测占比高于 CyberStrikeAI 的主要框架。微步在线的新闻稿称，CyberStrikeAI 于 2025 年底发布，公网扫描数据显示全球有数千个实例在用。

**「影响」** 对依赖该平台的开发者和安全团队而言，官方仓库与更新渠道已消失，继续使用只能依赖第三方分支，无法获得微步在线的安全背书；选用这些分支前需要自行审查代码来源和更新状态。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.forbes.com/sites/the-wiretap/2026/11/25/us-government-under-ai-cyberattack">2026-11-27 — 中情局等美国情报机构遭 AI 辅助攻击，涉开源工具 Artex</a></li>
<li><a href="https://threatbook.io/press-releases/threatbook-discontinues-cyberstrikeai-open-source-version">ThreatBook Discontinues CyberStrikeAI (Open Source Version)</a></li>

</ul>
</details>

**标签**: `#open-source`, `#AI security`, `#cybersecurity`, `#threat intelligence`, `#GitHub`

---

<a id="item-tech-news-8"></a>
### [Anthropic 限制新前沿模型 14 天内用于后续研发，推迟下一代预训练](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 7.0/10

据一则转述达里奥·阿莫迪博客文章的 Telegram 消息，Anthropic 将对新前沿模型设置“限速”：每训练出推进前沿的模型后，头 14 天内不会把它用于开发后续模型的研究，以限制递归自我改进。公司还把下一代模型的预训练从 11 月推迟到 1 月，至少延后六周，用于加强安全防护；阿莫迪称这不是因为发生了安全事件，而是主动提高标准，若到 1 月进展不理想还会继续推迟。该消息同时称 Anthropic 推迟了一款前沿模型的全面内部部署，并近期暂停新前沿模型的公开发布；但二手摘要未给出模型名称、具体防护措施或原始论证。

telegram · zaihuapd · 11月30日 15:15

**「背景」** 递归自我改进指 AI 在提升自身能力后，再用这些能力继续增强自己，是 AI 安全讨论中一个具体的风险场景。Anthropic 对前沿模型设置的 14 天隔离期，就是要在新模型与后续模型研发之间加入一段缓冲，降低这一自我强化循环的速度。

**「对开发者的直接影响」** 对依赖 Anthropic 模型的企业与开发者来说，短期内拿不到新的前沿模型：公司不仅把下一代模型预训练从 11 月推到 1 月，还暂停了新前沿模型的公开发布，并推迟了一款前沿模型的全面内部部署。阿莫迪明确表示，若到 1 月安全进展仍不理想会继续推迟，因此外部团队不宜把 1 月当作确定的上线时间。据 madrobot 报道，Anthropic 还把 100 多名员工转往安全相关工作，这可能进一步拉长相关工作的排期。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">Dario Amodei — We Must Pace the Frontier , Part 2</a></li>
<li><a href="https://madrobot.blog/2026/11/30/anthropic-delays-next-model-amodei-pace-frontier/">Anthropic delays training its next AI model six weeks for safety</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#Anthropic`, `#frontier models`, `#recursive self-improvement`, `#model training policy`

---

<a id="item-tech-news-9"></a>
### [中国管制部分先进腿式机器人出口](https://www.news.cn/fortune/20261130/b5e6ada4ad54476bb917581e872cefb8/c.html) ⭐️ 7.0/10

中国商务部 11 月 30 日宣布，以维护国家安全为由，对部分先进腿式机器人及相关零部件和软件实施出口管制。新规限制可用于侦察、排爆等军事用途的产品，以及具有军民两用特性的产品。按照新规，出口商向海外销售这类产品前需要申请许可证。

telegram · zaihuapd · 11月30日 15:45

**「背景」** 腿式机器人是以四足或双足行走、可搭载摄像头与传感器进入复杂地形的移动平台，因此同一类产品既能用于巡检、救援等民用场景，也可能被用于侦察、排爆等军事任务。出口管制中的“许可证”制度正是针对这种军民两用属性：出口商在对海外销售受限物项前须先向主管部门申请许可，获批后方可出货。

**「企业影响」** 涉及相关产品的出口企业需在海外销售前取得许可证，并按后续公布的受控物项范围和许可条件进行合规判断；目前公开信息尚未给出具体清单、许可标准或生效时间。

**标签**: `#legged robots`, `#export controls`, `#robotics policy`, `#dual-use technology`, `#supply chain`

---

<a id="item-tech-news-10"></a>
### [苹果签约多家新闻机构，Siri AI 可引用报道回答时事](https://www.macrumors.com/2026/11/30/news-deals-to-improve-siri-ai/) ⭐️ 7.0/10

据 MacRumors 报道，苹果于 11 月 30 日宣布与美联社、BBC、CNN、《卫报》等新闻机构达成商业协议，Siri AI 将可参考这些机构的过往报道和突发新闻来回答时事问题，并在答案中附上原文链接。合作方还包括澳大利亚广播公司、韩国《朝鲜日报》和加拿大《环球邮报》。苹果表示，随着 Siri AI 向更多用户开放，计划增加合作媒体，包括地区性新闻机构。目前披露的信息未涉及协议金额、具体上线时间或 Siri AI 的开放范围。

telegram · zaihuapd · 11月30日 16:15

**「背景」** 让 AI 助手回答时事问题，关键在于需要持续更新、可引用的新闻内容，而这类内容受版权保护，通常须通过商业授权取得。此次报道给出的是具体的合作媒体名单和使用方式，即引用其报道并附上原文链接，但未提及协议金额、期限或分成安排。

**「对用户与出版商的直接影响」** 用户在 Siri AI 中询问时事时，得到的回答将引用上述机构的报道并附上原文链接，可据此核对原始来源。不过该能力随 Siri AI 的分阶段推送逐步开放，首批名单之外的媒体（尤其是区域性新闻机构）暂时不会出现在引用中，苹果仅表示后续会扩大合作范围；协议的具体条款与财务安排均未披露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.macrumors.com/2026/11/30/news-deals-to-improve-siri-ai/">Apple Announces News Publisher Deals to Improve Siri AI Answers</a></li>
<li><a href="https://www.apple.com/newsroom/2026/11/apple-partnerships-expand-access-to-news-content-in-siri-ai-responses/">Apple partnerships expand access to news content in Siri AI ... - Apple</a></li>

</ul>
</details>

**标签**: `#Apple`, `#Siri`, `#AI assistants`, `#news licensing`, `#media partnerships`

---

<a id="item-tech-news-11"></a>
### [Anthropic 格密码论文称新算法不构成实际威胁](https://cirg.org/statements/1/) ⭐️ 7.0/10

Anthropic 发布了四篇格密码理论论文，其中一篇提出一种量子算法，理论上能以更快的渐近速度求解 ML-KEM 和 ML-DSA 所依赖的部分数学问题。该优势仅在密钥长度远超实际部署规模时成立；在现实密钥长度下，它仍比现有方法慢得多，Anthropic 也表示未能将其扩展为实际攻击，并仍认为这两项标准属于最强的公钥算法之列。Anthropic 称，这些结果降低了它对结构化格的长期信心、提高了对非结构化格的信心，相关发现使用了未发布的 Claude 模型。草稿此前已交给外部密码学家和美国政府审阅，Anthropic 认为其对当今安全系统没有实际的、现实世界的影响。

telegram · zaihuapd · 11月30日 23:32

**「背景」** ML-KEM 和 ML-DSA 是后量子密码标准，其安全性建立在格问题之上。CIRG 对这批论文的解读指出，Anthropic 所述的渐近加速只在每个结构化分量的次数 n 增大时成立；而 ML-KEM 和 ML-DSA 提升安全等级靠增加分量数量 k，并把 n 固定在 256，因此这一渐近结果不能直接外推到现实参数。

**「影响」** 对正在向后量子密码迁移的组织，Anthropic 的建议是继续采用 ML-KEM、ML-DSA 等标准，使用混合方案并部署可快速切换的系统，而不是因这批理论结果暂停迁移。因此当前的实际工作重点仍是密码敏捷性和迁移计划，而非立即更换算法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cirg.org/statements/1/">Initial Assessment of Anthropic ’s Findings on Lattice Cryptography</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#lattice cryptography`, `#quantum algorithms`, `#AI for science`, `#cryptography standards`

---

