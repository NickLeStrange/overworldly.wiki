Packs are add-ons that the normal (vanilla) game understands. No mods needed.

| Pack type | What it changes | Where it runs |
|---|---|---|
| 🟧 **Java:** **Data pack** | How the game **works**: recipes, mob drops, new commands, gameplay tweaks, world generation. | Only on the server. Players don't need to download anything. |
| 🟦 **Bedrock:** **Behavior pack** | Bedrock's version of a data pack: how mobs, items and blocks **behave**. | On the server; players receive what they need when they join. |
| **Resource pack** | How the game **looks and sounds**: textures, models, sounds, fonts. | On each player's game. The server sends it to players when they join. |
| 🟦 **Bedrock:** **Add-on** (`.mcaddon`) | A bundle with a behavior pack and a resource pack together. | The app unpacks both parts. |

## How each edition handles them

🟧 **Java**

- You can use **many data packs** at once.
- Data packs are stored inside the world, in `world/datapacks`. Packs you switch off are moved to `datapacks-disabled`.
- While the server runs, switching a data pack on or off works **straight away** (the app tells the server to reload).
- A Java server can send only **one resource pack**. It can't hold the pack itself, so it gives players a **download link**. The app can share the file from your computer for you.
- Resource pack changes apply the next time the server **starts**.

🟦 **Bedrock**

- You can use **many behavior packs and resource packs** at once.
- They're stored in the server's `behavior_packs` and `resource_packs` folders, and the app adds them to the world's pack list.
- The server sends resource packs to players itself. No link needed.
- Every change needs a server **restart**.

## 🔎 What kind of file do I have?

| File | What it is and what to do |
|---|---|
| **.zip** | **A .zip file** can be several things, and the app works it out for you:<br>• 🟧 **Java:** a **data pack** (has a `data` folder inside), a **resource pack** (has an `assets` folder), or a bundle of several packs, like the Vanilla Tweaks downloads.<br>• 🟦 **Bedrock:** sometimes a behavior or resource pack (has a `manifest.json` file).<br>Add it with **Add Files…** without unzipping it. |
| **.mcpack** | 🟦 **Bedrock:** **A .mcpack** is one Bedrock pack: a behavior pack or a resource pack. Add it with **Add Files…** on a Bedrock server. |
| **.mcaddon** | 🟦 **Bedrock:** **A .mcaddon** is a bundle, usually a behavior pack *and* a resource pack. The app unpacks both parts. Add it with **Add Files…** on a Bedrock server. |
| **A folder** | **An unzipped pack folder.** Use **Add Folders…**. A Java pack folder contains `pack.mcmeta`; a Bedrock pack folder contains `manifest.json`. A folder full of packs works too. |
| **.mcworld / .mctemplate** | That's a whole world, not a pack. Packs can't be made from it. Bedrock worlds can be copied into the server's `worlds` folder, then chosen with **World name** in Settings. |
| **.jar** | A .jar is usually a mod or a plugin. Those don't work on a vanilla server, and this app doesn't install them. Look for a data pack version instead. |

---

⬅️ Previous: [Every setting explained](Every-Setting-Explained) · Next: [Getting packs](Getting-Packs) ➡️
