<p align="center">
  <img src="android/gamevault/art/logo-banner.png" alt="Game Vault" width="720">
</p>

<h3 align="center">X1 BOX for Game Vault</h3>

<p align="center">
  <b>Original Xbox games on Android, nothing to set up.</b><br>
  The X1 BOX emulator (xemu for Android), built for <a href="https://github.com/skitzellez/game-vault-android">Game Vault for Android</a>:
  tap an Xbox game in Game Vault and it plays.
</p>

<!-- gv-buttons:start -->
<p align="center">
  <a href="https://github.com/skitzellez/x1box-gamevault/releases/latest"><img alt="DOWNLOAD X1 BOX for Game Vault" src="https://img.shields.io/badge/DOWNLOAD-X1%20BOX%20for%20Game%20Vault-3DDC84?style=for-the-badge&logo=android&logoColor=white"></a>
  &nbsp;
  <a href="https://github.com/skitzellez/xbox-game-vault"><img alt="Get Game Vault" src="https://img.shields.io/badge/GET-Game%20Vault-107C10?style=for-the-badge&logo=xbox&logoColor=white"></a>
  &nbsp;
  <a href="https://discord.gg/RmhhWgguvw"><img alt="Join the Game Vault Discord" src="https://img.shields.io/badge/JOIN-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>
  &nbsp;
  <a href="https://www.patreon.com/Skitzelles"><img alt="Support on Patreon" src="https://img.shields.io/badge/SUPPORT-Patreon-F96854?style=for-the-badge&logo=patreon&logoColor=white"></a>
</p>
<!-- gv-buttons:end -->

<p align="center">
  <a href="https://github.com/skitzellez/x1box-gamevault/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/skitzellez/x1box-gamevault?label=latest&color=3DDC84"></a>
  <a href="https://github.com/skitzellez/x1box-gamevault/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/skitzellez/x1box-gamevault/total?color=40BFFF"></a>
  <a href="https://discord.gg/RmhhWgguvw"><img alt="Discord" src="https://img.shields.io/badge/chat-Discord-5865F2?logo=discord&logoColor=white"></a>
  <a href="LICENSE"><img alt="License: GPL-2.0" src="https://img.shields.io/badge/license-GPL--2.0-blue"></a>
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-orange">
</p>

<table align="center">
  <tr>
    <td align="center" width="33%"><h3>📱 1. Put games on</h3>Your Xbox game files (.iso / .xiso) anywhere on the phone, SD card or USB drive.</td>
    <td align="center" width="33%"><h3>🎯 2. Pick</h3>Game Vault finds them, with names and box art.</td>
    <td align="center" width="33%"><h3>▶️ 3. Play</h3>Tap Play. No BIOS, no hard disk file, no folder to pick.</td>
  </tr>
</table>

---

> [!WARNING]
> **Beta.** Xbox emulation is heavy: a fast phone with **8 GB of RAM or more** and **Vulkan** is recommended.

> [!IMPORTANT]
> **No games and no Microsoft files are included, and none ever will be.** Use dumps of games you own.

## ✨ What is different from X1 BOX

- **No setup:** the free, open-source **[SpiritBoot](https://github.com/Mainkill1/SpiritBoot)** BIOS (GPL-2.0) and a
  blank Xbox hard disk are built in, so the setup wizard is skipped. Your own Xbox BIOS and boot ROM still win when
  you add them in Settings (needed for online play).
- **Takes the game straight from Game Vault:** no games folder to pick for games started from Game Vault.
- **Installs next to the original X1 BOX** (its own app id), so both can be kept.

Everything else is X1 BOX as its author made it.

## 🚀 Installation

The easy way: in **Game Vault for Android**, tap an Xbox game, then **Install**. That is all.

By hand: download **`X1BOX-GameVault_x.y.z.apk`** from the
**[latest release](https://github.com/skitzellez/x1box-gamevault/releases/latest)** and open it on the phone.

## 🔄 Updating

Game Vault shows a notice when a new version is out; tap it to install.

<!-- gv-family:start -->
## 🎮 The Game Vault family

Game Vault is one launcher plus emulators built to work with it. **Install [Game Vault](https://github.com/skitzellez/xbox-game-vault) and its setup adds the emulators for you**; for anything it leaves out, press **RT** in Game Vault.

**Apps**

| Project | What it is | Runs on |
|---|---|---|
| [Game Vault](https://github.com/skitzellez/xbox-game-vault) | The launcher: plug in a USB drive, pick a game, play. | Xbox Series X&#124;S |
| [Game Vault for Android](https://github.com/skitzellez/game-vault-android) | The same game library for phones, tablets and Android TV (beta). | Android |
| Game Vault for iPhone | The Game Vault look on iPhone (early test, not out yet). | iPhone |

**Emulators built for Game Vault**

| Project | What it is | Runs on |
|---|---|---|
| [Game Vault · Xbox (xbased)](https://github.com/skitzellez/xbased-GameVault) | Original Xbox and Sega Chihiro arcade | Xbox Series X&#124;S |
| [xemu for Xbox Dev Mode](https://github.com/skitzellez/xemu-uwp) | Original Xbox (the backup for games that need it) | Xbox Series X&#124;S |
| [Xenia for Game Vault](https://github.com/skitzellez/Xenia-GameVault) | Xbox 360 | Xbox Series X&#124;S |
| [DuckStation for Game Vault](https://github.com/skitzellez/PS1-GameVault) | PlayStation | Xbox Series X&#124;S |
| [XBSX2 for Game Vault](https://github.com/skitzellez/XBSX2-GameVault) | PlayStation 2 | Xbox Series X&#124;S |
| [RPCS3 for Game Vault](https://github.com/skitzellez/RPCS3-GameVault) | PlayStation 3 (early) | Xbox Series X&#124;S |
| [PPSSPP for Game Vault](https://github.com/skitzellez/PPSSPP-GameVault) | PSP | Xbox Series X&#124;S |
| [Game Vault · PS Vita](https://github.com/skitzellez/Vita-GameVault) | PlayStation Vita (early) | Xbox Series X&#124;S |
| [Dolphin for Game Vault](https://github.com/skitzellez/Dolphin-GameVault) | GameCube, Wii and Triforce arcade | Xbox Series X&#124;S |
| [Game Vault · Wii U (Cemu)](https://github.com/skitzellez/Cemu-GameVault) | Wii U | Xbox Series X&#124;S |
| [Game Vault · Azahar](https://github.com/skitzellez/Azahar-GameVault) | Nintendo 3DS | Xbox Series X&#124;S |
| [Game Vault · Ymir](https://github.com/skitzellez/Ymir-GameVault) | Sega Saturn | Xbox Series X&#124;S |
| [Flycast for Game Vault](https://github.com/skitzellez/Flycast-GameVault) | Dreamcast, and NAOMI, NAOMI 2 and Atomiswave arcade | Xbox Series X&#124;S |
| [RetroArch for Game Vault](https://github.com/skitzellez/RetroArch-GameVault) | Classic consoles, handhelds, computers and arcade (180+ systems) | Xbox Series X&#124;S, Android |
| [Supermodel for Game Vault](https://github.com/skitzellez/Supermodel-GameVault) | Sega Model 3 arcade (inside RetroArch) | Xbox Series X&#124;S |
| [Gambatte for Game Vault](https://github.com/skitzellez/Gambatte-GameVault) | Game Boy link cable in online rooms (inside RetroArch) | Xbox Series X&#124;S, Android |
| [Game Vault · Ikemen GO](https://github.com/skitzellez/IkemenGO-GameVault) | MUGEN fighting games | Xbox Series X&#124;S |
| [Game Vault · OpenBOR](https://github.com/skitzellez/OpenBOR-GameVault) | OpenBOR beat 'em up games | Xbox Series X&#124;S |
| [Game Vault · Visual Pinball](https://github.com/skitzellez/VPinball-GameVault) | Pinball tables | Xbox Series X&#124;S |
| [Game Vault · Flash](https://github.com/skitzellez/Flash-GameVault) | Flash games | Xbox Series X&#124;S |
| [Game Vault · Arcade](https://github.com/skitzellez/Arcade-GameVault) | Windows arcade games (early) | Xbox Series X&#124;S |
| [**X1 BOX for Game Vault**](https://github.com/skitzellez/x1box-gamevault) 📍 *you are here* | Original Xbox | Android |

**Extras**

| Project | What it is | Runs on |
|---|---|---|
| [gamevault.fyi](https://gamevault.fyi) | The Game Vault website, with a page for every system | Any browser |
| [Install guide](https://gamevault.fyi/guide/) | From a new Xbox to your first game, step by step | Any browser |
| [Compatibility list](https://skitzellez.github.io/game-vault-compatibility/) | How games run, from real player reports | Any browser |
| [Free games](https://github.com/skitzellez/game-vault-free-games) | Freeware and shareware for the FREE GAMES tab | Game Vault |
| [Game Vault · Web](https://github.com/skitzellez/Web-GameVault) | Websites from the WEB menu, with the controller | Xbox Series X&#124;S |
| [Game Vault · Java](https://github.com/skitzellez/Java-GameVault) | Java phone games, and Old School RuneScape through RuneLite (beta) | Xbox Series X&#124;S |
| [Visual Pinball for Xbox](https://github.com/skitzellez/VisualPinball-Xbox) | Visual Pinball X as its own app, without Game Vault | Xbox Series X&#124;S |
| [Fallout 1in2 for Xbox](https://github.com/skitzellez/Fallout1in2-Xbox) | The original Fallout, made for the controller | Xbox Series X&#124;S |
| [Game Vault updates](https://github.com/skitzellez/game-vault-updates) | Data Game Vault reads when it starts | Game Vault |

**💬 Help, news and bug reports:** [gamevault.fyi](https://gamevault.fyi), the [Game Vault Discord](https://discord.gg/RmhhWgguvw) (or this repo's Issues).
Please don't take problems with these builds to the original emulator teams: they don't make or support them.
<!-- gv-family:end -->

## ❤️ Support the project

Game Vault and all of its emulator builds are free, and they always will be. No ads, no locked features,
nothing behind a paywall.

I build all of this with the help of an AI coding assistant (Claude), and that's what lets bug fixes and new features
come out so fast. If you'd like to help keep it going, you can support the project on
**[Patreon](https://www.patreon.com/Skitzelles)**. Every bit helps, and there's never any pressure.

**You help just as much by:**
- saying yes to **"Help make Game Vault better?"** in Game Vault. It sends crash reports, and that's how most fixes happen
- reporting problems on the **[Discord](https://discord.gg/RmhhWgguvw)**
- telling your friends and sharing your clips

Thank you for playing. 💙

## 🙏 Credits

- **X1 BOX** by **[izzy2lost](https://github.com/izzy2lost/xemu)**, the Android port of xemu this build is made from.
- **[xemu](https://xemu.app)** and its contributors; QEMU.
- **[SpiritBoot](https://github.com/Mainkill1/SpiritBoot)** by Mainkill1 and contributors (GPL-2.0; unmodified v1.0.0
  files, see `android/app/src/main/assets/gamevault/`).
- Game Vault changes by **[Skitzelles](https://github.com/skitzellez)**, written with an AI assistant (Claude)
  working with the project owner.

The original X1 BOX readme is in [README-X1BOX.md](README-X1BOX.md).

## 📜 Licence

GPL-2.0, like xemu and QEMU (see [LICENSE](LICENSE) and [COPYING](COPYING)). The full source of every release is
this repository at the release's tag.
