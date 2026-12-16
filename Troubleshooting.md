First, look at the **Console** tab: red lines usually explain the problem.

## The server won't start

- 🟧 **Java:** A yellow bar about Java? Click **Install Java…**.
- “Address already in use” or “port”: another server (or program) uses the same port. Stop the other server, or give this one a different **Server port** in Settings.
- The EULA isn't accepted: remove the server from the list and add it again with **Use existing server files**, switching on the EULA.

## My friends can't connect

- Is the server **Running** (green)?
- Same network: use the IP from the Players tab, not your internet address.
- Over the internet: check the port forwarding (right port, right **TCP/UDP** type, right computer address) and give them your internet address.
- Whitelist/allowlist on? Add them with the *whitelist add* / *allowlist add* command.
- Same game version as the server?
- 🟦 **Bedrock:** Friends on Xbox, PlayStation or Switch can usually only join featured servers (see [Welcome](Home)).

## 🟧 Java: “Failed to load datapacks” and the server won't start

A data pack was made for another Minecraft version. The app normally switches these off before starting (see [Packs made for another Minecraft version](Adding-Packs)), but a pack you switched on anyway stays on. Look for the ⚠ warning on the **Packs** tab, switch those packs off, and start the server again. Then download them for your server's version.

## 🟧 Java: A data pack does nothing

Go through the [data pack checklist](Making-Packs-Work). The most common cause is a pack made for a different Minecraft version: download it again for your server's version.

## 🟧 Java: Players don't get the resource pack

- Did you restart the server after choosing it?
- The Console says “Could not share the resource pack on port 25580”: another program uses that port. Pick another port in the Packs tab and restart.
- Friends over the internet: forward port 25580 (TCP) too, and set **Address players use** to your internet address.
- Using your own link? It must download the exact same file. If you change the pack, upload it again.

## 🟦 Bedrock: An add-on doesn't work

Restart the server after adding it. Check that it's made for your Bedrock version, and whether it needs an experiment (see the [pack checklist](Making-Packs-Work)).

## The Settings tab is nearly empty

Start the server once. It creates its settings file the first time it starts, and then the settings appear.

## I want a fresh new world

Change **World name** in Settings to something new, and restart. The old world is kept, so change the name back to return to it.

## I removed a pack by mistake

It's in your computer's **Trash**. Restore it from there, or simply add it again.

## The portal: the browser warns the connection isn't private

The device doesn't know the portal's certificate yet. Install it as described in [Trusting the portal on each device](The-Web-Portal), then close and open the browser again. If you turned the portal off and on, or chose another port, the certificate stays the same.

## The portal: another device can't open it

- Is the device on the **same network** as the server's computer? A phone using mobile data can't reach it.
- Try the address with numbers (like `https://192.168.1.20:8443`) instead of the name ending in `.local`. Some devices and some browsers, such as browsers installed as Flatpaks on Linux, can't look up `.local` names.
- Did the computer's address change? Click **Refresh…** next to **Addresses changed?** in **☰ → Remote Access…**.
- The app opens the port in Ubuntu's firewall (ufw) and in the one Fedora, RHEL and openSUSE use (firewalld), when they're on. Another firewall program may still block it: allow port **8443** (TCP) from your home network.

## The portal: “Bad Gateway” (error 502)

Caddy is running, but can't reach the background service. Check that the service is running (**☰ → About → Troubleshooting → Debugging Information**), then **Turn Off…** and **Turn On…** the portal in **☰ → Remote Access…**, which sets Caddy's access up again. `journalctl -u caddy -n 50` shows Caddy's own messages; see [Caddy, the portal's web server](Caddy-the-Portals-Web-Server).

## A new feature doesn't work, or shows nothing

If the window shows a bar saying your servers run on an older version, the background service hasn't been updated yet: click **Update…** in that bar. Until then, the servers keep the features of the older version. **☰ → About → Troubleshooting → Debugging Information** shows the background service's version.

## The portal shows something old after an update

An open portal page refreshes itself once the service has been updated. If it still looks old, press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> to reload the page fully.

## The portal: “Too many tries” or “locked”

Wait a minute after “Too many tries”. A locked account opens again after 15 minutes, or straight away when you click **Unlock** on the user's page in **☰ → Remote Access…**.

## The portal: “Wait a moment” or “busy”

The portal limits how many requests it handles at once, so nobody can overload your computer. Wait a few seconds and try again. If it keeps happening, look in **Activity** for a device you don't know.

## “The world name (level-name) isn't a plain folder name”

The world name in Settings has a `/` or `\`, or is `.` or `..`, so the world could end up outside the server's folder. Give it a plain name such as `world`, and the server starts again.

## The server keeps crashing

After 3 crashes in 10 minutes the app stops restarting it. Scroll up in the Console to the first red lines. Recently added packs are a common cause: switch them off and try again.

---

⬅️ Previous: [Caddy, the portal's web server](Caddy-the-Portals-Web-Server) · Next: [Words explained](Words-Explained) ➡️
