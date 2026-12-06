# 08 — Crafting attributes and economic consequences

## Plain-language explanation

The resource system's economic value comes from the fact that the material has a stat profile, not just a name. A crafter may need a resource with a strong combination of attributes for a particular schematic. The best available spawn for that recipe may be temporary and geographically inconvenient.

That creates a market for information and inventory:
- players survey to discover what is currently available;
- crafters compare stat profiles against recipe needs;
- harvesters collect the best available material;
- traders and crafters retain stocks after the spawn disappears;
- the next spawn of that type may be worse, better, or simply different.

## Attribute bridge into crafting

`ResourceAttribute` maps resource keys to `CraftingManager` stat indexes. `ResourceSpawnImplementation::getValueOf()` maps the crafting stat index back to the corresponding resource attribute key.

Examples:
- `OQ` maps to `res_quality`;
- `MA` maps to `res_malleability`;
- `PE` maps to `res_potential_energy`;
- `CD` maps to `res_conductivity`;
- `HR` maps to `res_heat_resist`;
- `CR` maps to `res_cold_resist`;
- `UT` maps to `res_toughness`;
- `SR` maps to `res_shock_resistance`;
- `DR` maps to `res_decay_resist`;
- `FL` maps to `res_flavor`.

`ResourceSpawn::fillAttributeList()` sends the actual rolled attributes to the client. `ResourceContainer` delegates its attribute display to the linked spawn, so the same values remain visible on the harvested stack.

## Why the stat profile matters

Different resource categories expose different attributes. A material is valuable only relative to the crafting operation and the attributes that operation uses.

For example:
- metal and ore can expose conductivity, heat/cold resistance, malleability, quality, toughness, shock resistance, and decay resistance;
- organic food resources can expose flavor, potential energy, quality, and decay resistance;
- structural organics such as hide, bone, and wood can expose malleability, toughness, shock resistance, and quality.

The complete per-type attribute set and numeric gates are in the client resource-tree IFF. This dossier does not claim that every stat contributes equally to every schematic.

## Why the spawn clock matters

The pool replacement system creates a temporary stat opportunity. If a current spawn has an unusually useful stat combination, the player has a reason to harvest before the spawn expires. Once it expires:
- that generated name no longer represents an active deposit;
- the pool can generate a new instance;
- the new instance receives a new random stat roll;
- players cannot assume the new instance will preserve the previous stat profile.

This is the core mechanism behind the “server best ore” phenomenon.

## Hoarding and wealth

Hoarding converts temporary world availability into persistent player inventory. A player who identifies a high-value spawn early can accumulate a large stockpile and sell it later, including after the world has moved on to a different spawn.

The code supports the material side of this loop:
- unique spawn identity;
- stat display;
- sample extraction;
- inventory stacking by spawn name;
- stack splitting and combining;
- persistence of resource containers and spawn references.

The code does not itself implement a player market price, auction strategy, or wealth score. Those emerge from crafting demand, player knowledge, supply, and trade.

## Information asymmetry

Surveying is an information-gathering profession loop. A player who knows:
- which spawn is active;
- which stats it rolled;
- which planets host it;
- where its density is high;
- how much material they have already stockpiled;

has an advantage over a player who only knows the broad material category.

The resource name and stats are therefore economically meaningful metadata.

## What this dossier does not infer

The source confirms the resource-side attribute values and exposes them to crafting systems. It does not, by itself, fully establish:
- every schematic's exact attribute weighting;
- the full resource-combination/experimentation math;
- historical live-server market prices;
- whether every live-era resource spawn was exhausted by a hard global unit cap.

Those require additional crafting subsystem and historical SOE evidence.
