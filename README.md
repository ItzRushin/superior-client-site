# Superior Client

**Superior Client** is a desktop launcher for **Minecraft: Java Edition** on Windows.
It installs and launches the official game, with a curated set of performance and HUD mods
already configured.

> **Status:** in development. Not yet publicly released.

---

## What it does

- **Downloads the official game** directly from Mojang's servers. Superior Client does not
  host, modify or redistribute any Mojang or Microsoft file.
- **Launches the game with performance and HUD mods** (FPS improvements, in-game HUD
  elements such as keystrokes, CPS and armor status).
- **Signs players in with their Microsoft account**, using Microsoft's official sign-in page
  (device code flow). The launcher never sees or stores the player's password.
- **Verifies game ownership**: only accounts that own Minecraft: Java Edition can play.
  There is no "cracked" or offline mode in public releases.
- **Joins online-mode servers** with the player's own account, like the official launcher.
- **Supports several Microsoft accounts** on the same computer.

## Sign-in and privacy

Sign-in follows the standard flow used by Minecraft launchers:

1. The player signs in on Microsoft's own website (`microsoft.com/link`) with a short code.
2. The launcher exchanges the result with Xbox Live and Minecraft services to get a game
   session and check that the account owns the game.
3. Sign-in tokens are stored locally in the **Windows Credential Manager**, on the player's
   own computer.

Superior Client does not send account data, tokens or personal information to any server
other than Microsoft, Xbox Live and Mojang. It has no analytics and no account system of its
own.

## Requirements

- Windows 10 or 11
- A Microsoft account that owns **Minecraft: Java Edition**

## Contact

Questions or reports: open an issue in this repository.

---

*NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.*
*Minecraft is a trademark of Mojang AB.*
