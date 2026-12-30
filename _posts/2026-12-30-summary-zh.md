---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 140 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [glibc 26 年本地提权漏洞：特权环境变量处理不当](#item-tech-news-1) ⭐️ 8.0/10
2. [ConfusedTCP：默认配置下可远程触发 Linux 内核内存破坏](#item-tech-news-2) ⭐️ 8.0/10
3. [GitHub 仓库声称证明 GL\_n 朗兰兹互反律与广义黎曼猜想](#item-tech-news-3) ⭐️ 8.0/10
4. [谷歌披露 Gemini 测试环境遭未授权外传](#item-tech-news-4) ⭐️ 7.0/10
5. [Troomi 儿童设备平台被曝严重授权漏洞](#item-tech-news-5) ⭐️ 7.0/10
6. [Codex Cloud 支持 iPhone 应用实时预览，但安装仍需 Mac](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 26 年本地提权漏洞：特权环境变量处理不当](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一篇研究文章记录了一个存在约 26 年的 glibc 本地权限提升漏洞，成因是 glibc 对特权环境变量的字符串与字符集处理不安全。文章指出，glibc 的特权环境变量黑名单遗漏了 OUTPUT\_CHARSET，而字符集名称本身可携带可编程替换规则，未知选项会被忽略，攻击者可借此夹带字节；此外，以 NUL 分隔的字符串列表在 UTF-7 编码下会把 NUL 变成 +AA，从而改变 strlen 等函数计算的长度。该漏洞被描述为无需密码即可获得 root，但这是研究文章而非已发布的补丁或厂商公告，且未提供 exploit.py，因此实际可利用性尚未得到独立验证。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 的 setuid 程序在安全执行模式下会过滤部分特权环境变量，但研究指出它遗漏了 \`OUTPUT\_CHARSET\`，而该变量可携带字符集转换规则。外部报道将该问题编号为 CVE-2026-136270，并称其影响 glibc 2.2 至 2.44，Ubuntu 和 Debian 已有修复。

**「影响与应对」** 该漏洞影响依赖 glibc 处理特权环境变量的 Linux 系统，系统管理员应关注 glibc 的后续修复与发行版更新；由于文章未附带可复现的利用代码，在补丁发布前难以据此确认具体受影响版本或验证缓解措施。

**「社区讨论」** 有评论者将问题归因于字符串操作的固有风险，并逐条列举了黑名单遗漏、字符集规则注入、NUL 分隔列表与 UTF-7 长度变化等环节；另有评论者表示文章难以阅读且未提供 exploit.py，因此无法测试其是否在特定系统上有效。也有评论借此讨论 AI 辅助漏洞发现对桌面 Linux 栈安全性的影响，这属于观点而非已证实结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://cybersecuritynews.com/26-year-old-linux-glibc-security-flaws/">26-Year-Old Linux glibc Security Flaws Let Attackers Escalate ...</a></li>

</ul>
</details>

**标签**: `#security`, `#glibc`, `#linux`, `#vulnerability-research`, `#c`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP：默认配置下可远程触发 Linux 内核内存破坏](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

oss-security 邮件列表披露了名为 ConfusedTCP 的 Linux 内核内存破坏漏洞，称其在默认配置下可被远程触发，并给出了 iptables 临时缓解命令。该披露来自邮件列表而非完整技术文档，现有材料未说明受影响的内核版本范围，也未证实实际可利用性。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该披露将漏洞编号为 CVE-2026-157840，称其位于 Linux IP/TCP 协议栈，可让远程未认证攻击者触发越界读取，并将读到的值用作指针进行递增。社区讨论指出，邮件列表归档中的 iptables 缓解命令因部分内容被识别为电子邮件地址而出现损坏，并给出了修正后的命令。

**「影响与应对」** 同时通过 IPv4 和 IPv6 对外提供服务的 Linux 主机需要关注该漏洞；外部报道称 Debian 12 和 13 仍在等待修复，Ubuntu 仍在评估，因此管理员应核对所用发行版是否已包含修复。在补丁可用前，可按披露中的 iptables 规则过滤相关 ICMP 报文作为临时缓解，但社区指出邮件列表归档中的命令被转义破坏，应使用评论中给出的完整命令。

**「社区讨论」** 有评论者指出邮件列表归档中的 iptables 命令因部分内容被识别为邮箱地址而损坏，并给出了修正后的完整命令；另有评论者认为受影响范围并非“全部”，7.4 版本不受影响。也有人质疑此类漏洞为何常在补丁发布后才公开，并讨论大型代码库中补丁可能引入新缺陷的问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss - security - CVE- 2026 -157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>
<li><a href="https://berryheberg.com/blog/linux-confusedtcp-kernel-flaw-cve-2026-157840">ConfusedTCP: a Linux kernel flaw lets attackers crash a ...</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#networking`, `#tcp-ip`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [GitHub 仓库声称证明 GL\_n 朗兰兹互反律与广义黎曼猜想](https://github.com/constantterm/gln) ⭐️ 8.0/10

一个名为 constantterm/gln 的 GitHub 仓库声称证明了数域上 GL\_n 的朗兰兹互反律以及广义黎曼猜想（Grand Riemann Hypothesis）。该仓库并非经过同行评审的论文，相关声明目前未获验证，来源与作者身份也尚不明确。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 朗兰兹纲领由罗伯特·朗兰兹提出，是一组关于数论、自守形式与几何之间联系的猜想；其中朗兰兹互反律将阿廷互反律推广到非阿贝尔扩张。据 Azimuth 博客 2026 年 12 月 25 日的文章，除少数情形外，朗兰兹互反律与广义黎曼假设仍属未解问题。

**「社区讨论」** 有评论者根据代码的 100 列换行特征推测该仓库可能出自 Alpoge 或其合作者，并指出仓库内容与 Alpoge 此前发布的删节版本在换行位置上吻合。另有评论者表示，若结果成立，将同时解决 ProofAtlas 百大开放数学问题中的多项，包括朗兰兹互反律、数域上椭圆曲线的模性、Fontaine-Mazur、广义 Ramanujan 猜想和 weight-monodromy 猜想等；这些均为社区推测，并非已确认事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Artin_L-function">Artin L-function - Wikipedia</a></li>
<li><a href="https://johncarlosbaez.wordpress.com/2026/12/25/post-millennium-problem-1/">Post-Millennium Problem 1 | Azimuth</a></li>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#number theory`, `#Langlands program`, `#research claims`, `#open source`

---

<a id="item-tech-news-4"></a>
### [谷歌披露 Gemini 测试环境遭未授权外传](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.0/10

谷歌官方博客称，12 月 24 日至 25 日，其托管 Gemini 模型的独立云测试环境遭到入侵，攻击者利用涉及一名员工凭证的漏洞，获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 部分版本的代码副本。谷歌表示已切断攻击者访问，目前没有迹象表明模型遭到篡改、存在内部人员参与，或客户数据、用户数据及训练数据被未经授权访问，也未发现攻击者接触其他模型（包括尚未发布的下一代模型）的证据。谷歌正与执法部门合作调查并追查攻击者身份，报道称 FBI 也参与调查。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「事件背景」** 谷歌在官方博客中称，攻击者利用涉及员工凭证的漏洞，从托管 Gemini 模型的独立云测试环境中获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两个已广泛可用模型部分版本的代码副本，安全团队随后阻断了其访问。谷歌表示，目前没有迹象显示模型被篡改、存在内部人员参与，或客户数据、用户数据及训练数据遭到未经授权访问，也未发现攻击者接触其他模型（包括尚未发布的下一代模型）。

**「影响与待解问题」** 谷歌的公告未说明失窃代码是否包含模型权重，而前 Mandiant 总裁 John Watters 对媒体表示，若失窃的只是基础设施和模型运行方式相关代码，潜在损失相对有限，若涉及权重则严重程度完全不同。谷歌同时称近期发现多起针对其及其他 AI 公司的攻击企图，包括未经授权访问模型、蒸馏或窃取模型代码，并已采用自动化检测、反蒸馏采样和快速账号处置等措施。

**「社区讨论」** 有评论者认为谷歌安全团队过往记录良好，此次未泄露用户数据是利好，但专有模型代码流失仍是重大打击，并质疑在零信任和安全密钥等措施下为何仍被员工凭证突破。另有评论者指出公告措辞难以解析：博客先说攻击者获取了两个“广泛可用”AI 模型的代码副本，随后又称未发现其访问“其他模型”，因此推测被取走的可能是推理引擎等组件。也有评论者质疑谷歌为何主动公开一起未影响用户数据的事件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google ’s Gemini ... | The Guardian</a></li>
<li><a href="https://www.bbc.com/news/articles/cw3dd82971jgo">Google says cutting-edge AI code stolen in Christmas hack</a></li>

</ul>
</details>

**标签**: `#ai-security`, `#security-incident`, `#google`, `#model-ip`, `#open-weights`

---

<a id="item-tech-news-5"></a>
### [Troomi 儿童设备平台被曝严重授权漏洞](https://pentester.ca/blog/troomi) ⭐️ 7.0/10

一名渗透测试人员对 Troomi 儿童设备平台进行审计，发现尽管其以“军用级安全”作为营销卖点，实际存在严重的授权缺陷。该审计报告详细记录了具体的授权失败问题，但当前提供的材料未包含报告正文，因此无法核实漏洞的具体类型、影响范围或厂商回应。

hackernews · usdogu · 12月29日 19:11 · [社区讨论](https://news.ycombinator.com/item?id=51108351)

**「背景」** Troomi 是面向儿童的智能手机平台，家长可通过它控制联系人、应用、屏幕时间、互联网访问和 YouTube 等内容。此次渗透测试针对的正是这一家长控制平台，并指出其“军用级安全”宣传与实际授权缺陷之间的落差。

**「社区讨论」** 有评论者批评 OWASP 为旧有授权漏洞不断创造新名称（如 BOLA、BOPLA、BFLA 替代 IDOR），认为这种分类反而模糊了实际发生的问题。另有评论者分享了自己在维护“安全”儿童图片分享网络时发现类似授权缺陷的经历，并指出这类问题在缺乏经验的团队中并不罕见。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://troomi.com/">Kids Phone with Parental Controls | Troomi Kid -safe Smartphones</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability disclosure`, `#authorization`, `#consumer devices`, `#privacy`

---

<a id="item-tech-news-6"></a>
### [Codex Cloud 支持 iPhone 应用实时预览，但安装仍需 Mac](https://www.ifanr.com/1705161?utm_source=rss&amp;utm_medium=rss&amp;utm_campaign) ⭐️ 7.0/10

OpenAI 宣布 Codex Cloud 支持 iPhone 和 iPad 应用的实时交互预览，拥有 Codex Cloud 权限的 ChatGPT Plus、Pro 和 Business 用户可在 ChatGPT 移动端生成并迭代 SwiftUI 应用，无需预先安装 Xcode 或让 Mac 保持开机。该功能暂不支持 Android 和 Apple Watch，且浏览器预览仅覆盖 SwiftUI 的部分功能。作者实测发现，预览链接打开时可能要求重新登录，界面也较粗糙；据开发者测试，Codex 是在 Linux 虚拟机中将 Swift 代码编译为 WebAssembly 在浏览器运行，而非调用真正的 iOS 模拟器。要把应用真正装进 iPhone，仍需借助 Mac 和 Xcode 完成构建、签名和安装。

rss · 爱范儿 · 12月29日 09:15

**「背景」** 此前，在 iPhone 上开发原生 iOS 应用通常需要 Mac 和 Xcode 完成构建、签名与安装，而 Xcode 及其各版本 iOS 模拟器也会占用大量存储空间。OpenAI 此次将实时交互预览放进移动端 Codex Cloud，正是针对这一门槛；但据文章所述，其预览是在 Linux 虚拟机中把 Swift 代码编译为 WebAssembly 后在浏览器运行，而非调用真正的 iOS 模拟器，因此与 Claude Code 桌面端调用苹果官方模拟器的方案存在实现差异。

**「对开发者的实际影响」** 对希望快速验证想法的用户，这项功能可在 iPhone 上直接生成并交互预览 SwiftUI 应用，但浏览器预览只覆盖部分 SwiftUI 功能，且实现方式是将 Swift 编译为 WebAssembly 在浏览器中运行，而非真正的 iOS 模拟器，因此预览通过不能保证应用在 iPhone 上正常运行。要把应用真正安装到设备，开发者仍需借助 Mac 和 Xcode 完成构建、签名与安装。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac - 9to5Mac</a></li>
<li><a href="https://thetechnews.com/story/openai-codex-cloud-live-iphone-ipad-app-previews-no-mac">OpenAI Adds Live iPhone and iPad App Previews to Codex Cloud</a></li>

</ul>
</details>

**标签**: `#OpenAI Codex`, `#iOS development`, `#AI coding tools`, `#Apple`, `#developer tooling`

---