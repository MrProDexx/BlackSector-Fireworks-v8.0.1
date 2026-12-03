# BlackSector Fireworks — v8.0.1 BETA

Six custom in-game fireworks (two rockets and four batteries), synchronized visual effects and audio, placement preview, animated ignition and GTA fire extinguisher interaction. ESX Legacy and QBCore adapters are independent.

## Requirements and installation

- FiveM GTA V Legacy, OneSync and the dependencies required by your framework/inventory/target.
- ESX: `es_extended`, `ox_target`, and either `ox_inventory` or native ESX inventory.
- QBCore: `qb-core`, `qb-inventory`, `qb-target`. No OX resource is required by this script for QB.
- No dedicated SQL database is used by Fireworks. Inventory systems may have their own database requirements.

Back up the old resources. Stop and remove the old `BlackSector_Fireworks_FiveM` asset resource from server.cfg; the ten active stream files are now included in `blacksector_fireworks`. Do not start both copies of the models. Replace the old script folder with the new folder (retain its name), migrate your custom settings to `config.lua`, install the item definitions and images as described below, then start the resource after the framework and inventory/target resources. Restart inventory/core after editing their item definitions. Example start orders (choose one):

```cfg
ensure es_extended
ensure ox_inventory
ensure ox_target
ensure blacksector_fireworks
```

```cfg
ensure qb-core
ensure qb-inventory
ensure qb-target
ensure blacksector_fireworks
```

## Configuration

`config.lua`: choose `Config.Framework = 'esx'`, `'qb'` or `'auto'` (ESX takes priority if both are started). Select `Config.Locale = 'en'` or `'hu'`. On ESX, set `Config.ESXInventory` to `'ox_inventory'` or `'esx'` to explicitly select the item provider; `'auto'` detects OX at runtime. On QB, the script always uses QB Inventory and QB Target. Set `Config.Notification` to `'auto'`, `'esx'`, `'qb'` or `'custom'`. Edit the custom function in `client/notify.lua` for a different notification resource. `locales/en.lua` and `locales/hu.lua` contain all interface, interaction and notification translations. Product names are in the configuration; inventory labels belong to your inventory definitions.

Other config sections contain placement limits, effect and audio settings. The original effect parameters and measured model-local coordinates were retained. Fireworks are placed using inventory items only; no development commands or item bypass are included.

## Inventory items

### OX Inventory

Insert these entries inside the existing table in `ox_inventory/data/items.lua`. Keep `consume = 0`; the server removes one item only after successful placement validation. Copy all six PNGs from `inventory_images` into `ox_inventory/web/images`.

```lua
['bsfw_crimson_rocket'] = { label = 'Crimson Rocket', weight = 450, stack = true, close = true, consume = 0, client = { export = 'blacksector_fireworks.useFirework' } },
['bsfw_thunder_king'] = { label = 'Thunder King', weight = 650, stack = true, close = true, consume = 0, client = { export = 'blacksector_fireworks.useFirework' } },
['bsfw_neon_storm'] = { label = 'Neon Storm', weight = 1200, stack = true, close = true, consume = 0, client = { export = 'blacksector_fireworks.useFirework' } },
['bsfw_dragon_fire'] = { label = 'Dragon Fire', weight = 1600, stack = true, close = true, consume = 0, client = { export = 'blacksector_fireworks.useFirework' } },
['bsfw_sky_fan'] = { label = 'Sky Fan', weight = 1700, stack = true, close = true, consume = 0, client = { export = 'blacksector_fireworks.useFirework' } },
['bsfw_royal_finale'] = { label = 'Royal Finale', weight = 2000, stack = true, close = true, consume = 0, client = { export = 'blacksector_fireworks.useFirework' } },
```

### QB Inventory

Insert these entries inside `qb-core/shared/items.lua`. Copy all six PNGs into `qb-inventory/html/images` (or the image directory used by your installed version). Usable item callbacks are registered server-side with `CreateUseableItem`. One item is consumed only when placement is confirmed and the server validates it. Use a current QB Inventory version providing server `HasItem` and `RemoveItem` exports.

```lua
['bsfw_crimson_rocket'] = { name = 'bsfw_crimson_rocket', label = 'Crimson Rocket', weight = 450, type = 'item', image = 'bsfw_crimson_rocket.png', unique = false, useable = true, shouldClose = true, description = 'Crimson Rocket' },
['bsfw_thunder_king'] = { name = 'bsfw_thunder_king', label = 'Thunder King', weight = 650, type = 'item', image = 'bsfw_thunder_king.png', unique = false, useable = true, shouldClose = true, description = 'Thunder King' },
['bsfw_neon_storm'] = { name = 'bsfw_neon_storm', label = 'Neon Storm', weight = 1200, type = 'item', image = 'bsfw_neon_storm.png', unique = false, useable = true, shouldClose = true, description = 'Neon Storm' },
['bsfw_dragon_fire'] = { name = 'bsfw_dragon_fire', label = 'Dragon Fire', weight = 1600, type = 'item', image = 'bsfw_dragon_fire.png', unique = false, useable = true, shouldClose = true, description = 'Dragon Fire' },
['bsfw_sky_fan'] = { name = 'bsfw_sky_fan', label = 'Sky Fan', weight = 1700, type = 'item', image = 'bsfw_sky_fan.png', unique = false, useable = true, shouldClose = true, description = 'Sky Fan' },
['bsfw_royal_finale'] = { name = 'bsfw_royal_finale', label = 'Royal Finale', weight = 2000, type = 'item', image = 'bsfw_royal_finale.png', unique = false, useable = true, shouldClose = true, description = 'Royal Finale' },
```

### Native ESX inventory only

For standard ESX `items(name,label,weight)` tables, run the following SQL; adapt it to your schema if different. No SQL import is required for OX or QB item definitions above.

```sql
INSERT IGNORE INTO `items` (`name`, `label`, `weight`) VALUES
('bsfw_crimson_rocket', 'Crimson Rocket', 450),
('bsfw_thunder_king', 'Thunder King', 650),
('bsfw_neon_storm', 'Neon Storm', 1200),
('bsfw_dragon_fire', 'Dragon Fire', 1600),
('bsfw_sky_fan', 'Sky Fan', 1700),
('bsfw_royal_finale', 'Royal Finale', 2000);
```

## In-game operation

Use the inventory item to show the preview. Arrow keys move the prop relative to the camera, Page Up/Down changes height, Q/R rotates, E confirms and X cancels. The original controls and panel styling are unchanged. Use the native framework target interaction to ignite it. The animation, visual fuse delay, aerial effects and original seven OGG audio clips are retained. The GTA fire extinguisher stops an active show when aimed at it from nearby; the server checks distance, timing and selected weapon. The aim check remains client-side. Used props are cleaned up after the configured delay. Placed props are temporary and do not persist across resource restarts.

## Release and protection

The eight YDR files, one YTD dictionary and one YTYP in `stream/` are the active assets. Source DDS, old backups, duplicate exports and unused audio were removed from the distribution. Keep the original ZIP as your development backup. The manifest excludes only config, notification integration and language files from Asset Escrow. Cfx handles encryption on upload; unsupported formats (including NUI and audio) are not protected by Asset Escrow.

The original README identifies two source recordings for the supplied sound clips: “Fireworks Sound Effect.mp3” and “Loud Fireworks (Bass Boosted).mp3”. Verify that you hold the necessary commercial redistribution rights before publishing. The refactor does not establish those rights.

## BETA status

The original ESX version was reported working by its developer. This version changes packaging, adapters and localization. Retest both frameworks in a live FiveM session, including item cancellation/consumption, model textures, ignition, audio, multiplayer synchronization, extinguisher use and resource restart cleanup before release. Static and mock tests cannot verify GTA rendering or target behavior in-game.
