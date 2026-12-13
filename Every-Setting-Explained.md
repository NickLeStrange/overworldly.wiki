Your server has a lot of settings, but **you only need a few of them**. The rest are for special situations, and their normal values are already the best choice. Each setting has a label to help:

- **⭐ Popular**: worth a look
- **Sometimes**: useful in some cases
- **🔒 Leave as is**: technical, the normal value is best
- **🤖 The app sets this**: use the Packs tab instead

> **💡 Matching the app**
>
> In the app's Settings tab, each setting shows a friendly name and, in small letters, its **code name** (like `max-players`). This list shows both, so you can find it either way. A setting isn't in your app? Your server version doesn't have it, which is fine.

## 🟧 Java Edition settings

### 👥 Players & game (Java)

| Setting | What it does | Values |
|---|---|---|
| **Message of the day**<br>`motd`<br>⭐ Popular | The line of text shown under your server's name in everyone's server list. A fun place for a welcome message. | Any text. Normally: A Minecraft Server |
| **Game mode**<br>`gamemode`<br>⭐ Popular | The game mode new players start in. Players who have joined before keep theirs (see Force game mode). | survival, creative, adventure or spectator. Normally: survival |
| **Difficulty**<br>`difficulty`<br>⭐ Popular | How tough the world is. Peaceful has no monsters; hard has the toughest ones and you can starve. | peaceful, easy, normal or hard. Normally: easy |
| **Max players**<br>`max-players`<br>⭐ Popular | How many people can be online at the same time. | A number. Normally: 20 |
| **Hardcore**<br>`hardcore`<br>⭐ Popular | One life only: players who die become spectators and can only watch. Best decided before the world is created. | On or off. Normally: off |
| **Force game mode**<br>`force-gamemode`<br>Sometimes | Puts every player back into the game mode above each time they join. Handy for a creative-only server. | On or off. Normally: off |
| **Idle kick timeout**<br>`player-idle-timeout`<br>Sometimes | Kicks players who haven't moved for this many minutes, to free up space. 0 means never. | Minutes. Normally: 0 |
| **Spawn protection radius**<br>`spawn-protection`<br>Sometimes | A safe zone around the world's spawn point where only operators can build or break blocks. Only works once someone is an operator. 0 turns it off. | Blocks from spawn. Normally: 16 |
| **Allow flight**<br>`allow-flight`<br>Sometimes | The server kicks players it thinks are flying, because that's usually cheating. Turn this on if a data pack lets players fly, so they aren't kicked by mistake. | On or off. Normally: off |
| **Hide online players**<br>`hide-online-players`<br>Sometimes | Hides the names of who's online from the server list (the number still shows). | On or off. Normally: off |
| **Operator permission level**<br>`op-permission-level`<br>🔒 Leave as is | How powerful operators are. 4 lets them do everything, including stopping the server; 2 lets them use most game commands. | 1 to 4. Normally: 4 |
| **Function permission level**<br>`function-permission-level`<br>🔒 Leave as is | How powerful data pack functions are allowed to be. | 1 to 4. Normally: 2 |

### 🌍 The world (Java)

| Setting | What it does | Values |
|---|---|---|
| **World name**<br>`level-name`<br>⭐ Popular | The name of the world's folder. Type a new name to start a brand-new world; type the old name to go back to it. Just a name: no `/` or `\`. | A folder name. Normally: world |
| **World seed**<br>`level-seed`<br>⭐ Popular | The “recipe” for a new world. The same seed always makes the same landscape. Only used when a new world is created. | Any text or number. Empty = random |
| **World type**<br>`level-type`<br>Sometimes | The kind of landscape for a new world: normal, flat (great for building), large biomes, amplified (huge mountains) or a single biome. | Only used when a new world is created. Normally: minecraft:normal |
| **Generate structures**<br>`generate-structures`<br>Sometimes | Whether villages, temples and other buildings appear in newly explored land. | On or off. Normally: on |
| **Max world size**<br>`max-world-size`<br>Sometimes | How far the world can stretch from the middle, in blocks. Smaller worlds use less disk space. | Blocks. Normally: 29999984 (the full size) |
| **Generator settings**<br>`generator-settings`<br>🔒 Leave as is | Extra instructions for flat or single-biome worlds, written in a special code format. | Normally: {} (nothing) |
| **Initial enabled packs**<br>`initial-enabled-packs`<br>🔒 Leave as is | Built-in packs to switch on when a world is first created. For your own data packs, use the Packs tab instead. | Normally: vanilla |
| **Initial disabled packs**<br>`initial-disabled-packs`<br>🔒 Leave as is | Built-in packs to keep off when a world is first created. | Normally: empty |
| **Region file compression**<br>`region-file-compression`<br>🔒 Leave as is | How the world files are packed on disk. | deflate, lz4 or none. Normally: deflate |
| **Sync chunk writes**<br>`sync-chunk-writes`<br>🔒 Leave as is | Makes the server wait until world changes are safely on disk. Safer, slightly slower. | On or off. Normally: on |

### 🛡️ Joining & safety (Java)

| Setting | What it does | Values |
|---|---|---|
| **Online mode**<br>`online-mode`<br>⭐ Popular | Checks with Microsoft that every player owns the game and is who they say they are. **Keep it on**: with it off, anyone could join using anyone's name. | On or off. Normally: on |
| **Whitelist**<br>`white-list`<br>⭐ Popular | When on, only players on your list can join. Add friends with the *whitelist add* command on the Console tab. The best way to keep strangers out. | On or off. Normally: off |
| **Enforce whitelist**<br>`enforce-whitelist`<br>Sometimes | When the whitelist is switched on or reloaded, kicks anyone online who isn't on it. | On or off. Normally: off |
| **Enable code of conduct**<br>`enable-code-of-conduct`<br>Sometimes | Shows joining players your server's rules, which they must accept to play. You write the rules in text files in the server's `codeofconduct` folder. | On or off. Normally: off |
| **Enforce secure profile**<br>`enforce-secure-profile`<br>Sometimes | Requires players' chat messages to be signed, so they can be reported to Mojang. Leave on; only turn off if a player can't join because of an error about a profile key. | On or off. Normally: on |
| **Log IPs**<br>`log-ips`<br>🔒 Leave as is | Whether players' internet addresses are written in the server's log. | On or off. Normally: on |
| **Prevent proxy connections**<br>`prevent-proxy-connections`<br>🔒 Leave as is | Blocks players whose connection comes from a different place than the one they signed in from (for example some VPNs). | On or off. Normally: off |
| **Accepts transfers**<br>`accepts-transfers`<br>🔒 Leave as is | Lets other servers send players here with the transfer command. Only for groups of linked servers. | On or off. Normally: off |
| **Rate limit**<br>`rate-limit`<br>🔒 Leave as is | Kicks players whose game sends too many messages per second. 0 turns it off. | Normally: 0 |
| **Bug report link**<br>`bug-report-link`<br>🔒 Leave as is | A web link shown in players' pause menu for reporting problems with your server. | A web address, or empty |

### ⚡ Speed & performance (Java)

| Setting | What it does | Values |
|---|---|---|
| **View distance**<br>`view-distance`<br>⭐ Popular | How far players can see, in chunks (blocks of 16×16). Lower it if the server is slow (laggy); raise it for nicer views if your computer is fast. | 3 to 32. Normally: 10 |
| **Simulation distance**<br>`simulation-distance`<br>Sometimes | How far from players the world is “alive”: crops grow, mobs move and machines run. Lower it to reduce lag. | Chunks. Normally: 10 |
| **Pause when empty**<br>`pause-when-empty-seconds`<br>Sometimes | Pauses the world when nobody has been online for this many seconds, so the server rests when it isn't being used. | Seconds. Normally: 60. 0 = never pause |
| **Entity broadcast range**<br>`entity-broadcast-range-percentage`<br>Sometimes | How far away players can see mobs and items, as a percentage. Lower it to reduce lag. | 10 to 1000. Normally: 100 |
| **Max tick time**<br>`max-tick-time`<br>🔒 Leave as is | If the server freezes for longer than this, it stops itself so it can be restarted. -1 turns this off. | Milliseconds. Normally: 60000 (one minute) |
| **Max chained neighbor updates**<br>`max-chained-neighbor-updates`<br>🔒 Leave as is | A safety limit for huge chain reactions of blocks, like giant redstone machines. | Normally: 1000000 |
| **Network compression threshold**<br>`network-compression-threshold`<br>🔒 Leave as is | How big a network message must be before it gets squeezed smaller. | Bytes. Normally: 256 |
| **Use native transport**<br>`use-native-transport`<br>🔒 Leave as is | Uses a faster networking method on Linux. | On or off. Normally: on |

### 🔌 Network & ports (Java)

| Setting | What it does | Values |
|---|---|---|
| **Server port**<br>`server-port`<br>⭐ Popular | The “door number” players connect to. Only change it if you run two Java servers at once: each needs its own port. | 1 to 65535. Normally: 25565 |
| **Server IP (bind address)**<br>`server-ip`<br>🔒 Leave as is | Which of the computer's network addresses the server uses. **Leave it empty**; filling it in wrongly stops anyone from joining. | Normally: empty |
| **Enable status**<br>`enable-status`<br>🔒 Leave as is | Whether the server shows as online in the server list. When off, it looks offline, but people can still join. | On or off. Normally: on |
| **Enable query**<br>`enable-query`<br>🔒 Leave as is | Lets server-list websites ask your server for its player count. | On or off. Normally: off |
| **Query port**<br>`query.port`<br>🔒 Leave as is | The port used by Enable query. | Normally: 25565 |
| **Enable RCON**<br>`enable-rcon`<br>🔒 Leave as is | Remote control: lets other programs send commands to the server over the network. This app doesn't need it. If you turn it on, use a strong password and never forward its port. Only the app on the server's computer can change RCON settings: the web portal can't. | On or off. Normally: off |
| **RCON port**<br>`rcon.port`<br>🔒 Leave as is | The port used by RCON. | Normally: 25575 |
| **RCON password**<br>`rcon.password`<br>🔒 Leave as is | The password for RCON. | Normally: empty |
| **Broadcast RCON to ops**<br>`broadcast-rcon-to-ops`<br>🔒 Leave as is | Shows operators the commands sent through RCON. | On or off. Normally: on |
| **Broadcast console to ops**<br>`broadcast-console-to-ops`<br>Sometimes | Shows operators in the game the commands you send from the Console tab. | On or off. Normally: on |
| **Management server (and the other management-server settings)**<br>`management-server-enabled`<br>🔒 Leave as is | A way for other programs to manage the server over the network. This app doesn't use it. The related settings (host, port, secret, allowed origins and the TLS ones) only matter when it's on. | On or off. Normally: off |
| **Status heartbeat interval**<br>`status-heartbeat-interval`<br>🔒 Leave as is | How often the server sends status updates to programs connected through the management server. 0 turns it off. | Seconds. Normally: 0 |
| **Enable JMX monitoring**<br>`enable-jmx-monitoring`<br>🔒 Leave as is | Lets Java performance tools read the server's statistics. | On or off. Normally: off |

### 🎨 Resource packs (Java)

| Setting | What it does | Values |
|---|---|---|
| **Resource pack**<br>`resource-pack`<br>🤖 The app sets this | The download link for the resource pack players get. The app fills this in when you choose a pack on the Packs tab. | Set on the Packs tab |
| **Resource pack SHA-1**<br>`resource-pack-sha1`<br>🤖 The app sets this | A fingerprint of the resource pack, so players' games can check the download. The app fills it in. | Set on the Packs tab |
| **Require resource pack**<br>`require-resource-pack`<br>Sometimes | Disconnects players who refuse the server's resource pack. Also on the Packs tab as “Players must accept the pack”. | On or off. Normally: off |
| **Resource pack prompt**<br>`resource-pack-prompt`<br>Sometimes | An optional message shown when players are asked to download the pack, like a reason to say yes. | Text. Normally: empty |
| **Resource pack ID**<br>`resource-pack-id`<br>🔒 Leave as is | A unique ID for the pack. Leave it empty and the game works one out. | Normally: empty |

### 💬 Chat (Java)

| Setting | What it does | Values |
|---|---|---|
| **Chat spam threshold**<br>`chat-spam-threshold-seconds`<br>🔒 Leave as is | Spam protection: how quickly players may send chat messages before they're kicked for spamming. | Seconds |
| **Command spam threshold**<br>`command-spam-threshold-seconds`<br>🔒 Leave as is | The same spam protection, for commands. | Seconds |
| **Text filtering config**<br>`text-filtering-config`<br>🔒 Leave as is | Settings for a chat filter service. Not used on normal servers. | Normally: empty |
| **Text filtering version**<br>`text-filtering-version`<br>🔒 Leave as is | Which version of that chat filter service to use. Not used on normal servers. | Normally: 0 |

### 🕰️ Older versions only (Java)

| Setting | What it does | Values |
|---|---|---|
| **PvP**<br>`pvp`<br>Sometimes | Whether players can hurt each other. In newer versions this is a game rule instead: send `gamerule pvp false` on the Console tab to turn it off. | On or off. Normally: on |
| **Allow Nether**<br>`allow-nether`<br>Sometimes | Whether players can travel to the Nether. In newer versions this is a game rule instead. | On or off. Normally: on |
| **Spawn monsters**<br>`spawn-monsters`<br>Sometimes | Whether hostile mobs appear. In newer versions this is a game rule instead. | On or off. Normally: on |
| **Spawn animals / villagers**<br>`spawn-animals / spawn-npcs`<br>Sometimes | Whether animals and villagers appear. Removed in newer versions. | On or off. Normally: on |
| **Enable command blocks**<br>`enable-command-block`<br>Sometimes | Whether command blocks work. In newer versions this is a game rule instead. | On or off. Normally: off |

## 🟦 Bedrock Edition settings

### 👥 Players & game (Bedrock)

| Setting | What it does | Values |
|---|---|---|
| **Server name**<br>`server-name`<br>⭐ Popular | Your server's name, shown in the server list and on the LAN games list. | Any text without a semicolon. Normally: Dedicated Server |
| **Game mode**<br>`gamemode`<br>⭐ Popular | The game mode new players start in. | survival, creative or adventure. Normally: survival |
| **Difficulty**<br>`difficulty`<br>⭐ Popular | How tough the world is. Peaceful has no monsters. | peaceful, easy, normal or hard. Normally: easy |
| **Max players**<br>`max-players`<br>⭐ Popular | How many people can be online at the same time. | A number. Normally: 10 |
| **Allow cheats**<br>`allow-cheats`<br>⭐ Popular | Lets operators use commands in the game, like changing the time or giving items. | On or off. Normally: off |
| **Default player permission level**<br>`default-player-permission-level`<br>⭐ Popular | What new players are allowed to do. **Visitor**: look around only. **Member**: play normally. **Operator**: admin powers (only for a server just for people you trust). | visitor, member or operator. Normally: member |
| **Force game mode**<br>`force-gamemode`<br>Sometimes | Makes the game mode setting above win, even if it was changed after the world was created. Turn on if changing the game mode doesn't seem to work. | On or off. Normally: off |
| **Idle kick timeout**<br>`player-idle-timeout`<br>Sometimes | Kicks players who haven't done anything for this many minutes. 0 means never. | Minutes. Normally: 30 |

### 🌍 The world (Bedrock)

| Setting | What it does | Values |
|---|---|---|
| **World name**<br>`level-name`<br>⭐ Popular | The name of the world's folder (inside the `worlds` folder). Type a new name to start a brand-new world; type the old name to go back to it. Just a name: no `/` or `\`. | A folder name. Normally: Bedrock level |
| **World seed**<br>`level-seed`<br>⭐ Popular | The “recipe” for a new world. The same seed always makes the same landscape. Only used when a new world is created. | Any text or number. Empty = random |

### 🛡️ Joining & safety (Bedrock)

| Setting | What it does | Values |
|---|---|---|
| **Online mode**<br>`online-mode`<br>⭐ Popular | Checks that every player is signed in with a Microsoft (Xbox) account. **Keep it on.** Players joining over the internet always need to be signed in anyway. | On or off. Normally: on |
| **Allowlist**<br>`allow-list`<br>⭐ Popular | When on, only players on your list can join. Add friends with the *allowlist add* command on the Console tab. The best way to keep strangers out. | On or off. Normally: off |
| **Chat restriction**<br>`chat-restriction`<br>Sometimes | Limits chat. **None**: normal chat. **Dropped**: messages aren't delivered, and players are told chat is off. **Disabled**: the chat box is hidden for everyone except operators. | None, Dropped or Disabled. Normally: None |
| **Disable custom skins**<br>`disable-custom-skins`<br>Sometimes | Blocks player skins that weren't made in the game or bought in the Marketplace. Useful for a family-friendly server. | On or off. Normally: off |
| **Disable player interaction**<br>`disable-player-interaction`<br>🔒 Leave as is | Tells players' games to ignore other players when interacting with the world. | On or off. Normally: off |
| **Disable persona**<br>`disable-persona`<br>🔒 Leave as is | For Mojang's own use only. | Normally: off |

### ⚡ Speed & performance (Bedrock)

| Setting | What it does | Values |
|---|---|---|
| **View distance**<br>`view-distance`<br>⭐ Popular | How far players can see, in chunks (blocks of 16×16). Lower it if the server is slow (laggy). | 5 or more. Normally: 32 |
| **Tick distance**<br>`tick-distance`<br>Sometimes | How far from players the world is “alive”: crops grow, mobs move and farms run. Higher values make farms work further away but use more power. | 4 to 12. Normally: 4 |
| **Max threads**<br>`max-threads`<br>🔒 Leave as is | How many processor cores the server may use. 0 means as many as possible. | Normally: 8 |
| **Client-side chunk generation**<br>`client-side-chunk-generation-enabled`<br>🔒 Leave as is | Lets players' devices draw faraway land themselves, which takes work off the server. | On or off. Normally: on |
| **Server build radius ratio**<br>`server-build-radius-ratio`<br>🔒 Leave as is | How much of the faraway land the server prepares versus the players' devices. Disabled lets the server decide. | Disabled, or 0.0 to 1.0. Normally: Disabled |
| **Compression threshold**<br>`compression-threshold`<br>🔒 Leave as is | How big a network message must be before it gets squeezed smaller. | 0 to 65535. Normally: 1 |
| **Compression algorithm**<br>`compression-algorithm`<br>🔒 Leave as is | How network messages are squeezed. | zlib or snappy. Normally: zlib |
| **Persistent ticking area max count**<br>`persistent-ticking-area-max-count`<br>🔒 Leave as is | The most always-loaded areas (made with the tickingarea command) the world may have. | Normally: 10 |
| **Persistent ticking area max chunks**<br>`persistent-ticking-area-max-chunks`<br>🔒 Leave as is | The biggest size of one always-loaded area, in chunks. | Normally: 100 |
| **Transient ticking area max chunks**<br>`transient-ticking-area-max-chunks`<br>🔒 Leave as is | A size limit for the temporary loaded areas that add-ons can make. | Normally: 300 |

### 🔌 Network & ports (Bedrock)

| Setting | What it does | Values |
|---|---|---|
| **Server port**<br>`server-port`<br>⭐ Popular | The “door number” players connect to (IPv4). Only change it if you run two Bedrock servers at once: each needs its own port. | 1 to 65535. Normally: 19132 |
| **Server port (IPv6)**<br>`server-portv6`<br>Sometimes | The same, for newer IPv6 internet connections. Also needs to be different for a second Bedrock server. | 1 to 65535. Normally: 19133 |
| **Enable LAN visibility**<br>`enable-lan-visibility`<br>Sometimes | Shows the server under **Friends → LAN Games** for players on your network. If you run two Bedrock servers on one computer, turning this off can avoid port clashes. | On or off. Normally: on |
| **Transport**<br>`transport`<br>🔒 Leave as is | Which networking method the server uses: the newer nethernet or the older raknet. | Normally: nethernet |
| **Server UDP ports**<br>`server-udp-ports`<br>🔒 Leave as is | Which network ports players' games use for the newer nethernet method. | Normally: 19132 |

### 🎨 Resource packs (Bedrock)

| Setting | What it does | Values |
|---|---|---|
| **Texture pack required**<br>`texturepack-required`<br>Sometimes | Players must accept the world's resource packs to join. Also on the Packs tab as “Players must accept resource packs”. | On or off. Normally: off |

### 🕹️ Anti-cheat checks (Bedrock)

| Setting | What it does | Values |
|---|---|---|
| **Strict movement checks**<br>`server-authoritative-movement-strict`<br>🔒 Leave as is | Checks players' movement more strictly to catch cheaters. Players with slow connections may get pulled back more often. | On or off. Normally: off |
| **Strict dismount checks**<br>`server-authoritative-dismount-strict`<br>🔒 Leave as is | Checks more strictly where players end up when getting off a horse, boat or minecart. | On or off. Normally: off |
| **Strict entity interaction checks**<br>`server-authoritative-entity-interactions-strict`<br>🔒 Leave as is | Checks more strictly when players use or hit mobs and other players. | On or off. Normally: off |
| **Attack request validation**<br>`server-authoritative-entity-attack-request-validation`<br>🔒 Leave as is | Checks that each attack matches the item the player is holding. Observe only watches; enforce blocks bad attacks. | disabled, observe or enforce. Normally: disabled |
| **Attack range validation**<br>`server-authoritative-entity-attack-range-validation`<br>🔒 Leave as is | Checks that players aren't hitting things from too far away. | disabled, observe or enforce. Normally: disabled |
| **Attack range tolerance**<br>`server-authoritative-entity-attack-range-tolerance`<br>🔒 Leave as is | How many extra blocks of reach the range check allows. | Normally: 0.5 |
| **Player position acceptance threshold**<br>`player-position-acceptance-threshold`<br>🔒 Leave as is | How much a player's position may differ between their game and the server before it's corrected. Higher values allow more cheating. | Normally: 0.5 |
| **Player movement action direction threshold**<br>`player-movement-action-direction-threshold`<br>🔒 Leave as is | How closely players' attacks must match where they're looking. 1 = exactly. | 0 to 1. Normally: 0.85 |
| **Block breaking pick range**<br>`server-authoritative-block-breaking-pick-range-scalar`<br>🔒 Leave as is | Checks that players aren't breaking blocks from too far away. | Normally: 1.5 |

### 🧪 Logs & add-on tools (Bedrock)

| Setting | What it does | Values |
|---|---|---|
| **Content log console output**<br>`content-log-console-output-enabled`<br>Sometimes | Shows errors from add-ons and packs on the Console tab. **Very handy when an add-on doesn't work.** Turn it off again afterwards. | On or off. Normally: off |
| **Content log file**<br>`content-log-file-enabled`<br>🔒 Leave as is | Writes those add-on errors to a file too. | On or off. Normally: off |
| **Content log level**<br>`content-log-level`<br>🔒 Leave as is | How much detail the add-on log includes. | error, warning, info or verbose. Normally: info |
| **Block network IDs are hashes**<br>`block-network-ids-are-hashes`<br>🔒 Leave as is | A technical way of naming blocks over the network. Needed for some add-ons with custom blocks. | On or off. Normally: on |
| **Allow outbound script debugging**<br>`allow-outbound-script-debugging`<br>🔒 Leave as is | For add-on makers testing their scripts. Not needed to play. | On or off. Normally: off |
| **Allow inbound script debugging**<br>`allow-inbound-script-debugging`<br>🔒 Leave as is | For add-on makers testing their scripts. Not needed to play. | On or off. Normally: off |
| **Script debugger auto attach**<br>`script-debugger-auto-attach`<br>🔒 Leave as is | For add-on makers testing their scripts. Not needed to play. | disabled, connect or listen. Normally: disabled |

> **ℹ️ Remember**
>
> Most changes only take effect after you **Save** and **restart** the server. If you change something and don't like it, the previous settings file is kept as `server.properties.bak` in the server folder.

---

⬅️ Previous: [Settings](Settings) · Next: [What packs are](What-Packs-Are) ➡️
