# Installing Mods

1. Download the Darktide Mod Loader (DML) from NexusMods: https://www.nexusmods.com/warhammer40kdarktide/mods/19 ([GitHub Mirror](https://github.com/Darktide-Mod-Framework/Darktide-Mod-Loader/releases))
2. Open `Darktide-Mod-Loader-xx-x-x-x.zip` and extract all the files into your game folder. e.g. `Steam\steamapps\common\Warhammer 40,000 DARKTIDE` ![](https://i.imgur.com/JkDI5vX.gif)
3. Go into your game folder and run the file `toggle_darktide_mods.bat`, which will patch the game to load mods![](https://i.imgur.com/q4dT61m.gif)
    - There is no confirmation, other than a command prompt window that quickly opens and closes
    - If it fails and you have already made sure that it's installed in the correct location, the alternative patcher can be used by going to the `tools` folder then running the `dtkit-patch.exe` executable file
4. Download the Darktide Mod Framework (DMF) from NexusMods: https://www.nexusmods.com/warhammer40kdarktide/mods/8
5. Open the `Darktide Mod Framework-x-xx-x-xx.zip` archive and extract all of its files into the `mods` folder in your game folder ![](https://i.imgur.com/fKh2B5j.gif)
6. Now you need to install the mods. It's not quite as automatic as the other steps. For each mod, you need to extract its folder into the `mods` folder and write its name into the `mod_load_order.txt` file.
    1. For example, download the PreviewCosmetics mod on NexusMods: https://www.nexusmods.com/warhammer40kdarktide/mods/12
    2. Open `PreviewCosmetics-xx-x-x-x.zip` and move the `PreviewCosmetics` folder into the same `mods` folder as you put `dmf`
    3. Make sure that the folder structure looks like the image below, with no subfolders between the `scripts` folder and the `<Mod Name>.mod` file (where \<Mod Name\> is the folder name, see the blue boxes in the mentioned image)
![modFolderStructure](https://github.com/user-attachments/assets/05f339f8-4f38-48a2-8cd0-522bb1e2e5ef)
       - Though this image uses the Scoreboard mod as a reference, the structure is the same as in the PreviewCosmetics mod, as well as the vast majority of mods
       - Your operating system may misidentify the `<Mod Name>.mod` file as a Movie Clip even though it's a text file. It doesn't matter what your OS thinks it is, as long as the .mod extension is present. If it's not, ensure that you have enabled viewing file extensions in your file explorer.
    4. In order for the mod to load, you must type the folder name (in this case `PreviewCosmetics`) into the `mod_load_order.txt` file located inside the `mods` folder
    5. Save the file
    6. Before you panic, check out the GIF below. Fortunately, it's not that difficult. ![](https://i.imgur.com/Zpf8OSh.gif)
    7. In summary, **every time you download a mod, drop it into the `mods` folder, and then type the folder name, exactly as it is, into the `mod_load_order.txt` file.**
    8. Here's another GIF, with a few other mods: ![](https://i.imgur.com/ykawFMG.gif)
7. Done! Check the new "Mod Options" inside Darktide, in the [ESC] menu. 

![The bottom section of the buttons available in the Darktide pause menu, with a red box around the Mod Options button](https://i.imgur.com/bfAxzNo.png)

## Additional notes
* If the steps above fail, check that your anti-virus does not have the files quarantined or blocked
* Notes for Microsoft Store or Xbox Game Pass players
    * The game files may be found in a folder similar to one of the following:
        * ![image](https://github.com/Darktide-Mod-Framework/Darktide-Mod-Framework/assets/2107/f85365ad-9210-4a14-bda2-2d76f0e2c584)
        * `C:\XboxGames\Warhammer 40,000 - Darktide\content`
    * A guide for Game Pass can be found [in this Reddit post](https://www.reddit.com/r/DarkTide/comments/13pxt0v/how_to_mod_in_gamepass/)
### Linux Installation
Linux users can follow the guide as is, except for step 3. The `toggle_darktide_mods.bat` and `dtkit-patch.exe` patch will not work as-is on Linux, as they are specifically made to run on Windows. Here are some alternative methods:
* Using [manshanko's precompiled Linux binary](https://github.com/manshanko/dtkit-patch/releases/latest). This repository is where the Windows `dtkit-patch.exe` file, which is included in DML, originates from.
    1. Download the `dtkit-patch-<version>-x86_64-unknown-linux-musl.tar.gz` archive and extract its contents into the Darktide game folder
    2. Make sure the file can be executed
        - Some file explorers allow you to right click the file --> select "Properties" --> select "Permissions" --> check the box for "Allow executing file as program"
        - Others may require use of the `chmod` command
    3. Open the terminal
    4. Set the Darktide game folder as the current working directory, by using the `cd` command
        - E.g. `cd "/mnt/data/SteamLibrary/steamapps/common/Warhammer 40,000 DARKTIDE"`
        - Exact location may vary
        - Ensure you have the destination address wrapped in quotes, if it contains spaces
    5. Run `./tools/dtkit-patch --patch bundle`

![A file explorer open to the Darktide game folder, with a terminal window on top showing the cd and dtkit-patch commands](https://i.imgur.com/ErKMIcr.png)
* Running the Windows `dtkit-patch.exe` through compatibility tools, such as Proton. One way of doing this is through Steam: 
    1. Add it to your library as a non-Steam game
    2. Right click it and go to "Properties..."
    3. Write `--toggle ../bundle` in the launch options
    4. Launch `dtkit-patch.exe` from your Steam library
This list is not comprehensive. There are multiple ways of toggling Darktide mods on Linux, but these are the most known to work reliably.