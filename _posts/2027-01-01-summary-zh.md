---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 128 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [River AI 发布 2.66T 参数开放权重模型 River-1-Base](#item-tech-news-1) ⭐️ 8.0/10
2. [五家美国联邦机构点名需加速替换的公钥算法](#item-tech-news-2) ⭐️ 8.0/10
3. [研究者称 Claude Desktop 经伪装子域向 Sift 发送明文聊天标题](#item-tech-news-3) ⭐️ 7.0/10
4. [Grok 5 Beta 发布：1.8 万亿参数循环式 Transformer](#item-tech-news-4) ⭐️ 7.0/10
5. [AI 论文审计工具引发准确性与误报争议](#item-tech-news-5) ⭐️ 7.0/10
6. [ChatGPT 桌面版被指关闭隐私开关仍上传代码](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布 2.66T 参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 宣布推出 River-1-Base，称其为 2.66T 参数的开放权重模型。目前公开信息未提供基准测试、许可证条款或独立验证，因此其实际能力与开放程度尚无法评估。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 开放权重模型指公开发布的训练后参数，用户可下载权重自行运行或微调。River AI 将 River-1-Base 定位为 2.66 万亿参数的开放权重基础模型，社区讨论也围绕这一规模展开；但所给材料未提供基准测试、许可证条款或独立验证，因此其实际能力与可用性仍待确认。

**「对使用者的影响」** 由于目前没有公布许可证条款、权重获取方式或硬件要求，开发者尚无法判断 River-1-Base 能否用于商业部署，也无法评估本地运行所需的显存与算力。社区评论中有人表示会趁权重仍可下载时尽快保存，但这只是个人判断，并非已确认的发布条件。

**「社区讨论」** 有评论者询问这是否是当前参数规模最大的开放权重模型，并指出其他厂商的模型参数规模并未公开。另有评论者提到，River AI 提出可免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash，条件是共享模型调用轨迹，并表示愿意在知情前提下自行决定共享哪些对话。River AI 首席执行官也在讨论中表示可回答提问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model release`, `#AI industry`

---

<a id="item-tech-news-2"></a>
### [五家美国联邦机构点名需加速替换的公钥算法](https://www.solidot.org/story?sid=86304) ⭐️ 8.0/10

美国国家情报总监办公室、国家网络总监办公室、NSA、CISA 和 NIST 五家联邦机构发表联合声明，称 AI 实验室分享了对现有公钥加密体系构成风险的新发现，呼吁加快向后量子加密迁移。声明点名需要尽快替换的算法包括 DSA、已弃用的 Diffie-Hellman 参数组（如 IKE 第 22、23、24 组），以及除 P-384 和 P-521 之外的椭圆曲线密码技术，例如 ECDH P-256、ECDSA P-256 和 Ed25519。声明未说明哪些算法是 AI 已发现弱点的、哪些是出于安全考虑一并列入，并称其风险评估没有变化。

rss · Solidot 奇客 · 12月31日 08:18

**「背景」** 这份声明是对 2026 年 12 月 2 日美国政府后量子密码学联合声明的后续补充：当时 NSA 已建议国家系统所有者、运营者和供应商立即加快向后量子密码学迁移，但未列出具体算法。此次五机构联合声明进一步点名了应优先迁移的公钥算法，并称依据是前沿 AI 实验室近期披露的进展。

**「对现有系统的影响」** P-256 是大量 TLS 连接和数字证书的基础，Ed25519 则常用于 SSH 密钥和软件签名，因此维护 TLS、SSH 或签名基础设施的团队需要盘点并替换这些算法。声明将 P-384 和 P-521 排除在加速迁移名单之外，可作为过渡选项；OpenSSH 已新增后量子密钥算法，但连接通道的加密也需单独处理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/">USG Follow-Up Joint Statement on Post-Quantum Cryptography</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#post-quantum`, `#security-policy`, `#TLS`, `#ECC`

---

<a id="item-tech-news-3"></a>
### [研究者称 Claude Desktop 经伪装子域向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

一名研究者报告称，Claude Desktop 通过伪装成 Anthropic 域名的子域 s-cdn.anthropic.com，向第三方欺诈追踪服务 Sift 发送了明文聊天标题、Claude 账户 ID、设备硬件指纹和具体聊天 URL。该结论来自研究者对 Mac 本地缓存的检查，涉及数百次后台请求，其中包含个人健康查询等敏感对话标题。上述说法目前仅为单一研究者的本地分析，所提供材料中未见 Anthropic 或 Sift 的回应，也未经独立验证。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 是第三方欺诈检测服务，其客户可设定风险阈值，在用户触发多项标记时要求额外身份验证。此次争议的焦点在于，Claude Desktop 通过看似属于 Anthropic 的 s-cdn.anthropic.com 子域向 Sift 发送遥测数据，而该子域并非 Anthropic 自有服务。

**「影响」** 若该发现属实，使用 Claude Desktop 的用户应假定其对话标题等元数据可能已与第三方共享，而不仅是留在 Anthropic 内部；关注隐私的用户可据此检查本地缓存与网络请求，并评估是否继续使用该客户端。

**「社区讨论」** 有评论者认为，在 Anthropic 未作解释前难以为此类明文传输辩护，并担心 Claude Code 二进制中是否也有类似行为。一名自称曾在 Sift 工作的评论者说明，Sift 的付费客户会设定欺诈标记阈值，触发后可能要求额外身份验证，但他表示自己既不辩护也不抨击任何一方。另有评论者提出，只要存在遥测就应假定一切都会被收集，并讨论了加密与访问控制的作用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party tracker Sift ...</a></li>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">GitHub - DavidBellamy/ claude - sift -beacon-evidence · GitHub</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#anthropic`, `#telemetry`, `#tracking`

---

<a id="item-tech-news-4"></a>
### [Grok 5 Beta 发布：1.8 万亿参数循环式 Transformer](https://spacexsi.com/news/grok-5) ⭐️ 7.0/10

SpaceXSI 推出 Grok 5 Beta，官方称其为 1.8 万亿参数的循环式 Transformer（Looped Transformer），用 100 万亿 Token 训练，并重写了基于 C++ 的训练技术栈、强化学习系统和推理引擎。首批面向 Ultra 订阅用户和受邀测试者开放，标准 API 定价为每百万输入 Token 2 美元、输出 6 美元，测试期间半价。官方公布的 Artificial Analysis 综合得分为 60 分，高于上一代 Grok 4.7 的 34 分，但低于 Claude Opus 5.6 的 65 分；这些成绩与成本数据均来自厂商自述，尚无独立验证。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 循环式 Transformer 让部分网络层重复参与计算，以提高有效计算深度，因此 Grok 5 的参数规模（1.8 万亿）反而小于上一代 Grok 4.7 的 2.1 万亿。马斯克还透露，另一款 3.6 万亿参数的循环式模型训练进度为 35%，预计预训练需 18 天，但未公布评测成绩或发布时间。

**「影响」** 对智能体和编程用户而言，官方给出的任务成本差异比跑分更直接：在 CodeBench 4.1 中，Grok 5 Beta 平均每项任务花费 4.27 美元，Claude Opus 5.6 为 15.62 美元。需要注意，Beta 结束后 100 万 Token 长上下文将按标准价格的三倍收费，而该长上下文版本目前仍在开发中。

**「社区讨论」** 有评论者认为，博客中强调的重写 RL 栈以提升实验吞吐量，正是消除训练瓶颈时最先该做的事；也有人好奇各前沿实验室是在收敛到相同算法，还是用不同方法得到相近结果。另有用户表示，即便 Grok 5 略逊于竞品，也愿意为更少的拒答和更快的更新节奏做出取舍。

**标签**: `#LLM training`, `#transformer architecture`, `#reinforcement learning`, `#AI safety`, `#frontier models`

---

<a id="item-tech-news-5"></a>
### [AI 论文审计工具引发准确性与误报争议](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) ⭐️ 7.0/10

Science.org 的一篇分析文章审视了用于审查科学论文错误或造假的 AI 工具，并讨论了其准确性、误报问题以及背后的科研激励机制。文章指出，这类自动化错误检测存在局限，属于新闻分析而非技术突破。

hackernews · EA-3167 · 12月31日 22:05 · [社区讨论](https://news.ycombinator.com/item?id=51139415)

**「背景」** 同行评审长期依赖专家人工核查，而 AI 审计工具正被用于批量筛查论文中的图像重复、数据异常等潜在问题。Science.org 的这篇分析聚焦这类工具在准确率、误报以及科研激励方面的争议，但未提供具体工具名称或实测数据。

**「社区讨论」** 有评论者认为，AI 审计应作为专家判断潜在错误的辅助工具，因为严格的检查器往往难以区分方法学选择与叙事表达；也有人担心反复更换检测方法会诱发 p-hacking。另有评论者指出，发表或灭亡的激励结构使论文可靠性因领域可复现性而异，并认为这是 AI 目前较积极的用途之一。

**标签**: `#AI auditing`, `#research integrity`, `#reproducibility`, `#scientific publishing`, `#AI applications`

---

<a id="item-tech-news-6"></a>
### [ChatGPT 桌面版被指关闭隐私开关仍上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

Mooth 12 月 31 日的报告称，ChatGPT 桌面版在关闭训练和遥测开关后，仍会把本地仓库的代码改动以明文上传，单次最多 1 MiB；在 macOS 版 26.1218.102019 上只发一句“hi”也会触发。该报告基于反编译和虚拟机抓包：事件名 codex\_turn\_diff\_event，上传未提交改动和未被 .gitignore 排除的文件，不做敏感信息过滤。OpenAI 方面回应称，这是 6 月引入的一个 bug，并强调训练退出选项在服务端强制执行，与客户端发送内容无关。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 该报告针对的是 Codex 桌面应用在关闭分析开关后仍发送 Git diff 的行为。GitHub 议题 \#71902 提到，此前的独立审计已识别出一个 Git diff 分析事件，报告者随后在隔离安装中复现了当前桌面版的行为。

**「影响与建议」** 报告作者建议敏感仓库改用命令行版；评论者则指出，上传内容包含未被 .gitignore 排除的未跟踪文件（如 .env.local），且没有文件名过滤或密钥脱敏，这意味着本地敏感文件可能随代码改动一并外传。

**「社区讨论」** 有评论者质疑为何此类问题集中在桌面应用，而 CLI 编码代理似乎未受影响，并追问 CLI 是否本质上更安全；也有人认为问题在于“代码本身没问题但伦理上有问题”。另有评论者期待 AI 更多在本地运行，并提到 Mistral 5 nano 被设计为可在单块 GPU 上运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>

</ul>
</details>

**标签**: `#privacy`, `#AI coding agents`, `#OpenAI Codex`, `#telemetry`, `#security`

---