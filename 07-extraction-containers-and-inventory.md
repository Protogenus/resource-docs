# 07 — Extraction, containers, and inventory

## Plain-language explanation

When a player samples a resource, the server does not hand over a generic stack of “metal.” It creates a resource container linked to the exact spawn that was sampled. That link preserves the spawn's name, type, and attributes.

Two containers from different spawns of the same type are not necessarily equivalent. Their parent spawn objects can have different stat rolls. This is what allows the resource's identity and quality to survive extraction and move into storage, trade, and crafting.

## Resource container object

`ResourceContainer` extends `TangibleObject` and stores:
- `spawnObject`: reference to the originating `ResourceSpawn`;
- `stackQuantity`: number of units in the stack.

The maximum stack size is 100,000 units.

The container exposes:
- spawn name;
- spawn type;
- spawn object ID;
- the spawn object itself;
- quantity.

When its attribute list is sent to a client, the container adds the resource name and quantity, then delegates to the linked spawn to append the resource class and stat values.

## Creating a container

`ResourceSpawnImplementation::createResource(units)`:
1. creates an object using the spawn's configured `containerCRC`;
2. falls back to a generic organic food resource container template if the requested template fails;
3. sets the new container's `spawnObject` reference;
4. sets quantity when nonzero;
5. sets the displayed custom name using the spawn's family name;
6. increments the spawn's container reference counter.

The container therefore carries the source spawn reference rather than copying every attribute into a new independent material definition.

## Inventory stacking

`ResourceSpawner::addResourceToPlayerInventory()` scans the player's inventory:
- if it finds a container for the same generated spawn name and the combined stack will fit, it adds units to that stack;
- if the new quantity would exceed the maximum, it fills the existing stack and creates another stack for the remainder;
- if no matching stack is available, it creates a new container from the spawn and transfers it into inventory;
- if the inventory is full and units remain to be added, it aborts the transaction.

This is identity-based stacking: same spawn name, not merely same broad resource type.

## Split, combine, and quantity changes

`ResourceContainerImplementation` supports:
- split into a new container linked to the same spawn;
- combine with another container;
- quantity changes;
- client delta messages when quantity changes;
- automatic destruction when a stack reaches zero.

If a quantity update exceeds the 100,000-unit maximum, the overflow is placed into a newly created container when the parent object can accept it.

## Transactions

The sampling result uses a `TransactionLog` with harvested transaction code. It records:
- resource ID;
- resource type;
- resource name;
- resource quantity.

This gives the operation a transaction boundary and a record of what was extracted.

## Resource lifetime versus container lifetime

A key gameplay distinction:
- the **spawn** is the temporary world resource that appears on planets and expires;
- the **container** is the player's extracted stock, linked to that spawn.

The inspected code does not destroy existing inventory containers merely because the world spawn expires. That is consistent with the stockpiling behavior described by players: harvested material can remain available after the source spawn is no longer active, subject to the rest of the game's item persistence rules.

## Energy resource handling

The resource manager has additional energy-resource accounting for player inventory:
- it scans resource containers whose spawn is marked as energy;
- it calculates usable power using potential energy (`PE`) with a modifier;
- it can consume quantity from containers or destroy exhausted stacks.

This is a special use of resource attributes beyond ordinary crafting ingredients.
