# Changelog

Every public version of Kryostrap, newest first. The versions before v1.0.0.0 are beta releases. The [releases page](https://github.com/Snowing-sudo/Kryostrap-releases/releases) has each file with its SHA-256.

## What the numbers mean

A version always has four numbers, for example v2.3.1.5. The v stands for version.

| Number | Name | Goes up when | Example |
|---|---|---|---|
| First (**2**.3.1.5) | Major release | there are significant changes, or old settings no longer fit | v2.3.1.5 → v3.0.0.0 |
| Second (2.**3**.1.5) | Minor release | new features are added, and everything from before still works | v2.3.1.5 → v2.4.0.0 |
| Third (2.3.**1**.5) | Patch | bugs are fixed, and nothing new is added | v2.3.1.5 → v2.3.2.0 |
| Fourth (2.3.1.**5**) | Revision | something small is adjusted, such as a text or a picture | v2.3.1.5 → v2.3.1.6 |

When a number goes up, the ones behind it start again at 0.

### The old versions have new numbers

Until now the numbers did not follow this table. On 24 December 2026 every old version got the number it should have had, oldest first:

| Was | Is now | Why |
|---|---|---|
| 0.9.0 | **v0.9.0.0** | The first public beta |
| 0.9.1 | **v0.10.0.0** | New: Kryostrap updates itself |
| 0.9.2 | **v0.11.0.0** | New: Check for problems |
| 0.9.3 | **v0.11.1.0** | Only fixes |
| 0.9.4 | **v0.12.0.0** | New: Account Manager |
| 0.9.5 | **v0.13.0.0** | New: all windows in one place, two themes |
| 0.9.6 | **v0.13.1.0** | Only fixes |
| 0.9.7 | **v0.14.0.0** | New: Restart returns to the game a window was in |
| 0.10.0 | **v0.15.0.0** | New: private servers, streamer mode, a light theme |
| 0.11.0 | **v0.16.0.0** | New: Privacy page, Overview, notices for lost games |
| 0.12.0 | **v0.17.0.0** | New: Macro page, night report, guide |

Nothing else about them changed. The files, their addresses and the number inside the program stay as they were released, so Kryostrap v0.17.0.0 still calls itself 0.12.0.

## v1.4.0.0, 29 December 2026

Kryostrap v1.4.0.0 has a new look and presets that anybody can use. Nothing was removed, and your settings, flags, profiles and saved accounts are kept.

### A new look

- **One window.** Kryostrap opens straight into Home, with one big Play button. The small menu before it is gone, and everything it had is on Home or in the menu on the left
- **One screen to install.** Folder and shortcuts are under More options
- New colours for Classic, a new loading window, and a short tour for whoever wants it

### Presets

At the top of the Fast Flags page. You see every change before it happens, and one click takes it back.

- **Full boost:** the next three together
- **More FPS:** the lowest graphics, for slower PCs
- **Less delay:** a higher frame rate limit and exclusive fullscreen with Alt+Enter
- **Steadier ping:** fewer lag spikes on Wi-Fi. With a cable it changes little, and no program can bring a server closer
- **Best looks:** sharp textures and smooth edges, for strong PCs
- **Several windows:** more than one account at the same time. Experimental
- **Roblox standard:** turns every preset off

Presets only use Fast Flags that Roblox accepts. Kryostrap changes nothing in the running game. The 71 switches, the 10 packs and the editor are still on the same page.

### Fixed

- About could fall behind the settings and block them, which looked like a freeze
- Kryostrap could get stuck when the window behind a question closed, for example the loading window
- "Many windows at once" can still be undone after a restart, and it no longer gets in the way of other settings
- A preset is never saved without its way back
- The search finds the presets too
- If the window ever stops answering, the log says so

SHA-256 of `Kryostrap.exe`: `68da0fa05c638174b10126c599b4c2837fbc922e8a33e734d64b8c53d2efbe44`

## v1.3.2.0, 29 December 2026

Kryostrap v1.3.2.0 makes the themes open at once and fixes about 40 faults, most of them small. Nothing was removed, and your settings, flags, profiles and saved accounts are kept.

### Themes

- **Appearance opens without a pause.** The small pictures of all themes come with the page. Before, each one was made from the full scene while you waited
- Choosing a theme no longer stops the window. The scene is read in the background and fades in
- A message no longer puts the whole theme on again, so it opens a little sooner

### Fixed

**Fast Flags**
- Loading a pack or a profile first says how many of your flags it switches off, and names those first
- A Roblox version you picked yourself no longer brings the Fast Flags of its folder along
- The search among the ready-made settings waits until you stop typing, and sorting by area no longer makes the window stand still
- One damaged character in a flag or settings file could keep Kryostrap from starting. Now it costs that one entry

**Accounts**
- After you removed an account, Roblox could still be started once more when its window closed late
- A restart that could not be done switched off the automatic restart of that account
- Signing in could show the account name although Streamer mode was on
- The frame rate limit of your own Roblox settings could get lost when one window closed while the next one started

**Privacy**
- Deleting your data also works when Windows cannot open the saved accounts or a folder, and says what is left
- The log no longer contains account names from questions, and exported settings hide your own folders
- Your game could stay visible in Discord when you switched that off at the wrong moment

**Everything else**
- "No frame rate limit" was not kept on PCs with some regions, for example Swedish or Arabic
- Forget on Home asks first when playing times would go too
- Game history shows one line for each game, and Rejoin leads to the last server
- A damaged Roblox download that was read-only is downloaded again
- Escape closes the game history and About

SHA-256 of `Kryostrap.exe`: `e5aa82d614cbb657fa431d89ff8e19ad7169aa0c638e23366a046b2d47dcb1ab`

## v1.3.1.0, 28 December 2026

Kryostrap v1.3.1.0 fixes four faults that one more search found. Nothing else changes, and your settings, flags, profiles and saved accounts are kept.

### Fixed

- **Turkish PCs:** Kryostrap's own log could still contain the number of your Roblox account. It is hidden there now, as on every other PC. The log stays on your PC unless you share it
- **Arabic and Persian PCs:** a damaged date in a saved file could close Kryostrap when you opened the Games page
- A damaged or manipulated theme file (.zip) could close Kryostrap. It is refused with a message now
- Kryostrap opens Explorer and the other parts of Windows it needs from the Windows folder only. A file with the same name beside Kryostrap, for example in Downloads, could have been started instead

SHA-256 of `Kryostrap.exe`: `40faaf1f84e862d914ab274ff560bee9c5e5da9ec6f6b2a70385f192a1b8f741`

## v1.3.0.0, 28 December 2026

Kryostrap v1.3.0.0 is about Fast Flags: every flag Roblox publishes, ready-made switches, and a list of its own for Roblox Studio. Roblox also starts sooner. Your settings, flags, profiles and saved accounts are kept.

### New

**Fast Flags**
- **Kryostrap's switches:** 71 ready-made settings and 10 packs in a window of their own, with a search and one step back. What Roblox accepts in a game is at the top, and every setting says what Roblox does with it
- **Every flag Roblox publishes:** about 30,000 for the Player and Studio, with the value Roblox sets. They come from Roblox itself, and only when you ask for them
- **Studio can have its own list.** Kryostrap remembers what it wrote for Studio, so it can put earlier values back and leaves your own changes alone
- **Areas, filters, stars and sorting.** All flags that are shown can be switched, starred, removed or reset at once
- **Undo and redo** for the last 50 changes, separately for the Player and Studio
- **Backups** before an import, a profile or a removal. The last five are in the list of profiles
- **Flags for some places only:** a new flag can be limited to places or data centers by their IDs. This is meant for Studio, the Player ignores it

**Activity**
- **Idle reminder:** a notice before Roblox ends a game nobody has touched for 20 minutes, for every open window. It presses nothing for you. Off until you turn it on
- **Keep the PC awake** while Roblox is open. Off until you turn it on

**Updates and languages**
- **Check for updates** on the General page, with progress and what is new
- The new texts are available in 34 more languages. A program translated them, so corrections are welcome

### Improved

- **Roblox starts sooner.** When there is nothing to download, Kryostrap no longer asks the download servers first. On a network that blocks them, this wait was several seconds
- When Roblox's first address stays silent, the second one is asked after 3 seconds instead of 15
- A flag on Roblox's list is called "Accepted" instead of "Works", because what it does in a game cannot be seen from outside
- Flags that get in each other's way, or have a value Roblox does not know, say so
- An import names the entries it could not take, and also takes profiles and backups
- A profile is only replaced after a question
- An update of Kryostrap is only opened if the file really is the version it says it is. Downloads that break off are tried again
- If an update is cut off, for example by a power failure, the installed version comes back

### Fixed

- Trouble with a custom font could keep your Fast Flags from reaching Roblox
- The macro could start again in the middle of a game after a background update of Roblox, although you had stopped it
- After a pinned Roblox version was cleared, it could start once more
- Removing an account while its game was just being opened again ended the sign-in of that game
- A comment or a comma too many in a flag file edited by hand no longer costs the other flags
- Uninstalling goes on when the flag file of Studio is damaged, and says which file still has flags

### Good to know

- **Roblox decides which Fast Flags work in a game**, and it accepts very few. The others are ignored by the Player, and Kryostrap says so for each one. Studio takes them all
- Kryostrap has a new [licence](https://github.com/Snowing-sudo/Kryostrap-releases/blob/main/LICENSE). It stays free to use, but its own code, design and themes may not be copied or passed on under another name. Parts made by others keep their licences
- Roblox does not permit several windows at once and may act against accounts that use them. The Account Manager and multi-instance stay experimental and off by default
- Many games treat macros as cheating and can ban an account for one. The macro stays off until you switch it on
- The file is not signed yet, so Windows may show a notice

## v1.2.0.0, 27 December 2026

Kryostrap v1.2.0.0 is much simpler to use. The windows are arranged anew, so that what most people need comes first and everything else is one click away. No setting was removed. The whole source was also searched for faults, from the first start to uninstalling, and more than a hundred are fixed. Your settings and saved accounts are kept.

### New

**A simpler design**
- **Home** has one large button that starts Roblox, and below it the two setups that take one click
- **The menu** shows six pages: Home, Games, Performance, Appearance, Privacy and General. Launch, Fast Flags, Mods, Activity, Shortcuts, Executor, Macro and Experimental are now under **More tools**
- **Every page** starts with the settings most people need. The others are under **More options**, and longer explanations open with the small **i** beside a setting
- **Saving:** the bar at the bottom appears when you change something. It can save, save and play, or undo
- **Search** finds every setting, also the ones that are folded away, and opens the right place. It no longer minds a hyphen, so "wifi" finds Wi-Fi
- Warnings stay where they were: what can cost you an account, and what leaves your PC, is still said before you switch it on
- The installer, the start menu, the Account Manager, the messages and About follow the same design
- An empty page says what is missing and which button to press

**Easier for everyone**
- Enter and Escape work in every message. Escape always gives the answer that changes nothing
- The Tab key and screen readers reach every control by its name, and skip what is folded away. A screen reader also says what pressing a button led to
- Windows in Arabic and Hebrew are arranged from right to left throughout
- Buttons that were always English use the translations that exist, in 29 languages

### Fixed

**Starting Roblox**
- With several windows allowed, a second Roblox window that was started without a game link closed at once
- **Repair** did nothing while a Roblox version was picked by hand
- A start could wait behind a background update that had only just begun
- A Roblox update that was finished could be reported as failed because of WebView2, a part of Windows
- Closing a loading window of your own did not cancel the start
- "No" to the question whether to go on continued anyway

**Account Manager**
- After an evening without internet, accounts were not opened again for the rest of the night
- A restart left an account closed when Roblox took long to close
- Start did nothing when a wrong number was hidden in the closed settings. It says so now
- Kryostrap lets go of every running game sooner, also when Windows refuses to answer, so that it never disturbs Roblox
- Old warnings stayed after everything worked again
- With more than 100 accounts, some pictures were missing
- Nobody could sign in while the clock of the PC was minutes ahead
- Clearing the box for the game did not clear the game

**Macro**
- It pressed the wrong button when Windows swaps the mouse buttons for the left hand
- **Reset** also turned off two switches that it did not name
- The page could show a setting that was never saved
- The macro of a copy that is not installed did not start while a newer version was on offer

**Settings**
- **Undo** for the two setups on Home was gone after Play or after closing the window, and it took back what you had changed since then
- A setup also saved changes you had made on other pages. It tells you before
- Closing the window while files were copied or deleted stopped that halfway. It asks first now
- Roblox links could stay with Kryostrap although saving had failed
- A long list of flags or a long error pushed the buttons off the screen
- A value you were still typing was lost when you closed the window from the taskbar
- Undo under **Changed settings** could replace a newer choice of yours
- A flag or a list with a mistake threw away everything you had typed
- A link that Windows cannot open, or a shortcut it will not delete, closed the whole window
- Opening the settings a second time did nothing after the language was changed
- Home called Fast Flags ignored that Roblox does accept
- Looking at Appearance could choose a loading window by itself
- Text over a moving theme was slightly blurred at 125 and 150%
- From the 51st game on, the Games page showed no pictures
- The window forgot that it was maximized, and could open outside the screen
- The installer waits five seconds at most for its search for updates, no longer 30

**Mods, shortcuts and language**
- Removing a mod could delete a file of Roblox. The original comes back now
- A mod copied by a cancelled start stayed after you removed it
- Saving an emoji style that was already in place removed it
- A full disk could leave half a font, or cost you the one you had
- A damaged font file stopped every start of Roblox
- An import that breaks off takes its files back
- A desktop shortcut that points nowhere is replaced, and one made in another language is found
- Windows in Chinese, Mexican Spanish or European Portuguese got English although a translation exists

**Activity and Discord**
- The game history showed only an error without names and pictures
- Rejoin was offered for servers that nobody can return to
- Discord showed no game when the internet was away at the start
- Steady ping on Wi-Fi stopped working after the Wi-Fi service of Windows was restarted
- The executor page asked every 15 seconds although its window was minimized. It rests now

**Privacy and uninstalling**
- Signing in again, or giving up a sign-in, now ends the old one at Roblox too
- After **Delete personal data**, the time of a contact could appear again
- Copied error details could contain the code of a private server, and the file for problem reports your games and playing times
- Error windows showed the name of your Windows user in streamer mode
- The log could keep the number of your account when Roblox changes the form of its own log
- The uninstaller says before that saved accounts are deleted, and removes its last logs and unfinished files as well
- A quiet uninstall closed a running game without asking. It never does that now

### Good to know

- If you are looking for a page, open **More tools** or type its name in the search. Links and shortcuts still lead to the right place
- Roblox does not permit several windows at once and may act against accounts that use them. The Account Manager and multi-instance stay experimental and off by default
- Many games treat macros as cheating and can ban an account for one. The macro stays off until you switch it on
- The file is not signed yet, so Windows may show a notice
- New texts are available in English first

## v1.1.0.0, 25 December 2026

Kryostrap v1.1.0.0 brings a second speed for the macro, made for mid range PCs, moving themes that are drawn again, a much faster executor check and a smaller program. The whole source was searched for faults again. Your settings and saved accounts are kept.

### New

**Macro: High end and Mid range**
- The Macro page has two speeds to choose from. **High end** is the macro as it was, unchanged, and stays selected
- **Mid range** works in exactly the same way at 60% of the speed: 630 keys and 432 clicks a second, and up to 960 keys at the start. It is made for a Ryzen 5 5600X with an RTX 2060 and a 144 Hz screen. A speed that is too high for the PC costs frames and makes the game react later
- The macro stays off until you switch it on. Many games treat macros as cheating and can ban an account for one, so check the rules of your game first

### Improved

**A smaller program**
- `Kryostrap.exe` is 11.1 MB instead of 14.0 MB. Texts, icons, fonts and controls that nobody ever saw are left out, and one library is replaced by a few lines of code
- It has less to read at every start, which helps most on a slow PC
- On a PC that cannot draw the moving themes, nothing of them is loaded any more, and the report about your accounts rests while its window is minimized

**The moving themes are drawn again**
- **Black Hole** is made new: darker, like space really is, with a fine ring of glowing gas, the light behind it bent around the shadow, and streams of gas that circle faster the closer they are
- All other moving themes have more detail, better light and calmer, more natural movement. In Tokyo Night you can look into the shops, Skyline runs to the horizon, Winter has sharp mountains, curtains and footprints in the snow, Lava flows between real banks, and the boats in Lagoon and Moonlit Sea are built anew
- Every scene still repeats without a visible jump

**The executor check answers at once**
- Refresh asks weao.xyz and Roblox at the same moment and shows the answer right away, usually in less than a second. Before, it asked weao.xyz several times one after another, which could take many seconds
- While the page is open, it checks every 15 seconds instead of once a minute, and shows the time of the last check to the second
- "Updated" is only shown when weao.xyz and Roblox agree on the version that is live. If one of them does not answer, the page says so and does not guess
- When nobody answers, the last result stays, clearly marked as old

**Roblox starts sooner**
- The search for a new version of Kryostrap no longer holds up the launch. Both happen at the same time
- A launch no longer waits for an update of Roblox that is loading in the background
- A message that nobody has read yet no longer holds up the next launch

### Fixed

**Fast Flags**
- When you scrolled quickly, switches that are on looked off for a moment and then slid back. They now look right from the first moment. Your settings were never changed by this
- The page did not show it when flags were switched on or off on another page
- The search box swallowed the space between two words
- A profile that names the same flag as on and as off is now applied the way its preview shows it

**Starting Roblox**
- When Kryostrap could not prepare for several windows, Roblox closed the window that was already open without a warning. Kryostrap asks first now
- In quiet mode, an update of Roblox could close an open game without asking
- Starting Studio could cancel the repair of a damaged Roblox Player
- After a crash of Roblox, the next game was not followed until the message about the crash was closed
- Removing a mod that replaced a file next to the Roblox program deleted that file instead of bringing the original back

**Settings and privacy**
- A value you were still typing was lost when you closed the window
- "Undo" for many windows on the Performance page was gone after a visit to another page
- Cleaning up downloads could delete files that a running update of Roblox still needed
- When Kryostrap was installed into a folder that already had a folder named Downloads, cleaning up deleted everything in there. Now it only touches files that are its own
- An update of Kryostrap that finished loading while Roblox was starting stopped that start, and changes that were not saved yet were lost. It waits for the next time now
- Changes you chose not to keep could come back when another program was using the settings file at that moment
- The Executor page could show old values after they were changed on another page
- Settings could not be opened again while Roblox was still installing after Play
- The Discord switches only worked from the next game on. They now work within seconds
- The number of your Roblox account could appear in the log. It is hidden now
- A picture in the Discord status never appeared when a game changed its text every second
- The icon of an old message could stay next to the clock until the mouse touched it

**Uninstalling**
- The program file stayed behind when the last message was left open for more than five seconds
- Uninstalling and starting Roblox at the same moment could get in each other's way
- Files of other programs with almost the same name in the same folder could be removed as well

### Removed

- The themes Night Race and Desert Night. If you used one of them, you now see Classic, or Light when Windows uses light colors
- "System default" in the list of themes, because it looked the same as Classic. If you never chose a theme, nothing changes for you

## v1.0.0.0, 24 December 2026

The first full release. The beta is over.

### Added

**Games page**
- **What is popular:** the public charts of Roblox inside Kryostrap: Trending, Most played now, Top earning, and Up and coming. Each game shows its players, its genre, how many people like it, and a Play button
- **Your playing time:** how long you have played each of your games. It is counted on your PC, stays on your PC, and can be deleted at any time
- Both are off until you turn them on. The charts are only asked for while the page is open, and a list that arrived is kept for ten minutes. Roblox is asked without your account or anything else about you
- When Roblox does not answer, the page says so and keeps the last list

**A short notice when you join a server**
- It shows the game, the city and country of the server, how far away it is, whether the server is public, private or reserved, and how long you have played the game
- When the server is far away, it says that the ping will be high. The distance decides most of the ping, so joining again can be worth it
- Off until you turn it on in Activity. Streamer mode hides it

**Steady ping on Wi-Fi**
- Windows can search for other networks while you play, which makes the ping jump. This switch on the Performance page pauses the search while Roblox is open
- It uses the function Windows has for this, changes nothing permanently, and is off until you turn it on. With a network cable it has no effect

**Fourteen new moving themes**, each one modeled in 3D for Kryostrap
- **Black Hole:** a bright disk of gas around a black hole, bent by its own gravity
- **Rainy Window:** drops run down the glass in front of blurred city lights
- **Skyline:** a city at night, with lit windows, cars in the streets and red lamps on the masts
- **Night Race:** racing cars under floodlights, with long trails of light
- **Koi Pond:** six koi swim their rounds over the stones and under the water lilies, seen from above
- **Sky Lanterns:** paper lanterns rise over a dark lake
- **Deep Sea:** glowing jellyfish in deep water
- **Night Pool:** a pool lit from below, with candles on the water
- **Fireflies:** a meadow with a swing at dusk
- **Above the Clouds:** a hot air balloon over the clouds at sunset
- **Orbit:** the night side of the Earth, shortly before sunrise
- **Desert Night:** a lit tent between dunes, with sand in the wind
- **Lava:** a volcano with flowing lava
- **Lagoon:** a wooden boat in clear, shallow water. This is the second bright moving theme

### Improved

**The nine moving themes from before are made new**
- Winter, Nord, Tokyo Night, Sakura Night, Moonlit Sea, Halloween, Dracula, Gruvbox Dark and Riviera are modeled and lit again from the start. None of the old pictures is left
- Every moving theme was reviewed on its own and in motion, and the ones with visible faults were rebuilt before this release

**Moving themes need far less of your PC**
- On the PC they were measured on, a moving theme now needs between 0.06 and 0.17 % of the processor and between 0.3 and 0.8 % of the graphics card, depending on the scene. In the version before it was 0.8 % and 3.1 %
- Text, buttons and cards in front of a moving theme are no longer drawn again for every picture. Only the scene itself is
- Kryostrap now decides itself when the next picture is due and matches it to your screen. The pictures come evenly, and Windows has only about a fifth of the messages to handle for it
- Calm scenes draw 15 or 20 pictures a second and lively ones 30, depending on how fast something moves in them
- A moving theme rests after two minutes without mouse or keyboard, while its window is not in front, on battery, and when Windows animations are off. It then needs nothing at all, and goes on at your next input

**Easier to read**
- Cards, menus and the bar at the bottom are more solid, so no picture shines through a text
- The buttons to minimize and close a window have a soft shade behind them in front of a scene
- Text without a card has a stronger color of its own in every theme
- The side of the menu stays calm in every scene: less snow, no bright lights

**Faster and smaller**
- The Appearance page opens at once and fills in the pictures of the themes afterwards
- The icon fonts only contain the icons Kryostrap uses, which saves 3.1 MB
- The program is about 0.7 MB smaller than the version before, although it has 14 more moving themes

### Fixed

- When the location of a server could not be found, an error message appeared in the middle of the game. Now the notice simply leaves the location out
- Moving themes stuttered slightly, because their pictures did not come at even intervals
- Moving themes kept drawing while nobody was at the PC
- Small text on a card could be hard to read in front of a bright part of a scene
- The Appearance page stood still for a moment before it opened
- "Rejoin" in the server history started Roblox directly and stayed connected to it, which Roblox's protection can end a game for. It now starts like every other launch, with your settings for several windows and frame rates
- "Rejoin" is no longer offered for private servers, where it could not work. Kryostrap does not keep their codes
- A damaged entry in the list of recent games or of your own programs could keep a page from opening. Only that entry is dropped now
- A custom launch window you wrote in the editor could be lost when the disk was full or the power failed while it was saved
- With a full disk, an error message could appear in the middle of a game, only because the list of recent games could not be saved. What Kryostrap writes down in the background is now quiet about it
- One click on Delete removed a custom launch window for good. Kryostrap asks first now
- A setting changed in one window could be lost when another window failed to save at the same moment
- The game activity stayed empty for a whole session when another program, such as an antivirus, held the Roblox log for a moment at the start
- Messages of a game for your Discord status could stop for a while after Windows corrected its clock
- The notice on joining a server still appeared after it was switched off while a game was running
- A click on that notice did nothing when another one had appeared shortly before
- "Delete personal data" could leave a copy behind when a saved file was damaged at that moment
- A damaged copy of the list of recent games could stay in the folder after uninstalling, and old logs of installations were never cleaned up

### Security

- Kryostrap only loads libraries that belong to Windows. Before, a harmful file with the name of a Windows library, placed in the same folder as Kryostrap.exe, for example in Downloads, could have run as part of it. No such case is known
- Every way into Kryostrap was attacked again for this release: links, saved files, themes, updates and answers from the internet, with tens of thousands of harmful inputs. The checks stay part of every build
- A custom launch window made by somebody else could make Windows open a color file on another computer. Such files are refused now
- A game could keep the processor busy with very long texts for your Discord status. They are cut short at once now
- None of the libraries Kryostrap uses has a known vulnerability

### Removed

- Five still themes: Kryostrap, Catppuccin Mocha, GitHub Dark, Binary and Linen. If you used one of them, you now see Classic, or Light when Windows uses light colors. All your other settings stay as they are. Classic, True Black and Light remain

## v0.17.0.0 (was 0.12.0), 24 December 2026

**New**
- Macro page: presses the keys you choose while a Roblox window is in front. Off by default. Many games treat macros as cheating and can ban an account for one, so check the rules of your game first
- Night report in the Account Manager: which accounts stayed in their games, and when and why the others did not
- Discord messages: Kryostrap writes to your own Discord server when an account loses its game. Off by default, set up in five steps, never with an account name
- Notes for each account, also found by the filter. Off by default
- The PC stays awake while a Roblox window is open. The screen can still turn off
- A notice when Windows waits for a restart that would close every game
- When Roblox itself reports a problem, Kryostrap tells you as you start a game
- A short guide through every page after the first installation. It can be skipped, and General starts it again

**Improved**
- With the processor at its limit, the next account waits up to 30 seconds longer, so the open games keep running smoothly
- The Privacy page lists the new connections, each with a switch, and Delete personal data covers the new data
- An account that is kicked for being idle, or that joins a game on another device, is noticed again. Roblox writes this differently now, and Kryostrap took it for leaving
- The Performance page undoes "Fill in" completely, also values you set yourself on the Fast Flags page
- Streamer mode stays on when the settings cannot be saved, and an account name no longer appears in Discord if you turn it on while a game loads
- The executor check stops as soon as you leave its page
- Home shows the right state of Roblox while you keep your own version of Roblox Studio
- Pictures, server location and notices always belong to the game you are in
- Fast Flags with negative numbers work with every Windows language
- Persian, Indonesian, Danish, Filipino and Hindi: leftover names and cut-off texts corrected
- A switch on the Privacy page counts at once, also for an Account Manager that is already open
- A custom launch window from somebody else cannot make Windows contact another computer any more, and importing one only takes its pictures, fonts and texts

## v0.16.0.0 (was 0.11.0), 23 December 2026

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

## v0.15.0.0 (was 0.10.0), 22 December 2026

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

## v0.14.0.0 (was 0.9.7), 21 December 2026

- Closed windows release all of their memory, for long sessions
- The Account Manager shows when a window is no longer in a game, and Restart returns to that game
- Launches no longer get stuck, start twice or get lost
- Restart and Stop all only affect the windows you confirmed
- Saved sign-ins are never overwritten when Windows cannot open them
- New Roblox packages are installed without an update of Kryostrap
- Roblox updates download 14 MB less
- Clean up includes old Roblox logs
- Clearer status labels, and the list keeps its scroll position

## v0.13.1.0 (was 0.9.6), 21 December 2026 (hotfix)

- Names, pictures and status work for windows opened outside Kryostrap
- The Account Manager opens quickly with very large Roblox logs
- Restart and Stop all ask before they end a game
- Shortcuts show the current logo after an update

## v0.13.0.0 (was 0.9.5), 21 December 2026

- Accounts, other Roblox windows, frame rates, Restart and Close in one place
- Running games are never closed or restarted automatically
- Windows no longer slows down Roblox windows in the background
- Auto-relaunch waits longer after each failure and stops after five
- New windows wait while the PC is low on memory
- Better contrast in every theme, and two new ones: True Black and Linen

## v0.12.0.0 (was 0.9.4), 20 December 2026

- Account Manager: several accounts, started one after another, with name, picture and status
- Auto-relaunch, memory guard and window arrangement
- Accounts are added with Roblox Quick Sign-In, so passwords are only entered on Roblox's own page
- Saved sign-ins are encrypted with Windows and removed when Kryostrap is uninstalled

## v0.11.1.0 (was 0.9.3), 20 December 2026

- Copied error details stay available after Kryostrap closes
- An update that cannot restart Kryostrap explains what to do
- Turning Roblox links back on includes Roblox Studio

## v0.11.0.0 (was 0.9.2), 20 December 2026

- Check for problems on the Home page
- Roblox links can stay with another launcher
- A canceled launch no longer blocks the next one
- Updates wait until the previous version is closed
- A frame rate limit that could not be applied is reported

## v0.10.0.0 (was 0.9.1), 20 December 2026

- Kryostrap offers new versions and installs them after you agree
- Interrupted installations and updates recover on their own
- Stalled downloads end with a clear message

## v0.9.0.0, 20 December 2026

- First public beta: frame rate limit up to 360 FPS, graphics settings, Fast Flag profiles, mods, six themes, nine moving backgrounds and experimental multi-instance
