# iBoysoft Cleaner for Windows

**English** | [简体中文](README.zh-CN.md)

iBoysoft Cleaner for Windows is a PC cleaner and optimizer for Windows. It helps you scan and remove system junk, analyze disk space, manage apps and startup items, and free memory. You review the scan results first, then choose what to clean.

[Product page](https://www.m3datarecovery.com/windows-cleaner/) · [Help](https://www.m3datarecovery.com/windows-cleaner/help.html) · [Version history](https://www.m3datarecovery.com/windows-cleaner/upgrade-history.html) · [Download](https://download.iboysoft.com/download/downloadfile.php?p=wincleaner&d=download_page) · [Tutorials](docs/tutorials/README.md)

> This repository holds documentation, an agent skill, and community files. It is not the source code of the product.

## What can iBoysoft Cleaner for Windows do?

- **Junk cleanup:** scan system cache, logs, temporary files, app caches and leftovers. The Help page also lists Windows Update cache, Prefetch, thumbnail cache, crash dumps, error reports and the Recycle Bin.
- **Disk space analysis:** find which folders and large files take up space, then decide what to delete.
- **AI file purpose analysis:** get an explanation of what a file is for. The result is advisory, you confirm any deletion, and it needs an internet connection.
- **App management:** uninstall apps, check leftovers, and migrate supported apps to another drive. Migration history and rollback are described on the English Help page.
- **Startup optimization:** review startup items (the Help page lists Startup Folder, Scheduled Tasks, Services and Right-click Menu entries) and turn off the ones you do not need.
- **Memory release:** free memory manually, or automatically (automatic release needs an upgrade in the app). This is not the same as deleting files.

## How do I install it and get started?

1. Download the installer from this repository's [latest GitHub Release](https://github.com/iBoysoft/iBoysoft-Cleaner-Windows/releases/latest) or the [download center](https://www.m3datarecovery.com/download/).
2. Run the installer on a Windows PC. Use the Windows version only; the Mac installer and license do not work on Windows.
3. Start a scan, review the categories and details, and select what to clean.
4. Open the [Help page](https://www.m3datarecovery.com/windows-cleaner/help.html) if a step is unclear.


## Where can I find Windows cleanup tutorials?

Step-by-step guides for common Windows 11 and Windows 10 cleanup tasks, including built-in methods and iBoysoft Cleaner for Windows, are in [docs/tutorials](docs/tutorials/README.md):

- [How do I free up disk space on Windows 11 or Windows 10?](docs/tutorials/how-to-free-up-disk-space-windows.md)
- [How do I delete temporary files on Windows?](docs/tutorials/how-to-delete-temporary-files-windows.md)
- [How do I clean the Windows Update cache?](docs/tutorials/how-to-clean-windows-update-cache.md)
- [How do I find large files on Windows?](docs/tutorials/how-to-find-large-files-windows.md)
- [How do I disable startup programs on Windows?](docs/tutorials/how-to-disable-startup-programs-windows.md)
- [How do I uninstall programs and leftovers on Windows?](docs/tutorials/how-to-uninstall-programs-and-leftovers-windows.md)
- [How do I clean WeChat or QQ cache on a Windows PC?](docs/tutorials/how-to-clean-wechat-qq-cache-windows.md)

## Which Windows versions are supported?

The official pages do not agree, so each source is listed separately.

| Source | Systems listed |
| --- | --- |
| English product page and Help | Windows 11, 10, 8.1, 8, 7 (64-bit) |
| English download center and version history | The above plus Windows Server 2022, 2019, 2016, 2012, 2008 (history says 64-bit) |

## Is it free?

Both product pages say the free version cleans up to 1 GB per day and allows 3 AI analyses per day, and that paid versions remove those limits. The English Help FAQ says AI analysis needs a valid license, which differs from the product pages. Prices are on the official purchase pages.

## How do I download it?

Download the Windows installer from this repository's latest GitHub Release:

<https://github.com/iBoysoft/iBoysoft-Cleaner-Windows/releases/latest/download/iBoysoft_Cleaner_Setup.exe>

Alternative official download: <https://download.iboysoft.com/download/downloadfile.php?p=wincleaner&d=download_page>

Previous versions, if any, are also available on the [Releases](https://github.com/iBoysoft/iBoysoft-Cleaner-Windows/releases) page.

### Version history

| Version | Date | Notes |
| --- | --- | --- |
| V2.0 | November 13, 2026 | First release, from the [official version history](https://www.m3datarecovery.com/windows-cleaner/upgrade-history.html): system junk cleanup; application management; disk space management; startup item management and startup speed optimization; CPU and memory usage management; disk read/write speed test. That page also lists support for Windows 11–7 and Windows Server 2022–2008 (64-bit); see the system requirements table above for how other official pages differ. |

## Can I use it from an AI agent?

Yes. This repository includes an agent skill at [skills/iboysoft-cleaner/SKILL.md](skills/iboysoft-cleaner/SKILL.md) ([Chinese version](skills/iboysoft-cleaner/SKILL.zh-CN.md)). It lets an agent explain the product, scan, preview and clean after your confirmation, manage apps and startup items, and check your license state. It never cleans without a confirmed preview.

## Frequently asked questions

### Does it delete files permanently?
By default, yes. Deleted files do not go to the Recycle Bin and are usually not recoverable, so back up important data first.

### Does it delete all junk automatically?
No. You review the results first. Personal files, large files and chat records are not selected by default.

### Is the scan total the same as the space I will free?
No. The scan total is what was found. The space you free depends on what you select and clean.

### Does it repair disks, recover data or replace antivirus?
No. It is not a data recovery tool, it cannot repair a damaged disk, and it is not antivirus software.

### Can it migrate every app to another drive?
No. Only supported apps can be migrated. The Help page says system apps can only be uninstalled, and migration does not target C:, external drives or virtual disk partitions.

### Can I use one license on Mac and Windows?
No. The Windows and Mac installers and licenses are not interchangeable.

### Is it safe to turn off startup items?
Do not disable system components, security software or drivers. Do not turn off system protection to run a scan.

For more answers, see the [Help page](https://www.m3datarecovery.com/windows-cleaner/help.html).

## How do I report a problem or suggest a feature?

Check the [Help page](https://www.m3datarecovery.com/windows-cleaner/help.html) first. Use the Bug template for bugs and the Feature template for suggestions. Report security issues privately as described in [SECURITY.md](SECURITY.md).

## What is the license?

See [LICENSE](LICENSE). This is iBoysoft's generic end-user license agreement. The official text is also at <https://iboysoft.com/license-agreement.html>.
