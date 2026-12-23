# Changelog

Every public version of Kryostrap, newest first. All of them are beta releases. The [releases page](https://github.com/Snowing-sudo/Kryostrap-releases/releases) has each file with its SHA-256.

## 0.11.0, 23 December 2026

**New**
- Privacy page: every service Kryostrap contacts, what it learns, when it was last asked, and a switch where possible. Every other address is blocked
- Delete personal data: one button ends all saved sign-ins at Roblox and deletes accounts, playing times, recent games and logs
- A notice when an account loses its game, and only one when several drop together
- Overview in the Account Manager: how many windows your PC can run, what limits it, memory and playing time for each account
- Crash details in plain words, with what to try
- Nine new moving scenes made in Blender, with natural water, fog, clouds and light
- Best settings and Best for FPS on Home. Both show every change first and can be undone

**Improved**
- Several windows start faster: no 5 second wait after each one, and no 10 second delay with the Account Manager minimized
- An account that Roblox is too busy for is asked for again
- The helper for several windows needs half the processor time
- Moving themes are smooth at any refresh rate, and text is easier to read in front of them

**Fixed**
- Roblox starts even when its update fails, and the update is tried again next time
- A restarted window keeps its number and frame rate
- Opening the Account Manager no longer moves open games
- The Account Manager leaves nothing open when it closes
- Private server codes stay out of the logs in every form
- The side menu fits low windows

## 0.10.0, 22 December 2026

**New**
- The Account Manager has its own window and stays open when the settings close
- Private servers: one link for all accounts, or a separate game for each
- The list names the reason a window left its game, such as a kick, 20 idle minutes or a lost connection
- Launch only the accounts that are not running, bring one window forward or minimize all
- Streamer mode hides account names, pictures and private links
- Protect sign-ins, off by default, for teleports that fail with error 773
- One button for low settings with many windows, and one to return to your own
- Every changed setting is listed under General and can be reset on its own
- Fast Flag profiles show their changes before they load
- Riviera, the first light moving theme, and redrawn scenes

**Improved**
- Faster Roblox downloads and installation
- Mods and Fast Flags work while Roblox cannot be reached
- Accounts and windows share one table with their current and next frame rate
- Home starts Roblox Studio and the Account Manager, and can list your last five games
- Every experimental switch explains its effect, its risk and how to undo it
- Screen readers can name and press every control

**Fixed**
- Windows stay open when several are started again after all were closed
- Close, Restart and Stop all work when Roblox asks a question first
- Kryostrap asks before a game from another launcher would be closed
- Roblox files damaged by a PC crash are found and replaced
- Settings survive a power failure
- More than 30 further corrections

## 0.9.7, 21 December 2026

- Closed windows release all of their memory, for long sessions
- The Account Manager shows when a window is no longer in a game, and Restart returns to that game
- Launches no longer get stuck, start twice or get lost
- Restart and Stop all only affect the windows you confirmed
- Saved sign-ins are never overwritten when Windows cannot open them
- New Roblox packages are installed without an update of Kryostrap
- Roblox updates download 14 MB less
- Clean up includes old Roblox logs
- Clearer status labels, and the list keeps its scroll position

## 0.9.6, 21 December 2026 (hotfix)

- Names, pictures and status work for windows opened outside Kryostrap
- The Account Manager opens quickly with very large Roblox logs
- Restart and Stop all ask before they end a game
- Shortcuts show the current logo after an update

## 0.9.5, 21 December 2026

- Accounts, other Roblox windows, frame rates, Restart and Close in one place
- Running games are never closed or restarted automatically
- Windows no longer slows down Roblox windows in the background
- Auto-relaunch waits longer after each failure and stops after five
- New windows wait while the PC is low on memory
- Better contrast in every theme, and two new ones: True Black and Linen

## 0.9.4, 20 December 2026

- Account Manager: several accounts, started one after another, with name, picture and status
- Auto-relaunch, memory guard and window arrangement
- Accounts are added with Roblox Quick Sign-In, so passwords are only entered on Roblox's own page
- Saved sign-ins are encrypted with Windows and removed when Kryostrap is uninstalled

## 0.9.3, 20 December 2026

- Copied error details stay available after Kryostrap closes
- An update that cannot restart Kryostrap explains what to do
- Turning Roblox links back on includes Roblox Studio

## 0.9.2, 20 December 2026

- Check for problems on the Home page
- Roblox links can stay with another launcher
- A canceled launch no longer blocks the next one
- Updates wait until the previous version is closed
- A frame rate limit that could not be applied is reported

## 0.9.1, 20 December 2026

- Kryostrap offers new versions and installs them after you agree
- Interrupted installations and updates recover on their own
- Stalled downloads end with a clear message

## 0.9.0, 20 December 2026

- First public beta: frame rate limit up to 360 FPS, graphics settings, Fast Flag profiles, mods, six themes, nine moving backgrounds and experimental multi-instance
