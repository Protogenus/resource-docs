# 11 — Findings, caveats, and implementation gaps

## Executive findings

1. Core3 has a dedicated resource manager and spawner with five distinct pools.
2. Concrete resource definitions are loaded from the client resource-tree IFF.
3. Each spawn instance gets a generated name, randomized attributes, a randomized expiration timestamp, and per-planet density maps.
4. Pool slots are reconciled on a recurring schedule; expired instances are removed from active planet maps and replaced.
5. Surveying reads spatial density maps; sampling checks density and skill, then creates a resource container linked to the source spawn.
6. The resource container preserves spawn identity and exposes the spawn's actual attribute values.
7. The code supports the central gameplay loop of discovering, comparing, harvesting, and stockpiling temporary stat profiles.

## Critical caveat: finite depletion is not demonstrated by the inspected path

The remembered live-game behavior includes limited resource availability: a resource pool could be depleted and eventually disappear. The current inspected Core3 source contains signs of a finite-reserve design, but the main extraction path does not appear to enforce it.

### What suggests finite depletion was intended

`SpawnDensityMap` stores and serializes:
- `totalUnits`;
- `unitsHarvested`.

The constructor rolls `totalUnits` between 5,000,000 and 10,000,000.

`ResourceSpawn` also stores:
- `maxUnitsSpawned`;
- `unitsInCirculation`.

The Lua config contains `maxSpawnQuantity`, with a comment saying a resource can despawn after spawning a specified quantity when enabled.

### What the inspected code actually does

- `SpawnDensityMap::getDensityAt()` calculates density from Simplex noise and the map's density multiplier. It does not check `totalUnits` or `unitsHarvested`.
- `ResourceSpawnImplementation::extractResource(zoneName, units)` only increments `unitsInCirculation`.
- The main sampling path calls `resourceSpawn->extractResource(zoneName, unitsExtracted)`.
- No update to `SpawnDensityMap::unitsHarvested` was found in the inspected extraction path.
- `ResourceSpawner::setSpawningParameters()` stores `maxSpawnAmount`, but no use of that member was found in the inspected generation, shift, or harvest functions.

Therefore, this code snapshot clearly implements **time-based spawn expiration**, but it does not establish that ordinary player harvesting drains a finite reserve until the resource vanishes. That may be an unimplemented feature, legacy code path, a behavior handled elsewhere, or a difference from the original live servers. More source tracing is required before making a definitive claim.

## “Gone for good” needs careful wording

There are two separate meanings:

1. **The particular spawn instance is gone:** yes, when its expiration timestamp passes, it is no longer active; the pool removes it from active planet maps and generates a replacement.
2. **The resource family is permanently unavailable:** generally no, because minimum/fixed/native pools are designed to maintain configured families, and random pools continue selecting from configured families.

A particular high-stat roll can disappear, while a replacement of the same broad family appears with a new name and new stats.

## Other implementation caveats

### Resource map retains inactive spawns

`ResourceMap::remove(spawn)` removes the spawn from planet maps but deliberately keeps it in the global name map. Active checks must be respected when querying the global map.

### Random pool weights are expanded into repeated entries

`ResourcePool::initializeByTable()` inserts a key multiple times based on its configured occurrence count. `RandomPool::update()` then chooses a random index from the expanded list. This is a discrete weighted selection mechanism, not a sophisticated weighted random distribution.

### Resource tree IFF is authoritative

The C++ code explains how the IFF is interpreted, but the full row-level catalogue and stat ranges are not reproduced in this dossier. Do not infer exact stat gates for every resource from example Lua snapshots.

### `maxSpawnQuantity` is not proven active

The config comment describes it as optional and disabled by default. The inspected C++ loads the value, but the examined code does not apply it to resource extraction. Verify any additional references in the exact server build before relying on it.

### Original SOE versus emulator

The source comments identify some settings as “standard SOE behavior.” That is useful evidence of project intent, but it is not a substitute for original server source or archived SOE documentation.

## Further investigation targets

For a deeper parity audit, inspect:
- every use of `unitsInCirculation`, `maxUnitsSpawned`, `totalUnits`, and `unitsHarvested` across the full repository;
- all code paths that call `extractResource()`;
- any older Core3 commits or branches where depletion may have been implemented;
- client/server data tables for exact resource-tree attribute gates;
- crafting code for exact per-schematic attribute weighting;
- historical SWG documentation or packet captures for original SOE behavior.

## Bottom line

The emulator source strongly supports the central resource economy design: temporary named spawns with variable stats, pool-driven replacement, planet-specific distribution, density surveying, and persistent harvested stock.

The one important qualification is that **time-limited availability is clearly implemented; finite quantity depletion is not demonstrated by the inspected current extraction path**. That distinction matters if the goal is to recreate the original SWG economy exactly rather than build a system inspired by it.
