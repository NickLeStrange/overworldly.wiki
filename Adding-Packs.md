Select your server in the top-left list, then open the **Packs** tab.

1. Click **Add Files…** and choose one or more pack files (`.zip`, `.mcpack`, `.mcaddon`). Or click **Add Folders…** for unzipped pack folders. You can also simply **drag files onto the Packs tab**.
2. The app figures out what each pack is and puts it in the right place. A message at the bottom tells you what was added. If something couldn't be added, the **Console** tab explains why.
3. Use the **switch** next to a pack to turn it on or off. The **bin** button removes it (it goes to your computer's **Trash**, so you can get it back).
4. Restart the server if needed. The app tells you when.

To update a pack, just add the newer file. It replaces the old one and stays switched on or off as before.

> **💡 Removing several packs at once**
>
> Click **Remove Several…** above a list of packs. Tick the packs to remove (packs made for another Minecraft version are already ticked), then click **Remove**. The buttons **Made for Another Version**, **All** and **None** change the ticks quickly. In the web portal, tick the boxes in front of the packs and click **Remove Selected**. Removed packs go to the **Trash**, like a single pack.

> **⚠️ Packs made for another Minecraft version**
>
> The app checks every pack against your server's version. A pack made for another version can stop the server from starting at all, so the app **adds it switched off** and shows a **⚠ warning under it** saying which version it was made for. A pack that was already on is switched off the next time the server starts. Get the pack again for your server's version (pack sites let you choose the version before downloading). If you're sure it works, **switch it on anyway**: the app then leaves it on. If the server won't start afterwards, switch it off again.
>
> - 🟧 **Java:** Data packs and resource packs say which versions they're made for. A resource pack is never sent by itself, so it only gets the warning: players are told it may not work.
> - 🟦 **Bedrock:** Packs that need a **newer** game version than the server are switched off. Older packs usually still work, so they're left alone.

## 🟧 Java: Data packs

![Packs tab for a Java server](images/packs-java.png)
*Java data packs with on/off switches, and the resource pack list below.*

Switch packs on and off whenever you like. While the server is running, the app reloads the data packs for you, so changes work straight away.

To check what's loaded, type `datapack list` in the command box on the Console tab and press **Send**.

## 🟧 Java: The resource pack

Pick **one** pack in the **Resource pack** list (or **No resource pack**). Then **restart** the server. When players join, the game asks them whether to download it.

![Resource pack sharing settings](images/packs-java-sharing.png)
*Choose the pack to send, and how players download it.*

**How players download it** has two choices:

- **This computer** (easiest): the app shares the pack file itself while the server runs, on port **25580**.

  - Friends on your network: nothing else to do.
  - Friends over the internet: also forward port **25580 TCP** on your router (just like the game port), and type your internet address (search “what is my IP”) into **Address players use**.
- **My own download link**: upload the same `.zip` to a site that gives a *direct* download link (a link that downloads the file straight away, not a web page), and paste it in.

Switch on **Players must accept the pack** if everyone must use it. Players who say no are then disconnected.

```bash
sudo ufw allow 25580/tcp
```

*(Only needed if the ufw firewall is switched on.)*

## 🟦 Bedrock: Behavior packs and resource packs

![Packs tab for a Bedrock server](images/packs-bedrock.png)
*Bedrock packs: behavior packs and resource packs, each with an on/off switch.*

Add-ons (`.mcaddon`) are split into their parts automatically. After any change, **restart** the server. Players are asked to download resource packs when they join. Switch on **Players must accept resource packs** to make them required.

---

⬅️ Previous: [Getting packs](Getting-Packs) · Next: [Making packs work](Making-Packs-Work) ➡️
