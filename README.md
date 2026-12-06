# Flashcards

A single-file flashcard app (`index.html`) for students. No server or internet needed: it works when hosted, or when the file is simply sent to a student and double-clicked.

## What students can do

- Build cards with any number of **text boxes** (bold, italic, underline, superscript, subscript, bullets, four text sizes) and **diagram boxes** (draw with a pen, finger or mouse) on each side.
- Give each card a **topic** and optional **sub-topic tags**. Topics and tags already used are offered as suggestions, and different capitalisation is matched to the existing name.
- **Practise** filtered by topic, sub-topic and status, marking each card *Secure* or *Not yet secure*. Status and review history are stored per card.

## Where the data lives

Cards are saved in the browser's IndexedDB (localStorage is used if IndexedDB isn't available). Every card gets a GUID when it's created. The data belongs to that **browser on that computer**, which means:

- Opening the file in a different browser, on a different computer, or after the browser data is cleared shows no cards.
- In Chrome/Edge, every local `file://` page shares one storage area. A student who receives an updated copy of `index.html` keeps their cards. The database name (`DB_NAME` in the script) keeps the app's data separate from other local pages.
- The hosted copy and a local copy store their data separately.

That is why the app has three ways to get data out.

## Backups and exports

| Method | What it does |
|---|---|
| **Export → Copy as a table** | Puts HTML tables on the clipboard (one per topic, Front / Back columns, with diagrams as images) so students can paste them into OneNote, Word or Teams. A plain-text version is included too. |
| **Export → Save as PDF** | Lays out the same tables for printing. Students choose “Save as PDF” as the printer. |
| **Back up → Just download a backup file** | Saves `flashcards-backup-YYYY-MM-DD-HHMM.json` to Downloads. |
| **Back up → Connect backup folder** | (Chrome/Edge on a laptop or desktop.) Backs up automatically to a chosen folder (ideally OneDrive). See the rules below. |
| **Restore from a backup file…** | Either **adds** the backup to the current cards (matched by GUID, with the most recently edited version kept) or **wipes and replaces** them. |

Both exports use the current filters on the Cards page.

### Folder backup rules

- Backups go to one file per day: `flashcards-backup-YYYY-MM-DD.json`.
- While there are unsaved changes, that file is rewritten at most every **15 minutes**. A backup is also attempted when the tab is hidden or closed.
- Before a file is overwritten, its card GUIDs are checked. If any card in it no longer exists in the browser (it has been deleted), the file is left alone and a new one is started (`…-2.json`, `…-3.json`). This means a deleted card is always kept in at least one backup.
- The folder is remembered between visits. If the browser still has permission, backups carry on without asking. If it needs permission again, a banner offers **Allow and reconnect**, and Chrome may offer “Allow on every visit”. If the folder has been deleted or moved, the app forgets it and goes back to reminders.

### Reminders

If no folder is connected and there are changes since the last backup, the backup window appears after **20 minutes of use**. “Remind me later” restarts the count. Both times can be changed with `AUTO_BACKUP_MIN` and `REMIND_AFTER_MIN` at the top of the script.

## Browser support

Everything works in current Chrome and Edge. Firefox and Safari don't support connecting a folder, so students using them are offered only the download option.
