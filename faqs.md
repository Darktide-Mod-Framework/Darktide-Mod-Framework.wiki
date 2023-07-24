# FAQs

## The game updated and mods stopped working. Is are they broken?
After every update the game needs patching to load mods again. Try rerunning `toggle_darktide_mods.bat`. If it continues not working report your issue in the [Darktide Modders Discord](https://discord.gg/GFyCGNpJb8).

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

1. Open the location of the logs in the File Explorer. [See below for how.](#where-can-I-find-the-game-logs)
1. Order the files by _Date modified_. You should find one that closely matches with the time of the crash.
1. Upload it somewhere (e.g. directly on Discord, [pastebin.com](https://pastebin.com), [send.firefox.com](https://send.firefox.com/), Dropbox, Google Drive, etc).
1. Send the log to the mod author, the [Darktide Modders Discord](https://discord.gg/GFyCGNpJb8), or the "Bugs" tab on the mods Nexus page.

----
## Where can I find the game logs?
Game logs are stored inside the Windows AppData folder: `%AppData%\Fatshark\Darktide\console_logs`. For example, if your Windows username is `Hadron` they would be located at:

```
C:\Users\Hadron\AppData\Roaming\Fatshark\Darktide\console_logs
```

Note that the AppData folder is _hidden_ by default, so it might not be visible in the File Explorer.

You can quickly access this location by opening a Windows File Explorer, selecting the address bar (shortcut: <kbd>Alt</kbd> + <kbd>D</kbd>) and pasting: `%AppData%\Fatshark\Darktide\console_logs`.

----
## I've accidentally rebound my escape key to the mod menu key and now I can't access the mod menu
Go to your user settings file at `%AppData%\Fatshark\Darktide\user_settings.config` and update the hotkey assigned back to f4
![image](https://github.com/Darktide-Mod-Framework/Darktide-Mod-Framework/assets/2107/639617e2-a90b-450a-9b55-6abcf9a2dffc)
 
