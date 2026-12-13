The AppImage is a single file, `Overworldly-x86_64.AppImage`, that runs on any Linux desktop without installing anything else.

1. Put the file somewhere it can stay, for example a folder called **Applications** in your Home folder.
2. Allow it to run: right-click it, choose **Properties** and turn on **Executable as Program** (or **Is executable**). Or, in a terminal:

   ```bash
   chmod +x Overworldly-x86_64.AppImage
   ```
3. Double-click it to start the app.
4. Optional: to find the app in your list of apps, run this once in that folder:

   ```bash
   ./Overworldly-x86_64.AppImage --install
   ```

   (`--uninstall` removes it from the list again. Your servers and worlds are never touched.)

> **⚠️ If it doesn't start**
>
> Start it from a terminal to see why. If the message mentions **FUSE**, install your system's FUSE package (`sudo apt install fuse3` on Ubuntu and Debian, `sudo dnf install fuse` on Fedora), or start it with `--appimage-extract-and-run` after its name, which works without FUSE.

> **💡 Java on other Linux systems**
>
> The app's **Install Java** button uses Ubuntu's and Debian's installer. On Fedora, Arch and others, install Java with your system's software app or package manager instead (for example `sudo dnf install java-25-openjdk-headless` on Fedora). The app tells you which version is needed.

> **💡 Opening this guide**
>
> In the app, click the menu button **☰** (top right) and choose **User Guide**, or press <kbd>F1</kbd>. The Packs tab also has a **?** button that jumps straight to the pack help.

---

⬅️ Previous: [What you need](What-You-Need) · Next: [Your first server](Your-First-Server) ➡️
