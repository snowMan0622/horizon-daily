---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 148 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [OpenWrt 25.12.7 修复 uHTTPd 未认证 root 漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [Samba 修复 CVSS 9.8 分漏洞，匿名攻击者可窃取密码哈希](#item-tech-news-2) ⭐️ 8.0/10
3. [Aurora Silicon 发布 Apple Silicon Linux 测试版](#item-tech-news-3) ⭐️ 7.0/10
4. [Mistral 推出 Discovery 计划，向科研伙伴开放前沿 AI](#item-tech-news-4) ⭐️ 7.0/10
5. [Anthropic 开源 crypto-notes：用 Claude 探索可验证密码学下界](#item-tech-news-5) ⭐️ 7.0/10
6. [星舰首次同任务双塔捕回收两级火箭](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenWrt 25.12.7 修复 uHTTPd 未认证 root 漏洞](https://www.appinn.com/openwrt-uhttpd-critical-vulnerability-25-12-7/) ⭐️ 8.0/10

OpenWrt 于 12 月 21 日发布 25.12.7 版本，修复 uHTTPd 中一个 CVSS 评分 9.8 的严重漏洞（GHSA-788h-w5m4-j5xv）。该漏洞位于 uhttpd-mod-ubus 组件，处理特定请求时存在内存越界写入，任何能访问路由器 Web 管理界面的人无需登录、无需用户交互即可获得 root 权限；研究人员已在 OpenWrt 25.12.6 的 ARM64 构建上验证了以 root 执行任意命令。受影响代码最早可追溯到 2013 年，所有搭载易受攻击版本 uhttpd-mod-ubus 的发行版均受影响，截至公告发布尚无 CVE 编号。

rss · 小众软件 · 12月23日 02:24

**「背景」** uHTTPd 是 OpenWrt 的 Web 服务器，使用 LuCI 网页管理界面的设备通常包含受影响的 uhttpd-mod-ubus 组件。OpenWrt 默认防火墙规则会阻止来自 WAN 的访问，因此未开放公网管理的设备风险较低，但内网中其他存在漏洞的设备仍可能成为攻击入口。

**「影响与处置」** 即使设置了复杂的管理密码也无法阻止该漏洞，攻击者一旦利用成功即可修改 DNS、防火墙和网络配置，甚至植入恶意程序。官方固件用户应升级至 25.12.7 或更新版本，升级前备份配置并确认设备型号与硬件版本；暂时无法升级时，官方建议仅允许可信主机或网络访问管理界面，或停用 uHTTPd 改用 SSH 管理。单独修复该漏洞的 uhttpd 软件包版本为 2026.11.05~93b05e0b，2026 年 11 月 6 日起的官方 snapshot 构建也已修复；ImmortalWrt 等衍生版本或厂商定制固件需单独确认是否合入修复，不要套用官方版本号或跨固件刷机。

**标签**: `#security`, `#openwrt`, `#vulnerability`, `#routers`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [Samba 修复 CVSS 9.8 分漏洞，匿名攻击者可窃取密码哈希](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 发布 4.25.4、4.24.11 和 4.23.15 版，修复影响 3.4.0 以来所有版本的 CVE-2026-125632。该漏洞 CVSS 评分为 9.8，攻击者无需认证，每次请求最多可读取 8 KiB 服务器内存，进而窃取密码哈希，甚至接管域控制器。

telegram · zaihuapd · 12月22日 06:31

**「漏洞背景」** 该漏洞影响自 3.4.0 起的所有 Samba 版本，属于未认证即可触发的内存信息泄露问题。设置“restrict anonymous = 2”只能阻止匿名攻击，无法消除已认证路径上的风险。

**「影响与处置」** 已泄露的密码在更新后仍然有效，因此疑遭攻击的管理员除升级到修复版本外，还应更换相关密码。

**标签**: `#security`, `#samba`, `#vulnerability`, `#CVE`, `#infrastructure`

---

<a id="item-tech-news-3"></a>
### [Aurora Silicon 发布 Apple Silicon Linux 测试版](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon 宣布推出面向 Apple Silicon（M1–M6）的 Linux 测试版，基于 Omarchy。该版本目前处于 beta 阶段，社区用户报告已在 M1 Air、M4 Air、M5 Max MacBook Pro 和 M6 Mac Mini 上实际使用，但体验并非完全无痛，部分显示与 GPU 问题仍在快速修复中。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「背景」** Aurora Silicon 的 Linux 支持建立在 Asahi Linux 的既有工作之上：据 Phoronix 报道，主线 Linux 内核目前对 Apple M1/M2 的支持较为完善，而 Asahi Linux 项目覆盖到 Apple M3 及更早芯片。Aurora 此次将目标扩展到 M1 至 M6，但各型号的硬件支持程度并不一致，且据 heise 报道，其中相当一部分功能仍未经过测试。

**「实际影响」** 对希望在不放弃 Apple 硬件的前提下使用 Linux 的用户，这一测试版提供了除 Asahi Linux 之外的新选择；但评论指出其 Omarchy 基础并非所有人都接受，部分用户表示会等待其他支持 M5 的分支。

**「社区讨论」** 有用户称在 M1 Air、M4 Air 和 M5 Max MacBook Pro 上运行数月后已可日常使用，深睡和续航表现良好，但 M3 机型的游戏表现仍有优化空间；另有用户报告 M6 Mac Mini 上初期并不顺利，不过显示和 GPU 相关补丁修复很快。也有评论对 Omarchy 基础持保留态度，并讨论 Asahi Linux 的路线与 LLM 代码政策。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.heise.de/en/news/Linux-on-Apple-Silicon-Aurora-beta-supports-Macs-with-M1-to-M6-and-A18-Pro-11570020.html">Linux on Apple Silicon: Aurora beta supports Macs with M1 to ...</a></li>
<li><a href="https://www.phoronix.com/news/Aurora-Silicon-Beta">Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs</a></li>

</ul>
</details>

**标签**: `#linux`, `#apple-silicon`, `#arm`, `#open-source`, `#hardware-support`

---

<a id="item-tech-news-4"></a>
### [Mistral 推出 Discovery 计划，向科研伙伴开放前沿 AI](https://mistral.ai/news/mistral-discovery/) ⭐️ 7.0/10

Mistral 宣布推出 Discovery 计划，面向科学和工业研究伙伴提供前沿 AI。该计划与 CNRS、INRIA、多所大学、CERN、ASML 和 Samsung 建立合作，目标是开发新的科研工具，并让这些机构最难的问题反哺 Mistral 自身的研究。公告未披露模型规格、基准测试或具体交付时间，因此目前只能确认合作框架，无法判断实际能力。

hackernews · notfried · 12月22日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=51008586)

**「背景」** Mistral 此前已与 CERN 签署意向声明，计划建立面向科学发现基础模型的长期战略合作；此次 Discovery 项目将 CNRS、INRIA、CERN、ASML 和三星等机构纳入同一研究计划。社区评论还将其与 OpenAI 的 Voyager 项目相比较，后者同样向部分企业和研究者提供前沿模型访问权限。

**「对科研合作方的影响」** 该计划面向 CNRS、INRIA、CERN、ASML 和 Samsung 等科研与工业伙伴，但公告未披露模型规格、访问方式、许可条款或时间表，因此合作方目前无法据此评估可用的工具或部署条件。

**「社区讨论」** 有评论者认为该计划与 OpenAI 的 Voyager 项目高度相似，主要差别可能在于公众信任，实际效果仍待观察。另有用户称赞 Mistral 的 nano 模型在较小体量下表现突出，并看重其“半开放权重”定位，认为它提供了美中两大阵营之外的替代选择。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://home.cern/cern-and-mistral-join-forces-to-accelerate-ai-for-science/">CERN and Mistral join forces to accelerate AI for science</a></li>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager</a></li>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery: Open Science Research Team | Mistral</a></li>

</ul>
</details>

**标签**: `#AI industry`, `#Mistral`, `#scientific research`, `#open weights`, `#AI partnerships`

---

<a id="item-tech-news-5"></a>
### [Anthropic 开源 crypto-notes：用 Claude 探索可验证密码学下界](https://github.com/anthropics/crypto-notes) ⭐️ 7.0/10

Anthropic 在 GitHub 上发布了 crypto-notes 仓库，收集使用 Claude 寻找密码学函数可验证下界的笔记。仓库包含一个定理：对某个 c &gt; 0 和所有足够大的 n，存在一种公钥加密方案，加密需要 n 个门，而破解需要超过 n\(log n\)^c 个门。该结果在加密与破解成本之间只有 log\(n\)^c 的差距，作者明确指出它太弱，无法用于实际密码学，因此这是研究性成果而非实用突破。

hackernews · madars · 12月22日 19:56 · [社区讨论](https://news.ycombinator.com/item?id=51012335)

**「背景」** 现有实用公钥密码系统通常依赖整数分解、格问题等计算困难性假设，而相关函数尚未获得可验证的复杂度下界。Anthropic 的 crypto-notes 仓库汇集了使用 Claude 探索这类可验证下界的研究笔记；据社区评论引述，其中一项定理给出了加密成本为 n 门、破解成本超过 n\(log n\)^c 门的公钥加密方案，但这一差距仍远不足以用于实际密码学。

**「影响」** 该定理的加密与破解成本差距仅为 log\(n\)^c，远不足以支撑实际部署，因此不应被当作可用的公钥方案；其价值在于展示了一条用 AI 辅助寻找可验证下界的研究路径，供密码学与复杂度理论研究者参考。

**「社区讨论」** 有评论者指出，现有实用公钥系统都依赖整数分解或格问题等未被证明的困难假设，而该工作试图给出可验证下界；另一位评论者提到自己探索的 BURL 方法本质上就是带噪声学习奇偶性（LPN），并称在噪声中解码信号已知是 NP 问题。还有人反映仓库自带的索引过于简陋，并分享了用其他模型生成的全文可搜索索引。

**标签**: `#cryptography`, `#AI research`, `#complexity theory`, `#public-key encryption`, `#open source`

---

<a id="item-tech-news-6"></a>
### [星舰首次同任务双塔捕回收两级火箭](https://www.ifanr.com/1703760?utm_source=rss&amp;utm_medium=rss&amp;utm_campaign) ⭐️ 7.0/10

据路透社报道，SpaceX 在星舰第 16 次试飞中首次于同一次轨道发射任务里，用发射塔机械臂先后接住超重型助推器 B23 和星舰飞船 S43，实现轨道级运载火箭两级完整回收。B23 在发射约 6 分半钟后由 2 号发射塔接住；S43 在轨飞行约 21 小时、部署 24 颗第三代星链卫星后返回同一座塔。马斯克称两级状态良好，都将再次执行飞行任务。

rss · 爱范儿 · 12月23日 00:16

**「此前进展」** 报道指出，第 15 次试飞中 SpaceX 已首次用机械臂接住星舰飞船，但助推器因返航推进剂余量不足，最终转向墨西哥湾进行海上着陆。此次是第三代（V3）超重型助推器首次实现塔捕，也是两级首次在同一任务中都被接住。

**「后续影响」** 此次任务中，B23 带回 33 台猛禽 3 号发动机，S43 带回 6 台，两级合计 39 台；SpaceX 接下来将对两级进行检查和翻修，为再次飞行做准备。完整回收是火箭重复使用的重要一步，但报道未给出复用周期或成本数据。

**标签**: `#SpaceX Starship`, `#AI industry`, `#PC market`, `#open source`, `#AI tooling`

---