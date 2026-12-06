# 04 — Resource pools and spawn selection

## Plain-language explanation

The pools are the population-control mechanism. They prevent the universe from becoming a random pile of unlimited resource types. Each pool has a different rule for what should always be present, what should be fixed, what should be randomly selected, and what should be planet-specific.

A pool slot is a promise to keep a kind of resource represented. When the spawn in that slot expires, the pool replaces it. The replacement is a new spawn instance: new generated name, new stats, new expiration, and potentially a new set of planets.

## Pool types

Core3 defines five pool classes plus a no-pool state.

### 1. Minimum pool

The minimum pool represents required resource families. The Lua comment says each configured entry is always present a number of times equal to its occurrence count.

The shipped configuration includes:
- steel;
- copper;
- aluminum;
- extrusive and intrusive ore;
- carbonate ore;
- crystalline and amorphous gemstones;
- known radioactive;
- solid and liquid petrochemical fuel;
- inert polymer and lubricating oil with two occurrences each.

JTL resources are excluded from the minimum pool.

On update, an expired slot is removed. The pool first asks `RandomPool::removeSpawn()` for a suitable spawn of the same type; if none exists, it generates a replacement directly. This is an optimization/reuse path: a resource already occupying a random slot can be reassigned to satisfy a minimum slot.

### 2. Fixed pool

The fixed pool maintains configured occurrences of specific resource families. The shipped script sets iron to 14 occurrences and adds each configured JTL resource once.

When a fixed slot expires, the pool creates a replacement from that slot's type request. The fixed pool permits duplicate keys because occurrence count is meaningful.

### 3. Random pool

The random pool has a fixed number of slots. The shipped configuration sets `randompoolsize = 27`.

Each time a slot is empty or expired:
1. choose an entry from the configured include table;
2. ask the resource tree to select a concrete type from that family;
3. create a spawn;
4. assign it to the random pool.

The include table uses weights/occurrences. The shipped values are:
- metal 32;
- ore 13;
- solid petrochemical fuel 6;
- radioactive 4;
- gemstone 12;
- gas 16;
- water 2;
- liquid petrochemical fuel 7;
- inert petrochemical 8.

The Lua comments call these weights: higher values make a family more likely to be selected. `initializeByTable()` expands the configured number into repeated entries, and the current `RandomPool::update()` selects uniformly from that expanded list.

### 4. Native pool

The native pool maintains planet-specific organic and natural resource families. It creates one slot per configured family per active planet, with the concrete type name formed as `<family>_<planet>`.

Examples include wild/domesticated meat, milk, hide, bone, grain, vegetables, fruit, wood, renewable solar/wind energy, fiberplast, and water vapor.

The resource tree's planet-specific lookup resolves the slot to the planet-specific leaf definition. Each planet has its own map of native resource slots.

### 5. Manual pool

The manual pool is for administrator-created resources. Its header describes it as normally empty. The GM creation path creates a resource and assigns it to a manual slot named `any`.

## Shipped configuration summary

| Setting | Shipped value | Meaning |
|---|---:|---|
| `averageShiftTime` | 7,200,000 ms | Pool reconciliation every 2 hours |
| `aveduration` | 86,400 s | Base unit for randomized spawn lifetimes |
| `spawnThrottling` | 90 | Standard configured stat-roll setting |
| `lowerGateOverride` | 1000 | Default gate override |
| `maxSpawnQuantity` | 0 | Disabled in shipped config |
| `randompoolsize` | 27 | Number of random-pool slots |

## Exclusions and overlap

Each pool has include and exclude lists. The shipped random pool excludes JTL resources, iron, and fiberplast. The minimum pool excludes JTL resources. Fixed pool includes iron and JTL. Native pool is built from planet-specific organic/natural families.

This avoids some classes of overlap while allowing the minimum pool to draw a matching resource from the random pool when its own slot needs a replacement.

## Pool update behavior

All pools use the same broad pattern:
- restore their slots from persisted spawn objects at startup;
- inspect each slot on shift;
- if the current spawn is missing or no longer `inShift()`, remove it from active planet maps;
- create or reuse a replacement;
- assign the replacement to the pool and slot.

`ResourceSpawner::shiftResources()` calls all five pool updates, then dumps the resource snapshot.

## What “gone” means in this implementation

For a pool-managed resource, expiration means the current spawn instance is no longer active. The pool then makes a replacement according to its rules. The old generated name and old stat roll are not carried forward as the new spawn's identity.

This is the source-level basis for the familiar “the old spawn is gone; a new one takes its place” behavior. It is not the same as saying the resource family disappears permanently: a type such as iron or aluminum can continue to be represented by a pool.

## Economic consequences

- The random pool makes availability and quality uncertain.
- Fixed and minimum pools provide some baseline continuity.
- Native resources are tied to planet-specific variants.
- Expiration makes the current stat roll temporary.
- A crafter or trader who identifies an unusually useful spawn has an incentive to extract and retain material before the spawn expires.

The source demonstrates the mechanism that creates time pressure and changing supply. Exact market prices, player hoarding behavior, and the original live game's scarcity balance are social/economic outcomes rather than hard-coded pool rules.
