# 02 — Resource taxonomy and definitions

## Plain-language explanation

The resource catalogue is a family tree. At the top are broad categories such as **Organic**, **Inorganic**, and **Energy**. Under those are progressively narrower families such as mineral, metal, aluminum, then a concrete subtype such as chromium aluminum.

The hierarchy serves several purposes:
- it gives players readable categories;
- it lets a pool request a broad family rather than a single named material;
- it associates concrete types with the right survey tool;
- it specifies which stats are meaningful for each type;
- it controls planet restrictions and the number of planets on which the spawn can appear;
- it connects a resource spawn to the right resource-container template.

The resource tree therefore acts as both a catalogue and a rulebook for generation.

## Technical source

`ResourceTree::buildTreeFromClient()` opens:

`datatables/resource/resource_tree.iff`

It reads each row into a `ResourceTreeEntry`. The implementation reads:
- type identifier;
- hierarchical class columns;
- maximum and minimum type counts;
- minimum and maximum planet-pool values;
- recycled flag;
- attribute names and their minimum/maximum values;
- resource-container template type;
- random-name class.

It then derives or assigns:
- planet restriction by looking for active-zone suffixes in the type name;
- JTL membership by matching configured JTL resource names;
- survey tool category from resource classes;
- recycle tool category from resource classes.

### Class hierarchy

A resource entry stores two parallel class vectors:
- human-readable class names;
- STF/class identifiers used by the game.

`ResourceTreeNode::add()` builds a nested tree from those class columns. Each resource entry is attached at its leaf-level node. Entries with children are treated as category parents rather than concrete spawn candidates.

Example shape from the Lua snapshot:

```text
Inorganic
└── Mineral
    └── Metal
        └── Non-Ferrous Metal
            └── Aluminum
                └── Chromium Aluminum
                    └── aluminum_chromium
```

The actual resource tree IFF remains authoritative for the complete catalogue and all per-type numeric gates.

### Candidate selection

`ResourceTreeNode::getEntry(type, excludes, zoneName)` first finds the requested type or class.

- If it is already a leaf resource definition, it returns that definition.
- If it is a category with children and a planet name is supplied, it asks for the planet-specific entry.
- If it is a category without a planet restriction, it builds a candidate list recursively, excludes recycled entries and excluded families, and randomly chooses one candidate.

This means a pool configured for a broad class such as `metal` can produce a concrete metal subtype rather than a single hard-coded resource.

## Resource definition fields

| Field | Meaning |
|---|---|
| `type` | Concrete resource type identifier |
| `classList` | Human-readable hierarchy |
| `stfClassList` | Game localization/class identifiers |
| `attributeMap` | Allowed stat names and min/max gates |
| `mintype`, `maxtype` | Type-level metadata loaded from the IFF |
| `minpool`, `maxpool` | Bounds used when assigning planet maps |
| `recycled` | Marks processed/recycled resource definitions |
| `zoneRestriction` | Optional planet restriction |
| `jtl` | Marks a configured Jump to Lightspeed resource |
| `resourceContainerType` / `containerCRC` | Object template used for harvested stacks |
| `randomNameClass` | Name-generation family |
| `surveyToolType` | Survey tool category |
| `recycleToolType` | Recycle-tool category |

## Survey categories

The tree maps broad classes to tool types. The current implementation recognizes:
- energy subtypes: geothermal, solar, wind;
- chemical;
- flora resources;
- gas;
- mineral;
- water.

Other resources are assigned `NOTYPE` and may be available through the inorganic tool exception depending on class membership.

The survey tool enum is defined in `SurveyTool.idl`: solar, chemical, flora, gas, geothermal, mineral, water, wind, fusion, inorganic, and no-type.

## Attribute catalogue

`ResourceAttribute::setIndex()` maps known resource attributes to crafting stat constants:

| Resource attribute key | Crafting identifier | General interpretation |
|---|---|---|
| `res_decay_resist` | `DR` | Decay resistance |
| `res_quality` | `OQ` | Overall quality |
| `res_flavor` | `FL` | Flavor |
| `res_potential_energy` | `PE` | Potential energy |
| `res_malleability` | `MA` | Malleability |
| `res_toughness` | `UT` | Unit toughness |
| `res_shock_resistance` | `SR` | Shock resistance |
| `res_conductivity` | `CD` | Conductivity |
| `res_cold_resist` | `CR` | Cold resistance |
| `res_heat_resist` | `HR` | Heat resistance |

A resource type only receives the attributes defined for that entry. Not every resource has every stat. For example, a metal can have conductivity, heat/cold resistance, malleability, quality, toughness, shock resistance, and decay resistance, while a food resource can have flavor and potential energy.

## Lua initial-spawn snapshot

`resource_manager_spawns.lua` is a snapshot-style data file used when the resource database is empty and script loading is enabled. Each row contains a generated name, concrete type, classes, actual attribute values, zone restriction, survey tool type, and container CRC.

It is not the master definition table: the IFF tree defines the available resource types and stat gates; the Lua snapshot captures concrete spawn instances and their already-generated values.

## Important distinction

A category pool entry such as `metal` is not a resource spawn. It is a selection request. A generated spawn is a concrete leaf entry such as `aluminum_chromium`, with a generated name and rolled stats.
