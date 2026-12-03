# BlackSector Fireworks — v8.0.1 BETA

Hat egyedi játékbeli tűzijátékmodell (két rakéta, négy telep), szinkronizált látvány és hangok, előnézetes elhelyezés, gyújtóanimáció és GTA poroltós interakció. Az ESX és QBCore adapterei külön működnek.

## Követelmények és telepítés

- FiveM GTA V Legacy, OneSync és a választott framework, inventory és target saját függőségei.
- ESX: `es_extended`, `ox_target`, `ox_inventory` vagy a natív ESX inventory.
- QBCore: `qb-core`, `qb-inventory`, `qb-target`. A szkript QB módban nem igényel OX resource-t.
- A Fireworks nem igényel saját SQL-adatbázist. Az inventory saját adatbázisigénye ettől független.

Készíts mentést a régi resource-okról. Állítsd le és vedd ki a server.cfg-ből a külön `BlackSector_Fireworks_FiveM` resource-t: a tíz aktív stream fájl már a `blacksector_fireworks` mappában van. Ne fusson egyszerre a két modellpéldány. Cseréld a régi szkriptmappát az újra (a mappanév maradjon), vezesd át az egyedi beállításokat a `config.lua` fájlba, telepítsd az itemeket és képeket, majd indítsd a választott framework, inventory és target után. Az itemdefiníció módosítása után az érintett core/inventory újraindítása szükséges. Példa indítási sorrendek (csak az egyiket használd):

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

## Konfiguráció

A `config.lua` fájlban a `Config.Framework` lehet `'esx'`, `'qb'` vagy `'auto'` (ha mindkettő fut, az ESX az első). `Config.Locale = 'hu'` vagy `'en'`. ESX esetén a `Config.ESXInventory` lehet `'ox_inventory'`, `'esx'` vagy `'auto'`; QB esetén mindig QB Inventory és QB Target használatos. A `Config.Notification` értéke `'auto'`, `'esx'`, `'qb'` vagy `'custom'` lehet. Egyedi értesítőhöz szerkeszd a `client/notify.lua` saját függvényét. A `locales/hu.lua` és `locales/en.lua` tartalmazza a felület, interakciók és értesítések fordításait. A terméknevek a configban, az inventoryban megjelenő nevek az itemdefiníciókban állíthatók.

A config külön szakaszokban tartalmazza az elhelyezési limiteket, látványt és hangokat. Az eredeti effektparaméterek és a mért modell-lokális koordináták megmaradtak. A tűzijáték kizárólag inventory item használatával helyezhető el; fejlesztői parancsok és itemlevonást megkerülő lehetőség nincsenek.

## Inventory itemek

### OX Inventory

Az alábbi elemeket a meglévő `ox_inventory/data/items.lua` táblába illeszd. A `consume = 0` maradjon, mert az itemet a szerver vonja le a sikeresen ellenőrzött lerakáskor. Az `inventory_images` hat PNG-jét másold az `ox_inventory/web/images` mappába.

```lua
['bsfw_crimson_rocket'] = { label = 'Crimson Rocket', weight = 450, stack = true, close = true, consume = 0, client = { export = 'blacksector_fireworks.useFirework' } },
['bsfw_thunder_king'] = { label = 'Thunder King', weight = 650, stack = true, close = true, consume = 0, client = { export = 'blacksector_fireworks.useFirework' } },
['bsfw_neon_storm'] = { label = 'Neon Storm', weight = 1200, stack = true, close = true, consume = 0, client = { export = 'blacksector_fireworks.useFirework' } },
['bsfw_dragon_fire'] = { label = 'Dragon Fire', weight = 1600, stack = true, close = true, consume = 0, client = { export = 'blacksector_fireworks.useFirework' } },
['bsfw_sky_fan'] = { label = 'Sky Fan', weight = 1700, stack = true, close = true, consume = 0, client = { export = 'blacksector_fireworks.useFirework' } },
['bsfw_royal_finale'] = { label = 'Royal Finale', weight = 2000, stack = true, close = true, consume = 0, client = { export = 'blacksector_fireworks.useFirework' } },
```

### QB Inventory

Az elemeket a `qb-core/shared/items.lua` meglévő táblájába illeszd. Az `inventory_images` hat PNG-jét másold a `qb-inventory/html/images` mappába (vagy a telepített verzió képmappájába). A szerver `CreateUseableItem` használatával regisztrálja az itemeket, és csak jóváhagyott lerakáskor von le egyet. Olyan aktuális QB Inventory kell, amely biztosítja a szerveroldali `HasItem` és `RemoveItem` exportokat.

```lua
['bsfw_crimson_rocket'] = { name = 'bsfw_crimson_rocket', label = 'Crimson Rocket', weight = 450, type = 'item', image = 'bsfw_crimson_rocket.png', unique = false, useable = true, shouldClose = true, description = 'Crimson Rocket' },
['bsfw_thunder_king'] = { name = 'bsfw_thunder_king', label = 'Thunder King', weight = 650, type = 'item', image = 'bsfw_thunder_king.png', unique = false, useable = true, shouldClose = true, description = 'Thunder King' },
['bsfw_neon_storm'] = { name = 'bsfw_neon_storm', label = 'Neon Storm', weight = 1200, type = 'item', image = 'bsfw_neon_storm.png', unique = false, useable = true, shouldClose = true, description = 'Neon Storm' },
['bsfw_dragon_fire'] = { name = 'bsfw_dragon_fire', label = 'Dragon Fire', weight = 1600, type = 'item', image = 'bsfw_dragon_fire.png', unique = false, useable = true, shouldClose = true, description = 'Dragon Fire' },
['bsfw_sky_fan'] = { name = 'bsfw_sky_fan', label = 'Sky Fan', weight = 1700, type = 'item', image = 'bsfw_sky_fan.png', unique = false, useable = true, shouldClose = true, description = 'Sky Fan' },
['bsfw_royal_finale'] = { name = 'bsfw_royal_finale', label = 'Royal Finale', weight = 2000, type = 'item', image = 'bsfw_royal_finale.png', unique = false, useable = true, shouldClose = true, description = 'Royal Finale' },
```

### Csak natív ESX inventory

A szokásos `items(name,label,weight)` táblánál az alábbi SQL futtatható. Eltérő táblaszerkezet esetén igazítsd hozzá. OX vagy QB itemdefinícióhoz nem szükséges ezt futtatni.

```sql
INSERT IGNORE INTO `items` (`name`, `label`, `weight`) VALUES
('bsfw_crimson_rocket', 'Crimson Rocket', 450),
('bsfw_thunder_king', 'Thunder King', 650),
('bsfw_neon_storm', 'Neon Storm', 1200),
('bsfw_dragon_fire', 'Dragon Fire', 1600),
('bsfw_sky_fan', 'Sky Fan', 1700),
('bsfw_royal_finale', 'Royal Finale', 2000);
```

## Játékbeli működés

Használd az inventory itemet. A nyilak a kamerához viszonyítva mozgatják a propot, Page Up/Down a magasságot, Q/R a forgatást állítja, E lerakja, X megszakítja. Az eredeti irányítás és NUI-stílus megmaradt. A választott natív targettel gyújtható meg. A gyújtóanimáció, a vizuális zsinórkésleltetés, a légi effektek és az eredeti hét OGG hang megmaradt. A GTA poroltó megállítja a közeli, célzott aktív műsort; a szerver távolságot, időzítést és kiválasztott fegyvert ellenőriz, a célzást a kliens ellenőrzi. A használt propok a beállított idő után törlődnek. Az elhelyezések ideiglenesek, resource-újraindításkor nem maradnak meg.

## Kiadás és védelem

A `stream/` nyolc YDR, egy YTD textúratár és egy YTYP fájlja az aktív modellkészlet. A DDS forrásokat, régi mentéseket, duplikált exportokat és nem használt hangokat eltávolítottuk a kiadási csomagból. Az eredeti ZIP maradjon fejlesztői mentés. Az Asset Escrow kivétellistán kizárólag a config, notify és két nyelvi fájl található. A tényleges titkosítás Cfx-feltöltéskor történik; az Escrow által nem támogatott formátumok (pl. NUI és hangfájlok) nem védhetők így.

Az eredeti README szerint a mellékelt hangok két forrásfelvételből készültek: „Fireworks Sound Effect.mp3” és „Loud Fireworks (Bass Boosted).mp3”. A kereskedelmi továbbterjesztéshez szükséges jogokat publikálás előtt ellenőrizd. Az átdolgozás nem igazolja a jogok meglétét.

## BETA állapot

Az eredeti ESX-verzió a fejlesztő visszajelzése alapján működött. Ez a verzió módosítja a csomagolást, adaptereket és lokalizációt. Kiadás előtt mindkét frameworkön élő FiveM-teszt szükséges: itemhasználat és megszakítás, készletlevonás, textúrák, gyújtás, hang, többjátékos szinkron, poroltó és újraindításkori takarítás. A statikus és szimulált ellenőrzés nem igazolja a GTA megjelenítést vagy a target játékbeli működését.
