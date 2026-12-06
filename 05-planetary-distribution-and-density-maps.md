# 05 — Planetary distribution and density maps

## Plain-language explanation

A spawn can be available on one or more planets, but it is not necessarily available everywhere on those planets. For each eligible planet, Core3 creates a separate density map. Surveying samples that map at a grid of coordinates around the player.

The map is a field of concentrations, not a list of fixed mining nodes. One area can be rich, another weak, and another effectively empty. The survey result tells the player which sampled coordinate has the strongest density in the scanned grid.

## Planet assignment

`ResourceSpawnImplementation::createSpawnMaps()` calls `getSpawnZones()` using the resource definition's:
- minimum number of planet pools;
- maximum number of planet pools;
- optional zone restriction;
- active planet list.

If min and max are equal, the count is fixed. Otherwise, the code chooses a random count between them. If the resource is planet-restricted, only that planet is returned. Otherwise, it randomly removes planets from a copy of the active-zone list until the selected count remains.

The tree loader also infers zone restriction when the resource type name contains an active zone suffix, such as `_rori` or `_endor`.

## Concentration category

The resource's class determines a density category:

| Resource family | Density category |
|---|---|
| JTL, chemical, inert gas | High |
| Ore, water, unlimited solar, unlimited wind | Low |
| Other resources | Medium |

`SpawnDensityMap` converts those categories to a randomized maximum density:

| Category | Maximum-density roll |
|---|---:|
| High | 0.90–0.99 |
| Medium | 0.75–0.94 |
| Low | 0.50–0.74 |

These are map peak-density multipliers, not the resource's crafting stats.

## Spatial field

Each map stores:
- random seed;
- noise modifier;
- maximum density;
- planet coordinate bounds;
- `totalUnits`;
- `unitsHarvested`.

The implementation uses Simplex noise:

```cpp
value = SimplexNoise::noise(x * modifier, y * modifier, seed * modifier);
if (value < 0) return 0;
return value * density;
```

Before evaluating, the coordinate is shifted relative to the planet's minimum X and maximum Y.

Ore uses a smaller spatial modifier (`0.00015`) than non-ore (`0.0006`), changing the spatial scale of the noise pattern. In plain language, ore deposits have broader/smoother spatial features than the other map types under this implementation.

## Finite reserve fields versus actual depletion

The map serializes `totalUnits` and `unitsHarvested`, and its constructor assigns a random total reserve between 5,000,000 and 10,000,000 units.

However, in the inspected implementation:
- `getDensityAt()` uses the noise value and density only;
- `ResourceSpawnImplementation::extractResource()` increments `unitsInCirculation`;
- the extraction path does not visibly increment `SpawnDensityMap::unitsHarvested`;
- no visible check compares harvested units against `totalUnits`.

Therefore, these fields indicate an intended or partially implemented depletion model, but the currently inspected path does not prove that sampling/harvesting drains a finite planetary reserve to zero.

## Resource map indexing

`ResourceMap::add()` inserts the spawn into the global name map, a final-class map, and each relevant planet map. `ResourceMap::remove()` removes it from the planet maps but intentionally leaves it in the global map.

Survey lists are assembled from the player's current planet map and filter out spawns whose expiration time has passed.

## Survey grid

The survey code calculates:
- tool range;
- grid point count;
- spacing = range / (points - 1);
- a square grid centered on the player's current coordinates.

For each coordinate it calls `ResourceMap::getDensityAt()`. It remembers the highest density and, if the maximum is at least 0.1, creates or updates a blue resource waypoint at that coordinate.

The survey message contains the grid points and density readings. The waypoint points to the best sampled location, not necessarily the absolute global maximum of the whole planet.

## Technical caution

A density map is per spawn and per planet. Two different resource spawns can have completely different seeds, peak densities, and geographic patterns even if they are the same resource type. This is one of the reasons a survey result must be associated with a particular named spawn.
