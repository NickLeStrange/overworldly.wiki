![The Settings tab](images/settings.png)
*The Settings tab. Use the search box to find a setting quickly.*

## Manager options (top of the Settings tab)

These belong to this app and change straight away:

| Option | What it does |
|---|---|
| Folder button | Opens the server's folder. |
| Restart automatically after a crash | Turns the automatic restart on or off. |
| 🟧 **Java:** Maximum / Starting memory | How much RAM the server may use. More memory helps with more players, but leave plenty for your computer. |
| 🟧 Java executable | Leave it empty. The app finds Java by itself. |
| Update server software | **Check for Updates…** sees if a newer official version is out and updates to it step by step, with a backup first. (See [Backups &amp; updates](Backups-and-Updates).) |
| Back up world and settings | Saves a checked copy of your world and settings. See [Backups &amp; updates](Backups-and-Updates). |
| Restore a backup | Puts one of the server's backups back. See [Restoring a backup](Restoring-a-Backup). |

## Server settings (General and Advanced)

These are the server's own settings, stored in a file called `server.properties`. They appear after the server has been started once, because that's when the file is created. Switches are on/off settings, lists offer choices, and number boxes have **−** and **+** buttons.

- **Save** writes your changes. Most settings only take effect after a **restart**.
- **Save &amp; Restart** (shown while the server runs) does both in one click.
- **Revert** throws away changes you haven't saved.
- Each save also keeps the previous file as `server.properties.bak`, just in case.

## The most useful settings

| Setting | In plain words |
|---|---|
| 🟧 **Java:** Message of the day | The text shown under your server's name in the server list. |
| 🟦 **Bedrock:** Server name | The name shown in the server list. |
| Gamemode | Survival, creative or adventure, for new players. |
| Difficulty | Peaceful (no monsters) up to hard. |
| Max players | How many people can be online at once. |
| 🟧 **Java:** Whitelist | When on, only players on the list can join. Add someone with the *whitelist add* command. |
| 🟦 **Bedrock:** Allowlist | When on, only players on the list can join. Add someone with the *allowlist add* command. |
| Online mode | Checks that every player owns the game. **Keep it on.** |
| World name | The world's folder. **Changing it starts a brand-new world** (the old one is kept, and you can switch back). |
| World seed | The “recipe” for a new world. Leave empty for a random one. Only used when a new world is made. |
| View distance | How far players can see. Lower it if the server is slow (laggy). |
| 🟧 **Java:** PvP | Whether players can hurt each other. In newer versions this isn't in Settings any more: it's a game rule. Send `gamerule pvp false` on the Console tab to turn it off. |
| 🟧 **Java:** Hardcore | One life only! |
| 🟦 **Bedrock:** Allow cheats | Lets operators use commands in the game. |
| Server port | The “door number” players connect to. Only change it if two servers run at once: each needs its own port. |

Curious about a setting that isn't here? [Every setting explained](Every-Setting-Explained) has them all.

---

⬅️ Previous: [Kits](Kits) · Next: [Every setting explained](Every-Setting-Explained) ➡️
