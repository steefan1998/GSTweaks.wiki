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
| Tinkers’ Construct / Continuum Tinker | Additional smeltery, casting, repair, and recycling recipes. The integration defines 29 optional molten materials and 18 tool-part profiles. Also supports [Tinkers Hard Mode](Configuration#tinkers-hard-mode). |
| Thaumaturge | Adds material aspects for common tags and lets the Thaumometer record modded blocks that lack aspects. |
| JEI | Hides configured duplicates when their preferred variants are available. |
| FTB Library / FTB Essentials | Adds Daily Rewards and operator-only GSTweaks Options to the inventory sidebar. The same menus open with `/gstweaks daily` and `/gstweaks options`. |

Tinkers materials are registered when Tinkers and the corresponding material mod are present. Existing melting recipes take precedence. Ore-based casting needs a supported ore and registered output. See the [molten materials list](https://github.com/steefan1998/GSTweaks/blob/main/src/main/resources/molten-materials.json) and [tool-part stats](https://github.com/steefan1998/GSTweaks/tree/main/src/main/resources/packs/tinkers_materials/data/gstweaks/tinkering/materials/stats).

### Dark Matter and Red Matter

Melt one refined Dark Matter or Red Matter item from Equivox or ProjectE to get 100 mB of its fluid. Pour 100 mB into a reusable gem cast to recover one item. Equivox takes priority when both mods are installed. ProjectE support uses its original item IDs and follows GSTweaks' Minecraft 26.1.2 requirement.

## Crude oil unification

The `unifyOil` option in `config/gstweaks/gstweaks.json` defaults to `true`. Each conversion takes 1,000 mB of supported crude oil and produces 1,000 mB of the base oil.

| Installed mods | Base oil | Conversion machine |
| --- | --- | --- |
| Oritech | Oritech oil | Oritech Centrifuge with a Fluid Addon |
| Mekanism without Oritech | BuildCraft oil, then Stellaris oil, then BuildCraft spout oil if the others are unavailable | Mekanism Thermal Evaporation Plant |

Supported conversion inputs are BuildCraft oil, BuildCraft spout oil, and Stellaris oil. GSTweaks also adds base-oil variants of the BuildCraft crude distillation and heating recipes and the Stellaris fuel refining recipe when their original recipes are available.

## GSPack progression recipes

The Core and Trophy recipes, `gspack_crossmod_recipes.js`, the Thaumaturge recipe guard, and recipe unification run in KubeJS. Powah supplies the Creative Singularity’s energizing recipe. Extended Crafting supplies crafting formats for the Cores and Trophy. A recipe is skipped when its required mod or ingredients are missing.
