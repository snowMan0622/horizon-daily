---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 131 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [glibc 曝出 26 年历史的本地 root 提权漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [报告称超 2000 个网站暗藏针对旧版 iOS 的攻击代码](#item-tech-news-2) ⭐️ 8.0/10
3. [美五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期限](#item-tech-news-3) ⭐️ 8.0/10
4. [Beeping Busy Beaver 新纪录：BBB\(3,3\) 超过 10↑↑↑3](#item-tech-news-4) ⭐️ 7.0/10
5. [Ladybird 浏览器引擎发布 Windows Alpha 版](#item-tech-news-5) ⭐️ 7.0/10
6. [40C3 演讲：终端模拟器如何通过转义序列泄露指纹](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 曝出 26 年历史的本地 root 提权漏洞](https://www.solidot.org/story?sid=86294) ⭐️ 8.0/10

广泛使用的 GNU libc 库（glibc）被发现存在一个已有 26 年历史的本地 root 提权漏洞，攻击者无需密码即可在本地获得 root 权限。问题根源在于 glibc 对环境变量 OUTPUT\_CHARSET 的处理不当，与其他缺陷组合后可被利用。Debian、Ubuntu、RHEL、Fedora、Amazon Linux、SUSE 和 Arch 等使用 glibc 的发行版基本都受影响，安全补丁已在本月初释出。

rss · Solidot 奇客 · 12月30日 07:00

**「漏洞背景」** 该漏洞被追踪为 CVE-2026-136270。Red Hat 的安全公告指出，glibc 在将 OUTPUT\_CHARSET 环境变量传给以提升权限运行的安全进程前未正确清理，本地攻击者可通过构造环境变量并执行标准 set-user-ID 二进制文件来尝试提权。

**「影响与应对」** Debian、Ubuntu、RHEL、Fedora、Amazon Linux、SUSE 和 Arch 等使用 glibc 的发行版均受影响，本地用户可能无需密码即可提权至 root。相关安全补丁已在本月初发布，管理员应尽快确认所用发行版是否已包含修复并完成升级。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-136270">CVE-2026-136270 - Red Hat Customer Portal</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security vulnerability`, `#privilege escalation`, `#Linux`, `#open source`

---

<a id="item-tech-news-2"></a>
### [报告称超 2000 个网站暗藏针对旧版 iOS 的攻击代码](https://www.ithome.com/1/050/149.htm) ⭐️ 8.0/10

网络安全公司 ReconX 称，在超过 2000 个网站上发现了针对旧版 iPhone 的攻击代码或用于加载这些代码的脚本，其中超过 500 个是银行、公共机构、学校、医院、企业和新闻媒体网站，其余多为博彩和成人网站。攻击代码出自 DarkSword 和 Coruna 两套工具包：前者针对 iOS 18.4 至 18.7.2，后者针对 iOS 13 至 17.2.1，均可窃取消息、保存的密码、历史位置信息和加密货币钱包。苹果表示已修复相关漏洞，保持系统更新的 iPhone 不受威胁，并建议无法升级的用户开启“锁定模式”；ReconX 称发出警告一天后大多数网站仍未清除代码，部分网站已带毒运行数月。

rss · IT之家 · 12月31日 02:40

**「背景」** Coruna 是一套针对 iOS 13.0 至 17.2.1 的 iPhone 漏洞利用工具包，于 2026 年 3 月 3 日被公开披露，包含五条完整利用链和 23 个独立漏洞。谷歌威胁情报团队在 3 月 18 日报告称，DarkSword 利用链随后被多个威胁组织采用，其中包括此前使用 Coruna 的疑似俄罗斯间谍组织 UNC6353。

**「对旧版 iOS 用户的影响」** 运行 iOS 13 至 17.2.1 或 iOS 18.4 至 18.7.2 的 iPhone 用户应尽快升级系统，因为访问被植入代码的网页就可能触发攻击，且攻击者可窃取消息、保存的密码、位置历史和加密货币钱包。苹果称保持系统更新的设备不受威胁，无法升级的用户可开启“锁定模式”；WhatsApp 还表示，从明年 1 月起，仍运行存在上述漏洞的 iOS 版本的用户必须更新系统才能继续使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Coruna_%28exploit_kit%29">Coruna (exploit kit) - Wikipedia</a></li>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain">The Proliferation of DarkSword: iOS Exploit Chain Adopted by ...</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#exploit kits`, `#web-based attacks`, `#vulnerability disclosure`, `#cybersecurity`

---

<a id="item-tech-news-3"></a>
### [美五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局等五家机构于 12 月 30 日发布联合声明，呼吁加速向后量子密码迁移。NIST 同日更新指南：小于 384 位的椭圆曲线算法现已弃用，2027 年 12 月 31 日后禁用；RSA 等算法 2028 年底后弃用，2032 年底后拟全面禁用。声明将 DSA、已弃用的 Diffie-Hellman 组和配对密码列为最脆弱的三类，要求立即缓解，并点名 P-256、Ed25519 等椭圆曲线算法。

telegram · zaihuapd · 12月31日 01:54

**「背景」** 这份声明是美政府此前后量子密码迁移联合声明的后续文件，NIST 与 CISA 同步发布了对应版本，并强调椭圆曲线密码应依据 NSA 的 CSA 及 NIST、CISA 指南尽快迁移。

**「对开发者的影响」** 维护 SSH 密钥、TLS 证书、JWT 签名等安全关键组件的团队需要盘点现有算法，并在 2027 年底前替换小于 384 位的椭圆曲线，同时为 RSA 等算法规划 2028 年和 2032 年的弃用与禁用节点。

**「社区讨论」** 有评论者认为，对 P-384 及以上曲线和 RSA 给出 2028 年弃用、2032 年禁用的时间表过于宽松，在变化如此快的领域难以接受；也有人推测 256 位椭圆曲线的突破可能来自经典攻击而非量子计算机，机构只是借迁移窗口推动后量子算法。另有评论者表示，声明没有说明普通用户现在应为 SSH 密钥和 JWT 选用哪些算法。

<details><summary>参考链接</summary>
<ul>
<li>USG Follow-Up Joint Statement on Post Quantum Cryptography | NIST</li>
<li>USG Follow-Up Joint Statement on Post Quantum Cryptography | CISA</li>
<li>USG Follow-Up Joint Statement on Post-Quantum Cryptography &gt; National Security Agency/Central Security Service &gt; Press Release View</li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#cryptography policy`, `#security migration`, `#elliptic curve cryptography`

---

<a id="item-tech-news-4"></a>
### [Beeping Busy Beaver 新纪录：BBB\(3,3\) 超过 10↑↑↑3](https://nickdrozd.github.io/2026/12/08/beeping-busy-beaver-record.html) ⭐️ 7.0/10

Nick Drozd 报告了 Beeping Busy Beaver 问题的一个新纪录：BBB\(3,3\) &gt; 10↑↑↑3。该结果基于一种修改后的图灵机模型，其中无限“spinout”循环（机器读到空白带并重复自身）被当作准停机条件，替代了通常的停机状态。作者称这种 spinout 与停机状态“在道德上等价”，但该说法是作者的解释而非已确立的结论。

hackernews · nickdrozd · 12月30日 22:09 · [社区讨论](https://news.ycombinator.com/item?id=51125212)

**「背景」** 忙碌海狸问题考察给定状态数和符号数的图灵机在停机前最多能运行多少步，其变体 Beeping Busy Beaver（BBB）则关注机器在无限运行中最后一次“鸣叫”之前能走多远。该问题与快速增长函数密切相关，因此 BBB\(3,3\) 的纪录值可以用 10↑↑↑3 这类远超常规记数法的上界来表示。

**「社区讨论」** 评论者 bumbledraven 解释了 10↑↑↑3 的规模：它是一座高度本身为 10↑↑10 的 10 的幂塔。infogulch 指出，spinout 状态比停机状态更有用，因为它可以在机器的正常执行过程中被使用；munchler 则表示，准停机的表述起初显得陌生，但“在所有只响有限次的蜂鸣中，最后一次蜂鸣是什么时候”这一问法很有道理。

**标签**: `#busy beaver`, `#computability theory`, `#Turing machines`, `#fast-growing functions`, `#theoretical computer science`

---

<a id="item-tech-news-5"></a>
### [Ladybird 浏览器引擎发布 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

独立从零开发的浏览器引擎 Ladybird 已发布 Windows Alpha 版，面向希望试用或评估该引擎的 Windows 用户。这是早期 Alpha 版本，社区反馈显示其在部分高强度 Canvas 绘制和 WebAssembly 场景下仍慢于 Chrome，但作为完全独立实现的引擎已具备可运行性。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个从零构建、由非营利组织支持的独立浏览器引擎，其官网称目前 Windows、macOS 和 Linux 均有 alpha 版本可用。此次 Windows alpha 的发布，使这一非 Chromium 引擎在桌面平台上的可用范围进一步扩大。

**「对嵌入与扩展的影响」** 有开发者认为 Ladybird 是首个适合嵌入的非 Chromium 引擎，具备较小运行时、良好 API 和合适许可证，可能被用于类似 Electron/Tauri 的嵌入场景；同时已有用户确认可通过 Firefox 签名的 uBlock Origin 扩展文件为其添加扩展支持。

**「社区讨论」** 社区对性能与资源占用看法不一：有用户报告在 macOS 上部分 Canvas 和 WebAssembly 场景比 Chrome 慢约 50–100ms，也有用户测得首次启动约 112MB、打开 Google 约 204MB、播放 YouTube 视频约 570MB、打开五六个重站点约 1.5GB，并称关闭重站点后内存会迅速回落。另有用户称赞其首次启动未立即发起对外请求，并对其不依赖默认搜索交易或加密代币等用户变现方式表示认可。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>

</ul>
</details>

**标签**: `#browser-engine`, `#ladybird`, `#open-source`, `#web-platform`, `#windows`

---

<a id="item-tech-news-6"></a>
### [40C3 演讲：终端模拟器如何通过转义序列泄露指纹](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

在 40C3 的一场演讲中，讲者考察了终端模拟器在收到数 KB 精心构造的转义序列时会泄露多少可识别信息，涉及 Unicode 宽度测量和响应延迟等探测手段。该演讲属于技术会议分享，目前没有公开的源码或独立复现结果。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器通常通过 TERM 环境变量（如 xterm-256color）声明自身能力，但这一声明并不总能准确反映实际实现。ttyscan 等工具已尝试通过查询终端类型、尺寸与能力来识别终端，而本次 40C3 演讲进一步考察了用精心构造的转义序列探测终端时可能泄露的识别信息。

**「社区讨论」** 有开发者表示自己已研究该问题数年，称可通过独特的 Unicode 宽度测量识别不自报身份的终端，并指出光标位置报告（CPR）的自动响应延迟也是很强的终端软件指示器。另有评论者认为自动检测 256 色或 24 位 ANSI 转义序列既不可靠也不可取，主张直接向用户展示输出并询问其看到什么，称基于不可靠启发式的自动探测是一种隐私侵犯。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://unix.stackexchange.com/questions/118806/tmux-term-and-256-colours-support">terminal - tmux, TERM and 256 colours support - Unix &amp; Linux Stack...</a></li>
<li>GitHub - jquast/ttyscan: Queries a terminal emulator for its type, size and capabilities · GitHub</li>

</ul>
</details>

**标签**: `#terminal-emulators`, `#fingerprinting`, `#security-privacy`, `#escape-sequences`, `#systems`

---