# How do I clean the Windows Update cache?

You can clean Windows Update leftovers on Windows 11 or Windows 10 from Storage Temporary files, or from Disk Cleanup after you choose Clean up system files. Only do this when an update is not currently installing. [iBoysoft Cleaner for Windows](https://www.m3datarecovery.com/windows-cleaner/) can include Windows Update cache in a junk scan, then clean the items you confirm. Do not treat previous Windows installations as ordinary temporary files if you still need to roll back.

## How do I clean Windows Update files with built-in tools?

1. Make sure Windows Update is not downloading or installing an update. Open Settings, then Windows Update, and wait until it is idle.
2. Open Settings, then System, then Storage, then Temporary files. If Windows Update Cleanup or similar items appear, review them and remove only what you intend to delete.
3. For a more complete list, search for Disk Cleanup, or start `cleanmgr`, select the system drive, and choose Clean up system files. Review Windows Update Cleanup and, if listed, Temporary Windows installation files.
4. Confirm the deletion and wait until it finishes. You may need administrator approval.
5. Leave “Previous Windows installation(s)” or Windows.old unchecked unless you are sure you no longer need to roll back to the earlier version.

Avoid manually deleting folders under Windows that you cannot identify. If an update is stuck, use Windows Update troubleshooter in Settings before removing files.

## How do I clean update cache with iBoysoft Cleaner for Windows?

1. Download the latest installer: <https://github.com/iBoysoft/iBoysoft-Cleaner-Windows/releases/latest/download/iBoysoft_Cleaner_Setup.exe>. Alternative official download: <https://download.iboysoft.com/download/downloadfile.php?p=wincleaner&d=download_page>.
2. Run a junk cleanup scan.
3. Look for Windows Update cache and other system junk categories. The [Help page](https://www.m3datarecovery.com/windows-cleaner/help.html) lists Windows Update cache among the cleanup items, along with other system caches and logs.
4. Review the details and confirm before cleaning. Default deletion is permanent.
5. If you also need to free space from old system components or restore-point related data, read the in-app description first. Those items are higher risk than ordinary temporary files.

The product pages say the free version can clean up to 1 GB per day, which may not cover a large update cache in one go.

## What should I watch out for?

- Do not clean update files while Windows is installing an update.
- Cleaning Windows Update cache does not uninstall Windows, but it can remove files used to repair or roll back an update.
- iBoysoft Cleaner for Windows does not automatically delete every system item it finds. You choose what to clean.
- This software cannot repair a damaged disk and is not a substitute for Windows Update troubleshooting.

## Frequently asked questions

### Will cleaning the update cache stop Windows from updating?
No. Windows can download updates again later. You are removing leftover or cached update files, not turning Windows Update off.

### What about Windows.old?
Windows.old is a previous Windows installation, not a temp folder. Delete it only if the new system has been stable and you no longer need to go back. After it is removed, that rollback path is gone.

### Why is the listed size so large?
Update leftovers and older system files can be large. The listed size is what was found, not a promise of how much space you will free after you make a selection.

## Official links

- [Product page](https://www.m3datarecovery.com/windows-cleaner/) · [Help](https://www.m3datarecovery.com/windows-cleaner/help.html) · [Latest release](https://github.com/iBoysoft/iBoysoft-Cleaner-Windows/releases/latest)
- See also: [Free up disk space](how-to-free-up-disk-space-windows.md) · [Tutorials index](README.md)
