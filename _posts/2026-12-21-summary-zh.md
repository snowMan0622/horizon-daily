---
layout: default
title: "Horizon Summary: 2026-12-21 (ZH)"
date: 2026-12-21
lang: zh
---

> 从 102 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [OpenAI 宣称证明 BSD 秩猜想并公开 Lean 形式化](#item-tech-news-1) ⭐️ 9.0/10
2. [Emby Server 字幕转换接口曝未授权参数注入漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [研究者披露 Gemini 聊天标题实时泄露漏洞](#item-tech-news-3) ⭐️ 7.0/10
4. [17 年 macOS 压缩标志缺陷：可清标志而不解压](#item-tech-news-4) ⭐️ 7.0/10
5. [TypeScript 新 Content Mapper API 引发工具链讨论](#item-tech-news-5) ⭐️ 7.0/10
6. [无矩阵乘法模型在 Loihi 2 上降低推理能耗逾 96%](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 宣称证明 BSD 秩猜想并公开 Lean 形式化](https://www.alphaxiv.org/pdf/2612.birch-and-swinnerton-dyer-rank-conjecture) ⭐️ 9.0/10

OpenAI 于 12 月 19 日发布一篇 896 页预印本，宣称证明了有理数域 Q 上所有椭圆曲线的 BSD 秩等式，即 E\(Q\) 的秩等于 L\(E,s\) 在 s=1 处的零点阶数，并在 GitHub 公开配套的 Lean 形式化文件与数百万行证明代码。同批成果还包括数域上阿贝尔簇的 Tate–Shafarevich 群有限、Q 上椭圆曲线 L 函数的黎曼猜想，以及全局函数域上的完整 BSD 公式；高阶对称幂的推广不在形式化范围内。该论文由 OpenAI 内部未公开模型产出，目前仍是预印本，尚未经过独立数学家和克雷数学研究所的确认。

telegram · zaihuapd · 12月20日 01:54

**「背景」** BSD 猜想由 Birch 和 Swinnerton-Dyer 在 20 世纪 60 年代通过数值实验提出，将椭圆曲线上有理点的代数结构与对应 L 函数的解析性质联系起来；克雷数学研究所将其列为七个千禧年大奖难题之一。此次 OpenAI 宣称证明的是该猜想中与千禧年大奖正式表述对应的秩等式部分，更精细的 BSD 公式仍有待研究。

**「影响与待验证事项」** 若证明成立，Tunnell 的同余数判定方法将补上对 BSD 秩猜想的依赖，成为完整判定标准；OpenAI 还宣称给出一种保证终止的算法，可计算任意有理数域上椭圆曲线的秩并找到其自由部分的一组有理点。由于论文未经独立审阅，且 Lean 形式化覆盖范围有限，这些结论在获得外部验证前应视为待确认。

**标签**: `#formal verification`, `#Lean`, `#mathematics`, `#AI research`, `#cryptography`

---

<a id="item-tech-news-2"></a>
### [Emby Server 字幕转换接口曝未授权参数注入漏洞](http://4.10.2.0/) ⭐️ 8.0/10

GitHub 安全通告披露，Emby Server 的未授权字幕转换接口存在参数注入漏洞，攻击者可通过特制请求向 ffmpeg 注入参数。该问题可进一步影响内置 AC-4 解码器，造成堆越界写，并实现任意文件写入或控制流劫持。通告称，在 Emby Server 4.10.2.0 上已验证无凭据的确定性利用链，可创建或截断服务用户可写路径下的文件，并通过重置配置进入启动向导、获取管理员权限，最终以服务用户身份执行代码。

telegram · zaihuapd · 12月20日 11:18

**「背景」** Emby Server 的字幕转换功能依赖 ffmpeg 处理字幕，而该接口在通告所述版本中无需身份验证即可访问。GitHub 发布记录显示，Emby 后续版本已更新至 ffmpeg 8.0，但通告未说明该更新是否修复此漏洞。

**「影响范围」** 受影响范围包括任何可访问 HTTP 端口的部署；由于利用链无需凭据，暴露在公网或不可信网络中的 Emby Server 实例风险最高，管理员应限制端口访问并关注修复版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/MediaBrowser/Emby.Releases/releases">Releases · MediaBrowser/ Emby .Releases · GitHub</a></li>

</ul>
</details>

**标签**: `#security vulnerability`, `#remote code execution`, `#Emby Server`, `#ffmpeg`, `#self-hosted software`

---

<a id="item-tech-news-3"></a>
### [研究者披露 Gemini 聊天标题实时泄露漏洞](https://paul.koeck.dev/writeups/gemini-chat-titles) ⭐️ 7.0/10

一名安全研究者撰文称，他获得了一个可实时查看他人 Gemini 聊天标题的数据流，并披露了该漏洞的修复时间线为 70 天，最终获得 31,337 美元赏金。该文属于单一厂商的漏洞报告，未提供独立验证；现有材料也未说明受影响的是仅限个人账号，还是包含企业账号。

hackernews · sdko · 12月20日 19:52 · [社区讨论](https://news.ycombinator.com/item?id=50980867)

**「背景」** 该漏洞报告涉及 Google Gemini 的聊天标题数据，作者称其获得了实时标题流，并记录了 70 天的修复周期和 31,337 美元赏金。评论者进一步追问受影响范围是否仅限使用 @gmail.com 的消费者账户，还是也包含企业账户，但现有材料未给出明确结论。

**「影响与关注点」** 聊天标题可能包含用户输入的敏感信息，因此该漏洞的暴露范围直接关系到隐私风险；评论者特别关注企业账号是否也在泄露范围内，并建议向 Google 客户代表确认。

**「社区讨论」** 有评论者对知名公司生产环境中出现此类简单安全缺陷表示惊讶，也有人认为 70 天的修复周期过长。另有评论者质疑 31,337 美元赏金相对于问题严重性偏低，并追问泄露是否仅限个人 Gemini 实例、是否波及企业账号。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50980867">I got a live feed of everyone&#x27;s Gemini chat titles | Hacker News</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability disclosure`, `#Google Gemini`, `#privacy`, `#bug bounty`

---

<a id="item-tech-news-4"></a>
### [17 年 macOS 压缩标志缺陷：可清标志而不解压](https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug) ⭐️ 7.0/10

一篇技术博客记录了一个存在约 17 年的 macOS 文件系统缺陷：文件系统压缩标志可以在文件未被解压的情况下被清除。文章将其追溯到 HFS 压缩机制，并讨论该机制在 APFS 上的兼容性。由于没有提供原文内容，具体触发路径、受影响的 macOS 版本和修复状态无法从现有材料确认。

hackernews · todsacerdoti · 12月20日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50979750)

**「背景」** HFS 压缩通过资源叉保存压缩数据，并以文件标志标识压缩状态；这一设计早于 APFS。评论者指出，该机制在向 APFS 过渡时仍被保留，而 APFS 的克隆文件与内联压缩的配合并不理想。

**「影响」** 对依赖 POSIX 文件 API 或直接操作文件标志的工具而言，压缩状态可能不再透明：评论者报告曾遇到类似 HFS 压缩文件问题，并被告知修改标志需采用兼容方式。

**「社区讨论」** 有评论认为问题根源不在尝试设置标志的 install\(1\)，而在文件系统允许清除压缩标志却不解压文件；也有人质疑 Apple 为何在 APFS 中保留资源叉式 HFS 压缩，并指出克隆文件与内联压缩的兼容性问题。另有评论回忆 Snow Leopard 压缩文件在 Leopard 上显示为零大小，推测这是为兼容性做出的取舍。

**标签**: `#macOS`, `#filesystem`, `#APFS`, `#HFS compression`, `#systems engineering`

---

<a id="item-tech-news-5"></a>
### [TypeScript 新 Content Mapper API 引发工具链讨论](https://colinhacks.com/essays/typescript-content-mappers) ⭐️ 7.0/10

Colin McDonnell 的评论文章认为，TypeScript 新增的 Content Mapper API 值得关注，因为它支持将 SQL 等外部数据格式映射为 TypeScript 类型，可能影响 ORM 和类型安全工具的设计。文章属于观点性论述，而非官方发布公告；关于其对 ORM 和工具生态的影响仍属推测。

hackernews · colinmcd · 12月20日 07:48 · [社区讨论](https://news.ycombinator.com/item?id=50974454)

**「背景」** Horizon 12 月 11 日的日报曾报道，TypeScript 7.1 将 Content Mappers 作为内置于 tsc 的第一方插件系统引入，用于为 SQL、CSS Modules、Vue 和 GraphQL 等非 TypeScript 文件提供类型。根据 TypeScript 官方文档，内容映射器会把这些文件转换为虚拟 TypeScript 文件，使编译器能够对其进行分析和诊断，并支持跳转定义、悬停和重命名等编辑器操作。

**「社区讨论」** 有评论者指出，Java 的 Manifold 已提供类似能力，并开箱支持 SQL、GraphQL、JSON 和 XML；也有人认为 SQL 映射器可能减少对部分 ORM 的需求，并简化 ORM 本身。另有评论者提醒，跨上下文共享类型可能成为反模式，因为不同上下文对可选性和联合类型的需求并不一致。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://colinhacks.com/essays/typescript-content-mappers">TypeScript&#x27;s new Content Mapper API is a big deal</a></li>
<li><a href="https://www.typescriptlang.org/docs/handbook/content-mappers/introduction.html">TypeScript: Documentation - Content mappers</a></li>

</ul>
</details>

**标签**: `#TypeScript`, `#type systems`, `#ORMs`, `#SQL`, `#developer tooling`

---

<a id="item-tech-news-6"></a>
### [无矩阵乘法模型在 Loihi 2 上降低推理能耗逾 96%](https://www.ithome.com/1/044/876.htm) ⭐️ 7.0/10

加州大学圣克鲁兹分校研究人员报告，他们用三值权重（-1、0、+1）的加减运算和 MLGRU 循环机制替代矩阵乘法与自注意力，并在英特尔 Loihi 2 神经形态芯片上运行大语言模型推理。团队负责人杰森·埃什拉吉安称，与 GPU 上同等规模的 Transformer 模型相比，这些模型的能耗降低 96% 以上，且内存开销更小。研究团队已构建 3.7 亿、13 亿和 27 亿参数三款模型；在六项基准测试中平均准确率为 49.9%，传统模型为 50.7%。该报道未提供基准测试细节、模型规模对应的具体能耗数据或同行评审状态，因此 96% 这一数字尚无法独立评估。

rss · IT之家 · 12月21日 01:03

**「背景」** 加州大学圣克鲁兹分校与英特尔实验室此前已提出可扩展的无矩阵乘法语言模型架构，用三值权重和逐元素门控卷积替代矩阵乘法，并在 27 亿参数规模下保持有竞争力的语言建模表现。此次报道的 MLGRU 循环机制与 Loihi 2 神经形态芯片测试，是在这一路线上的进一步实现。

**「潜在影响」** 若该结果在更大模型和实际负载下成立，这类架构可能让智能手机、可穿戴设备等终端在本地运行大语言模型，并减少对云端推理的依赖；研究团队还提出其可用于超大型数据中心以降低电力与内存芯片需求。不过，当前证据仅覆盖最高 27 亿参数的模型和六项基准测试，距离通用部署仍有待验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alphaxiv.org/overview/2406.02528">Scalable MatMul - free Language Modeling | alphaXiv</a></li>
<li><a href="https://paperswithcode.co/paper/2406.02528">Scalable MatMul - free Language Modeling ... | Papers with Code</a></li>

</ul>
</details>

**标签**: `#neuromorphic computing`, `#LLM inference`, `#energy efficiency`, `#Intel Loihi 2`, `#research`

---