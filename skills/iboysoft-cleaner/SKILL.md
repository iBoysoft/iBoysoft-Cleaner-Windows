---
name: iboysoft-cleaner
description: Explain what iBoysoft Cleaner for Windows (x64) can do, or use it to scan and clean junk files, uninstall and move apps, view move history and roll back. Scan or optimize startup items only when the user asks explicitly.
---

# iBoysoft Cleaner for Windows

Windows system cleanup skill for [iBoysoft Cleaner for Windows](https://www.m3datarecovery.com/windows-cleaner/). Help: https://www.m3datarecovery.com/windows-cleaner/help.html

> Condensed public version. It describes behavior and verified CLI commands; it is not the full automation script.

## Is the user only asking what it can do?

If the user asks "what can you do" or "can it scan startup items", answer in conversation only. Do not run commands, check or install anything, scan, or submit any operation. Wait for the user to choose. Answering "can it" is not a request to do it.

Capabilities, short form:

- **Scan and clean:** scan the PC, show junk usage and suggested items (including eligible system components), preview, and clean after the user confirms.
- **App management:** report app space usage and how many apps can be uninstalled or moved. The user picks an app from the list, then confirms. Move history can be viewed, and a selected record can be restored to its original location after confirmation.
- **Startup optimization:** scan startup items on request, then enable or disable items after confirmation. A normal PC scan does not include startup items.

If the user names this skill with no question about features, run the default scan.

## What do I need before running anything?

- Windows 64-bit (x64). The CLI scanner supports a full-disk scan only; it cannot scan a chosen drive letter.
- The installer ships `iboysoft-cleaner.cli.exe`. If the CLI is missing, download the CLI package from the official site: https://aibotech.cn/download/iboysoft-cleaner.cli.zip (China) or https://download.iboysoft.com/download/iboysoft-cleaner.cli.zip (international). The CLI package is not the desktop installer.
- Verify the downloaded files carry a valid Authenticode signature from the publisher before use.
- Windows may show a UAC prompt when files are written to a protected folder.

## Which CLI commands exist?

All commands except the interactive `license activate` accept `--json`.

| Command | Purpose |
| --- | --- |
| `prepare --probe` | Check the local installation without changing it |
| `prepare --ensure [--language auto\|zh\|en]` | Install or complete the CLI, service and dependencies |
| `service status` | Show whether the Cleaner service is running |
| `license status` | Show the local license state |
| `license activate` | Interactive activation in the user's own terminal |
| `scan` / `scan --cached` | Full scan, or read the last cached scan result |
| `clean --scan ID --item N [--confirm PREVIEW_ID]` | Preview a group, then clean it after confirmation |

## How should the scan and report go?

1. Tell the user you are preparing or scanning. Report stage, elapsed time and discovered size during the scan.
2. A normal scan has two stages; wait for the service to report completion. Never assume a hang because the size is unchanged or no new log appeared.
3. If polling fails, check the original task state read-only. Do not rerun the scan, restart the service, or run extra commands to replace it.
4. Show the summary and a table of every non-empty category (found vs suggested size). Mention the product name once, at the top of the summary.
5. Show business names and sizes only. Do not show file paths, internal IDs or raw JSON. Do not call the scan total "freed space".
6. Explain why suggested size can be lower than found size: large files are left for the user to choose, chat categories suggest cache only, and chat records are left for review.

## How do I clean safely?

- "Clean now" starts a preview, not a deletion. The preview lists group names, estimated size, and any system components with their scope and skipped items. Clean only after the user confirms the whole preview.
- Never widen the scope beyond what the user selected. Run file groups and system components one after another.
- Deletion is permanent by default (not the Recycle Bin).
- System components carry extra risk and must be described in the preview:
  - **WinSxS (old system components):** cleanup makes installed updates impossible to uninstall.
  - **Restore points:** cleanup deletes existing shadow copies, so they cannot be used for recovery afterwards.
  - **Docker:** removes unused images, stopped containers, unused networks and build cache; volumes are not removed.
- If anything is busy, unknown or failed, stop, check read-only, and report the real result. Do not retry automatically.

## How do apps, move history and startup items work?

- **Apps:** list uninstallable or movable apps by space, top 10 first, with filter by name. Preview only after the user selects a specific app. Do not recommend uninstalling and do not include uninstall or move in one-click cleanup. Uninstalling may open the app's own uninstaller wizard. Moving transfers space between drives; it does not free overall space. One app at a time, and wait for the final state.
- **Move history and rollback:** list records newest first (app name, target drive, time). To roll back, the user selects a record, saves their work, and confirms. Running apps may be closed. Rollback is not a new move.
- **Startup items:** a scan is read-only and reports total, enabled and suggested-to-disable counts. Do not call right-click menu entries startup programs, and do not estimate speed gains. Disable only after a confirmed preview, and only non-system, non-protected items. Startup optimization does not use the cleanup quota.

## What about the free quota and licenses?

- The free tier can clean 1 GiB per day; the remaining quota comes from the service. When it runs out, report how much was cleaned, then offer the yearly and lifetime plans from the official checkout. Prices come from the checkout, not from this skill.
- Check `license status` before assuming a license is active. A purchase is not an activation.
- For manual activation, tell the user to run `license activate` in their own PowerShell window. Never ask for or collect an activation code in chat, and never add the code or `--json` to that command.

## Privacy notes

Newer CLI builds can send feature-usage statistics to the vendor. They do not read device identifiers.

## What is out of scope?

Not a data recovery tool, disk repair tool or antivirus. No disk cloning, BitLocker, boot disk creation or file shredding. Do not mix with iBoysoft Cleaner for Mac.
