This mod will remove defNames from supported mods. What does this mean for a user? It means certain modded items that you had previously will be deleted and automatically replaced where possible. The only known breaking point for these replacements in DUR are in previously generated Stone_Ores and Deep Scanner ores. This is not an issue in new games, but it can break on-going games.

You may get some errors logged and resources disappearing upon loading an old save with this mod. As such, it is suggested you:

* Make a backup save 
* Use with caution on old saves
* Load last or nearly last in mod list

DUR will need to load after every mod that touches supported resources. This load rule properly accounts for all items it patches. I will add "loadAfter" rules as best I can so the auto-sort will get better over time, but I cannot catch every single mod before release. We're impacting potentially 10s-100s of mods with global resource usage.