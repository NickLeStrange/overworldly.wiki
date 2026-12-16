The web portal lets you, and the people you choose, look after the servers from a web browser on a phone, tablet or another computer **in your home**. It does what the app does: start and stop servers, watch the console and send commands, change settings, add packs, make and restore backups, set up messages and restarts, play times and kits. Each person only sees and does what you allow.

## Turning it on

1. Set up remote access first (see [Running your server](Running-Your-Server)), and add at least one **portal user**.
2. In **☰ → Remote Access…**, click **Turn On…** next to **Web portal**. The portal uses port **8443** unless you choose another. Your computer asks for your password.<br>On Fedora, RHEL and openSUSE, SELinux only lets web servers use certain ports. Port 8443 always works there; for another port, the app needs the `semanage` tool (the `policycoreutils-python-utils` package), and tells you if it's missing.
3. When it's done, the dialog shows the **addresses** to open, such as `https://mycomputer.local:8443`. The name ending in `.local` keeps working even if your computer's address on the network changes.

Only devices on your home network can open the portal: anything from outside is turned away. **Turn Off…** stops it again and signs everyone out.

## Trusting the portal on each device

The portal's connection is encrypted with a certificate your computer made for itself. Browsers don't know it yet, so they show a warning until you install the certificate **once on each device**. Do this rather than clicking past the warning: then your browser can tell the real portal from a fake one.

In **☰ → Remote Access…**, click **Save…** next to **The portal's certificate**, then copy the file to the device (by email to yourself, a USB stick or a cloud folder) and:

- **iPhone or iPad:** open the file, then go to **Settings → Profile Downloaded → Install**. Then go to **Settings → General → About → Certificate Trust Settings** and switch it on.
- **Android:** **Settings → Security → More security settings → Install a certificate → CA certificate** (the words vary a little between phones), and choose the file.
- **Windows:** double-click the file, click **Install Certificate…**, choose **Current User**, then **Place all certificates in the following store → Trusted Root Certification Authorities**.
- **Mac:** double-click the file to add it to **Keychain Access**, double-click the certificate there, open **Trust** and choose **Always Trust**.
- **Firefox** (on any computer) keeps its own list: **Settings → Privacy &amp; Security → Certificates → View Certificates → Authorities → Import**, and tick **Trust this CA to identify websites**.

## Signing in

Open the address and type your **user name and password**, then the **6-digit code** from your authenticator app. The first time, if your authenticator app wasn't set up when your account was made, the portal shows a QR code to scan first. After 30 minutes without using the portal you're signed out (and always after 12 hours). Use **Sign Out** on a shared device.

> **💡 Code not accepted?**
>
> Check the time on your phone is set automatically: the codes depend on the clock. Use the newest code, and don't use the same code twice.

## Using it

- **Servers** on the left show which are running and how many people are playing. Click one to open it.
- **Console** shows the server's messages as they happen. Type a command at the bottom (if you may send commands). Players are listed on the right, with buttons for the commands you're allowed.
- **Status** shows CPU and memory use and the world's size. **Settings**, **Packs**, **Backups**, **Schedule** and **Kits** work like the tabs in the app.
- **Packs → Add packs** uploads pack files from the device you're using. You can choose several at once. Files that weren't added (because the upload was stopped, or you signed out) are deleted after a while.
- **Settings** shows the server's settings, but a few can only be changed in the app on the server's computer: **RCON**, **query** and Java's **management server**. Each of them is another way to send commands to the server, which would get around the commands a person is allowed. Passwords in the settings, such as the RCON password, are never shown in the portal.
- Under **Manage**: set up new servers, edit the message templates, manage users and see the activity log, if you're allowed.
- **Account** shows what you may do, and lets you change your password. You're signed out everywhere afterwards and sign in with the new one.
- **Help** opens the user guide, which has the same help as this wiki.

> **ℹ️ Managing users from the portal**
>
> People allowed to **manage portal users** can add, change and remove users in the portal without your computer's password. They can only give the permissions, servers and commands they have themselves, and can't change anyone who has more. Users they add set up their authenticator app at their first sign-in.

## Keeping the portal safe

The portal was built so that a stranger can't get in, and so that each person can only do what you allowed:

- Signing in takes a password **and** a code from the person's phone. Wrong tries lock the account for a while, and too many tries from one device are refused.
- The connection is encrypted, and only devices on your home network can open the portal.
- Every action is checked against the person's permissions on the server's computer, not just hidden in the page. Turning a user off or changing their password signs them out at once.
- The portal never shows folders on your computer, or passwords from the server's settings. It runs as the **mcserver** user, which can't reach your own files.
- **Activity** records every change and every refused attempt, with the device's address.

A few things are up to you:

- **Give each person only what they need.** Someone who just restarts the server doesn't need to send commands or restore backups. Keep **manage portal users** for people you'd trust with your own account.
- **Set up the authenticator app when you add someone** (**Set up their authenticator app now**). If you leave it for later, whoever signs in first with the password sets it up, so hand the password over yourself.
- **Turn the portal off away from home.** If this computer is a laptop you take to a café, school or hotel, the people on that network count as "home network" too. **Turn Off…** before you go, and turn it on again at home.
- **Keep your own account safe.** Programs running as you can reach the servers' files, so anything that takes over your account could also change the servers and the portal's users. Your computer's password prompt stops people at an unlocked computer, not harmful programs. Only install software you trust, and lock the computer when you leave it.
- **Never forward the portal's port** (8443, or the one you chose) on your router. The portal is made for your home network only: it refuses devices from outside it, and opening it to the internet would only invite strangers to try passwords. To look after the servers while you're away, connect to your home network first (for example with your router's VPN).
- **Leave RCON off** unless you need it. If you turn it on, give it a long password and never forward its port: it lets anyone with the password send any command.
- **Look at Activity now and then**, and update the app when an update is offered.

> **ℹ️ Someone keeps locking a user out?**
>
> Anyone who knows a user name can lock that user out for 15 minutes by typing wrong passwords. That's the price of stopping password guessing. **Activity** shows the device's address for each wrong try, and you can unlock the user from their page.

---

⬅️ Previous: [Restoring a backup](Restoring-a-Backup) · Next: [Caddy, the portal's web server](Caddy-the-Portals-Web-Server) ➡️
