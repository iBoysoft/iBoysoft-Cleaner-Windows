# 怎么清理 Windows 更新缓存？

在 Windows 11 或 Windows 10 上，可以到“存储”里的“临时文件”中清理 Windows 更新残留，也可以在“磁盘清理”中选择“清理系统文件”。请在系统没有正在安装更新时再操作。 [赤友清理大师 Windows版](https://aibotech.cn/windows-cleaner/)可以在垃圾清理中扫描更新缓存等系统垃圾，再清理你确认的项目。如果还需要回退系统，不要把以前的 Windows 安装当成普通临时文件删除。

## 怎么用 Windows 自带功能清理更新文件？

1. 确认 Windows 更新没有正在下载或安装。打开“设置”中的 Windows 更新，等到它处于空闲再继续。
2. 打开“设置”>“系统”>“存储”>“临时文件”。如果出现 Windows 更新清理或类似项目，先查看说明，再删除你打算清理的内容。
3. 如需更完整的列表，可搜索“磁盘清理”或启动 `cleanmgr`，选择系统盘，再选择“清理系统文件”。核对“Windows 更新清理”，以及列表中可能出现的临时 Windows 安装文件。
4. 确认删除并等待完成。此操作可能需要管理员权限。
5. 除非已经确定不再需要回退到上一版本，否则不要勾选“以前的 Windows 安装”或 Windows.old。

不要手动删除 Windows 目录下你无法确认用途的文件夹。如果更新卡住，先在“设置”里使用 Windows 更新疑难解答，再考虑清理文件。

## 怎么用赤友清理大师 Windows版清理更新缓存？

1. 下载最新安装包：<https://github.com/iBoysoft/iBoysoft-Cleaner-Windows/releases/latest/download/Chiyou_Cleaner_Setup_ZH.exe>。备用官方下载：<https://aibotech.cn/download/downloadfile.php?p=wincleaner&d=download_page&a=9997>。
2. 进行垃圾清理扫描。
3. 查看更新缓存和其他系统垃圾分类。先阅读分类说明，再决定是否清理。
4. 核对明细并确认后再删除。默认是永久删除。
5. 如果还要处理旧系统组件或系统还原相关数据，请先阅读软件中的说明。这类项目的风险高于普通临时文件。

产品页写明：免费版每天最多清理 1 GB。更新缓存较大时，可能无法一次清理完。

## 需要注意什么？

- 系统正在安装更新时，不要清理更新文件。
- 清理更新缓存不会卸载 Windows，但可能去掉用于修复或回退更新的文件。
- 赤友清理大师 Windows版不会自动删掉扫描到的全部系统项目，由你选择要清理的内容。
- 它不能修复损坏的硬盘，也不能代替 Windows 更新疑难解答。

## 常见问题

### 清理更新缓存后，系统还会自动更新吗？
会。Windows 以后仍可重新下载更新。你清理的是残留或缓存的更新文件，并没有关闭 Windows 更新。

### Windows.old 可以删吗？
Windows.old 是以前的 Windows 安装，不是临时文件夹。只有在新系统已经稳定、并且你不再需要回退时，才考虑删除。删除后就不能再走这条回退路径。

### 为什么显示的占用很大？
更新残留和较旧的系统文件可能会占用较多空间。列表中的大小是扫描到的结果，不是你勾选并清理后一定能释放的空间。

## 官方链接

- [产品官网](https://aibotech.cn/windows-cleaner/) · [帮助文档](https://aibotech.cn/windows-cleaner/online-help.html) · [最新 Release](https://github.com/iBoysoft/iBoysoft-Cleaner-Windows/releases/latest)
- 相关教程：[清理 C 盘、释放磁盘空间](how-to-free-up-disk-space-windows.md) · [教程目录](README.md)
