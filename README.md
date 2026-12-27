# BG3 Mods

Vanilla Baldur's Gate 3 mods - no Script Extender required, everything is
compiled Osiris story + standard pak data.

| Mod | What it does |
|-----|--------------|
| [QMTest Story Characters fast Travel](QMTest/) | Teleport spells to story characters: Alfira, Halsin, Cazador Szarr, Auntie Ethel, Glut, Hope, Isobel Thorm, Jaheira, Ketheric Thorm, Minsc, Minthara, Nightsong, Viconia DeVir.Plus "Back" spell returns you where you stood before the last teleport.The teleportation effect depends heavily on the current game act and the target’s state. In some cases, the teleportation result may be unexpected.
| [QuestMarkers](QuestMarkers/) | Journal-style map markers for quest and reward-giver NPCs - the "!" marks on the world map, minimap and over characters' heads. |

## Install

1. Download the mod's `.pak` from its folder (or from a Release).
2. Open it with [BG3 Mod Manager](https://github.com/Norbyte/bg3modmanager)
   (File -> Import Mod), drag it into Active Mods, Export Order to the game.
3. Manual way instead: put the `.pak` into
   `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Mods`
   and add it to the load order in `PlayerProfiles\Public\modsettings.lsx`
   (BG3 Mod Manager does this for you).

## Compatibility

- Game version: Patch 8.
- No Script Extender dependency; safe to add and remove.
- Updates reach an existing save automatically (each build bumps the mod
  version, so the game re-imports its story on save load - no New Game needed).
