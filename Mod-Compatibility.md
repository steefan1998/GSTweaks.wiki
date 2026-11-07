## Mars and ore integrations

| Mod | What GSTweaks adds |
| --- | --- |
| Stellaris | Expands `stellaris:mars` with biomes, dungeons, research domes, villages, camps, mobs, and oxygen systems. |
| AllTheOres | Enables Martian osmium and uranium and their associated drops. Also supports duplicate ore unification. |
| AllTheModium | Enables Martian unobtainium with its mining protection, XP, and drop. |
| Mekanism Additions | Adds Baby Creepers to Mars and the research dome. The dome uses a regular Creeper when this mod is absent. |

## Tools, recipes, and interface integrations

| Mod | What GSTweaks adds |
| --- | --- |
| Tinkers’ Construct / Continuum Construct | Additional smeltery, casting, repair, and recycling recipes. The integration defines 27 optional molten materials and 18 tool-part profiles. |
| Thaumaturge | Adds material aspects for common tags and lets the Thaumometer record modded blocks that lack aspects. |
| JEI | Hides configured duplicates when their preferred variants are available. |
| FTB Library / FTB Essentials | Adds a Daily Rewards entry to the inventory sidebar. The `/gstweaks daily` command also opens the menu. |

Tinkers materials are registered when Tinkers and the corresponding material mod are present. Existing melting recipes take precedence. A casting recipe needs a supported ore and a registered output. See the [molten materials list](https://github.com/steefan1998/GSTweaks/blob/main/src/main/resources/molten-materials.json) and [tool-part stats](https://github.com/steefan1998/GSTweaks/tree/main/src/main/resources/packs/tinkers_materials/data/gstweaks/tinkering/materials/stats).

## GSPack progression recipes

The Core and Trophy recipes, `gspack_crossmod_recipes.js`, the Thaumaturge recipe guard, and recipe unification run in KubeJS. Powah supplies the Creative Singularity’s energizing recipe. Extended Crafting supplies crafting formats for the Cores and Trophy. A recipe is skipped when its required mod or ingredients are missing.
