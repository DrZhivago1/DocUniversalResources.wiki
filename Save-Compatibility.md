This mod will remove defNames from supported mods. What does this mean for a user? It means certain modded items that you had previously will be deleted. This is not an issue in new games, but it can hurt on-going games. I would expect that you simply get some errors logged and resources disappearing upon loading an old save with this mod. However it is still suggested you:

* Make a backup save 
* Use with caution on old saves
* Load last

DUR will need to load after every mod that touches supported resources(so just load it last). This load rule properly accounts for all items it patches. I will add "loadAfter" rules as best I can so the auto-sort will get better overtime, but I cannot catch every single mod before release. We're impacting potentially 10s-100s of mods with global resource usage.