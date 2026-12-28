# BG3 Mods

Vanilla Baldur's Gate 3 mods - no Script Extender required, everything is
compiled Osiris story + standard pak data.

| Mod | What it does |
|-----|--------------|
| [StoryCharactersFastTravel](StoryCharactersFastTravel/) | Teleport spells to 13 main-story characters (Alfira, Halsin, Ketheric, Cazador, Isobel, Nightsong, Minthara, Jaheira, Minsc, Viconia, Glut, Hope, Auntie Ethel) with act tracking, plus **Back** - returns you where you stood before the last teleport. Character portrait spell icons. English / Russian. |
| [QuestMarkers](QuestMarkers/) | Journal-style map markers for quest and reward-giver NPCs - the "!" marks on the world map, minimap and over characters' heads. |
| [TraderFastTravel](TraderFastTravel/) | Teleport spells to 16 traders across all acts (Arron, Auntie Ethel, Brem, Roah Moonglow, Dammon, Okta, Derryth Bonecloak, Araj Oblodra, Lann Tarv, Quartermaster Talli, Figaro Pennygood, Entharl Danthelon, Popper, Exxvikyap, Bumpnagel, Lady Esther) with act tracking, plus **Back** - returns you where you stood before the last teleport. In-game portrait spell icons. English / Russian. |
| [NudificusTotalus](NudificusTotalus/) | Four prank spells: **Nudificus** strips one character, **Vestificus** dresses them back, **Nudificus Totalus** / **Vestificus Totalus** do the same to everyone within 6 m. Permanent strips; nude copies keep their own face. Custom spell icons. English / Russian. Adult-content humour - not for serious playthroughs. |

## Install

1. Download the mod's `.pak` from its folder (or from a Release).
2. Open it with [BG3 Mod Manager](https://github.com/Norbyte/bg3modmanager)
   (File -> Import Mod), drag it into Active Mods, Export Order to the game.
3. Manual way instead: put the `.pak` into
   `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Mods`
   and add it to the load order in `PlayerProfiles\Public\modsettings.lsx`
   (BG3 Mod Manager does this for you).

The two fast-travel mods are also on mod.io - installable directly from the
in-game Mod Manager:
[Story Characters Fast Travel](https://mod.io/g/baldursgate3/m/qmtest) |
[Trader Fast Travel](https://mod.io/g/baldursgate3/m/trader-fast-travel)

## Compatibility

- Game version: Patch 8.
- No Script Extender dependency; safe to add and remove.
- Updates reach an existing save automatically (each build bumps the mod
  version, so the game re-imports its story on save load - no New Game needed).