The **Players** tab shows, under **How players connect**, the address to use on your network.

## Friends on the same Wi-Fi or network

🟧 **Java:** In the game: **Multiplayer → Add Server**. For the address, type the IP shown in the Players tab, like `192.168.1.20`. If you changed the port from 25565, add it after a colon: `192.168.1.20:25566`.

🟦 **Bedrock:** In the game: **Play → Servers → Add Server**. Type the IP shown in the Players tab, and port `19132` (or the one you set). The server may also appear on its own under **Friends → LAN Games**.

## Friends somewhere else (over the internet)

> **⚠️ Ask first**
>
> This means changing your home router's settings and giving friends your home's internet address. If you're not the person in charge of the internet at home, ask them before you do this. Only share the address with people you trust, and switch on the **whitelist** or **allowlist** (see [Settings](Settings)).

1. Open your router's settings page (often printed on a sticker on the router) and find **Port Forwarding**.
2. Forward the server's port to this computer's address (the IP shown in the Players tab): <br>🟧 **Java:** port **25565**, type **TCP**. <br>🟦 **Bedrock:** port **19132**, type **UDP**.
3. Find your internet address: search the web for *“what is my IP”*. Give that address to your friends.

## If the computer has a firewall

Ubuntu's firewall is usually off. If you have turned it on (it's called **ufw**), let the game through by running one of these in a Terminal:

🟧 **Java**

```bash
sudo ufw allow 25565/tcp
```

🟦 **Bedrock**

```bash
sudo ufw allow 19132/udp
```

---

⬅️ Previous: [Running your server](Running-Your-Server) · Next: [Messages, restarts & backups](Messages-Restarts-and-Backups) ➡️
