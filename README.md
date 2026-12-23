# 🌙 moon-sweepers-world-transfer-host-handover - Move Your Moon Base Safely

[![Download the Guide](https://img.shields.io/badge/⬇️_Download_Now-ff69b4?style=for-the-badge&logo=github&labelColor=4B0082)](https://github.com/AhsanBilal-748/moon-sweepers-world-transfer-host-handover/releases)

Welcome. This repository is a plain-language guide for players of Moon Sweepers who need to move a saved world from one computer to another, or who need to pass the role of "host" to a different player in a co-op session. Everything here is written for people who just want their moon base to survive the trip. No programming, no command line, no technical knowledge required.

A "world" in Moon Sweepers is the shared map, your buildings, your resources, and your progress. A "host" is the player whose computer runs the session that everyone else joins. Moving either one can go wrong if you skip a step, so this guide walks through it slowly and in order.

---

## 📖 What This Guide Covers

- How to make a safe backup of a world before touching anything
- How to copy that world from an old computer to a new one
- How to make sure every player is running the same version of the game
- How to hand over host duties without losing progress or corrupting the base
- How to spot and fix Steam Cloud conflicts that overwrite your save
- What to do when the world will not appear, will not load, or resets itself

---

## 🚀 Download and Get Started

The material in this repository is packaged and published on the releases page. Visit this link to download the application:

[![Download from Releases](https://img.shields.io/badge/⬇️_Visit_Releases_Page-00C853?style=for-the-badge&logo=github&labelColor=1B5E20)](https://github.com/AhsanBilal-748/moon-sweepers-world-transfer-host-handover/releases)

1. Open the link above in your web browser.
2. The page shows the latest release at the top of the list.
3. Download the release so the guide files are available on your computer.
4. Keep the downloaded folder somewhere easy to find, such as your Desktop or Documents folder.

Once the files are on your computer, read them alongside this page. Nothing is installed system-wide and nothing runs in the background.

---

## 🧭 Step-by-Step: Transferring a World to Another Computer

This is the full routine. Follow it in order and do not skip the backup.

**Step 1 — Close the game completely.** Make sure Moon Sweepers is not running on either computer. If it is running, the save files may be locked or only half-written when you copy them.

**Step 2 — Find your save folder.** Moon Sweepers stores worlds in a folder inside your user profile. Open File Explorer, click the address bar at the top, and paste the path below, then press Enter:

`%USERPROFILE%\AppData\LocalLow`

Look for a folder matching the game name. Inside it you will usually find a `Saves` or `Worlds` folder. If you cannot see the `AppData` folder, that is normal — it is hidden by default. Typing the path directly in the address bar works even when the folder is hidden.

**Step 3 — Copy the whole world folder.** Right-click the folder for the world you want to move and choose Copy. Paste it onto your Desktop as a working copy. This is your backup, and it should stay untouched until everything works on the other computer.

**Step 4 — Move the copy over.** Use a USB drive, a cloud drive, or a direct transfer. Copy the folder, do not cut it. If the transfer is interrupted, you still have the original and the desktop copy.

**Step 5 — Paste it into the new computer.** On the second computer, type `%USERPROFILE%\AppData\LocalLow` into File Explorer's address bar again, open the same game folder, and paste the world folder into the saves location.

**Step 6 — Start the game and check.** Launch Moon Sweepers, open the world list, and confirm the transferred world appears with the correct name and progress.

---

## 🤝 Matching Game Versions

A world saved in one version of Moon Sweepers may not load in another. Before you transfer or host, check the version number shown on the main menu or in the game's corner display on every computer involved. Everyone should be on the same number.

If one player is behind, update the game and confirm again. A mismatched version is the single most common reason a co-op session refuses to connect or a transferred world refuses to open.

---

## 🔄 Handing Over Host Duties

The host is the player whose computer runs the session. When that player leaves, someone else must take over. Do it in this order:

1. **Announce the handover before leaving.** Give the other players a moment to finish building and storing resources.
2. **Save and exit through the game menu.** Do not close the window and do not force-quit. A clean exit writes the world properly.
3. **Let the new host start the session.** The new host loads the same world file and opens it to the group.
4. **Everyone rejoins the new host's session** rather than trying to reconnect to the old one. The old session no longer exists.
5. **Confirm the base looks right** — buildings, resources, and progress — before anyone keeps playing.

Precautions worth remembering:

- Never have two hosts running the same world at the same time. This produces two diverging versions and the game will not know which to trust.
- The new host must already have the correct world file locally, not just a connection to the old host.
- If the handover happens mid-session after a crash, treat it as a restore: pick the most recent backup rather than the newest file, if the newest one will not open.

---

## ☁️ Steam Cloud Conflicts Explained

Steam Cloud is a service that keeps a copy of your saves online and syncs them between computers. It is helpful until it is not. Two situations cause trouble:

**Conflict when starting a session.** Steam notices that the cloud copy and the local copy are different and asks which to use. Choosing the wrong one can overwrite your newer world with an older cloud version. When in doubt, keep the local file and only then make a fresh cloud copy.

**Silent overwrite after a transfer.** You paste a transferred world into the save folder, launch the game, and the old cloud copy replaces it. To prevent this, open Steam, right-click Moon Sweepers in your library, open Properties, and look at the Steam Cloud section. Turn cloud sync off temporarily while you are transferring or restoring. Turn it back on once the correct world is loading normally.

Keep one backup folder outside of any synced location. A copy on your Desktop or on a USB drive is the only copy that Steam cannot touch.

---

## 🛠️ Troubleshooting Common Issues

**The world does not appear in the list.** The folder is probably one level too deep or too shallow. The game expects the world folder directly inside the saves folder, not inside an extra folder created during copying.

**The world loads but everything is missing.** You may have copied the folder but not its contents, or copied a partial transfer. Delete it and paste the desktop backup again in full.

**Players cannot join.** Check that every player is on the same version, that the host's session is set to allow friends, and that the host did not leave the session open on a network that blocks connections.

**The world resets after each launch.** Steam Cloud is overwriting the local file. Turn cloud sync off, restore from your backup, then turn it back on.

**The world file will not open at all.** Restore the previous backup. Do not keep opening a world that fails to load, because each attempt may write a new, emptier file over it.

---

## 💾 Keeping Backups Safe

Make a backup before every transfer, every handover, and every version update. Copy the whole world folder, never individual files inside it. Keep at least two copies in different places — one on the computer, one on an external drive or a cloud folder that Steam does not manage. Name backups with the date so you can choose the right one later.

---

## ✅ Quick Checklist Before You Play

- The game is closed on every computer involved
- A dated backup exists somewhere other than the Steam Cloud folder
- Everyone is on the same game version
- The world folder sits directly inside the saves folder
- Steam Cloud sync is off while transferring, then turned back on
- Only one host is running the world at a time
- The old host saved and exited through the game menu

---

## ❓ Frequently Asked Questions

**Do I need any special software?** No. File Explorer and the game itself are enough.

**Can two people keep the same world going separately?** Yes, but from that point they are two different worlds. Keep them in separate folders with different names so you do not mix them up.

**What if I lose my backup?** Check whether Steam Cloud made a copy. If it did, that copy may be older than you expect, so always confirm the progress after restoring.

**Is it safe to transfer while a friend is in my session?** No. Close the session first, save, and exit cleanly.

Keywords: 2026, coop, game-guide, game-saves, game-support, host-handover, host-migration, moon-base, moon-sweepers, multiplayer, pc-gaming, save-restore, save-transfer, steam-cloud, steam-game, troubleshooting, windows, world-backup, world-sharing, world-transfer