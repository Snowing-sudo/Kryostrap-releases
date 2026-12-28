# Privacy

Effective 28 December 2026, for version v1.3.1.0. This page covers the Kryostrap app, the Kryostrap Discord server and its bot.

**In short:** the app has no analytics, advertising, crash reports or accounts of its own. We do not receive data from it.

## Who is responsible

Kryostrap is published by [Snowing-sudo](https://github.com/Snowing-sudo) on GitHub. Private questions: [private report](https://github.com/Snowing-sudo/Kryostrap-releases/security/advisories/new).

## What the app keeps on your PC

| Data | Why | How long |
|---|---|---|
| Settings, Fast Flags, mods, themes | To work the way you set it up | Until you delete it, or uninstall without **Keep my settings and mods** |
| Saved Roblox sign-ins | Only if you add accounts to the Account Manager. Encrypted with Windows for your Windows user | Until you remove the account, select **Delete personal data** or uninstall. Removing an account, or signing in to it again, also ends the old sign-in at Roblox, unless its game is still open, and the app tells you if Roblox does not confirm that |
| Playing time and memory for each account | Only while the Account Manager is open. Shown in its Overview, encrypted, never sent | Details for seven days, and the times and reasons of lost games for twelve hours. What is older is removed the next time an account plays. Totals until you select Clear or Delete personal data, or uninstall |
| Notes about your accounts | Only if you turn on Notes. Encrypted, never sent | Until you remove the note or the account, select Delete personal data or uninstall |
| The link for Discord messages | Only if you set them up. Encrypted, and never shown again | Until you remove it, select Delete personal data or uninstall |
| When each service was last contacted | Shown on the Privacy page | Until you select Delete personal data or uninstall |
| Last five games, and how long you played each of your games | Only with activity tracking and **Remember games and playing time** on. Never sent | Until you turn it off, select Forget or Delete personal data, or uninstall |
| Logs | To find faults. Sign-in tickets and private server codes are removed first | The newest ones are kept, older ones are deleted. All go when you select Delete personal data, or uninstall without **Keep my settings and mods** |

**Settings → Privacy → Delete personal data** removes accounts, notes, playing times, recent games, private server links, the link for Discord messages and logs in one step and keeps your settings. You can uninstall Kryostrap and keep your settings, or remove everything. Copies you made yourself, such as an exported profile, stay where you put them.

## The macro

The Macro page is off until you turn it on. It checks whether the activation key, F10 and the keys it presses are down, and which window is in front. It records and sends nothing.

## The idle reminder

It is off until you turn it on. It checks which Roblox window is in front and when the mouse or keyboard was last used, not which keys you press. It records and sends nothing.

## Which services the app contacts

**Settings → Privacy** shows the same list with the time of the last contact and a switch wherever one is possible. The app blocks every other address.

Each of them receives your IP address and technical details of the request, as with any website. Most also see that Kryostrap is asking and in which version. Every service handles this under its own policy.

| Service | When | What for |
|---|---|---|
| Roblox and its download servers | Installing, updating and starting Roblox, and showing games, account names and pictures | The game, and your sign-in if you use the Account Manager |
| Roblox charts | Only after you turn them on, while the Games page is open. A list that arrived is kept for ten minutes | The public lists of popular games. The request contains a new random number each time, and nothing about you or your account |
| Roblox Developer Forum | Fast Flags are checked | The public list of accepted flags |
| Roblox's own flag lists | Only when you ask for every flag on the Fast Flags page | The names and values Roblox publishes. The request contains nothing about you |
| hostedstatus.com, the status page of Roblox | You start a game, or select Check for problems | Whether Roblox reports a fault |
| GitHub | The app opens and update checks are on, you install an update, or you choose an emoji style | New versions and the emoji style |
| ipinfo.io | Only with the server notice on | The location of the game server and how far it is from you. It receives the server's address and, like every service, yours |
| weao.xyz | Only with the executor check on | The public status of a tool you choose |
| Discord, through a link you created | Only with Discord messages on, when an account loses its game | A message in your own server: how many accounts, their numbers in the list and the reason. Never a name |
| Discord app on your PC | Only with Discord status on | Shows your game to people who can see your Discord profile |

Links you open in the app lead to websites with their own policies.

## The Discord server

- **Discord** processes everything you post there under its [Privacy Policy](https://discord.com/privacy).
- **The Kryostrap bot** posts versions and status. It reads whether you selected the check mark in the notifications channel and gives you the matching roles, and it gives the Member role to everyone who accepted the rules. It does not read your messages, and it stores nothing outside Discord.
- **/download** is answered by a small program on Cloudflare. Discord sends it the command together with your public profile. The program uses only the command, keeps nothing and has logging turned off. The same program writes the live status into the uptime channel and answers **/unban**, which only the owner can use, to look up who is banned and to lift a ban. Cloudflare processes technical data to run the service under its [Privacy Policy](https://www.cloudflare.com/privacypolicy/).
- **The Honeypot bot**, run by a third party, bans accounts that write in the trap channel.
- **Moderators** can see reports, deleted messages caught by filters, and Discord's audit log.

## Your choices

- Turn update checks, names and pictures, the Roblox charts, the Fast Flag list, the Roblox status, Discord messages, activity tracking, playing time, the server notice, executor check and Discord status off at any time in Settings.
- Delete your messages in Discord, leave the server, or ask a moderator to delete a post of yours.
- Problem reports on GitHub are public. You can edit or delete what you wrote. Please leave out names, sign-ins and private links.
- Depending on where you live, you may have the right to access, correct or delete data about you, and to complain to a data protection authority. Because the app sends us nothing, this mostly concerns what you wrote in Discord or on GitHub.

## Cookies

The app and this page set no cookies of their own. The Roblox sign-in used by the Account Manager is needed for the feature you asked for. GitHub, Discord and Roblox use cookies on their own websites.

## Children

Follow the age rules of Roblox and Discord. Discord requires at least 13 years, and more in some countries.

## Changes

Changes are published here with a new date. Earlier versions stay visible in this file's history.
