# How to use Modlunky 2

## Create a backup of the Spel2.exe

* Head to your Spelunky 2 game folder, for me that's in ```C:\Program Files (x86)\Steam\SteamApps\common\Spelunky 2```

Note: You can also find your Spelunky 2 folder by right clicking on ```Spelunky 2``` in the Steam client and then heading to ```Manage > Browse Local Files```
* Now copy the file ```Spel2.exe``` and paste it in a new folder or somewhere safe on your desktop

This is just so if anything goes wrong have a copy of the clean .exe file. You can also restore the original .exe by  right clicking on ```Spelunky 2``` in the Steam client and clicking on ```Properties``` then click on the ```Local Files``` tab and then clicking on ```Verify Integrity of Game Files```

## Downloading Modlunky 2

* Head to [Modlunky Releases](http:/https://github.com/spelunky-fyi/modlunky2/releases/ "Modlunky Releases")
* Click on the ```modlunky2.exe``` to download it

Note: It may pop with a warning that the file can harm your computer. The file is fine to use and you can just select ```keep``` if using Google Chrome

* Copy the ```modlunky2.exe``` you just downloaded to the Spelunky 2 folder

## Extracting with Modlunky 2

Note: This must be done each time Spelunky 2 is updated to not cause any issues or errors when repacking.

* Head to your Spelunky 2 folder where you have just copied the file to
* Double click on ```modlunky2.exe``` and wait for the window to pop up
* Copy the address in the window which should be ```http://127.0.0.1:8040/``` and open it in your browser to see the main Modlunky 2 page
Note: Keep this window open!
* Click on ```Asset Management (Extracting/Repacking)```
* Under ```Extract Assets``` select ```Spel2.exe``` and then you can hit the ```Extract``` button
* Wait for it to complete and then you'll see a new folder called ```Mods``` in your Spelunky 2 folder. You can close the window if you wish or keep it open for when you repack
* You can see the extracted files in ```Mods/Extracted```
* Images are in ```Mods/Extracted/Data/Textures/```
* Level files are in ```Mods/Extracted/Data/Levels```

## Editing files for repacking

Note: Never directly edit the files in ```Mods/Extracted/```. The best option would be to create a folder to put anything you want to edit, and place it in there before repacking.

For image editing there are many programs you can use such as ```GIMP``` or ```Paint.net``` or even ```Adobe Photoshop```

For text editing there are also many programs to use such as ```Notepad``` that comes with Windows anyway or can use ```Notepad++``` or any other text editor you wish to use.

## Repacking with Modlunky 2

Note: You MUST put the files you edited in ```Mods/Overrides``` otherwise errors will occur.

Such as if you edited a file from ```Mods/Extracted/Data/Textures/``` then you will place it in ```Mods/Overrides/Data/Textures/```

* Copy your edited file to the ```Overrides``` folder
* For images place it in ```Mods/Overrides/Data/Textures/```
* For level files place it in ```Mods/Overrides/Data/Levels/```
* For string files place it in ```Mods/Overrides/```

If you have left the window open from extracting the files you can skip this step
* Head to your Spelunky 2 folder
* Double click on ```modlunky2.exe``` and wait for the window to open
Note: Keep this window open!
* Copy the address in the window which should be ```http://127.0.0.1:8040/``` and open it in your browser to see the main Modlunky 2 page

You can now do the following
* Click on ```Asset Management (Extracting/Repacking)```
* Modlunky 2 will detect what files you have placed in the ```Overrides``` folder and display them under ```Repack Assets```
* Click on ```Repack``` to start the process
* Wait for the ```Repacking complete!``` message
* You can either leave the window running or close it
* Start the game and enjoy your edited game!
