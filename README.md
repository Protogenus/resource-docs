# SWG Resource System — Reverse-Engineering Dossier

**Repository:** [`swgemu/Core3`](https://github.com/swgemu/Core3/tree/unstable/MMOCoreORB)  
**Branch requested:** `unstable`  
**Source snapshot used for file links:** commit `403893d9b9f8e6fa712fbb3cb1fcd8f0fe45bb79` (the GitHub search results resolved the inspected source files to this commit).  
**Purpose:** explain the resource system end-to-end, with a plain-language model alongside the implementation-level details.

## What this dossier covers

This is a source-based reconstruction of the SWGEmu Core3 resource system. It follows the lifecycle from the resource taxonomy and configuration, through spawn generation and pool management, to planetary density maps, surveying, sampling, harvesting, inventory containers, crafting-facing attributes, persistence, and administration.

| Document | Subject |
|---|---|
| [01 — System architecture and lifecycle](01-system-architecture.md) | Components, ownership, lifecycle sequence, and key concepts |
| [02 — Resource taxonomy and definitions](02-resource-taxonomy-and-definitions.md) | Resource tree, classes, templates, resource categories, metadata |
| [03 — Attribute generation and spawn lifetimes](03-attribute-generation-and-lifetimes.md) | Stat ranges, randomization, throttling, names, expiry |
| [04 — Resource pools and spawn selection](04-resource-pools.md) | Minimum, fixed, random, native, and manual pools |
| [05 — Planetary distribution and density maps](05-planetary-distribution-and-density-maps.md) | Zone allocation, noise maps, concentration, density |
| [06 — Surveying and sampling](06-surveying-and-sampling.md) | Survey tools, survey grid, sample thresholds, minigames |
| [07 — Extraction, containers, and inventory](07-extraction-containers-and-inventory.md) | Harvest quantities, inventory stacking, resource container lifecycle |
| [08 — Crafting attributes and economic consequences](08-crafting-and-economy.md) | How resource stats matter, scarcity, quality competition, hoarding |
| [09 — Persistence, startup, administration, and operations](09-persistence-and-operations.md) | Databases, script snapshots, admin tools, configuration |
| [10 — End-to-end walkthrough and source map](10-end-to-end-walkthrough-and-source-map.md) | Worked lifecycle, key code paths, verification checklist |
| [11 — Findings, caveats, and implementation gaps](11-findings-and-caveats.md) | What is proven, what differs from the remembered live-game behavior, open questions |

## Important interpretation rule

**SWGEmu source code is evidence of the emulator implementation, not automatically proof of every detail of the original SOE live servers.** Where the code comments describe “standard SOE behavior,” that is recorded as an implementation author's stated target. It is not independent verification of the original server's exact internals.

A particularly important finding: Core3 models resource spawn expiration and pool replacement clearly, but the inspected current sampling path does **not** visibly enforce a finite world-wide remaining quantity. `SpawnDensityMap` serializes `totalUnits` and `unitsHarvested`, yet its shown `getDensityAt` does not use them, and `ResourceSpawnImplementation::extractResource` increments `unitsInCirculation` rather than decrementing the density map's finite reserve. This distinction is covered in [11 — Findings and caveats](11-findings-and-caveats.md). Do not treat the familiar “when the pool is gone, it is gone” description as fully implemented by the currently inspected Core3 harvesting code without further tracing.

## Reading conventions

- **Plain-language model** explains what a player or server operator experiences.
- **Technical model** describes the classes, fields, functions, and control flow found in Core3.
- **Evidence / caveat** separates direct source observations from interpretation.
- File links point to the inspected repository snapshot where possible.

## High-level model

A resource is not simply an ore item placed on a map. It is a generated **spawn instance** with:
- a resource type selected from a taxonomy;
- a generated unique name;
- a set of type-appropriate attributes;
- a spawn lifetime;
- one or more eligible planets;
- a separate spatial density field on each eligible planet;
- membership in a server-side spawn pool;
- a link to resource containers created when players harvest it.

The resource manager periodically asks the pools to replace expired instances. The pool configuration controls which broad resource families remain represented and how many slots are maintained. Planetary maps control where a currently active spawn can be found and how concentrated it is at a particular coordinate.

## Source families inspected

Core paths include:

- `src/server/zone/managers/resource/ResourceManager.idl`
- `src/server/zone/managers/resource/ResourceManagerImplementation.cpp`
- `src/server/zone/managers/resource/ResourceShiftTask.h`
- `src/server/zone/managers/resource/resourcespawner/ResourceSpawner.{h,cpp}`
- `src/server/zone/managers/resource/resourcespawner/resourcepool/*.h` and `*.cpp`
- `src/server/zone/managers/resource/resourcespawner/resourcetree/*`
- `src/server/zone/managers/resource/resourcespawner/resourcemap/*`
- `src/server/zone/objects/resource/ResourceSpawn.{idl,Implementation.cpp}`
- `src/server/zone/objects/resource/ResourceContainer.{idl,Implementation.cpp}`
- `src/server/zone/objects/resource/SpawnDensityMap.h`
- `src/server/zone/objects/player/sessions/survey/SurveySession.{idl,Implementation.cpp}`
- `src/server/zone/objects/tangible/tool/SurveyTool.{idl,Implementation.cpp}`
- `bin/scripts/managers/resource_manager.lua`
- `bin/scripts/managers/resource_manager_spawns.lua`

## Scope limits

The resource tree is loaded from the client datatable `datatables/resource/resource_tree.iff`; it is a binary IFF asset, not a normal C++ source definition. This dossier explains how Core3 reads and uses it, but does not claim to have independently decoded every row of that IFF. Crafting's full ingredient-stat combination rules are also outside the core resource-spawner subsystem; this dossier explains the resource-side attributes and their crafting-facing identifiers without inventing the entire crafting formula.
