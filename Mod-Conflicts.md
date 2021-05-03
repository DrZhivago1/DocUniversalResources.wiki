## Errors on Game Load with Mods
* **[K]Extra Stone**  
* **[K]Extra Stone(w/ Cupro's Textures)**  
This is due to stone types referenced in the Assembly. This also causes the mod settings to break.  
> Failed to find Verse.ThingDef named Obsidian. There are 1427 defs of this type loaded.  
> Failed to find Verse.ThingDef named ChunkObsidian. There are 1427 defs of this type loaded.  

## Duplicate Resources
* False positive with either [Concrete for Fertile Fields](https://steamcommunity.com/sharedfiles/filedetails/?id=2035462091) or [[RF] Concrete (Continued)](https://steamcommunity.com/sharedfiles/filedetails/?id=2012397587) as both of these mods have two types of concrete within them, and DUR unifies only one type.

## Missing Resources
The only known breaking point for resource replacements in DUR are in previously generated stones on the player map (Stone_Ores and Stone_Rock) and Deep Scanner ores that have been replaced. This is not an issue in new games, but it can potentially break on-going games. A player may move to a new world tile to circumvent this world generation issue. However once a map is generated, it can not be retroactively modified.  
  
## Mod Configs Reset
Some mods may require their settings(mod configs) to be reset.  
Config folder location: `%appdata%\..\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios\Config`  
Known mods are listed here:  
| **Mod** | **Type of Reset** | **Steps Required** |
| :------------- | :-------------: | :-------------: |
| [Deep Scanner](https://steamcommunity.com/sharedfiles/filedetails/?id=2088979675) | Automatic | Redo Mod Settings In-Game |
| [Quarry](https://steamcommunity.com/sharedfiles/filedetails/?id=2007576583) | Manual | Delete File in Folder, Redo Mod Settings In-Game |
