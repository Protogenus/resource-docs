# 03 — Attribute generation and spawn lifetimes

## Plain-language explanation

When a new resource spawn is created, Core3 selects a concrete resource definition, gives it a unique generated name, rolls each stat within that resource type's permitted range, and assigns an expiration time.

This is why two spawns of the same resource type can be very different. One chromium aluminum spawn may have strong malleability and weak conductivity; another may have a different combination. A player is not just searching for “aluminum.” They are searching for a particular temporary instance with a desirable stat profile.

## Stat generation

The source of the legal range is the resource tree IFF. Each `ResourceAttribute` holds:
- the attribute key;
- minimum gate;
- maximum gate;
- mapped crafting stat index.

`ResourceSpawner::createResourceSpawn()` loops over the selected entry's attributes and calls `randomizeValue(minimum, maximum)` for each one.

The generated values are stored on the new `ResourceSpawn` through `addAttribute()`.

### Randomization algorithm

The basic roll is:

```cpp
randomStat = random(max - min) + min;
```

There are two configuration controls:

**`lowerGateOverride`**

If a resource's configured minimum is greater than this override, Core3 lowers the minimum to the override before rolling. The Lua comment gives an example of a type with an original 850–950 gate and an override of 300, producing a 300–950 range. Default is 1000, which effectively leaves normal gates unchanged.

**`spawnThrottling`**

The Lua comments describe this as a distribution bias. With the standard value 90, the intended behavior is the normal SOE distribution. When configured below 90, the code computes a breakpoint within the range and uses a 1-in-10 branch to bias rolls above or below that breakpoint. The exact implementation is a rejection loop rather than a simple weighted formula.

The configuration clamps throttling to 10–90.

### Why a high stat is not guaranteed

The resource type's gate determines the possible range, not the final value. A type with a high minimum gate can still produce a spread of results within its allowed range. A broad family pool may also select different concrete types with different sets of attributes and ranges.

## Unique names

`makeResourceName()` asks `NameManager::generateResourceName(randomNameClass)` for a candidate name. It loops until the name is not already present in the global resource map and is not itself a resource-tree entry.

The name is therefore an instance identifier, not a permanent material subtype.

## Lifetime generation

The configured `aveduration` is read as `shiftDuration` in seconds. The Lua configuration comments document the target ranges:

| Resource family | Expiration window |
|---|---:|
| Organic | 6 × to 22 × `aveduration` |
| Inorganic | 6 × to 11 × `aveduration` |
| JTL resources | 13 × to 22 × `aveduration` |

`getRandomExpirationTime()` implements those family branches and returns a future Unix timestamp using `getRandomUnixTimestamp(min, max)`.

With the shipped `aveduration = 86400` seconds:
- organic: approximately 6–22 days;
- inorganic: approximately 6–11 days;
- JTL: approximately 13–22 days.

These are randomized lifetimes, not the two-hour shift interval. The manager wakes every two hours to check the pools; a resource remains active until its own expiration timestamp passes.

## Active-state check

`ResourceSpawnImplementation::inShift()` is simply:

```cpp
return despawned > time(0);
```

The field named `despawned` stores the future expiration timestamp for a live spawn. The naming is slightly counterintuitive.

## Per-spawn stat identity

The stats belong to the `ResourceSpawn` object. Resource containers point back to that spawn object. The spawn's attributes are what `ResourceSpawn::fillAttributeList()` exposes to clients and what `getValueOf()` returns to server systems.

## Evidence and caveats

- The Lua config comments explicitly state the duration windows and defaults.
- The C++ generation path implements the random timestamp and random stat roll.
- The source's `maxSpawnQuantity` configuration is loaded into `maxSpawnAmount`, but the inspected spawn/harvest paths do not show it being applied as an automatic resource exhaustion cap. See [11 — Findings and caveats](11-findings-and-caveats.md).
- The exact original SOE random-number distribution cannot be established from this emulator source alone. The code comments label certain settings as “standard SOE behavior,” but that is a project claim about intended compatibility.
