- **Back up world and settings** (Settings tab, or **Back up now** on the Schedule tab) saves a checked `.tar.gz` copy of your world and server settings into the backup folder. Stop the server first, so the world is fully saved. The app can also back up by itself when it restarts the server: see [Messages, restarts &amp; backups](Messages-Restarts-and-Backups).
- **Restoring a backup:** use **Restore a Backup** in the app, explained just below.
- 🟧 **Java:** Data packs are kept inside the world folder, so they're in your backups too.
- **☰ → Open Server Folder** shows all the server's files.
- **☰ → Remove Server from List** only removes it from the app. Its files and worlds stay on your computer.

## Updating a server to the newest version

Updating is up to you: the app never updates a server by itself. In the **Settings** tab, click **Check for Updates…** next to **Update server software** (in the web portal: **Settings → Server software**). The app then goes one step at a time, and nothing changes until you click to go on:

1. **Is there a newer version?** The app asks Mojang. If your server is up to date, it says so, and that's it.
2. **What may stop working.** Read the list: the world can't go back to an older version afterwards, and the packs you use (data packs and resource packs, or Bedrock add-ons) may not work with the new version. 🟧 **Java:** It also says if the new version needs a newer Java.
3. **Back up first?** Click **Back Up** (recommended). If the server is running, it's stopped first, so the world is fully saved. When the backup is saved and checked, click **Update to …** to go on. You can also skip the backup, but then you can't go back.
4. **The update.** The new official server is downloaded and installed. The world, the settings, the allowlist and the packs stay where they are. Your [kits](Kits) are written again for the new version by themselves. Packs made for an older version are listed: they're turned off when the server starts (turn them on again in the Packs tab to try them anyway, or look for a newer version of them).
5. **Start and check.** Click **Start and Check**. The app starts the server and shows its console while it starts. The first start after an update can take a few minutes, because the server brings the world up to date. Then it lists the **errors and warnings** the server printed while starting. Many warnings are harmless, but read them: they tell you if something, often a pack, didn't load. If the server didn't start, open the console to see why, or [restore the backup](Restoring-a-Backup).

> **⚠️ Players need the same version**
>
> 🟦 **Bedrock:** Players can only join a server of the same version as their game, so update when their games have updated. 🟧 **Java:** Players need to choose the new version in their launcher (it's usually the newest one already).

---

⬅️ Previous: [Older versions](Older-Versions) · Next: [Restoring a backup](Restoring-a-Backup) ➡️
