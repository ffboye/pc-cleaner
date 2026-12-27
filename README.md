# PC Cleaner

**See what fills up your disks on Windows, and get the space back.**

One small native app written in Rust. No installer and no background service.

![Suggestions, each with the reason why](screenshots/suggestions.png)

## Suggestions, each with a reason

PC Cleaner has its own scanner. It doesn't only list big things, it tells you why you can probably do without them:

- **Exact copies:** files with the same contents, compared in full, even on different disks. It always keeps one.
- **Old downloads:** installers from over a month ago, and archives you've already unpacked.
- **Build folders:** `node_modules`, Rust `target`, Unity `Library` and others, in projects you haven't touched for two weeks.
- **Steam leftovers:** folders of games that Steam no longer has installed.
- **App leftovers:** caches that apps download again, from a built-in database.
- **Forgotten files:** big videos and archives you haven't changed in six months.

## Also in the app

- **Junk:** temporary files, browser, shader and app caches, and the Recycle Bin
- **Large files:** your own files over 100 MB, with a shortcut to the folder
- **Apps:** everything installed, including Steam games, sorted by size
- **More than one disk:** switch each disk on or off, and see it as a block map

![Overview of two disks](screenshots/overview.png)

## Careful by design

- Suggestions are never ticked for you.
- It shows what will go and asks before every delete. Deleting is permanent and skips the Recycle Bin.
- Everything is checked again right before it is deleted. If a file changed since the scan, it stays.
- Files in use are skipped, and links to other folders are never followed.
- Program folders, games and app data are left out of the file suggestions.

![The question before deleting](screenshots/confirm.png)

## Status

In development for Windows 11. [Download the newest version](../../releases/latest/download/PC-Cleaner.exe). The source code isn't public. Ideas and bug reports are welcome in [Issues](../../issues).

The screenshots use made-up files.
