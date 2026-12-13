If a pack doesn't seem to do anything, go through its checklist.

## 🟧 Java: Data pack checklist

1. It was made for **your server's Minecraft version**. A pack for another version may show red errors in the Console, or simply do nothing.
2. It's a real data pack: a `.zip` or folder with a `pack.mcmeta` file and a `data` folder inside. (The app checks this for you.)
3. Its switch is **on** in the Packs tab.
4. The server was running when you switched it on (it reloads automatically), or it has been started since.
5. It shows up when you send `datapack list` on the Console tab.
6. **World generation packs** (new biomes, structures, terrain) only change **new worlds** and land nobody has explored yet. Add them **before the first start**, or start a new world by changing **World name** in Settings.

## 🟧 Java: Resource pack checklist

1. It's chosen in the **Resource pack** list, and the server has been **restarted** since.
2. The Console shows *“Players will be offered resource pack …”* when the server starts.
3. Players can reach the download: same network, or port **25580** forwarded and **Address players use** set to your internet address.
4. It's smaller than **250 MB** (the game won't download anything bigger).
5. Players clicked **Yes** when asked to download it. (If they said no, they can change it for this server in their game's server list: **Edit → Server Resource Packs**.)
6. It was made for the players' game version. If not, players see a warning that it's for an older or newer version, and some parts may look wrong.

## 🟦 Bedrock: Pack checklist

1. It's for the same (or an older) Bedrock version than the server. Packs made for a **newer** game version are ignored.
2. Its switch is **on** in the Packs tab, and the server has been **restarted** since.
3. Players accepted the download when they joined.
4. **Experimental packs:** some add-ons need a game setting called an **experiment** (for example “Beta APIs”). Those can only be switched on when a world is **created in the game**, not on the server. To use such a pack: create a world in the game with the experiment on, then copy that world's folder into the server's `worlds` folder and set **World name** in Settings to the folder's name.

---

⬅️ Previous: [Adding packs](Adding-Packs) · Next: [Older versions](Older-Versions) ➡️
