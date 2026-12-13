Did a creeper wreck your base, or did a change go wrong? Put the server back to how it was in a backup.

1. Open **☰ → Restore a Backup…**. (There's also a **Restore…** button in the Settings tab and in the backup part of the Schedule tab.)
2. If you have more than one server, check that the right one is chosen under **Server** at the top. You only ever see that server's own backups.
3. Find the backup you want. Each one shows the **date and time** it was made, its **size**, how it was made (automatically, by hand, or just before a restore), and whether it has the world, the settings or both. Click **Restore…**.
4. The app reads the whole backup to check it's complete and undamaged. Nothing on your server changes yet.
5. Choose what to put back: **the world**, **the server settings**, or both.
6. Leave **Back up the current server first** on. Then you can undo the restore: your server as it is now shows up in the list as **Made before a restore**.
7. Click **Restore This Backup**, read what will happen, and confirm.

![The Restore a Backup window listing a server's backups](images/restore-list.png)
*The server's backups, newest first, with their date, time and size. The bin button deletes a backup for good, to free up space.*

![Choosing what to restore](images/restore-choices.png)
*After the check: choose what to restore, keep a copy of the server as it is now, and see how much disk space is needed.*

> **⚠️ Restoring replaces things**
>
> The world (and settings) you have now are replaced by the backup's. If you turn off **Back up the current server first**, there's no way back: the last question warns you about that, and its button says **Replace for Good**.

> **💡 Is the server running?**
>
> That's fine. The app tells the players, stops the server, restores the backup and starts it again. If anything goes wrong, the server starts again with the world it had.

> **💡 Disk space**
>
> The backup is unpacked next to your server and then swapped in, and the old world is deleted, so your server folder doesn't grow. The app shows how much free space is needed while it works, and won't start if there isn't enough. To make room, delete old backups in the list with the bin button.

Only the world and the server's settings files are restored. The app's own options for the server (memory, schedules, backup folder) aren't changed.

---

⬅️ Previous: [Backups & updates](Backups-and-Updates) · Next: [The web portal](The-Web-Portal) ➡️
