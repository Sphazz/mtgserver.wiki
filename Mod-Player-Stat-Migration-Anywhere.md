**NOTE:** This is a copied entry from an [archive](https://web.archive.org/web/20201117142017/https://github.com/ModTheGalaxy/mtgserver/wiki) of the mtgserver and was not written by me, some directions may be out of date, others may not work. Mtgserver is archived and the source code far behind that of SWGEmu's latest releases.

This allows a player to migrate their own stats anywhere without the need to see an entertainer.

The file to edit is: MMOCoreORB/src/server/zone/objects/creature/commands/RequestSetStatMigrationDataCommand.h Line 88:

### Original Code:
This just state if the zone is not null or is the named zone tutorial then you can migrate your own stats.

`if (zone != nullptr && zone->getZoneName() == "tutorial")`

### Modified Code:
This mod adds additional named planets to the list.

`if (zone != nullptr && (zone->getZoneName() == "tutorial" or "tatooine" or "corellia" or "dantooine" or "dathomir" or "endor" or "lok" or "naboo" or "rori" or "talus" or "yavin4"))`

Thanks to m5215

Or I just removed the restriction so you can do it anywhere.

`if (zone != nullptr)`

Commit: [https://github.com/ModTheGalaxy/mtgserver/commit/9d4e79ee75e78b8c30b34a0b36c686758975ff24](https://web.archive.org/web/20201117142027/https://github.com/ModTheGalaxy/mtgserver/commit/9d4e79ee75e78b8c30b34a0b36c686758975ff24)