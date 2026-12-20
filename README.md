<p align="center"><img src="assets/banner.png" alt="Kryostrap, a Roblox launcher for Windows"></p>

> [!WARNING]
> Kryostrap is in beta and is still a work in progress. Things can break or change. Keep the normal Roblox launcher installed.

<p align="center">
  <a href="https://github.com/Snowing-sudo/Kryostrap-releases/releases/latest"><strong>Download Kryostrap for Windows 10 and 11</strong></a>
</p>

## What it does

Kryostrap replaces the normal Roblox launcher. It starts Roblox, keeps it up to date and brings your settings together in one window.

- Set a frame rate limit up to 360 FPS and adjust graphics, textures, lighting and more.
- See whether Roblox is up to date on the Home page, and check for problems when it does not start.
- Find any setting with `Ctrl+F` and save and launch with one button.
- Manage Fast Flags, save profiles and see which flags Roblox still accepts.
- Choose from six themes and nine animated backgrounds.
- Keep your own fonts, sounds, cursors and textures across Roblox updates.

<p align="center"><img src="assets/performance.png" width="88%" alt="The Performance page"></p>

## How to install

1. Download the installer from the [latest release](https://github.com/Snowing-sudo/Kryostrap-releases/releases/latest).
2. Check the SHA-256 before opening the file. Open PowerShell, type `Get-FileHash`, add a space, drag the file into the window and press Enter. Only continue if the result matches the SHA-256 on the release page.
3. Open the installer. Kryostrap is not signed yet, so Windows SmartScreen may show a warning. If you trust the download, select **More info**, then **Run anyway**.
4. Follow the setup steps. If the [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0) is missing, Windows will offer to install it. Install it and open Kryostrap again.

## What is still unfinished

- Only a few people have tested Kryostrap so far.
- Multi-instance lets you run more than one Roblox window, and the Account Manager launches several accounts. Both are experimental and off by default. Roblox can warn or ban accounts for using them.
- English has the most up-to-date text. Other languages may be behind.
- Installing updates from inside Kryostrap is new in 0.9.1. If it fails, download the new version from this page.

## How to uninstall

Open **Windows Settings → Apps**, find **Kryostrap** and select **Uninstall**. Kryostrap removes the files it created and gives Roblox links back to the normal launcher.

## Privacy

Kryostrap has no ads, requires no extra account and sends no tracking data or crash reports.<br>
Activity tracking and Discord status are off by default. Opening Kryostrap asks GitHub for a newer version, which you can turn off under Settings, General.<br>
Sign-in tickets and private server codes are removed from logs.

## Questions

<details>
<summary><strong>Is the code public?</strong></summary>

Not yet. The code stays private during the beta.

</details>

<details>
<summary><strong>Can I get banned?</strong></summary>

The normal settings use options Roblox reads itself. Multi-instance is different. Roblox can warn or ban your account for using it.

</details>

<details>
<summary><strong>Does a Windows warning mean Kryostrap contains a virus?</strong></summary>

A SmartScreen warning can appear because Kryostrap is not signed yet. It does not mean Windows found a virus. If your antivirus reports a threat, leave the file blocked.

</details>

---

This page is the only official place to download Kryostrap. Copies elsewhere are not from us.

[Changelog](CHANGELOG.md) · [Report a problem](https://github.com/Snowing-sudo/Kryostrap-releases/issues/new/choose) · [Security](SECURITY.md)

Kryostrap is not affiliated with Roblox Corporation.

Built on [Corestrap](https://github.com/selvoxel/corestrap) and Bloxstrap. See the [MIT licence](LICENSE) and [third-party notices](THIRD_PARTY_NOTICES.md).
