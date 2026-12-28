---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 111 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [OpenAI 宣称证明强 BSD 猜想，尚未经同行评审](#item-tech-news-1) ⭐️ 8.0/10
2. [特朗普拒签芯片出口管制法案，法案仍将于 1 月 1 日生效](#item-tech-news-2) ⭐️ 8.0/10
3. [新研究降低缩减轮次 SHA-512 碰撞攻击成本](#item-tech-news-3) ⭐️ 7.0/10
4. [英伟达 AI 芯片占全球 EUV 产能 6–9%](#item-tech-news-4) ⭐️ 7.0/10
5. [GPU 上解析 JSON 的算法：JSON Huang](#item-tech-news-5) ⭐️ 7.0/10
6. [Asahi Linux 7.4 进展报告：触控板与音频逆向工程](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 宣称证明强 BSD 猜想，尚未经同行评审](https://www.ithome.com/1/048/260.htm) ⭐️ 8.0/10

OpenAI 于当地时间 12 月 25 日在其官方 GitHub 数学仓库上传预印本论文与配套文件，宣称证明了强 BSD 猜想（含 L 函数在 1 处首项非零系数公式）以及更广泛的数域上阿贝尔簇版本，并附有 Lean 形式化证明文件。这距离其 12 月 19 日发布 896 页论文、声称证明有理数域上椭圆曲线的弱 BSD 秩猜想仅隔 6 天。截至目前，这些新论文尚未经过学术期刊同行评审，也未有主流权威科学媒体发布独立核实报道。

rss · IT之家 · 12月27日 14:42

**「背景」** BSD 猜想将椭圆曲线或阿贝尔簇的 L 函数在 1 处的零点阶数与莫德尔-韦伊秩联系起来，其弱形式只涉及秩，强形式还给出首项非零系数的精确公式。据 IT 之家此前报道，OpenAI 于 12 月 19 日发布了一篇 896 页的论文，声称证明了有理数域上椭圆曲线的 BSD 秩猜想；麻省理工学院数论学家 Andrew Sutherland 随后表示，该弱形式版本的 Lean 形式化证明通过了他的 48 项独立计算机内核检查。此次新预印本将范围从有理数域上的椭圆曲线扩展到数域上的任意阿贝尔簇，并声称给出首项系数公式。

**「影响与限制」** 若这些论文无误，BSD 猜想提出 60 多年后的核心难题将得到解决；但按克雷数学研究所规则，千禧年大奖需成果在符合条件的期刊发表、经过至少两年并获得数学界普遍认可，其官网目前仍将 BSD 猜想列为未解决状态。此前弱形式版本的 Lean 形式化证明曾由麻省理工学院数论学家 Andrew Sutherland 于 12 月 20 日表示通过其 48 项独立计算机内核检查，但强形式版本尚无类似独立验证。

**标签**: `#AI for mathematics`, `#number theory`, `#formal verification`, `#Lean`, `#research claims`

---

<a id="item-tech-news-2"></a>
### [特朗普拒签芯片出口管制法案，法案仍将于 1 月 1 日生效](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

美国总统特朗普表示不会签署《2026 年出口管制现代化法案》，称其“没有必要”、损害美中关系，但他同时表示不会行使否决权，法案将于 2027 年 1 月 1 日自动生效。该法案把此前依赖商务部行政规则的芯片限制写入联邦法律，包括总处理性能（TPP）、DRAM 带宽等具体门槛，明确禁止英伟达 Blackwell 级别等顶级 AI 芯片对华出口，并纳入芯片位置验证、境外云计算算力租赁许可、代工产能与出货比例限制、盟友设备及维修服务管制、AI 模型蒸馏相关条款，以及将单次违规民事罚款上限从 30 万美元提高至 120 万美元或交易金额的 4 倍。法案还要求商务部在 60 天内就远程算力访问出台最终规则，并规定对华及澳门同型号受控芯片累计出货量不得超过其在美国境内交付量的 50%。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华先进芯片出口限制主要依据商务部行政规则，行政部门在调整管制范围和放行许可上拥有较大裁量权。此次法案将具体性能门槛和全链条管制写入联邦法律，意味着未来放松限制需经国会修法，行政部门难以单方面调整。

**「影响」** 由于具体性能门槛被写入法律，未来放松管制需经国会修法，行政部门难以单方面放行；出口受控芯片的企业需应对位置验证机制，而通过境外云数据中心向受关注国家实体提供算力也将需要许可证。欧盟委员会和荷兰政府已对法案中的域外管辖条款表示遗憾和反对，认为单方面迫使盟友照搬规则不利于跨大西洋伙伴关系；韩国三星电子和 SK 海力士在华存储芯片工厂获得豁免，但仍需每年申请特定设备许可。

**标签**: `#export controls`, `#AI chips`, `#semiconductor policy`, `#Nvidia`, `#supply chain`

---

<a id="item-tech-news-3"></a>
### [新研究降低缩减轮次 SHA-512 碰撞攻击成本](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

清华大学两位研究人员发表论文，评估了缩减迭代轮次时 SHA-512 碰撞攻击的可行性。结果显示，37 轮和 38 轮迭代可实现实际碰撞攻击，39 轮仍不可行，但理论攻击复杂度有所降低；研究采用了消息差分结构、布尔可满足性特征搜索和提前终止筛选等技术。标准 SHA-512 使用 80 轮迭代，因此该结果针对的是大幅缩减轮次的变体，并非对已部署 SHA-2 的实际破解。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 是 SHA-2 家族成员，标准压缩函数执行 80 轮迭代；碰撞攻击指找到两个不同消息却产生相同哈希值。密码学界长期通过缩减轮数的 SHA-512 评估其安全余量，此前公开研究已覆盖 36 轮，而本次论文将评估范围推进到 37、38 和 39 轮，并报告 37、38 轮可实现碰撞、39 轮尚不可行。

**「影响与限制」** 该结果不改变当前 80 轮 SHA-512 的部署安全性，但为评估 SHA-2 的安全余量提供了新的缩减轮次数据；论文称相关方法可扩展至 38 至 39 轮的 SHA-256，不过这些同样属于缩减轮次分析。

**「社区讨论」** 有评论者强调，80 轮 SHA-512 尚未被攻破，38 轮碰撞距离实际攻击仍很远，并指出已有针对 57 轮 SHA-512 的攻击。另有评论者认为，攻击方法会持续改进，应优先选择更大的密钥、内部状态和安全参数；也有人询问为何哈希文献使用“steps”而其他密码学领域多用“rounds”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA - 512 | IACR Cryptology ePrint Archive</a></li>
<li><a href="https://cryptarena.ai/primitives/hmac-sha512/">HMAC- SHA - 512 Cryptanalysis &amp; Best Known Attacks</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#SHA-512`, `#hash functions`, `#cryptanalysis`, `#security`

---

<a id="item-tech-news-4"></a>
### [英伟达 AI 芯片占全球 EUV 产能 6–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 的数据显示，英伟达 AI 芯片目前消耗全球 EUV 光刻产能的 6–9%，而 2023 年这一比例约为 1%。该数据衡量的是英伟达芯片对全球 EUV 产能的占用份额，反映出 AI 硬件需求在先进制程上的规模与集中度。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** EUV（极紫外）光刻是制造最先进制程芯片的关键环节，而全球 EUV 光刻机由荷兰 ASML 独家供应。Epoch AI 的估算显示，Nvidia 的 AI 芯片在 2026 年占用了全球 EUV 产能的 6–9%，而 2023 年这一比例约为 1%。

**「影响」** 对依赖先进制程的芯片设计方而言，AI 加速器对 EUV 产能的占用上升意味着与 CPU、GPU 等其他产品争夺同一批光刻资源，产能分配和交付周期可能因此受到影响。

**「社区讨论」** 有评论者指出，EUV 产能高度集中于一家荷兰公司，供应链存在单点风险；另有评论称约 50% 的 EUV 产能用于 HBM 制造，而 HBM 几乎只服务于 AI 数据中心，这使初创企业难以像以往那样依靠通用硬件进行创新。也有评论者对剩余约 91% 的产能用途提出疑问。

<details><summary>参考链接</summary>
<ul>
<li>Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% in 2023 | Epoch AI</li>
<li>Nvidia EUV Capacity Share: 6-9% in 2026, Up From 1% | explainx.ai Blog</li>

</ul>
</details>

**标签**: `#semiconductors`, `#EUV lithography`, `#AI hardware`, `#supply chain`, `#HBM`

---

<a id="item-tech-news-5"></a>
### [GPU 上解析 JSON 的算法：JSON Huang](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

作者 matthewmatthew 发布了一篇技术文章，介绍一种在 GPU 上解析 JSON 的算法，并称其动机是分享底层算法、同时展示自己开发的 \`pleasant\` 项目。作者表示正在本地优化该解析器，目标是让它在原始吞吐量和能效上都超过 simdjson，并用 \`graph.profile\(\)\` 查看计算图中各阶段的 GPU 耗时来指导优化。不过，与 simdjson 的基准测试尚未给出，因此目前还没有可验证的性能对比结果。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** GPU 上的 JSON 解析并非全新方向：cuJSON 已作为 ASPLOS ’26 论文发布，并提供在 GPU 上解析后通过迭代器访问结果的实现。StringZilla 也提供面向 NVIDIA、AMD 和 Apple GPU 的后端，可用于字符串处理。

**「适用边界与验证缺口」** 对考虑采用 GPU JSON 解析的开发者而言，关键限制在于小文档的传输与启动开销可能抵消并行收益，因此更值得关注大文件或批量数据且解析结果留在 GPU 上的场景。作者表示仍在本地优化以在原始吞吐量和能效上超过 simdjson，但尚未给出包含数据传输开销的对比基准，现阶段应将其视为算法演示而非已验证的性能替代方案。

**「社区讨论」** 评论者指出该方向已有先例：yangrq 提到 ASPLOS 论文及开源实现 cuJSON，ashvardanian 则表示 StringZilla v6 候选版本已提供 NVIDIA、AMD 和 Apple 的 GPU 后端，并在其 UStore 数据库中用于把行式 JSON 文档暂存到 GPU 内存以衔接 OLTP 与 OLAP。resarytrew 认为小文档上 GPU 的额外开销会抵消收益，真正值得关注的是大文件或批处理场景下的阈值，尤其是结果留在 GPU 上时；halflife 则称赞文章对前缀和与状态机结合的讲解。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/AutomataLab/cuJSON">AutomataLab / cuJSON : cuJSON : A Highly Parallel JSON Parser for...</a></li>
<li><a href="https://pypi.org/project/cujson/">GPU JSON and JSON Lines parsing with cuJSON ( ASPLOS &#x27;26)</a></li>
<li>ashvardanian/StringZilla | DeepWiki</li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#algorithms`, `#performance optimization`, `#simdjson`

---

<a id="item-tech-news-6"></a>
### [Asahi Linux 7.4 进展报告：触控板与音频逆向工程](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux 发布 7.4 进展报告，记录了在 Apple Silicon 硬件上持续进行的逆向工程工作，重点包括触控板与 Taptic Engine 的驱动细节，以及音频采样率相关的问题。报告没有给出可量化的性能数据或明确的发布时间表，属于增量式更新而非突破性进展。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是面向 Apple Silicon Mac 的 Linux 移植项目，其进展报告通常随 Linux 内核版本发布，说明触控板、音频等硬件驱动及上游补丁的推进情况。此次 7.4 报告延续了这一形式，重点涉及 Taptic Engine 触控板与音频采样率等逆向工程工作。

**「社区讨论」** 评论者普遍称赞报告的技术深度，有人表示其对 Apple 触控板的拆解比此前见过的任何资料都更深入，也有人对音频采样率部分的逆向工程难度表示佩服。另有用户表示会等到 Touch ID 获得支持后再安装，并希望 M1 Pro 的支持不会被搁置；还有人询问其他“Linux on ARM Mac”项目的现状，认为 Asahi 更接近人工编写、对新硬件支持较慢，但不确定其他项目是否更好用。

<details><summary>参考链接</summary>
<ul>
<li>Blog - Asahi Linux</li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux kernel`, `#reverse engineering`, `#hardware drivers`

---