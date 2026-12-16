![The Console tab with a running server](images/console.png)
*The top bar shows the server's status, how many players are online and how long it has been running. The panel on the right shows how hard your computer is working.*

## Start, Restart, Stop

| Status | What it means |
|---|---|
| **Stopped** | The server is off. Nobody can join. |
| **Starting** | It's loading the world. Wait until it says **Running**. |
| **Running** | Ready! Friends can join now. |
| **Restarting / Stopping** | Saving the world and shutting down. Give it a moment. |
| **Working** | Busy downloading an update or making a backup. |

**Stop** always saves the world first. If the server ever crashes, the app restarts it by itself (it gives up after 3 crashes in 10 minutes, so it doesn't loop forever). If a server stops responding completely, use **☰ → Force Kill Server**. That's a last resort, because the latest changes may not be saved.

## Closing the app: your servers can keep running

Your servers don't run inside the app's window. They run in a small **background service** that the app starts for you, so they can keep going after you close the window. When you close the app while a server is running, it asks what you want:

- **Keep Running**: the window closes, and your servers keep running for your players. Open the app again any time to see them, with their console, players and graphs just as they were.
- **Stop Servers &amp; Quit**: every server saves its world and stops safely, then the app and the service close.
- **Cancel**: nothing changes and the window stays open.

If no server is running, the app just closes. The background service closes by itself when there's nothing left for it to do.

## Setting up remote access

Remote access will let you look after your servers from a web browser on another computer, tablet or phone in your home. It's **off** until you turn it on, and your computer has to be prepared for it first. Open **☰ → Remote Access…** to see exactly what that does before anything changes:

- A **system user called mcserver** is created. Your servers run as this user from then on, not as you, so the web portal could never reach your own files. It can't log in and has no password.
- The background service is installed in `/opt/mc-server-manager` and **starts with the computer**, so the portal can reach your servers even when you're not logged in. It can only change its own folder.
- Your servers **move** to `/var/lib/mc-server-manager/servers`. Every file is checked after copying, and the originals are deleted only once the servers work in their new place. You still have full access to them, and **☰ → Open Server Folder** still works.
- **Caddy**, the web server that will show the portal over a secure connection, is installed and stays switched off until you turn the portal on. On Ubuntu, Debian, Fedora and RHEL (and Rocky Linux, AlmaLinux and CentOS Stream) it comes from Caddy's own website; on openSUSE (Tumbleweed and Leap) it's openSUSE's own copy of Caddy. Systems based on these work too. On other systems, install Caddy yourself, as [Caddy's website](https://caddyserver.com/docs/install) explains; the app tells you if it's needed. [Caddy, the portal's web server](Caddy-the-Portals-Web-Server) explains it all.

Stop your servers first, then click **Set Up Remote Access…**. Your computer asks for **your password**. It asks every time anything about remote access changes, so nobody who sits down at your unlocked computer can change it. Setting up takes a few minutes, and the dialog shows each step. Afterwards, click **Restart the App**.

Once remote access is set up, closing the app never stops the background service: it keeps running for the portal. **Stop Servers &amp; Quit** stops your servers, but the service itself keeps going.

> **ℹ️ Updating and removing**
>
> When you update the app, a bar at the top of the window says your servers run on an older version, until you update the background service: click **Update…** there (or use **☰ → Remote Access…**). New features, like kits, play time and network traffic, only work once the service is updated. Updating it stops any running servers safely, and you start them again afterwards. **Remove…** puts everything back as it was: your servers move back to `MinecraftServers` in your home folder (checked first), and the mcserver user, the service and Caddy (if the app installed it) are removed.

## Portal users

Once remote access is set up, **☰ → Remote Access…** lists the **portal users**: the people who'll be able to sign in to the web portal. Click **+** to add one, or click a user to change them. Your computer asks for **your password** for every change.

- **User name and password.** The password needs at least 12 characters. A short sentence is easy to remember and hard to guess.
- **Authenticator app.** Signing in also takes a 6-digit code from an app on the person's phone (such as Google Authenticator, Microsoft Authenticator, Aegis or 2FAS), so a password on its own isn't enough. Scan the QR code with the app, or type the key under it, then type the code the app shows: the user is only added once the code is right. If you switch off **Set up their authenticator app now**, they set it up the first time they sign in instead, so only do that if you hand them the password yourself.
- **What they may do.** Switch on each thing the person may do: start and stop servers, send console commands, change settings, packs or schedules, make, restore or delete backups, set up or remove servers, see the activity log, or manage other users. Everyone can see the servers they have access to.
- **Console commands.** Switch off **Any command** to list the only commands they may send, such as `say list tell`. Leave `execute`, `function` and `schedule` out of a limited list: each of them can run any other command.
- **Servers.** Switch off **All servers** to choose which servers they can use. Servers they set up themselves are added to their list.

On a user's page you can also turn their account off (they're signed out at once), unlock them after too many wrong tries, give them a new password, set up their authenticator app again if they lose their phone, or remove them. A user who manages other users can only give the permissions, servers and commands they have themselves, and can't change anyone who has more.

> **ℹ️ Wrong passwords**
>
> After 5 wrong passwords or codes in a row, a user is locked out for 15 minutes. You can unlock them sooner from their page.

**Activity** lists who changed what and when: changes from this app and from the portal, sign-ins, and anything that was refused. Passwords and authenticator keys are never written to it.

## Keeping the app running in the background

Want your servers to keep running without the app's window in the way? Open the menu **☰** and switch on **Run in Background (System Tray)**. It's off until you turn it on. Then:

- Closing the window, or clicking its **minimize** button (the **\_** at the top right), hides it. The app leaves the dock and keeps running as a small icon in the **system tray** at the top right of the screen. Your servers keep going.
- **Click the tray icon** to bring the window back. **Right-click** it to see which servers are running, or to **Quit**. Quitting asks whether to keep your servers running or stop them, just like closing the window.
- Starting the app again from your app list also brings the window back.

> **ℹ️ Good to know**
>
> On Ubuntu, tray icons come from the **Ubuntu AppIndicators** extension, which is on by default. If it's off, the app tells you, and you can turn it on in the **Extensions** app. Keyboard shortcuts that minimize windows (like <kbd>Super</kbd>+<kbd>H</kbd>) still minimize the app normally, so use the window's own minimize button to send it to the tray.

## Server resources: how hard is your computer working?

Next to the Console is the **Server resources** panel (in the web portal: the **Status** page). The graphs scroll sideways like a heart monitor: the newest moment is on the right, and they show the last 5 minutes.

| What you see | What it means |
|---|---|
| **CPU** (blue graph) | How busy the server keeps your computer's processor, as a share of the *whole* computer. A few percent is normal. Short spikes happen when players explore new land or lots of things happen at once. |
| **Server memory** (green graph) | How much memory (RAM) this server is using. On Java servers, the dashed line is your **Maximum memory** setting. |
| **Computer memory** | All of your computer's memory. Green is this server, grey is everything else (other apps and servers), and the empty part is free. |
| **Server network** (orange: received) (purple: sent) | How much the server receives from players and sends to them each second, and in all since it started. Sending is usually more than receiving, because the server sends the world to players. 🟦 **Bedrock:** Not available: Bedrock players connect over UDP, which your computer doesn't count server by server. |
| **Computer network** | Everything your computer receives and sends through its network connections (Wi-Fi, Ethernet): the servers, but also other programs, such as downloads, updates and video. |
| **World size** | How much disk space the world in use takes up. It keeps growing as players explore, and switches from KiB to MiB to GiB (1 GiB is 1024 MiB). Hover over it to see the world's folder. |

> **ℹ️ Java memory climbs, and that's OK**
>
> A Java server grabs memory as it needs it, and then **keeps** it instead of giving it back. So its green line usually creeps up toward the dashed line and stays there, even if nobody is playing. That's normal, not a problem. If the **Computer memory** bar is nearly full, lower **Maximum memory** in the Settings tab or close other programs.

Each server keeps its own history, even when you're looking at another one. When a server stops, its numbers show **—** and its graph fades off to the left. To make more room for the Console, click the **panel button** at the top right of the Console to hide or show it (the app remembers your choice). It also hides by itself when the window is narrow.

## The Console: the server's diary

The Console tab shows everything the server says. The colours help:

- **Purple**: messages from this app
- **Blue**: commands you sent
- **Yellow**: warnings (usually OK)
- **Red**: errors. Read these if something isn't working.

At the bottom you can send **commands** to the server. Pick one from the **Command** list (like *say*, *gamemode* or *time set*), fill in the boxes, and press **Send**. The person button next to a player box lists who's online. Or type any command yourself. The <kbd>↑</kbd> and <kbd>↓</kbd> keys bring back earlier commands.

## Auto-complete: let the app guess the next word

As you type in the command box, a list pops up with what could come next: command names, game modes, item names, online players and more. The top line shows how the rest of the command goes, for example `give <targets> <item> [<count>]`. Words in `< >` are what you fill in, and words in `[ ]` are optional.

| Key | What it does |
|---|---|
| <kbd>Tab</kbd> | Puts the highlighted suggestion in, then shows what can come after it |
| <kbd>↑</kbd> <kbd>↓</kbd> | Pick a different suggestion (then <kbd>Enter</kbd> puts it in) |
| <kbd>Esc</kbd> | Closes the list, so <kbd>↑</kbd> and <kbd>↓</kbd> bring back earlier commands again |
| <kbd>Enter</kbd> | Sends the command |

You can also click a suggestion. Not sure of an item's full name? Type part of it: `give Alex sword` lists every kind of sword.

> **ℹ️ Where the suggestions come from**
>
> 🟧 **Java:** The app asks your server for its own list of commands, so it matches your exact version. That happens once per version, in the background, and takes about 10 seconds. Until then, you get suggestions for the common commands. 🟦 **Bedrock:** The app knows Bedrock's commands itself, and reads item, block and mob names from your server's files.

Emoji can't be sent to the server, so the command box doesn't offer them.

## Players

![The Players tab](images/players.png)
*The Players tab: see who's online, and make someone an operator (admin), kick them or ban them. Below: the addresses players connect to, with copy buttons (see [Letting friends join](Letting-Friends-Join)).*

**Op** makes a player an **operator** (admin), so they can use commands in the game. Only give this to people you trust!

---

⬅️ Previous: [Your first server](Your-First-Server) · Next: [Letting friends join](Letting-Friends-Join) ➡️
