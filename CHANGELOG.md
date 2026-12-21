# Changelog

Every public version of Kryostrap. All of them are beta releases.

## 0.9.7, 21 December 2026

- Closed windows are now removed from memory completely, for long sessions without growing memory use
- The Account Manager shows when a window is no longer in a game, and Restart returns to the same game
- Fixed launches in the Account Manager that could get stuck, start twice or be lost
- Restart and Stop all can only act on the windows you confirmed
- Saved logins are never overwritten when Windows cannot open them
- New Roblox packages are placed correctly without an update of Kryostrap
- Roblox updates download 14 MB less
- Clean up now includes old Roblox logs, which can grow to hundreds of megabytes a day
- Every new Roblox version is now tested automatically

**UI**
- Status badges are easier to read
- The Account Manager keeps its scroll position while it refreshes

## 0.9.6, 21 December 2026 (hotfix)

- Show usernames, account pictures and the Connected status now work for Roblox windows that were opened outside Kryostrap
- The Account Manager opens quickly even when Roblox has written a very large log
- Restart and Stop all ask before they end a game
- Shortcuts show the current logo after an update

## 0.9.5, 21 December 2026

- The Account Manager now holds everything for multi-instance: accounts, other Roblox windows, frame rates, Restart and Close
- Running games are never closed or restarted automatically. A frozen window or high memory only shows a warning
- Smooth background windows: Windows no longer slows down Roblox windows that are not in front
- Auto-relaunch only follows a game that closed or crashed, waits longer after each failure and stops after five
- New windows wait while the PC is low on memory
- Watching 20 windows takes about 6 ms every 2 seconds
- Repairing Roblox in quiet mode no longer closes several running games

**UI**
- Readable contrast in every theme, a cleaner Light theme, and two new themes: True Black and Linen
- Refined scroll bars, menus and drop-downs
- A simpler Experimental page

## 0.9.4, 21 December 2026

Updated for Roblox `version-c1f9d027352b4852`

**Added**
- Account Manager for multi-instance (Experimental page): add accounts with Roblox Quick Sign-In, launch them one after another, see avatar, name, PID, status, memory and CPU
- Auto-relaunch, memory guard and window arrangement for running accounts

**UI**
- The settings window no longer opens tiny after an earlier session

**Security**
- Saved logins are encrypted with Windows and are always removed on uninstall

## 0.9.3, 20 December 2026

Updated for Roblox `version-c1f9d027352b4852`

**Improved**
- "Check for problems" clears old results and says what to do after a repair
- Switching Roblox links back on includes Roblox Studio

**Fixed**
- Copied error details stay available after Kryostrap closes
- An update that cannot restart Kryostrap explains what to do

## 0.9.2, 20 December 2026

Updated for Roblox `version-c1f9d027352b4852`

**Added**
- "Check for problems" on the Home page looks at the connection, Roblox itself, free space and the installed files
- Roblox links can stay with another launcher (Settings, Launch)
- Reset for the Performance page
- The Home page mentions what is new after an update

**Improved**
- The error window explains what to do and copies the details without the Windows user name
- Updates wait until the previous version is closed, and work on slow connections
- Updated libraries

**Fixed**
- Cancelling a launch that was waiting for another one could block every launch after it
- A frame rate limit that could not be applied is reported
- Kryostrap could keep the downloaded installer in use

## 0.9.1, 20 December 2026

- Kryostrap offers new versions when it opens and installs them after confirmation
- Interrupted installations and updates recover by themselves
- Several launches at the same time no longer affect each other
- Stalled downloads end with a clear message

## 0.9.0, 20 December 2026

- First public beta
