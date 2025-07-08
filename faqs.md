# FAQs

## The game updated and mods stopped working. Are they broken?
After every update, the game needs to be patched to load mods again. Rerun `toggle_darktide_mods.bat`. If it still does not work, report your issue in the [Darktide Modders Discord](https://discord.gg/GFyCGNpJb8).

----
## I think a mod is crashing me! How do I find out which one is to blame?
1. Open the log of the crash with a text editor (Notepad will do). [See below for how.](#where-can-I-find-the-game-logs)
1. Search for `scripts/mods/`. You should get one or more matches like this near the end of the file:
   ```
   scripts/mods/FailLevelCommand/FailLevelCommand.lua:16: [...]
   ```
1. Take note of the third component (`FailLevelCommand`) as it is the internal name of a mod related to the crash.
1. Try disabling those mods and see if the issue persists.

If there are no matches, then either the problem is more deeply rooted or another thing confused the game. In that case, report your issue in the [Darktide Modders Discord](https://discord.gg/GFyCGNpJb8).

----
## How do I report mod errors?
The error you see after a crash usually isn't enough to determine the cause. Thankfully, the game writes a detailed log of what went wrong.

1. Open the location of the game logs in the File Explorer. [See below for how.](#where-can-I-find-the-game-logs)
1. Order the files by _Date modified_. You should find one that closely matches with the time of the crash.
1. Upload it somewhere (e.g. directly on Discord, [pastebin.com](https://pastebin.com), Dropbox, Google Drive, etc).
1. Send the log to the mod author, the [Darktide Modders Discord](https://discord.gg/GFyCGNpJb8), or the "Bugs" tab on the mod's Nexus page.

----
## What is and where is the AppData folder?
The AppData folder is where Windows stores application settings. For Darktide, this folder contains game/mod settings and logs.

The path to this folder depends on your Windows username. For example, if your Windows username is `Hadron` it would be located at:

```
C:\Users\Hadron\AppData\Roaming\Fatshark\Darktide\
```

Microsoft Store users can find it at: `%AppData%\Fatshark\MicrosoftStore\Darktide\`.

Linux users, who run Darktide through Steam using Proton compatibility, can find it at: `<Steam Library Path>/steamapps/compatdata/1361210/pfx/drive_c/users/steamuser/AppData/Roaming/Fatshark/Darktide/`.

Note that the AppData folder is _hidden_ by default, so it might not be visible in the File Explorer.

You can quickly access this location by 
1. Opening Windows File Explorer
2. Selecting the address bar (shortcut: <kbd>Alt</kbd> + <kbd>D</kbd>)
3. Pasting `%AppData%\Fatshark\Darktide` then pressing <kbd>Enter</kbd>

Alternatively, you can open the Windows Run dialogue (shortcut: <kbd>Windows</kbd> + <kbd>R</kbd>), then paste: `%AppData%\Fatshark\Darktide`, and press <kbd>Enter</kbd>.

----
## Where can I find the game logs?
Game logs (also called "console logs") are stored within the `console_logs` folder inside the Windows AppData folder: `%AppData%\Fatshark\Darktide\console_logs`. This folder may be in a different location for players such as those who own the Microsoft Store version of Darktide; see [above for help locating the AppData folder](#what-is-and-where-is-the-appdata-folder).

Game logs are text files, so they can be uploaded, opened with Notepad, etc. 

Note that a game log is generated every time the game is launched. 

The log's name will begin with `console-yyyy-mm-dd-hh.mm.ss-xxxxxxxxxx.log`, where `yyyy-mm-dd-hh.mm.ss` is the timestamp of when the log was created, based on UTC, Coordinated Universal Time. `yyyy-mm-dd` is the date (year-month-day), and `hh.mm.ss` is the time, using a 24-hour clock (hours.minutes.seconds).

----
## Where are mod settings stored?
Mod settings are stored within the `user_settings.config` file inside the Windows AppData folder: `%AppData%\Fatshark\Darktide\user_settings.config`. [See above for help locating the AppData folder.](#what-is-and-where-is-the-appdata-folder)

Search the file for `mods_settings` or the name of the mod you're looking for.

This file also contains options for the game's settings which are accessed through the Options menu, and this occasionally leads to users losing their mod settings when the file is wiped because the game resets its settings (typically during major patches). Because of this, common practice is to create a backup of this file every once in a while to preserve your mod settings.

----
## I've accidentally rebound my escape key to the mod menu key and now I can't access the mod menu
1. Go to `%AppData%\Fatshark\Darktide\` ([see above for help locating this folder](#what-is-and-where-is-the-appdata-folder))
2. Open the file named `user_settings.config`, using any text editor (such as Notepad)
3. Find the pictured section, and set the assigned hotkey back to f4

![image](https://github.com/Darktide-Mod-Framework/Darktide-Mod-Framework/assets/2107/639617e2-a90b-450a-9b55-6abcf9a2dffc)
 
