# 10 — End-to-end walkthrough and source map

## Worked example: a new metal spawn appears

Assume a random-pool slot needs replacement.

1. `ResourceSpawner::shiftResources()` calls `RandomPool::update()`.
2. The random pool finds an empty or expired slot.
3. It chooses a configured family from `includedResources`, with frequency determined by repeated entries expanded from the Lua weight table.
4. It calls `ResourceSpawner::createResourceSpawn(family, excludedResources)`.
5. `ResourceTree::getEntry()` resolves the family to a random eligible leaf definition.
6. The spawner generates a unique name using the entry's `randomNameClass`.
7. It copies the class hierarchy and rolls each configured attribute between that entry's minimum and maximum gates.
8. It assigns a future expiration timestamp based on the resource family.
9. It determines eligible planets and creates one `SpawnDensityMap` for each.
10. It inserts the spawn into the global resource map and relevant planet maps.
11. It assigns the spawn to the random-pool slot.
12. On future shifts, the pool leaves it alone until `inShift()` becomes false.

## Worked example: a player harvests it

1. The player equips a compatible survey tool.
2. `SurveyToolImplementation` creates/reuses a `SurveySession`.
3. The tool asks the manager for active resources of the matching category on the player's planet.
4. The player chooses the named spawn and surveys.
5. `ResourceSpawner::sendSurvey()` samples the density field at a 3×3, 4×4, or 5×5 grid, depending on tool range.
6. The server sends the survey readings and a waypoint to the strongest sampled coordinate when density is at least 0.1.
7. The player travels to a rich location and samples.
8. `sendSampleResults()` checks density, skill threshold, sample rate, and any bonus state.
9. The spawn's `extractResource()` is called.
10. The inventory helper merges into a matching spawn-name stack or creates a new `ResourceContainer`.
11. The transaction records the spawn ID, type, name, and quantity.

## Key source map

| Concern | Source file |
|---|---|
| Manager API and fields | [`ResourceManager.idl`](https://github.com/swgemu/Core3/blob/403893d9b9f8e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/src/server/zone/managers/resource/ResourceManager.idl) |
| Manager startup/config/shifts | [`ResourceManagerImplementation.cpp`](https://github.com/swgemu/Core3/blob/403893d9b9f8e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/src/server/zone/managers/resource/ResourceManagerImplementation.cpp) |
| Shift scheduler | [`ResourceShiftTask.h`](https://github.com/swgemu/Core3/blob/403893d9b9f8e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/src/server/zone/managers/resource/ResourceShiftTask.h) |
| Spawn creation, pools, survey, sample, harvest | [`ResourceSpawner.cpp`](https://github.com/swgemu/Core3/blob/403893d9b9f8e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/src/server/zone/managers/resource/resourcespawner/ResourceSpawner.cpp) |
| Spawner interface | [`ResourceSpawner.h`](https://github.com/swgemu/Core3/blob/403893d9b8f9e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/src/server/zone/managers/resource/resourcespawner/ResourceSpawner.h) |
| Resource tree loader | [`ResourceTree.cpp`](https://github.com/swgemu/Core3/blob/403893d9b8f9e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/src/server/zone/managers/resource/resourcespawner/resourcetree/ResourceTree.cpp) |
| Tree selection | [`ResourceTreeNode.cpp`](https://github.com/swgemu/Core3/blob/403893d9b8f9e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/src/server/zone/managers/resource/resourcespawner/resourcetree/ResourceTreeNode.cpp) |
| Tree entry metadata | [`ResourceTreeEntry.h`](https://github.com/swgemu/Core3/blob/403893d9b8f9e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/src/server/zone/managers/resource/resourcespawner/resourcetree/ResourceTreeEntry.h) |
| Attribute gate/index | [`ResourceAttribute.h`](https://github.com/swgemu/Core3/blob/403893d9b8f9e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/src/server/zone/managers/resource/resourcespawner/resourcetree/ResourceAttribute.h) |
| Pool base | [`ResourcePool.h`](https://github.com/swgemu/Core3/blob/403893d9b8f9e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/src/server/zone/managers/resource/resourcespawner/resourcepool/ResourcePool.h) |
| Pool subclasses | `resourcepool/{MinimumPool,FixedPool,RandomPool,NativePool,ManualPool}.{h,cpp}` |
| Global and planet indexes | [`ResourceMap.cpp`](https://github.com/swgemu/Core3/blob/403893d9b8f9e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/src/server/zone/managers/resource/resourcespawner/resourcemap/ResourceMap.cpp) |
| Spawn data model | [`ResourceSpawn.idl`](https://github.com/swgemu/Core3/blob/403893d9b9f8e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/src/server/zone/objects/resource/ResourceSpawn.idl) |
| Spawn behavior | [`ResourceSpawnImplementation.cpp`](https://github.com/swgemu/Core3/blob/403893d9b8f9e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/src/server/zone/objects/resource/ResourceSpawnImplementation.cpp) |
| Density field | [`SpawnDensityMap.h`](https://github.com/swgemu/Core3/blob/403893d9b8f9e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/src/server/zone/objects/resource/SpawnDensityMap.h) |
| Survey tool | [`SurveyToolImplementation.cpp`](https://github.com/swgemu/Core3/blob/403893d9b8f9e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/src/server/zone/objects/tangible/tool/SurveyToolImplementation.cpp) |
| Survey session | [`SurveySessionImplementation.cpp`](https://github.com/swgemu/Core3/blob/403893d9b8f9e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/src/server/zone/objects/player/sessions/survey/SurveySessionImplementation.cpp) |
| Resource containers | [`ResourceContainerImplementation.cpp`](https://github.com/swgemu/Core3/blob/403893d9b9f8e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/src/server/zone/objects/resource/ResourceContainerImplementation.cpp) |
| Pool policy | [`resource_manager.lua`](https://github.com/swgemu/Core3/blob/403893d9b8f9e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/bin/scripts/managers/resource_manager.lua) |
| Initial spawn snapshot | [`resource_manager_spawns.lua`](https://github.com/swgemu/Core3/blob/403893d9b8f9e6fa712fbb3cb1fcd8f0fe45bb79/MMOCoreORB/bin/scripts/managers/resource_manager_spawns.lua) |

## Suggested verification sequence for a developer

To reproduce or modify the system, inspect in this order:

1. Resource tree IFF schema and concrete entries.
2. `resource_manager.lua` pool configuration.
3. `ResourceTreeNode::getEntry()` candidate resolution.
4. `ResourceSpawner::createResourceSpawn()` and `randomizeValue()`.
5. `ResourceSpawnImplementation::createSpawnMaps()` and `SpawnDensityMap`.
6. Each pool's `update()` implementation.
7. Survey list, grid calculation, and sampling result path.
8. Resource container creation and inventory stacking.
9. Persistence/reload and admin health checks.

## Important mental model

A spawn's **type** answers “what kind of resource is this?”  
Its **generated name** answers “which particular temporary instance is this?”  
Its **attributes** answer “what is this instance good at?”  
Its **planet maps** answer “where can I find it?”  
Its **expiration** answers “how long is this instance available?”  
Its **resource containers** answer “what material did players preserve after extracting it?”
