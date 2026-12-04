# 赤友清理大师 Windows版（iBoysoft Cleaner for Windows）

[English](README.md) | **简体中文**

赤友清理大师 Windows版是一款 C盘清理与空间管理软件。它帮助你扫描缓存、临时文件、应用残留和大文件，支持清理微信、QQ 及企业微信缓存和聊天记录，并提供软件搬家与 AI 文件用途分析。先查看扫描结果，再按需清理。

[产品官网](https://aibotech.cn/windows-cleaner/) · [帮助文档](https://aibotech.cn/windows-cleaner/online-help.html) · [购买页](https://aibotech.cn/windows-cleaner/purchase.html) · [下载](https://aibotech.cn/download/downloadfile.php?p=wincleaner&d=download_page&a=9997) · [教程](docs/tutorials/zh-CN/README.md)

> 本仓库存放文档、智能体技能（Skill）和社区文件，不是产品源代码。

## 赤友清理大师 Windows版能做什么？

- **垃圾清理：** 扫描系统缓存、日志、临时文件、应用缓存和残留，先看明细，再决定清理哪些。
- **微信、QQ、企业微信清理：** 可清理这些聊天工具的缓存和聊天记录。聊天记录默认不勾选，请在确认后再清理。
- **磁盘空间分析与大文件查找：** 支持分析 NTFS、FAT32、exFAT 等文件系统，可查看系统盘、其他分区，以及可访问的硬盘、SSD、外接硬盘、SD 卡和 U 盘。
- **AI 文件用途分析：** 帮你了解文件的用途，结果仅供参考，删除前由你确认。使用时会把目标文件路径上传至赤友服务器，再转发至大模型服务器。
- **软件管理：** 卸载软件、检查残留，并把支持的软件搬家到其他分区。
- **启动项优化：** 查看并禁用不需要随 Windows 启动的项目。
- **释放内存：** 与删除磁盘文件不是同一操作。自动释放内存需要升级后使用。

## 怎么安装和开始使用？

1. 从本仓库的 [最新 GitHub Release](https://github.com/iBoysoft/iBoysoft-Cleaner-Windows/releases/latest) 或[下载中心](https://aibotech.cn/download/)获取安装包。
2. 只使用 Windows 版安装包，Mac 版安装包和授权不能在 Windows 上使用。
3. 启动后开始扫描，查看分类和明细，勾选要清理的项目。
4. 步骤不清楚时，请查看[帮助文档](https://aibotech.cn/windows-cleaner/online-help.html)。


## 哪里可以看 Windows 清理教程？

常见的 Windows 11 和 Windows 10 清理步骤，包括系统自带方法和赤友清理大师 Windows版的用法，见 [docs/tutorials/zh-CN](docs/tutorials/zh-CN/README.md)：

- [Windows 11 或 Windows 10 上怎么清理 C 盘、释放磁盘空间？](docs/tutorials/zh-CN/how-to-free-up-disk-space-windows.md)
- [Windows 上怎么删除临时文件和垃圾文件？](docs/tutorials/zh-CN/how-to-delete-temporary-files-windows.md)
- [怎么清理 Windows 更新缓存？](docs/tutorials/zh-CN/how-to-clean-windows-update-cache.md)
- [Windows 上怎么查找占用空间的大文件？](docs/tutorials/zh-CN/how-to-find-large-files-windows.md)
- [Windows 上怎么关闭开机启动项？](docs/tutorials/zh-CN/how-to-disable-startup-programs-windows.md)
- [Windows 上怎么彻底卸载软件并清理残留？](docs/tutorials/zh-CN/how-to-uninstall-programs-and-leftovers-windows.md)
- [电脑上怎么清理微信、QQ 缓存？](docs/tutorials/zh-CN/how-to-clean-wechat-qq-cache-windows.md)

## 支持哪些 Windows 版本？

官网各页面的写法不一致，下面按来源分别列出。

| 来源 | 列出的系统 |
| --- | --- |
| 产品页与帮助页 | Windows 11 / 10 / 8.1 / 8 / 7 |
| 下载中心 | Windows 11 / 10 / 8 / 7 |

## 免费版有什么限制？

产品页写明：免费版每天最多清理 1 GB，AI 文件用途分析每天 3 次；付费版不受这些限制。官网套餐为一年版 ¥89、终身版 ¥168，一机一码，具体以[购买页](https://aibotech.cn/windows-cleaner/purchase.html)为准。

## 怎么下载？

下载本仓库最新 GitHub Release 中的安装包：

<https://github.com/iBoysoft/iBoysoft-Cleaner-Windows/releases/latest/download/Chiyou_Cleaner_Setup_ZH.exe>

备用官方下载：<https://aibotech.cn/download/downloadfile.php?p=wincleaner&d=download_page&a=9997>

以往版本（如有）也在 [Releases](https://github.com/iBoysoft/iBoysoft-Cleaner-Windows/releases) 页面。

### 版本历史

当前已知首个版本为 V2.0，发布日期为 2026 年 11 月 13 日（来源：英文官方版本历史）。中文站点暂无对应的版本历史页面。

## 可以在 AI 智能体里使用吗？

可以。本仓库提供了智能体技能：[skills/iboysoft-cleaner/SKILL.zh-CN.md](skills/iboysoft-cleaner/SKILL.zh-CN.md)。智能体可以介绍产品、扫描、在你确认预览后清理、管理软件和启动项、查询授权状态。没有经过确认的预览，不会执行清理。

## 常见问题

### 清理后文件会进回收站吗？
默认是永久删除，不进回收站，通常无法恢复。重要数据请先备份。垃圾清理可选择先备份再清理，需确认备份成功；这不是系统备份，也不适用于空间管理删除、卸载和搬家。

### 会自动删除全部垃圾吗？
不会。先扫描、再由你查看和选择。个人文件、大文件和聊天记录默认不勾选。

### 扫描出的总量就是能释放的空间吗？
不是。扫描总量是发现的占用，实际释放多少取决于你选择并清理的内容。

### 能修复硬盘、恢复数据或替代杀毒软件吗？
不能。它不是数据恢复工具，不能修复硬盘物理损坏，也不是杀毒软件。

### 所有软件都能搬家吗？
不是。只有列表中支持的软件可以搬家；系统组件、正在运行的程序、商店应用和依赖固定路径的软件可能不支持。

### 禁用启动项安全吗？
不要禁用系统组件、安全软件和硬件驱动。扫描时也不要关闭系统保护。

更多问题请查看[帮助文档](https://aibotech.cn/windows-cleaner/online-help.html)。

## 如何反馈问题或建议？

先查阅[帮助文档](https://aibotech.cn/windows-cleaner/online-help.html)。Bug 请用 Bug 模板，功能建议请用 Feature 模板，安全漏洞请按 [SECURITY.md](SECURITY.md) 私密报告。

## 许可证

见 [LICENSE](LICENSE)。本仓库使用的是 iBoysoft 通用软件许可协议，官方文本见 [aibotech.cn 软件许可](https://aibotech.cn/software-license.html)。隐私政策见[隐私政策](https://aibotech.cn/privacy-policy.html)。
