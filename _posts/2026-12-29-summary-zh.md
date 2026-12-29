---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 119 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [Ansible Galaxy 官方仓库遭入侵，需核查 12 月 7 日后下载的集合](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 发布：默认密钥改用 P-384 并支持后量子签名](#item-tech-news-2) ⭐️ 8.0/10
3. [Linux man-pages 因缺乏资金停止维护](#item-tech-news-3) ⭐️ 8.0/10
4. [中国首部人工智能法草案提请人大初次审议](#item-tech-news-4) ⭐️ 8.0/10
5. [中国发现针对 AI 开发环境的 Windows 木马](#item-tech-news-5) ⭐️ 7.0/10
6. [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 官方仓库遭入侵，需核查 12 月 7 日后下载的集合](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible 官方 Galaxy 仓库发生安全入侵，攻击据称发生在 12 月 7 日。安全公告建议，自该日期起直接从 Galaxy 下载集合，或经由镜像、缓存获取集合的组织，都应校验这些集合的完整性。目前公开信息未披露入侵的技术根因，也未说明受影响集合的具体范围。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 官方用于分发 collections 和 roles 的注册表，因此其内容常被 CI/CD 流水线自动拉取，并可能经由镜像或缓存进入组织环境。Lava Security 将此次攻击时间定在 12 月 7 日，并建议核查此后下载的 collections；不过相关报道也指出，该事件尚未得到确认。

**「影响与应对」** 使用 Ansible 集合的团队需要盘点 12 月 7 日以来安装的集合及其来源，包括通过镜像和本地缓存获取的副本，并逐一校验完整性；仅检查官方仓库本身不足以覆盖已进入构建或部署环境的副本。

**「社区讨论」** 有评论者认为，包管理器仓库目前处于最高风险位置，并建议将对外暴露的服务收敛到 VPN 之后。另有评论者指出，其此前关于如何查看系统上已安装集合与角色、版本、路径、来源和日期的说明已失效，因此在 Ansible 论坛重新发布了相同内容。

<details><summary>参考链接</summary>
<ul>
<li>Lava Uncovers Breach of Ansible’s Official Registry | LAVA</li>
<li>Ansible Galaxy compromise on 7 December 2026, collections to check</li>
<li>Ansible Galaxy breach: what we know and how to check your collections</li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#ansible`, `#open-source`, `#package-registry`, `#security-incident`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 发布：默认密钥改用 P-384 并支持后量子签名](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布。开发者称，在 10.6 到 10.7 之间的 2.5 个月里提交的变更数量超过整个 2025 年，其中包含一些具有安全影响的修复；为让用户更快获得安全更新，项目将提高发布频率，并欢迎提交经人工筛选、分析和测试用例验证的 AI 发现 bug。针对 256 位素数域椭圆曲线密码学（包括 ECC P-256）近期报告的弱点，新版本在生成新密钥时默认类型改为 NIST P-384，并新增对 ML-DSA-87 / ECDSA NIST 等后量子复合签名的支持。开发者表示这是项目对经典密码学不确定性（尤其是有限域和椭圆曲线密码学）的初步回应，但所给材料未完整说明这些密码学变更的全部范围。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 此前默认使用 Ed25519 生成新密钥；据外部报道，10.7 将默认类型改为 NIST P-384 椭圆曲线 ECDSA，并新增 ML-DSA-87 与 ECDSA P-384 的后量子复合签名及证书支持，但该复合方案并非默认选项。

**「对密钥生成与兼容性的影响」** OpenSSH 10.7 将新生成密钥的默认类型改为 ECDSA NIST P-384，依赖默认密钥类型的脚本、配置和自动化流程需要检查并显式指定算法，以免与旧客户端或既有密钥策略不兼容。

**「社区讨论」** 有评论者支持在这一层移除压缩，认为这符合关注点分离，且压缩后来被发现带有不利的密码学影响。另有评论者询问，在转向 ECDSA 后是否需重新担心 nonce 复用，并提到 Linux 已修复多数与启动时 urandom 初始化相关的怪癖，但仍在寻求诸如确保虚拟机使用 virtio-rng 之类的运维指引；也有人询问是否存在只保留现代密码学与认证协议、无向后兼容负担的 OpenSSH 精简方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://xerj.org/science/openssh-10-7-release-post-quantum">OpenSSH 10.7: SSH Release Notes, ML-DSA-87 and P-384</a></li>
<li><a href="https://cybersecuritynews.com/openssh-ecdsa-p-384-default-key/">OpenSSH Dropped Ed25519 as Default Key and Upgrades to ECDSA ...</a></li>
<li><a href="https://privatebyte.com/blog/openssh-10-7-ecdsa-p384-ml-dsa-87-security-guide">OpenSSH 10.7: ECDSA P-384 Default, ML-DSA-87 &amp; Fixes</a></li>
<li><a href="https://xerj.org/science/openssh-10-7-release-post-quantum">OpenSSH 10.7: SSH Release Notes, ML-DSA-87 and P-384</a></li>
<li><a href="https://dev.to/chenyuan20509/openssh-107-changed-ssh-keygens-default-to-ecdsa-p-384-what-breaks-in-scripts-configs-and-1a02">OpenSSH 10.7 Changed ssh-keygen&#x27;s Default to ECDSA P-384 ...</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#cryptography`, `#security`, `#post-quantum`, `#open source`

---

<a id="item-tech-news-3"></a>
### [Linux man-pages 因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

Linux man-pages 项目因缺乏资金而不再维护。该项目长期为 Linux 系统调用、库函数和内核接口提供手册页，是开发者查阅系统行为的重要参考。此次停止维护意味着这些文档将不再获得持续更新，而社区讨论也集中在技术文档工作的可持续性以及 AI 对文档岗位的影响上。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** man 手册页是 Unix 及类 Unix 系统常见的软件文档形式，Linux man-pages 项目则提供 Linux 系统调用、库函数等手册页的源码与在线版本。社区讨论提到，该项目曾由 Michael Kerrisk 从 2004 年维护至 2021 年，此后由继任者接手；如今因缺乏资金而停止维护，意味着这一被广泛查阅的文档来源将不再持续更新。

**「对开发者的影响」** 依赖 man-pages 查阅系统调用和接口行为的开发者今后可能需要自行核对内核或库的源码与更新日志，因为手册页可能不再反映最新变化。

**「社区讨论」** 有评论者认为技术写作岗位受 AI 冲击最严重，并担心营利性公司裁撤文档工程师后，开源文档的维护将更加困难。另有评论者指出，用 Claude 生成文档仍需要大量人工指导，产出混杂了有用信息、过度解释甚至把缺陷写成功能的内容；也有人回顾了 Michael Kerrisk 在 2004 至 2021 年间维护该项目时的高质量贡献。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>

</ul>
</details>

**标签**: `#linux`, `#documentation`, `#open-source`, `#maintenance`, `#funding`

---

<a id="item-tech-news-4"></a>
### [中国首部人工智能法草案提请人大初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，这是中国首部人工智能法。草案共 6 章 81 条，从人工智能发展、治理和国际合作等方面作出规定，并为各行业应用发展预留制度空间。草案要求建立人工智能协调机制，构建覆盖全生命周期的安全风险防治体系，并建立分级分类治理机制和动态适应的监管体系，同时对不履行安全义务、导致安全风险或严重后果等行为明确了法律责任。

telegram · zaihuapd · 12月28日 08:18

**「立法背景」** 该草案目前仅处于初次审议阶段，最终条文尚未确定。草案在发展与安全之间作出统筹安排，并以分级分类和全生命周期风险防治作为治理框架。

**「对开发与部署方的影响」** 草案一旦通过，人工智能开发者和部署方将面临覆盖全生命周期的安全义务，以及按风险分级分类适用的监管要求；不履行安全义务并导致安全风险或严重后果的行为将承担法律责任。由于草案仍待审议，具体义务范围和合规要求尚不明确。

**标签**: `#AI regulation`, `#China policy`, `#AI governance`, `#legislation`, `#risk management`

---

<a id="item-tech-news-5"></a>
### [中国发现针对 AI 开发环境的 Windows 木马](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构近日称，境内发现一款针对 Windows 平台人工智能开发环境的木马病毒。该病毒伪装成 Windows 系统服务，通过延时休眠、反调试等手段规避检测，可长期驻留后台，利用 CPU 和 GPU 算力运行 7 款挖矿程序、挖掘 30 余个币种。它还会窃取 Claude Code、Cursor IDE 等人工智能编程助手，Telegram、Discord 等即时通信软件，以及 18 款浏览器中保存的登录凭据，可能造成敏感信息泄露和经济损失。

telegram · zaihuapd · 12月28日 06:00

**「背景」** AI 编程助手和 IDE 通常需要在本地保存登录令牌或 API 凭据，以便持续调用模型服务；这些凭据一旦被窃取，可能被用于冒用账号或消耗额度。此次通报由国家级病毒应急机构发布，但公开信息仅为技术分析摘要，未披露受影响范围或具体样本细节。

**「影响」** 使用 Claude Code、Cursor IDE 等工具的 Windows 开发者应检查系统服务与异常算力占用，并轮换可能已暴露的 AI 服务、即时通信和浏览器登录凭据。

**标签**: `#malware`, `#AI developer security`, `#credential theft`, `#cryptomining`, `#Windows`

---

<a id="item-tech-news-6"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti 网络监控工具被曝存在严重漏洞：当 nginx 未先检查文件是否存在就将请求交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户。公告列出 1.2.0 至 1.2.31 版本受影响，CVSS 评分为 9.8，目前尚无修复版本，概念验证代码已公开。该漏洞以 GHSA-qpc4-4j9q-wc9g 跟踪，尚无 CVE 编号，也未有确认的攻击事件。

telegram · zaihuapd · 12月28日 13:57

**「背景」** 该漏洞的触发条件与 nginx 向 PHP-FPM 转发请求的方式直接相关：只有当 nginx 未先确认所请求的 PHP 文件存在、就把请求交给 PHP-FPM 时，攻击者才能绕过登录创建永久管理员账户。研究人员在实验室复现了该问题，并指出三种配置可阻止攻击；目前尚无确认的在野利用，也没有 CVE 编号，问题以 GHSA-qpc4-4j9q-wc9g 跟踪。

**「影响与缓解」** 研究人员在实验室复现了该漏洞，并指出三种配置可阻止攻击。建议运营方限制访问，为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，并审查账户与 SNMP 字符串。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>

</ul>
</details>

**标签**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#network monitoring`

---