<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.webp">
    <img src="assets/hero-dark.webp" alt="Kryostrap. The polished Roblox launcher, engineered for privacy, security and performance. Beside the words, the Kryostrap mark stands in the snow as a block of ice.">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/Snowing-sudo/Kryostrap-releases/releases/latest"><strong>Download Kryostrap for Windows 10 and 11</strong></a><br>
  Free · No account needed
</p>

Kryostrap starts Roblox, keeps it up to date and brings its settings together in one simple window. What most people need is in front, and everything else is one click away. It has no advertising and sends no usage data.

> [!NOTE]
> Keep the standard Roblox launcher installed. You can return to it at any time.

## What you can do

| | |
|---|---|
| **Performance** | Set a frame rate limit up to 360 FPS and adjust graphics, textures and lighting, one by one or with a prepared set |
| **Ping** | See how far away your game server is, and keep the ping steady on Wi-Fi. Both are off until you turn them on |
| **Privacy** | See every service Kryostrap can contact, switch off what you do not need, and delete your personal data in one step |
| **Games** | See what is popular on Roblox, start a game from the list, and see how long you have played each of your games. Counted on your PC only, off until you turn it on |
| **Several accounts** | Launch, watch and close many Roblox windows from one list, with a notice when an account loses its game. Experimental, please read [Limits](#limits) |
| **Long sessions** | Keep the PC awake while Roblox is open, get a reminder before Roblox ends an idle game, read a night report on every account, and receive a message in your own Discord server when one loses its game |
| **Macro** | Press the keys you choose while a Roblox window is in front, at a speed for high end or for mid range PCs. Off by default. Many games ban accounts for macros, please read [Limits](#limits) |
| **Crashes** | Read in plain words what the report on your PC says, and what to try |
| **Fast Flags** | Use ready-made switches, search every flag Roblox publishes, keep profiles and backups, and see which flags Roblox still accepts. Roblox Studio can have its own list |
| **Mods** | Keep your own fonts, sounds, cursors and textures through Roblox updates |
| **Themes** | Choose one of 21 moving scenes that pause while you play, or one of three still themes |
| **Streamer mode** | Hide account names, pictures and private links while others can see your screen |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/performance-light.png">
    <img src="assets/performance-dark.png" width="88%" alt="The Performance page with the frame rate limit, graphics quality and texture quality. Everything else is under More options">
  </picture>
</p>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/privacy-light.png">
    <img src="assets/privacy-dark.png" width="88%" alt="The Privacy page. Each service is listed with its purpose and its switch. What it learns, its address and when it was last asked open with the small i beside it">
  </picture>
</p>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/fast-flags-light.png">
    <img src="assets/fast-flags-dark.png" width="88%" alt="The Fast Flags page. Presets such as Full boost, More FPS and Steadier ping are at the top, and every flag can be set by hand below them">
  </picture>
</p>
<p align="center"><img src="assets/accounts.png" width="88%" alt="The Account Manager with eleven example accounts. Seven are connected, one was disconnected after 20 minutes without input, and three are offline"></p>
<p align="center"><sub>The accounts in this picture are invented.</sub></p>
<p align="center"><img src="assets/themes.webp" width="88%" alt="The Home page in nine themes: Winter, Rainy Window, Tokyo Night, Sakura Night, Moonlit Sea, Black Hole, Deep Sea, Skyline and Lava"></p>

## Requirements

- Windows 10 or 11, 64-bit
- [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0) from Microsoft. Windows offers it if it is missing
- An internet connection for installation and updates

## Installation

1. Download `Kryostrap.exe` from the [latest release](https://github.com/Snowing-sudo/Kryostrap-releases/releases/latest).
2. Compare its SHA-256 with the one on the release page. [How to do this](SECURITY.md#checking-a-download)
3. Open the file. Windows may show a notice because the file is not signed yet. If the SHA-256 matched, select **More info**, then **Run anyway**.
4. If Windows offers the .NET Desktop Runtime, install it and open Kryostrap again.
5. Press **Install**. The folder and shortcuts are under **More options**.
6. Press **Play** in Kryostrap, or start a game on the Roblox website as usual. A short guide explains every page and can be skipped.

Coming from another launcher? **Settings → General** imports your Fast Flags and mods.

## Updates

Kryostrap checks for a new version when it opens, asks before installing it, and compares its SHA-256 first. You can turn the check off under **Settings → General**. Every version is listed in the [changelog](CHANGELOG.md).

If an update does not finish, download the latest version from this page and open it. Your settings are kept.

## Limits

- Roblox does not permit running several windows at once and may act against accounts that use it. The Account Manager and multi-instance are therefore experimental and off by default.
- Many games treat macros as cheating and can remove or ban an account for using one. Check the rules of your game before you turn the macro on.
- The night report and the messages in Discord need the Account Manager to be open.
- Roblox decides which Fast Flags and frame rates take effect. Its own menu stops at 240 FPS.
- The file is not signed yet.
- New texts appear in English first.

## Troubleshooting

| Problem | What helps |
|---|---|
| Roblox does not start | **Settings → Home → Check for problems** |
| Roblox links open another launcher | **Settings → More tools → Launch**, turn on **Open Roblox links with Kryostrap** |
| Antivirus reports a threat | Leave the file blocked and [tell us](https://github.com/Snowing-sudo/Kryostrap-releases/issues/new/choose) |
| Something else | [Report a problem](https://github.com/Snowing-sudo/Kryostrap-releases/issues/new/choose). Please leave out account names and private server links |

**Uninstalling:** Windows Settings → Apps → Kryostrap → Uninstall. This removes Kryostrap and returns Roblox links to the standard launcher. Your settings, mods and logs stay for a later installation, unless you clear **Keep my settings and mods**.

## Privacy and legal

[Privacy](PRIVACY.md) · [Terms](TERMS.md) · [Security](SECURITY.md) · [Licence](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)

This page is the only official download. The source code is not public. Kryostrap builds on [Corestrap](https://github.com/selvoxel/corestrap), formerly Bloxstrap.

Kryostrap is an independent project. It is not affiliated with, endorsed by or sponsored by Roblox Corporation. Roblox is a trademark of Roblox Corporation.
