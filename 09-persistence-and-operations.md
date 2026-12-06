# 09 — Persistence, startup, administration, and operations

## Plain-language explanation

The resource system is not just regenerated from scratch every time the server restarts. Core3 stores resource spawn objects in a database, reloads them, restores their pool membership, and recreates missing planet maps for active spawns if the active planet configuration has changed.

The Lua configuration controls the system's operating policy. A separate Lua file can serve as a snapshot of the currently generated resource spawns.

## Databases

The manager loads:
- `resourcespawns`: persistent `ResourceSpawn` objects;
- `surveys`: saved survey-related objects.

`loadResourceSpawns()` iterates the resource-spawn database and resolves each object ID through the object broker. For active spawns, it checks the resource tree entry and can recreate spawn maps for zones that were disabled when the resource was originally generated.

It then:
- inserts the spawn into `ResourceMap`;
- despawns it from active maps if it is no longer in shift;
- restores membership in the appropriate pool based on its stored pool ID and pool slot.

## Script snapshot

`buildInitialResourcesFromScript = 1` enables script-based initial resource population when the resource database is empty. The source file is:

`bin/scripts/managers/resource_manager_spawns.lua`

The spawner can also write all known spawns back to that Lua file through `writeAllSpawnsToScript()`.

The snapshot includes generated name, concrete type, class hierarchy, attribute values, zone restriction, survey tool type, and container CRC.

The configuration comments explain that this can be useful during wipes so crafters can maintain spreadsheets/calculations.

## Runtime configuration

`bin/scripts/managers/resource_manager.lua` contains:
- active zones;
- shift interval;
- base duration;
- spawn throttling;
- lower-gate override;
- optional maximum spawn quantity;
- JTL resource list;
- minimum, random, fixed, and native pool include/exclude rules.

The default active zones in the shipped script are Corellia, Tatooine, Lok, Naboo, Rori, Endor, Talus, Yavin IV, Dathomir, and Dantooine.

If config loading fails, `ResourceManagerImplementation::loadDefaultConfig()` installs a fallback set of zones, a two-hour shift interval, and standard parameter values.

## Admin and diagnostic interfaces

The manager exposes operations such as:
- manually create a resource spawn;
- give a player a resource;
- list resources for a planet;
- dump resources;
- despawn a resource;
- inspect health status;
- browse resource categories and planet-specific lists.

The manual create path accepts a type plus attribute/value pairs, clamps values to 1–1000, and only overwrites attributes that already exist on the selected spawn.

`ResourceSpawner::healthCheck()` combines health reports from all five pools. Each pool reports whether its tracked slots contain valid resources and whether expected planet maps exist.

## Operational implications

- Changing active zones affects future map creation and may trigger map reconstruction on startup for active persisted spawns.
- Changing pool include/exclude lists changes future replacement selection, but existing persisted spawns are restored into their saved pool slots.
- Changing stat-generation parameters does not retroactively reroll existing spawns.
- Changing `aveduration` affects newly generated expiration timestamps; existing spawn expiration values are already stored.
- A script snapshot is not necessarily the authoritative current state if the database already contains resource spawns.

## Caution about max spawn quantity

The config comment says `maxSpawnQuantity` can optionally cause a resource to despawn after a specific quantity. It is set to zero by default and described as disabled. The inspected C++ reads it into `maxSpawnAmount`, but no use of that member was located in the examined spawner generation/harvesting methods. Treat it as a configured option whose enforcement needs further source tracing, not as proven active behavior in this snapshot.
