# 01 — System architecture and lifecycle

## Plain-language explanation

Think of the resource system as a server-run ecology with several layers:

1. **The resource catalogue** says what kinds of resources exist and what properties each kind is allowed to have.
2. **The spawner** creates individual named deposits from those definitions.
3. **Pools** decide which resource families should be represented and how many active slots to maintain.
4. **Planet maps** decide which planets host each spawn and where its local concentrations are.
5. **Surveying and sampling** let players find a currently active spawn and collect a sample.
6. **Resource containers** preserve the identity and properties of the spawn after extraction, so crafters can use the material.

A spawn is the temporary instance; a resource type is the category. For example, `aluminum_chromium` is a type, while a generated name such as `Ablerite` is one particular spawn instance of that type. When the instance expires, a replacement can be created from the same type family with a different generated name and independently randomized attributes.

## Technical architecture

### Main objects

| Component | Responsibility |
|---|---|
| `ResourceManager` | Zone-server-facing manager; loads config, owns the spawner, schedules shifts, exposes survey/harvest APIs |
| `ResourceSpawner` | Creates and despawns `ResourceSpawn` objects; coordinates pools, maps, survey, sampling, and inventory delivery |
| `ResourceTree` | Loads resource definitions from `datatables/resource/resource_tree.iff` |
| `ResourceTreeEntry` | Definition for one concrete resource type, including classes, stat ranges, pool bounds, restrictions, and template metadata |
| `ResourcePool` and subclasses | Maintain configured spawn slots |
| `ResourceMap` | Global lookup by generated name plus planet/type indexes |
| `ResourceSpawn` | Persistent object representing one generated resource instance |
| `SpawnDensityMap` | Per-planet spatial density field associated with a spawn |
| `SurveySession` | Player-side server session for survey/sample state and delayed tasks |
| `SurveyTool` | Tool metadata, survey category, range, and sample behavior |
| `ResourceContainer` | Inventory object representing extracted units linked to the original spawn |

### Startup sequence

`ResourceManagerImplementation::initialize()` performs this sequence:

1. Load `scripts/managers/resource_manager.lua`.
2. If that fails, load hard-coded defaults.
3. Initialize `ResourceSpawner`.
4. Start the spawner, which loads saved spawn objects and performs an initial shift/update.
5. Schedule a future `ResourceShiftTask`.
6. Load saved survey records from the `surveys` database.

The manager's shift interval is loaded from `averageShiftTime`; the default configuration sets it to 7,200,000 milliseconds (two hours).

### Shift sequence

`ResourceShiftTask` runs on the `slowQueue`. If the zone server is not shutting down, it calls `ResourceManager::shiftResources()`. The manager locks itself, calls `ResourceSpawner::shiftResources()`, then schedules the next shift task.

The spawner updates pools in this order:

1. `RandomPool`
2. `FixedPool`
3. `NativePool`
4. `MinimumPool`
5. `ManualPool`

It then calls `dumpResources()`.

This is a periodic reconciliation process. The pools do not simply create a completely new world on every timer tick: each pool inspects its tracked slots and replaces null or expired spawns.

### Spawn lifecycle

```text
Resource tree + Lua pool configuration
                 |
                 v
        ResourceManager startup
                 |
                 v
      ResourceSpawner loads database
                 |
                 v
     Pools restore their saved slots
                 |
                 v
      Initial / scheduled pool update
                 |
                 v
 ResourceTreeEntry selected for a slot
                 |
                 v
 ResourceSpawn instance generated
   - unique name
   - randomized attributes
   - expiration timestamp
   - planet membership
   - per-planet density maps
                 |
                 v
 ResourceMap indexes active spawn
                 |
                 v
 Survey -> sample -> ResourceContainer
                 |
                 v
 Spawn expires -> pool slot replacement
```

## Identity: type versus spawn

This distinction is foundational:

- `ResourceSpawn::getType()` returns the concrete resource type, such as `aluminum_chromium`.
- `ResourceSpawn::getName()` returns the generated name for this specific spawn.
- `getFinalClass()` returns the most specific resource class in its hierarchy.
- `spawnAttributes` stores this instance's actual rolled values.

The type is the reusable category. The name and stats identify a particular temporary instance.

## Indexing and lookup

`ResourceMap` is a multi-index structure:

- The inherited global map stores every known spawn by lowercased generated name.
- `zoneResourceMap` indexes spawns by planet for survey and sampling.
- `typeResourceMap` indexes by final class for resource-deed UI and related lookups.

When a spawn is removed from active planet maps, `ResourceMap::remove(spawn)` deliberately leaves it in the global name map. This is explicitly documented in the source: the global map is retained for lookup, while zone maps are pruned. The spawn's `inShift()` check separately determines whether it is currently active.

## Evidence and caveats

- `ResourceManager.idl` describes the manager as handling all in-game resource aspects.
- `ResourceManagerImplementation.cpp` contains config loading, startup, shift scheduling, and manager delegation.
- `ResourceSpawner.cpp` owns the actual pool updates and resource generation.
- `ResourceSpawnImplementation.cpp` defines active status as `despawned > time(0)`.

The global map retaining inactive/expired objects is not the same as saying they remain harvestable. Survey lists filter by `inShift()`, and density lookups also return zero for expired spawns.
