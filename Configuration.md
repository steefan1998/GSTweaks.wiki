GSTweaks creates its main JSON configuration files on first launch. Restart the game or server after editing them. Keep shared settings consistent between the client and server. Daily Rewards also supports an [in-game time zone command](Daily-Rewards).

## Feature switches

Edit `config/gstweaks/gstweaks.json`. All switches below default to `true` except `woodenToolsOnly`.

| Setting | Effect |
| --- | --- |
| `autoMigrateKubeJs` | Runs the legacy KubeJS converter on startup. |
| `endgameTooltips` | Adds descriptive tooltips to the Cores and Trophy. |
| `migrateMarsOres` | Converts old Mars ores when chunks load. |
| `marsZombieSuit` | Equips Martian zombies with space suits. |
| `marsRaidPillagers` | Applies the Mars-specific raid behavior. |
| `marsVillageLifeSupport` | Keeps village oxygen distributors supplied. |
| `thaumaturgeCompat` | Enables extra material aspects and scans when Thaumaturge is installed. |
| `tinkersOreRecipes` | Enables additional melting and casting recipes for Tinkers. |
| `tinkersToolMaterials` | Enables extra Tinkers tool materials and their recipes. |
| `unifyOil` | Enables [crude oil unification](Mod-Compatibility#crude-oil-unification). |
| `woodenToolsOnly` | Enables Tinkers Hard Mode. Defaults to `false` and requires Continuum Tinker when enabled. |

Existing `config/gspack-mars.json` settings for oxygen tank drops still apply.

## Tinkers Hard Mode

Operators can open **GSTweaks Options** with `/gstweaks options` or the FTB inventory sidebar. Use the **Tinkers Hard Mode** switch or run `/gstweaks options wooden_tools_only true`. Pass `false` to restore the recipes. The server console accepts the same commands without the leading slash.

- Wooden vanilla pickaxes, axes, shovels, hoes, swords, and spears remain craftable. The recipes for stone through netherite tiers, including smithing upgrades, are removed.
- Supported modded recipes that use these vanilla tools as ingredients accept the corresponding Continuum Tinker tools by type. For example, a vanilla shovel becomes a Tinker mattock and a vanilla spear becomes a javelin.
- Mekanism and AllTheModium paxel recipes are disabled, including GSPack's Extended Crafting recipe for the Alloy Paxel.

The switch saves to `config/gstweaks/gstweaks.json` and reloads server recipes immediately. The game or server may briefly freeze during the reload. If you remove Continuum Tinker, set `woodenToolsOnly` to `false` before starting the instance.

## Material unification

Edit `config/gstweaks/unification.json`. Each entry in `groups` has a material `tag` and an ordered list of `items`. GSTweaks and the GSPack KubeJS recipe script both choose the first registered item in that list, so the next entry becomes the fallback when a mod is absent.

| Setting | Effect |
| --- | --- |
| `enabled` | Enables unification. |
| `groups[].convertBlocks` | Enables placed-block conversion for the group. |
| `blockReplacements` | Maps specific legacy block IDs to replacement IDs. |
| `overrideOreData` | Applies the GSPack generation and drop overrides for duplicate ores when AllTheOres is present. |
| `hiddenItems`, `hiddenOres` | Lists duplicates to hide in JEI when their preferred variants are available. |

See the [default unification file](https://github.com/steefan1998/GSTweaks/blob/main/src/main/resources/default-unification.json) for the built-in groups. Test changes to block mappings on a world copy.
