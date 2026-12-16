**Caddy** is a free, open-source web server ([caddyserver.com](https://caddyserver.com)) used by many websites. The web portal itself runs inside the app's background service; Caddy stands in front of it and does three things:

- It **encrypts the connection** (HTTPS), with a certificate it makes for itself, so nobody on your network can read passwords or change what's sent.
- It **turns away every device that isn't on your home network**, before the portal sees anything.
- It **passes the rest on** to the background service through a private connection on your computer (a *socket*) that only Caddy can open.

Caddy does nothing else for the app: it doesn't serve other pages, doesn't listen on port 80, and its admin interface is switched off, so no other program on the computer can change its settings. You never have to touch it: the app installs it, sets it up, and takes it away again. This page is for anyone who wants to know what's on their computer, or needs to look at it themselves.

## Where Caddy comes from

Caddy is installed when you [set up remote access](Running-Your-Server) (or, if that wasn't possible then, when you first turn the portal on), with your system's own package manager:

| System | Caddy comes from |
|---|---|
| **Ubuntu, Debian** and systems based on them (Linux Mint, Pop!\_OS, Zorin OS…) | Caddy's own repository, with `apt`. Its signing key's fingerprint is checked first, and Caddy's repository is ranked ahead of other copies of Caddy. |
| **Fedora**, and **RHEL 8, 9 and 10** and systems like it (Rocky Linux, AlmaLinux, CentOS Stream, Oracle Linux) | Caddy's own builds (on Fedora's COPR build service, as Caddy's website explains), with `dnf`. Its signing key's fingerprint is checked first, and the repository is ranked ahead of the system's own copy. |
| **openSUSE** Tumbleweed, Slowroll and Leap | openSUSE's own Caddy package, from openSUSE's repositories, with `zypper`. |
| Other systems (Arch, Manjaro, NixOS, image-based systems such as Fedora Silverblue…) | Not installed automatically: install it yourself, as below. |

After installing, the app checks that Caddy really came from where it should. If it didn't, it stops and takes away what it added. From then on, Caddy gets its updates with your system's normal updates. Setting up was tested on Fedora 44, Rocky Linux 10, openSUSE Tumbleweed and openSUSE Leap 16 (with SELinux and firewalld on), as well as Ubuntu.

> **💡 On a system the app can't install Caddy on**
>
> Remote access is still set up; only the portal needs Caddy. Install Caddy with your system's package manager (on Arch, `sudo pacman -S caddy`), then turn the portal on in the app. The package must provide the `caddy` command, the `caddy` service and user, and settings in `/etc/caddy/Caddyfile`, as the packages on [Caddy's install page](https://caddyserver.com/docs/install) do. The app keeps that package's own `Caddyfile` as `Caddyfile.before-mc-server-manager` and puts it back when remote access is removed. Caddy itself stays installed then, as it's yours.

> **ℹ️ Already using Caddy for something else?**
>
> If Caddy was installed before you set up remote access, the app leaves it and its settings alone. To use the portal, add this line to your `/etc/caddy/Caddyfile` (the app tells you when it's missing), then turn the portal on:
>
> ```bash
> import /etc/caddy/mc-server-manager/*.caddy
> ```
>
> The portal is then one more site in your Caddy. **Turn Off…** only takes the portal's site away and restarts Caddy, and removing remote access leaves Caddy installed. Your own global settings apply to the portal too: on Fedora, RHEL and openSUSE, if Caddy won't start once the portal is added, add `servers { protocols h1 h2 }` to your global options (SELinux doesn't let Caddy offer HTTP/3 on the portal's port).

## What the app sets up

| What | What it's for |
|---|---|
| `/etc/caddy/Caddyfile` | Caddy's main settings, written by the app (its first line says so). Admin interface off; Caddy never starts from a saved copy of its settings instead of this file; your system's trusted certificates are left alone; nothing on port 80; HTTP/1.1 and HTTP/2 only. It brings in the portal's site from the folder below. |
| `/etc/caddy/Caddyfile.before-mc-server-manager` | The settings file the package came with, kept so it can be put back. |
| `/etc/caddy/mc-server-manager/portal.caddy` | The portal's site: its addresses and port, a certificate from Caddy's own certificate authority, “home network only”, uploads of up to 1.1 GB (for packs and backups), and where to pass requests on. Only there while the portal is on. |
| `/run/mc-server-manager/portal/portal.sock` | The private connection to the background service. Only members of the `mcsm-portal` group can open it: Caddy, and the service itself. |
| `/var/lib/caddy/.local/share/caddy` | Caddy's own data: its certificate authority (“Caddy Local Authority”, valid for 10 years, with its private key) and the portal's certificates, which Caddy renews by itself. |
| `/etc/mc-server-manager/portal-ca.crt` | A copy of the certificate authority's certificate (never its key), which **Save…** gives you to [install on your devices](The-Web-Portal). |
| Firewall rules | If ufw (Ubuntu's firewall) or firewalld (Fedora's, RHEL's and openSUSE's) is on: home networks (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) may reach the portal's port over TCP. In ufw, they're marked `mc-server-manager portal`. |
| SELinux (Fedora, RHEL, openSUSE) | A small policy module, `mc_server_manager_portal`, that lets Caddy open the portal's socket. A port other than 8443 is labelled as a web port while the portal uses it. |

The `caddy` service is **off** until you turn the portal on. While the portal is on, it starts with the computer. **Turn Off…** stops it and switches that off again.

## The caddy and mcserver users

Two system accounts are involved. Neither has a password, neither can log in, and neither is a person, so they don't show up on the login screen.

- **caddy** is made by the Caddy package, not by the app. Caddy runs as this user, with `/var/lib/caddy` as its home folder. The app only adds it to the `mcsm-portal` group, so it can open the portal's socket.
- **mcserver** is made by the app. The background service and your servers run as this user, with `/var/lib/mc-server-manager` as its home folder. You keep access to the servers' files through special permissions, without being in its group.

You can look at them in a Terminal:

```bash
id caddy
getent group mcsm-portal
sudo passwd -S caddy
sudo ls -la /var/lib/caddy/.local/share/caddy
```

`id caddy` should list the groups `caddy` and `mcsm-portal`, and `passwd -S` shows that it has no password that could be used (an `L`, for locked, on most systems). To run a command as one of these users, use `sudo -u caddy …` or `sudo -u mcserver …`; logging in as them isn't possible.

> **⚠️ Leave them as they are**
>
> Don't give these users a password or a login shell, don't add them to other groups, and don't delete them while remote access is set up. If `caddy` is taken out of the `mcsm-portal` group, the portal shows “Bad Gateway” (error 502); turning the portal off and on again puts it back.

## Looking at Caddy yourself

These are safe to run at any time:

```bash
systemctl status caddy
journalctl -u caddy -n 50 --no-pager
sudo caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
```

The first shows whether Caddy is running, the second its latest messages (add `-f` instead of `-n 50 --no-pager` to watch them as they come), and the third checks its settings without changing anything. Firewall rules: `sudo ufw status` or `sudo firewall-cmd --list-rich-rules`. SELinux: `sudo semodule -l | grep mc_server`.

To restart Caddy, use `sudo systemctl restart caddy`. `systemctl reload caddy` doesn't work, on purpose: reloading goes through Caddy's admin interface, which the app switches off.

## Changing things

- **Change the port or the addresses in the app**: **Turn On…** with another port, or **Refresh…** when your computer's address changed. The app writes `Caddyfile` and `portal.caddy` again each time you turn the portal on, refresh its addresses or update the background service, so **changes made by hand to those two files don't last**.
- **Want Caddy to serve other websites too?** The Caddy the app installs belongs to the portal. Install Caddy yourself *before* setting up remote access and add the `import` line above: then the app never touches your settings. (If remote access is already set up: remove it, install and set up your own Caddy, then set remote access up again.)
- **Stopping Caddy**: use **Turn Off…** in the app. If you stop it with `systemctl stop caddy` instead, the portal is unreachable until Caddy starts again (at the latest when the computer restarts).
- **If you uninstall Caddy yourself**, the portal stops working. Turning it on again in the app installs Caddy again (on the systems listed above).
- **Starting with a new certificate authority** (for example, if you think someone copied its key): **Turn Off…** the portal, run `sudo rm -r /var/lib/caddy/.local/share/caddy`, and **Turn On…** again. Caddy makes a new certificate authority; **Save…** its certificate and install it on each device again, and remove the old one from them.

## When remote access is removed

- **If the app installed Caddy**, it's uninstalled again, with its repository and signing key, the app's settings files and Caddy's data (including the certificate authority's private key). On Ubuntu and Debian, the package's own `Caddyfile` is put back, as apt keeps settings files of removed packages.
- **If you installed Caddy** (before or after setting up), it stays installed and gets its own `Caddyfile` back if the app replaced it.
- The firewall rules, the SELinux module and port label, the `mcsm-portal` group and the `mcserver` user are removed.
- The `caddy` user may stay behind: packages usually leave the system users they made. It's harmless. Once Caddy isn't installed any more, you can remove it with `sudo userdel caddy`.

---

⬅️ Previous: [The web portal](The-Web-Portal) · Next: [Troubleshooting](Troubleshooting) ➡️
