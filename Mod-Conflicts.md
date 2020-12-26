## Vanilla Dropdown Bug
Vanilla RimWorld does not properly account for dropdowns. This may lead to some items improperly displayed on a game load, as the dropdown has not yet been selected. Select the dropdown and things will be normalized.

## Errors on Game Load with Mods
* **[K]Extra Stone**  
* **[K]Extra Stone(w/ Cupro's Textures)**  
This is due to stone types referenced in the Assembly. This also causes the mod settings to break.  
> Failed to find Verse.ThingDef named Obsidian. There are 1427 defs of this type loaded.  
> Failed to find Verse.ThingDef named ChunkObsidian. There are 1427 defs of this type loaded.  

## Missing Resources
This mod will remove defNames from supported mods. What does this mean for a user? It means certain modded items that you had previously will be deleted. This is not an issue in new games, but it can hurt on-going games. I would expect that you simply get some errors logged and resources disappearing upon loading an old save with this mod. However it is still suggested you:

* Make a backup save 
* Use with caution on old saves
* Load last
  
## Mod Configs Reset
Some mods may require their settings(mod configs) to be reset.  
Config folder location: `%appdata%\..\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios\Config`  
Known mods are listed here:  
| **Mod** | **Type of Reset** | **Steps Required** |
| :------------- | :-------------: | :-------------: |
| [Deep Scanner](https://steamcommunity.com/sharedfiles/filedetails/?id=2088979675) | Automatic | Redo Mod Settings In-Game |
| [Quarry](https://steamcommunity.com/sharedfiles/filedetails/?id=2007576583) | Manual | Delete File in Folder, Redo Mod Settings In-Game |
