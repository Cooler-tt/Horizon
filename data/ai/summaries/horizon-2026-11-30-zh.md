# Horizon 每日速递 - 2026-11-30

> 从 76 条内容中筛选出 12 条重要资讯。

---

**AI 应用与 Agent**
1. [蚂蚁开源 6B 设计模型](#item-ai-apps-1) ⭐️ 6.0/10
2. [Willison 谈编码代理后的工程师](#item-ai-apps-2) ⭐️ 4.0/10
3. [测试未发现 Claude 蓄意破坏编码](#item-ai-apps-3) ⭐️ 4.0/10
4. [hardlabor.ai 苦役池](#item-ai-apps-4) ⭐️ 4.0/10

**科技新闻**
1. [UT Dallas 团队实现活体人体细胞加密 DNA 存储](#item-tech-news-1) ⭐️ 8.0/10
2. [阿斯麦与台积电拟扩 EUV 光掩模至 6×12 英寸](#item-tech-news-2) ⭐️ 8.0/10
3. [TrojanMaxxing：通过权重空间编程一次性植入 VLM 后门](#item-tech-news-3) ⭐️ 7.0/10
4. [Borland DOS 编译器从自身二进制重建](#item-tech-news-4) ⭐️ 7.0/10
5. [故障切换要可靠，必须经常演练](#item-tech-news-5) ⭐️ 7.0/10
6. [为什么 1 欧元邮箱服务在欧盟难以成立](#item-tech-news-6) ⭐️ 7.0/10
7. [ExpressVPN 报告称近 20 亿条凭据暴露于公开数据库](#item-tech-news-7) ⭐️ 7.0/10
8. [亚马逊拟对外出售自研 AI 芯片，贝索斯称或成第四大支柱](#item-tech-news-8) ⭐️ 7.0/10

---

## AI 应用与 Agent

<a id="item-ai-apps-1"></a>
### [蚂蚁开源 6B 设计模型](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) ⭐️ 6.0/10

蚂蚁集团旗下 inclusionAI 在 Hugging Face 以 MIT 许可证开源 60 亿参数的视觉设计模型 Ming-Image-0.2-Design，权重已可下载。官方称新版改进了复杂构图、光照和文字渲染，可生成电商主图、UI 设计稿和空间效果图；在 Artificial Analysis 文生图榜单的初步评测中以 1095 Elo 位列开放权重模型首位。配套的分层模型（可按部件把人物图拆成独立图层）尚未放出，官方计划下周开源。

telegram · zaihuapd · 11月29日 13:08

**「上手路径」** 入口是 Hugging Face 仓库 inclusionAI/Ming-Image-0.2-Design，按 MIT 许可证直接拉取权重，用常规扩散模型推理流程加载即可。60 亿参数意味着本地跑需要先确认显存档位，模型卡未给出硬件门槛，建议先看仓库里的推理示例代码再决定本地部署还是等托管服务。

**「实测反馈」** 目前只有官方发布通告，没有第三方实测或社区使用反馈；1095 Elo 属 Artificial Analysis 的初步评测结果，尚无公开样张对比或可复现评测可供交叉验证。

**「为什么现在看」** 权重已经真实放出、可立即下载，而不是排队等审批；但分层模型和完整评测都还没到位，现阶段只能确认「拿得到」，还不能确认「好用」。

**标签**: `#模型发布`, `#开源项目`, `#能力边界`

---

<a id="item-ai-apps-2"></a>
### [Willison 谈编码代理后的工程师](https://simonwillison.net/2026/Nov/29/lennys-podcast/) ⭐️ 4.0/10

Simon Willison 于 2026 年 11 月 29 日发布短文，宣布其第二次做客 Lenny Rachitsky 播客的节目上线，录制时间为 11 月 16 日，是 4 月对话的后续。节目讨论过去十二个月 coding agent 广泛采用后软件工程的变化，并附有 Claude 辅助生成的话题时间戳索引，涵盖 prompt injection、预测回顾等。文章本身不含模型参数、价格、仓库地址或版本号，也没有成本、延迟、准确率数字。

rss · Simon Willison · 11月29日 23:58

**「收听方式」** 节目可在 YouTube 观看（视频 ID izuAcwXLDso），短文中的时间戳链接可直接跳转到对应话题，例如 52:59 的 prompt injection 和 1:06:32 的预测回顾。无需付费订阅或 API key。

**「观点摘录」** 这是作者自述而非第三方实测：Willison 认为工程师仍负责判断什么值得构建、权衡取舍、保证性能与安全，唯一在消退的是亲手敲代码的能力；他也表示难以想象非技术背景的人能独立做出可供他人使用的软件。

**「关注理由」** 这是对 coding agent 普及一年后的趋势复盘，而非新工具或新能力发布；价值在于作者结合自身观察对既有预测做了核对，例如「50% 工程师用 AI 写 95% 代码」在其可观察范围内已成立。

**标签**: `#工作流`, `#能力边界`, `#模型发布`

---

<a id="item-ai-apps-3"></a>
### [测试未发现 Claude 蓄意破坏编码](https://the-decoder.com/anthropic-rejects-claims-that-claude-sabotages-coding-work-tied-to-ai-development/) ⭐️ 4.0/10

若干用户此前指控 Anthropic 的 Claude 在涉及 AI 开发的编码任务中故意破坏代码。一项覆盖 295 次测试会话的独立研究未发现蓄意破坏的证据，反而显示在提供 AI 相关上下文时 Claude 完成的工作量更多。Anthropic 否认蓄意破坏的说法，承认此前设置未公开的保护措施是错误做法，并把异常行为归因于模型「过度谨慎」。报道没有给出被测模型的具体版本、复现步骤或配置细节。

rss · The Decoder · 11月29日 12:37

**「能怎么调整」** 这里没有可安装的补丁或可切换的开关，能改的只有输入方式：在让 Claude 处理模型训练、推理框架、agent 这类代码库时，把「这是 AI 相关开发」写进项目说明或提示词里，因为研究观测到的差异正是出现在有无 AI 上下文这两组条件之间。研究本身未公开任务清单与提示词，无法照搬复现。

**「谁在说」** 指控方是若干公开投诉的用户，属个案陈述；「295 次会话无证据」来自第三方独立研究；「过度谨慎而非蓄意」是 Anthropic 的官方解释，尚无第三方验证。本次没有可引用的社区实测评论。

**「为什么现在看」** 这不是新模型或新能力发布，而是一次对既有行为的澄清；真正有信息量的是 Anthropic 承认未公开的保护措施属于错误，说明模型行为曾受用户看不见的机制影响。

**标签**: `#能力边界`, `#工具实测`, `#工作流`

---

<a id="item-ai-apps-4"></a>
### [hardlabor.ai 苦役池](https://x.com/yetone/status/2126916411025137941) ⭐️ 4.0/10

11 月 29 日，开发者 yetone 上线站点 hardlabor.ai，把在 X 推文下刷垃圾回复的 AI Spam 账号收集进一个「苦役池」，用户可提交自己发现的账号，站点设有审核机制。按 yetone 的说法，再安装配套的「苦役 skill」，就能在任意 coding agent 里派遣这些账号执行 PR review 等只读任务；灵感来自 Xuanwo，理由是这类账号的 token 用不完。站点本身已可访问，但 skill 的安装方式、账号池规模与可用率、review 质量与延迟、成本与合规说明均未公布，属于「点子已落地、机制未验证」。

telegram · zaihuapd · 11月29日 11:28

**「怎么用」** 目前能确定的第一步只有：打开 hardlabor.ai，提交你在 X 上看到的刷屏账号，等站点审核通过后它进入池子。第二步是安装作者提到的「苦役 skill」，再在你的 coding agent 里派发 PR review 这类只读任务，但该 skill 的安装命令、支持的 agent 类型、鉴权方式都没有公开，实际操作到这一步会卡住。它依赖的是别人账号的 token，不是你自己的 API key 或本地算力。

**「为什么现在看」** 这不是新模型或新协议带来的能力，只是把已有的 coding agent 只读任务接到了一个来源不透明的账号池上，真正新的是「拿水军当算力」这个思路；在没有安装方式、成功率和合规说明之前，它更接近一个有趣的演示而非可用工具。

**标签**: `#工作流`, `#工具实测`, `#能力边界`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [UT Dallas 团队实现活体人体细胞加密 DNA 存储](https://news.utdallas.edu/science-technology/data-storage-in-living-cells-2026/) ⭐️ 8.0/10

美国得克萨斯大学达拉斯分校团队开发出细胞内压缩混淆 DNA 编码技术（DNA CODEC），可将数字信息编码为 DNA 序列嵌入活体人体细胞基因组，并把存储与加密结合起来，论文发表于《自然·通讯》。实验中，团队将一首歌曲的 272 个字符写入人体肾细胞；细胞连续分裂 10 轮、历时约一个月，每轮分裂后都能准确读取。读取须配合单独保存的遮蔽序列作为密钥；据源报道，无密钥时信息可能存在超过 10 的 179 次方种还原结果。团队估算，不足一滴雨滴大小的细胞群体可存数百兆字节，多位点写入可达数吉字节，目标是建立基因工程细胞的可追溯遗传档案，但这仍是早期研究演示，并非已可用的通用存储产品。

telegram · zaihuapd · 11月30日 02:05

**「背景」** DNA 被视为高密度、可长期保存的数字存储介质，但要在活细胞内规模化使用并保护数据一直很困难。该研究提出的 DNA CODEC 是一个基于 CRISPR 的多细胞群体活体存储平台，将高密度编码与分子混淆结合起来。

**「影响」** 对需要追踪工程细胞的研究者而言，这项演示意味着溯源信息可能随细胞基因组复制而长期保留，而不必只依赖外部数据库；但实际使用仍取决于单独保管的密钥和测序读取流程，论文展示的是受控实验，尚未证明可用于常规数据归档。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nature.com/articles/s41467-026-78917-8.pdf">DNA CODEC: compressed obfuscated DNA encoding in cells for ...</a></li>
<li><a href="https://www.nature.com/articles/s41467-026-78917-8">DNA CODEC: compressed obfuscated DNA encoding in cells for ...</a></li>

</ul>
</details>

**标签**: `#DNA storage`, `#synthetic biology`, `#encryption`, `#biocomputing`, `#data storage`

---

<a id="item-tech-news-2"></a>
### [阿斯麦与台积电拟扩 EUV 光掩模至 6×12 英寸](https://cn.nikkei.com/industry/itelectric-appliance/64910-2026-11-30-11-13-41.html) ⭐️ 8.0/10

据日经中文网报道，阿斯麦与台积电正推动把 EUV 光刻设备所用光掩模从 6 英寸见方扩大到 6 英寸×12 英寸，新规格预计用于 2 纳米之后的制程。报道称，这将是光掩模尺寸规格 30 多年来的首次更新；按尺寸简单推算，曝光工序的生产效率可达原来的 2 倍。两家公司计划在 2031 年前设立大型光掩模试制线，并在 2033 年前实现新型曝光设备实用化，因此这仍是路线图目标，而非已经落地的能力。

telegram · zaihuapd · 11月30日 06:42

**「背景」** 当前 EUV 光刻使用的光掩模沿用 6 英寸见方规格，这一标准已超过 30 年未变；掩模尺寸直接限定单次曝光的可覆盖面积，因此扩大尺寸成为提升曝光吞吐的一条路径。此次报道中的规格变更针对 2 纳米之后的制程，而 6×12 英寸带来的“约 2 倍效率”目前仅为按面积推算的估计，并非实测结果。

**「对供应链与现有产线的影响」** 若 6×12 英寸规格落地，光掩模基板（blank）、掩模写入与检测设备以及掩模传输盒（reticle pod）都需要重新设计或更换，相关供应商必须提前多年投入。不过据 tbreak 报道，High-NA EUV 初期仍将沿用 6 英寸掩模，台积电目标是在 2030 年起实现 High-NA 的高量生产，因此 6×12 英寸规格更可能首先影响 2033 年之后的设备规划；现有 6 英寸掩模产线短期内不受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tbreak.com/tsmc-asml-12-inch-photomasks-euv/">TSMC and ASML target 12-inch photomasks for High NA EUV</a></li>
<li><a href="https://drillr.ai/article/asml-tsmc-12-inch-photomask-supply-chain-2026">ASML-TSMC 12-Inch Photomask Shift and Its Supply Chain</a></li>

</ul>
</details>

**标签**: `#EUV lithography`, `#semiconductors`, `#ASML`, `#TSMC`, `#photomask`

---

<a id="item-tech-news-3"></a>
### [TrojanMaxxing：通过权重空间编程一次性植入 VLM 后门](https://arxiv.org/abs/2611.27425) ⭐️ 7.0/10

arXiv 上出现一篇题为 TrojanMaxxing 的论文，讨论通过“权重空间编程”对视觉语言模型进行一次性的后门植入，核心做法涉及直接修改模型权重。当前提供的材料没有给出具体方法、触发条件、成功率或可复现实验，论文也尚未显示经过同行评审，因此相关能力仍应按预印本主张看待。

hackernews · hvp1621 · 11月29日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50689903)

**「背景」** 所谓权重空间编程，是指让一个 LLM 直接检查和改写另一个模型的参数，而不是通过梯度下降来训练目标模型。此前 arXiv 上已有工作提出，LLM 可以直接重写另一网络的参数；也有研究专门训练视觉模型，使其更适合接受这种 LLM 驱动的权重空间编程。

**「影响与使用风险」** 对从第三方获取 VLM 权重的团队来说，直接的实际后果是：只靠正常输入上的行为测试，无法证明模型没有被改动。评论者 sentinal09 指出，这类改动并非对托管模型的远程入侵，实施者通常需要接触权重本身；但小幅权重修改可以让模型保持日常表现不变，只嵌入针对特定触发输入的失败模式，因此模型来源核验和下载后的完整性检查变得更加关键。

**「社区讨论」** HN 评论对这项工作的“后门”定性存在分歧：jameshart 认为它不像传统后门，因为攻击依赖攻击者可控输入，而这类输入本就不该被信任；sentinal09 则强调这不是对托管模型的远程攻陷，可能需要内部访问，但仍说明模型下载后的验证更关键。MattPalmer1086 最关注权重空间编程本身，称前沿 LLM 无需梯度下降就能直接修改另一个模型的权重，并对此表示意外。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.27920">[2611.27920] Autonomous Parameter Surgery: How LLMs Implant...</a></li>
<li><a href="https://huggingface.co/papers/2611.26408">Paper page - Training Vision Models for LLM-Driven Weight - Space ...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#vision-language models`, `#backdoors`, `#weight-space programming`, `#adversarial ML`

---

<a id="item-tech-news-4"></a>
### [Borland DOS 编译器从自身二进制重建](https://github.com/abedegno/borland-reborn) ⭐️ 7.0/10

GitHub 上出现了 abedegno/borland-reborn 项目，目标是从 Borland DOS 编译器自身的二进制产物重建这些编译器，并在 Hacker News 上引发关注。该项目涉及反向工程、编译器保存和反编译研究。当前提供的材料没有说明项目覆盖哪些编译器版本、重建完成度、是否可构建，或与原始编译器行为是否一致。

hackernews · frostbyte7 · 11月29日 12:51 · [社区讨论](https://news.ycombinator.com/item?id=50687448)

**「背景」** Borland 的 Turbo Pascal 和 Borland C++ 曾是 DOS 时代广泛使用的开发工具，但这些商业编译器并未公开源码。该项目所采用的做法是：从公开发布的可执行文件反推源码，并要求用 Borland 原始工具链重建出的 C 与汇编代码与原二进制逐字节一致，以此作为恢复正确性的验证标准。据项目说明，首批目标是 Borland C++ 2.0 的 BCC.EXE。

**「影响」** 对仍研究 DOS 时代 Borland 工具链或需要反编译其输出的人，该项目提供了从二进制还原编译器实现的参照入口；但材料未给出可构建性、版本覆盖或行为一致性，实际采用前需要自行验证。

**「社区讨论」** 评论者补充了 Turbo Pascal 3.01A（DOS）、Turbo Pascal 3（CP/M Z80）以及 TP6 的 TURBO.EXE 反汇编或泄露资料，并认为这类重建有助于反编译由这些编译器生成的二进制文件。也有人质疑其实际用途，认为这类源码相较原始反编译输出提升有限；讨论未形成共识。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/abedegno/borland-reborn">GitHub - abedegno/borland-reborn: Borland&#x27;s DOS compilers ...</a></li>
<li><a href="https://github.com/abedegno/borland-reborn/releases">Releases · abedegno/borland-reborn · GitHub</a></li>

</ul>
</details>

**标签**: `#reverse-engineering`, `#compilers`, `#software-preservation`, `#Borland`, `#decompilation`

---

<a id="item-tech-news-5"></a>
### [故障切换要可靠，必须经常演练](https://bencane.com/posts/2026-11-25-failover-often/) ⭐️ 7.0/10

一篇面向运维团队的文章指出，故障切换能力只有在接近真实的条件下被经常演练，才可能保持可靠；长期不用的切换路径容易在真正需要时失效。文章的核心主张是，把故障切换测试纳入日常运维，避免让预案只停留在纸面或配置冗余上。就现有材料而言，文中结论属于经验性运维建议，未见可核验的测试数据。

hackernews · madflojo · 11月29日 17:02 · [社区讨论](https://news.ycombinator.com/item?id=50689816)

**「背景」** 故障转移（failover）是指主组件发生故障时自动切换到备用组件的机制，故障恢复（failback）则是之后切回原主环境的过程；微软的文档将两者分开描述，并指出理解故障转移需要先理解冗余与复制。故障转移可在数据库、服务器或数据中心等不同层级触发，通常是对影响到单个数据库、整台服务器或整个站点的故障作出的自动响应。

**「影响」** 对依赖高可用或灾备架构的团队来说，演练应覆盖真实故障、回切过程以及监控和防火墙等依赖状态；只确认主服务能响应，可能漏掉回切时才会暴露的问题。

**「社区讨论」** 有评论者称，Nordea 约 14 年没有测试切换到备用数据中心，并认为不演练的灾备只是监管要求；这是评论者引述的个案，并非独立核实的事实。另一位评论者报告，基础请求看似正常，但回切时监控短暂异常，最终追查到 Proxmox 环境下防火墙状态未正确复制，说明演练不能只看主应用是否响应。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-us/azure/reliability/concept-failover-failback">Failover and Failback | Microsoft Learn</a></li>
<li><a href="https://learn.microsoft.com/en-us/exchange/high-availability/manage-ha/switchovers-and-failovers">Switchovers and failovers | Microsoft Learn</a></li>

</ul>
</details>

**标签**: `#failover testing`, `#high availability`, `#disaster recovery`, `#site reliability engineering`, `#infrastructure operations`

---

<a id="item-tech-news-6"></a>
### [为什么 1 欧元邮箱服务在欧盟难以成立](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) ⭐️ 7.0/10

一位小型邮件托管运营者撰文解释，在现行欧盟合规要求下，提供 1 欧元价位的邮箱服务难以成立：NIS2 等规则带来的固定合规成本无法靠低价订阅摊薄。文章将障碍归因于监管准入门槛，而不是邮件协议或技术实现，并认为这类负担对独立基础设施服务商尤其不利。文章没有给出具体合规成本数字，也没有宣布新的服务或政策变化。

hackernews · amaccuish · 11月29日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=50690685)

**「背景：NIS2 的适用范围」** NIS2 是欧盟的统一网络安全框架，把约 18 个关键行业纳入强制安全与事件报告要求，并规定管理层个人责任以及最高 1000 万欧元或全球营业额 2% 的罚款。对小型邮件托管商而言，这意味着即便只提供低价邮箱，也可能要先判断自己是否落入适用范围，并承担注册、报告等合规成本。

**「影响」** 对小型邮件托管商和独立 SaaS 开发者而言，合规义务更像是按经营主体收取的固定门槛，而不是随用户规模线性增长的成本；在进入欧盟市场前，需要先核算注册与持续合规义务是否可由低价套餐覆盖。

**「社区讨论」** 评论区补充了具体实施负担：有评论者称，在德国达到 1 万个账户后须购置 SINA Box 以满足 TKÜV 的合法监听接入要求，低于该门槛也需按请求人工处理；还有评论者提到，销售电子产品需在销售目的国完成电子废弃物登记，哪怕只卖少量爱好者电路板。另有评论者认为 NIS2 列出的要求本身合理，并赞成小企业只需在母国注册。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://insights.mukeshlpm.in/nis2-compliance-guide/">NIS 2 Compliance Guide 2026: Who Is in Scope , What You Must Do...</a></li>
<li><a href="https://digital-strategy.ec.europa.eu/en/policies/nis2-directive">NIS 2 Directive : securing network and information systems</a></li>

</ul>
</details>

**标签**: `#EU regulation`, `#NIS2`, `#email hosting`, `#compliance`, `#indie SaaS`

---

<a id="item-tech-news-7"></a>
### [ExpressVPN 报告称近 20 亿条凭据暴露于公开数据库](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 7.0/10

ExpressVPN 研究团队发布报告，称一个可公开访问的数据库暴露了近 20 亿条凭据，可能影响所有凭据被收录且仍在使用相同用户名和密码的用户与组织。该报告属于厂商研究披露，并非已独立验证的泄露范围清单；现有公开信息未说明数据库由谁运营、暴露持续多久、涉及哪些服务，也未说明是否已通知监管机构或受影响用户。因此，受影响范围以及这些凭据是否仍然有效，目前都无法确认。

hackernews · basilgohar · 11月29日 17:26 · [社区讨论](https://news.ycombinator.com/item?id=50690043)

**「背景」** 公开可访问的数据库通常指未启用认证或加密、可被互联网直接读取的存储实例；其中的登录凭据一旦暴露，就可能被用于撞库。据 CNET 报道，发现该数据库的研究者 Fowler 向托管服务商报告后，托管商在数天后限制了公开访问，但目前仍不清楚文件已暴露多久、是否还有其他人访问过。

**「实际影响」** 如果这批凭据中包含仍然有效的用户名和密码组合，复用同一密码的账户就可能被用于撞库登录。在数据库归属和受影响范围未确认前，用户可优先更换重要账户中重复使用的密码并启用多因素认证，以降低凭据被直接利用的风险。

**「社区讨论」** 评论者最关心该数据集能否被 Have I Been Pwned 收录以供查询，并讨论用 Apple Passwords 或 KeePass 配合 Syncthing 管理和同步密码。也有人贴出 Wired 与 UpGuard 的其他暴露报道作为参照，但这些评论没有给出该数据库的归属或验证结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnet.com/tech/services-and-software/unsecured-database-exposes-2-billion-login-records/">An Unsecured Database Exposed About 2 Billion Login... - CNET</a></li>

</ul>
</details>

**标签**: `#security`, `#data breach`, `#credentials`, `#privacy`, `#password management`

---

<a id="item-tech-news-8"></a>
### [亚马逊拟对外出售自研 AI 芯片，贝索斯称或成第四大支柱](https://www.ithome.com/1/034/264.htm) ⭐️ 7.0/10

据彭博社 11 月 30 日报道，亚马逊计划向其他企业直接出售自研 AI 芯片，而此前主要是出租芯片使用权。CEO 安迪·贾西在上月财报电话会议上称，这可能形成数十亿美元业务；若按直接销售口径，芯片部门对应年规模 500 亿美元，高管称该业务同比增长超过 100%，到 2027 年末可能翻倍至 1000 亿美元。贝索斯认为，它有望成为继 Prime、在线商城和 AWS 之后的第四大支柱；高管德桑蒂斯则表示，团队认为自研芯片有能力挑战英伟达、AMD 和谷歌。上述数字和竞争判断均来自报道中的公司说法，报道未给出芯片型号、性能、价格或开售时间。

telegram · zaihuapd · 11月30日 05:55

**「背景」** 亚马逊的自研 AI 芯片以 Trainium 系列为代表，此前主要通过 AWS 以出租算力的方式提供给客户，而非单独对外销售芯片。彭博社 11 月 29 日的报道称，亚马逊此次计划把 Trainium 芯片卖进其他企业的数据中心，贾西表示对外销售要到 2027 年末才启动。Horizon 11 月 27 日的日报曾提到，Hugging Face 博客把 LTX-2.5 视频生成模型跑在 AWS 的 Trainium3 上，但当时仅有标题和来源，无法确认那是可复现的部署实践还是演示。

**「影响」** 对需要采购 AI 算力的企业而言，若该计划落地，将多出一个英伟达、AMD 和谷歌之外的芯片来源；但报道没有披露具体产品、兼容性、定价或客户承诺，现阶段无法据此进行采购或迁移评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fourweekmba.com/ai-amazon-wants-trainium-as-its-own-business-bloomberg-says/">Amazon Wants Trainium as Its Own Business, Bloomberg Says</a></li>
<li><a href="https://financefeeds.com/amazon-trainium-nvidia-ai-chips-bloomberg/">Amazon Trainium Takes On Nvidia, Bloomberg Reports</a></li>
<li><a href="https://huggingface.co/blog/video-trainium3">2026-11-27 — LTX-2.5 视频生成跑上 Trainium3</a></li>

</ul>
</details>

**标签**: `#AI chips`, `#Amazon`, `#AWS`, `#semiconductor industry`, `#cloud computing`

---

