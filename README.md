# PC Cleaner

**See what fills up your disks on Windows, and get the space back.**

One small native app written in Rust. **[Download the setup](../../releases/latest/download/PC-Cleaner-Setup.exe)** for Windows 10 or 11 (64-bit). It installs for you only and doesn't need admin rights.

![Suggestions, each with the reason why](screenshots/suggestions.png)

## Suggestions, each with a reason

PC Cleaner has its own scanner. It doesn't only list big things, it tells you why you can probably do without them:

- **Exact copies:** files with the same contents, compared in full, even on different disks. It always keeps one.
- **Old downloads:** installers from over a month ago, and archives you've already unpacked.
- **Build folders:** `node_modules`, Rust `target`, Unity `Library` and others, in projects you haven't touched for two weeks.
- **Steam leftovers:** folders of games that Steam no longer has installed.
- **Leftovers of removed apps:** folders that stayed behind after you removed an app. It has to have seen that app installed in an earlier scan.
- **Caches:** things that apps download again, from a built-in database.
- **Forgotten files:** big videos and archives you haven't changed in six months.

## Also in the app

- **What changed:** which disks got fuller since an earlier scan, and which folders grew
- **Junk:** temporary files, browser, shader and app caches, and the Recycle Bin
- **Large files:** your own files over 100 MB, with a shortcut to the folder
- **Folders:** click through your disks by size
- **Apps:** everything installed, including Steam games, sorted by size
- **Startup:** choose which apps start with Windows
- **More than one disk:** switch each disk on or off, and see it as a block map

![Overview of two disks, and what changed on them](screenshots/overview.png)

Two more things are off until you switch them on in Settings: a warning when a disk is almost full, and cleaning junk by itself every week or month. Windows starts a short check every few hours for these. Nothing keeps running in between.

## Careful by design

- Suggestions are never ticked for you.
- It shows what will go and asks before every delete. Only junk cleaning that you switched on yourself runs without asking.
- Large files and most suggestions go to the Recycle Bin, so the space is free once you empty it. You can switch that off. Junk, caches and build folders are deleted permanently.
- What doesn't fit in the Recycle Bin stays where it is.
- Suggestions are checked again right before they are deleted. If a file changed since the scan, it stays.
- Files in use are skipped, and links to other folders are never followed.
- Nothing in a folder you protect is ever suggested or deleted.

![The question before deleting](screenshots/confirm.png)

## Download and updates

- [Setup](../../releases/latest/download/PC-Cleaner-Setup.exe), with a Start menu entry and an uninstaller
- [Only the app](../../releases/latest/download/PC-Cleaner.exe), without installing

Windows may warn about an unknown publisher, because the app has no paid code-signing certificate. New versions are installed when the app opens, and only if their signature is right. You can switch that off in Settings.

The source code isn't public. Ideas and bug reports are welcome in [Issues](../../issues).

The screenshots use made-up files.
