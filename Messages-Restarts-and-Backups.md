The **Schedule** tab lets the app look after your server for you: it can post messages in the chat on a timer, restart the server now and then (after warning everyone), and make a backup while it's stopped.

![The Schedule tab](images/schedule.png)
*The Schedule tab: repeating messages, messages for players who join, and your message templates.*

## Message templates

A **template** is a message you write once and use again. Templates are shared by all your servers. The app starts you off with a few: a restart warning, a restart countdown, a welcome for new players and a “thanks for playing” message. Click **New** to make your own, or the pencil to change one.

![The message template editor](images/template-editor.png)
*The editor: pick colours and styles, and see roughly how the message looks in the game's chat.*

| Button | What it does |
|---|---|
| **B** *I* <ins>U</ins> ~~S~~ | Bold, italic, underlined, crossed out. 🟦 **Bedrock:** can't show underlined or crossed-out text, so there it looks normal. |
| **?!** | “Scrambled” (obfuscated) letters that keep changing, like a secret code. |
| **Colour** | The 16 colours Minecraft chat knows. |
| **Insert** | Adds a **placeholder** that the app fills in when it sends the message (see below). |
| Eraser | Removes colours and styles from the selected text (or from everything). |

Select some text first and then pick a colour or style, or pick them first and then type. **Show it as** chooses where players see it: in the **chat**, as a **big title** in the middle of the screen, or **above the hotbar**. Emoji can't be shown in Minecraft, so they're left out. To try a message, start the server and click **Send Test**.

| Placeholder | Becomes |
|---|---|
| `{server}` | The server's name |
| `{player}` | The name of the player who just joined (in join messages) |
| `{players}` | How many players are online |
| `{time}` | How long until a restart, like “5 minutes” |
| `{minutes}` / `{seconds}` | Just the number of minutes or seconds left |
| `{clock}` | The time on your computer's clock, like 18:30 |

## Repeating messages

Click **Add** under **Repeating messages**, pick a template, and choose how often: every so many **minutes**, **hours** or **days**. Leave **Only when players are online** on, so it doesn't talk to an empty server. Use the switch to pause a message, and the paper plane to send it right now.

## Messages when a player joins

Click **Add** under **When a player joins** to greet players as they arrive, show them the rules, or tell everyone who's here. For each one, choose:

- **Message**: the template. Put `{player}` in it for the player's name, like “Welcome, {player}!”.
- **Show it to**: just **the player who joined**, or **everyone on the server**.
- **Wait before showing it**: a few seconds, so the world has loaded for them and they don't miss it (3 seconds to start with).
- **Only the first time they join**: for welcoming new players.

You can add several, for example a welcome just for new players and a “{player} is here!” for everyone.

> **ℹ️ How does it know who's new?**
>
> 🟧 Java servers remember everyone who has joined, and the app uses that list. 🟦 Bedrock servers don't keep a list, so the app starts one: players count as new the first time the app sees them join.

## Restarting on a schedule

![Scheduled restart settings](images/schedule-restart.png)
*Scheduled restart: when to restart, when to warn players, and the 10-second countdown.*

1. Switch on **Restart on a schedule**.
2. Under **When**, pick **Every few hours or days** (counted from when the server started) or **Every day at set times**, like `04:00` or `04:00, 16:00` (24-hour clock).
3. In **Warn players**, type how many minutes before the restart to warn them, like `15, 5, 1`. Each warning uses the **Warning message** template.
4. Leave **Count down the last 10 seconds in chat** on for a “10… 9… 8…” countdown.

**Restart the server when the time is up** is normally on. Turn it off if you only want the warnings (for example, if you restart by hand). **Next restart** shows when it will happen. **Skip** skips just the next one, and **Restart with Countdown…** starts a countdown right now, with the same warnings. While a countdown is running, a bar at the top of the window shows the time left, with a **Cancel Restart** button. If you cancel after players were warned, they're told it's off.

> **ℹ️ Nobody online?**
>
> If nobody is on the server, there's nobody to warn, so the app doesn't send the messages (the Console says so). The restart still happens.

## Backups when restarting

When a scheduled restart (or a countdown) runs out, the app stops the server, then makes a backup while it's stopped. Under **Backup when restarting**, choose what goes in:

- **The world**: everything your players built.
- **The server settings**: `server.properties`, the operators list, the whitelist or allowlist, bans and permissions, plus this app's settings for the server.

The backup is packed into a single `.tar.gz` file in the **backup folder** (normally `backups` inside the server folder; click the pencil to choose another one, like a USB drive). The app then **reads the whole file back** to make sure it isn't damaged, and only then starts the server again. If something goes wrong (for example, the disk is full), the server starts anyway, so your friends can still play, and the app tells you what happened.

To save space, **Automatic backups to keep** deletes the oldest automatic backups when there are more than that number (10 at first; 0 keeps them all). Backups you make by hand are never deleted.

> **⚠️ Keep the app running**
>
> Schedules only work while the app is open. To keep it going without the window in the way, switch on **☰ → Run in Background (System Tray)**. See [Keeping the app running in the background](Running-Your-Server).

---

⬅️ Previous: [Letting friends join](Letting-Friends-Join) · Next: [Play time](Play-Time) ➡️
