**NOTE:** This is a copied entry from an [archive](https://web.archive.org/web/20201117142017/https://github.com/ModTheGalaxy/mtgserver/wiki) of the mtgserver and was not written by me, some directions may be out of date, others may not work. Mtgserver is archived and the source code far behind that of SWGEmu's latest releases.

There are not too many differences between a normal client and one used for development. One thing to remember is to not use any client mods (unless you REALLY know what you are doing), as they may lead to inaccurate results when working on a project. Mainly there are a few file "tweaks" and some extra commands you can use.

**Important Note**

If you use windows notepad to open/edit these files, make sure that you save it correctly as a .cfg file. Notepad can quietly change the suffix to .txt if you have the "hide file extenstions for known file types" box checked in the folder options menu in windows explorer causing them not to work correctly.


***


Make sure your file: swgemu.cfg contains the following:

* .include "swgemu_login.cfg"
* .include "swgemu_live.cfg"
* .include "swgemu_preload.cfg"
* .include "options.cfg"
* .include "user.cfg"
Add the following to the client's user.cfg file.

`[SWGClient] allowMultipleInstances=true`

This allows multiple instances on one computer.

`[ClientUserInterface] debugExamine=1`

This allows you to get debug information like x,y,z, cellid, .iff info etc when you /examine an object in-game.

`[ClientGame] 0fd345d9 = true`

This enables access to in-game admin commands (if you have the appropriate admin level set on your account).


***


For detailed world information in-game press:

Shift+Control+G

This brings up an information box on-screen with all the info you could need for placing spawns or items including X, Y, Z coords, object rotation and CellID etc.


***


Two other useful commands for obtaining world or object information are:

/dumpTargetInformation (/dumpT)

/dumpZoneInformation (/dumpZ)

Both print to your screen and you also receive an email with the same information. Very useful when placing objects or buildings etc