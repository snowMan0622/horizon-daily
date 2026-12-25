---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 138 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [上游 anacron 自 2025 年 12 月起被植入后门](#item-tech-news-1) ⭐️ 8.0/10
2. [研究人员披露基于 TLS 漏洞的零点击 AirDrop 攻击链](#item-tech-news-2) ⭐️ 8.0/10
3. [卡巴斯基：iPhone 零点击漏洞工具包转向普通用户](#item-tech-news-3) ⭐️ 8.0/10
4. [IBM 大型机为何仍在运行：架构与可靠性解析](#item-tech-news-4) ⭐️ 7.0/10
5. [Arm Hackintosh 搭配 AMD RDNA3 定制 Metal 驱动](#item-tech-news-5) ⭐️ 7.0/10
6. [荷兰法院下令禁售 Meta 智能眼镜](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [上游 anacron 自 2025 年 12 月起被植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

oss-security 报告称，上游 anacron 自 2025 年 12 月起被植入后门，受影响版本为 2.3-46 至 2.3-53。社区讨论指出，该后门需要本地条件才能触发，作用范围限于本地权限提升，且从 /tmp 读取载荷，因此攻击者至少需要具备写入文件的能力。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是用于在系统未持续运行时补跑定时任务的工具，常随桌面和笔记本环境安装。oss-security 的审计报告称，上游 anacron 2.3-46 至 2.3-53 存在后门，可让攻击者以 root 身份运行一个匹配特定 SHA-256 哈希的 4KB 载荷。

**「受影响用户与处置」** 运行 anacron 2.3-46 至 2.3-53 的主机需要升级或回退到修复版本；Debian 已在 unstable 上传 2.3-53.1 修复，而 Ubuntu 26.10 和 Kali 曾发布受影响版本。由于利用需要本地用户能在 /tmp 写入符合特定 SHA-256 哈希的内容，风险主要限于具备本地访问条件的系统，但 Ubuntu 26.10 桌面默认安装 anacron，相关用户应优先核查。

**「社区讨论」** 有评论者指出，Debian 稳定版（trixie 为 2.3-43）不受影响，但 Ubuntu 26.10 和 Kali Linux 曾发布受影响版本，Ubuntu 26.10 桌面版及 Debian testing 的 live 镜像默认安装了 anacron。另有评论者质疑为何这一对老旧稳定软件包的大幅改动会被合并，并认为后门仅限本地提权、且依赖 /tmp 写入，显得目标不明确；还有人提醒，若后门已运行，按 4096 字节查找 /tmp 文件可能失效，因为 anacron 会添加邮件头使文件变大。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://hol.org/blog/debian-anacron-backdoor">Debian anacron backdoor in 2.3-46 to 2.3-53 runs payloads as root</a></li>
<li><a href="https://github.com/advisories/GHSA-c8jf-mr46-qv4x">anacron 2.3-46 through 2.3-53, including 2.3-50ubuntu1 in ...</a></li>
<li><a href="https://brandefense.io/security-news/anacron-package-backdoor-debian-response/">anacron package backdoor: Debian Fix and Scope - Brandefense</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#backdoor`, `#anacron`, `#linux-packaging`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [研究人员披露基于 TLS 漏洞的零点击 AirDrop 攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

研究人员描述了一条完整的零点击 AirDrop 攻击链，将 AirDrop/TLS 身份伪造漏洞与 PDF 查看器漏洞串联使用。该研究指出，开启 Lockdown Mode 后设备不会自动接收文件，而是先询问用户，但伪造的身份仍然有效，请求可能看起来来自用户自己的设备或某个联系人。研究还提到，团队保留了三个关键 iOS 漏洞，其中包括一个沙箱逃逸漏洞。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** AirDrop 是苹果设备间基于近距离无线传输的文件共享协议，其身份验证依赖 TLS 证书校验。Calif 的研究将 TLS 校验缺陷与 PDF 查看器漏洞串联，形成无需用户交互的完整攻击链；据其说明，开启 Lockdown Mode 后设备不会自动接收文件，但伪造的身份仍可生效。

**「影响与缓解」** 对 iOS 用户而言，Lockdown Mode 可以阻止文件被自动接收，但无法阻止攻击者伪造 AirDrop 身份，因此用户仍需对看似来自自己设备或联系人的文件请求保持警惕。

**「社区讨论」** 有评论者质疑 iOS 为何频繁受到 PDF 查看器类漏洞影响，并认为该组件应被放入沙箱；另一名评论者指出这类 PDF 漏洞并非 iOS 独有，但与 AirDrop 漏洞组合后后果严重。还有评论者询问研究人员是否已向 Apple 披露其保留的三个关键 iOS 漏洞，包括沙箱逃逸漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">AirDrop Me If You Can - calif.io</a></li>
<li><a href="https://www.startuphub.ai/ai-news/artificial-intelligence/2026/calif-builds-a-0-click-airdrop-chain-on-ios-27-3">Calif builds a 0-click AirDrop chain on iOS 27.3 - startuphub.ai</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#AirDrop`, `#exploit-chain`, `#TLS`

---

<a id="item-tech-news-3"></a>
### [卡巴斯基：iPhone 零点击漏洞工具包转向普通用户](https://www.ithome.com/1/047/247.htm) ⭐️ 8.0/10

卡巴斯基 GReAT 披露，原本用于针对高价值目标的 iPhone 漏洞利用工具包 Coruna 和 DarkSword 已被牟利型攻击者用于攻击普通用户，主要目的是窃取社交账号和加密货币。Coruna 覆盖 iOS 13 至 17，DarkSword 覆盖 iOS 18；攻击利用 WebKit 漏洞，用户无需安装软件、授予权限或点击链接，只要加载含恶意代码的网页就可能中招，且已观察到攻击直接从 Instagram 应用内发起。被盗账号可用于发送垃圾信息、诱骗好友转账和继续传播恶意链接，目标钱包包括 Coinbase Wallet、MetaMask、imToken、TokenPocket、TronLink 和 Trust Wallet，恶意程序还能获取照片、文件、剪贴板、录音和 Keychain 内容。苹果已修复相关漏洞，卡巴斯基建议升级到最新版 iOS 并在安装补丁后立即重启设备。

rss · IT之家 · 12月24日 23:14

**「背景」** 卡巴斯基 GReAT 将 Coruna 和 DarkSword 描述为原本面向情报机构、针对高价值目标的 iPhone 漏洞利用工具包，如今被牟利型攻击者用于普通用户。攻击利用 WebKit 漏洞，用户无需点击或授权，只要加载恶意网页就可能感染；由于许多应用调用 WebKit，攻击甚至可从 Instagram 应用内发起。

**「影响与应对」** 由于许多应用都调用 WebKit，不打开 Safari 也可能被感染，普通 iPhone 用户即使不点击链接也面临风险。用户应尽快升级到最新版 iOS，并在安装补丁后重启设备以中断内存中的恶意程序；同时需警惕社交账号被用于诱骗转账或传播恶意链接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kaspersky.com/about/press-releases/kaspersky-uncovers-iphone-attacks-using-coruna-and-darksword-to-steal-cryptocurrency-and-hijack-instagram-and-telegram-accounts">Kaspersky uncovers iPhone attacks using Coruna and DarkSword to...</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#zero-click exploits`, `#WebKit`, `#spyware`, `#cryptocurrency theft`

---

<a id="item-tech-news-4"></a>
### [IBM 大型机为何仍在运行：架构与可靠性解析](https://arstechnica.com/information-technology/2023/07/the-ibm-mainframe-how-it-runs-and-why-it-survives/) ⭐️ 7.0/10

Ars Technica 的一篇技术解析文章介绍了 IBM 大型机的工作原理，以及它为何至今仍被使用。文章重点说明了大型机在硬件与软件设计上的可靠性特性，例如在时钟、服务处理器甚至整个 CPU 核心失效时仍能继续运行。该文最初发表于 2023 年 7 月，此次在 Hacker News 上被重新分享，讨论集中在容错能力、云计算对大型机概念的重新发明以及认证成本上。

hackernews · abixb · 12月24日 03:58 · [社区讨论](https://news.ycombinator.com/item?id=51032936)

**「背景」** 大型机长期承担银行和金融等对可用性要求极高的负载，其设计思路与通用服务器不同，强调冗余和故障隔离。Hacker News 上有评论指出，IBM Power 系列的高端机型也具备类似特性，例如失去一个时钟、服务处理器或整个 CPU 核心后仍可继续运行。

**「影响」** 对于考虑进入大型机领域的个人，评论者 torcete 表示相关认证课程价格高昂、面向企业而非个人，且无法保证投资后能获得工作，这构成了实际的职业门槛。

**「社区讨论」** 有评论者认为，IBM 及其竞争对手当年发明的许多机制正在云计算和个人计算领域被重新发明，并称 Kubernetes 在很大程度上是在机架服务器上重新实现大型机式计算。另有评论者 lizknope 提出疑问：除了银行和金融，科学或工程计算是否也会使用大型机，以及其可靠性优势在这些场景下是否值得。

**标签**: `#mainframes`, `#IBM`, `#systems architecture`, `#reliability`, `#hardware`

---

<a id="item-tech-news-5"></a>
### [Arm Hackintosh 搭配 AMD RDNA3 定制 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling 记录了他搭建一台基于 Arm 的 Hackintosh 的过程，该系统运行 macOS，并使用为 AMD RDNA3 GPU 编写的定制 Metal 驱动。由于 Metal 并未向驱动作者公开规范，这项工作在技术上并不简单。该文属于个人动手实践记录，实际适用范围有限。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** 此前，Project Malum 已让 macOS 27 运行在 Raspberry Pi 5 上，而 Jeff Geerling 的 macos-on-ampere 项目将这一路线扩展到 Ampere Altra Max 平台。此次的 Windfall 驱动则补上了 AMD 独立显卡的 Metal 支持，使桌面显示和应用 GPU 计算能够在该 Arm 平台上运行。

**「社区讨论」** 评论者 steelbrain 指出 Metal 对 GPU 驱动作者而言相当复杂且缺乏规范，并表示其 metal2vulkan 项目中有较完整的符合性测试套件，建议用该套件测试这个驱动。另有评论者认为，在 Apple 转向自研 Arm 芯片并逐步放弃 Intel 支持后，Hackintosh 仍能以某种方式延续，但成本可能比过去更高。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/geerlingguy/macos-on-ampere">GitHub - geerlingguy/macos-on-ampere: macOS on Ampere Arm ...</a></li>
<li><a href="https://tldr.tech/story/83d2e3af-6922-44c4-a731-9175986872bf">Jeff Geerling runs macOS 27 on Arm hardware via native Metal ...</a></li>

</ul>
</details>

**标签**: `#hackintosh`, `#gpu-drivers`, `#metal`, `#arm`, `#amd-rdna3`

---

<a id="item-tech-news-6"></a>
### [荷兰法院下令禁售 Meta 智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

荷兰阿姆斯特丹法院周四下令 Meta 停止在荷兰销售其智能眼镜，理由是内置摄像头可能导致大规模、系统性的隐私侵犯。法院同时要求 Meta 停止为训练 AI 模型而处理或使用涉及荷兰居民的数据。若 Meta 不遵守裁决，将从明年 1 月 18 日起面临每天 10 万欧元、最高 1000 万欧元的罚款；Meta 表示将提起上诉，并称其隐私保护措施符合欧盟 GDPR 等法规。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** 荷兰法院此次裁决针对的是 Meta 内置摄像头的智能眼镜，法院认为其可能导致“大规模、系统性”的隐私侵犯，并同时要求 Meta 停止为训练 AI 模型处理荷兰居民数据。Meta 表示将上诉，称其隐私保护措施符合欧盟 GDPR 等法规。

**「影响」** 该裁决直接限制 Meta 智能眼镜在荷兰的销售，并对其使用荷兰居民数据训练 AI 模型设限，Meta 需在 1 月 18 日前遵守，否则面临按日累计的罚款。由于 Meta 已表示上诉，裁决的实际执行仍取决于后续法律程序。

**「社区讨论」** 有评论者援引判决中关于旁观者需自行分辨普通眼镜与 Meta 眼镜、并检查 LED 灯是否亮起的论述，认为这一负担不合理。另有评论者质疑，既然商店和手机口袋中的摄像头已普遍存在，为何只针对智能眼镜；也有人指出，荷兰刑法第 139a–b、441b 条已禁止秘密拍摄陌生人或录制音频，未经同意发布还可能承担民事责任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal privacy ...</a></li>
<li><a href="https://www.dw.com/en/dutch-court-bans-sale-of-meta-smart-glasses/video-80293656">Dutch court bans sale of Meta smart glasses</a></li>

</ul>
</details>

**标签**: `#privacy`, `#regulation`, `#smart glasses`, `#Meta`, `#wearables`

---