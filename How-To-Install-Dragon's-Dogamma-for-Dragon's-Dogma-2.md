![dogamma](https://github.com/user-attachments/assets/9654c516-db08-4da1-a922-bb653c4c54cc)


# **Preparation**

**0)** Create a folder likeso to get everything tightly organised, **Don't use a folder within your Downloads, Program Files, Desktop or One Drive Documents folders**: `C:\Dogamma\Mods`, `C:\Dogamma\Modmanager`

![image](https://github.com/user-attachments/assets/81ed7511-bd86-4ae3-aa4b-71054ce273e7)

____________

**1)** Get the modlist from Nexus mods by downloading each mod individually (automation will come later, if possible). It is recommended to store all the archives in a single folder, for instance `C:\Dogamma\Mods`, **DO NOT EXTRACT THE MODS**:
<https://docs.google.com/spreadsheets/d/1vFs5EXxG8DO3hHJ1-HMKkhpcYMaq551pe6m77ocgW3Y/edit?usp=sharing>

![image](https://github.com/user-attachments/assets/e6ae11fb-d8d5-4b0f-a407-50043e6703d8)

____________

**2)** Get Fluffy Mod Manager archive and store it in `C:\Dogamma\Modmanager` 
<https://fluffyquack.com/tools/modmanager.zip>

![image](https://github.com/user-attachments/assets/45b7f22c-1f2a-435d-9557-141a888fa2f0)

____________

**3)** Install Dragon's Dogma 2 (from Steam for instance). It should usually be in a folder such as `F:\SteamLibrary\steamapps\common\Dragons Dogma 2` or 
`C:\Program Files (x86)\Steam\steamapps\common\Dragons Dogma 2`. Remember this path as you will need it (keep the folder open probably).

![image](https://github.com/user-attachments/assets/e929f078-1742-4796-944f-3f6f298ce016)


____________

# **Installation**

**1)** Go to the `C:\Dogamma\Modmanager` folder and extract the `modmanager.zip` archive.

![image](https://github.com/user-attachments/assets/88c420dc-a120-48fc-a1cd-743e17559f4f)

____________


**2)** Double click on `Modmanager.exe`

![image](https://github.com/user-attachments/assets/6b749883-2ef1-45ed-ae25-ba25c968bca1)

____________


**3)** The modmanager tells you to choose a game, select `Dragon's Dogma 2` in the list.

![image](https://github.com/user-attachments/assets/84cbbb6f-8f1c-4be5-b00b-93c9289525bb)

____________

**4)** Then click on `Choose game folder` on the right (in red) and click on `Choose the game's executable`.

![image](https://github.com/user-attachments/assets/73ab5343-d524-448f-b21b-8583817769cb)

```
/!\ It is possible that the modmanager finds the game automatically, in which case you will not have to do this and should already have a DD2 background in the window. Go to step 6.
```

____________

**5)** Select the DD2.exe in your Dragon's Dogma 2 install folder, such as `F:\SteamLibrary\steamapps\common\Dragons Dogma 2` or `C:\Program Files (x86)\Steam\steamapps\common\Dragons Dogma 2`.

![image](https://github.com/user-attachments/assets/19ff9b4d-0c20-4ba7-85f2-42a2f7f9ba6b)

____________

**6)** In the modmanager window, click on `Modlist`.

![image](https://github.com/user-attachments/assets/491e4ae5-02d3-46b4-acea-ffb54dd7b30e)

____________

**7)** Open your `C:\Dogamma\Mods` folder. Select all mods archives and Drag and drop all of them to the mod manager window. 

![image](https://github.com/user-attachments/assets/15dc1042-bb02-4b0d-a60b-9e181b79e8df)

```
Alternatively if you don't like drag and dropping, go to the `C:\Dogamma\Modmanager\Games\DragonsDogma2\Mods` folder and copy all the downloaded mods in this folder. Then click on `Refresh mod list` in the modmanager window.
```

____________

**8)** In the modmanager window, tick all the mods (the squares should all be white).

![image](https://github.com/user-attachments/assets/05391f74-72ac-4008-92af-3fb6f9a076a3)

____________

**9)** In the modmanager window, click `Launch Game`. Dragon's Dogma 2 starts.

![image](https://github.com/user-attachments/assets/8d7ba062-1fd9-45a5-8a15-48f6d026ecb4)


```
If no pop-up window entitled REFramework [v1.5.9.1+...] is visible in game, you did something wrong in the previous steps. 1.5.6 version is known to have issues and should not be used.
```
____________

**10)** In game, on the gray RE Framework window, click on `LooseFilesLoader` menu, and tick `Enable Loose File Loader`.  Let the game run for 30 seconds. Close the REFramework window. Then close the game.

![image](https://github.com/user-attachments/assets/05a38373-1155-4420-b35c-992f8c08c397)


____________

**11)** In Fluffy mod manager click on `Launch game`.

![image](https://github.com/user-attachments/assets/71940595-ae30-4966-8d59-b5a0006c3799)


____________

**12)** To verify that the installation is finished, within the REFramework window in game, you should be able to open `Script Generated UI` > `Custom Difficulty Tweaks` > `Preset Save/Load` > see `dogamma` under "Available backups".

![image](https://github.com/user-attachments/assets/ed1b2ec1-1fae-4729-ab38-301843ac4165)

Also, the `LooseFileLoader` menu should display a big number for the "Loose files loaded" stat:

![image](https://github.com/user-attachments/assets/c42ae84c-6b2a-4dc9-96c1-eb9e2a530b74)


____________


**13)** You are ready to play, remember to make a shortcut of the `C:\Dogamma\Modmanager\modmanager.exe` on the desktop as this is what you'll need to use to launch Dragon's Dogamma. You can press the `Insert` key to turn the in game REFramework windows On/Off. The “endgroup()” errors in the REFramework UI is not an issue and is expected with the version 1.5.9.1.


____________


# Troubleshooting 

- If the game closes as soon as it starts, try disabling the « No Intro » mod. Also remove the following DLL files from the Dragon’s Dogma 2 folder: `openvr_api.dll` and `_loader.dll`

- If the game throws a runtime error at startup, try disabling the « Quality Water » mod.

- If traders sell weapons and armors, make sure you have REFramework 1.5.9.1 (available in the modlist spreadsheet), LooseFileLoader is turned on, and Wild Loot mod is turned off. Make sure to turn on Dogamma last in the mod manager.

- A new game is recommended but not required.

- The mods should not modify your pawn in illegal ways, meaning it should still be legit and not soft banned on Capcom servers.



____________

# **Updating mods**

**1)** To update a mod, simply download the updated archive. Disable the old version of the mod in the mod manager. Go to `C:\Dogamma\Modmanager\Games\Dragon's Dogma 2\Mods` and delete the archive of the old version of the mod. Drag and drop the newly downloaded and up-to-date archive on the modmanager window. Click refresh mods. Enable the new version of the mod in the modlist.

____________

**2)** When updating Dogamma, you’ll loose the tweaks you made in the REFramework menu for the different mods. You can do the following to save your personal changes.

**Keep in mind that any changes done in Dogamma updates to the mods configs will be lost when doing this, so it is perhaps better to note down the changes you made and reimplement them manually in the REFramework window in game after updating Dogamma.**

If you want to keep your changes be sure to backup them by going into your game folder: `Dragon’s Dogma 2\reframework` and copy the data folder somewhere. Update Dogamma through the modmanager as described above in step 1 and paste the backed up data folder.

____________


# **Save Management**

Dragon's Dogma 2 only allow a single save at a given time. If you want to have multiple saves with multiple characters, you can use the DD2 Save Manager tool: https://www.nexusmods.com/dragonsdogma2/mods/52

____________


# **New Game or New Game+?**

Dogamma is designed mainly for a New Game experience. However since v1.8.3 a New Game Plus preset is available under Custom Difficulty Tweaks presets, select it within the REFramework window and click on "load backup". It makes enemies having twice more health and deal almost triple the damage as well as having a higher stagger resistance. Considering the new tools to empower your character, NG+ should remain somewhat challenging with these settings.

____________


# **Discussions, Feedback and Support**

You can visit the Dragon's Dogamma Discord to chat about the project, get the latest news, give your feedback, and seek help and support on the installation procedure: http://discord.com/invite/TXtTh9ZhQZ


____________


# **Donations**

If you like this project, you can support me by donating on PayPal: https://www.paypal.com/paypalme/GrokitachGAMMA

Also consider donating to the major mods makers for DD2 without which this project would not exist:
- Nickesponja: https://ko-fi.com/nickesponja
- alphaZomega: https://www.paypal.com/donate?token=7rkwN_UdRvjehWhXOG3NU3fSClcRPBOY6EgE1UK57ero18ihdnQbfd0oV8OIyuQMEcjkk-tXnTDPds3X&locale.x=US
- MrGrimaldus: https://buymeacoffee.com/yourusername


