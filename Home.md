## Disclaimer:
You are strongly discouraged from using any modding tools in your actual online Steam installation as to prevent unlocking achievements, corrupting your savefile and cheating in the leaderboards. You should make a copy of your game somewhere else and install Mr. Goldbergs Steam Emulator in the game directory. (TL;DR: Copy the steam_api64.dll from the zip to the offline game directory and create steam_appid.txt with the text 418530 in it.) Also block the modded installation in your firewall. If you break anything using this tool you get to keep both pieces. Do not report modding related bugs to Blitworks.


# How to use Modlunky 2

## Creating a backup of the `Spel2.exe` and `savegame.sav`


* Head to your Spelunky 2 game folder, for me that's in ```C:\Program Files (x86)\Steam\SteamApps\common\Spelunky 2```

**Note:** *You can also find your Spelunky 2 folder by right clicking on ```Spelunky 2``` in the Steam client and then heading to ```Manage > Browse Local Files```*

* Now copy the file ```Spel2.exe``` and `savegame.sav` and paste it in a new folder or somewhere safe on your desktop

## How to verify the game files

This is just so if anything goes wrong have a copy of the clean .exe file. You can also restore the original .exe by  using the steps below

* Right Click on ```Spelunky 2``` in the Steam client
* Click on ```Properties```
* Click on the ```Local Files```
* Click on```Verify Integrity of Game Files```

## Downloading Modlunky 2

* Head to [Modlunky Releases](http:/https://github.com/spelunky-fyi/modlunky2/releases/ "Modlunky Releases")
* Click on the ```modlunky2.exe``` to download it

Note: *It may pop with a warning that the file can harm your computer. The file is fine to use and you can just select ```keep``` if using Google Chrome*
* Copy the ```modlunky2.exe``` you just downloaded to the Spelunky 2 folder

## Extracting with Modlunky 2

**Note:** *This must be done each time Spelunky 2 is updated as to not cause any issues or errors when repacking.*

* Head to your Spelunky 2 folder where you have just copied `modlunky2.exe`
* Double click on ```modlunky2.exe``` and wait for the window to pop up
* Select the `Extract Assets` tab and click on `Spel2.exe`
* Hit the `Extract` button at the bottom of the window
* The other window `Modlunky2 Console` will display the message "Extraction complete!" when done

**Note:** *Do not edit these files directly. Always copy them elsewhere BEFORE edit them. (See "Editing files for repacking" below)*

**File location info**
* Images are in ```Mods/Extracted/Data/Textures/```
* Level files are in ```Mods/Extracted/Data/Levels```
* String files are in ```Mods/Extracted```

## Editing files for repacking

* Make a custom folder and copy the file you want to edit to that custom folder

**Note:** *Do not edit files in the `Extracted` folder directly. Always copy them elsewhere BEFORE edit them. *
* There are many free image editing programs you can use such as: [GIMP](https://www.gimp.org/), [Paint.net](https://www.getpaint.net/), [Pixlr](https://pixlr.com/) or for a paid option you can use [Adobe Photoshop](https://www.adobe.com/uk/products/photoshop.html)
* For text editing there are also many free programs to use such as: Notepad (comes with Windows anyway), [Notepad++](https://notepad-plus-plus.org/downloads/), [Atom](https://atom.io/)
*Save the edited file in the custom folder you created earlier

## Repacking with Modlunky 2

Note: You MUST put the files you edited in ```Mods/Overrides/``` or `Mods/Packs/` otherwise errors will occur.

* Copy/place the file you edited into ```Mods/Overrides/```

**Note:** *You can also make a folder in the `Mods/Packs/` folder with the name of your mod which helps with installing single or multiple mods*
* Head to your Spelunky 2 folder 

**Note:** *You can find your Spelunky 2 folder by right clicking on ```Spelunky 2``` in the Steam client and then heading to ```Manage > Browse Local Files```*
* Double click on `modlunky2.exe` to open it
* Select the `Pack Assets` tab
* If you have multiple folders in the `Mods/Packs/` folder it may look like [this](https://i.imgur.com/8AOtenr.png)

**Note:** *If you just have a single file and don't wish to put it in a named folder, you can put it in `Mods/Overrides/`*
* You can click on one or more of the folders which contain your mods.

(Using [this preview image](https://i.imgur.com/8AOtenr.png)) For example if I wanted to install just the `Max 404` mod I can click on that to select it. However if I wanted the `Companion Cube Push Block` mod as well, I can click on it to select it as well.

*This way you can select which mods you wish to repack or not*
* Then hit the pack button which will then repack your files/mods into the game
* The other window `Modlunky2 Console` will display the message "Repacking complete!" when done

You can now enjoy your modded game simply by starting it through Steam!

