A **kit** is a set of items that players can ask for: a starter set of tools and food for new players, a daily reward, or gear for the friends who help you build. Players type the kit's name, and the items appear in their inventory.

- 🟧 **Java:** Players type `!kit` and the kit's name in the chat, like `!kit starter`. Kits work on Minecraft **1.13 or newer**.
- 🟦 **Bedrock:** Players type the command `/kit` and the kit's name, like `/kit starter`. Cheats don't need to be on. Kits work on Bedrock server **1.21.90 or newer**.

## Making a kit

1. Open the **Kits** tab and click **Add**.
2. Type a **Name**: this is what players type after `!kit` or `/kit`, so keep it short and without spaces, like `starter` or `daily`. The **Description** is just a note for you.
3. Under **Items**, click **Add**, choose an item and **How many**: more than a stack (usually 64) is handed out as several stacks. <br>🟧 **Java:** The item list has every block, tool, food, crop and other item your server's Minecraft version has: type part of a name, like “sword” or “carrot”, to find it.<br>🟦 **Bedrock:** Type the item's id, like `diamond_sword`, `cooked_beef` or `oak_log`. If the server doesn't know an id, the Console says so when the kit is given.
4. Click **Save**. <br>🟧 **Java:** If the server is running, it loads the kit straight away.<br>🟦 **Bedrock:** The first time, the app asks to turn on a server setting (see below), and the server needs a restart before players can use `/kit`. After that, changes to kits work straight away.

Each item can also have:

- **A name** shown on the item, like “Builder's Pick”.
- **Enchantments**: choose one under **Add an enchantment**, pick its level and click **Add Enchantment**. The usual highest level is filled in for you (Sharpness V, Unbreaking III…). <br>🟧 **Java:** You can give any level up to 255.<br>🟦 **Bedrock:** That's also the highest level, and only enchantments that fit the item can go on it (no Efficiency on a sword): any that don't fit are left out, and the Console says so. On an **enchanted book**, the enchantments are stored in the book, for players to put on an item with an anvil.
- **A potion type**, for potions, splash potions, lingering potions and tipped arrows: Healing, Swiftness, Night Vision and so on. <br>🟦 **Bedrock:** A tipped arrow is an **Arrow** with a potion type, and potions and tipped arrows can't have a name or enchantments.
- 🟧 **Java:** **Unbreakable**: tools and armour that never wear out. (Bedrock has no unbreakable items.)

## Who can have it, and how often

- **Who may claim it**: **Everyone**, or **Only the players listed**. Type each player's name and press <kbd>Enter</kbd>; the names of players who have joined before are shown to help you.
- **How often**: **No limit**, **Once per player**, or **Once every…** so many minutes, hours or days (like once a day for a daily reward).

The switch next to a kit turns it off for a while, without deleting it. In a kit's window, **Let Everyone Claim It Again** forgets who has had it.

## What players see

- `!kit` (`/kit` on Bedrock) on its own lists the kits that player may have, and when they can have each one again.
- `!kit starter` (`/kit starter`) gives them the starter kit, if they're allowed and it isn't too soon.

The answer (“You got the starter kit.”, or why not) is sent **only to the player who asked**, so the chat doesn't fill up. Everything that happens is written in the **Console**, like which items were given to whom. If their inventory is full, the rest of the items drop at their feet.

To give a kit to someone right now, click the paper plane next to it and choose a player. That works whoever the kit is for and however often, and doesn't count as their claim: handy for trying a kit out.

> **ℹ️ 🟧 Java: How it works**
>
> The app writes the kits into a small data pack called `mcsm-kits` in your world, so a whole kit is given with one command. You don't need to do anything with it, and it isn't listed in the Packs tab. If you change the server to a Minecraft version that doesn't have an item in a kit, the Console tells you which kit to fix, and players asking for it are told it can't be given for now.

## 🟦 Bedrock: The kit add-on and the console

The Bedrock server doesn't show the chat to the app, so on Bedrock the app puts a small add-on (a behavior pack called `mcsm-kits`) on the server. It adds the `/kit` command, and tells the app through the server's console when a player uses it. You don't need to do anything with it, and it isn't listed in the Packs tab. It's only there while you have kits that can be claimed.

For the add-on to talk to the app, the server setting `content-log-console-output-enabled` must be on. When you save your first kit, the app explains this and asks before turning it on.

> **⚠️ Don't be alarmed by new messages**
>
> With that setting on, **warnings and errors from add-ons** also show in the **Console** tab, sometimes in yellow or red. That's normal and doesn't mean anything is broken: the server used to keep these to itself. If you remove all your kits, the app turns the setting off again (unless you had turned it on yourself). If you turn it off in the Settings tab, players can still type `/kit`, but the app can't see them, and the Console says so when the server starts.

> **⚠️ Online mode off?**
>
> If **online-mode** is off in the Settings tab, players aren't checked with their Minecraft accounts, so anyone can join with any name and claim kits meant for someone else. The Kits tab warns you about this.

> **💡 Keep the app running**
>
> Like schedules, kits are handed out while the app is running. Switch on **☰ → Run in Background (System Tray)** to keep them working without the window open.

---

⬅️ Previous: [Messages, restarts & backups](Messages-Restarts-and-Backups) · Next: [Settings](Settings) ➡️
