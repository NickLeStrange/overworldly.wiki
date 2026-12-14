The **Players** tab shows, under **How players connect**, the server's addresses and port. Each has a **copy button**, so you can paste it into a message to your friends. In the web portal, they're on the **Status** page.

| Address | Who uses it |
|---|---|
| **On this network** | Players on the same Wi-Fi or network, like `192.168.1.20`. |
| **Computer name** | The same players, by your computer's name, like `minecraft-pc.local`. It keeps working if the computer's address changes, but some devices (often consoles) don't understand these names: then use the address above. |
| **IPv6** | Shown if your internet has IPv6. Players whose internet has IPv6 too can use it from anywhere, if your router lets the port through. |
| **On the internet** | Players somewhere else (see below). Click **Look Up** to find it: the app asks the free service api.ipify.org, and only when you click. |

## Friends on the same Wi-Fi or network

🟧 **Java:** In the game: **Multiplayer → Add Server**. Paste the address from the Players tab, like `192.168.1.20:25565`. The number after the colon is the port.

🟦 **Bedrock:** In the game: **Play → Servers → Add Server**. Paste the address from the Players tab, like `192.168.1.20`, and the port, `19132` (or the one you set). The server may also appear on its own under **Friends → LAN Games**.

## Friends somewhere else (over the internet)

> **⚠️ Ask first**
>
> This means changing your home router's settings and giving friends your home's internet address. If you're not the person in charge of the internet at home, ask them before you do this. Only share the address with people you trust, and switch on the **whitelist** or **allowlist** (see [Settings](Settings)).

1. Open your router's settings page (often printed on a sticker on the router) and find **Port Forwarding**.
2. Forward the server's port to this computer's address (**On this network** in the Players tab): <br>🟧 **Java:** port **25565**, type **TCP**. <br>🟦 **Bedrock:** port **19132**, type **UDP**.
3. Find your internet address: click **Look Up** in the Players tab (or search the web for *“what is my IP”*). Give that address to your friends. Home internet addresses can change now and then, so check it again if friends can't connect any more.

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
