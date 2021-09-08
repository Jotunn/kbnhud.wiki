![bleh](https://i.imgur.com/EteMkIp.png)

Use the sidebar to navigate to specific instructions
======

Before you go any further:
======
How to edit HUD files
------
While these files can be modified using any text editor, like Notepad, it is highly recommended that you use [Notepad++](https://notepad-plus-plus.org/) since it understands code batching and indentation, or any other editor that does the same. VSCode is an alternative for Windows, and Linux has a great multitude of such apps. The list of programs I use are linked in the sidebar under the MISC category.

How the ^customizations folder works:
------
Any folder inside of `^customizations` that starts with a # (pound sign, or hashtag for you kids) is a folder the game will be actively loading data from. Things you change in them will directly affect the appearance and function of the HUD. They are as follows:

`colors`: The file in this folder, `ccolors_clientscheme.res`, defines various colors that the HUD uses that users have requested the ability to customize. Detailed instructions are here.

`crosshairs`: The file in this folder, `crosshairs_hudlayout.res`, allows you to choose one of a wide variety of HUD crosshairs. Detailed instructions are here.

`enabled`: This is the folder where the simple customizations go to be switched on. To shut them off, simply remove the corresponding file from this folder.

`hitmarkers`: The file in this folder, `hitmarkers_hudlayout.res`, allows you to choose one of a variety of flashing hitmarkers. Detailed instructions are here.

Any folder that starts with an _ (underscore) is a folder with bulk overrides. To enable the bulk overrides, remove the underscore from the name of the folder. Add the underscore back to disable the bulk overrides.

The exception to the two rules above this is the 4:3 fixes folder. These are file replacements. Choose the desired set, either 16x9 (default) or 4x3, and inside will be a `resource` folder. Copy that resource folder and paste it over the existing one in the main HUD folder, replacing the files your system asks you to replace.

Final note: Some files will have lines that have `[$LINUX]` or `[$OSX]` flags. These flag a certain line as only to be used when the game is run on a certain operating system. Change the line that is appended by the OS you are using.

CONTACT INFO
======
If you need further assistance, you can get it via the following methods:

[My Discord Server](https://discord.gg/NhnSysw "Discord server link")

[HUDS.TF Discord server](http://discord.huds.tf/ "HUDS.TF Discord link")

