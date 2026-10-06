# FAQs

## The game updated and mods stopped working. Are they broken?
After every update, the game needs to be patched to load mods again. Rerun `toggle_darktide_mods.bat`. If it still does not work, report your issue in the [Darktide Modders Discord](https://discord.gg/GFyCGNpJb8).

----
## I think a mod is crashing me! How do I find out which one is to blame?
1. Read the contents of the Crash Reporter window that appears after Darktide crashes
    1. See if it contains a line that looks like:
   ```
   scripts/mods/FailLevelCommand/FailLevelCommand.lua:16: [...]
   ```
    2. Take note of the third component (`FailLevelCommand`) as it is the internal name of a mod related to the crash
    3. Try disabling that mod and see if the issue persists
    4. If it persists or you could not find the line in Step 1.a, either continue to Step 2 or skip to the bottom of this section to ask for help
2. Open the console log of the crash with a text editor 
    - Notepad is a text editor, for example
    - [See below for how to find this file](#where-can-I-find-the-game-logs)
3. Search for `<<Lua Stack>>`. You should see a section near the bottom like:
   ```
   <<Lua Stack>> [1] [...] scripts/mods/FailLevelCommand/FailLevelCommand.lua:16: [...]
     [2] [...] scripts/mods/MaybeAnotherCommand/MaybeAnotherCommand.lua:203: [...]
     [...]
   <</Lua Stack>>
   ```
    - This section is usually under a line starting with `<<Script Error>>` or `<<Lua Error>>`, which contains the error in the Crash Reporter window
    - This is the Lua Stack, which lists things that were happening right before the crash
         - Usually these are from mods, and you can find the internal name with the same method used in Step 1.ii
         - It also contains functions from the original game, which you can ignore in most cases
    - Generally, one of these mods is the culprit, and it's typically the latest one (the mod at `[1]`, which in this case is `FailLevelCommand`)
4. Disable the mod from the top of that list and see if the issue persists
    1. If it persists, disable the other mods in the stack (`MaybeAnotherCommand`) and check again
    2. If it still persists, ask for help

If you have reached this point, then either the problem is more deeply rooted or another thing confused the game. In that case, report your issue in the [Darktide Modders Discord](https://discord.gg/GFyCGNpJb8). Send the relevant console log in the #mod-bugs channel. 

It helps if you include details on what you've tried to fix the crash and what was happening in-game when the crash occurred (opening a specific menu, using an ability, etc.).

----
## How do I report mod errors?
The error you see after a crash usually isn't enough to determine the cause. Thankfully, the game writes a detailed log of what went wrong, even when there is no crash report popup.

1. Open the location of the game logs in the File Explorer. [See below for how.](#where-can-I-find-the-game-logs)
2. Order the files by _Date modified_. You should find one that closely matches with the time of the crash, which is typically the most recently modified file.
3. Upload the game log somewhere (e.g. directly through Discord, [pastebin.com](https://pastebin.com), Dropbox, Google Drive, etc).
4. Send the log to the mod author, the [Darktide Modders Discord](https://discord.gg/GFyCGNpJb8) in the *#mod-bugs* channel, or the "Bugs" tab on the mod's Nexus page.

----
## Where can I find the game logs?
Console log location is different per platform.

Steam (Windows):
```
%AppData%/Fatshark/Darktide/console_logs/
```

Xbox / Windows Store:
```
%AppData%/Fatshark/MicrosoftStore/Darktide/console_logs/
```

Steam (Linux/Proton):
```
<SteamLibrary>/steamapps/compatdata/1361210/pfx/drive_c/users/steamuser/AppData/Roaming/Fatshark/Darktide/console_logs/
```

The logs are plain text files, so they can be opened with Notepad, easily uploaded, etc.

Note that a game log is generated every time the game is launched. The log's name will begin with `console-yyyy-mm-dd-hh.mm.ss-xxxxxxx.log`, where `yyyy-mm-dd-hh.mm.ss` is the UTC time and date of when the log was created. The `xxxxxxx` after the time and date is the GUID of the session; if the session ended in a crash, the GUID displayed in the crash popup will match the GUID in the console log's name.

----
## What is and where is the AppData folder?
The AppData folder is where Windows stores application settings. For Darktide, this folder contains game/mod settings, console logs, and more.

The path to this folder depends on your Windows username. For example, if your Windows username is `Hadron` it would be located at:

```
C:\Users\Hadron\AppData\Roaming\Fatshark\Darktide\
```

which is equivalent to `%AppData%\Fatshark\Darktide`.

Microsoft Store users can find it at: 

```
%AppData%\Fatshark\MicrosoftStore\Darktide\
```

Linux users, who run Darktide through Steam using Proton compatibility, can find it at: 

```
<SteamLibrary>/steamapps/compatdata/1361210/pfx/drive_c/users/steamuser/AppData/Roaming/Fatshark/Darktide/
```

Note that the AppData folder is _hidden_ by default, so it might not be visible in the File Explorer until you enable "Hidden items" in the File Explorer options.

### Quickly Accessing this location

1. Open Windows File Explorer
2. Select the address bar (shortcut: <kbd>Alt</kbd> + <kbd>D</kbd>)
3. Paste `%AppData%\Fatshark\Darktide` then press <kbd>Enter</kbd>

Alternatively, you can open the Windows Run dialogue (shortcut: <kbd>Windows</kbd> + <kbd>R</kbd>), then paste: `%AppData%\Fatshark\Darktide`, and press <kbd>Enter</kbd>.

----
## Where are mod settings stored?
Mod settings are stored within the `user_settings.config` file inside the Windows AppData folder: `%AppData%\Fatshark\Darktide\user_settings.config`. [See above for help locating the AppData folder.](#what-is-and-where-is-the-appdata-folder)

Search the file for `mods_settings` or the name of the mod you're looking for. Be careful when editing this file; errors will **reset the entire file to defaults!**

This file also contains options for the game's settings which are accessed through the Options menu, and this occasionally leads to users losing their mod settings whenever the file is wiped because of the game resetting its settings (typically during some major game updates). Because of this, common practice is to create a backup of this file every once in a while to preserve your mod settings.

----
## I've accidentally rebound my escape key to the mod menu key and now I can't access the mod menu
With DMF version 26.08.19 or newer, a stored binding containing only <kbd>Esc</kbd> is automatically reset to <kbd>F4</kbd> when DMF loads. No manual repair is needed.

For older DMF versions:

1. Go to `%AppData%\Fatshark\Darktide\` ([see above for help locating this folder](#what-is-and-where-is-the-appdata-folder))
2. Open the file named `user_settings.config`, using any text editor (such as Notepad)
3. Find the pictured section, and set the assigned hotkey back to f4

![image](https://github.com/Darktide-Mod-Framework/Darktide-Mod-Framework/assets/2107/639617e2-a90b-450a-9b55-6abcf9a2dffc)
 
----
## My game keeps lagging with a message that says "Mods reloaded."
This happens when the mod reload shortcut is triggered while "Developer Mode" is enabled in the DMF options. The default shortcut is <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd>. There are two ways of dealing with this.

### Disabling Developer Mode
This is the simplest way, but may not work because certain mods require this setting to be enabled. One such mod is [DarktideLocalServer](https://www.nexusmods.com/warhammer40kdarktide/mods/211).
1. Open the pause menu (pressing <kbd>Esc</kbd>)
2. Select "Mod Options"
3. Select "Darktide Mod Framework" in the list on the left
4. Set "Developer Mode" to "Disabled"

### Changing the reload keybind
With DMF version 26.08.19 or newer, change or clear the **Reload Mods** keybind under **Developer Mode** in the Darktide Mod Framework options.

For older DMF versions, manually edit Darktide Mod Loader to change the keybind:
1. Open `<Darktide_game_folder>/mods/base/mod_manager.lua` using any text editor, such as Notepad
2. Find the line `local BUTTON_INDEX_R = Keyboard.button_index("r")`
3. Change the `"r"` to another key 
    - E.g. `"p"` to change the combination to <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>
    - Which would result in: `local BUTTON_INDEX_R = Keyboard.button_index("p")`

You can change the other keys and amount of keys needed, but this FAQ will not cover that.

Since this is an edit to DML, these changes will be lost whenever you install a new version of DML.

For users who use Auto Mod Loading and Ordering ([AML](https://www.nexusmods.com/warhammer40kdarktide/mods/246)), keep in mind that it overwrites this file in DML.

----

## My Vortex is having issues linking to my mods
<sup>(credit Ashax)</sup>

When DML is installed through Vortex, the `toggle_darktide_mods.bat` can fail to run, when directly clicked on in the File Explorer (os error 2).

First, make sure that your Vortex has the latest version of the [Darktide Vortex Extension](https://www.nexusmods.com/site/mods/684). Older versions are known to have issues with DML, and Vortex does not update the extension until you prompt it to.

With that updated, there are options for the next step.

### Running the "Patch Mods" tool in Vortex
The simplest solution is to use the built-in Darktide Mod Patcher button in Vortex. Look for the Darktide logo at the bottom left corner, above the "Play Button".

Click the button labelled 4. This will toggle mods for Darktide (enabled/disabled).

<img width="959" height="514" alt="Vortex GUI with labelled steps for finding, pinning, then using the patch mods tool" src="https://github.com/user-attachments/assets/52b9d8ae-a560-46c4-849d-d5b3c8e834a4" />

If you do not see this button, you can find it by going into the Vortex tools section. See 1-3 in the image, with corresponding information below.

1. In the left-most side bar, click this to make sure that you are currently managing Darktide with Vortex.
2. In the next side bar, click _Tools_ to show the available tools. This may also be found by scrolling down on the _Dashboard_.
3. In the list of tools, check if the Darktide Mod Patcher tool is pinned by looking at the icon in this box. The icon shows what will happen if you click on it, so if the icon is a crossed out pin, that means the tool is already pinned and will appear at box 4 whenever managing Darktide.

### Using Hardlink Deployment
If there are still issues, check whether the file type of `toggle_darktide_mods.bat` in the Game Folder is `Windows Batch File` or `.symlink`.

If it is `Windows Batch File`, try to reinstall `Darktide Mod Loader` with Vortex (and probably all your other mods too). See step 4 onwards below.

If it is `.symlink`, it's likely Vortex's **Symlink Deployment** setting having issue Darktide Mod Loader. Specifically, the `toggle_darktide_mods.bat` has an issue when ran as a symlink from another folder; use **Hardlink Deployment** instead.
To do so:
1. In **Vortex**, go to the **Settings menu** and open the _Mods_ tab.
2. Set the path for the mod staging folder to an *empty folder* in the *same Drive* as where **Darktide** is installed (e.g. if Darktide is installed in E: drive, the _mod staging folder_ has to be in the E: drive too).
3. Change deployment method to **Hardlink Deployment**.
4. In Vortex, go to the **Mods menu** (which lists the game's mods; not to be confused with the _Mods_ tab in the _Settings Menu_)
5. Select all (<kbd>Ctrl</kbd> + <kbd>A</kbd>) mods or Block select (<kbd>Shift</kbd> + <kbd>Click</kbd>) only the mods you use.
6. Click _Reinstall_ at the bottom.

P.S. if Vortex has the mod archives, it shouldn't ask you to redownload them

----
## Do all mods need updates after the game receives a patch?
No, game updates do not break every single mod as a whole. Updates only break mods when the specific code changes are relevant to some function of that mod (or one of that mod's dependencies) in a way that breaks compatibility. This means:
1. If a mod hasn't been updated for years, it's possible that it can still be completely functional
2. When game update changes code related to a mod's function, the mod *does not always* break
3. When a dependency breaks, mods which rely on it *do not always* break

Point #3 is particularly relevant for DML and DMF. When either of those break, no mods will work until DML/DMF are updated; however, once DML/DMF is updated, the rest of the mods will be fine (besides the individual issues from mods which of themselves have broken, unrelated to the issues from DML/DMF).

If all your mods are disabled after an update, see [the first FAQ](#the-game-updated-and-mods-stopped-working-are-they-broken).
