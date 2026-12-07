---
license: cc_by_nc
title: PCL 下载源紧急下架事件
abbrlink: 0f61
date: 2026-10-20 20:45:07
expires: 2027-01-01 00:00:00
category: 'PCL 启动器'
tags:
thumbnail: /202610/0f61/pcl-takedown.png
excerpt: 10 月 20 日，PCL 启动器采取的一系列相关措施，以及其补救方法。
---

*[跳转到 PCL 下载](#下载)*

## 悲报

自 PCL 2.99.0.0 版本起，PCL 内置的 Minecraft 下载功能已移除。
详细原因待公开。

![](msg1.png)

## 事件时间线

*以下信息来自于网络，不完全确保准确性。*
*10 月 25 日及之前事件的另一视角 → https://www.lyyweb.top/archives/5g7q9sd6/ <!---->*

- 10 月 20 日，由于接到家长举报，龙腾猫跃发布 PCL 2.99.0.0 版本，“临时”紧急下架了 PCL 的 Minecraft 下载功能。<sup>[[来源]](https://www.bilibili.com/opus/1261020063318671366)</sup>
  同日，有人诬告 PCL 存在一处“后门”“云控” 。<sup>[[来源]](https://www.bilibili.com/opus/1262353478882164752)</sup>
- 22 日，龙腾猫跃的更新服务器遭受大规模 DDoS 攻击。<sup>[[来源]](https://www.bilibili.com/opus/1262031090033360898)</sup>
- 23 日，龙腾猫跃的 GitHub 账户疑似因恶意举报而被封禁。<sup>[[来源1]](https://github.com/Meloong-Git/PCL/discussions/9521) [[来源2]](https://www.bilibili.com/opus/1263252157842325505)</sup>
- 25 日，龙腾猫跃发布 PCL 2.99.0.1 版本，移除此前的“临时”一词，表示该功能将“永久”下架。<sup>[[来源]](https://www.bilibili.com/opus/1262817983873417220)</sup>
- 11 月 9 日，龙腾猫跃的 GitHub 账户解封。
- 12 月 5 日，龙腾猫跃发布了近况说明，表示已完成了针对寻衅滋事的数人的取证工作，并向法院申请立案。<sup>[[来源]](https://www.bilibili.com/opus/1278189323958616065)</sup>
  同日发布了 PCL 2.99.1.0 更新<sup>[[来源]](https://www.bilibili.com/opus/1278375759882223619)</sup>（晚些时候发布了 2.99.1.1 紧急修复版本），为 PCL 停滞近一个半月后的第一次功能性更新。

## 影响

- PCL 启动器（正式版 2.99.0.0 (内部 413.5) 之后，快照版 2.99.0.0 (内部 414.0) 之后）将不再具有从下载源下载原版 Minecraft 的功能。
  - 受此影响，整合包也将无法正常安装。

- 部分第三方 Minecraft 启动器在事件发生时跟进了该措施，但大部分在短时间内撤销了该措施，因为这次事件并未真正波及到他们。
  - 目前已知的**已经跟进该措施**的其他第三方启动器：
    [PCL Community Edition (PCL CE)](https://github.com/PCL-Community/PCL-CE)（正式版 2.15.1）

  - 目前已知的**曾跟进过该措施 / 有相关提交但已回滚**的其他第三方启动器：
    [Hello! Minecraft Launcher (HMCL)](https://github.com/HMCL-dev/HMCL)（开发版 3.17.0.362）
    [Zalith Launcher 2](https://github.com/ZalithLauncher/ZalithLauncher2)（2.7.2）
    [Quanta Craft Launcher (QCL)](https://github.com/ALLEN201123/Quanta-Craft-Launcher)（1.5.3）
    [Fold Craft Launcher (FCL)](https://github.com/FCL-Team/FoldCraftLauncher)（[`a36e1e4`](https://github.com/FCL-Team/FoldCraftLauncher/commit/a36e1e42292d6a67c93be0dafbfdceff01823e71) ～ [`8a39ffc`](https://github.com/FCL-Team/FoldCraftLauncher/commit/8a39ffc224aceb3c3c93fe8a050f8eff4823f6cb)，未推送至任何版本）

## 我该怎么办？

如果你仍希望使用 PCL 下载 Minecraft：

由于 PCL 仅在特定版本启用了该限制，如果你仍想通过 PCL 下载 Minecraft，**请从可信来源下载旧版 PCL 启动器**。
事件发生前的 PCL 不再会收到更新提醒，也不会触发自动更新，因此无需在 PCL 设置中手动关闭自动更新功能。

为确保你的数据安全，**切勿贸然接受陌生人发送的 PCL 程序**，因为此时可能已有大量夹带病毒的 PCL 程序流通。

当然，更加安全、稳妥的做法是使用其他启动器（如 HMCL）下载 Minecraft，然后再使用 PCL 启动器进行进一步配置。

## 安全注意

如果你正在下载旧版 PCL，请**务必**在下载完程序后，校验程序的 SHA-256 哈希值，以确保 PCL 程序未受到任何篡改，防止电脑中毒，避免数据泄露。

几个常见 PCL 版本的 SHA-256 哈希值如下（是 **exe 文件**而不是 zip 压缩包的哈希值）：

| 版本 | SHA-256 哈希 |
|---------------|--------------------------------------------------------------------|
| 快照 2.14.0.0 | `77fbc26a13abf725dbd26038cba023224c2ce5518f3ee9c4608acb2274d753f0` |
| 快照 2.13.1.1 | `109f1208504299a11a7aadc5ac78307467d8be1e73dd33bd00d4789afce6b1e1` |
| 正式 2.14.0.0 | `5582952ded3b443503f66c23b810802bd20f1a3e847b54d9e09653a825859a36` |
| 正式 2.13.1.1 | `30eb93c62fc51ede0898648e67455478a3d5a4f279938ae65aec77b84cb9703f` |

### 使用 Patch（补丁包）还需注意的安全事项

PCL 程序在 Patch 后的哈希值也会发生变化，因而无法使用上表数值校验。

由于无法保证 Patch 不会插入恶意代码，且部分 Patch 存在修改主题等**侵权功能**，本博客假设所有的非官方 Patch 都不可信。
**使用 Patch 的风险请自行承担**。

### 使用旧版 PCL 还需注意的安全事项

由于旧版 PCL 缺少必要的安全更新，请格外注意以下**安全缺陷**：

- 旧版 PCL 的正版登录 SSL 证书验证默认为关闭状态（[GHSA-3qcq-mw72-7xpq](https://github.com/Meloong-Git/PCL/security/advisories/GHSA-3qcq-mw72-7xpq)）；
- 第三方 PCL XAML 主页可以静默修改影响安全性的设置（[GHSA-wqvr-7mrw-g626](https://github.com/Meloong-Git/PCL/security/advisories/GHSA-wqvr-7mrw-g626)）;
- 从 [CVE-2026-10701（CVSS 7.5）](https://nvd.nist.gov/vuln/detail/cve-2026-10701)衍生的 [Minecraft2Shell 漏洞](https://wurst.wiki/minecraft2shell)需要手动修复，包括但不限于修改 JVM 参数、添加修复模组（[#9608](https://github.com/Meloong-Git/PCL/issues/9608)）；
- 其他可能尚未发现的安全漏洞。

## 下载

本博客将提供 PCL 正式版 2.14.0.0 的下载。
SHA-256（exe 程序）：`5582952ded3b443503f66c23b810802bd20f1a3e847b54d9e09653a825859a36`

{% button text="PCL&#32;正式版&#32;2.14.0.0" url="/shared_files/PCL%20%e6%ad%a3%e5%bc%8f%e7%89%88%202.14.0.0.zip" target="_blank" icon="fa-solid&#32;fa-download" size="lg" align="center" %}
由于 PCL 快照版对分发有一定限制，本博客将不予提供 PCL 快照版下载。


## 参考来源

- https://www.lyyweb.top/archives/5g7q9sd6/


最后，
本博客衷心希望 <ruby>PCL<rt>Plain Craft Launcher</rt></ruby> 及其开发者 龙腾猫跃 能尽早解决相关事件，渡过难关，回到正轨。
