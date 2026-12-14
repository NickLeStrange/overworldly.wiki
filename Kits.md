🟦 **Bedrock:** Kits are for Java Edition only: the Bedrock server doesn't show the chat to the app, so it can't see players asking for one.

🟧 **Java:** A **kit** is a set of items that players can get by typing in the chat: a starter set of tools and food for new players, a daily reward, or gear for the friends who help you build. Players type `!kit` and the kit's name, like `!kit starter`, and the items appear in their inventory. Kits work on Minecraft **1.13 or newer**.

## Making a kit

1. Open the **Kits** tab and click **Add**.
2. Type a **Name**: this is what players type after `!kit`, so keep it short and without spaces, like `starter` or `daily`. The **Description** is just a note for you.
3. Under **Items**, click **Add** and choose an item. The list has every block, tool, food, crop and other item your server's Minecraft version has: type part of a name, like “sword” or “carrot”, to find it. Choose **How many**: more than a stack (usually 64) is handed out as several stacks.
4. Click **Save**. If the server is running, it loads the kit straight away.

Each item can also have:

- **A name** shown on the item, like “Builder's Pick”.
- **Enchantments**: choose one under **Add an enchantment**, pick its level and click **Add Enchantment**. The usual highest level is filled in for you (Sharpness V, Unbreaking III…), but you can give any level up to 255. On an **enchanted book**, the enchantments are stored in the book, for players to put on an item with an anvil.
- **A potion type**, for potions, splash potions, lingering potions and tipped arrows: Healing, Swiftness, Night Vision and so on.
- **Unbreakable**: tools and armour that never wear out.

## Who can have it, and how often

- **Who may claim it**: **Everyone**, or **Only the players listed**. Type each player's name and press <kbd>Enter</kbd>; the names of players who have joined before are shown to help you.
- **How often**: **No limit**, **Once per player**, or **Once every…** so many minutes, hours or days (like once a day for a daily reward).

The switch next to a kit turns it off for a while, without deleting it. In a kit's window, **Let Everyone Claim It Again** forgets who has had it.

## What players see

- `!kit` on its own lists the kits that player may have, and when they can have each one again.
- `!kit starter` gives them the starter kit, if they're allowed and it isn't too soon.

The answer (“You got the starter kit.”, or why not) is sent **only to the player who asked**, so the chat doesn't fill up. Everything that happens is written in the **Console**, like which items were given to whom. If their inventory is full, the rest of the items drop at their feet.

To give a kit to someone right now, click the paper plane next to it and choose a player. That works whoever the kit is for and however often, and doesn't count as their claim: handy for trying a kit out.

> **ℹ️ How it works**
>
> The app writes the kits into a small data pack called `mcsm-kits` in your world, so a whole kit is given with one command. You don't need to do anything with it, and it isn't listed in the Packs tab. If you change the server to a Minecraft version that doesn't have an item in a kit, the Console tells you which kit to fix, and players asking for it are told it can't be given for now.

> **⚠️ Online mode off?**
>
> If **online-mode** is off in the Settings tab, players aren't checked with their Minecraft accounts, so anyone can join with any name and claim kits meant for someone else. The Kits tab warns you about this.

> **💡 Keep the app running**
>
> Like schedules, kits are handed out while the app is running. Switch on **☰ → Run in Background (System Tray)** to keep them working without the window open.

---

⬅️ Previous: [Messages, restarts & backups](Messages-Restarts-and-Backups) · Next: [Settings](Settings) ➡️
